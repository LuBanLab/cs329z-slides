# 第 3 讲：检索增强生成（RAG） / Lecture 03: Retrieval-Augmented Generation (RAG)

| 项目 | 详情 |
| --- | --- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | `Lecture03_Retrieval_Augmented_Generation_RAG`（第 3 讲） |
| **主讲教师** | Diyi Yang |
| **上课日期** | 2026 年 9 月 30 日（Wed Sep 30, 2026） |
| **官方课件（PDF）** | [lecture03.pdf](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) |
| **课程视频** | [YouTube 视频链接](https://youtu.be/psLc-46GqY0) |
| **总页数** | 63 页 |

### 本讲核心概览

- **课程项目指导**：明确课程大作业的选题方向、严格评测要求（如 `code graders`、`LLM-as-a-Judge`、人工评分等）及团队协作建议。
- **为什么需要 RAG**：通过对比纯 LLM 与结合检索的 LLM，阐述检索如何以动态、可解释（附带引用）的方式弥补语言模型记忆局限，并回顾开放域问答（Open-Domain QA）的经典 Retriever-Reader 框架与原生 RAG（RAG-Sequence / RAG-Token）。
- **索引构建与上下文保留**：系统梳理向量表示类型、分块策略（定长、重叠、语义、上下文增强、动态分块）、Anthropic 上下文检索（Contextual Retrieval）、延迟分块（Late Chunking）、树形层次索引（RAPTOR）、图检索（GraphRAG）以及向量近似最近邻搜索（IVF、PQ、HNSW）。
- **检索与重排技术**：深入解析稀疏检索 BM25、稠密检索 DPR、检索评估指标（`Hit@k`、`Failed@k`、`nDCG@k`、`MRR@k`、`Recall@k`）、混合检索与倒数秩融合（RRF）、交叉编码器重排（Cross-Encoder）以及基于延迟交互（Late Interaction / MaxSim）的 ColBERT，并对比各类检索器的离线索引、延迟与优劣势。
- **智能体化 RAG（Agentic RAG）与失效模式**：介绍将检索纳入智能体决策循环的方法（Self-RAG、CRAG、Search-R1），并从检索端、阅读端和循环决策端三个维度总结 RAG 系统的常见失效模式。

---

## Slide 1: 课程封面——RAG 与智能体（RAG + Agents）

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：RAG + Agents
- **讲者**：Diyi Yang

---

## Slide 2: 课程通知（Announcements）

- 候补名单（Waitlist）与旁听（Audit）相关事宜
- 计算资源（Compute，详见 Canvas 或邮件通知）
- 答疑时间（Office hours，采用混合形式：一半 Zoom 线上，一半线下）
- 第一次作业（Homework 1）将于 10 月 5 日发布
- 课程项目提案（Project proposal）截止日期为 10 月 9 日

---

## Slide 3: 本讲内容概览（Lecture Overview）

- 课程项目介绍（5 分钟）
- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块（Chunking）、上下文检索（Contextual Retrieval）（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（Failure modes）（15 分钟）

---

## Slide 4: 选择一个令你兴奋的课题（Pick A Topic that You’re Excited About）

- 你的智能体（Agent）要完成什么任务？
- 驱动该项目的研究问题是什么？
- 它需要哪些数据或 API？
- 你将使用哪些框架？
- 你将如何评估它？

---

## Slide 5: 课程项目的目标与严格评估（Pick A Topic that You’re Excited About）

- **目标**：设计、构建并评估一个属于你自己的智能体系统（Agentic System）
- **重点方向**：构建智能体（检索、工具使用、记忆、多智能体系统、优化）、智能体所需的数据，或评估智能体并提升其安全性。
- **严格评估（Rigorous evaluation）**：
  - 仅能跑通一次的演示（Demo）无法获得高分
  - 尽早明确定义：具体任务、数据来源、成功标准
  - 量化评估方式：代码评分器（code graders）、`LLM-as-judge`、人工评分或三者结合
  - 报告要求：覆盖多个任务、设置基线（baselines），并分析智能体在何处以及为何失效

---

## Slide 6: CS329Z 课程项目示例主题（Example Topics for CS329Z Course Projects）

**研究型课题（Research topics）**
- 从成本（cost）、延迟（latency）和安全性（safety）维度评估智能体
- 适应新工具、新 API 或新 UI
- 对提示词注入（prompt injection）和工具错误的鲁棒性
- 智能体为何会误用工具
- 从少量数据中学习工具使用
- 解释智能体行为（Interpreting agent behaviors）
- 长尾场景与长程（long-horizon）边缘情况
- 人机协作 / 多智能体协作（Human-agent / agent-agent teaming）
- 多智能体系统、记忆、规划、监督（oversight）、奖励黑客（reward hacking）

**应用型示例点子（Example ideas）**
- 自动读取教学大纲并将截止日期写入日历的智能体
- 下学期选课时间表优化器
- 学术论文发现与摘要生成智能体
- 校园活动聚合与推荐器
- 专精于特定代码库、框架或编程语言的编程智能体（Coding agent）
- 对现有智能体进行严格评估并暴露其失效模式

---

## Slide 7: 项目团队与关键考量（Project Team and Key Considerations）

- 建议每组 1–3 人
- 在团队成员之间清晰划分工作职责
- 如有任何需要，随时联系课程组
- 欢迎与邻座同学交流或在 Ed Discussion 论坛讨论
- 充分考虑数据、智能体框架、计算资源和评估方式的可获得性
- 更多示例项目点子将于本周晚些时候公布

---

## Slide 8: 成功完成项目的建议（Recommendations for Successful Projects）

- 尽早开始并每周持续推进，避免拖到最后突击
- 先获取数据！（Get your data first!）
- 提出一个清晰、定义明确的研究问题（富有创意的选题加分 ++）
- 实验结果应当能带来某种启发或洞见
- 做好结果展示与可视化
- 多来 Office hours 与课程组交流！

---

## Slide 9: 本讲内容概览与学习目标（Lecture Overview）

- 课程项目介绍（5 分钟）
- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

> **学习目标**：理解 RAG 流水线是如何构建的以及会在哪里失效，知道应当索引什么内容，以及如何高效检索。

---

## Slide 10: 为什么需要检索？（Why Retrieval?）

问题：“这周哪个答疑时段（office hour）人最少？”

| 仅使用大语言模型（LLMs Alone） | 大语言模型 + 检索（LLMs + Retrieval） |
| --- | --- |
| “试试周三下午的时段——周中通常人最少。” | **检索到的信息**：“过去 3 周排队日志——周二 4pm：平均 14 人等待；周四 9am：3 人。”<br><br>**回答**：“周四上午 9 点——你前面大约只有 3 位同学。” |

---

## Slide 11: 利用检索克服语言模型的短板（Using Retrieval to Overcome LMs’ Shortcomings）

- 与其要求语言模型（LM）记住所有知识，不如在需要时即时（just-in-time）向模型提供相关且有用的内容。
- 检索（Retrieval）正是识别此类相关信息的常用机制：
  - **动态性（Dynamic）**：可以轻松向检索系统中更新或添加文档。
  - **可解释性（Interpretable）**：LM 可以生成指向检索文档的指针（即引用 / citations），便于人类核查其生成内容。

---

## Slide 12: 检索常用于开放域问答（Retrieval Often Used in Open-Domain QA）

> 示例问题：“1933 年华沙有多少居民说波兰语？”（How many of Warsaw's inhabitants spoke Polish in 1933?）

```text
问题 ──▶ 文档检索器（Document Retriever） ──▶ 文档阅读器（Document Reader） ──▶ 833,500
```

- 开源项目：[facebookresearch/DrQA](https://github.com/facebookresearch/DrQA)
- 参考文献：Chen et al., 2017. *Reading Wikipedia to Answer Open-domain Questions*

---

## Slide 13: 检索器-阅读器框架（Retriever-Reader Framework）

- **输入**：大规模文档集合 $\mathcal{D} = D_1, D_2, \dots, D_N$ 以及问题 $Q$
- **输出**：答案字符串 $A$
- **检索器（Retriever）**：$f(\mathcal{D}, Q) \longrightarrow P_1, \dots, P_K$
- **阅读器（Reader）**：$g(Q, \{P_1, \dots, P_K\}) \longrightarrow A$
- $K$ 为预设超参数（例如 $100$）

这是一个**阅读理解问题**！
- **检索器**：标准的基于 TF-IDF 的稀疏信息检索模型（固定模块）
- **阅读器**：神经阅读理解模型
  - 可在 SQuAD 及其他远程监督（distantly-supervised）问答数据集上训练
  - 或者直接使用零样本大语言模型（zero-shot LLM，如 ChatGPT 等）

---

## Slide 14: 检索增强生成（Retrieval Augmented Generation, RAG）

> [原幻灯片本页主要为 RAG 整体架构示意图]

- 另见相关工作：REALM、DPR 等 [Lewis et al., 2021]

---

## Slide 15: 本讲内容概览（Lecture Overview）

- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

---

## Slide 16: 深入解析 RAG（Deep Dive into RAG）

- **检索器（Retriever）** $p(z \mid x)$：针对查询 $x$ 返回前 $K$ 个（top-$K$）最相关的文本段落（passages）。
- **生成器（Generator）** $p(y \mid x, z)$：给定查询 $x$ 和检索到的段落 $z$，逐个 token 生成答案。

$$p(y \mid x) \approx \sum_{z \in \text{top-}K} p(z \mid x)\, p(y \mid x, z)$$

> 按检索器对各个段落的打分概率对相应生成的答案进行加权。

- **RAG-Sequence**：选定单个段落，基于该段落生成完整答案。
- **RAG-Token**：在生成答案的每一个 token 时重新选择段落。

---

## Slide 17: 深入解析 RAG——联合训练（Deep Dive into RAG）

- **检索器** $p(z \mid x)$：针对查询 $x$ 返回 top-$K$ 个相关段落。
- **生成器** $p(y \mid x, z)$：给定查询 $x$ 与检索段落 $z$，逐 token 生成答案。
- **端到端联合训练**：联合训练检索器和生成器，最小化负边缘对数似然（negative marginal log-likelihood）：

$$\sum_{j} -\log p(y_j \mid x_j)$$

---

## Slide 18: 检索器：DPR（Retriever: DPR）

- 检索器 $p(z \mid x)$ 针对查询 $x$ 返回 top-$K$ 段落：

$$p(z \mid x) \propto \exp\left(\mathbf{d}(z)^\top \mathbf{q}(x)\right), \quad \mathbf{d}(z) = \text{BERT}_d(z), \quad \mathbf{q}(x) = \text{BERT}_q(x)$$

- $\text{top-}k(p(\cdot \mid x))$：得分最高的 $k$ 个段落，通过**最大内积搜索（Maximum Inner Product Search, MIPS）**求解。

---

## Slide 19: 生成器：BART（Generator: BART）

- 生成器 $p(y \mid x, z)$ 在给定查询 $x$ 和检索段落 $z$ 的条件下，逐个 token 写出答案。
- 生成器可以使用任意编码器-解码器（encoder-decoder）模型进行建模。
- 在使用 BART 生成时，将 $x$ 与 $z$ 拼接（concatenate）作为输入。

---

## Slide 20: RAG 在开放域问答上的表现（RAG Performance on Open-Domain QA）

> [原幻灯片本页主要为实验结果表格与柱状图]

- RAG 在 Natural Questions（NQ）、TriviaQA（TQA）、WebQuestions（WQ）和 CuratedTrec（CT）上的性能对比，评估指标为精确匹配（Exact Match）得分。
- 面向 Jeopardy 问题生成任务的人工评估结果。

---

## Slide 21: RAG 的不同变体（Different Variants of RAG）

> [原幻灯片本页主要为 Naive RAG、Advanced RAG 与 Modular RAG 对比示意图]

- 参考文献：(Gao et al., 2024)

---

## Slide 22: 本讲内容概览（Lecture Overview）

- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

---

## Slide 23: 什么造就了好的检索器？嵌入向量（What Makes A Good Retriever? Embeddings）

| 类型（Type） | 示例（Examples） | 单个向量覆盖范围（One vector covers） |
| --- | --- | --- |
| 静态词向量（Static word） | word2vec, GloVe | 一个词类型（word type） |
| 上下文词向量（Contextual） | BERT, RoBERTa | 上下文中的一个 token |
| 段落向量（Passage） | Sentence-BERT, DPR, E5 | 一个文本块（chunk） |
| 多模态向量（Multimodal） | CLIP | 共享空间中的文本或图像 |
| 图向量（Graph） | node2vec, GNN encoders | 一个节点（node）或关系（relation） |

检索需要两个要素：每个文本块的**固定维度向量**，以及一个**相似度度量**（余弦相似度或内积）。

---

## Slide 24: 分块：检索的基本单元（Chunking: Basic Unit in Retrieval）

- **定长分块（Fixed-size chunking）**：
  - 按大小切分（例如 100–500 tokens）
    - 过小：向量缺乏上下文信息
    - 过大：单个向量会将多个主题平均混合
  - 重叠（Overlap）：10–20%，避免句子在分块边界处被截断丢失
- **语义分块（Semantic chunking）**：依据逻辑边界切分（例如句子、章节）
- **上下文增强分块（Context-enriched chunking）**：为每个分块附带额外的元数据（metadata）或摘要
- **AI 驱动的动态分块（AI-driven dynamic chunking）**：利用 LLM 检测自然断点

- 参考资料：[The Ultimate Guide to Chunking Strategies for RAG Applications (Databricks)](https://community.databricks.com/t5/technical-blog/the-ultimate-guide-to-chunking-strategies-for-rag-applications/ba-p/11308925)

---

## Slide 25: 分块实战：同一段文本的三种切分方式（Chunking: Same Text, Three Splits）

**原始文本**：
> Grading. The project milestone is due Week 6, Thursday 11:59pm. Late days may not be applied to the milestone. The final report is due Week 10.

1. **定长分块（50 tokens）（Fixed-size chunking）**：
   - 块 1：`… The project milestone is due Week 6, Thursday`
   - 块 2：`11:59pm. Late days may not be applied to the milestone …`
2. **定长分块 + 重叠（Fixed-size chunking + overlap）**：
   - 块 1：`… The project milestone is due Week 6, Thursday 11:59pm.`
   - 块 2：`… due Week 6, Thursday 11:59pm. Late days may not be applied …`
3. **按结构切分（依据标题）（Structure: split on headings）**：
   - 块 1：`Grading — Milestone: Week 6, Thu 11:59pm. Late days: not allowed on the milestone. Final report: Week 10.`

---

## Slide 26: 为什么需要上下文检索（Why Contextual Retrieval）

**查询（Query）**：“ACME 公司在 2023 年第二季度的营收增长率是多少？”（“What was the revenue growth for ACME Corp in Q2 2023?”）

| 原始分块（Chunk） | 上下文化分块（Contextualized Chunk） |
| --- | --- |
| “The company’s revenue grew by 3% over the previous quarter.”<br>（“该公司营收较上一季度增长了 3%。”） | “From ACME Corp’s Q2 2023 SEC filing; Q1 2023 revenue was \$314M. The company’s revenue grew by 3% over the previous quarter.”<br>（“摘自 ACME 公司 2023 年第二季度 SEC 备案文件；2023 年第一季度营收为 3.14 亿美元。该公司营收较上一季度增长了 3%。”） |

---

## Slide 27: 上下文检索架构（Contextual Retrieval）

> [原幻灯片本页包含 Anthropic Contextual Retrieval 混合检索流程图]

- **混合检索（Hybrid retrieval）**：嵌入向量（embeddings）捕捉语义含义，TF-IDF / BM25 捕捉精确词项，两者检索结果合并。
- 参考资料：[Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval)

---

## Slide 28: 上下文检索提示词模板（Contextual Retrieval）

```text
{{WHOLE_DOCUMENT}}
Here is the chunk we want to situate within the whole document
{{CHUNK_CONTENT}}
Please give a short succinct context to situate this chunk within the overall document for the purposes of improving search retrieval of the chunk. Answer only with the succinct context and nothing else.
```

> 中文意译：提供整篇文档与目标分块，请给出简短精炼的上下文描述，将该分块置于整篇文档的语境中，以提升该分块的检索效果；仅输出这段简短上下文，不要输出其他内容。

- 参考资料：[Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval)

---

## Slide 29: 上下文嵌入降低了检索失败率（Contextual Embeddings Reduced Retrieval Failure Rate）

> [原幻灯片本页主要为柱状对比图，展示引入 Contextual Embeddings 与 BM25 / Reranking 后检索失败率的下降]

---

## Slide 30: 延迟分块（Late Chunking）

- **延迟分块（Late chunking）**：先使用长上下文编码器（long-context encoder）对整篇文档进行嵌入编码，再对每个分块跨度（span）内的 token 向量做均值池化（mean-pool）。
- **与上下文检索（Contextual Retrieval）的对比**：无需调用 LLM，也不会为每个分块增加额外 token；上下文信息直接蕴含在向量表示中。
- 参考文献：(Günther et al., 2024)

---

## Slide 31: 不同分块大小下长上下文延迟分块的检索结果（Retrieval Results with Long Late Chunking for Different Chunk Sizes）

> [原幻灯片本页主要为不同分块大小下的检索评测图表]

---

## Slide 32: 层次化 / 树形结构索引：RAPTOR（Hierarchical/Tree-Structured Indexing: RAPTOR）

- **参考文献**：(Sarthi et al., 2025)
- 对于答案分散在整篇文档中的问题，单一分块的表示无法提供足够支持。
- **自底向上构建索引树**：对分块做嵌入编码 $\rightarrow$ 聚类（cluster） $\rightarrow$ 用 LLM 为每个聚类生成摘要 $\rightarrow$ 对摘要再做嵌入编码 $\rightarrow$ 重复迭代。
- **跨层级检索**：细节类问题匹配叶子节点（leaf），主题类宏观问题匹配高层节点（node）。

---

## Slide 33: 层次化 / 树形结构索引：RAPTOR 示例（Hierarchical/Tree-Structured Indexing: RAPTOR）

- 灰姑娘（Cinderella）查询示例：
  - **Q1**：“这个故事的核心主题是什么？”（“central theme of the story?”）
  - **Q2**：“她是如何收获幸福结局的？”（“how did she find a happy ending?”）
- 图示说明：高亮部分 = RAPTOR 选择的节点；箭头 = DPR 选择的叶子节点。
- RAPTOR 检索到的上下文通常已经直接或通过摘要包含了 DPR 检索到的内容。

---

## Slide 34: GraphRAG：基于 LLM 构建图谱的查询聚焦检索（GraphRAG: query-focused over LLM-built graph）

> [原幻灯片本页主要为 GraphRAG 构建图谱并检测图社区（Graph communities detected）的流程示意图]

- 参考文献：(Edge et al., 2024)

---

## Slide 35: GraphRAG 的更多变体（GraphRAG: More Variants）

> [原幻灯片本页主要为图表/图示]

- 参考文献：(Han et al., 2025)

---

## Slide 36: 向量搜索（Vector Search）

- **任务定义**：给定一个查询向量，从 $N$ 个分块向量中返回最相近的 top-$k$ 个向量。
- **精确搜索（Exact search）**：暴力扫描（brute-force scan），每次查询的时间复杂度为 $O(N \cdot d)$。
- **近似最近邻搜索（Approximate Nearest Neighbor, ANN）**：以极小的召回率（recall）折损换取大幅度的检索加速：
  - **倒排文件索引（Inverted File Index, IVF）**：对索引向量聚类，检索时仅探测最近的若干聚类中心（centroids）。
  - **乘积量化（Product Quantization, PQ）**：将每个向量压缩为一段简短编码。
  - **HNSW**：多层邻近图（multi-layer proximity graph），从粗糙高层出发贪心下降搜索。

---

## Slide 37: HNSW（分层可导航小世界图，Hierarchical Navigable Small World）

- **分层结构**：所有向量都位于最底层，上层则是逐层稀疏的采样节点。
- **搜索过程**：从最顶层开始，贪心跳转到距离查询向量更近的邻居节点；当在当前层陷入局部极小（无法继续更近）时，下降到下一层继续。
- **高效率**：约 $\log N$ 步跳转即可完成搜索，且具有很高的召回率。

---

## Slide 38: HNSW 图构建方法（备选参考）（HNSW: How the graph is built (backup)）

- 每次插入一个向量：
  - 随机选取该节点所能到达的最高层级：绝大多数节点仅留在第 0 层，极少数节点能到达顶层。
  - 在每一层建立连接：连接到 $M$ 个最近邻节点，并采用启发式跨簇连接（heuristic link across to another cluster），防止贪心游走陷入局部陷阱。

---

## Slide 39: 本讲内容概览（Lecture Overview）

- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

---

## Slide 40: 不同类型的检索器（Different Types of Retrievers）

我们应当如何为检索系统召回相关段落？

- 基于词重叠的稀疏检索（Word-overlap）：**BM25**
- 基于向量的稠密检索（Vector retrieval）：**DPR**、句子向量（Sentence vectors）
- 其他神经检索系统（Other neural systems）：**ColBERT**

---

## Slide 41: BM25：至今仍最广泛使用的检索算法（BM25: the most widely used (even today)）

$$\text{score}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \dfrac{|D|}{\text{avgdl}}\right)}$$

$$\text{IDF}(q_i) = \ln \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}$$

