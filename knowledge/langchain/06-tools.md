---
title: 工具：让模型点菜、代码做菜
order: 6
tags: 工具定义, tool calling, @tool, args_schema, handle_tool_errors, InjectedToolArg, extras
summary: 工具的协议与设计学——tool calling 的消息循环（bind_tools/tool_calls/ToolMessage 回填）、@tool 装饰器与 args_schema、schema 设计学（描述即提示）、handle_tool_errors 的错误回喂、InjectedToolArg 隐藏参数与 content_and_artifact 大产物、1.2 的 extras 供应商专属能力，以及工具集的治理纪律。
---

工具（tool calling）是 LLM 从「会说」到「会做」的协议：模型不执行任何代码，它只在输出里**点菜**（我要用哪个工具、参数是什么），**做菜的永远是你的代码**。这条分工决定了本篇的全部主题：schema 让模型点得准、错误处理让模型点错后能自纠、治理让工具集不失控。协议与 Agent 架构的理论底座见[第 9 篇](../llm/09-agents-tools.md)。

## 1. 协议循环：一次工具调用的完整往返

```python
llm = init_chat_model("openai:gpt-5.4-mini").bind_tools([get_weather])  # 绑定 = 进请求

resp = llm.invoke("北京今天多少度？")
resp.tool_calls            # [{"name": "get_weather", "args": {"city": "北京"}, "id": "call_1"}]

# 模型未执行任何代码——执行是你的事：
result = get_weather.invoke(resp.tool_calls[0]["args"])
followup = ToolMessage(content=str(result), tool_call_id="call_1")  # 回填必须带 id

# 把「历史 + 工具结果」再喂回去，模型才能继续说人话：
final = llm.invoke([HumanMessage("北京今天多少度？"), resp, followup])
```

三个必须盯住的细节：**`tool_call_id` 对账**（多工具并发调用时，结果与请求靠 id 配对，错了对话就串线）；**工具结果是消息**（进上下文、计费、受窗口约束——大结果要截断或落盘引用）；**循环终止条件是「没有 tool_calls」**——Agent 框架（[第 7 篇](07-agents.md)）替你跑这个循环，但理解裸循环是调试 Agent 的前提。

## 2. @tool：把函数变成工具

```python
from langchain.tools import tool
from pydantic import BaseModel, Field

@tool
def get_weather(city: str, date: str = "今天") -> dict:
    """查询指定城市的天气。

    Args:
        city: 城市名，中文（如：北京）
        date: 日期，默认今天；支持「明天」「后天」或 YYYY-MM-DD
    """
    return {"temp": 23, "condition": "多云"}   # 实际去调 API
```

装饰器做了三件事：**函数名 → 工具名、docstring → 工具描述、类型注解 → 参数 schema**。注意 docstring 的两段是给不同读者的：第一段给模型看（何时该用我），Args 部分给模型看（参数语义）——写清楚它们的成本，就是 Agent 用对工具的成本（见第 3 节）。复杂参数用显式 schema：

```python
class SearchArgs(BaseModel):
    query: str = Field(description="检索词，尽量具体")
    top_k: int = Field(default=5, ge=1, le=20, description="返回条数")

@tool(args_schema=SearchArgs)
def search_docs(args: SearchArgs) -> str: ...
```

## 3. Schema 设计学：描述即提示

```text
工具描述的质量决定调用质量（模型的「工具选择」依据全部来自 schema）：
- 名字用动词短语、业务语言：search_orders（好）/ do_query_2（模型只能猜）
- 描述写「何时用 + 何时不用」：边界声明减少误调用
- 参数少而准：每个参数都要有「非它不可」的理由——参数越多，编造越多
- 值域收口：enum/ge/le 能收就收（[第 5 篇](05-structured-output.md)的 schema 法则同样适用）
- 返回值可预测：返回结构稳定、字段有语义；错误返回「模型可读的中文」
```

反面速查：一个 `run_sql(sql: str)` 把全部复杂度推给模型（危险且质量差）；正确形态是收窄成 `get_order(order_id)` / `count_orders_by(status, date_range)` 这类语义单元。**工具集是你的领域模型对模型暴露的 API 面**——API 设计的所有纪律在这里全部适用。

