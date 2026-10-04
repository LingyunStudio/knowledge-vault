---
title: LangGraph：状态机、持久化与流程控制
order: 10
tags: LangGraph, StateGraph, reducer, checkpointer, interrupt, 时间旅行, 优雅停机
summary: LangGraph 1.x 的控制流全景——状态与 reducer 的增量更新语义、图的构建与条件路由、Send 扇出与 Command 合并路由、checkpointer 持久化与时间旅行、interrupt 与人工介入、1.1 的类型安全流与 1.2 的工程化四件（DeltaChannel/节点超时/错误补偿/优雅停机），以及「何时该下到图」的判断。
---

create_agent 把「标准 Agent 循环」封装好了；当你需要**非标准拓扑**（多角色协作、并行分支、精确审批点、长事务补偿）时，下到 LangGraph 手写控制流。LangGraph 的核心模型是三件事：**状态机（显式状态 + 节点变换）、超步执行（检查点持久化）、中断恢复（时间旅行）**。它从 1.0 起是 LTS——生态的稳定底座（[第 1 篇](01-why-langchain.md)）。

## 1. 状态与 reducer：增量更新的语义

```python
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]   # reducer：声明「怎么合并」
    draft: str                                # 无 reducer：后写覆盖

def node_a(state: State):
    return {"draft": "初稿", "messages": [AIMessage("A 完成")]}
    # 返回值是增量（delta），不是全量状态——框架用 reducer 合并进全局状态
```

reducer 是图的状态管理核心：**每个键自带合并策略**——`add_messages` 追加消息（对话的天然语义）、`operator.add` 拼接列表、自定义函数做任意合并。省略 reducer = 覆盖语义。状态设计的纪律与[第 21 篇](../llm/21-agent-architecture.md)一致：**状态里放「后续节点都要读的东西」，其余走消息流**——状态膨胀是图复杂度失控的第一源头。

## 2. 构建与路由：边、条件边、Command

```python
from langgraph.graph import StateGraph, START, END

g = StateGraph(State)
g.add_node("draft", draft_node)
g.add_node("review", review_node)
g.add_node("revise", revise_node)

g.add_edge(START, "draft")
g.add_edge("draft", "review")
g.add_conditional_edges("review", lambda s: "revise" if s["needs_fix"] else END)  # 动态路由
g.add_edge("revise", "review")            # 回边 = 循环（有界：靠状态判断终止）
graph = g.compile()

# Command：路由 + 状态更新一步完成（节点内部自己决定去向）
from langgraph.types import Command
def review_node(state) -> Command:
    return Command(update={"needs_fix": True}, goto="revise")
```

图的三个路由原语：**普通边**（固定流向）、**条件边**（运行时函数决定去向）、**Command**（节点把更新与去向一起返回）。条件边与 Command 的分工：前者把路由逻辑集中在「边层」（拓扑一眼可见），后者把路由权交给节点（局部性更好）——**同一张图里混用要克制**，路由逻辑散落两处是可读性杀手。

## 3. Send 扇出与并行：map-reduce 的图形态

```python
from langgraph.types import Send

def fanout(state) -> list[Send]:                     # 条件边里发 Send：动态扇出
    return [Send("worker", {"task": t}) for t in state["tasks"]]

g.add_conditional_edges("planner", fanout, ["worker"])
g.add_node("worker", worker_node)                    # 每个 Send 一份独立状态分支
g.add_edge("worker", "aggregator")                   # 汇聚（reducer 合并各分支产出）
```

`Send` 解决「扇出数量运行时才知道」的场景（每个文档一个分支、每个子任务一个分支）——分支各自持有独立状态、并行执行、在汇聚点用 reducer 合并。对照多 Agent 拓扑（[第 21 篇](../llm/21-agent-architecture.md)）：监督者模式 = planner + fanout + 汇聚；这是框架层的「多智能体」原语，不需要另买概念。

