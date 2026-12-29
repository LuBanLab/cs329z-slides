# 第 2 讲：面向构建者的大语言模型（LLMs for Builders）

## 课程元信息

| 项目 | 内容 |
| :--- | :--- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 02（`Lecture02_LLMs_for_Builders`） |
| **课程标题** | 面向构建者的大语言模型（LLMs for Builders） |
| **授课讲师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | 2026 年 9 月 28 日（Mon Sep 28, 2026） |
| **官方 PDF 链接** | https://web.stanford.edu/class/cs329z/slides/lecture02.pdf |
| **课程视频链接** | https://youtu.be/Vr1NzH8bT44 |
| **幻灯片总页数** | 176 页 |

### 本讲核心概览

- **语言模型基础**：理解自回归语言模型如何对 Token 序列的概率分布进行建模，区分生成式模型与判别式模型，并掌握贪心解码、Top-k、Nucleus（Top-p）、Temperature 与 Beam Search 等采样策略及其任务权衡。
- **模型架构演进**：从 N-gram、RNN/LSTM 到基于 Transformer 的仅解码器（Decoder-only）架构，深入拆解因果自注意力（Causal Self-Attention）、多头注意力（MHA）与线性注意力（Linear Attention）的复杂度与内存差异，以及混合注意力架构（如 Kimi K3）的工程意义。
- **训练全流程**：系统梳理交叉熵损失（Cross Entropy Loss）、预训练（Pretraining）数据清洗与配比、中期训练（Midtraining）向目标领域过渡，以及后训练（Posttraining）中的指令微调、人类偏好学习（RLHF/DPO）、可验证奖励强化学习（RLVR）与智能体专项训练（如 SWE-smith）。
- **推理与测试时扩展**：分析 GPU 计算与 Roofline 性能模型下 Prefill（计算受限）与 Decode（访存受限）阶段的特性、KV Cache 机制、投机解码（Speculative Decoding），以及推理时扩展（Test-Time Scaling）策略（思维链 CoT、推理模型努力度控制、重复采样与自洽性 Self-Consistency）。
- **面向智能体的 LLM 工程**：探讨结构化输入输出（Constrained Decoding、DSPy Signatures、分类器与工具调用），以及上下文工程（Context Engineering）的关键实践——防范上下文腐化（Context Rot）、精简工具、利用检索与顺序追加保护 KV Cache、经验评估、上下文压缩（Compaction）与递归语言模型（RLMs）。

---

## Slide 1: 课程封面——面向构建者的大语言模型（LLMs for Builders）

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：LLMs for Builders（面向构建者的大语言模型）
- **讲师**：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 大语言模型技术栈（The LLM Stack）

本页自上而下展示了大语言模型技术栈的三个层级，以及各层级对应的斯坦福课程定位：

| 技术栈层级 | 核心主题与技术 | 对应课程定位 |
| :--- | :--- | :--- |
| **LLM Applications（大语言模型应用层）** | 智能体框架（Agent Frameworks）、多智能体（Multi Agent）、智能体记忆（Agent Memory）、主动式智能体（Proactive Agents）、智能体评估（Agent Evals）、智能体设计（Agent Design）…… | **Agents（CS329Z）** |
| **LLM Adaptation（大语言模型适配层）** | 聊天机器人（Chatbots）、检索增强生成（RAG）、微调（Finetuning）、蒸馏（Distillation）、上下文学习（In-Context Learning）、LoRA、基于反馈的学习（Learning from Feedback, RLHF/DPO） | **CS224N / CS329Z 衔接层** |
| **LLM Engineering（大语言模型工程层）** | 分布式计算（Distributed Compute）、缩放定律（Scaling Laws）、后训练（Post-training）、模型架构（Architectures）、预训练（Pretraining）、GPU 核函数（GPU Kernels）、强化学习（RL）、分词器（Tokenizer） | **CS336** |

---

## Slide 3: 为什么要理解底层原理

> 虽然我们将在 LLM 技术栈的最高层（应用与智能体层）开展工作，但理解它们底层是如何运作的仍然至关重要……

---

## Slide 4: 学习目标（Learning Objectives）

- 理解并解释现代大语言模型（LLMs）在训练（Training）和推理（Inferencing）过程中的核心设计决策。
- 综合分析这些设计决策如何导致模型局限性，并进一步影响应用程序使用 LLM 的方式。

---

## Slide 5: 本讲概览（Lecture Overview）

1. 什么是语言模型？（What is a Language Model?）
2. 语言模型架构（Language Model Architecture）
3. 训练（Training）
4. 推理（Inference）
5. 面向智能体的 LLM（LLMs for Agents）

---

## Slide 6: 什么是语言模型？（What is a Language Model?）

> 章节导引：**Language Models?** | Architecture | Training | Inference | LLMs for Agents

---

## Slide 7-9: 语言模型的概率定义与示例

### Slide 7: 序列概率的链式分解
语言模型的本质是对词元（Token）序列的概率分布进行建模：

- **词元序列的概率** ＝ 从第一个词元到最后一个词元，给定前面所有词元时当前词元条件概率的乘积：

$$P(x_1, x_2, \dots, x_n) = \prod_{i=1}^{n} P(x_i \mid x_1, \dots, x_{i-1})$$

### Slide 8: 示例序列计算
以句子 `The class was about agents .` 为例：

- $P(\text{The}) = 0.0377$
- $P(\text{class} \mid \text{The}) = 0.0001$
- $P(\text{was} \mid \text{The}, \text{class}) = 0.0344$
- $\dots$
- $P(\text{.} \mid \text{The}, \text{class}, \text{was}, \text{about}, \text{agents}) = 0.0252$
- 累乘总概率：$0.0377 \times 0.0001 \times 0.0344 \times \dots \times 0.0252 = 1.2 \times 10^{-17}$

