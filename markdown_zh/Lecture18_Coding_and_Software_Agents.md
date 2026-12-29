# 第 18 讲：编程与软件智能体（Coding & Software Agents）

## 课程元信息

| 项目 | 内容 |
| :--- | :--- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次标识** | Lecture 18: Coding & Software Agents |
| **授课教师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | Mon Nov 30, 2026 |
| **官方课件（PDF）** | https://web.stanford.edu/class/cs329z/slides/lecture18.pdf |
| **课程视频** | https://youtu.be/kx6314HoVPI |
| **总页数** | 84 页 |

### 本讲核心概览

- **形式化定义**：在研究语境下，将「编程智能体（Coding Agent）」形式化定义为 `ReAct` 范式的一种特定实例化——以终端（terminal）作为环境、以 bash 代码作为动作空间（action space）。
- **历史演进**：梳理「会编程的机器」从 1950 年代编译器与符号化程序合成（归纳合成、演绎合成），到 2010–2020 年代神经代码生成与早期语言模型（`code2vec`、`NL2Bash`、`CodeBERT`、`CodeBLEU`）的发展脉络。
- **评测范式转型（Evaluation Pt. 1）**：剖析推动代码评测从「文本语义相似度」转向「终端交互式执行 + 单元测试验证」的三大关键观察（代码相似度并不重要、编程是交互式的、真实软件工程任务远比面试题复杂），引出 `HumanEval`、`InterCode` 与 `SWE-bench`。
- **智能体与脚手架设计（Agents）**：探讨为什么无法直接把大模型（LM）接入原始终端，并回顾从 RAG 基线到 `SWE-agent`（ACI / Harness / Scaffold）、上下文管理以及后续各类架构创新（`AutoCodeRover`、`OpenHands`、`Agentless`、`SWE-search`、`mini-SWE-agent`、`live-SWE-agent`）的演进；随着模型能力增强，脚手架趋于极简并回到类似 `InterCode` 的纯 bash 交互。
- **评测与能力共生（Evaluation Pt. 2）**：总结现代前沿评测基准如何围绕真实软件任务与模型能力共同演化，涵盖仓库与语言扩展（`SWE-bench` 系列）、通用终端任务（`Terminal-bench`）、模型训练能力（`MLE-bench`、`PaperBench`、`PostTrainBench`）、从零构建代码库（`Commit0`、`NL2Repo`、`ProgramBench`）、网络安全（`CyBench`、`CyberGym`）及自主发现并修复 Bug（`SWE-sweep`、`SWEeper-bench`）。

---

## Slide 1: 课程封面——编程与软件智能体（Coding & Software Agents）

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：Coding & Software Agents
- **主讲人**：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程路线图（Roadmap）

**Coding & Software Agents**

- 什么是编程/软件工程智能体（What’s a coding/SWE-agent?）——（5 分钟）
- 会编程的机器：简史（Machines that Code: A Brief History）——（10 分钟）
- 会编程的语言模型：评测篇（上）（LMs that Code: Evaluation Pt. 1）——（30 分钟）
- 会编程的语言模型：智能体篇（LMs that Code: Agents）——（30 分钟）
- 会编程的语言模型：评测篇（下）（LMs that Code: Evaluation Pt. 2）——（5 分钟）

> **核心摘要（tl;dr）**：本讲在研究语境下对「编程智能体（coding agent）」进行形式化定义，并梳理评测基准与智能体设计如何协同演进，最终催生出当今基于语言模型（LM-based）的现代编程系统。

---

## Slide 3: 什么是编程智能体？（What’s a Coding Agent?）

> [原幻灯片本页主要为图示/图片]

---

## Slide 4: 什么是编程智能体？（行业现状）

编程智能体的广告牌随处可见！代表系统包括：OpenHands、Claude Code、Codex、Cursor、Devin、Factory、Muse Code、Antigravity、GitHub Copilot、xAI Grok Code。

---

## Slide 5: 什么是编程智能体？（回顾 ReAct）

回顾我们在前几讲中讨论过的最突出的智能体设计模式之一：`ReAct`（Yao et al., 2023）。