## 4. checkpointer：每一步都落盘的执行模型

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.sqlite import SqliteSaver   # 生产换 PostgresSaver

graph = g.compile(checkpointer=SqliteSaver.from_conn_string("runs.db"))
cfg = {"configurable": {"thread_id": "order-42"}}     # thread = 一次会话的持久化边界
graph.invoke({"messages": [...]}, cfg)

graph.get_state(cfg)            # 当前快照：状态 + 下一步该执行的节点
list(graph.get_state_history(cfg))   # 全部历史检查点 → 时间旅行的原料
```

checkpointer 改变的是执行语义：**每个超步结束都存检查点**——崩溃后从检查点恢复、同一 thread_id 重入即续跑（多轮会话的持久化基础，[第 11 篇](11-memory.md)）、随时回放任意历史状态（时间旅行调试）。生产的存储选型与[数据库](../database/08-advanced-sql.md)选型同理：InMemory 测试、SQLite 单机、Postgres 多副本。

## 5. interrupt 与恢复：人工介入的正确姿势

```python
from langgraph.types import interrupt, Command

def approve_node(state):
    decision = interrupt({                       # 抛出中断：执行暂停、检查点已存
        "question": "这份对外回复要发吗？",
        "draft": state["draft"],
    })
    return {"approved": decision["action"] == "approve"}

# 应用侧（人审后恢复执行）：
graph.invoke(Command(resume={"action": "approve"}), cfg)   # 同一 thread_id 续跑
```

`interrupt` 是人机协作（HITL）的图级原语：**暂停点显式写在图上**，恢复时带 `Command(resume=...)` 从断点继续——不是「人为停一下进程」，而是持久化语义的一部分。它与 create_agent 审批中间件（[第 7 篇](07-agents.md)）的关系：中间件把 interrupt 包成了工具级审批策略；图级 interrupt 更通用（任意节点、任意负载，如 elicitation 的透传，[第 8 篇](08-mcp.md)）。

## 6. 1.1/1.2 的工程化：类型、体积、超时、补偿、停机

```python
# ① 类型安全流（1.1）：version="v2" 统一 StreamPart；invoke 返回 GraphOutput
for part in graph.stream(input, cfg, stream_mode="values", version="v2"): ...
out = graph.invoke(input, cfg)   # GraphOutput：.value 状态 / .interrupts 中断信息

# ② DeltaChannel（1.2 beta）：通道只存每步增量，检查点体积随步数线性可控
from langgraph.channels import DeltaChannel      # snapshot_frequency=K 平衡读延迟

# ③ 节点超时与错误补偿（1.2）：
def fragile_node(state): ...

g.add_node("fragile", fragile_node,
           timeout=TimeoutPolicy(run_timeout=30, idle_timeout=10),  # 节点级超时
           error_handler=lambda st, e: Command(goto="compensate",  # 重试穷尽后补偿
                                               update={"refund": st["order_id"]}))