## 4. 错误处理：哪些错回喂、哪些错抛出

```python
@tool(handle_tool_errors=True)   # 异常 → 转成错误消息回填给模型（可自纠）
def fetch_inventory(sku: str) -> dict:
    if sku not in DB:
        raise ValueError(f"SKU {sku} 不存在，请先用 list_skus 查询有效 SKU")
    return DB[sku]
```

`handle_tool_errors=True` 把异常变成 ToolMessage 里的错误文本——模型下一轮有机会换参数重试（**回喂**）。但只有「模型可修复」的错误值得回喂（参数拼错/值非法）；**不可修复的错误要抛出**（网络瘫痪/权限不足/余额耗尽——回喂只会让模型无限打转）。判据一句话：**模型能不能通过改变自己的行为修好它？能则回喂，不能则抛**。

## 5. 隐藏参数与大产物：两个进阶开关

```python
from typing import Annotated

@tool
def create_ticket(
    title: str, severity: str,
    user_id: Annotated[str, InjectedToolArg],   # 对 LLM 隐藏：不进 schema、模型看不到也编不了
) -> dict:
    """创建工单（user_id 由运行时注入，防止越权伪造）"""
    ...
# 调用时由应用层传入真实身份（从登录态/配置拿），模型只能表达业务意图

# 大产物（文件/长文本/图片）不进对话上下文——走 artifact 通道：
@tool(response_format="content_and_artifact")
def export_report(week: str) -> tuple[str, bytes]:
    return "报告已生成：/tmp/report.pdf", pdf_bytes   # 前者是给模型的一句话，后者是产物本体
```

两个开关的共同主题：**别把「不该模型知道/不该占上下文」的东西塞进对话**。身份注入是安全边界（模型永远不能「说」自己是谁）；artifact 通道是上下文卫生（大文件过对话 = 计费爆炸 + 注意力稀释，[第 12 篇](../llm/12-context-engineering.md)）。

## 6. extras：供应商专属工具能力（1.2）

```text
工具 extras：@tool(extras={"anthropic": {...}}) —— 给特定供应商携带专属配置
覆盖能力：程序化工具调用（模型自主多工具编排）、工具搜索（工具太多时按需加载）、
          客户端内置工具（如 Anthropic 的代码执行/Web 抓取等平台侧能力）
使用纪律：extras 是「方言区」——只在确认目标供应商时使用，且要给非对应供应商留降级路径
          （能力探测走 [profile](02-models-messages.md)，与 [第 2 篇](02-models-messages.md)的方言隔离纪律一致）
```

extras 的定位要认清：**标准 schema 是「普通话」，extras 是方言加成**——加成可以要（性能/成本优势真实存在），但业务逻辑不能建立在方言上，否则「换模型」的自由度当场作废（[第 1 篇](01-why-langchain.md)的逃生通道原则）。

## 7. 工具集治理：数量、副作用与审批

```text
数量治理：工具超过 15~20 个，误调用率显著上升——先合并同域工具，再考虑「工具检索」
          （schema 只暴露检索到的少数工具，全套留在后端）
副作用分级：只读（查询/检索）→ 可逆（创建草稿/写缓存）→ 破坏性（发消息/删数据/付款）
          分级是审批策略的输入：破坏性工具必须过人工审批门
          （HumanInTheLoopMiddleware 见 [第 7 篇](07-agents.md)；MCP 的 destructive_hint 见 [第 8 篇](08-mcp.md)）
幂等与重试：工具会被 Agent 循环重复调用——写操作要幂等键，否则重试 = 重复下单
```

治理的深层逻辑：**工具集越大，Agent 的自由度越大，确定性越小**——「少而准的工具 + 明确的副作用分级」比「大而全的工具超市」更接近生产可用。

## 8. 陷阱清单