---

## Slide 6: 什么是编程智能体？（ReAct 交互范式）

`ReAct` 引入了一种提示范式（prompting paradigm），使语言模型能够通过「动作—观测（action-observation）」循环与环境进行有效交互。

- 参考框架：CoALA [Sumers et al., 2023]

---

## Slide 7: 什么是编程智能体？（形式化定义）

我们将「编程智能体（coding agent）」形式化定义为 `ReAct` 架构的一种特定实例化（instantiation）：
- **环境（Environment）**：终端（terminal）
- **动作空间（Action Space）**：bash 代码

> 参考：[Yang et al., 2024]

---

## Slide 8: 什么是编程智能体？（评测任务）

我们在可在终端中完成的任务上评测编程智能体，例如修复 GitHub Issue，或从零开始编写整个代码库（即 vibe coding / 氛围编程）。

> 参考：[Jimenez et al., 2023]

---

## Slide 9-11: 什么是编程智能体？（代码执行与状态反馈循环）

智能体编写代码，随后通过命令行界面（CLI）接收代码执行后的标准输出（standard output）。所执行的代码也可能改变环境状态。随后不断重复这一循环！

- 参考：ProgramBench [Yang 2026]

> [原幻灯片第 9–11 页包含逐步展开的交互流程示意图]

---

## Slide 12: 会编程的机器：简史（Machines that Code: A Brief History）

或者换句话说：「在『AI 编程』这一叫法出现之前的 AI 编程」（“AI coding before it was called AI coding”）。

---

## Slide 13: 会编程的机器（演进主线）

编程系统从**符号化合成（symbolic synthesis）**演进到了**神经代码生成（neural code generation）**。

---

## Slide 14: 会编程的机器（1950 年代：编译器）

- **[1950s]**：编译器（Compilers）通常被视为第一批「能够编写代码」的机器。用户提供高级语言编写的程序，机器为其生成汇编代码。
- 这一阶段被称为「自动编程（“Automatic Programming”）」。
- 示例：Fortran 到汇编语言（Fortran to Assembly）。

---

## Slide 15: 会编程的机器（1960 年代：程序合成）

- **[1960s]**：程序合成（Program Synthesis）作为编程语言（Programming Languages）领域的子方向，代表了从规范（specification）自动生成程序的早期探索。

---

## Slide 16-18: 会编程的机器（归纳合成 Inductive Synthesis）

**归纳合成（Inductive Synthesis）**引入了「从示例编程（programming from examples）」的概念：给定一组输入/输出对（input/output pairs），生成一个满足要求的程序（将该过程建模为在搜索空间中进行搜索）。

> [原幻灯片第 16–18 页包含逐步展开的图示]

---

## Slide 19: 会编程的机器（1980 年代：演绎合成 Deductive Synthesis）

- **[1980s]**：**演绎合成（Deductive Synthesis）**接收形式化规范（formal specification，例如约束条件 constraints、不变量 invariants），随后通过形式化证明或保持正确性的重写规则（correctness-preserving rewrites）逐步推导出程序，从而实现「构造即正确（correct by construction）」。

---

## Slide 20: 会编程的机器（2010 年代：自然语言规范与神经方法兴起）

- **[2010s]**：研究者开始将自然语言（natural language）作为一种规范格式进行探索。多篇论文指出，编程语言与自然语言之间其实并没有那么截然不同。

---

## Slide 21: 会编程的机器（程序归纳与神经程序合成）

越来越多的方法开始走向神经网络化（neural）。研究者训练模型既能够像程序一样运行（**「程序归纳（program induction）」**），也能够直接编写程序（**「程序合成（program synthesis）」**）。

---

## Slide 22: 会编程的机器（2020 年代：code2vec）

到了 2020 年代，涌现出多项研究将早期语言模型（如 BERT、ELMo）的组件（如训练与评测方式）迁移并应用于编程任务。

- **代表工作**：`code2vec`（Alon et al. 2018）

---

## Slide 23: 会编程的机器（2020 年代：NL2Bash）

