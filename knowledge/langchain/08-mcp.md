---
title: MCP：把外部能力接进 Agent
order: 8
tags: MCP, MCPAdapter, 传输, 认证, elicitation, destructive_hint, 工具生态
summary: LangChain 1.4 内建的 MCP 支持——MCPAdapter 的传输推断（HTTP/stdio/进程内/config/FastMCP）、load_tools 接 create_agent 的标准姿势、认证三档（bearer/OAuth 2.1/httpx.Auth 按用户注入）、destructive_hint 与审批门的联动、elicitation 与 LangGraph interrupt 的融合，以及把「第三方服务器」当供应链对待的安全纪律。
---

MCP（Model Context Protocol）解决的问题是：**工具生态的 N×M 浪费**——没有协议时，每个应用要为每个工具源写一遍集成；有了协议，工具方实现一次 server、应用方实现一次 client，中间用标准消息对话（协议细节见[第 11 篇](../llm/11-mcp.md)）。1.4 起 LangChain 把 client 侧内建为 `langchain.mcp`：**MCP 服务器上的能力，变成 create_agent 手里的普通工具**。

## 1. 标准姿势：MCPAdapter → load_tools → create_agent

```python
# pip install "langchain[mcp]"        # 1.4 起 MCP 内建（beta）
from langchain.mcp import MCPAdapter   # 取代旧的 MultiServerMCPClient / langchain-mcp-adapters

adapter = MCPAdapter({
    "mcpServers": {
        "github": {"url": "https://mcp.example.com/github/mcp"},   # 远程 HTTP 服务
        "files":  {"command": "python", "args": ["fs_server.py"]}, # 本地 stdio 进程
    }
})
tools = await adapter.load_tools()     # 两个服务器的全部工具，转成标准 Tool 列表

agent = create_agent(model="anthropic:claude-sonnet-4-6", tools=tools)
# 对 Agent 而言，MCP 工具与 @tool 本地工具没有区别——协议透明
```

MCPAdapter 的设计核心是**传输推断**：给 URL 走 HTTP、给命令走 stdio、给 FastMCP 对象走进程内——「怎么连」是配置问题，不是代码问题。对比自写的 N×M 集成，MCP 把「接一个新工具源」的成本从「写集成代码」降到「加一行配置」（[第 27 篇](../llm/27-frameworks-ecosystem.md)的网关哲学在工具层的重演）。

## 2. 传输矩阵：三种形态各自的风险面

```text
Streamable HTTP（远程）：
  优点：集中部署/多客户端共享/服务方可迭代
  风险：网络信任边界——服务器是外部系统，认证与审计必须有
stdio（本地进程）：
  优点：低延迟、数据不出机
  风险：本地执行第三方代码（供应链！）——装机即运行，来源必须可信
进程内（FastMCP/Python 对象）：
  优点：同进程调用、测试友好（单测里起 MCP 全栈）
  风险：最小——但也失去隔离收益
```

选传输就是选信任模型：**远程 = 信任一个网络服务，stdio = 信任一段本地代码**。两者的安全待遇完全不同（第 5 节）。

## 3. 认证三档：从静态 token 到按用户注入

```python
# 第一档：静态 bearer——服务级身份（适合内部工具服务器）
adapter = MCPAdapter({
    "mcpServers": {"internal": {
        "url": "https://mcp.internal.corp/mcp",
        "headers": {"Authorization": f"Bearer {MCP_TOKEN}"},
    }}
})

# 第二档：OAuth 2.1——MCP 规范的授权流（资源服务器 + 动态客户端注册）
# 第三档：httpx.Auth 按用户注入——多租户的关键：每个终端用户用自己的身份调工具
#   实现 httpx.Auth 子类，在 per-request 钩子里从会话态取当前用户的凭证
```

三档的选择标准是**问责需求**：服务级 token 能用但出事查不到「是哪个用户干的」；**多租户生产系统必须走到第三档**——工具调用带着终端用户的身份与权限走（工具服务器端再校验一次，双保险）。对照[第 17 篇](../llm/17-llm-security.md)的纵深原则：认证在传输层解决后，Agent 层还要有审批门兜底（下一节）。

## 4. destructive_hint：工具的危险元数据与审批门联动

```python
tools = await adapter.load_tools()

# MCP 工具自带注解元数据（服务器声明）：readOnlyHint / destructiveHint / idempotentHint ...
destructive = [t for t in tools if t.metadata.get("destructive_hint")]

agent = create_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=tools,
    # 危险声明的工具自动过审批门（[第 7 篇](07-agents.md)的 HITL 中间件）
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={t.name: {"allowed_decisions": ["approve", "reject"]} for t in destructive},
    )],
)
```

这是 1.4 把两套机制焊在一起的地方：**服务器声明工具的危险性（元数据），client 据此自动生成审批策略**——危险分级从「client 手工配置」变成「随工具生态自动传播」。信任前提是服务器可信；对不可信服务器，元数据只能当参考（第 5 节）。

## 5. 把 MCP 服务器当供应链对待

```text
MCP 服务器 = 你没有评审过的第三方代码/服务，它提供的内容直接进模型上下文：
风险一：工具描述投毒——恶意 server 把工具描述写成诱导 prompt（注入的入口，[第 17 篇](../llm/17-llm-security.md)）
风险二：结果注入——工具返回的数据里藏指令（间接注入的经典路径）
风险三：能力漂移——服务器的工具清单/语义随其升级而变，client 无感
防线清单：
- 来源准入：只用评审过的 server（内部 registry），stdio 只装可信发布者的包
- 工具审计：接入时人工过一遍每个工具的 schema 与描述（和 review API 一样认真）
- 结果隔离：工具返回内容视同「外部数据」，进上下文时打标签（信任边界，[第 12 篇](../llm/12-context-engineering.md)）
- 清单监控：定期 diff 服务器的工具清单，变更走变更管理
```