各部分含义：
- $\text{IDF}(q_i)$：查询词 $q_i$ 的罕见程度（How rare $q_i$ is）
- $f(q_i, D)$：$q_i$ 在文档 $D$ 中出现的频次（How often $q_i$ occurs in $D$）
- $|D| / \text{avgdl}$：当前文档长度与平均文档长度的比值（Doc length vs. the average）
- $N$：文档集合中的总文档数（Docs in the collection）
- $n(q_i)$：包含词项 $q_i$ 的文档数量（Docs that contain $q_i$）

---

## Slide 42: IDF 对比与词频饱和度（IDF Comparison and Term Frequency Saturation）

> [原幻灯片本页主要为 IDF 与词频饱和曲线示意图]

- 图片来源：[BM25 Search Algorithm & Elasticsearch Implementation](https://mbrenndoerfer.com/writing/bm25-search-algorithm-elasticsearch-implementation)

---

## Slide 43: DPR：稠密段落检索（DPR: dense passage retrieval (Karpukhin et al., 2020)）

> [原幻灯片本页主要为 DPR 双编码器与索引流程示意图]

---

## Slide 44: DPR：稠密段落检索（续）（DPR: dense passage retrieval (Karpukhin et al., 2020)）

> [原幻灯片本页主要为 DPR 训练/检索对比示意图]

---

## Slide 45: 检索器评估指标：Hit@k、Failed@k、nDCG@k（Scoring a Retriever: Hit@k, Failed@k, nDCG@k）

- **$\text{Hit}@k$**：若前 $k$ 个结果中包含任意相关段落则记为 1，否则为 0（不关心其在前 $k$ 位中的具体位置）：

$$\text{Hit}@k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[ R_q \cap \text{Top}_k(q) \neq \emptyset \right]$$

- **$\text{Failed}@k$**：前 $k$ 个结果中没有任何相关段落的查询比例：

$$\text{Failed}@k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[ R_q \cap \text{Top}_k(q) = \emptyset \right] = 1 - \text{Hit}@k$$

- **$\text{nDCG}@k$**：按理想排序的 DCG 进行归一化（Normalized by the ideal ranking's DCG），其中相关性得分按排名位置进行折损（Discounted by rank position）：

$$\text{nDCG}@k = \frac{1}{|Q|} \sum_{q \in Q} \frac{\text{DCG}_q@k}{\text{IDCG}_q@k}, \quad \text{DCG}_q@k = \sum_{i=1}^{k} \frac{\text{rel}_{q,i}}{\log_2(i + 1)}$$

（其中 $\text{rel}_{q,i}$ 表示排名第 $i$ 位的段落与查询 $q$ 的相关性。）

---

## Slide 46: 检索器评估指标：MRR@k、Recall@k（Scoring a Retriever: MRR@k, Recall@k）

- **$\text{MRR}@k$**（平均倒数排名）：对所有查询取平均；$\text{rank}_q$ 为首个相关段落的排名（若未进入前 $k$ 位则该项计为 0）：

$$\text{MRR}@k = \frac{1}{|Q|} \sum_{q \in Q} \frac{1}{\text{rank}_q}$$

- **$\text{Recall}@k$**（召回率）：在前 $k$ 个结果中找到的相关段落数（$|R_q \cap \text{Top}_k(q)|$）占该查询全部相关段落数（$|R_q|$）的比例：

$$\text{Recall}@k = \frac{1}{|Q|} \sum_{q \in Q} \frac{|R_q \cap \text{Top}_k(q)|}{|R_q|}$$

---

## Slide 47: DPR 在 5 个数据集中的 4 个上击败了 BM25（DPR beats BM25 on 4 of 5 datasets (Karpukhin et al., 2020)）

> [原幻灯片本页包含各数据集检索准确率对比表]

- **训练方法**：采用批内负样本（in-batch negatives）与 BM25 挖掘的难负样本（hard negatives）构建对比损失（contrastive loss）。
- **实验说明**：报告测试集上的 Top-20 与 Top-100 检索准确率。`Single` 与 `Multi` 分别表示稠密段落检索器（DPR）使用单一数据集或联合数据集进行训练。

---

## Slide 48: 1,000 个问答对就足以超越 BM25（1,000 QA pairs are enough to beat BM25）

> [原幻灯片本页主要为不同训练样本量下的性能曲线图]

- 无需额外预训练：DPR 在端到端性能上同样超越了 ORQA 与 REALM。

---

## Slide 49: 混合搜索与倒数秩融合（Hybrid Search and Reciprocal Rank Fusion）

- 两种检索方式失效模式不同：BM25 会漏掉同义改写（paraphrase），而稠密检索容易漏掉罕见的字面精确串（如错误代码 error codes、产品编号 product IDs）。
- **混合搜索（Hybrid search）**：同时运行两种检索器，然后融合两个排序列表。
- **倒数秩融合（Reciprocal Rank Fusion, RRF）**：直接基于排名位置而非原始分数进行合并：
  - 无需针对不同语料库调参，且适用于任意数量的检索器。

$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)}, \quad k = 60$$

