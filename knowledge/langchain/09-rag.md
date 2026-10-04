---
title: RAG 组件栈：从 Loader 到 Retriever
order: 9
tags: DocumentLoader, TextSplitter, Embeddings, VectorStore, Retriever, 混合检索, 重排
summary: LangChain 的 RAG 组件栈——五段管线与组件的对应关系、Loader 与 Document 元数据、TextSplitter 的分块决策、Embeddings 与 VectorStore 接口（InMemory 起步、合作包上生产）、Retriever 抽象与三个进阶检索器（MultiQuery/Ensemble 混合/ContextualCompression 重排）、20 行最小实现与增量入库纪律。
---

RAG 的理论管线（分块→嵌入→检索→重排→生成）在[第 8 篇](../llm/08-rag.md)已经讲透；本篇讲它在 LangChain 里的**组件化落地**——每个环节对应一个接口、每个接口都有「开发版实现」与「生产版实现」。组件化的价值：**换任何一环的实现不动其余代码**——这正是 RAG 调优（逐环节实验）所需要的形态。

## 1. 管线 × 组件：一张对应表

```text
离线入库：DocumentLoader → Document → TextSplitter → Embeddings → VectorStore
在线查询：用户问题 → Retriever（内部：嵌入 + 相似度/混合 + 可选重排）→ 相关文档块 → 生成
```

| 环节     | 接口/组件                | 开发版                  | 生产版                          |
| ---- | -------------------- | -------------------- | ----------------------------- |
| 加载   | DocumentLoader       | TextLoader           | 按来源挑（PyPDF/WebBase/自写）        |
| 切分   | TextSplitter         | RecursiveCharacter   | 按文档结构定制 + 元数据随块               |
| 嵌入   | Embeddings           | OpenAIEmbeddings     | 中文场景选中文优化模型（[第 24 篇](../llm/24-embeddings-search.md)） |
| 存储   | VectorStore          | InMemoryVectorStore  | Chroma/Qdrant/pgvector（合作包）   |
| 检索   | Retriever            | as_retriever()       | 混合 + 重排的组合检索器                 |

## 2. 加载与元数据：Document 的两栏结构

```python
from langchain_community.document_loaders import PyPDFLoader, WebBaseLoader

docs = PyPDFLoader("handbook.pdf").load()      # -> list[Document]
doc.page_content        # 正文文本
doc.metadata            # {"source": "handbook.pdf", "page": 3} —— 溯源与过滤的载体
```

**metadata 是 RAG 里被低估的一栏**：来源（文件/URL/页码）、时间、部门、权限标签都住在元数据里——它们是「引用溯源」（生成端可标注答案来自哪块）与「元数据过滤」（按部门/时间收窄检索）的物质基础。入库时元数据要按「将来会被怎样查询与过滤」来设计，而不是加载器的默认值。

## 3. 切分：把[第 8 篇](../llm/08-rag.md)的分块决策落到参数

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=512,       # 块大小（token 计）
    chunk_overlap=64,     # 重叠 10~20%：跨块边界的句子不断上下文
)
chunks = splitter.split_documents(docs)   # metadata 自动随块继承
```

RecursiveCharacter 的策略：**按分隔符层级递归切**（段落→句子→字符），尽量保住语义完整——它是「递归按分隔符」这一主流策略的默认实现。两个进阶形态：**父子分块**（检索用小块精准、生成喂大块完整——ParentDocumentRetriever）与**结构感知**（Markdown 按标题切、代码按函数切——用对应语言的专用 splitter）。分块是 RAG 第一决策的原因见[第 8 篇](../llm/08-rag.md)第 2 节：它的错误会被下游每一环节放大。

## 4. 嵌入与向量库：接口不变，实现可换

```python
from langchain_openai import OpenAIEmbeddings
from langchain_core.vectorstores import InMemoryVectorStore

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
store = InMemoryVectorStore(embeddings)      # 开发期：零部署、随起随用
store.add_documents(chunks)                  # 离线入库（嵌入在这里发生）

