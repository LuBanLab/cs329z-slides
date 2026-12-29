# 第 4 讲：工具使用与函数调用（Tool Use & Function Calling）

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 04（`Lecture04_Tool_Use_and_Function_Calling`） |
| **课程标题** | Tool Use & Function Calling（工具使用与函数调用） |
| **主讲人** | Diyi Yang |
| **上课日期** | Mon Oct 5, 2026 |
| **官方 PDF 链接** | https://web.stanford.edu/class/cs329z/slides/lecture04.pdf |
| **课程视频链接** | https://youtu.be/s0S38lz6O7M |
| **总页数** | 68 页 |

### 本讲核心概览

- **RAG 收尾与局限性**：梳理检索增强生成（RAG）在检索端、阅读端和循环端的问题（如“迷失在中间”位置偏置、上下文容量饱和、引用幻觉等）。
- **为何需要工具以及工具的定义**：分析大语言模型（LLM）在规模化算术、多步逻辑推理、训练截止日期后事实、私有数据及外部实时状态交互上的局限，并给出工具的函数接口定义。
- **学习调用工具与规模化扩展**：深入解析 Toolformer（自监督损失过滤）、ToolkenGPT（将工具表示为词表 Token / “toolken”）、ToolLLM 与 Gorilla（扩展至上千乃至上万个 API、检索感知训练 RAT 及 AST 子树匹配评估）。
- **标准接口的三代演进**：对比面向人类的 REST API、面向模型的函数调用（Function Calling / JSON Schema）以及面向生态的模型上下文协议（MCP，`tools/list` 与 `tools/call`、OpenAPI 自动转换与入站/出站鉴权）。
- **工具使用评估与常见失效模式**：介绍 BFCL、ToolBench 和 $\tau$-bench 等评测基准与 $\text{pass}^k$ 稳定性指标，并总结单次调用、多步调用链与多轮对话中的典型失败模式。

---

## Slide 1: 课程封面——CS 329Z: Engineering AI Agents（工具使用）

- **课程名称**：CS 329Z: Engineering AI Agents
- **主题**：Tool Use（工具使用）
- **主讲人**：Diyi Yang

---

## Slide 2: 课程通知（Announcements）

- **项目提案示例**：请见 Canvas。
- **算力额度（Compute credit）**：
  - 特别感谢 Google、Tinker、Laude。
  - 后续还将有更多算力资源公布。
- **Homework 1**：今日发布。
- **项目提案截止日期**：10 月 9 日（周五）。

---

## Slide 3: 本讲概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- 为什么需要工具？（5 分钟）
- 什么是工具？（5 分钟）
- 学习调用工具：Toolformer（15 分钟）
- 扩展到海量工具：Gorilla（10 分钟）
- 标准接口：REST、Function Calling、MCP（15 分钟）
- 评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）

> **学习目标**：理解 LLM 为什么需要工具、模型如何学习调用工具、工具如何通过标准接口对外暴露，以及如何评估工具使用能力。

---

## Slide 4: 检索增强生成（RAG）存在的问题

| 维度 | 问题 | 说明 |
| --- | --- | --- |
| **检索端（Retrieval-side）** | 召回率上限（Recall ceiling） | 缺失关键证据限制 Agent 表现 |
| **检索端（Retrieval-side）** | 索引陈旧（Stale index） | 嵌入向量（Embeddings）未及时更新 |
| **检索端（Retrieval-side）** | 权限泄露（Permission leak） | 使用了无权访问的内容 |
| **阅读端（Reader-side）** | 迷失在中间（Lost in the middle） | 存在位置偏置（Position bias） |
| **阅读端（Reader-side）** | 干扰信息（Distraction） | 相似但不相关的检索内容造成干扰 |
| **阅读端（Reader-side）** | 证据冲突（Evidence conflict） | 不同来源或知识之间存在冲突 |
| **循环端（Loop-side）** | 误差累积（Compounding error） | 早期错误影响后续决策 |
| **循环端（Loop-side）** | 缺乏停止规则（No stopping rule） | 缺少明确的完成与终止条件 |
| **循环端（Loop-side）** | 提示词注入（Prompt injection） | 检索到的文本会诱导或劫持 Agent 行为 |