---

## Slide 50: 交叉编码器与重排（Cross-Encoders and Reranking）

- 参考文献：(Humeau et al., 2020)
- **双编码器（Bi-encoder，用于检索）**：查询与段落分别独立编码。
- **交叉编码器（Cross-encoder，用于重排 Reranking）**：查询与段落拼接后一同输入模型，在两者之间进行完整的全注意力交互（full attention across both）。

---

## Slide 51: 延迟交互：对 Token 而非整篇文档打分（Late Interaction: Score Tokens, Not Documents）

- **延迟交互（Late interaction）**：为每个 token 保留一个向量，独立编码查询和段落，仅在最后打分阶段进行交互；打分函数为 **MaxSim**：

$$S_{q,d} = \sum_{i \in q} \max_{j} \, \mathbf{q}_i \cdot \mathbf{d}_j$$

---

## Slide 52: ColBERT 总体架构（General Architecture of ColBERT）

> [原幻灯片本页主要为 ColBERT 架构示意图]

- 参考文献：Khattab, Omar, and Matei Zaharia. *"Colbert: Efficient and effective passage search via contextualized late interaction over bert."* SIGIR 2020.

---

## Slide 53: ColBERT 与其他方法的对比（ColBERT vs. Other Approaches）

> [原幻灯片本页主要为 ColBERT 与其他检索模型架构/性能对比示意图]