> 注：在工程实践中，为了数值稳定性（Numerical Stability），我们通常对概率取对数后再求和（即计算对数概率之和），而非直接连乘极小的浮点数。

### Slide 9: 总结
**这就是一个语言模型（This is a Language Model）。**

---

## Slide 10-11: 生成式模型 vs. 判别式模型（Generative vs. Discriminative Models）

### Slide 10: 主题页
**Generative vs. Discriminative Models（生成式模型 vs. 判别式模型）**

### Slide 11: 核心对比
| 模型类型 | 核心学习目标 | 典型代表示例 |
| :--- | :--- | :--- |
| **判别式模型（Discriminative）** | 学习如何区分不同类别（Learn to Distinguish Classes） | 逻辑回归（Logistic Regression）、支持向量机（SVM） |
| **生成式模型（Generative）** | 学习数据的联合分布（Learn Distribution of Data） | 朴素贝叶斯（Naive Bayes）、扩散模型（Diffusion models） |

> 图片来源：Akanksha Malhotra | medium.com

---

## Slide 12-13: 随堂思考——语言模型属于生成式还是判别式？

### Slide 12: 随堂小测（Knowledge Check）
- **问题**：如前所示，对词元序列概率进行建模的语言模型，究竟是生成式模型还是判别式模型？
- **提示**：这并非故意设置的脑筋急转弯，但这里的条件概率记号可能会让人产生困惑。

### Slide 13: 答案揭晓
**语言模型（LMs）是生成式模型，这意味着我们可以从中采样（Sample）。**

---

## Slide 14-19: 语言模型采样（Language Model Sampling）

### Slide 14: 主题页
**Language Model Sampling（语言模型采样）**

### Slide 15-17: 预测下一个词元的概率分布
给定上下文前缀 `The class was about`，模型会输出词表中下一个候选词元的概率分布：

| 候选词元 | 条件概率 $P(\text{token} \mid \text{The}, \text{class}, \text{was}, \text{about})$ |
| :--- | :--- |
| `to` | `0.3171` |
| `as` | `0.0491` |
| `the` | `0.036` |
| `a` | `0.033` |
| `two` | `0.0147` |
| `how` | `0.0124` |
| `getting` | `0.0101` |
| `three` | `0.01` |
| `time` | `0.0091` |
| `“` | `0.0081` |

### Slide 18: 采样（解码）策略与下一步预测
在选中 `to`（当前上下文变为 `The class was about to`）后，下一个词元的候选概率包括：

- `be` (0.1501)、`begin` (0.0855)、`go` (0.0627)、`start` (0.0496)、`get` (0.0390)、`become` (0.0342)、`enter` (0.0313)、`take` (0.0220)、`end` (0.0192)、`graduate` (0.0180)

我们并不总是必须选择概率最高的下一个词元。存在多种不同的采样（解码，Decoding）策略：
- 贪心解码（Greedy）
- 核采样（Nucleus / Top-p）
- Top-k 采样
- ……

### Slide 19: 采样结果示例
最终生成完整句子：`The class was about to begin .`

---

## Slide 20: 温度参数（Temperature）

- 将所有 logits / 概率按某个温度参数 $T$ 进行缩放（在 softmax 之前除以温度 $T$，幻灯片简述为“Divide all the probabilities by some temperature T”），然后重新归一化使总和为 1。

> 图片来源：https://towardsdatascience.com/decoding-the-temperature-parameter-in-llms/

---

## Slide 21: 束搜索（Beam Search）

> [原幻灯片本页主要为图示/图片：展示 Beam Search 如何在每一步保留多个高概率候选分支的搜索树示意图]

> 图片来源：https://medium.com/@chawthirisan/beam-search-navigating-possibilities-with-controlled-exploration-dde901e9baa7

---

## Slide 22: 采样的工程考量（Considerations for Sampling）

- 每种采样策略都有不同的权衡（Tradeoffs）。
- **Temperature** 与 **Top-p / Top-k** 有助于提升输出的多样性（Diversity）。
- 具体采用哪种策略取决于你的任务类型：
  - **数学 / 代码生成**：确定性更强、更可预测，通常使用较低的 Temperature。
  - **创意写作（Creative Writing）**：受益于更高的多样性，可适当提高 Temperature。
- 策略选择也受限于预算：例如 **Beam Search** 具有更高的时间和显存复杂度。

---

## Slide 23: 延伸阅读（Further Reading）

- Decoding Strategies in Large Language Models：https://huggingface.co/blog/mlabonne/decoding-strategies
- Tokenizers：https://huggingface.co/learn/llm-course/en/chapter2/4
- Generative Models：https://deepgenerativemodels.github.io/notes/introduction/

---

## Slide 24: 语言模型架构（Language Model Architecture）

> 章节导引：Language Models? | **Architecture** | Training | Inference | LLMs for Agents

---

## Slide 25: 语言模型架构简史（A brief history of Language Model Architectures）

- **N-gram 模型（N-gram Models）**：2010 年代之前
- **首个神经语言模型（First Neural Language Model）**：2003 年
- **循环神经网络语言模型（Recurrent Neural Network Language Models, RNN）**：2010 年
- **长短期记忆网络（Long Short-Term Memory, LSTM）**：1997 年发明，并于 2014 年在语言模型中普及

---

## Slide 26: Transformers

> [原幻灯片本页主要为图示/图片：Transformer 架构与注意力演化脉络图]

> 图表来源：DeltaNet Explained (Part III) | Songlin Yang

---

## Slide 27: Transformers：Attention Is All You Need (2017)

- **论文**：*Attention Is All You Need* (2017)
- **作者**：Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin
- 展示原始 Transformer 的 **Encoder（编码器）** 与 **Decoder（解码器）** 双栈结构图。