---

## Slide 5: 问题：我们能使用多少篇文档？

为什么不直接获取大量文档并全部传给语言模型（LM）？

---

## Slide 6: 语言模型无法同时关注全部上下文（Liu+ 2023）

- **最佳闭卷（Closed-Book）表现**：GPT-3.5-Turbo，约 56%
- **最佳 Oracle（仅输入相关文档）表现**：GPT-3.5-Turbo，约 88.5%

> [注：原幻灯片配有 Liu+ 2023 关于长上下文“Lost in the Middle”性能曲线的图示]

---

## Slide 7: 实践表明：语言模型无法有效利用过多文档

- 检索器（Retriever）性能（图中黄色曲线）随着文档数量增加缓慢上升至 90% 召回率。
- RAG 端到端性能（其他曲线）在 **10–20 篇文档**之后很快趋于饱和。

> [注：原幻灯片配有不同文档数量下检索召回率与 RAG 准确率对比曲线图]

---

## Slide 8: 大语言模型的引用与幻觉（LLMs citation and hallucinations）

- RAG 的独特优势在于：**引用信息来源（citing the source）**。
- 这些引用本身是由 LLM 生成的。
- 因此，引用内容同样可能出现幻觉……这种情况发生的频率有多高？

---

## Slide 9: 大语言模型的引用与幻觉（Liu et al., 2023）

- RAG 的独特优势在于：引用信息来源。
- 这些引用本身是由 LLM 生成的。
- 因此，引用内容同样可能出现幻觉……这种情况发生的频率有多高？
- **现象对比**：
  - 模型输出通常易于阅读，在人工评估者眼中显得很有用（1–5 分制评分较高）。
  - 但实际引用的**精确率（precision）和召回率（recall）都很低**。

> [注：原幻灯片配有 Liu et al., 2023 的引用评估实验图表]

---

## Slide 10: 大语言模型的引用与幻觉

> [原幻灯片本页主要为图示/图片]

---

## Slide 11: [无文字标题页]

> [原幻灯片本页主要为图示/图片]

---

## Slide 12: Needle in a Haystack 测试

> [原幻灯片本页主要为图示/图片]

- 参考链接：https://github.com/gkamradt/needle-in-a-haystack

---

## Slide 13: 检索增强生成（RAG）存在的问题（回顾）

| 维度 | 问题 | 说明 |
| --- | --- | --- |
| **检索端（Retrieval-side）** | 召回率上限（Recall ceiling） | 缺失关键证据限制 Agent 表现 |
| **检索端（Retrieval-side）** | 索引陈旧（Stale index） | 嵌入向量（Embeddings）未及时更新 |
| **检索端（Retrieval-side）** | 权限泄露（Permission leak） | 使用了无权访问的内容 |
| **阅读端（Reader-side）** | 迷失在中间（Lost in the middle） | 存在位置偏置（Position bias） |
| **阅读端（Reader-side）** | 干扰信息（Distraction） | 相似但不相关的检索内容造成干扰 |
| **阅读端（Reader-side）** | 证据冲突（Evidence conflict） | 不同来源或知识之间存在冲突 |
| **循环端（Loop-side）** | 误差累积（Compounding error） | 早期错误影响后续决策 |
| **循环端（Loop-side）** | 缺乏停止规则（No stopping rule） | 缺少明确的完成与终止条件 |
| **循环端（Loop-side）** | 提示词注入（Prompt injection） | 检索到的文本会诱导或劫持 Agent 行为 |

---

## Slide 14: 课程概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- **为什么需要工具？（5 分钟）**（本节重点）
- 什么是工具？（5 分钟）
- 学习调用工具：Toolformer（15 分钟）
- 扩展到海量工具：Gorilla（10 分钟）
- 标准接口：REST、Function Calling、MCP（15 分钟）
- 评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）

---

## Slide 15: LLM 连这样的问题也解不了？

> [原幻灯片本页主要为图示/图片]

- 来源链接：https://x.com/yuntiandeng/status/1836114401213989366

---