```

```python
# ④ 优雅停机（1.2）：长任务要停时「跑完当前超步再停」，存下可恢复检查点
control.request_drain()      # → GraphDrained：优雅结束，随时 resume
```

五件套各治一种长任务生产病：**类型安全流**治「事件解析靠猜」、**DeltaChannel** 治「长会话检查点膨胀」、**超时**治「单节点挂死拖垮全图」、**error_handler 补偿**治「半途失败的脏状态」（Saga 模式，[第 21 篇](../llm/21-agent-architecture.md)的长事务）、**优雅停机**治「发布时杀进程丢进度」。注意超时与 error_handler 目前限于 Python 异步节点。

## 7. 陷阱清单

- 状态键无 reducer 却放列表：每次更新整列表被覆盖（丢数据）——「累积语义」的键必须配 reducer。
- 回边无终止条件或终止条件藏在节点里：无限循环打到 recursion_limit 才暴雷——循环边界要显式。
- 状态当消息历史用（业务数据全塞 messages）：上下文与业务状态混淆——分开建模（第 1 节纪律）。
- 检查点存了不可序列化的对象（连接/句柄）：恢复时报错或半残——状态必须可序列化。
- interrupt 后用新 thread_id 恢复：断点找不到——恢复必须同 thread_id（检查点的定位键）。
- 长会话不做检查点治理（DeltaChannel/摘要）：存储随轮次线性膨胀、恢复越来越慢。
- 补偿逻辑（Saga）事后补写：半途失败的脏状态是设计期就要画进图里的节点。

## 8. 小结

- LangGraph 的三件核心：状态机（显式状态 + reducer 增量合并）、超步执行（每步落检查点）、中断恢复（interrupt + Command resume + 时间旅行）。
- 路由三原语：普通边（固定）、条件边（边层动态）、Command（节点自决）——路由逻辑集中一处是可读性纪律。
- Send 是运行时扇出的原语：监督者/多 Agent 拓扑的框架层实现。
- checkpointer 让执行具有持久化语义：thread_id 是会话边界，恢复与时间旅行都靠它。
- HITL 的图级原语 interrupt：暂停点显式入图、恢复同 thread、负载任意——比审批中间件更通用。
- 1.1/1.2 的工程化五件套对准长任务生产病：类型流/检查点体积/超时/补偿/优雅停机。

## 9. 练习

**1.** 图版重写：把[第 7 篇](07-agents.md)的某个 create_agent 应用改写成手写图（模型节点 + 工具节点 + 条件边），对齐原行为——对比两版代码的「拓扑可见性」（能不能一眼画出流程图）与扩展成本（加一个并行分支分别要改哪里）。

> [!TIP]
> 思路对比结论通常是：标准循环用 create_agent（少写轮子），非标拓扑用图（拓扑是资产不是负担）——「改写练习」的价值是把这条界线变成手感。

**2.** 时间旅行调试：给一张含回边的图跑一次失败任务，用 get_state_history 回放到失败前的检查点，修改该步状态后重放——记录这套调试流与「改 prompt 重跑全程」相比省了多少时间。

> [!TIP]
> 思路时间旅行的价值公式：任务越贵（步数多/工具慢/有真实副作用），回放节省越大。副作用型任务（已发邮件）必须回放而不是重跑——这是它不可替代的场景。

**3.** Saga 补偿设计：设计一个「下单 Agent 图」（查库存→锁库存→扣款→发货），给每个有副作用的节点设计补偿节点，用 error_handler 接线——构造「扣款成功但发货失败」的用例，验证状态最终一致。

> [!TIP]
> 思路补偿的设计顺序与执行顺序相反（发货失败→退扣款→解锁库存）——补偿链要画进图里并在评估时演练，而不是事故后现想。幂等键是补偿可重入的前提（[第 6 篇](06-tools.md)）。

**4.** 检查点体检：跑一个 100+ 超步的长任务，统计每步检查点体积与恢复耗时；再切换 DeltaChannel（beta）重跑对比——得出你场景下 snapshot_frequency 的取值建议。

> [!TIP]
> 思路体积的大头通常是 messages 通道（全量累积）——DeltaChannel 之外的另一路治理是消息本身摘要化（[第 11 篇](11-memory.md)）；两条路正交，可叠加。

**5.** 讨论：「图」与「Agent 循环」的关系像[第 21 篇](../llm/21-agent-architecture.md)说的 Workflow 与 Agent——前者确定性优先、后者自主性优先。从「审计友好性（审计员更信哪种）」「失败模式（图失败 vs Agent 发疯）」「演化路径（从图长出 Agent 自主性）」三个角度，为你们团队的产品定一条「自主性预算」的分配原则。

> [!TIP]
> 思路分配原则的常见形态：面向外部世界的动作（发消息/付款）走图（确定性+审批），面向信息世界的处理（检索/总结/草拟）给 Agent 自主性——自主性与风险敞口成正比，预算跟着风险走。