> 图片来源：*Attention Is All You Need*

---

## Slide 28-31: 仅解码器 Transformer（Decoder-only Transformer）输入表示

以输入词元序列 `The`、`class`、`was`、`about` 为例，逐步展示输入编码流程：
- **Slide 28**：输入原始词元序列（`The`、`class`、`was`、`about`）。
- **Slide 29**：经过 **词元嵌入（Embedding）** 层，将每个词元映射为稠密向量。
- **Slide 30**：加上 **位置嵌入（Positional Embedding）**，为向量注入词元在序列中的位置信息。
- **Slide 31**：合并后的表征输入到后续的仅解码器 Transformer 模块中。

---

## Slide 32: 重点提示！请集中注意力（Important! Pay Close Attention Here!）

> 如果在这里迷失了方向，本讲后续的大部分内容将会变得非常令人困惑！

---

## Slide 33-43: 注意力层（Attention Layer）逐步拆解

这一组动画幻灯片拆解了单头因果自注意力层（Single-Head Causal Self-Attention Layer）的完整计算步骤：

- **Slide 33**：进入 **Attention Layer（注意力层）**。
- **Slide 34**：对输入向量执行 **层归一化（Layer Norm）**。
- **Slide 35**：通过矩阵乘法分别乘以权重矩阵 $W_Q, W_K, W_V$，得到对应的激活向量 **$Q$（Query）、$K$（Key）、$V$（Value）**。
- **Slide 36**：计算 $Q$ 与 $K^T$ 的点积矩阵乘：$Q K^T$。
- **Slide 37**：应用 **因果注意力掩码（Causal Attention Mask）**，屏蔽未来词元的位置，确保当前词元只能关注自身及之前的词元。
- **Slide 38**：按维度缩放因子进行除法缩放（$\div \sqrt{d_k}$）。
- **Slide 39**：执行 **Softmax** 归一化：$\text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)$。
- **Slide 40**：将注意力权重矩阵与 $V$ 相乘：$\text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V$。
- **Slide 41**：乘以输出投影矩阵 $W_O$，将向量投影回模型隐藏维度（Model Dimensions）。
- **Slide 42**：添加 **残差连接（Residual Connection, `+`）**，将注意力层输出与输入相加。
- **Slide 43**：将上述单头结构扩展并过渡到 **多头注意力层（Multi-Head Attention Layer）**。

---

## Slide 44-48: 多头注意力层（Multi-Head Attention Layer）

动画逐步展示多头注意力如何并行计算多个注意力头：

