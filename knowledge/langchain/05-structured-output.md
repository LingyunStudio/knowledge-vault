---
title: 结构化输出：从自由文本到受约束的数据
order: 5
tags: with_structured_output, ProviderStrategy, ToolStrategy, Pydantic, schema 设计, 解析重试
summary: 结构化输出的完整决策链——with_structured_output 的入口语义、ProviderStrategy 与 ToolStrategy 的两种约束机制对比、schema 设计学（描述即提示/扁平优先/枚举收口）、校验与解析重试环、Agent 里 response_format 的用法，以及 json_mode 的严格性边界。
---

LLM 的原生输出是自由文本，而程序的边界处需要数据——这条缝隙是 LLM 应用事故的高发区。LangChain 的 `with_structured_output` 把「约束 + 解析 + 校验」打包成一个调用；但**结构化输出的可靠性由三层共同决定：约束机制（怎么逼模型）、schema 设计（怎么帮模型）、校验重试（怎么兜底）**。本篇按这三层展开，理论背景见[约束解码](../llm/14-structured-output.md)。

## 1. 入口语义：with_structured_output

```python
from pydantic import BaseModel, Field

class Weather(BaseModel):
    city: str = Field(description="城市名，中文")
    temperature: float = Field(description="摄氏度")
    condition: str = Field(description="天气现象，如 晴/多云/小雨")

llm = init_chat_model("openai:gpt-5.4-mini")
structured_llm = llm.with_structured_output(Weather)

weather = structured_llm.invoke("北京今天多少度？")   # 直接返回 Weather 实例
print(weather.temperature)                           # 不再需要手写解析

raw_pair = llm.with_structured_output(Weather, include_raw=True).invoke("……")
# {"raw": AIMessage, "parsed": Weather | None, "parsing_error": str | None}
```

入口把三件事变成一步：**约束**（把 schema 交给模型）、**解析**（把文本/工具调用转成对象）、**校验**（Pydantic 类型检查）。`include_raw=True` 是调试开关——拿到原始消息才能看清「模型到底说了什么」（解析失败的第一证据）。

## 2. 两种约束机制：ProviderStrategy 与 ToolStrategy

| 维度           | ProviderStrategy（原生结构化输出）        | ToolStrategy（工具调用式）                    |
| ------------ | --------------------------------- | --------------------------------------- |
| 机制           | 把 JSON Schema 直接交给模型的输出约束层        | 把 schema 包成一个工具，靠「模型选择调用它」触发          |
| 严格性          | 最高（供应商端 schema 强制，1.2 起支持严格模式）    | 取决于工具调用的强制程度（可被模型「不调用」绕过）             |
| 供应商支持        | 部分模型支持（能力查询走 [profile](02-models-messages.md)） | 几乎所有支持 function calling 的模型             |
| 适用           | 独立的结构化问答、高可靠性抽取                  | Agent 流程中「输出即工具参数」、需要多 schema 切换         |

```python
from langchain.agents.structured_output import ProviderStrategy, ToolStrategy

# 1.1 起：框架按 model.profile 自动推断可用策略——ProviderStrategy 可用时优先
structured = llm.with_structured_output(Weather)          # 自动选路
forced = llm.with_structured_output(Weather, method=ProviderStrategy(Weather))  # 显式指定
```

选型口诀：**能用原生就用原生（约束在供应商端落地，模型的「自由度」被真正封死），工具式作为通用兜底**。自动推断不等于免检——关键路径显式指定策略并写进测试，避免换模型后策略静默降级。

## 3. Schema 设计学：帮模型把「自由度」交出来

```python
class Ticket(BaseModel):
    severity: str = Field(description="严重级别", enum=["P0", "P1", "P2", "P3"])  # 枚举收口
    component: str = Field(description="所属组件", enum=["api", "db", "web"])      # 受控词表
    summary: str = Field(description="一句话概述，不超过 30 字")                    # 长度引导
    repro_steps: list[str] = Field(description="复现步骤；无法给出时留空列表")        # 空值语义显式化
```

schema 即 prompt 的延长线（[第 3 篇](03-prompt-templates.md)）：**每个 description 都是给模型的一次微指令，每个 enum 都是一次可能性收口**。设计法则：字段扁平优先（深嵌套是解析与校验错误的重灾区）；枚举代替自由文本（受控词表）；Optional 要显式（「可能没有」直接写进类型与描述，别让模型猜）；名字用业务语言（`component` 优于 `field3`）。反面教材与理论边界见[第 14 篇](../llm/14-structured-output.md)——schema 约束的是「形式」，**内容正确性仍要靠评估把关**。

## 4. 校验与重试环：把错误喂回去

```python
from pydantic import BaseModel, field_validator

class Report(BaseModel):
    score: float
    @field_validator("score")
    @classmethod
    def in_range(cls, v):
        if not 0 <= v <= 10:
            raise ValueError("score 必须在 0~10")
        return v

# 重试环：解析/校验失败 → 错误信息拼回 prompt → 再来一次（有限次数）
def parse_with_feedback(chain, text, attempts=2):
    err = None
    for _ in range(attempts):
        raw = chain.invoke({"text": text, "error": err or "无"})
        try:
            return Report.model_validate_json(raw)
        except ValidationError as e:
            err = str(e)          # 错误即反馈——下一轮模型知道自己错哪
    raise OutputParseError(f"重试 {attempts} 次仍失败：{err}")
```

