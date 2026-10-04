---
title: LCEL：Runnable 协议与组合
order: 4
tags: LCEL, Runnable, 管道, 重试, 降级, astream_events
summary: LCEL 的语义与边界——Runnable 协议的统一调用家族、管道与并行组合、assign 数据流变形、bind 与 configurable 运行时配置、with_retry/with_fallbacks 的生产韧性两件套、v3 事件流，以及「什么时候该放弃 LCEL 退回纯函数」的抽象税判断。
---

LCEL（LangChain Expression Language）是把组件拼成管道的 DSL：`prompt | model | parser`。它的本体不是语法糖，而是 **Runnable 协议**——所有组件实现同一组调用方法（invoke/batch/stream），所以能以同一方式组合、重试、降级、观测。本篇讲协议语义、组合招式、韧性两件套，最后讲清它的边界：什么时候写纯函数更好。

## 1. Runnable 协议：一切组件的共同祖先

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([("human", "翻译成英文：{text}")])
llm = init_chat_model("openai:gpt-5.4-mini")

chain = prompt | llm | StrOutputParser()   # 三个 Runnable 的管道

chain.invoke({"text": "你好，世界"})        # 同步调用
chain.batch([{"text": "a"}, {"text": "b"}])  # 并发批量
async for chunk in chain.astream({"text": "……"}):  # 增量流式
    ...
```

协议的关键承诺：**invoke/batch/stream（及 async 家族）对所有组件语义一致，且组合后依然一致**——管道整体自己也能 stream（各组件的流式能力自动级联）、自己也能 batch（底层组件并发执行）、自己也能被 retry/fallback。这就是「组合律」：小单元的可观测与韧性性质在组合后自动保留。

## 2. 组合招式：管道、并行、分叉

```python
from langchain_core.runnables import RunnableLambda, RunnablePassthrough
from operator import itemgetter

# 并行分支：dict 字面量即 RunnableParallel——同一输入喂多路
branch = RunnableParallel(
    summary=summary_chain,     # 输入原文，产摘要
    keywords=keyword_chain,    # 输入原文，产关键词
)

# 数据流变形：assign 给流过的 dict 增加新键（流水线的「顺路加工」）
rag_chain = (
    {"context": retriever, "question": RunnablePassthrough()}  # 并行：检索 + 透传
    | prompt
    | llm
    | StrOutputParser()
)

# 取键/变形的小件：itemgetter 与 RunnableLambda（任意函数包成 Runnable）
full = branch | RunnableLambda(lambda d: {"text": d["summary"], "kw": d["keywords"]})
```

读 LCEL 的心法是**盯数据形状**：`|` 要求左输出能当右输入（dict 接 dict、str 接 str）；并行是「一进多出」、assign 是「边走边补」、透传是「保留原文」。形状对不上时用 RunnableLambda 做适配器——它是 LCEL 与普通 Python 世界之间的万能转接头。

## 3. 运行时配置：bind、config 与 tags

```python
# bind：给组件预置调用参数（不改变输入形状）
model_bound = llm.bind(stop=["\n观察："], temperature=0)
model_with_tools = llm.bind_tools([search_tool])   # 工具绑定的本质也是 bind（[第 6 篇](06-tools.md)）

chain = prompt | model_bound | StrOutputParser()
result = chain.invoke({"text": "……"}, config={"tags": ["prod", "translate"],
                                              "run_name": "translate-v3"})
```

config 是「横切关注点」的入口：**tags/run_name 进观测**（LangSmith 里按 tag 过滤调用），`configurable` 进运行时切换（同一链按传入配置换模型/换 prompt——灰度与 A/B 的低成本形态），`metadata` 进 trace 维度。配置从「改代码」变成「改调用参数」的边界，就是框架抽象的正确使用姿势。

## 4. 韧性两件套：with_retry 与 with_fallbacks

```python
robust = (
    prompt
    | llm.with_retry(stop_after_attempt=3)                    # 同一目标重试（瞬时故障）
    | StrOutputParser()
).with_fallbacks([prompt | backup_llm | StrOutputParser()])   # 换目标降级（持续故障）

robust.invoke({"text": "……"})
```

两件套的分工要分清：**retry 治「抖」（限流/超时/瞬时 5xx——同一目标再试有意义），fallback 治「瘫」（供应商宕机/长尾失败——换一条路才走得通）**。与[第 2 篇](02-models-messages.md)的传输层重试合起来是三层韧性：传输 retry → 链上 retry → 链间 fallback。生产链路的三件套（retry/fallback/限流）缺一不可（[第 10 篇](../llm/10-deploy-engineering.md)的降级设计）。

## 5. 流与事件：从 token 流到结构化事件流

```python
# token 流：给前端打字机效果
async for tok in chain.astream({"text": "……"}): ...

# 事件流：拿「哪一步产出了什么」的结构化过程——v3（1.3 起）以内容块为中心
async for ev in chain.astream_events({"text": "……"}, version="v3"):
    # ev 带类型与来源（哪个 Runnable 的哪个阶段），可精确订阅模型输出/工具事件
    ...
```

两层的选型：**token 流服务终端用户的「快」，事件流服务过程可视与程序化消费**（Agent 的工具调用进度条、中间步骤审计）。事件流的代价是抽象层级高——先跑通 token 流，确有过程消费需求再上事件流（Agent 场景的 stream_mode 家族见[第 10 篇](10-langgraph.md)）。

## 6. LCEL 的边界：抽象税与逃生通道

```text
LCEL 的收益区间：
- 多步管道需要统一韧性/观测/流式（组合律的红利）
- 需要 configurable 切换（多模型/多 prompt 的灰度）
- 团队协作需要「管道形状」可读（一眼看出数据流）

