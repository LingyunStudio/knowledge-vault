---
title: create_agent 与中间件：Agent 运行时
order: 7
tags: create_agent, Agent 循环, AgentMiddleware, SummarizationMiddleware, HumanInTheLoopMiddleware, deepagents
summary: LangChain 1.x 的 Agent 标准入口——create_agent 的参数全景与调用协议、循环的机制细节（终止条件与上限）、中间件系统的六个钩子与 ModelRequest、内置中间件四件（摘要/人工审批/PII/重试）、自定义中间件的写法、deepagents 预制脚手架，以及「何时弃 create_agent 下沉 LangGraph」。
---

create_agent 是 1.x 的 Agent 标准入口：一个函数把「模型 + 工具 + 循环 + 持久化 + 中间件」组装好，底层跑在 LangGraph 的执行引擎上。它的设计哲学是**默认路径足够好、扩展点足够全**——不改引擎就能通过中间件重排行为，真不够再下沉到图（[第 10 篇](10-langgraph.md)）。Agent 循环的架构理论见[第 21 篇](../llm/21-agent-architecture.md)。

## 1. 最小可用：一行建站

```python
from langchain.agents import create_agent

agent = create_agent(
    model="anthropic:claude-sonnet-4-6",   # 字符串（[第 2 篇](02-models-messages.md)的路由）或模型实例
    tools=[search_tool, get_weather],       # [第 6 篇](06-tools.md)定义的工具
    system_prompt="你是严谨的助手。答案不确定时明说，禁止编造。",
)

result = agent.invoke({"messages": [{"role": "user", "content": "北京天气如何？"}]})
result["messages"]      # 完整消息轨迹：输入 → 工具请求 → 工具结果 → 最终回答
```

invoke 的输入输出都以**消息列表**为核心：输入是增量消息，输出是完整轨迹——轨迹里每一步（模型请求、工具调用、结果回填）都是标准消息类型（[第 2 篇](02-models-messages.md)），可重放、可审计、可截断续跑。

## 2. 参数全景：每个旋钮管什么

```python
agent = create_agent(
    model=...,                    # 模型：字符串 / 实例 / 动态选择（见第 6 节）
    tools=[...],                  # 工具集：治理纪律见 [第 6 篇](06-tools.md)
    system_prompt=...,            # str 或 SystemMessage（缓存断点价值见 [第 3 篇](03-prompt-templates.md)）
    middleware=[...],             # 行为扩展层：本篇主角
    response_format=ToolStrategy(Answer),   # 终点结构化输出 → result["structured_response"]
    checkpointer=InMemorySaver(), # 持久化：多轮会话与中断恢复（[第 10、11 篇](11-memory.md)）
    context_schema=AppContext,    # 运行时上下文类型（用户身份/租户/配置——中间件可读）
)
```

两个易混点先划清：**context_schema 是「这次请求的环境」**（登录用户/租户配置——应用层注入，模型不可见），**messages 是「任务的对话」**（模型可见可改）。混用两者的典型事故是把用户身份拼进 system prompt（模型可伪造，见[第 6 篇](06-tools.md)的注入原则）。

## 3. 循环机制：Agent 到底在跑什么

```text
循环体（LangGraph 执行）：
  ① 调模型（带上 system + 全部历史）
  ② 响应含 tool_calls？—— 是 → 并发执行工具 → 结果以 ToolMessage 回填 → 回到 ①
                        —— 否 → 结束，返回最终轨迹
终止与上限：
  自然终止：模型不再请求工具
  强制上限：recursion_limit（LangGraph 的超步上限，默认有限）——
            config={"recursion_limit": 50}；打满 = GraphRecursionError
```

理解循环才能调试 Agent：**「Agent 发疯」的绝大多数症状（重复调用同一工具/永不停止/答非所问）都是轨迹问题**——把 messages 打印出来读一遍，比任何玄学猜测都快（[第 28 篇](../llm/28-pitfalls.md)的七层诊断从这里开始）。循环成本也要心里有数：每轮都是全量上下文重算——轨迹越长越贵，治理手段是摘要与裁剪（[第 11 篇](11-memory.md)）。

## 4. 中间件系统：六个钩子与 ModelRequest

```text
Agent 一次完整运行的钩子时序：
before_agent → [ 循环开始 → before_model → (wrap_model_call → 模型) → after_model
                                  → (wrap_tool_call → 工具) ] × N → after_agent

各钩子的语义：
  before_agent / after_agent   整个任务的前后（初始化上下文 / 汇总收尾）
  before_model / after_model   每次模型调用前后（改消息列表 / 检查响应）
  wrap_model_call / wrap_tool_call  环绕调用（重试/熔断/审计/超时的正确位置）
```