hits = store.similarity_search("报销流程是什么？", k=5)          # 直接检索
retriever = store.as_retriever(search_kwargs={"k": 5})        # 换成 Retriever 接口
```

接口分离的设计意图：**Embeddings/VectorStore 是 core 的接口，具体实现全在合作包**（langchain-qdrant/langchain-pgvector…）——从 InMemory 迁到 Qdrant 只换一行构造。生产决策清单：相似度度量与索引类型（[向量库选型](../llm/24-embeddings-search.md)）、元数据过滤支持、增量更新与删除、规模与运维成本。嵌入模型更换 = 全量重建索引（免费午餐但**评测先行**，[第 8 篇](../llm/08-rag.md)第 4 节）。

## 5. Retriever：RAG 的「检索策略」抽象层

```python
# Retriever 接口：输入 str → 输出 list[Document]——生成端只见接口不见实现

# ① MultiQueryRetriever：让 LLM 把问题改写成多个视角，多路检索取并集
from langchain.retrievers.multi_query import MultiQueryRetriever
mq = MultiQueryRetriever.from_llm(retriever=retriever, llm=llm)

# ② EnsembleRetriever：混合检索（向量语义 + BM25 关键词），RRF 融合
from langchain_community.retrievers import BM25Retriever
from langchain.retrievers import EnsembleRetriever
hybrid = EnsembleRetriever(
    retrievers=[vector_retriever, BM25Retriever.from_documents(chunks)],
    weights=[0.6, 0.4],
)

# ③ ContextualCompressionRetriever：检索后再精排/压缩（rerank 或 LLM 过滤）
from langchain.retrievers import ContextualCompressionRetriever
compressor = LLMChainExtractor.from_llm(llm)          # 或交叉编码器 reranker
compressed = ContextualCompressionRetriever(base_retriever=hybrid,
                                            base_compressor=compressor)
```

三个检索器对应[第 8 篇](../llm/08-rag.md)的三个质量杠杆：**查询改写**（问题措辞与文档用词的鸿沟）、**混合检索**（专有名词/型号/错误码必须字面命中——向量检索的盲区）、**重排压缩**（「召回宽、精排准」的两段式）。它们全部实现 Retriever 接口且**可互相嵌套**——策略组合不碰生成端代码。

## 6. 20 行最小实现：全链贯通

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "只依据材料回答；材料中没有的信息回答「未找到」，禁止编造。\n材料：\n{context}"),
    ("human", "{question}"),
])

def fmt(docs):                       # 材料格式化：带来源标注（引用要求）
    return "\n\n".join(f"[{i+1}] {d.metadata.get('source','')}: {d.page_content}"
                       for i, d in enumerate(docs))

rag = ({"context": compressed | fmt, "question": RunnablePassthrough()}
       | prompt | llm | StrOutputParser())
rag.invoke("公司的报销流程是什么？")
```

最小实现里藏着两个生成端纪律：**边界指令**（材料没有就说没有——防幻觉）与**引用标注**（来源随材料进 prompt——可溯源）。它们与检索质量共同决定 RAG 的最终表现；生成端的完整失败模式清单见[第 8 篇](../llm/08-rag.md)第 5 节。

## 7. 增量入库与评估：两件容易被漏掉的工程事

```text
增量入库：文档变了 → 只更新变化的块（否则：重复入库翻倍存储、删除的文档阴魂不散）
  —— 要给块记录指纹与版本；重建索引 = 清空 + 全量重灌，要有脚本与演练
评估：RAG 的评估分两层（[第 15 篇](../llm/15-evaluation-systems.md)）：
  检索层：Recall@K / MRR——「正确块被检回了吗、排第几」（用标注对测，[第 8 篇](../llm/08-rag.md)）
  生成层：忠实度（答案是否忠于材料）/ 相关性——用 LLM 评判器规模化（[第 12 篇](12-observability-deploy.md)）
  —— 每改一环（分块/嵌入/检索策略）都在评估集上重跑，凭指标不凭感觉
```

## 8. 陷阱清单