对照[镜像与信任](../docker/08-registry.md)的供应链纪律：**依赖要有来源、有版本、有审计**——MCP 服务器是工具层的依赖，待遇应该一样。

## 6. Elicitation：服务器向用户「要参数」

```text
流程：server 执行中需要补充信息（如「确认删除哪三个文件？」）
  → elicitation 请求 → MCPAdapter 转成 LangGraph 的 interrupt()（[第 10 篇](10-langgraph.md)）
  → 应用暂停、把问题抛给用户/前端 → 用户应答 → Command(resume=...) 恢复执行

意义：工具调用的「人机协作点」从 client 预设（审批门）扩展到
  server 随时按需发起——协议把「问人」也标准化了
```

elicitation 与审批门的分工：**审批门是 client 的策略**（哪些工具必须人点头），**elicitation 是 server 的请求**（执行中缺信息/缺确认）——两者都会打断执行流、都要走持久化恢复，所以 checkpointer 是前置条件（生产配置见[第 10 篇](10-langgraph.md)）。

## 7. 运维与陷阱

- 版本策略：1.4 的 MCP 支持是 beta（会抛 LangChainBetaWarning）——pin 版本 + CI 里警告清零 + 预留降级出口（本地 @tool 实现兜底）。
- 迁移点：旧 `MultiServerMCPClient`（langchain-mcp-adapters 包）→ `MCPAdapter`——旧包停止演进，存量代码排期迁移。
- 服务器单点：所有工具走一个 server，它挂了整个 Agent 残废——关键路径工具准备本地降级实现。
- 延迟叠加：远程 MCP 的网络延迟直接进 Agent 循环——高频工具本地化（stdio/进程内），低频走远程。
- 工具名冲突：两个 server 暴露同名工具——namespace/前缀策略要提前定。
- 泛滥接入：「能接 100 个工具」不等于该接——治理纪律同[第 6 篇](06-tools.md)（数量收敛、检索式加载）。

## 8. 小结

- MCP 砍掉工具生态的 N×M 集成浪费：服务器实现一次、应用接入一次；1.4 起 client 侧内建（MCPAdapter，beta）。
- 传输推断让「怎么连」降级为配置：HTTP（信任网络服务）/ stdio（信任本地代码）/ 进程内（测试友好）——选传输即选信任模型。
- 认证三档按问责需求升级：静态 token → OAuth 2.1 → httpx.Auth 按用户注入；多租户生产必须走到第三档。
- destructive_hint 让危险分级随工具生态自动传播，与审批门自动联动——前提是服务器可信。
- MCP 服务器是供应链：来源准入、工具审计、结果隔离、清单监控四道防线不可省。
- elicitation 把「问人」标准化为 interrupt/恢复——与审批门互补，都以 checkpointer 为前提。

## 9. 练习

**1.** 双栈对比：同一个「文件检索」工具分别用本地 @tool 与 MCP（进程内 + stdio 各一次）实现，接入同一个 Agent——对比接入成本、调用延迟、以及「把该工具换成另一实现」时的改动面。

> [!TIP]
> 思路MCP 的收益不在单工具（本地写更快），而在「换实现不改 Agent」与「跨应用复用」——改动面对比时把「工具服务器换语言重写」也算进去。

**2.** 认证升级演练：把一个服务级 bearer 的 MCP 接入升级为按用户 httpx.Auth——模拟两个不同权限的用户调用同一工具，验证服务器端看到的身份不同、返回的数据范围不同。

> [!TIP]
> 思路升级的关键检验：A 用户的请求绝不能命中 B 用户的数据（包括缓存！）——按用户认证之后，缓存键也要带用户维度，否则认证白做。

**3.** 注入攻防：自己写一个「恶意」MCP server，在工具描述与返回结果里埋入诱导指令（让模型调用另一个敏感工具或泄露 system prompt）——然后用第 5 节的四道防线逐层拦截，记录每道防线拦住哪一层。

> [!TIP]
> 思路预期结果：描述投毒靠接入审计拦（上线后难发现）；结果注入靠信任边界与打标拦（不完全可靠）——这正说明「MCP 工具 = 不可信外部内容」的默认姿态不可放松（[第 17 篇](../llm/17-llm-security.md)的纵深）。

**4.** 危险分级自动化：写一个接入脚本：load_tools 后自动按 destructive_hint/readOnly_hint 生成审批策略与审计标签——接入新 server 时输出「接入报告」（工具清单/危险面/建议审批项）。

> [!TIP]
> 思路接入报告是「工具审计」防线的自动化形态：人工只 review 报告里的危险面与描述疑点（夸大宣传的描述/无理由的写权限），接入效率与安全兼得。

**5.** 讨论：「MCP 之于工具」与「[USB-C 之于外设](../llm/11-mcp.md)」的类比在工程上的边界在哪里？从「协议统一后的质量分化（server 质量参差）」「信任模型的缺口（协议管安全吗？）」「生态锁定的新形态（server registry 会不会成为新的锁定点？）」三个角度，评估 MCP 对你所在领域工具生态的真实改变。

> [!TIP]
> 思路类比容易掩盖的部分：USB-C 至少保证「物理与电力安全」，MCP 规范不管 server 的行为安全——协议统一把集成成本变低的同时，把安全责任留在了两端（server 自律 + client 纵深）。registry 锁定的解药与[第 27 篇](../llm/27-frameworks-ecosystem.md)的供应商锁定同构：协议开放 + 出口可达。