钩子的操作对象是 **ModelRequest**（本次模型调用的完整请求：模型、消息、工具集）与 **ModelResponse**（响应）——中间件的实质是「在请求/响应的明文上做变换」：裁剪消息、注入上下文、换模型、拦工具，全部可组合。这比「钩子回调」的扩展模型强得多：**变换是声明式的、顺序是可控的、多个中间件的行为可以推演**。

## 5. 内置中间件四件套

```python
from langchain.agents.middleware import (
    SummarizationMiddleware, HumanInTheLoopMiddleware, PIIMiddleware,
)

agent = create_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[search_tool, send_email],
    middleware=[
        # ① 摘要：历史超过阈值时自动压缩（触发条件 + 用小模型执行）
        SummarizationMiddleware(trigger={"tokens": 500}, model="openai:gpt-5.4-mini"),
        # ② 人工审批：破坏性工具过审批门（approve/edit/reject 三种裁决）
        HumanInTheLoopMiddleware(interrupt_on={
            "send_email": {"allowed_decisions": ["approve", "edit", "reject"]},
        }),
        # ③ PII：敏感信息出站前脱敏（redact 打码 / block 阻断）
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        # ④ 模型调用重试：指数退避（1.1 引入，治瞬时故障）
        #    另有 OpenAI 内容审核等中间件按需引入
    ],
)
```

四件套对应 Agent 生产的四大风险：**上下文爆炸（摘要）、危险动作（审批）、数据合规（PII）、瞬时故障（重试）**。审批中间件的价值不在「能停」，而在**裁决语义完整**（approve 放行 / edit 改参后放行 / reject 连理由回给模型）——人机协作的接口设计见[第 21 篇](../llm/21-agent-architecture.md)的 HITL 段落。

## 6. 自定义中间件：在请求明文上做变换

```python
from langchain.agents.middleware import AgentMiddleware

class TenantMiddleware(AgentMiddleware):
    """把租户上下文注入 system、并按租户屏蔽工具"""

    def before_model(self, request: ModelRequest, state) -> ModelRequest:
        tenant = state.runtime.context.tenant            # context_schema 注入的环境
        request.messages = prepend(request.messages,
                                   SystemMessage(content=f"租户规范：{tenant.rules}"))
        request.tools = [t for t in request.tools if t.name in tenant.allowed_tools]
        return request

agent = create_agent(model=..., tools=ALL_TOOLS,
                     middleware=[TenantMiddleware()], context_schema=AppContext)
```

自定义中间件的两个高频用途：**租户/个性化注入**（如上）与**动态模型选择**（按任务难度/状态在请求前换模型——强任务用强模型、杂活用便宜模型，[第 10 篇](../llm/10-deploy-engineering.md)的成本路由）。写法纪律：中间件要**无副作用、幂等**（循环里每轮都会跑），有状态的操作放 before_agent 初始化。

## 7. deepagents：别从零搭「深度 Agent」

```text
deepagents：建在 create_agent + 中间件之上的预制脚手架（长任务/多步研究的形态）：
- 内置文件系统与读写工具（长任务的中间产物落盘，不挤上下文）
- 子 Agent 委派（主 Agent 拆任务、子 Agent 独立上下文跑、只回摘要——上下文隔离）
- TodoList 计划工具、沙箱执行（可插拔：Modal/Daytona 等）
- 0.7 起输入 token 大幅压缩（上下文工程的系统级实现，[第 12 篇](../llm/12-context-engineering.md)）
```

选型直觉：**create_agent 够用就别上 deepagents**；当你发现自己在手写「计划状态、文件暂存、子任务派发」时，那是 deepagents 已经做掉的轮子。它同时是中间件系统的最佳示范代码——想精通中间件，读它的源码比读文档快。

## 8. 何时弃 create_agent，下沉 LangGraph

```text
留在 create_agent 的信号：标准的「对话式工具循环」；扩展需求中间件能覆盖
下沉 LangGraph 的信号：
- 拓扑不是单循环（多角色协作/监督者模式/并行分支——[第 21 篇](../llm/21-agent-architecture.md)）
- 需要精确的中断点与恢复语义（在图上任意节点 interrupt，[第 10 篇](10-langgraph.md)）
- 长事务的补偿（节点级 error_handler 的 Saga 形态）
- 确定性流程为主、模型决策只占个别节点（Workflow 形态，[第 21 篇](../llm/21-agent-architecture.md)的辨析）
```

下沉不是推倒重来：create_agent 本身就是 LangGraph 图——迁移是把「预制的循环图」换成「手写的图」，消息模型、工具定义、中间件经验全部平移。

