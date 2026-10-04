---
title: 模型接入与消息模型
order: 2
tags: ChatModel, init_chat_model, 消息模型, content blocks, 流式, model profiles
summary: ChatModel 的统一接口与消息模型——init_chat_model 的前缀路由与切换成本、四类消息与 v1 content blocks 标准化、model profiles 能力指纹（按能力而非按供应商写分支）、公共参数与限流缓存、流式的计量意识，以及供应商方言的统一与漏出。
---

模型接入层的目标只有一个：**让「用哪个模型」从代码问题降级为配置问题**。LangChain 的做法是把所有聊天模型收拢到一个 ChatModel 接口后面，把所有消息收拢到一组标准类型里。本篇讲这两层抽象的语义、profiles 带来的「按能力编程」，以及方言统一不住的地方——那才是换模型时真正会流血的伤口。

## 1. ChatModel：一个接口吃下所有供应商

```python
from langchain.chat_models import init_chat_model

# 字符串前缀路由：provider:model —— 切换供应商 = 改一个字符串
llm = init_chat_model("openai:gpt-5.4-mini", temperature=0.2)
llm = init_chat_model("anthropic:claude-sonnet-4-6", temperature=0.2)

# 统一调用家族：同步/异步/批量/流式全接口一致
resp = llm.invoke("用一句话解释什么是过拟合")      # 返回 AIMessage
batch = llm.batch(["问题一", "问题二"])           # 并发批量
for chunk in llm.stream("讲个三句话的故事"):        # 增量输出 AIMessageChunk
    print(chunk.content, end="", flush=True)
```

接口一致的深层价值：**上层组件（LCEL 链、Agent、检索器）全部只依赖这个接口**——给 Agent 换模型不需要碰 Agent 的任何代码。已安装哪个合作包（`langchain-openai`/`langchain-anthropic`…）决定前缀能用哪些，见[第 1 篇](01-why-langchain.md)的包地图。

## 2. 消息模型：对话的最小词汇表

```python
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage, ToolMessage

messages = [
    SystemMessage(content="你是严谨的技术评审"),   # 角色设定（部分供应商有专门位置）
    HumanMessage(content="这段代码有什么问题？"),   # 用户输入
    AIMessage(content="主要有两处…"),             # 模型输出（含 tool_calls 时是工具请求）
    ToolMessage(content="执行结果…", tool_call_id="call_1"),  # 工具结果回填（见 [第 6 篇](06-tools.md)）
]
```

消息列表就是 LLM 应用的「状态」——Agent 循环、记忆、摘要、调试，全部是对这个列表的变换（[第 21 篇](../llm/21-agent-architecture.md)）。1.x 的消息支持**结构化内容块（content blocks）**：`content` 可以是字符串，也可以是块列表（文本/图片/工具调用/思维块），跨供应商统一命名——多模态输入不再需要每家一套写法。模型返回的 `AIMessage` 上还有 `tool_calls`（工具请求）与 `usage_metadata`（token 计量）两个高频字段。

## 3. model profiles：按能力编程，而不是按供应商编程

```python
llm = init_chat_model("anthropic:claude-sonnet-4-6")
profile = llm.profile   # 能力指纹：上下文窗口/最大输出/是否支持图像输入/
                        # 工具调用/结构化输出/思维链等（数据来自 models.dev）

# 分支逻辑对「能力」判断，而不是对「供应商名」硬编码：
# 「这个模型能不能直接吃图」「能不能原生结构化输出」都是 profile 的字段
# —— 换模型时降级路径自动成立，而不是散落的 if openai / if anthropic
```

1.1 引入 profiles 是「方言统一」从口号变成机制的关键一步：**能力声明数据化之后，框架与你的代码都能据此自动选择路径**（结构化输出的策略推断就是第一个受益者，见[第 5 篇](05-structured-output.md)）。对照[模型地图](../llm/23-open-models.md)：模型在变，能力维度（输入模态/工具/输出约束/窗口）相对稳定——**对维度编程是可迁移的投资**。

## 4. 公共参数与韧性三件套

```python
from langchain_core.rate_limiters import InMemoryRateLimiter

rate = InMemoryRateLimiter(requests_per_second=1.5, max_bucket_size=10)

llm = init_chat_model(
    "openai:gpt-5.4-mini",
    temperature=0.2,        # 采样温度
    max_tokens=1024,        # 输出上限（预算与超长防护）
    timeout=30,             # 请求超时
    max_retries=2,          # 传输层重试（429/5xx 的第一道防线）
    rate_limiter=rate,      # 客户端限流——比等 429 便宜
)
```

韧性分层要记牢：**传输层重试（max_retries）→ 组件层重试（with_retry，[第 4 篇](04-lcel.md)）→ 模型层降级（with_fallbacks）**。客户端限流（rate_limiter）解决的是「多并发任务共享一个配额」——让进程内排队，而不是把 429 打到供应商墙上再退避。对话缓存的语义与「重复前缀计费」见[提示词缓存](../llm/12-context-engineering.md)：stable 前缀（system + 历史）是省钱的最大杠杆。

## 5. 流式：用户体验与计量的双重刚需

```text
流式的两层价值：
① 感知延迟：首 token 时间（TTFT）决定「快不快」的主观感受——长任务不流式 = 用户流失
② 过程可见：Agent 的工具调用/中间步骤走流式事件给前端（[第 7 篇](07-agents.md)、[第 12 篇](12-observability-deploy.md)）

计量要点：
- usage_metadata 在流式下按 chunk 累积——最终 usage 以最后一个含 usage 的 chunk 为准
- 部分 API 需显式开启 usage 回传（如 OpenAI 的 stream_usage）——不开启 = 花了钱没有账
- 温度非 0 + 流式 ≠ 非确定性增加；非确定性来自采样本身（[第 6 篇](../llm/06-inference-decoding.md)）
```