到了 2020 年代，涌现出多项研究将早期语言模型（如 BERT、ELMo）的组件（如训练与评测方式）迁移并应用于编程任务。

- **代表工作**：`NL2Bash`（Lin et al. 2018）

---

## Slide 24: 会编程的机器（2020 年代：CodeBERT）

到了 2020 年代，涌现出多项研究将早期语言模型（如 BERT、ELMo）的组件（如训练与评测方式）迁移并应用于编程任务。

- **代表工作**：`CodeBERT`（Feng et al. 2020）

---

## Slide 25: 会编程的机器（2020 年代：CodeBLEU）

到了 2020 年代，涌现出多项研究将早期语言模型（如 BERT、ELMo）的组件（如训练与评测方式）迁移并应用于编程任务。

- **代表工作**：`CodeBLEU`（Ren et al. 2020）

---

## Slide 26: 会编程的语言模型：评测篇（上）（LMs that Code: Evaluation Pt. 1）

> [原幻灯片本页主要为图示/图片]

---

## Slide 27: 评测篇（上）：2020 年前后的方法与评测现状

截至这一阶段：
- 我们已经拥有了能够对程序进行建模与生成的神经方法：
  - `Code2Vec`、`CodeBERT`：将代码和查询转换为嵌入表示（embeddings）。
  - `CodeXGlue`、`CodeT5`、`PLBart`：实现自然语言到代码的转换（Natural Language to coding）。
- 对于生成式方法，当时通常通过**生成程序与参考程序 `(output, reference)` 之间的文本相似度**来评测：
  - `CodeBLEU`：针对代码语义进行校准的 BLEU 指标。

> 接下来，一系列快速演进的关键观察将代码评测从「简单程序的语义相似度」推动到了「基于真实 GitHub 代码库的执行式评测」。

---

## Slide 28: 观察 1：代码相似度其实并不重要……

**Observation 1: Code similarity doesn’t really matter…**

---

## Slide 29: （1）代码相似度其实并不重要……（功能等价性）

你可以写出外观截然不同的代码，但它们完全可以实现相同的目的。

---

## Slide 30: （1）代码相似度其实并不重要……（HumanEval）

`HumanEval` 引入了对会编程的语言模型进行**基于执行的评测（execution-based evaluation）**。

---

## Slide 31: （1）代码相似度其实并不重要……（HumanEval 单元测试机制）

`HumanEval` 不再使用代码相似度，而是通过**单元测试（unit tests）**来验证问题解答的正确性：

> “在这项工作中，我们专注于根据文档字符串（docstrings）生成独立 Python 函数的任务，并通过单元测试自动评估代码样本的正确性。这与自然语言生成形成了鲜明对比——在自然语言生成中，样本通常依赖启发式指标或人类评估者来评判。为了准确地对模型进行基准测试，我们构建了一个包含 164 个原创编程问题及其单元测试的数据集。这些问题评估语言理解、算法以及简单数学能力，其中部分题目可比肩简单的软件工程面试题。我们在 https://www.github.com/openai/human-eval 发布了该数据集及评测框架。”

---

## Slide 32: （1）代码相似度其实并不重要……（HumanEval 题目难度）

`HumanEval` 中的题目相当于简单到中等难度的技术面试题。

---

## Slide 33: （1）代码相似度其实并不重要……（解的多样性）

即使面对完全相同的任务，编程智能体也不会始终写出完全一致的解决方案。

---

## Slide 34: 观察 2：编程是交互式的（Coding is interactive）

人类处理编程任务遵循 **编写 → 执行 → 修改（write → execute → revise）** 的循环。

我们同样应当在带有**执行反馈（execution feedback）**的多轮循环（multi-turn loop）中评测语言模型。

---

## Slide 35: （2）编程是交互式的（静态函数补全的局限）

`HumanEval`、`APPS`、`MBPP` 全都是在函数补全（function-completion）风格的任务上评测模型。

- 参考：`APPS`（Hendrycks et al. 2021）

---

