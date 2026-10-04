---
title: Prompt 模板与消息组装
order: 3
tags: ChatPromptTemplate, MessagesPlaceholder, few-shot, partial, 提示词版本化
summary: Prompt 的工程化组装——ChatPromptTemplate 的角色元组与变量、MessagesPlaceholder 管历史与多模态注入、f-string 与 mustache 的转义陷阱、partial 与可选变量、few-shot 的组织方式、create_agent 里 system_prompt 接收 SystemMessage 的缓存价值，以及提示词即代码的版本化与测试纪律。
---

Prompt 是 LLM 应用里变更最频繁、又最缺乏工程纪律的部分。LangChain 的回答是把 prompt 变成**有变量的模板对象**：变量声明了契约、组装有了类型、版本可以进 git。本篇讲模板的机制与惯用法——以及哪些 prompt 根本不该用模板。

## 1. ChatPromptTemplate：角色元组与变量契约

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是资深代码评审。输出格式：问题列表，每条含严重级别。"),
    ("human", "语言：{lang}\n代码：\n{code}"),
])

# 变量在组装时填充，缺失变量直接报错——比字符串拼接早一步暴露 bug
msgs = prompt.invoke({"lang": "Python", "code": "def f(x): return x/0"})
```

模板的两层价值：**变量契约**（缺哪个变量、多了哪个变量，在 invoke 时立刻失败）与**集中可审**（全部消息在一处定义，system/human 的分工一眼可见）。对照[提示工程](../llm/05-prompting.md)的结构原则：角色→任务→格式→边界的顺序就写在 from_messages 的列表里。

## 2. MessagesPlaceholder：给「动态段」留口子

```python
from langchain_core.prompts import MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是有记忆的助手"),
    MessagesPlaceholder("history", optional=True),   # 可选：没传就不留空位
    ("human", "{question}"),
])

# history 是消息列表（不是字符串！）——对话史、few-shot、多模态块都从这进
msgs = prompt.invoke({
    "history": [HumanMessage("我叫小王"), AIMessage("你好，小王")],
    "question": "我叫什么？",
})
```

`MessagesPlaceholder` 是模板与运行时世界的接缝：**静态骨架用模板写、动态内容（对话史/检索到的文档/工具结果）整块注入**。`optional=True` 处理「首轮没有历史」的冷启动。Agent 场景里它同样是主角——create_agent 内部的消息组装本质就是 system 骨架 + 消息占位（见[第 7 篇](07-agents.md)）。

## 3. 变量语法与转义：f-string 的两个坑

```python
# 默认 f-string 风格：{var}；字面大括号要双写 {{ }}
tpl = ChatPromptTemplate.from_messages([
    ("human", "把下面的 JSON 改对：{{\"name\": \"?\"}}\n{payload}"),
])

# mustache 风格（template_format="mustache"）：{{var}}，不与 JSON 冲突
tpl2 = ChatPromptTemplate.from_messages([
    ("human", "{{question}} 的 JSON 如下：{{{payload}}}"),  # 仍需小心嵌套
], template_format="mustache")
```

两个坑的记法：**JSON 示例进 prompt，要么双写大括号（f-string），要么换 mustache 语法**——模板解析错误是「prompt 改一下就坏了」的头号来源。另一个纪律：长 JSON/代码示例尽量放变量（`payload`）而不是内联进模板字符串，模板里只留结构骨架。

## 4. partial 与可选变量：模板的「默认参数」

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "当前日期：{today}。领域：{domain}"),
    ("human", "{question}"),
]).partial(today="2026-09-30")       # 先钉死部分变量

# 时间变量的正确用法是组装时注入（partial 冻结的值在长会话里会过期）：
today = datetime.date.today().isoformat()
msgs = prompt.invoke({"question": "...", "domain": "...", "today": today})
```

`partial` 的两个用途：**钉默认值**（领域/风格常量）与**分步组装**（上游先填一部分，下游再填剩下的）。注意反例：`partial(today=...)` 把日期冻在模板里——**每次调用会变的内容必须在 invoke 时传入**，这是「模板常量 vs 运行时变量」的分界线。

## 5. Few-shot：示例的组织与动态选择

```python
from langchain_core.prompts import FewShotChatMessagePromptTemplate

example_prompt = ChatPromptTemplate.from_messages([
    ("human", "{input}"),
    ("ai", "{output}"),
])
few_shot = FewShotChatMessagePromptTemplate(
    examples=[{"input": "……", "output": "……"}],   # 静态写死
    example_prompt=example_prompt,
)
dynamic_few_shot = FewShotChatMessagePromptTemplate(
    example_selector=SemanticSimilarityExampleSelector(...),  # 按相似度动态选例
    example_prompt=example_prompt,
)
```

few-shot 的工程要点：**示例是 prompt 里最贵的 token，也是最能拉齐输出风格的杠杆**（[第 5 篇](../llm/05-prompting.md)的上下文学习）。动态选择的本质是「把示例库当成小型检索问题」——选例的 embedding 模型与检索参数同样要评估（[第 9 篇](09-rag.md)的检索质量思路直接适用）。

## 6. create_agent 的 system_prompt：SystemMessage 的缓存价值

```python
from langchain.agents import create_agent
from langchain_core.messages import SystemMessage

agent = create_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[search_tool, calc_tool],
    # 1.1 起：system_prompt 可以直接给 SystemMessage 实例——
    # 从而能携带 content blocks 与供应商专属参数（如 Anthropic 的 cache_control）
    system_prompt=SystemMessage(content=[...], additional_kwargs={"cache_control": {"type": "ephemeral"}}),
    middleware=[...],
)
```