- metadata 用加载器默认值不管：过滤与溯源全靠它——按业务查询需求设计元数据。
- 块大小拍脑袋不实验：256~1024 是起点不是答案——用检索评估定参。
- 全文直接塞向量库不切分：检索粒度失控，嵌入稀释——先切分再入库。
- 只用向量检索：专有名词/错误码查不到——混合检索是生产标配。
- InMemoryVectorStore 带上生产：重启即失忆——开发/生产的存储切换要提前演练。
- 工具结果/检索块不做引用标注：答案无法溯源，幻觉排查无从下手。
- 文档更新靠「重新全灌一遍」：重复块堆积、存储与检索质量双降——增量入库要有指纹与版本。
- 只评生成不评检索：检索层的 Recall@K 不达标时，生成端怎么调 prompt 都是白费。

## 9. 小结

- 管线五环节各对应一个接口：Loader/Splitter/Embeddings/VectorStore/Retriever——换实现不动其余代码是 RAG 调优的形态前提。
- Document 两栏结构：page_content 给模型读，metadata 给系统用（溯源 + 过滤）——元数据按查询需求设计。
- RecursiveCharacterTextSplitter 是主流默认：块大小用评估定参；父子分块与结构感知是两个进阶形态。
- Retriever 是检索策略抽象层：MultiQuery（改写）、Ensemble（混合 RRF）、ContextualCompression（重排）可嵌套组合。
- 生成端的边界指令与引用标注是最小实现的隐藏骨架；检索层与生成层分开评估。
- 增量入库（指纹/版本/重建演练）是容易被漏的第三件工程事。

## 10. 练习

**1.** 分块实验台：固定评估集（20 个问题 + 已知正确块），对同一文档集跑三种分块（256/512/1024，重叠 0%/15%）——画出 Recall@5 对比表，找出你的语料的最佳参数。

> [!TIP]
> 思路实验的隐藏变量是「问题类型」：事实查证型问题偏爱小块（精准），综合概述型问题偏爱大块（完整）——分开统计两类问题的结果，结论才有指导性。

**2.** 混合检索验证：构造一个含型号/错误码的语料与查询集，对比纯向量 vs 混合检索的命中率——找出向量检索在你的语料里「必然失败」的查询形态。

> [!TIP]
> 思路必然失败的典型：embedding 模型没见过的标识符（自造型号/内部代号）——语义相似度对它们无意义，BM25 的字面命中是唯一通路。混合权重按查询类型动态调是进阶方向。

**3.** 检索器组合设计：把 MultiQuery + Ensemble + ContextualCompression 三者串成一条检索链，逐个开/关做消融实验——用延迟与 Recall@5 两个维度评估每个组件的边际贡献。

> [!TIP]
> 思路消融实验的常见发现：MultiQuery 的延迟成本最高（多一次 LLM 调用）而边际收益取决于「问题措辞多样性」；重排的性价比通常最高——先加重排，再考虑改写。

**4.** 从开发到生产：把 InMemoryVectorStore 的 demo 迁移到 pgvector（或任一合作包），设计增量入库方案（文档指纹 + 版本记录 + 删除同步）——用一个「文档改了一半」的测试用例验证一致性。

> [!TIP]
> 思路一致性验证点：改后的文档旧块必须消失（删除同步）、未变块的嵌入不重算（指纹去重）、检索结果不出现新旧混杂。半成品索引是最常见的生产事故。

**5.** 讨论：LangChain 的 Retriever 抽象把「检索策略」从生成端解耦。对照[第 8 篇](../llm/08-rag.md)的「整条管线最弱环节」论，分析这种抽象对「逐环节归因调试」的价值；再指出它的盲区——哪些 RAG 质量问题是 Retriever 接口管不住的（如查询预处理、权限过滤的时机、多跳检索）？

> [!TIP]
> 思路管得住的：召回策略与排序（接口内可组合替换）。管不住的：查询进入检索前的改写质量、权限过滤发生时机（检索后过滤会漏出计数信息——权限要进索引）、多跳检索的全局规划（需要 Agent 化，[第 21 篇](../llm/21-agent-architecture.md)的 Agentic RAG 形态）。