- docstring 敷衍（"do something"）：模型选工具全靠它——描述的撰写成本就是调用准确率。
- 工具结果不设限直接进上下文：一次查询返回 10 万 token，上下文当场爆炸——结果要限量/截断/落盘引用。
- ToolMessage 忘带 tool_call_id 或 id 配错：多工具并发时结果串线，模型基于错误对应关系继续推理。
- 把「模型不可修复」的错误回喂（网络宕机也重试）：模型无限打转到 recursion_limit——按「可自纠性」分流回喂与抛出。
- 身份/权限参数进 schema：模型可以编造 user_id——敏感参数走 InjectedToolArg 由运行时注入。
- 非幂等写工具裸奔于重试循环：重复执行（重复下单/重复发消息）——写操作必须幂等键。
- 工具集无治理地膨胀：误调用率随数量上升，破坏性工具混在只读工具里裸奔——分级 + 审批 + 检索式加载。

## 9. 小结

- 工具协议的分工：模型点菜（tool_calls）、代码做菜（执行）、id 配对（tool_call_id）、结果回填（ToolMessage）——理解裸循环是调试 Agent 的前提。
- @tool 的三合一映射（名/描述/注解 → schema）把工具定义的成本压到函数签名；复杂参数显式 args_schema。
- schema 设计学 = API 设计：动词短语命名、边界声明、参数少而准、值域收口、返回可预测。
- 错误处理按「模型可自纠性」分流：能修则回喂（handle_tool_errors），不能修则抛出。
- 上下文与安全的两个开关：InjectedToolArg 隐藏敏感参数，content_and_artifact 隔离大产物。
- 治理三件：数量收敛（检索式加载）、副作用分级（审批门的输入）、写操作幂等（重试的前提）。

## 10. 练习

**1.** 裸循环手写：不借助任何 Agent 框架，用 bind_tools + tool_calls + ToolMessage 手写一个带 3 个工具的完整循环（含终止条件与 recursion 上限）——然后对照 create_agent 的行为，列出框架替你兜住的边界情况。

> [!TIP]
> 思路框架兜住的典型边界：id 配对、结果序列化、循环上限、中断恢复。手写的价值在于「知道框架在兜什么」——出问题时才知道该去哪一层找。

**2.** 描述 A/B：为一组工具写「敷衍版」与「精心版」两套 docstring，固定 30 个测试任务统计误调用率与参数编造率——量化描述质量的收益，得出你自己的「描述模板」。

> [!TIP]
> 思路描述模板通常长这样：一句「何时用」+ 一句「何时不该用（替代工具指名）」+ 参数逐个「类型 + 语义 + 好例/坏例」。误调用率的下降大头来自「何时不该用」。

**3.** 错误分流审计：审查一个现有工具集，把每个工具的异常路径标注为「可回喂/必须抛」两类——给「可回喂」类统一错误文案格式（含修复建议），给「必须抛」类接上告警。

> [!TIP]
> 思路错误文案的黄金结构：「发生了什么 + 为什么 + 模型现在该做什么」（如「SKU 不存在；可用 list_skus 查询后再试」）——错误消息就是给模型的微型 prompt。

**4.** 治理改造：找一个 20+ 工具的 Agent（或自己凑一个），先按副作用分级打标，再设计「工具检索」方案（每请求只暴露 top-5 相关工具）——对比改造前后的误调用率与 token 成本。

> [!TIP]
> 思路检索式加载的代价是「漏检」（该用的工具没暴露）——检索器要覆盖召回（宁可多给 2 个），且审批类工具永远常驻。

**5.** 讨论：工具定义「函数签名 + docstring」的本质是给模型一个「可调用 API 的自然语言投影」。对照[第 4 篇](../python/04-functions.md)的函数设计原则与 [HTTP API 设计](../frontend/10-http-storage.md)的接口纪律，分析「给模型的 API」与「给人的 API」在设计取舍上的三点不同（如：错误消息是给人看的一行还是给模型看的修复指令？参数默认值谁决定？），并提炼一份「LLM API 设计规范」。

> [!TIP]
> 思路候选差异：给人的 API 靠文档与 IDE 提示补偿认知，给模型的 API 认知只能来自 schema 本身；人的重试是人工决策、模型的重试是循环自动发生（所以幂等性从「建议」升级为「硬约束」）；人的越权靠鉴权层拦，模型的越权先靠 schema 不暴露（InjectedToolArg）再靠审批门。