## Slide 16: 随着任务复杂度增加，LLM 表现急剧下降

- 展示零样本准确率（Zero-shot accuracy）随问题规模变化的趋势。
- 坐标轴分别对应问题规模：乘法任务的位数、逻辑谜题中的房屋与属性数量，以及动态规划（DP）任务中的序列长度（Dziri et al., 2023）。

> [注：原幻灯片配有 Dziri et al., 2023 实验结果折线图]

---

## Slide 17: 为什么需要工具？（Why Tools?）

| 局限维度 | LLM 的具体局限 | Agent 借助工具能做什么 |
| --- | --- | --- |
| **LLM 无法计算的内容** | 1. 大规模算术运算（Arithmetic at scale） | $\rightarrow$ 计算器、代码解释器（Code interpreter） |
| **LLM 无法计算的内容** | 2. 多步逻辑演绎（Multi-step logical deduction） | $\rightarrow$ 符号求解器、验证器（Symbolic solver, verifier） |
| **LLM 无法计算的内容** | 3. 精确、可验证的操作（Exact, verifiable operations） | $\rightarrow$ 确定性执行（Deterministic execution） |
| **LLM 训练时未见过的内容** | 1. 长尾事实（Long-tail facts） | $\rightarrow$ 网络搜索、信息检索 |
| **LLM 训练时未见过的内容** | 2. 知识截止日期后的事件（Post-cutoff events） | $\rightarrow$ 实时 API、新闻源（News feeds） |
| **LLM 训练时未见过的内容** | 3. 私有与专有数据（Private and proprietary data） | $\rightarrow$ 基于内部语料的 RAG |
| **LLM 无法触及的领域** | 1. 非语言接口（如 API、数据库） | $\rightarrow$ 函数调用（Function calling）、MCP |
| **LLM 无法触及的领域** | 2. 物理世界（The physical world） | $\rightarrow$ 浏览器、机器人 |
| **LLM 无法触及的领域** | 3. 实时状态（如时间、价格、传感器） | $\rightarrow$ 时钟、传感器、市场数据 |

---

## Slide 18: 什么是工具？（What Are Tools?）

> **定义**：语言模型所使用的工具（LM-used tool）是指向运行在语言模型外部的计算机程序的函数接口；语言模型通过生成函数调用（function calls）及其输入参数来使用该工具。

- 参考文献：Wang, Zhiruo, Zhoujun Cheng, Hao Zhu, Daniel Fried, and Graham Neubig. "What are tools anyway? a survey from the language model perspective." arXiv preprint arXiv:2403.15452 (2024).

---

## Slide 19: 工具使用的应用场景（Scenarios of Tool Use）

> [原幻灯片本页主要为图示/图片]

---

## Slide 20: 基础工具使用示例

```text
用户提问: What is 17,423 × 892?
模型输出: It is calculate(17423 × 892)   ──[调用工具: calculator]──▶  返回结果: 15,541,316
最终回复: It is 15,541,316
```

---

## Slide 21: 课程概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- 为什么需要工具？（5 分钟）
- 什么是工具？（5 分钟）
- **学习调用工具：Toolformer（15 分钟）**（本节重点）
- 扩展到海量工具：Gorilla（10 分钟）
- 标准接口：REST、Function Calling、MCP（15 分钟）
- 评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）

---

## Slide 22: LLM 可以自学使用工具（Schick et al., 2023）

- **Toolformer** 训练语言模型自主决定：**调用哪些 API**、**何时调用**、**传入什么参数**，以及**如何最佳地融合返回结果**。
- 采用**自监督学习（self-supervised learning）**，每个 API 仅需少量人工演示样本（a handful of demonstrations）。

---

## Slide 23: Toolformer：候选工具（Candidate Tools）

- 涵盖 5 类工具：问答系统（Q&A system）、计算器（calculator）、搜索引擎（search engine）、翻译系统（translation system）、日历（calendar）。

| 工具输入示例 | 工具返回结果示例 |
| --- | --- |
| `What other name is Pittsburgh known by?` | `The Steel City` |
| `War memorial Flodden` | `[…] was created in memory of the Battle of Flodden.` |
| `3435*235/9` | `89691.67` |
| `∅` | `Thursday, March 10, 2019` |
| `Os Melhores Escolas em Jersey` | `The Best Schools in Jersey` |