## Slide 36: （2）编程是交互式的（引入 ReAct 与终端环境）

与其要求模型直接一步生成最终答案，不如应用 `ReAct` 范式，为语言模型提供一个终端环境（terminal environment），使其能够逐步迭代完善自己的答案。

---

## Slide 37: （2）编程是交互式的（InterCode 框架）

与其要求模型直接一步生成最终答案，不如应用 `ReAct` 范式，为语言模型提供一个终端环境，使其能够逐步迭代完善自己的答案。

> “人类以一种本质上具有交互性的方式编写代码，并依赖持续的执行反馈来纠正错误、消除歧义以及分解任务。尽管大语言模型（LLMs）近期展现出了令人瞩目的编程能力，但现有的编程基准测试大多将其视为静态的『指令到代码』序列转导（sequence transduction）过程，这容易引发错误传播，并导致生成代码与最终执行环境之间脱节。为弥补这一缺口，我们推出了 `InterCode`——一个轻量级、灵活且易用的框架，将交互式编程建模为标准的强化学习（RL）环境，以代码作为动作（actions），以执行反馈作为观测（observations）。”

---

## Slide 38-39: （2）编程是交互式的（交互流程示意）

与其要求模型直接一步生成最终答案，不如应用 `ReAct` 范式，为语言模型提供一个终端环境，使其能够逐步迭代完善自己的答案。

> [原幻灯片第 38–39 页包含逐步展开的交互示意图]

---

## Slide 40-41: （2）编程是交互式的（实验结论）

当模型获得通过终端编写并调试答案的机会时，它们在**所有任务上的表现均一致提升**。

> [原幻灯片第 40–41 页包含性能对比图表]

---

## Slide 42: 观察 3：现有题目无法真正反映有意义的真实世界软件工程

**Observation 3: Existing problems don’t really reflect meaningful, real-world SWE.**

---

## Slide 43: （3）真实的编程任务要困难得多（面试阶段 vs 实际工作）

……好吧，严格来说，`HumanEval` 反映的只是现实世界编程中的「面试」阶段。

---

## Slide 44: （3）真实的编程任务要困难得多（真实代码库的复杂性）

那么真实的软件工程工作究竟是什么样的？让我们看一看一个真实的**代码库（codebase）**：
- 庞大的功能 API 集合
- 复杂的依赖图（dependency graph）
- 详尽的文档体系
- 众多维护者（maintainers）以及多得多的用户

这带来了哪些核心挑战？
- 极长的上下文（Loooooong Context）
- 定位 Bug 以及需要修改的代码区域
- 理解函数之间的调用与依赖关系
- 遵循代码结构与编码风格（code structure + style）
- 不同的解决方案意味着不同的影响与后果（different implications）
- ……以及许许多多其他挑战！

---

## Slide 45: （3）真实的编程任务要困难得多（开源软件开发案例）

那么真实的软件工程工作究竟是什么样的？让我们看一个开源软件（OSS）开发的案例研究。

> [原幻灯片本页配有开源项目开发流程示意图]

---

## Slide 46-48: （3）真实的编程任务要困难得多（将 Issue-PR 对转化为编程任务）

我们能否尝试将这些 **Issue–PR（Pull Request）对**转化为一种编程评测任务？

> 参考：[Jimenez et al., 2023]（SWE-bench）
>
> [原幻灯片第 46–48 页逐步展示了从 GitHub Issue 与 PR 构建任务的示意图]

---

## Slide 49: （3）真实的编程任务要困难得多（早期模型表现）

模型在这一任务上举步维艰（表现非常吃力）。

---

## Slide 50: 评测篇（上）总结（Evaluation Pt. 1 Summary）

| 阶段 | 特征与评测方式 |
| :--- | :--- |
| **起点（2020 年）** | • 模型直接根据自然语言提示生成程序。<br>• 通过**输出与参考答案之间的语义相似度**来评测模型。 |
| **演进结果（2024 年）** | • 模型在**终端环境（terminal environment）**中编写并开发解决方案。<br>• 通过输出是否能**通过一组隐藏的单元测试（hidden unit tests）**来评测模型。 |