## 9. 陷阱清单

- 把 Agent 当黑盒（不读轨迹就调 prompt）：轨迹是 Agent 调试的唯一物证——先读 messages 再动手。
- recursion_limit 拍脑袋或无限放宽：上限是止损线不是性能参数——按业务设定并监控触发率。
- 用户身份/租户信息拼进 system prompt 给模型「告知」：可伪造——走 context_schema 注入，模型只见结果不见凭证。
- 中间件里做有状态操作（每次调用新建连接/累加计数）：循环里每轮都跑——状态放 before_agent 或外部存储。
- 破坏性工具不接审批门直接上 Agent：审批的裁决语义（approve/edit/reject）是人机协作的底线接口。
- 上下文只涨不治（无摘要无裁剪）：成本随轮次二次增长、注意力稀释——SummarizationMiddleware 是默认配置不是可选项。
- 手写 deepagents 已经解决的轮子（计划/文件/子任务）：先读 deepagents 的能力清单再立项。

## 10. 小结

- create_agent 是 1.x 的 Agent 标准入口：消息进消息出，底层是 LangGraph 循环——读轨迹是调试的第一动作。
- context_schema（环境）与 messages（任务）必须分开：身份凭证永不进模型可见面。
- 中间件在 ModelRequest/ModelResponse 明文上做声明式变换，六个钩子覆盖任务与循环两级时序。
- 内置四件套对应四大生产风险：摘要（上下文）、审批（危险动作）、PII（合规）、重试（瞬时故障）。
- deepagents 是「深度 Agent」的预制轮子，也是中间件系统的最佳示范。
- 下沉 LangGraph 的信号是拓扑与中断语义，不是「框架不够炫」——平移成本很低。

## 11. 练习

**1.** 轨迹考古：构造一个「必出问题」的 Agent（工具描述故意含糊 + 一个会随机报错的工具），跑 20 次并完整打印消息轨迹——把失败归类（选错工具/参数编造/无限重试/答非所问），再逐类给出中间件或 schema 层的修复。

> [!TIP]
> 思路修复的映射关系：选错工具 → 描述边界声明；参数编造 → enum 收口；无限重试 → 错误分流（可自纠才回喂）；答非所问 → system 边界指令。轨迹分类是 Agent 调优的仪表盘。

**2.** 审批流实战：给一个含 send_email 的 Agent 接 HumanInTheLoopMiddleware，实现三种裁决的完整流程（approve 直发 / edit 改主题后发 / reject 附理由退回）——观察 reject 的理由如何被模型消化，评估「退回后行为改善」。

> [!TIP]
> 思路reject 的理由是给模型的纠错信息（同[第 6 篇](06-tools.md)的错误回喂）——理由要具体（「收件人不对，应该是 X」而非「不行」），否则模型只会原样重试。

**3.** 成本曲线实验：跑一个 20 轮的多步任务，分别在「无治理 / 只裁剪 / 摘要中间件」三种配置下记录每轮 input token——画出成本曲线，计算三种配置的任务总成本与最终质量差。

> [!TIP]
> 思路无治理配置的曲线是二次增长的（全量历史每轮重算）；摘要配置的曲线被压平但引入信息损耗——损耗点通常在「早期细节」，这就是 trigger 阈值与保留轮次的调参依据（[第 11 篇](11-memory.md)）。

**4.** 中间件开发：实现一个 AuditMiddleware（wrap_tool_call 记录工具名/参数/耗时/结果摘要到存储，wrap_model_call 记录模型与 token 数），接入现有 Agent——用它回答「上一次事故是哪个工具、谁的参数、谁的模型」。

> [!TIP]
> 思路审计与观测的分界：AuditMiddleware 是业务级留痕（进你自己的库，带业务 id），LangSmith 是平台级 trace——两者互补，审计的关键字段是业务上下文（订单号/用户 id），trace 里没有。

**5.** 讨论：中间件系统与 [Web 框架的中间件](../frontend/08-modules-tooling.md)、与[装饰器](../python/04-functions.md)在「横切关注点」处理上的同构性——为什么 LangChain 1.x 选择「请求变换」模型而不是「回调」模型？从「组合顺序的可推演性」「变换的可见性（明文 vs 事件）」「与 LangGraph 状态的对接」三个角度分析。

> [!TIP]
> 思路回调模型的问题：行为藏在事件时序里、多个回调的相互作用不可推演；请求变换模型把扩展点收敛为「请求 → 请求」的纯函数，组合即函数复合——代价是要把状态显式化（ModelRequest/state），这正是与图状态对接的接口。