---

## Slide 24: Toolformer：方法流程

1. 构建一个增强了 API 调用标注的新数据集。
2. 使用该新数据集微调 **GPT-J (6B)** 模型。

---

## Slide 25: Toolformer：(1) 采样 API 调用（Sample API Calls）

对于输入 $x$，选择满足 $p_i > \tau_s$ 的位置 $i$，然后采样候选 API 调用 $c_i^1, c_i^2, \dots, c_i^m$。

**提示词与示例**：

> Your task is to add calls to a Question Answering API to a piece of text […]
>
> **Input:** `Pittsburgh is known as the Steel City.`
>
> **Output:** `Pittsburgh is known as [QA("What other name is Pittsburgh known by?")] the Steel City.`

---

## Slide 26: Toolformer：(2) 执行 API 调用（Execute API Calls）

随后执行这些采样出的 API 调用，并过滤掉所有**未能降低后续 Token 预测损失 $L_i$** 的调用。

**执行流程示例**：

1. 执行调用：`What other name is Pittsburgh known by?` $\rightarrow$ `the Steel City`
2. 拼入上下文：`Pittsburgh is known as [QA("What other name is Pittsburgh known by?") → the Steel City] the Steel City.`

---

## Slide 27: Toolformer：(3) 过滤 API 调用（Filter API Calls）

- 基于**加权交叉熵损失（Weighted cross-entropy loss）**进行过滤。
- 比较两种条件下的损失差异：
  - **同时包含 API 调用及其执行输出** 带来的损失；
  - **不进行 API 调用** 与 **只做 API 调用但不含输出** 之间的损失。
- 仅保留损失改善幅度大于阈值 $\tau_f$ 的 API 调用。

---

## Slide 28: Toolformer：(3) 过滤 API 调用——示例

> [原幻灯片本页主要为图示/图片]

---

## Slide 29: 示例文本与有用性得分（Usefulness Scores）

> [原幻灯片本页主要为图示/图片]

---

## Slide 30: Toolformer 在多样化任务上的实验结果

- 对比模型：**GPT-J (6B)**、**Toolformer (6B)**、**GPT-3 (175B)**
- 评测任务：**Fact Completion（事实补全）**、**Question Answering（问答）**、**Math（数学）**、**Temporal（时间推理）**、**Multilingual（多语言）**

> [注：原幻灯片本页主体为柱状对比图；PDF 提取的图表中数值序列为 `39.3, 37.7, 33.3, 31.0, 27.0, 24.7, 25.3, 18.3, 14.7, 11.0, 11.0, 7.7, 4.0, 4.0, 1.0`。]

---

## Slide 31: 启用与未启用 Toolformer 的 GPT-2 模型对比

> [原幻灯片本页主要为图示/图片]

---

## Slide 32: 把工具看作“词”？ToolkenGPT（Hao et al., 2024）

- 将每个工具表示为词表中的一个特殊 Token（称为 **“toolken”**），并为其学习嵌入表示（embedding）。
- 一旦某个 toolken 被触发，语言模型就会补全该工具的参数并执行调用。

---

## Slide 33: ToolkenGPT 框架

- LLM 预测下一个 Token（可以是普通单词，也可以是一个 toolken）：

1. **预测出 Toolken（模式切换）** $\rightarrow$ 生成暂停，将上下文迁移到新的提示词中
2. **工具模式提示词（Tool-mode prompt）** $\rightarrow$ 提供 `[tool](args)` 语法的少样本示例
3. **参数填充（Arguments filled）** $\rightarrow$ 上下文学习（ICL）轻松完成参数生成
4. **工具执行（Tool executes）** $\rightarrow$ 返回值重新进入推理模式（reasoning mode）

---

## Slide 34: 学习 Toolken 嵌入（Learning Toolken Embeddings）

以文本 `"the area is 256 square feet"` 为例：