---

## Slide 51: 会编程的语言模型：智能体篇（LMs that Code: Agents）

> [原幻灯片本页主要为图示/图片]

---

## Slide 52: 智能体（从环境交互方式看脚手架设计）

| 阶段 | 特征与评测方式 |
| :--- | :--- |
| **起点（2020 年）** | • 模型直接根据自然语言提示生成程序。<br>• 通过输出与参考答案之间的语义相似度来评测模型。 |
| **演进结果（2024 年）** | • 模型在终端环境中编写并开发解决方案。<br>• 通过输出是否能通过一组隐藏的单元测试来评测模型。 |

> **关键问题**：模型性能在很大程度上受到「模型如何接触并与环境交互」的影响。我们能否通过设计**脚手架中间件（scaffold middleware）**来提升模型表现？

---

## Slide 53: 智能体（SWE-bench 初期基线：RAG 与 SWE-Llama）

`SWE-bench` 最初的基线方案是一个基于 **RAG（检索增强生成）** 的系统：给定一个 Issue，使用稀疏检索器（sparse retriever，原文作 spare retriever）识别相关文件，然后让模型修改选定的文件。

- **基础模型**：`CodeLlama-Python 7/13b`（基于 Code 与 Python 数据微调的 Llama 2 / Llamao）
- **训练数据集（SWE-bench-train）**：
  - 覆盖 37 个代码仓库（repositories）
  - 包含 19,000 个 Issue–PR 对
- **微调配置与产出模型**：
  - 采用 LoRA 微调（LoRA fine-tuning）
  - 序列长度高达 30K tokens（Seqs up to 30K tokens）
  - 使用 Flash Attention + 多卡序列并行处理（Multi-GPU Sequence Processing）
  - 得到模型：`SWE-Llama 7b`、`SWE-Llama 13b`

---

## Slide 54: 智能体（为什么不能直接把 GPT-4 接进终端？）

**为什么不能直接把 GPT-4 插入终端就完事？**

- **最简单的做法**：
  1. 语言模型（LM）提供 bash 动作
  2. 将标准输出（standard output）返回给语言模型
- **现实困境**：但语言模型很难直接理解原始的终端输出（raw terminal output）。
- **人类 vs. 语言模型**：人类依赖 `bash`、`VSCode` 和 `vim` 等工具来构建软件，但语言模型却无法直接使用它们。为什么？

---

## Slide 55: 智能体（语言模型与人类软件用户的差异）

语言模型（LMs）与人类软件用户存在本质差异：
- 在环境中采取**离散的步骤（discrete steps）**
- 对**带噪声的输入（noisy input）**高度敏感
- 无法依赖图形用户界面（GUIs）或视觉信息
- **但是**，它们完全可以从人类所使用的许多工具特性中受益（只要经过适当抽象与适配）

---

## Slide 56: 智能体（推出 SWE-agent）

**推出 `SWE-agent`**：将 `InterCode` 中引入的基于 `ReAct` 的编程循环，直接应用到 `SWE-bench` 任务上！

> 参考：[Yang et al., 2024]

---

## Slide 57: 智能体（ACI / Harness / Scaffold 等同义概念）

**「智能体计算机接口（Agent Computer Interface, ACI）」、「Harness」、「Scaffold（脚手架）」、「Agent（智能体）」** ⇐ 这些术语指代的都是同一个核心概念：**促进语言模型与终端环境进行交互的接口层**。

> 参考：[Yang et al., 2024]

---

## Slide 58-59: 智能体（为什么原生 InterCode 无法直接奏效？）

为什么原生 `InterCode`（模型输出 bash ⇒ 获取标准输出）没能直接跑通？

> [原幻灯片第 58–59 页包含具体失败示例或对比图示]

---

## Slide 60: 智能体（级联失败与上下文管理）

语言模型（如 Claude 3 Opus、GPT-4-Turbo）经常表现出**「级联失败（"cascading" failures）」**。