校验分两层：**语法层**（可解析、字段齐）框架已兜住；**语义层**（值域/交叉约束/业务规则）必须自己写 validator——validator 的错误信息同时是「给模型的修复指令」，写得越具体，重试环的成功率越高。重试是兜底不是保险丝：**attempts 有限、失败路径要显式**（降级到人工或返回错误），无限重试只是把故障延迟放大。

## 5. Agent 里的结构化：response_format 与 structured_response

```python
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy

agent = create_agent(
    "openai:gpt-5.4-mini",
    tools=[weather_tool],
    response_format=ToolStrategy(Weather, handle_errors=True),  # 解析错误的兜底策略
)
result = agent.invoke({"messages": [{"role": "user", "content": "北京天气如何？"}]})
weather = result["structured_response"]    # 结构化结果单独放，不混在消息里
```

Agent 的结构化输出有一个独有复杂度：**输出发生在循环结束处，而循环中的工具调用本身也走「工具式结构化」**——`ToolStrategy` 用一个专用工具承载最终 schema，与业务工具区分。`handle_errors` 决定解析失败时「回喂重试」还是「返回错误」；高可靠场景给 `structured_response` 上加一层业务 validator（第 4 节的手法直接搬过来）。

## 6. 陷阱清单

- 信「结构对」多于「内容对」：schema 只封形式——内容幻觉要靠评估与溯源抓（[第 9 篇](09-rag.md)的引用要求）。
- 深嵌套大 schema 一次到位：先扁平跑通，嵌套逐层加——每加一层重跑评估集。
- enum 漏值/值表漂移：模型产出的枚举值与下游系统词表不同步——词表单一来源，schema 从它生成。
- 解析失败无限重试或静默吞掉：attempts 上限 + 失败显式路径，重试必须进 trace（[第 12 篇](12-observability-deploy.md)）。
- 换模型后策略静默降级（原生 → 工具式）：profile 变了自动推断就变了——关键路径显式指定策略。
- description 写成占位符（"the field"）：那是模型唯一能看到的字段语义——描述即微指令。
- 把 json_mode 当严格约束：json_mode 只保证「是合法 JSON」，不保证「符合你的 schema」——需要严格走 ProviderStrategy。

## 7. 小结

- `with_structured_output` 打包三件事：约束、解析、校验；include_raw 是解析失败的第一调试开关。
- 两种约束机制：ProviderStrategy 严格但需供应商支持（profile 可查），ToolStrategy 通用但可被绕过——关键路径显式选。
- schema 即 prompt 的延长线：description 是微指令、enum 是收口、扁平优先、Optional 显式。
- 语义校验自己写，validator 的错误信息是给模型的修复指令；重试环有限次数、失败显式。
- Agent 的 response_format 与循环内工具调用是两套结构化，ToolStrategy 专管终点；结构化结果走 structured_response 通道。

## 8. 练习

**1.** 策略对照实验：同一抽取任务分别用 ProviderStrategy 与 ToolStrategy 跑 100 次（同一模型），统计 schema 违规率与字段幻觉率——再换一个不支持原生输出的模型重跑，验证 profile 推断的行为。

> [!TIP]
> 思路区分两类错误：解析错误（结构不合法）与内容错误（结构对但值错）——策略差异主要影响前者；后者靠 description 与评估改善。这正是「约束封形式」的证据。

**2.** schema 演进演练：把一个扁平 schema 逐步加深（对象嵌对象、数组套对象），每加一层统计解析失败率——找出你的模型 + 策略组合的「嵌套深度红线」，写成团队规范。

> [!TIP]
> 思路红线因供应商而异（这就是 profile 与评估的意义）。常见缓解：把深层嵌套拆成多步抽取（先抽主对象，再按 id 抽子对象）——用流程换深度。

**3.** 重试环工程化：给第 4 节的重试环补上「错误分类统计」（schema 违规/值域违规/字段缺失）与 trace 埋点——跑一周真实流量，用统计结果反过来修 schema（加 enum/改描述）。

> [!TIP]
> 思路重试统计是 schema 质量的仪表盘：某字段重试率高 = description 写得含糊或约束缺失。修复动作优先落在 schema 而不是加大重试次数。

**4.** 下游契约测试：写一个「schema 单一来源」脚本——从下游系统的词表/类型定义生成 Pydantic schema（enum 与类型自动对齐），并加一个 CI 检查防止两边漂移。

> [!TIP]
> 思路漂移检查的本质是「词表的唯一真源」：enum 改动只允许出现在源头定义处，schema 与下游校验都是从产物——人工同步两个词表是事故预定。

**5.** 讨论：「结构化输出把 LLM 变成了 API」的边界在哪里？对照[约束解码](../llm/14-structured-output.md)的机制分析：schema 能保证的形式正确性为什么不能保证抽取质量？从「训练分布与 schema 的对齐」「形式约束对注意力的挤占」两个角度，给出「哪些任务值得上结构化、哪些任务该留自由文本」的判断框架。

> [!TIP]
> 思路适合结构化的：输出域封闭（分类/抽取/打分）、字段间独立性强。留自由文本的：推理链本身是产物的任务（写作/方案）——强行结构化会把「思考空间」压扁。混合形态：先自由推理再结构化收口（两段式），兼顾质量与可用性。