- 原始 Token 序列 $s$：`the area is 2 5 6 square feet`
- 转换后序列 $s'$：`the area is [square] [N/A] [N/A] square feet`
  - `[square]`：toolken，在工具结果的第一个 Token 位置处预测。
  - `[N/A]`：原本的结果 Token 占位，在计算损失时跳过。

**仅在 toolken 位置计算训练损失**：

$$\mathcal{L}(W^\tau) = \sum_{(s, s') \in \mathcal{D}} \sum_{i=1}^{N} -\log P(t'_i \mid t_{<i}) \cdot \mathbb{1}[t'_i \neq \text{N/A}]$$

- **训练数据**：带有真实工具调用标签（groundtruth tool calls）的数据集或合成数据。

---

## Slide 35: ToolkenGPT 在不同数量工具下的表现

> [原幻灯片本页主要为图示/图片]

---

## Slide 36: 课程概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- 为什么需要工具？（5 分钟）
- 什么是工具？（5 分钟）
- 学习调用工具：Toolformer（15 分钟）
- **扩展到海量工具：Gorilla（10 分钟）**（本节重点）
- 标准接口：REST、Function Calling、MCP（15 分钟）
- 评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）

---

## Slide 37: ToolLLM：使 LLM 能够使用 16k+ API

- 微调 LLaMA 得到 **ToolLLaMA**，并为其配备神经 API 检索器（neural API retriever），为每条用户指令推荐合适的 API。
- 项目链接：https://github.com/OpenBMB/ToolBench

---

## Slide 38: ToolLLM：使 LLM 能够使用 16k+ API（图示页）

- 微调 LLaMA 得到 **ToolLLaMA**，并为其配备神经 API 检索器（neural API retriever），为每条用户指令推荐合适的 API。
- 项目链接：https://github.com/OpenBMB/ToolBench

> [注：本页与 Slide 37 文字相同，原课件此处配合架构/流程图示进一步展示。]

---

## Slide 39: 工具使用与幻觉中浮现的问题（Arising Issue in Tool Use and Hallucination）

> [原幻灯片本页主要为图示/图片]

---

## Slide 40: Gorilla：连接海量 API 的大语言模型（Patil et al., 2023）

> [原幻灯片本页主要为图示/图片]

---

## Slide 41: 数据构建：扩展到海量工具

- **API 来源**：HuggingFace 的 “The Model Hub”、PyTorch Hub 和 TensorFlow Hub。
- **数据规模与格式**：收集了 **1,645 个 API 调用**，以 JSON 格式存储，包含字段：
  `{domain, framework, functionality, api_name, api_call, api_arguments, environment_requirements, example_code, performance, description}`
- 使用 **GPT-4** 生成合成指令微调数据。

---

## Slide 42: 检索感知训练（Retrieval Aware Training, RAT）

- 微调模型，使其学会在合适时**利用检索上下文**或在检索无效时**忽略检索上下文**。
- 在指令微调过程中同时引入**正确的检索结果**与**错误的检索结果**。
- **RAT** 确保模型在面对低质量检索结果时依然保持鲁棒性。
- **Gorilla 推理方式**：支持零样本（zero-shot）或结合检索（retrieval）进行推理。

---

## Slide 43: 基于抽象语法树（AST）子树匹配衡量幻觉

> [原幻灯片本页主要为图示/图片]

---

## Slide 44: 提升准确率并降低幻觉率

> [原幻灯片本页主要为图示/图片]

---

## Slide 45: 学习使用工具方法总结（Learning to Use Tools: Summary）

| 对比维度 | Toolformer | ToolkenGPT | ToolLLM | Gorilla |
| --- | --- | --- | --- | --- |
| **工具调用形式** | 文本（text） | 一个新 Token（one new token） | ReAct 风格轨迹（ReAct-style trace） | 文本、API 调用代码 |
| **训练对象** | 模型本身（GPT-J 6B） | 工具嵌入向量（embeddings） | 模型本身（LLaMA 7B） | 模型本身（LLaMA 7B） |
| **监督标签来源** | 自监督（self-supervised） | 真实调用或合成调用数据 | ChatGPT 生成的轨迹 | GPT-4 self-instruct 合成数据 |
| **如何学习“何时调用”** | 损失过滤（loss filter） | 嵌入向量学习（embedding） | 微调（fine-tuning） | 微调（fine-tuning） |
| **如何学习“调用内容”** | 微调（fine-tuning） | 上下文学习（in-context） | 微调（fine-tuning） | 微调（fine-tuning） |
| **工具规模** | 5 个工具 | 234 个工具 | 16k 个 API | 1.6k 个 API |

---

## Slide 46: 课程概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- 为什么需要工具？（5 分钟）
- 什么是工具？（5 分钟）
- 学习调用工具：Toolformer（15 分钟）
- 扩展到海量工具：Gorilla（10 分钟）
- **标准接口：REST、Function Calling、MCP（15 分钟）**（本节重点）
- 评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）

---

## Slide 47: 为什么需要标准接口？（Why Standard Interfaces?）

- **过去（改变模型去适配工具）**：在 Toolformer、ToolkenGPT、Gorilla 中，每新增一个 API 就意味着需要重新训练一次。
- **现在（改变工具的描述方式，使任何模型都能使用）**：在 REST、Function Calling、MCP 中，只需在运行时提供 Schema 描述，而无需针对每个 API 进行微调。

---

## Slide 48: 标准接口的三代演进

| 维度 | 面向人类：REST API | 面向模型：Function Calling | 面向生态：MCP |
| --- | --- | --- | --- |
| **核心特征** | • 端点（endpoints）+ 文档<br>• 按服务单独鉴权<br>• LLM 必须阅读文档并手写请求<br>• 无机器可读的契约（contract） | • 每个工具对应一个 JSON Schema<br>• 模型输出工具名 + 参数<br>• Harness 负责校验与分发执行<br>• Schema 写在代码库中 | • 单一协议适配任意客户端<br>• 服务端暴露 Tools、Resources、Prompts<br>• 支持运行时动态发现<br>• 编写一次，跨 Host 复用 |
| **交互示例** | `GET /v1/weather?city=SF` | `{"name":"get_weather", "arguments":{"city":"SF"}}` | `tools/list` $\rightarrow$ `tools/call` |

---

## Slide 49: REST API：基于 HTTP 的工具调用

```http
GET https://api.weather.com/v1/current?city=Stanford
200 {"temp_f": 74, "conditions": "sunny"}
```

- 常用 HTTP 方法：`GET`（读取）、`POST`（创建）、`PUT`（更新）、`DELETE`（删除）。
- **局限性**：模型必须事先知道 URL、参数名称以及响应体结构。

---

## Slide 50: Function Calling：以 JSON Schema 描述工具

**工具 Schema（Tool Schema）**：

```json
{
  "name": "get_weather",
  "description": "Current weather",
  "parameters": {
    "type": "object",
    "properties": {
      "city": {"type": "string"}
    },
    "required": ["city"]
  }
}
```

**模型输出（Model Output）**：

```json
{
  "tool_call": {
    "name": "get_weather",
    "arguments": {"city": "Stanford"}
  }
}
```

- **执行流程**：`schema` + `tool inputs` $\rightarrow$ 模型输出 `tool_call` $\rightarrow$ 外部执行工具并返回结果给模型。
- **局限性**：为某一模型/API 编写的工具适配代码，接入下一个接口时往往需要重写。

---

## Slide 51: 模型上下文协议（Model Context Protocol, MCP）

> [原幻灯片本页主要为图示/图片]

---

## Slide 52: MCP 架构：MCP Host、MCP Client、MCP Server

> [原幻灯片本页主要为图示/图片]

---

## Slide 53: MCP：工具发现（`tools/list`）

**请求（REQUEST）** —— “你有哪些工具？”

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": { "_meta": { … } }
}
```

**响应（RESPONSE）**：

```json
{
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "weather_current",
        "title": "Weather Information",
        "description": "Current weather for a location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "location": {"type": "string"},
            "units": {"enum": ["metric", "imperial"]}
          },
          "required": ["location"]
        }
      },
      { "name": "calculator_arithmetic", … }
    ],
    "ttlMs": 300000
  }
}
```

- 服务端（Server）返回工具列表。
- 每个工具都包含名称（`name`）、描述（`description`）以及 JSON 格式的输入参数规范（`inputSchema`）。

---

## Slide 54: MCP：工具执行（`tools/call`）

**请求（REQUEST）** —— “使用这些参数运行此工具”

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": {
      "location": "Stanford",
      "units": "imperial"
    },
    "_meta": { … }
  }
}
```