早期围绕**上下文管理（context management）**展开的探索，将其作为防止此类错误模式的干预手段：
- **将发生错误的动作（errant actions）从历史记录中移除**，似乎有助于提升模型性能。

---

## Slide 61: 智能体（性能提升与 InterCode 的呼应）

性能上的提升印证并呼应了 `InterCode` 此前在模型上所揭示的增益效果。

> [原幻灯片本页包含实验性能提升图表]

---

## Slide 62: 智能体（Harness 设计消融实验）

你可以对不同的 `Harness`（智能体交互接口/脚手架）设计选择进行消融实验（ablate），评估各自的影响。

> [原幻灯片本页包含消融实验结果图表]

---

## Slide 63: 智能体（轨迹分析）

对智能体执行轨迹（agent trajectories）进行分析，能够揭示出关于模型行为的有趣发现。

> [原幻灯片本页包含轨迹分析可视化图表]

---

## Slide 64: 智能体（2024 年至今：脚手架创新井喷）

- **[2024 - now]**：紧随其后的是脚手架（scaffold）创新的爆发式涌现。新一代脚手架展现出更高的性能、更优的成本效率，以及更先进的工具集。
- 数据来源参考：LLMStats

---

## Slide 65: 2024 至 2025 年中：从工作流到全面智能体化

- 在 **2024 年至 2025 年初**，研究者仍在同时探索基于智能体（agent-based）和基于工作流（workflow-based）的系统。
- 到了 **2025 年年中**，几乎所有 AI 编程系统都已转向**基于智能体（agent-based）**的架构。

---

## Slide 66: 智能体（AutoCodeRover）

`AutoCodeRover`（Zhang et al. 2024）仍然保持了更偏向 RAG 的路线，但对代码搜索空间进行了严格约束（heavily constrains the search）。

---

## Slide 67: 智能体（OpenHands）

`OpenHands`（Wang et al. 2024）在设计上与 `SWE-agent` 一脉相承，并对更广泛的工具集（broader toolkit）进行了系统研究，开展了更全面的评测。

- **思考**：编程智能体 = 通用智能体（Coding agents = general agents）？

---

## Slide 68: 智能体（Agentless）

`Agentless`（Xia et al. 2024）：与 `SWE-agent` 让模型自主决定每一步不同，`Agentless` 完全移除了自主决策环节，采用固定流水线（**定位 localize → 修复 repair → 验证 validate**），并以极低的成本取得了具有竞争力的结果。

---

## Slide 69: 智能体（SWE-search）

`SWE-search`（Antoniades et al. 2024）：与 `SWE-agent` 只沿着单一轨迹推进不同，`SWE-search` 通过**树搜索（tree search）**同时探索多条路径，并在遇到死胡同时进行回溯（backtracks），通过消耗更多测试时计算量（test-time compute）换取更优的结果。

---

## Slide 70: 智能体（mini-SWE-agent）

`mini-SWE-agent`（Lieret et al. 2025）：`SWE-agent` 曾主张语言模型需要定制化的交互接口；而 `mini-SWE-agent` 证明，一旦模型自身足够强大，**大约 100 行纯 bash 脚手架（bash-only scaffold）就已足够**——一切又回到了 `InterCode`！

---

## Slide 71: 智能体（live-SWE-agent）

构建在 `mini-SWE-agent` 之上的 `live-SWE-agent`（Xia et al. 2025）表明，模型甚至可以开始**在运行过程中即时合成属于自己的工具（synthesizing their own tools on the fly）**。

---

## Slide 72: 智能体（模型能力与商业化脚手架生态）

- **[2024 - now]**：`SWE-bench` 上的得分提升与底层模型能力的增强高度相关。
- 一批专门致力于打造强大智能体脚手架（scaffolds）的公司随之涌现，用以释放并放大智能体能力。

---

## Slide 73: 智能体篇总结（2024 → 2025 的演进）