---

## Slide 54: 快检索器 vs 慢检索器对比（Fast vs Slow Retrievers）

| 检索器（Retriever） | 离线预计算（Precomputed offline） | 查询延迟（Query latency） | 优势场景（Wins on） | 局限与短板（Breaks on） |
| --- | --- | --- | --- | --- |
| **BM25 (sparse)** | 倒排索引（Inverted index） | 62 ms（快） | 精确词项：ID、名称、错误代码 | 同义改写、近义词 |
| **DPR (bi-encoder)** | 每个段落一个向量 | 数十毫秒（快） | 语料库规模下的语义匹配 | 罕见字面串；需要标注样本对 |
| **ColBERT (late interaction)** | 每个 token 一个向量 | 端到端 458 ms（中等） | 大规模场景下的 token 级细粒度证据 | 索引体积大（按 token 而非文档存储） |
| **Cross-encoder (BERT-base)** | 无（Nothing） | 每千个段落 10,700 ms（慢） | 对小规模候选集（shortlist）精准排序 | 无法直接扫描整个语料库 |

> *注：延迟数据来自 Khattab & Zaharia (2020) 在 MS MARCO 上的评测；DPR 数据来自 Karpukhin et al. (2020)，硬件环境有所不同。*

---

## Slide 55: 本讲内容概览（Lecture Overview）

- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

---

## Slide 56: 智能体化 RAG：将检索纳入决策循环（Agentic RAG: Retrieval inside the Loop）

到目前为止介绍的方法都只能很好地回答“单次查询”。它们都没有决定**是否检索**、**问什么**以及**何时停止**的能力。

- 检索应当成为智能体主动采取的一个动作（action）。
- **三个核心决策**：
  1. 是发起检索，还是直接作答；
  2. 构造什么样的检索查询；
  3. 当前检索结果是否足够好。

---

## Slide 57: Self-RAG：自我反思型 RAG（Self-RAG: Self-reflective RAG (Asai et al., 2024)）

> [原幻灯片本页包含 Self-RAG 工作流程示意图]

- SELF-RAG 通过学习如何**检索（retrieve）**、**批判评估（critique）**并**生成（generate）**文本段落，从而全面提升生成质量、事实性（factuality）与可验证性（verifiability）。

---

## Slide 58: CRAG：由评判器为检索结果打分（CRAG: a critic grades the retrieval (Yan et al., 2024)）

> [原幻灯片本页包含 Corrective RAG (CRAG) 流程示意图]

- 评估检索文档与输入问题之间的相关性，并估计置信度，从而根据置信度触发不同的知识检索动作（如纠错、重检或外部搜索）。