- **Slide 44-45**：**步骤 1——多组权重矩阵（Multiple Weight Matrices）**：使用多组独立的 $(W_Q, W_K, W_V)$ 并行计算各自的 $\text{Softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$。
- **Slide 46**：**步骤 2——拼接注意力输出（Concatenate Attention Outputs）**：将所有注意力头的输出向量拼接在一起。
- **Slide 47**：**步骤 3——更大的投影矩阵（Bigger Projection Matrix $W_O$）**：通过输出矩阵 $W_O$ 投影回模型维度。
- **Slide 48**：应用残差连接（`+`），完成多头注意力层计算。

---

## Slide 49-60: 仅解码器 Transformer 完整模块与输出预测

动画展示由注意力层扩展至完整的 Transformer 块堆叠与最终词元概率输出：

- **Slide 49-50**：将前述模块封装为 **多头因果自注意力层（Multi-head, Causal Self-Attention Layer）**（前接 `Layer Norm`）。
- **Slide 51-52**：输出经过残差连接（`+`）后，再次进入下一层 **Layer Norm**。
- **Slide 53-54**：经过 **前馈神经网络（Feed Forward）** 层，并再次添加残差连接（`+`）。
- **Slide 55-56**：将上述“Layer Norm + 多头因果自注意力 + 残差 + Layer Norm + Feed Forward + 残差”整体打包为一个 **Transformer Block**，并重复堆叠 **$N$ 次（$\times N$）**。
- **Slide 57-58**：所有 Transformer Block 之后经过一层 **Layer Norm**，再输入 **语言模型输出头（LM Head）** 映射至词表维度。
- **Slide 59-60**：最后通过 **Softmax** 函数，输出每个位置对应的词表概率分布，用于预测下一个词元。

---

## Slide 61: 注意力机制 vs. 循环神经网络（Attention vs Recurrence）

本页引用 *Attention Is All You Need* 中的复杂度对比表，强调核心差异：

- **$\mathcal{O}(1)$ 的顺序操作数（Sequential Operations）** 对于在 GPU 上实现高效并行训练至关重要！
- **$\mathcal{O}(n^2)$ 的序列长度复杂度** 意味着长上下文（Long Context）会变得非常昂贵。

> 表格来源：*Attention Is All You Need*

---

## Slide 62: Transformer 效果更好且成本更低（Transformers were better and cheaper）

> [原幻灯片本页展示出自 *Attention Is All You Need* 的性能与训练计算成本对比表，说明 Transformer 在翻译质量更优的同时显著降低了训练浮点运算量]

> 表格来源：*Attention Is All You Need*

---

## Slide 63: 线性注意力（Linear Attention）

> [原幻灯片本页主要为图示/图片：引入线性注意力的架构对比图]

> 图表来源：DeltaNet Explained (Part III) | Songlin Yang

---

## Slide 64-82: 线性注意力（Linear Attention）机制逐步拆解

这组连续动画展示了如何将标准 Softmax 注意力转化为线性注意力及其状态更新机制：

- **Slide 64-66**：从标准注意力 $\text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ 出发，**去掉 Softmax（"Drop Softmax"）**。
- **Slide 67**：去掉 Softmax 后，所有运算都变成了线性矩阵乘法！因此我们可以**改变矩阵乘法的结合律（Associativity）**：不再先算 $QK^T$，而是**改为先将 $K$ 和 $V$ 相乘**（$K^T V$）。
- **Slide 68-71**：引入循环状态矩阵 $S_1$（由 $K, V$ 构成），当前词元的 $Q$ 直接与状态 $S_1$ 相乘，再经 $W_O$ 投影并与残差相加。
- **Slide 72-74**：引入状态 **更新规则（Update Rule）**：
  - **清除不重要的记忆（Clear Unimportant Memory）**
  - **保存当前状态（Save the state）**
- **Slide 75-82**：以序列 `The` $\to$ `class` $\to$ `was` $\to$ `about` 为例，逐步演示模型如何像 RNN 一样顺序处理每个词元，通过更新规则清除无关记忆并写入新信息，依次将隐状态从 $S_1 \to S_2 \to S_3 \to S_4$ 向前递推。

---

## Slide 83: 线性注意力速度更快且内存占用更优

**线性注意力速度要快得多，且拥有更好的内存占用表现（Linear Attention is way faster and has a better memory footprint）。**

> 图表来源：*Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention*

---

## Slide 84: 然而……它在更长上下文上表现更吃力

**然而……它在更长的上下文（Longer Context）上面临更大的挑战（struggles more with longer context）。**

> 图表来源：*RULER: What’s the Real Context Size of Your Long-Context Language Models?*

---

## Slide 85: 关于上下文长度的说明（A Note about Context Length）

- 无论是标准 Transformer 还是线性注意力，其架构本身并没有强制规定一个绝对的上下文长度上限……**除了模型处理位置嵌入（Positional Embeddings）的方式**。
- 在实际应用中，我们需要让模型在训练过程中学会如何使用这些位置嵌入，因此模型的有效上下文能力往往受限于我们在训练时所使用的上下文长度。

---

## Slide 86: 融会贯通（Bringing it together）

> [原幻灯片本页主要为图示/图片：总结标准注意力与线性注意力的关系图]

> 图表来源：DeltaNet Explained (Part III) | Songlin Yang

---

## Slide 87: 全量 Softmax 注意力 vs. 线性注意力（Full Softmax Attention vs Linear Attention）

| 对比维度 | 全量 Softmax 注意力（Full Softmax Attention） | 线性注意力（Linear Attention） |
| :--- | :--- | :--- |
| **计算复杂度** | 随上下文长度呈 $\mathcal{O}(n^2)$ 增长 | 随上下文长度呈 $\mathcal{O}(n)$ 线性增长 |
| **信息回溯机制** | 所有词元都可以直接回溯并关注之前的所有词元 | 新词元仅与一个压缩后的状态表示（Compressed state representation）交互 |
| **长上下文效果** | 有助于处理长上下文任务 | 在长上下文场景下更难保持精确回忆 |
| **内存占用** | KV Cache（显存）随序列长度呈 $\mathcal{O}(n)$ 增长 | 状态表示仅使用常数级 $\mathcal{O}(1)$ 内存 |

---

## Slide 88-89: 实践中的混合架构

**在工程实践中，人们通常将全局注意力（Global Attention）与线性注意力（Linear Attention）混合使用（mix global and linear attention）。**

> [原幻灯片 88-89 页主要为混合注意力层堆叠示意图]

> 图表来源：DeltaNet Explained (Part III) | Songlin Yang

---

## Slide 90: 架构实例——Kimi K3

展示混合注意力架构的实际工业界应用（Kimi K3 块结构）：
- **Linear Attention（线性注意力）** $\to$ **Feed Forward（前馈网络）**
- **Multi-Head (Latent) Attention（多头潜注意力）** $\to$ **Feed Forward（前馈网络）**

> 图表来源：*Kimi K3: Open Frontier Intelligence* | arXiv:2607.24653

---

## Slide 91: 为什么这些底层知识对构建智能体很重要？

- 智能体（Agents）经常需要处理**极其漫长的上下文**。
- **推理效率（Inference efficiency）** 是设计智能体系统时的核心工程考量。
- 了解底层模型架构，能帮助你为自己的智能体应用**选择最合适的模型**。
- 围绕特定模型的优势与短板来打磨外围系统（**Harness** 与 **Scaffolding**），会让你成为一名更出色的智能体工程师！

---

## Slide 92: 大语言模型训练（LLM Training）

> 章节导引：Language Models? | Architecture | **Training** | Inference | LLMs for Agents

---

## Slide 93: 定义损失函数（Defining the Loss）

> 章节小标题：Defining the Loss（定义损失函数）

---

## Slide 94-99: 训练数据示例与损失计算

以训练文本为例：
> *"The class was about how agents work, and how to build AI systems that use tools, retrieve information, and carry out tasks across multiple steps…"*

- **Slide 95-98**：给定前缀 `The class was about`，训练数据中的真实下一个词元（Ground Truth）是 `how`。模型预测 `how` 的概率为 `0.0124`。
- **Slide 99**：计算该位置的损失值：

$$\text{Loss} = -\log(0.0124) = 1.907$$

---

## Slide 100: 交叉熵损失（Cross Entropy Loss）

对词表中的每一个词元（For every token in the vocabulary）计算交叉熵损失：

$$\mathcal{L} = -\sum_{i=1}^{|V|} y_i \log P(w_i)$$

- $y_i = 1$：当该词元是训练数据中的真实目标词元时（1 when this is the token in the data）；
- $y_i = 0$：当该词元不是真实目标词元时（0 when this is not the token in the data）；
- $\log P(w_i)$：模型对该词元预测的对数概率（log probability of that token）。

---

## Slide 101: 预训练（Pretraining）

> 章节小标题：Pretraining（预训练）

---

## Slide 102: 预训练数据处理流水线（Data）

展示从原始文本到最终训练数据的标准过滤与清洗管线：

```text
原始文本 (Text)
  ├──► 文本提取 (Extraction)
  ├──► 基于规则的过滤 (Rule-Based Filters)
  ├──► 去重 (Deduplication)
  ├──► 语种识别 (Lang ID) & HTML 清洗
  └──► 质量过滤 (Quality Filters)
          │
          ▼
  最终训练数据 (Final Training Data)
```

---

## Slide 103: 预训练数据——DataComp-LM

> [原幻灯片本页主要为图示/图片：展示 DataComp-LM 数据构建流程与实验结果]

> 图片来源：*DataComp-LM: In Search of the Next Generation of Training Sets for Language Models* | arXiv:2406.11794

---

## Slide 104: 预训练数据——Nemotron-CC-Math

> [原幻灯片本页主要为图示/图片：展示大规模数学预训练数据集构建管线]

> 图片来源：*Nemotron-CC-Math: A 133 Billion-Token-Scale High Quality Math Pretraining Dataset* | arXiv:2508.15096

---

## Slide 105: DCLM 数据集样例（Examples of Data from DCLM）

本页展示了来自 DataComp-LM (DCLM) 语料的多样化真实网页文本片段：
1. **烘焙/烹饪文章片段**：*"It's 7 a.m. at the Culinary Institute of America at Greystone. Chef John Difilippo is in front of his baking and pastry class, explaining the difference between a pie and a tart..."*
2. **AnimeSuki 论坛讨论帖**：用户 `tedybearsoka` 询问推荐黑客题材配音动画，`SeijiSensei` 回复推荐 *Summer Wars*、*Dennou Coil* 与 *Real Drive*（包含论坛界面残留文字如 `Register to view this Article`）。
3. **Fortran 技术文档（8.48 EOSHIFT — End-off shift function）**：详细描述数组移位函数 `EOSHIFT(ARRAY, SHIFT[,BOUNDARY, DIM])` 的参数、边界类型与返回值表格。

---

## Slide 106: 预训练数据——The Pile

> [原幻灯片本页主要为图示/图片：展示 The Pile 数据集的各子领域数据构成比例]

> 图片来源：*The Pile: An 800GB Dataset of Diverse Text for Language Modeling* | arXiv:2101.00027

---

## Slide 107: 数据配比（Data Mixing）

> [原幻灯片本页主要为图示/图片：展示语言模型训练全过程中的动态数据配比框架]

> 图片来源：*Olmix: A Framework for Data Mixing Throughout LM Development* | arXiv:2602.12237

---

## Slide 108: 中期训练（Midtraining）

> 章节小标题：Midtraining（中期训练）

---

## Slide 109: 调整数据配比聚焦目标领域

**调整你的数据配比，使其更加聚焦于你的目标领域（例如数学、代码等）。**

> 图片来源：*Curating 25 Trillion Tokens for LLM Pretraining* | https://openathena.ai

---

## Slide 110: 将目标领域数据混入“预训练”阶段通常有益

**在“预训练”阶段混入更多目标领域的数据往往能够带来性能提升（Mixing in more of your target domain data into "pretraining" tends to help）。**

> 图片来源：*The Finetuner's Fallacy: When to Pretrain with Your Finetuning Data* | arXiv:2603.16177

---

## Slide 111: 中期训练弥合预训练与后训练的分布差异

> [原幻灯片本页主要为图示/图片：说明 Midtraining 如何作为桥梁连接 Pretraining 与 Posttraining 的数据分布]

> 图片来源：*Midtraining Bridges Pretraining and Posttraining Distributions* | arXiv:2510.14865

---

## Slide 112: 后训练（Posttraining）

> 章节小标题：Posttraining（后训练）

---

## Slide 113: 指令微调（Instruction Finetuning）

> [原幻灯片本页主要为图示/图片：展示大规模指令微调（如 Flan 系列模型）范式]

> 图片来源：*Scaling Instruction-Finetuned Language Models* | arXiv:2210.11416

---

## Slide 114: 从人类偏好中学习（Learning from Human Preferences）

> [原幻灯片本页主要为图示/图片：展示 InstructGPT 的 SFT、奖励模型训练与 PPO 强化学习三阶段流程]

> 图片来源：*Training language models to follow instructions with human feedback* | arXiv:2203.02155

---

## Slide 115: 人类反馈存在的问题（Problems with Human Feedback）

- 人类标注员（Human annotators）可能并不可靠。
- 每个人的偏好各不相同（Everyone has different preferences）。
- 容易在模型优化中诱发不良激励，例如**阿谀奉承（Sycophancy）**、**盲目权威感（Authoritativeness）**。
- 标注数据本身的采集过程可能存在伦理问题（sourced unethically）。

> 幻灯片灵感来源：CS329X

---

## Slide 116: 基于可验证奖励的强化学习（Reinforcement Learning with Verifiable Rewards, RLVR）

- 让奖励信号变得**可验证（Verifiable）**。
- 非常适合**数学（Math）**与**代码（Code）**等客观任务！
- 需要非常谨慎地设计**验证器（Verifier）**。

**常见的可验证奖励（Verifiable Rewards）形式：**
- 单元测试（Unit Tests）
- Lean 形式化证明（Lean Proof）
- 精确匹配（Exact Match）
- 系统状态检查（System state）
- ……

> 图片来源：*DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* | arXiv:2402.03300

---

## Slide 117-118: 面向智能体的专项训练（Agent-Specific Training, E.g. SWE-Smith）

### Slide 117: SWE-smith 概览
> [原幻灯片本页主要为图示/图片：展示软件工程智能体（SWE Agents）大规模数据合成与训练流程]

### Slide 118: SWE-Smith 详细架构图
> [原幻灯片本页主要为图示/图片：展示 SWE-smith 如何基于真实代码仓库自动构建可验证任务与执行环境以训练智能体]

> 图片来源：*SWE-smith: Scaling Data for Software Engineering Agents* | arXiv:2504.21798

---

## Slide 119: 大语言模型推理（LLM Inference）

> 章节导引：Language Models? | Architecture | Training | **Inference** | LLMs for Agents

---

## Slide 120: 预填充与解码（Prefill and Decode）

> 章节小标题：Prefill and Decode（预填充与解码）

---

## Slide 121: GPU 硬件基础（GPUs）

> [原幻灯片本页主要为图示/图片：GPU 与 CPU 架构对比（大量算术逻辑单元 ALU vs 大容量缓存与控制逻辑）]

> 图片来源：https://developer.nvidia.com/blog/cuda-refresher-reviewing-the-origins-of-gpu-computing/

---

## Slide 122: 屋顶线性能模型（Roofline Performance Model）

> [原幻灯片本页主要为图示/图片：展示算术强度（Arithmetic Intensity）与内存带宽受限（Memory-bound）/ 计算受限（Compute-bound）边界的 Roofline 模型图]

> 图片来源：https://docs.nersc.gov/tools/performance/roofline/

---

## Slide 123: 预填充与解码阶段性能特征（Prefill and Decode）

> [原幻灯片本页主要为图示/图片：展示 LLM 推理中 Prefill 并行处理输入提示词与 Decode 逐词元自回归生成阶段的性能特征]

> 图片来源：https://huggingface.co/blog/tngtech/llm-performance-prefill-decode-concurrent-requests

---

## Slide 124: 预填充（Prefill）

> [原幻灯片本页主要为图示/图片：展示在 Prefill 阶段，输入序列 `The`、`class`、`was`、`about` 的所有词元可一次性并行通过 Transformer 计算 $Q, K, V$ 与输出]

---

## Slide 125-132: 解码（Decode）逐步演示

通过连续动画展示在不使用 KV Cache 时逐词元自回归解码的计算过程（对比内存清理与重复计算）：
- **Slide 125-126**：输入 `The`，计算注意力并生成输出，随后清除临时激活内存。
- **Slide 127-128**：输入 `The`、`class`，重新计算并生成下一个词元。
- **Slide 129-130**：输入 `The`、`class`、`was`，再次对整个前缀计算注意力。
- **Slide 131-132**：输入 `The`、`class`、`was`、`about`，每次生成新词元都要重复计算历史词元的特征，造成大量冗余计算。

---

## Slide 133: 键值缓存（KV Cache）

为了消除解码阶段对历史词元的重复计算，我们将每个历史词元计算出的 **$K^T$ 和 $V$ 向量缓存下来（KV Cache）**，后续生成新词元时直接复用历史缓存。

---

## Slide 134: 屋顶线模型下的 Decode 与 Prefill

在 Roofline Performance Model 图表上标出两个阶段的位置：
- **Prefill（预填充）**：处于右侧斜率平台之上，属于**计算受限（Compute-bound）**（高算术强度）。
- **Decode（解码）**：处于左侧斜坡区域，属于**访存带宽受限（Memory-bound）**（每步仅生成 1 个词元却需搬运大量模型权重与 KV Cache）。

> 图片来源：https://docs.nersc.gov/tools/performance/roofline/

---

## Slide 135: 推理性能指标（Metrics）

> [原幻灯片本页主要为图示/图片：结合 Roofline 模型标注 LLM 推理关键性能指标，如首字延迟 TTFT 与词元生成间隔 ITL/吞吐量等]

> 图片来源：https://docs.nersc.gov/tools/performance/roofline/

---

## Slide 136-137: 投机解码（Speculative Decoding）

### Slide 136: 投机解码工作原理
通过一个轻量级的**草稿模型（Draft Model）**快速串行预测多个未来词元（如 `Once` $\to$ `upon` $\to$ `a` $\to$ `time` $\to$ `there`），然后交由**目标大模型（Target Model）**一次性并行验证这些草稿词元（类似 Prefill 的高效并行校验），若通过则直接接受多个词元，从而加速解码。

> 图片灵感来源：*Speed Up LLM Inference with Speculative Decoding* | medium.com

### Slide 137: 领域可预测性与加速效果
**某些领域比其他领域更具可预测性（Some domains are more predictable than others）**（例如代码补全和固定格式文本通常能获得更高的草稿接受率）。

> 图片来源：*Accelerating Large Language Model Decoding with Speculative Sampling* | arXiv:2302.01318

---

## Slide 138: 推理时扩展 / 测试时扩展（Inference Time Scaling / Test Time Scaling）

> 章节小标题：Inference Time Scaling (Test Time Scaling)

---

## Slide 139: 思维链（Chain of Thought）

> [原幻灯片本页主要为图示/图片：展示标准提示与 Chain-of-Thought 提示在复杂推理任务上的对比]

> 图片来源：*Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* | arXiv:2201.11903

---

## Slide 140: 推理大语言模型（Reasoning LLM）示例

**问题（Query）：**
一件夹克售价 \$80。商店先将价格提高 25%，随后对新价格打 25% 的折扣（即七五折）。最终价格是多少？

| 传统大语言模型（Traditional LLM） | 推理大语言模型（Reasoning LLM） |
| :--- | :--- |
| 涨价 25% 后，夹克价格为：<br>\$80 × 1.25 = \$100。<br>25% 的折扣应用于该新价格：<br>\$100 × 0.75 = \$75。 | 加 25% 再减 25% 表面上似乎没有变化，让人以为最终价格是 \$80。<br>等等……这种抵消需要两个百分比基于相同的基准金额。但在这里，折扣是应用于涨价后的价格。<br>因此，涨价金额是 \$80 的 25%，即 \$20，使价格涨至 \$100。接着折扣是 \$100 的 25%，即 \$25，使价格降至 \$75。<br>让我核对一下：\$80 + \$20 − \$25 = \$75。好的。<br>这件夹克的最终价格是 \$75，比原价低了 \$5。 |

> 图片灵感来源：https://magazine.sebastianraschka.com/p/controlling-reasoning-effort-in-llms

---

## Slide 141: 推理大语言模型与测试时计算曲线

> [原幻灯片本页主要为图示/图片：展示推理模型随着推理思考词元数/计算预算增加的性能变化曲线]

> 图片来源：https://magazine.sebastianraschka.com/p/controlling-reasoning-effort-in-llms

---

## Slide 142: 推理努力程度分级（Max / Medium / Low）

展示通过调节推理强度档位（**Max / Medium / Low**）来权衡延迟、Token 消耗与准确率。

> 图片来源：https://openai.com/index/introducing-gpt-6-sol-and-luna/

---

## Slide 143: 设置推理等级示例（Setting the Reasoning Level, GPT-OSS）

通过在系统提示词（System Prompt）中指定推理强度参数来控制模型思考深度：

- **System Prompt**: `Reasoning: low` / `Reasoning: medium` / `Reasoning: high`
- **User Prompt**: `Solve this math problem...`

---

## Slide 144: 控制推理努力程度的实现方法（Some ways it is done）

1. **Inkling（Thinking Machines）**：
   - 在强化学习奖励设计中引入预算惩罚：正确奖励 `1`，错误奖励 `0`，错误且超出预算奖励 `-1`。
   - 针对低推理努力程度将惩罚系数 $\lambda$（Lambda）设高；针对高推理努力程度将 $\lambda$ 设低。
2. **Kimi K3（Moonshot）——多教师蒸馏（Multi Teacher Distillation）**：
   - 分别在 **High**、**Med**、**Low** 不同推理努力程度下构建通用任务（General Task）、通用智能体（General Agent）与编程智能体（Coding Agent）的教师模型（Teachers），再共同蒸馏到同一个学生模型（Student）中。

---

## Slide 145-146: 通过重复采样实现扩展（Scaling with Repeated Sampling）

> [原幻灯片 145-146 页主要为图示/图片：展示在存在验证器时，随着重复采样次数 $k$（Pass@k）的增加，问题解决率随推理计算量显著提升的曲线图]

> 图片来源：*Large Language Monkeys: Scaling Inference Compute with Repeated Sampling* | arXiv:2407.21787

---

## Slide 147-148: 如果没有验证器怎么办？自洽性（Self-Consistency）

> [原幻灯片 147-148 页主要为图示/图片：展示通过采样多条不同的思维链推理路径，并对最终答案进行多数投票（Majority Voting）以提升推理准确率的方法]

> 图片来源：*Self-Consistency Improves Chain of Thought Reasoning in Language Models* | arXiv:2203.11171

---

## Slide 149: 面向智能体的 LLM（LLMs for Agents）

> 章节导引：Language Models? | Architecture | Training | Inference | **LLMs for Agents**

---

## Slide 150: 面向智能体的 LLM 概览图示

> [原幻灯片本页主要为图示/图片：面向智能体的大语言模型应用示意过渡页]

---

## Slide 151: 结构化输入与输出（Structured I/O）

> 章节小标题：Structured I/O（结构化输入/输出）

---

## Slide 152: 为什么需要结构化输入/输出（Motivating Structured I/O）

**复合 AI 系统（Compound AI Systems）需要组件之间就如何通信建立一套共享契约（a shared contract）。**

> 图片来源：https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/

---

## Slide 153-154: 受限解码（Constrained Decoding）

- 强制大语言模型按照特定结构（如 JSON Schema、正则表达式或语法规则）进行输出。
- **SGLang** 使用**有限状态机（Finite State Machines, FSM）**来实现高效受限解码（同时包含其他底层推理优化）。

> 图片来源：*SGLang: Efficient Execution of Structured Language Model Programs* | arXiv:2312.07104

---

## Slide 155: DSPy 签名（DSPy Signatures）

> [原幻灯片本页主要为图示/图片：展示 DSPy 框架中使用声明式签名定义输入输出字段的架构图]

> 图片来源：https://dspy.ai/current/

---

## Slide 156: 深入解析 DSPy Signatures（Peek inside）

展示 DSPy 在底层自动编译生成的结构化系统提示词与用户提示词模板：

**System Prompt：**
```text
Your input fields are:
1. `message` (str):
Your output fields are:
1. `name` (str):
2. `email` (Union[str, NoneType]):
3. `intent` (Literal['meeting', 'intro', 'follow-up']):
All interactions will be structured in the following way, with the appropriate values filled in.

[[ ## message ## ]]
{message}

[[ ## name ## ]]
{name}

[[ ## email ## ]]
{email} # note: the value you produce must adhere to the JSON schema: {"anyOf": [{"type": "string"}, {"type": "null"}]}

[[ ## intent ## ]]
{intent} # note: the value you produce must exactly match (no extra characters) one of: meeting; intro; follow-up

[[ ## completed ## ]]

In adhering to this structure, your objective is:
Extract contact info.
```

**User Prompt：**
```text
[[ ## message ## ]]
I'm Sarah(sarah@acme.co). Meet Thursday?

Respond with the corresponding output fields, starting with the field `[[ ## name ## ]]`, then `[[ ## email ## ]]` (must be formatted as a valid Python Union[str, NoneType]), then `[[ ## intent ## ]]` (must be formatted as a valid Python Literal['meeting', 'intro', 'follow-up']), and then ending with the marker for `[[ ## completed ## ]]`.
```

---

## Slide 157: 约束模型输出——分类器（Constrain the Model: Classifiers）

**在表征嵌入（Embeddings）之上训练一个小型分类头（Small head），将其直接映射到类别标签。**

> 图片来源：https://jalammar.github.io/a-visual-guide-to-using-bert-for-the-first-time/

---

## Slide 158: 约束模型输出——System One 模型（System One Models）

**当下很流行的术语，大致指具备可适配选项的分类器（用于快速“决策”）。**

> 图片来源：https://contrastive-lm.notion.site/

---

## Slide 159: 示例——工具调用（Example: Tool Calling）

> [原幻灯片本页主要为图示/图片：展示模型在文本生成中插入结构化 API 调用标记并获取返回结果的 Toolformer 示例]

> 图片来源：*Toolformer: Language Models Can Teach Themselves to Use Tools* | arXiv:2302.04761

---

## Slide 160: 上下文工程（Context Engineering）

> 章节小标题：Context Engineering（上下文工程）

---

## Slide 161: AI 智能体的有效上下文工程图示

> [原幻灯片本页主要为图示/图片：展示 Anthropic 关于智能体有效上下文工程（Effective Context Engineering for AI Agents）的核心组件示意图]

> 图片来源：https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

---

## Slide 162: 智能体的上下文中包含什么？（What goes in the context of an agent?）

- **系统提示词（System Prompt）**
- **消息历史（Message History）**
- **记忆（Memories）**
- **工具调用结果（Tool Call Results）**
- **附加文件（Attached Files）**

---

## Slide 163-164: 为什么不把所有信息都塞进上下文？上下文腐化（Context Rot）

**随着上下文长度的不断膨胀，模型在长上下文中进行精确推理和信息聚合的能力会出现退化——即“上下文腐化（Context Rot）”。**

> [原幻灯片 163-164 页展示 OOLONG 基准测试中随上下文长度增加模型准确率下降的实验图表]

> 图片来源：*OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities* | arXiv:2511.02817

---

## Slide 165: 构建上下文没有唯一标准答案

- 构建上下文没有唯一固定的方式，这将是你在 **HW1** 中亲自实验探索的内容。
- 接下来我们将提供一些实用的工程技巧与考量因素。

> 图片来源：*OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities* | arXiv:2511.02817

---

## Slide 166: 避免上下文膨胀——精简工具（Avoid bloat）

- 有时候你只需要少数几个核心工具就足够了。例如 **Pi** 仅配备了 `read`、`write`、`edit` 和 `bash` 四个工具。

> 图片来源：https://arena.ai/blog/coding-agents-harness-tax

---

## Slide 167: 避免上下文膨胀——使用检索（Avoid bloat）

- 使用**检索（Retrieval）**技术按需找回最相关的记忆或文件。
- **关于这一部分，下一讲（RAG）会有更详细的介绍！**

> 图片来源：https://developer.nvidia.com/blog/build-a-rag-agent-with-nvidia-nemotron/

---

## Slide 168-169: 顺序追加内容，避免使 KV Cache 失效

- **Slide 168**：**顺序追加（Add sequentially）**新词元（如在 `The class was about` 尾部追加），历史词元的 $K^T, V$ 可以直接沿用，不会破坏 KV Cache 命中率。
- **Slide 169**：**避免修改前缀（Avoid invalidating the KV Cache）**——如果在序列中间插入或修改了一个词（例如在开头前插入 `Actually` 变成 `Actually The class was...`），**后续所有词元的位置嵌入（Position Embeddings）都会随之改变**，导致已缓存的 KV Cache 全部失效（Invalidated），不得不重新进行 Prefill 计算！

---

## Slide 170: 用实验评估上下文设计决策（Evaluate context choices empirically）

- 你可以搭建基准测试（Benchmarks）或评估集（Evals），对上下文工程的每一项改动进行量化验证。

> 图片来源：*Toolformer: Language Models Can Teach Themselves to Use Tools* | arXiv:2302.04761

---

## Slide 171: 上下文压缩（Compaction）

- 当你的智能体运行到需要执行压缩（Compaction）时，上下文通常已经变得极其漫长。
- 此时需要做出的新决策是：**在新上下文中应该保留什么**。
  - **保留过多**：很快又会触及长度上限，不得不再次触发压缩。
  - **丢弃过多**：可能会丢失完成当前任务所必需的关键上下文信息。

> 图片来源：https://www.threads.com/@therundownai

---

## Slide 172-173: 不同的工程哲学——递归语言模型（Recursive LMs, RLMs）

### Slide 172: Recursive LMs (RLMs) 论文引入
> 论文来源：*Recursive Language Models* | arXiv:2512.24601

### Slide 173: Recursive LMs (RLMs) 工作机制图示
> [原幻灯片本页主要为图示/图片：展示递归语言模型如何将长上下文作为外部环境/变量进行递归拆解与调用的执行架构图]

> 图片来源：https://alexzhang13.github.io/blog/2025/rlm/

---

## Slide 174-175: 总结（Summary）

### Slide 174: 章节结束导引
> 章节导引：Language Models? | Architecture | Training | Inference | LLMs for Agents

### Slide 175: 本讲知识要点回顾
- **什么是语言模型？（What are Language Models?）**
- **语言模型架构（Language Model Architecture）**：Transformers、Linear Attention
- **语言模型训练（Language Model Training）**：Pretraining、Midtraining、Posttraining、Agent Training
- **语言模型推理（Language Model Inference）**：Prefill/Decode、Inference Time Scaling
- **面向智能体的 LLM（LLMs for Agents）**：Structured I/O、Context Engineering

---

## Slide 176: 下讲预告

**周三见，我们将深入探讨检索增强生成（RAG）！（See you on Wednesday for RAG!）**