**响应（RESPONSE）**：

```json
{
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Current weather in Stanford: 68°F, partly cloudy, wind W 8 mph"
      }
    ]
  }
}
```

- `name` 用于选择列表中的一个工具。
- `arguments` 遵循该工具的 `inputSchema`。
- 返回结果是一个 `content` 数组，由 Host 交还给 LLM。

---

## Slide 55: 示例：将课程 LMS API 转换为 MCP 工具

| REST 路由 | 映射后的 MCP 工具 |
| --- | --- |
| `GET /assignments` | `list_assignments` |
| `GET /submissions` | `get_submissions` |
| `POST /grade` | `post_grade` |

```python
from fastmcp import FastMCP
import httpx

api = httpx.AsyncClient(
    base_url="https://lms.stanford.edu/api/v1"
)
spec = (await api.get("/openapi.json")).json()

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=api,
    name="Course MCP",
)
# → 自动生成 list_assignments, get_submissions, post_grade
```

- 参考文档：https://gofastmcp.com/integrations/openapi

---

## Slide 56: 示例：入站鉴权与出站鉴权（Inbound vs. Outbound Auth）

```text
Agent  ──[inbound · AGENT_TOKEN]──▶  Course MCP server  ──[outbound · LMS_TOKEN]──▶  LMS REST API
```