LCEL 的缴税区间：
- 两三步的简单逻辑——直接函数调用更可调试（栈帧清晰，没有管道层）
- 重控制流（分支/循环/人工介入）——LCEL 表达不动，这是 LangGraph 的领域（[第 10 篇](10-langgraph.md)）
- 深层嵌套调试——报错栈穿过多层 Runnable，定位成本高
逃生通道：chain.get_graph() 看结构；RunnableLambda 随处可退回纯 Python；
  最彻底的逃生：核心逻辑写成「输入→输出」的纯函数，LCEL 只在编排边界（[第 27 篇](../llm/27-frameworks-ecosystem.md)）
```

判断口诀：**管道是「数据怎么流」的抽象，不是「流程怎么控制」的抽象**——前者用 LCEL，后者用图。把控制流硬塞进 LCEL（用 RunnableLambda 里套 if-while）是抽象错位的典型症状。

## 7. 陷阱清单

- 用 LCEL 重写所有函数调用（抽象税全额缴纳）：简单两步直写更好调试。
- 管道两端数据形状不匹配靠运行时报错发现：先用一个样例输入 invoke 走通，形状错误在开发期暴露。
- retry/fallback 配错层（对持续性故障重试 5 次）：retry 治抖、fallback 治瘫——先分类故障再选工具。
- fallback 链没有观测：降级静默发生，成本/质量漂移无人知晓——fallback 路径必须打 tag 进 trace。
- 在 RunnableLambda 里塞控制流（if/while/状态修改）：该用 LangGraph 的信号——见[第 10 篇](10-langgraph.md)。
- 忘记 batch 有并发上限：大批量任务打爆配额——batch 配合 max_concurrency 或外部限流（[第 2 篇](02-models-messages.md)的 rate_limiter）。
- 把 config 当全局变量透传丢失：子调用要显式传 config（或用 RunnableConfig 类型注解自动注入）。

## 8. 小结

- LCEL 的本体是 Runnable 协议：invoke/batch/stream 语义一致，且组合后性质自动保留（组合律）。
- 组合三招盯数据形状：`|` 管道、并行分支（dict/RunnableParallel）、assign 顺路加工；RunnableLambda 是万能适配器。
- config 是横切入口：tags/run_name 进观测、configurable 进灰度切换、bind 预置调用参数。
- 韧性两件套分工明确：with_retry 治抖、with_fallbacks 治瘫——与传输层重试构成三层韧性。
- 边界判断：LCEL 管「数据流」不管「控制流」；简单逻辑直写、重控制流下到 LangGraph、核心逻辑保持纯函数可退。

## 9. 练习

**1.** 形状训练：手写一个「多文档摘要」管道（每个文档并行摘要 → 合并 → 总摘要），只用 dict 并行 + RunnableLambda 实现——用 `get_graph()` 打印结构，并给每个阶段打 tag 在 LangSmith（或本地日志）里观察执行树。

> [!TIP]
> 思路合并步骤是一个 reducer（把并行结果收拢成单个输入）——并行出来的 dict 形状与总摘要链的输入形状对齐是练习的关键，适配器写在哪一层决定可读性。

**2.** 故障注入实验：写一个随机抛 429/500 的假模型，分别用「只 retry」「只 fallback」「retry+fallback」三种配置压测——统计成功率与延迟分布，总结故障类型与韧性工具的匹配表。

> [!TIP]
> 思路预期结论：瞬时故障（偶发 429）retry 就够；持续故障（该模型 100% 失败）retry 只会放大延迟，fallback 才是解；两者叠加时 retry 的退避窗口要小于 fallback 的判定阈值。

**3.** configurable 灰度：把一条生产链改成「模型与 prompt 都 configurable」，写一个按用户分组路由配置的入口（如 10% 流量用新 prompt）——评估两组在评估集上的表现差。

> [!TIP]
> 思路灰度的关键配套：config 值要进 trace（否则无法分组归因）+ 评估集分别跑两组（[第 12 篇](12-observability-deploy.md)）。没有归因维度的灰度等于盲切。

**4.** 抽象税自查：找一个项目里「LCEL 包着的两步逻辑」，改写为等价纯函数（模型调用保持用 ChatModel）——对比两者的调试体验：故意在中间步骤引入一个 bug，分别记录定位时间。

> [!TIP]
> 思路定位时间的差异来自栈帧：纯函数的栈是连续的，LCEL 的栈要穿过 Runnable 边界。结论不是「不用 LCEL」而是「简单度低于阈值时直写」——阈值要在你的团队里定成纪律。

**5.** 讨论：LCEL 的 `|` 与 Unix 管道、与 [Python 生成器管道](../python/06-iterators-generators.md)、与 [R 的 magrittr 管道](../r/03-subsetting.md)在抽象层面有何同异？从「数据形状的契约」「流式的天然性」「错误传播的语义」三个角度比较，并回答：为什么 LCEL 需要「协议」（Runnable）而 shell 管道不需要？

> [!TIP]
> 思路shell 管道只有一种数据（字节流）所以不需要协议；LCEL 的组件间数据形状多样（dict/str/消息列表），必须用协议把「可组合」显式化——统一调用家族（invoke/batch/stream）就是协议的最小集。错误传播：shell 是退出码、生成器是异常直传、LCEL 是异常 + fallback 的结构化接管。
