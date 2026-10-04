---
title: 定位与全景：LangChain 1.x 的地图
order: 1
tags: LangChain, LangGraph, 生态, 版本策略, 包结构
summary: LangChain 1.x 的定位收缩与包地图——langchain-core/langchain/langchain-classic/合作包的分工、LangGraph/LangSmith/Platform 的生态四件套、1.0→1.4 的演化时间线（model profiles/tool extras/MCP 内建）、版本升级纪律，以及「什么时候不用框架」的选型三问。
---

LangChain 是 LLM 应用层最广为人知的脚手架，但它最容易被误用的地方恰恰是「以为它什么都是」。1.0（2025-10）之后的 LangChain 做了一次彻底的定位收缩：**把运行时交给 LangGraph、把旧链移进 langchain-classic、把集成交给合作包、自己专注「Agent 运行时 + 组件标准」**。本篇给地图——包结构、生态边界、版本演化与选型判断；后续各篇再逐层深入。

## 1. 为什么需要框架：方言、胶水与观测

裸写供应商 SDK 会在三处持续付费：

```text
① 方言税：每换一家模型商，消息格式/工具调用/流式协议全部重写
② 胶水税：加载→切分→嵌入→检索→生成的每个环节都要自己接
③ 观测税：没有统一的 trace，「输出不稳定」只能靠 print 猜（[第 28 篇](../llm/28-pitfalls.md)）
```

框架的价值 = 把这三层抽象掉；框架的风险 = **它替你猜的抽象，猜对是杠杆、猜错是枷锁**（[框架生态](../llm/27-frameworks-ecosystem.md)的三问）。LangChain 1.x 的设计取向是「薄核心 + 可逃逸」：任何组件都能换成自定义函数，任何抽象层都能下穿到 LangGraph——逃生通道是一等公民。

## 2. 包地图：五层结构与 import 心法

```text
langchain-core        基础抽象：Runnable/消息/Prompt 模板/工具 schema/向量库接口
langchain             高层运行时：create_agent、中间件、MCP 适配（1.4 起）、init_chat_model
langchain-community   社区集成大全：Loader/向量库/检索器（广度优先，质量参差）
langchain-classic     0.x 旧物安放处：LLMChain/AgentExecutor/旧检索链（维护态，勿新用）
langchain-openai 等合作包  每家供应商一个包：langchain-anthropic/langchain-qdrant/…
```

| 包              | 装什么              | 使用纪律                  |
| -------------- | ---------------- | --------------------- |
| langchain-core | 接口与最小实现（无供应商依赖）  | 稳定层，业务代码优先依赖这里的类型     |
| langchain      | Agent 运行时与高层入口   | `create_agent` 是标准起点  |
| 合作包            | 单一供应商的模型/向量库/加载器 | 按需安装，显式 pin 版本        |
| community      | 长尾集成的洪流          | 用前查维护状态，关键路径慎入        |
| classic        | 0.x 兼容层          | 只为存量代码存在，新代码禁止 import |

**import 心法：类型从 core 拿、入口从 langchain 拿、实现从合作包拿**——业务逻辑 import 的类型层越低，「换框架/换供应商」的逃生通道越宽（[第 27 篇](../llm/27-frameworks-ecosystem.md)的锁定信号清单）。从 classic 里 import 旧 API 是 1.x 时代最常见的代码异味。

## 3. 生态四件套：各管一层

```text
LangChain      组件标准 + Agent 运行时（本板块主角）
LangGraph      状态机运行时：持久化/中断恢复/时间旅行（LTS 承诺，见 [第 10 篇](10-langgraph.md)）
LangSmith      可观测与评估平台：tracing/数据集/实验（见 [第 12 篇](12-observability-deploy.md)）
LangGraph Platform  部署层：耐久执行/定时任务/Studio 调试（见 [第 12 篇](12-observability-deploy.md)）
deepagents     预制「深度 Agent」脚手架：文件系统/子 Agent/TodoList，建在中间件上（见 [第 7 篇](07-agents.md)）
```