```python
import os, httpx
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import StaticTokenVerifier

# 出站（outbound）：MCP server → LMS
api = httpx.AsyncClient(
    base_url="https://lms.stanford.edu/api/v1",
    headers={"Authorization": f"Bearer {os.environ['LMS_TOKEN']}"}
)

# 入站（inbound）：Agent → MCP server
who_may_call = StaticTokenVerifier(
    tokens={os.environ["AGENT_TOKEN"]: {"client_id": "ta-agent"}}
)

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=api,
    name="Course MCP",
    auth=who_may_call
)
mcp.run(transport="http", port=8001)
```

- 参考文档：https://gofastmcp.com/servers/auth/token-verification

---

## Slide 57: 课程概览（Lecture Overview）

- RAG 内容收尾（5 分钟）
- 为什么需要工具？（5 分钟）
- 什么是工具？（5 分钟）
- 学习调用工具：Toolformer（15 分钟）
- 扩展到海量工具：Gorilla（10 分钟）
- 标准接口：REST、Function Calling、MCP（15 分钟）
- **评估工具使用：BFCL、ToolBench、$\tau$-bench（15 分钟）**（本节重点）

---

## Slide 58: BFCL：Berkeley Function-Calling Leaderboard（Patil et al., 2025）

- 排行榜链接：https://gorilla.cs.berkeley.edu/leaderboard.html （2025 年 11 月排行榜快照）

> [注：原幻灯片本页配有 BFCL 排行榜截图]

---

## Slide 59: Berkeley Function Calling Leaderboard（BFCL）

- **BFCL**：一个用于全面评估大语言模型函数调用（即工具调用）能力的评测框架。
- **评估方式**：
  - 基于抽象语法树（AST）的离线评估。
  - 真实环境中的函数执行（Execution）评估。
  - 针对多步与多轮函数调用的基于状态（State-based）的评估。
- **数据集特点**：
  - 来源于真实世界使用场景。
  - 建立了不同的函数调用分类体系（taxonomies）。
  - 覆盖 Python、C++、Java、SQL 等多种语言。
  - 测试**相关性与不相关性检测**（当提供的候选函数均与用户查询无关时，模型是否能正确拒绝调用）。
- 论文海报链接：https://icml.cc/virtual/2025/poster/46593

---

## Slide 60: 函数调用示例（Example Function Calls）

