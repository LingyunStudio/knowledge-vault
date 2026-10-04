---
title: 可观测、评估与部署
order: 12
tags: LangSmith, tracing, 评估, 流式, LangGraph Platform, 部署, 成本
summary: LangChain 生态的工程化三件——LangSmith 的 tracing 打通与 traceable 补桩、数据集-实验的评估闭环与 CI 化、面向前端的三层流式（values/updates/messages 与 v3 事件）、部署路线（langgraph dev → LangGraph Platform/自托管/任意容器）与 LangServe 现状、成本与配额的治理。
---

可观测回答「跑得怎么样」，评估回答「改了之后更好吗」，部署回答「跑在哪里」——三者共享同一套底层数据（trace 与评估集）。LLM 应用的特殊性在于：**输出非确定、行为随模型漂移**，所以观测与评估不是可选项，而是日常开发的最小设施（[第 15 篇](../llm/15-evaluation-systems.md)的体系、[第 10 篇](../llm/10-deploy-engineering.md)的工程纪律）。

## 1. LangSmith：三个环境变量打通全链 trace

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=lsv2_...
export LANGSMITH_PROJECT=my-agent-prod
```

```text
打通后自动收集（无需改代码）：
  create_agent 的每步循环（模型调用/工具调用/中间件变换）
  LCEL 链的每个 Runnable 节点（[第 4 篇](04-lcel.md)的 tags/run_name 在这里分组检索）
  每次调用的：输入输出全文 / token 与成本 / 延迟 / 错误 / metadata
自定义函数补桩：@traceable 装饰器——让框架外的业务函数也进同一棵 trace 树
```

trace 的用法分三层：**单例调试**（打开一次失败调用的完整轨迹：每步的输入输出与耗时——[第 28 篇](../llm/28-pitfalls.md)诊断的物证来源）、**聚合看板**（按 tag/metadata 切：错误率、P99 延迟、成本分布）、**质量抽样**（按规则抽样人工标注，喂给评估集）。业务级留痕（订单号/用户 id 进 trace 的 metadata）与[第 7 篇](07-agents.md)的 AuditMiddleware 互补。

## 2. 评估闭环：数据集 → 实验 → CI

```python
from langsmith import Client

client = Client()
client.create_dataset("support-agent-regression")
client.create_examples(
    inputs=[{"question": "怎么开发票？"}],
    outputs=[{"expect_contains": ["发票", "申请"]}],
    dataset_id=...,
)

client.evaluate(
    lambda inputs: agent.invoke(inputs)["messages"][-1].content,  # 被测目标
    data="support-agent-regression",
    evaluators=[correctness_llm_judge, no_hallucination],          # LLM 评判器 + 规则
)
# → 实验页：每次改动（prompt/模型/工具）并排对比指标
```

评估闭环的三步纪律：**建数据集**（真实流量抽样 + 事故案例固化为例——每个线上事故至少变成一条测试）、**跑实验**（任何改动前后并排跑——prompt 的每次修改都是一次发布，[第 3 篇](03-prompt-templates.md)）、**进 CI**（prompt/schema/中间件改动触发回归，指标劣化阻断合并）。评估器设计（LLM 评判器的校准）见[第 15 篇](../llm/15-evaluation-systems.md)。

## 3. 流式工程：给前端的三层供给

```python
# 第一层：values——每超步的完整状态快照（粗粒度，画「进行到哪了」）
for snap in agent.stream(inp, cfg, stream_mode="values"): ...

# 第二层：updates——每步的增量（谁刚执行完、改了什么——画流程进度条）
for upd in agent.stream(inp, cfg, stream_mode="updates"): ...

# 第三层：messages——token 级增量（打字机效果；工具调用块也能流）
async for msg, meta in agent.stream(inp, cfg, stream_mode="messages"): ...
```

三层对应前端的三种 UI 粒度：**进度 → 步骤 → 字符**。选型原则：能用低层满足就不上高层（token 流的传输成本最高）；Agent 的「工具执行中」提示需要 updates 级；1.3 起 `astream_events version="v3"` 提供内容块级的事件流（类型化投影 `run.messages`/`run.values`），程序化消费（审计/回放/多端同步）走它。

## 4. 部署路线：从 dev 到 Platform

```text
① langgraph dev（本地开发）：热重载 + Studio 可视化调试（图上单步/改状态/时间旅行）
② LangGraph Platform（托管）：
   耐久执行（崩溃恢复/长时间任务不丢）、interrupt 的等待语义（人审挂起不占进程）、
   定时任务（Cron）、Studio 远程调试、API/鉴权/伸缩开箱即用
③ 自托管 langgraph server：同样的运行时，跑在自己的 K8s（数据不出域）
④ 任意容器：FastAPI + 应用内建 Agent——最自由，interrupt/恢复语义要自建
```

选型按三个约束走：**数据边界**（数据不出域 → 自托管）、**interrupt 需求**（人审挂起是持久化语义——Platform/自托管 server 天然支持，自建要接 checkpointer 的活）、**团队运维能力**。LangServe 的现状说明：官方部署重心已转向 LangGraph Platform，LangServe 进入维护态——新项目直接按 ②③④ 选。部署的通用纪律（健康检查/灰度/回滚）见[第 10 篇](../llm/10-deploy-engineering.md)。

## 5. 成本与配额：让钱可归因

```text
归因维度（进 metadata/tag，一路带到 trace）：
  用户/租户 → 按租户出账；功能/版本 → 功能 ROI 与灰度对比；模型 → 供应商配额治理