流式的一个纪律：**前端要 token 流，后端要完整 trace**——流式不是不做持久化，而是「边流边攒、结束落账」。

## 6. 方言统一不住的地方：漏出的地方才要写防御

```text
统一层管得住：消息类型/调用接口/工具调用协议/结构化输出入口/流式框架
统一层管不住（写跨模型代码时的防御点）：
- system 消息的位置与权重（有的模型专门槽位，有的融进对话）
- 工具参数的严格性差异（schema 的执行力度不同——[第 5 篇](05-structured-output.md)的 strict）
- 长上下文的真实有效窗（标称 1M ≠ 有效 1M——[第 26 篇](../llm/26-architecture-frontier.md)）
- 指令跟随的风格差异（同一 prompt 换模型表现漂移——[第 5 篇](../llm/05-prompting.md)）
```

工程纪律：**可移植的部分用标准接口写（消息/工具/结构化），模型特定的部分显式标注并隔离**（单独的 prompt 文件、单独的参数覆盖层）——最怕的是模型特定假设散落在业务代码里，换模型时变成考古题。

## 7. 陷阱清单

- 每次请求 `init_chat_model(...)` 重建客户端：连接池与限流器全白建——模型实例应复用（单例或依赖注入）。
- 限流裸写 `time.sleep`：进程内并发场景下要么限不住要么限过头——用 rate_limiter 让框架排队。
- 流式不算账：usage 不回传/不累积，月底成本账对不上（[第 12 篇](12-observability-deploy.md)的成本看板没有数据源）。
- 对供应商名硬编码分支（`if provider == "openai"`）：先查 profile——能力判断是可迁移写法。
- max_tokens 设「默认不管」：输出被截断的 AIMessage 静默进入上下文，下游当作完整答案消费——长输出必须检查 finish 原因与截断标记。
- 把 system 消息当普通消息追加在对话尾部：位置有语义——角色设定进专门位置（或列表头部）。
- 跨模型复用同一 prompt 不做回归：方言漏出点（指令跟随/schema 严格性）必须用评估集把关（[第 12 篇](12-observability-deploy.md)）。

## 8. 小结

- ChatModel 统一接口的目标是把「换模型」从改代码降级为改配置——上层组件全部只依赖接口。
- 消息列表是 LLM 应用的状态：四类消息 + content blocks 是最小词汇表；tool_calls/usage_metadata 是高频字段。
- model profiles 把「能力」数据化：按能力编程（图像/工具/结构化/窗口），分支逻辑可迁移。
- 韧性分三层：传输重试 → 组件重试 → 模型降级；限流在客户端做，账目在流式里也要收。
- 方言统一不住的点（system 位置/schema 严格性/有效窗口/指令风格）是防御性编码与评估的正主。

## 9. 练习

**1.** 接口体检：把你的项目里所有「直接 import 供应商 SDK」的调用点列出来，逐个判断该属于消息层/工具层/结构化层中的哪一层——用 ChatModel 重写后统计「换供应商需要动的文件数」变化。

> [!TIP]
> 思路重写后的验收标准：换供应商只允许动「模型字符串与参数覆盖层」一处。任何仍需改业务文件的调用点，都是方言假设的残留。

**2.** profile 探测器：写一个函数，输入模型列表，输出每个模型的「能力矩阵」（图像输入/工具调用/结构化输出/上下文窗口/最大输出）——再用它实现「给任务自动选最便宜的够用模型」。

> [!TIP]
> 思路选型规则示例：任务需要工具调用 → 过滤掉不支持工具的；需要结构化输出 → 优先原生支持的（省一层校验重试）；在同能力档里按价格排序。矩阵是路由的前提（[第 12 篇](12-observability-deploy.md)的模型分级）。

**3.** 计量对账：跑一个流式任务，手工累积每个 chunk 的 usage_metadata，与供应商后台的账单口径对照——找出不回传/漏算的路径并补上。

> [!TIP]
> 思路对账是成本可观测的地基：常见缺口是流式 usage 未开启与工具调用的隐藏 token（工具结果也进上下文计费）。

**4.** 方言防御演练：选两条业务 prompt，在三家的模型上各跑 10 次，记录行为差异（格式漂移/拒答风格/长度）——把差异点分类到第 6 节的四个防御点，并写出隔离方案。

> [!TIP]
> 思路隔离方案的常见形态：模型特定 prompt 放独立文件并按模型命名；参数覆盖层集中管理。判断标准：换模型时 diff 只出现在隔离层。

**5.** 讨论：「消息列表即状态」的设计让 Agent 的历史、摘要、裁剪都变成对列表的纯函数变换。对照[第 21 篇](../llm/21-agent-architecture.md)的状态设计原则，分析这种设计给「时间旅行调试」（重放历史到任意步）与「多租户隔离」（每个会话独立列表）带来的便利，以及它管不住的隐式状态（缓存/连接/限流器）该怎么治理。

> [!TIP]
> 思路列表状态的自由来自「无隐式状态」；管不住的部分（限流器/连接池/缓存）要靠复用实例与依赖注入收口——可变单例服务于性能，不可变数据服务于正确性，两者分开治理。