| 场景类别 | 用户输入（USER） | 可用函数（FUNCTIONS） | Agent 期望输出（AGENT） |
| --- | --- | --- | --- |
| **多函数选择（Multiple Functions）** | `What is 2 + 3?` | `add(a, b)`<br>`mult(a, b)` | `add(a=2, b=3)` |
| **并行函数调用（Parallel Functions）** | `What is (2+3) and (4+5)?` | `add(a, b)` | `add(a=2, b=3)`, `add(a=4, b=5)` |
| **相关性检测（Relevance Detection）** | `What is 2*3?` | `add(a, b)` | `Error: request is multiplication; only add is available.` |

---

## Slide 61: ToolBench / ToolLLM：16k 真实世界 API（Qin et al., 2023）

- 从 RapidAPI 爬取 **6,000+** 真实世界 API，并整理构造涉及这些 API 的真实人类指令。
- 项目链接：https://github.com/OpenBMB/ToolBench

---

## Slide 62: ToolBench / ToolLLM：16k 真实世界 API（Qin et al., 2023）（图示页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 63: $\tau$-bench：工具-智能体-用户交互评测（Yao et al., 2024）

> [原幻灯片本页主要为图示/图片]

---

## Slide 64: $\text{pass}^k$：奖励可靠性与一致性

- 在 $n$ 次试验中有 $c$ 次成功的条件下，**全部 $k$ 次采样试验均成功**的概率：
  $$P(\text{all } k \text{ sampled trials succeed} \mid c \text{ of } n \text{ succeed})$$
- 在 $n$ 次试验中有 $c$ 次成功的条件下，**至少有 1 次采样试验成功**的概率：
  $$P(\ge 1 \text{ of } k \text{ sampled trials succeeds} \mid c \text{ of } n \text{ succeed})$$

> [注：原幻灯片配有 $\text{pass}^k$ 与 $\text{pass}@k$ 随 $k$ 变化的对比曲线图]

---

## Slide 65: [无文字标题页]

> [原幻灯片本页主要为图示/图片]

---

## Slide 66: $\tau$-bench 的演进（$\tau$-bench Has Evolved）

> [原幻灯片本页主要为图示/图片]

---

## Slide 67: 工具使用中的常见失效模式（Failure Modes in Tool Use）

| 阶段 | 失效模式 | 具体表现 |
| --- | --- | --- |
| **单次调用（Single call）** | 工具选择错误（Selection） | 选错工具，或在无需使用工具时强行调用工具 |
| **单次调用（Single call）** | 参数错误（Arguments） | 捏造不存在的字段、传入错误的数据类型或单位 |
| **单次调用（Single call）** | 工具幻觉（Hallucinated tool） | 调用根本不存在的 API |
| **多步调用链（Multi-step chain）** | 顺序错误（Sequencing） | 跳过前置依赖调用，或调用顺序出错 |
| **多步调用链（Multi-step chain）** | 错误恢复失效（Recovery） | 不断重试同一个必然失败的调用，而不是采取退避或换用其他策略 |
| **多轮对话（Conversation）** | 违反策略（Policy） | 在规则明确禁止的情况下擅自执行操作 |
| **多轮对话（Conversation）** | 交互不当（Interaction） | 自行臆测关键信息，而不是向用户追问确认 |
| **多轮对话（Conversation）** | 非确定性（Non-determinism） | 某次运行通过，但重试时失败（体现在 $\text{pass}^k$ 指标下降） |

---

## Slide 68: 本讲总结（Lecture Summary）

- ✅ **为什么需要工具**：解决 LLM 训练时未见过、无法计算或无法触及的外部状态问题。
- ✅ **Toolformer**：语言模型自学调用哪些 API、何时调用以及传入什么参数。
- ✅ **Gorilla**：在 1.6k API 上训练；使用 AST 子树匹配衡量模型幻觉。
- ✅ **REST / Function Calling / MCP**：从手写 HTTP 请求演进到标准的 `tools/list` 与 `tools/call`。
- ✅ **BFCL / ToolBench / $\tau$-bench**：分别聚焦单次调用、多步调用链以及工具-智能体-用户三方交互评测。
- ✅ **失效模式**：选错工具、编造参数、调用顺序错误等。