为什么值得从字符串升级为消息对象：**稳定的 system 前缀 + 缓存断点 = 多轮会话里重复前缀只计一次价**（[上下文工程](../llm/12-context-engineering.md)的提示词缓存）。Agent 的 system prompt 通常最大（角色+规则+工具策略），也最稳定——是缓存收益最高的位置。

## 7. 提示词即代码：版本化与测试

```text
模板文件化：prompt 进独立文件/模块（不放业务函数体内），一行一个版本
变更走评审：prompt 的 diff = 行为的 diff——评审比代码更严格
回归测试：固定输入集 + 断言「结构正确/关键字段在/边界不越」
   （输出是非确定的，断言结构而非全文——完整的评估方法见 [第 12 篇](12-observability-deploy.md)）
快照对照：改版 prompt 与旧版在评估集上并排跑，指标不升不上线
```

对照[评估体系](../llm/15-evaluation-systems.md)：**prompt 的每一次修改都是一次「发布」**，没有评估集护栏的 prompt 迭代等于盲改。LangSmith 的 prompt 管理与 playground 给了「改一处、全集重跑」的设施（[第 12 篇](12-observability-deploy.md)）。

## 8. 陷阱清单

- 字符串拼接当模板：变量缺失/错位静默通过，运行期才发现——模板的变量校验是免费保险。
- JSON 示例内联进 f-string 模板忘了双写大括号：模板解析报错或变量被吞——换 mustache 或外置成变量。
- partial 冻结会变的值（日期/用户名）：模板常量与运行时变量的分界要清晰。
- 历史对话用字符串塞进 human 消息：丢失角色结构（模型分不清谁说的）——历史永远走 MessagesPlaceholder。
- few-shot 示例与线上分布脱节（示例太干净/太旧）：示例分布就是模型行为的先验——示例库也要随业务演化。
- system prompt 每轮都变（拼进时间戳/用户名）：缓存前缀被打穿，多轮成本翻倍——变化的部分移到消息尾部。
- prompt 无版本无评估直接改：线上行为漂移无从归因（[第 13 篇](13-pitfalls.md)诊断路线的第一证据就是 prompt diff）。

## 9. 小结

- 模板的三层价值：变量契约（早失败）、集中可审（结构可见）、可版本化（prompt 即代码）。
- MessagesPlaceholder 是静态骨架与动态内容的接缝：历史/few-shot/工具结果整块注入，历史必须是消息列表。
- f-string 的 `{var}` 与 JSON 的 `{}` 冲突：双写或换 mustache；长示例外置成变量。
- partial 钉常量、invoke 传变量——「每次会变的值」不许冻进模板。
- few-shot 是最贵也最有效的 token：示例库要随分布演化，动态选例本质是小型检索问题。
- create_agent 的 system_prompt 用 SystemMessage 承载缓存断点——稳定前缀是多轮省钱的最大杠杆。

## 10. 练习

**1.** 模板重构：找一个项目里「字符串拼接 prompt」的调用点，重构为 ChatPromptTemplate——故意少传一个变量，观察失败时机（组装期 vs 调用期），对比重构前后这类 bug 的暴露位置。

> [!TIP]
> 思路拼接的失败模式是「静默产出错误 prompt」（空段/None 被打印进 prompt），模板的失败模式是「立刻报错」——早失败是模板最被低估的价值。

**2.** 缓存实验：给一个多轮 Agent 的 system prompt 加 cache_control 断点，连续 10 轮对话记录每轮的 input token 计费构成（缓存命中/未命中）——计算缓存带来的实际节省比例。

> [!TIP]
> 思路实验的变量控制：中途不要改 system 文本与工具定义（都会打穿缓存）。节省比例随 system 体量增长——把 system 写大再测，差异更直观。

**3.** few-shot 选例器评估：为「客服意图分类」建 50 条示例库，分别用静态选例与语义相似度动态选例跑同一测试集——对比两种方式的准确率与 token 成本，画出「示例数-效果」曲线。

> [!TIP]
> 思路常见结论：动态选例在长尾类目上胜出（检索到的示例与当前问题同分布），但每请求多一次 embedding 调用——效果/成本的交叉点才是部署决策。

**4.** prompt 回归护栏：为你的核心 prompt 建「结构断言」测试（输出可 JSON 解析/必含字段/长度区间），接入 CI——然后故意做一次「看似无害的措辞修改」，看护栏能否抓到回归。

> [!TIP]
> 思路「无害修改」的典型事故：改了输出格式描述的一句措辞，模型开始输出 markdown 代码块包裹的 JSON——结构断言正是为这类事故设计的（[第 12 篇](12-observability-deploy.md)的评估闭环）。

**5.** 讨论：「模板变量」与「函数参数」在工程上同构（契约/校验/默认值/组合）。对照[第 4 篇](../python/04-functions.md)的函数设计原则，分析 prompt 模板设计的对应法则——什么时候该把「一个万能大模板」拆成「多个小模板组合」？

> [!TIP]
> 思路大模板的坏味道与「上帝函数」同源：参数超多、分支内嵌（prompt 里写 if-else 逻辑）。拆分法则：变化频率不同的内容分开（稳定的规则 vs 易变的任务）、职责不同的层分开（角色设定 vs 任务描述 vs 格式要求）——LCEL 的并行/串行组合就是模板的组合器（[第 4 篇](04-lcel.md)）。