三层省钱旋钮（按性价比排序）：
  ① 缓存与提示词缓存（稳定前缀，[第 3 篇](03-prompt-templates.md)）
  ② 模型分级路由（简单任务小模型——profile 矩阵 + 任务分类，[第 2 篇](02-models-messages.md)练习 2）
  ③ 上下文治理（摘要/裁剪/工具结果限量——[第 11 篇](11-memory.md)、[第 6 篇](06-tools.md)）
配额治理：客户端限流（[第 2 篇](02-models-messages.md)）+ 退避重试 + 多供应商 fallback（[第 4 篇](04-lcel.md)）
```

成本可观测的检验标准：**能回答「上个月某租户的 Agent 花了多少钱、花在哪一步」**——回答不了的观测体系在成本事故面前等于裸奔。

## 6. 陷阱清单

- 观测只开不配（无 tag/metadata 纪律）：trace 成海洋，检索归因两难——维度设计先行（租户/版本/功能）。
- 自定义函数不补桩：trace 树断在业务层，LangSmith 里看不到关键一跳——@traceable 补齐。
- 评估集只有 happy path：长尾与事故案例才是回归的主战场——事故固化为例。
- LLM 评判器不校准直接信：评判器本身的偏差要人工对拍（[第 15 篇](../llm/15-evaluation-systems.md)）。
- interrupt 场景用了不支持的部署形态（自建容器无人审挂起语义）：人审变成「轮询数据库」的土法——选型时先对齐需求矩阵。
- 流式供给错层（给打字机配 values 层）：前端体验与带宽双输——UI 粒度对齐供给层。
- 成本无归因维度：月底账单只有总数——归因字段是设计期的事，事后补不回来。

## 7. 小结

- 三个环境变量打通 LangSmith trace；@traceable 把业务函数补进同一棵树；trace 的三层用法（单例/聚合/抽样）各配一个场景。
- 评估闭环三步：数据集（含事故案例）→ 实验并排对比 → CI 阻断劣化——prompt/schema 改动全部过闸。
- 流式三层对三种 UI 粒度：values（进度）/updates（步骤）/messages（字符）；程序化消费走 v3 事件流。
- 部署按数据边界与 interrupt 需求选：Platform（托管）/ 自托管 server（不出域）/ 任意容器（自建恢复语义）；LangServe 已维护态。
- 成本治理的核心是归因维度（设计期埋好）+ 三个省钱旋钮（缓存 → 分级路由 → 上下文治理）。

## 8. 练习

**1.** trace 补全：给一个现有 Agent 应用接 LangSmith，找出 trace 树的断点（业务函数/自写工具不进树），用 @traceable 补桩——补完后重放一次历史故障，验证「一棵树讲完整个故事」。

> [!TIP]
> 思路常见断点：自写的数据库访问、外部 API 封装、后处理函数。补桩的粒度按「调试时会想看它输入输出」决定——不是所有函数都值得进树。

**2.** 事故回归化：复盘你们最近一次 LLM 线上问题（或构造一个：检索错块导致答案错误），把它固化成评估集 example + 评估器——验证「修复前后」在该条上的指标变化。

> [!TIP]
> 思路固化时把「当时的完整输入」原样保存（包括当时的检索内容）——上下文丢失会让 example 复现不出问题。事故案例是评估集里最有价值的部分。

**3.** 三层流式实战：给同一个 Agent 分别实现三层的 SSE 接口，前端做一个展示面板（同时渲染三层）——测量各层的事件量与带宽，总结「哪类 UI 用哪层」的团队规范。

> [!TIP]
> 思路实测常发现 updates 层已经够 80% 的 UI 需求（步骤进度 + 每步摘要），messages 层只给最终回答——「混合供给」（外层 updates + 最终回答 messages）是性价比最高的形态。

**4.** 部署选型演练：给定三个虚构需求（A：医院内网，数据绝不出域，有人审环节；B：初创 SaaS，3 人团队要快速上线；C：已有成熟 K8s 体系的电商），分别为它们出部署方案（含 checkpointer 存储、interrupt 语义、伸缩与灾备）。

> [!TIP]
> 思路A 走自托管 server + Postgres checkpointer（人审挂起要持久化语义）；B 走 Platform（运维外包换速度）；C 走自建容器但要评估「interrupt 恢复语义自建的成本」——多数团队会因此回到 server 形态。

**5.** 讨论：「评估进 CI」与软件测试的根本差异在于「断言是概率性的」（[ai 篇](../ai/11-pitfalls.md)练习 6 的延伸）。从「指标的噪声处理（多次采样/方差报告）」「阈值的设定（谁说了算）」「失败的处理（阻断 vs 告警）」三个角度，设计一套「LLM 回归测试」的 CI 规范。

> [!TIP]
> 思路噪声处理的常用件：每个 example 跑 k 次取多数/均值、报告带置信区间、阈值设「劣化超过 n 倍标准差」而非固定值。失败处理分级：硬断言（结构/安全）阻断，软指标（质量分）告警人工审——把概率断言的可信度分层。