---

## Slide 59: Search-R1：通过强化学习学习搜索策略（Search-R1: learn the search policy with RL (Jin et al., 2025)）

> [原幻灯片本页包含 Search-R1 框架示意图]

- Search-R1 通过多轮搜索交互（multi-turn search interactions）来优化大语言模型的推理轨迹（reasoning trajectories）。

---

## Slide 60: Search-R1：通过强化学习学习搜索策略（续 1）（Search-R1: learn the search policy with RL (Jin et al., 2025)）

> [原幻灯片本页主要为图示/实验对比图]

---

## Slide 61: Search-R1：通过强化学习学习搜索策略（续 2）（Search-R1: learn the search policy with RL (Jin et al., 2025)）

> [原幻灯片本页主要为图示/实验对比图]

---

## Slide 62: 本讲内容概览（Lecture Overview）

- 为什么需要 RAG（5 分钟）
- RAG 流水线（10 分钟）
- 索引构建：分块、上下文检索（15 分钟）
- 检索方法：BM25、DPR、ColBERT（20 分钟）
- 智能体化 RAG（Agentic RAG）：Self-RAG、Search-R1（10 分钟）
- 常见失效模式（15 分钟）

---

## Slide 63: RAG 面临的问题与失效模式（Issues with RAG）

### 检索端（Retrieval-side）
- **召回上限（Recall ceiling）**：缺失关键证据会直接限制智能体的能力上限。
- **索引过时（Stale index）**：文档变更后嵌入向量未及时更新。
- **权限泄漏（Permission leak）**：检索并使用了用户无权访问的内容。

### 阅读/生成端（Reader-side）
- **中间迷失（Lost in the middle）**：位置偏置（Position bias）导致模型忽略上下文中部信息。
- **干扰信息误导（Distraction）**：表面相似但实际不相关的内容干扰生成。
- **证据冲突（Evidence conflict）**：不同来源之间冲突，或检索证据与模型参数化知识冲突。

### 循环决策端（Loop-side）
- **误差累积（Compounding error）**：早期的检索或推理失误会影响后续多步决策。
- **缺乏停止规则（No stopping rule）**：缺乏明确条件判断何时应当结束检索并作答。
- **提示词注入（Prompt injection）**：检索到的恶意文本劫持并操纵智能体行为。