分层读法：**LangChain 决定「用什么组件组装 Agent」，LangGraph 决定「控制流怎么走」，LangSmith 回答「跑得怎么样」，Platform 解决「跑在哪里」**。四件套可独立替换——观测换 OTel、部署换自托管容器，都不影响前两层，这是 1.x 收缩后留下的解耦红利。

## 4. 1.0→1.4 演化时间线：API 变在了哪里

| 版本            | 时间      | 关键变化                                              |
| ------------- | ------- | ------------------------------------------------- |
| langchain 1.0 | 2025-10 | 包收缩；`create_agent` 取代旧 AgentExecutor；旧链移入 classic |
| 1.1           | 2025-11 | model profiles（能力指纹）；ProviderStrategy 推断；重试中间件    |
| 1.2           | 2025-12 | 工具 extras（供应商专属能力）；response\_format 严格模式          |
| 1.3           | 2026-05 | stream\_events/astream\_events 支持 version="v3"    |
| 1.4           | 2026-09 | MCP 内建（`langchain.mcp`，beta）；elicit 融合 interrupt  |
| langgraph 1.1 | 2026-03 | 类型安全流（StreamPart/GraphOutput）；invoke 自动转 Pydantic |
| langgraph 1.2 | 2026-05 | DeltaChannel；节点超时/错误补偿/优雅停机；事件流 v3 beta           |

读表的三个结论：**① 1.x 的演化方向是「Agent 运行时加深」而非「组件再加宽」**——新能力几乎全落在 create\_agent 与 LangGraph 的执行语义上；**② LangGraph 1.x 带 LTS 承诺**（2.0 前无破坏性变更），是生态的稳定底座；**③ 网上 0.x 教程大面积过期**——看到 `LLMChain`/`AgentExecutor`/`ConversationChain` 直接判废，对照[迁移审查](13-pitfalls.md)。

## 5. 版本升级纪律：锁、演、退

```text
锁：requirements 里 pin 到次版本（langchain>=1.4,<1.5）——minor 也可能带行为微调
演：升级前读 changelog；beta 特性（如 1.4 的 MCP）会抛 LangChainBetaWarning——
    把「警告清零」作为 CI 的一部分，避免 beta 依赖悄悄变成生产依赖
退：任何抽象层都有直连出口——模型可退到供应商 SDK、Agent 可退到手写 LangGraph 循环、
    LCEL 链可退到 RunnableLambda 纯函数（[第 4 篇](04-lcel.md)）
```

升级的演练法与「框架的半衰期」意识来自[第 27 篇](../llm/27-frameworks-ecosystem.md)：**投资在可迁移的核心逻辑（Prompt、Schema、工具语义、评估集），框架 API 只出现在编排边界**。

## 6. 什么时候不用 LangChain

```text
不用清单：
- 单次模型调用（一个 http 请求能解决的事，不要先建一个宇宙）
- 固定不变的简单管道（三步以内且不会换供应商——直写更可调试）
- 极致性能敏感的核心路径（框架层的间接调用有开销与调试成本）
用它的信号：
- 要跨多家模型供应商（方言税 > 学习成本）
- 要 Agent/RAG/工具调用的完整栈（胶水税 > 学习成本）
- 团队需要统一的 trace 与评估设施（观测税 > 学习成本）
```

判断的完整三问在[框架生态](../llm/27-frameworks-ecosystem.md)：这层复杂度在你项目里真实存在吗？抽象边界与需求重合吗？逃生通道在哪里？——**先裸写后上框架是常态路径**：需求被裸写暴露清楚之后，才知道要框架的哪一层。

## 7. 陷阱清单