| 阶段 | 核心范式与特征 |
| :--- | :--- |
| **起点（2024 年）** | • 智能体系统仍相当偏向工作流驱动（如 RAG）。 |
| **演进结果（2025 年）** | • 智能体系统高度以 `ReAct` 为核心——语言模型自己坐在「驾驶座」上主导决策。<br>• 随着模型能力变强，它们需要的人工「保姆式辅助」（babysitting，如繁复的提示词与特制工具）越来越少。 |

> **核心洞见**：脚手架创新不断涌现，随后模型又在这些脚手架环境中接受训练——这种**协同演化（co-evolution）**持续催生出性能极其强大、能够适应各类脚手架的模型。

---

## Slide 74: 会编程的语言模型：评测篇（下）（LMs that Code: Evaluation Pt. 2）

> [原幻灯片本页主要为图示/图片]

---

## Slide 75: 评测篇（下）：评测基准与模型能力的共生循环

评测基准（Evaluations）与模型能力已经形成了**共生关系（symbiotic）**：
1. 评测识别出当前模型表现不佳的、真实且高难度的任务。
2. 大规模构建与这些评测任务高度相似的任务及环境。
3. 在这些任务上对语言模型进行后训练（Post-train LMs）。
4. 不断重复（Repeat）。

本节将回顾学术界与工业界在不同时间段用来衡量模型性能的一系列评测基准。总体而言，各类评测都在持续探索并覆盖那些**尚未被现有基准追踪到的软件工程任务**。

---

## Slide 76: 评测篇（下）（基准演进概览图）

> [原幻灯片本页主要为图示/图片]

---

## Slide 77: 评测篇（下）：SWE-bench 后续扩展系列

`SWE-bench` 的后续工作进一步扩展了**编程语言、代码仓库以及功能类型**的覆盖范围。

---

## Slide 78: 评测篇（下）：Terminal-bench

我们能否超越「仅限于修改 GitHub 代码仓库」的任务范畴？

`Terminal-bench` 引入了**「任务大杂烩（task potpourri）」**风格的评测：由人工精心筛选并严格审校的 **70–100 个多样化终端任务**组成。

---

## Slide 79: 评测篇（下）：面向「训练模型」的评测基准

`MLE-bench`、`PaperBench` 和 `PostTrainBench` 代表了另一个方向的基准测试，专门用于考察**模型自主训练模型的能力**。

> 参考：[Chan et al. 2024]；[Starace et al. 2025]；[Rank et al. 2026]

---

## Slide 80: 评测篇（下）：从零构建代码库

`Commit0`、`NL2Repo` 和 `ProgramBench` 专门测试模型**从零开始编写完整代码库（writing a codebase from scratch）**的能力。

> 参考：`Commit0` [Zhao et al., 2024]；`NL2Repo` [Ding et al., 2025]；`ProgramBench` [Yang et al., 2026]

---

## Slide 81: 评测篇（下）：网络安全任务评测

`CyBench` 和 `CyberGym` 聚焦于**网络安全（cybersecurity）任务**，例如夺旗赛（Capture-the-Flag, CTF）。

> 参考：[Zhang et al., 2025]；[Wang et al., 2025]

---

## Slide 82: 评测篇（下）：自主发现并修复 Bug

`SWE-sweep` 和 `SWEeper-bench` 将**「主动寻找待修复 Bug」的担子（burden of finding bugs to fix）**也交给了模型。

---

## Slide 83: 总结（Summary）

> [原幻灯片本页主要为图示/图片]

---

## Slide 84: 全讲总结（Summary）

- 早期的自动编程系统是基于**符号方法（symbolic）**的。
- 早期的神经代码方法深受 2010 年代中期语言模型（LM）研究的启发。
- `HumanEval` 将**代码执行（execution）**确立为核心评测原则。
- `InterCode`、`SWE-bench` 系列与 `SWE-agent` 开创并推动了**智能体化编程（agentic coding）**。
- **评测与智能体相互共生、协同演化**：更难的评测 ⇒ 催生更强的智能体与模型 ⇒ 进而推动设计更难的评测。
- `Terminal-bench` 系列、`DeepSWE`、`ProgramBench`、`SWE-sweep` 代表了持续推动编程智能体能力边界的最新评测基准。