- 从 langchain-classic import 旧 API（LLMChain/AgentExecutor）：1.x 时代的新代码禁入；见到先查迁移指南。
- 拿 0.x 教程当 1.x 用：消息模型/结构化输出/Agent 入口全变了——以官方 1.x 文档为准。
- 没装合作包就调模型（`pip install langchain` 不含 langchain-openai）：按供应商显式安装。
- community 包当全家桶（隐式拖入几十个依赖）：按需 import + 依赖审计。
- 把 LangChain 当 LangGraph 用反：组件组装在 langchain，控制流在 langgraph——分层错了会绕远路。
- 版本不锁或锁成浮动 major：1.x 内的 minor 微调 + beta 警告都要进 CI 视野。
- 依赖 beta 特性无预案：BetaWarning 是「随时会变」的官方声明，关键路径给降级出口。

## 8. 小结

- 1.x 的定位收缩：运行时交 LangGraph、旧链入 classic、集成入合作包——LangChain 自己是「组件标准 + Agent 运行时」。
- import 心法：类型从 core、入口从 langchain、实现从合作包——依赖层越低逃生通道越宽。
- 生态四件套各管一层（组件/控制流/观测/部署），且每一层可独立替换。
- 演化时间线的读法：1.x 在加深 Agent 运行时（profiles/extras/MCP），LangGraph 是 LTS 底座；0.x 教程大面积过期。
- 选型三问先行：复杂度真实存在、抽象边界重合、逃生通道可达——否则直连供应商 SDK。

## 9. 练习

**1.** 包地图考古：在一个真实项目（或 pip 下载的示例仓库）里 grep 所有 `from langchain…import`，按五层包归类统计——找出 import 层错位的条目（业务代码依赖 classic/community 类型）并给出下沉或上移方案。

> [!TIP]
> 思路统计的判定规则：类型注解里出现 community/classic 类型 = 锁定信号；只出现 core 类型 = 可逃生。改法通常是「函数签名换 core 类型，实现留合作包」。

**2.** 方言税实测：用「裸 SDK」分别对两家供应商实现「工具调用 + 流式 + 结构化输出」三件套，再用 LangChain 实现同一功能——对比两份代码的行数与「换供应商」的改动面，量化第 1 节的方言税。

> [!TIP]
> 思路量化口径：改动面用 diff 行数统计。结论通常不是「框架代码更少」而是「框架里换供应商 = 改一个字符串」——这 就是方言税的定价。

**3.** 升级演练：写一个小脚本同时用到 create\_agent 与 MCP 适配（beta），观察 LangChainBetaWarning 的触发点；把「警告清零」写成一条 CI 检查，并设计 beta 依赖的降级出口（本地实现替换 MCP 工具）。

> [!TIP]
> 思路降级出口的形态：MCP 工具与本地 @tool 实现「同 schema、同名字」，用一个开关决定工具来源——出口的可编译性是检验解耦的标准。

**4.** 框架三问体检：对你（或身边）的一个 LLM 项目跑[第 27 篇](../llm/27-frameworks-ecosystem.md)的三问与锁定信号清单，输出「继续用框架/退到裸 SDK/分层直写」的结论与证据。

> [!TIP]
> 思路最常见的结论是「保留观测与组件层、退掉编排层」——框架的价值分布不均匀，逐层判决比整体判决更贴近真实成本。

**5.** 讨论：LangChain 1.x 把 LLMChain 这类「链」全部废弃、只留 LCEL 与 Agent——「链」的消失说明了什么？从「抽象的正确性（链的固定拓扑 vs 需求的多样控制流）」与「模型能力增长（function calling 原生化后链的存在理由）」两个角度分析，并对照[第 27 篇](../llm/27-frameworks-ecosystem.md)练习 6 的「框架半衰期」给出你自己的抽象投资准则。

> [!TIP]
> 思路链的错误在「把控制流焊死在抽象里」——当模型 API 原生支持工具调用与结构化输出后，链的中间层只剩翻译税。投资准则的候选答案：抽象「协议与观测」（变化慢），原生处理「控制流」（变化快）。
