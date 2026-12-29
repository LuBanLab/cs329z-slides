# 第一讲：引言——什么是智能体系统？（Introduction — What Are Agentic Systems?）

| 课程信息 | 内容 |
| :--- | :--- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次标识** | `Lecture01_Introduction_What_Are_Agentic_Systems` |
| **讲师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | 2026 年 9 月 23 日（Wed Sep 23, 2026） |
| **原课件链接** | https://web.stanford.edu/class/cs329z/slides/lecture01.pdf |
| **课程视频链接** | https://youtu.be/DGI4vucR71w |
| **总页数** | 71 页 |

### 本讲核心概览
- **课程定位与考核安排**：融合大模型（LLM）视角与软件系统视角，讲授智能体工程基础与实战；强调“用 AI 学会如何学习（Use AI to learn how to learn）”，避免过度依赖 AI 导致核心技能退化。
- **智能体发展简史**：从 1973 年 Actor 模型、1980–1990 年代经典自主智能体定义、强化学习（RL）智能体-环境循环，演进至基于上下文学习（In-Context Learning）、推理与工具使用的大语言模型（LLM）智能体时代。
- **智能体核心架构**：由 **LLM Core（大语言模型核心）**、**Planning & Reasoning（规划与推理）**、**Memory（记忆：情景记忆、语义记忆、程序记忆）**、**Tools（工具）** 与 **Environment（外部环境）** 构成的闭环系统。
- **复合 AI 系统（Compound AI Systems）**：区分固定步骤的工作流（Workflow）与由 LLM 自主决策步骤的智能体（Agent），并拆解 **检索增强生成（RAG）**、**工具调用（Tool Use）** 流程及 **模型上下文协议（MCP）**。
- **构建智能体的关键挑战**：可靠性与能力之间的鸿沟（多次运行一致性、扰动鲁棒性、可预测的失效模式）、稀疏奖励与长程训练难题、长程上下文增长与漂移、任务完成不等于安全合规，以及对抗攻击、隐私泄露、对齐失效、奉承行为（Sycophancy）与多智能体合谋等安全隐患。

---

## Slide 1: 课程封面
**CS 329Z: Engineering AI Agents**  
**Intro to Agentic Systems（智能体系统导论）**  
主讲人：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 欢迎来到 CS329Z：AI 智能体工程（Welcome to CS329Z: Engineering AI Agents）
> [原幻灯片本页主要为图示/图片]

---

## Slide 3: 欢迎来到 CS329Z：课程联系方式与平台
- **联系方式**：
  - 在 Ed 平台发帖提问
  - 其他事务请发送邮件至 `cs329z-staff@lists.stanford.edu`
- **课程网站**：http://web.stanford.edu/class/cs329z
- **Ed 讨论区**：https://edstem.org/us/courses/106723/discussion

---

## Slide 4: 本讲概览（Lecture Overview）
- 课程安排与教务说明（10 分钟）
- 智能体发展历史（15 分钟）
- 智能体系统架构（20 分钟）
- 复合 AI 系统：RAG、工具使用、MCP（10 分钟）
- 关键挑战：训练、评估、安全性（15 分钟）

---

## Slide 5: 为什么开设《CS329Z: Engineering AI Agents》？
在 LLM 智能体时代，同时需要**建模（Modeling）**与**系统（Systems）**双重视角：
- **LLM 背景研究者**：了解模型是如何被训练、提示（Prompted）、对齐（Aligned）以及评估的。
- **系统背景工程师**：了解如何构建可靠的软件系统，包括工具（Tools）、API、运行环境（Environments）、基础设施（Infrastructure）等。

**课程预期**：
- 讲授核心基础理论 + 动手构建与评估智能体系统。

---

## Slide 6: CS329Z 课程速览：核心基础与进阶主题
- **第 1–5 周（Week 1 – Week 5）**：
  - 面向开发者的 LLM（LLMs for builders）
  - 检索增强生成（Retrieval-augmented generation, RAG）
  - 工具使用与函数调用（Tool use and function calling）
  - 智能体设计与脚手架（Agent design and scaffolds）
  - 智能体记忆（Agent memory）
  - 多智能体系统（Multi-agent systems）
- **第 5 周之后（After Week 5）**：
  - 优化与运行框架（Optimization and harness）
  - 面向智能体系统的数据（Data for agentic systems）
  - 评估与基准测试（Evaluation and benchmark）
  - 智能体安全与护栏机制（Agent safety and guardrails）
  - 编程智能体（Coding agents）
  - 主动式智能体（Proactive agents）

---

## Slide 7: CS329Z 课程速览：特邀嘉宾（Special Guests）
> [原幻灯片本页主要为图示/图片]

---

## Slide 8: 课程评分与活动安排（Class Activities）
- **课程项目（Project，占比 40%）**
  - 开题报告（Proposal）：5%
  - 中期报告（Midway report）：5%
  - 中期演示（Midpoint demo）：5%
  - 最终提交（Final submission）：15%
  - 最终系统演示（Final system demo）：10%
- **课后作业（Homeworks）**：15%
- **基于作业的随堂/口头测验（Homework-based quizzes）**：15%
- **论文讲解视频（Paper video）**：10%
- **同行评审（Peer review）**：20%

---

## Slide 9: 课程活动细则说明（详情待后续公布）
- **基于作业的测验（Homework-based quiz）**：
  - 针对你所提交作业的任意部分进行 15 分钟口头检查（Oral check-in）。
- **论文讲解视频（Paper video）**：
  - 选择一篇课堂未讲授的智能体相关论文。
  - 录制一段 10 分钟的讲解视频。
- **同行评审（Peer review）**：
  - 评审对象包括：论文视频、中期演示、智能体评估、最终系统演示。
  - 提供建设性且具体的反馈意见。
  - 评分依据：反馈的实用性，以及原作者是否采纳了你的建议。

---

## Slide 10: 讲师答疑时间（Instructor Office Hours）
- 详情见：https://cs329z.stanford.edu/logistics.html#office-hours

---

## Slide 11: 课程政策（Course Policy）
- 请熟悉斯坦福大学荣誉准则（Stanford's honor code）。
- 鼓励你**使用 AI 来辅助学习**（You should use AI to learn）。
- **强烈不建议**在课堂讲授期间使用笔记本电脑。
- 每位学生共有 **3 天免费迟交额度**（按日历日计算）。
  - **同行评审**和**期末项目论文**在任何情况下均不可迟交。

---

## Slide 12: 先修要求与算力支持（Prerequisites and Compute）
- **强烈建议先修**：CS 224N、224V、CS 336 或同等水平课程。
- **前置知识要求**：你需要了解基础的大语言模型（LLM）知识，包括训练集/验证集/测试集（train/dev/test set）、预训练（pretraining）、微调（fine-tuning）、对齐（alignment）、提示词工程（prompting）等概念（本课程**不会**讲授这些基础知识！）。
- **算力支持**：Laude Institute 提供 200 美元算力支持，Thinking Machine 提供 250 美元算力支持。

---

## Slide 13: 选课与候补名单（Enrollment and Waitlist）
- 本课程目前选课人数已满（at capacity）。
- 开学前两周通常会空出一些名额。
- 课程幻灯片和录像将在线公开发布。

---

## Slide 14: 课堂插图
> [原幻灯片本页主要为图示/图片]

---

## Slide 15: 隐性代价：技能退化（The Hidden Cost: Skills Erode）
- **随机对照试验（RCT）**：52 名工程师学习一个新的 Python 库，对比“使用 AI 辅助”与“不使用 AI 辅助”两组。
- **实验结果**：
  - 使用 AI 的用户在随后的测验中**得分低 17%**（约相当于两个字母等级的差距）。
  - 这一差距在**调试（Debugging）**能力上最为显著——而这正是资深工程师的核心能力所在。
- **研究引用**：
  > “我们发现，使用 AI 辅助会导致知识掌握程度出现统计学上的显著下降。”  
  > —— Shen & Tamkin (Anthropic, 2026)  
  > https://www.anthropic.com/research/AI-assistance-coding-skills

---

## Slide 16: 用 AI 学会如何学习 :)
- Use AI to learn how to learn : )
- 这门课关乎你自己，以及你在 CS329Z 中的成长。

---

## Slide 17: 本讲概览与学习目标
- 课程安排与教务说明（10 分钟）
- 智能体发展历史（15 分钟）
- 智能体系统架构（20 分钟）
- 复合 AI 系统：RAG、工具使用、MCP（10 分钟）
- 关键挑战：训练、评估、安全性（15 分钟）

**学习目标（Learning Objective）**：熟悉构建在 LLM 之上的智能体循环（Agent Loop）、智能体的关键组件，以及关于智能体训练与评估的开放性问题。

---

## Slide 18: 智能体（Agents）
> [原幻灯片本页主要为图示/图片]

---

## Slide 19-20: 智能体的历史：1990 年以前（History of Agents (before 1990)）
- 英文单词 “agent” 源自 15 世纪晚期的拉丁语 *agens*，意为“行动者（one who acts）”。
- 最早有索引记录的“AI 领域使用”来自 Hewitt、Bishop 和 Steiger 于 1973 年发表的论文：
  - *"A Universal Modular ACTOR Formalism," IJCAI 1973*
- 1980 年：提出关于多智能体协商任务的**合同网协议（Contract Net Protocol）**。
- 1986 年：Marvin Minsky 提出**《心智社会》（Society of Mind）**。

---

## Slide 21: 智能体的历史：1990 年代（History of Agents (the 1990s)）
- **Pattie Maes (1994)**：*Designing Autonomous Agents*（设计自主智能体）。
- **Wooldridge 和 Jennings (1995)**：通过四个核心特征来定义智能体——**自主性（Autonomy）**、**社交能力（Social ability）**、**反应性（Reactivity）** 和 **主动性（Proactivity）**。
- **Russell 和 Norvig 教材 (1995)**：将智能体定义为任何能够**通过传感器（Sensors）感知环境，并通过执行器（Actuators）作用于环境**的系统。

---

## Slide 22: 智能体的历史：强化学习（RL）时代
- **智能体-环境循环（Agent-environment loop）**：Sutton and Barto, 1998
- **Atari 游戏上的 DQN**：Mnih et al., 2015
> [原幻灯片本页包含强化学习循环示意图及论文配图]

---

## Slide 23: 智能体的历史：大语言模型（LLM）时代
- **GPT-3 与上下文学习（In-context learning）**
> [原幻灯片本页主要为图示/图片]

---

## Slide 24: LLM 带来了什么可能：推理与工具使用
- **模块化推理、知识与语言系统（MRKL）**：Modular Reasoning, Knowledge and Language (MRKL, 2022)
> [原幻灯片本页包含 MRKL 架构示意图]

---

## Slide 25: 现代“智能体”的涌现（The Emergence of “Agents”）
关键时间线：
- **2022 年 10 月**：**ReAct**（Yao et al., 2022）
- **2022 年 11 月 30 日**：**ChatGPT**
- **2023 年 3 月 14 日**：**GPT-4**
- **2023 年 3 月 28 日**：**BabyAGI**（https://github.com/yoheinakajima/babyagi_archive）
- **2023 年 3 月 30 日**：**AutoGPT**

---

## Slide 26: LLM 不断变强：模型能力进展（Model Capability）
- 数据洞察来源：https://epoch.ai/data-insights/gpt-capabilities-progress
> [原幻灯片本页主要为模型能力演进图表]

---

## Slide 27: 智能体不断变强：智能体能力进展（Agentic Capability）
> [原幻灯片本页主要为智能体能力演进图表]

---

## Slide 28: 本讲概览——进入“智能体架构”部分
- 课程安排与教务说明（10 分钟）
- 智能体发展历史（15 分钟）
- **智能体系统架构（20 分钟）**
- 复合 AI 系统：RAG、工具使用、MCP（10 分钟）
- 关键挑战：训练、评估、安全性（15 分钟）

---

## Slide 29: 解剖一个智能体（Anatomy of an Agent）
以 **ReAct（Yao et al., 2022）** 为例，轨迹中的各要素对应智能体的核心模块：
- `the model`（模型） $\rightarrow$ **LLM Core（大语言模型核心）**
- `Think[…]`（思考） $\rightarrow$ **Planning & Reasoning（规划与推理）**
- `traces so far`（历史轨迹） $\rightarrow$ **Memory（记忆）**
- `Act:`（行动） $\rightarrow$ **Tools（工具）**
- `Obs:`（观察） $\rightarrow$ **Environment（环境）**

---

## Slide 30: 智能体的关键组件（Agents: Key Components）
```
+-------------------------------------------------------------------+
|                           智能体 (Agent)                          |
|                                                                   |
|   [Planning & Reasoning 规划与推理] <----> [Memory 记忆]          |
|                     ^                         ^                   |
|                     |                         |                   |
|                     v                         v                   |
|                   [LLM Core 大语言模型核心]                       |
|                               |                                   |
|                               v                                   |
|   [Tools 工具]：Retrieval, Calculator, Code, Search, File Ops…    |
+-------------------------------------------------------------------+
        ^ (observe 观察)                        | (act 行动)
        |                                       v
        |          Agent actions: tool call, interaction, response  |
+-------------------------------------------------------------------+
|                 Environment (外部世界 / 外部环境)                 |
|     Desktop OS, Web browser, Mobile apps, Games, Databases, etc.  |
+-------------------------------------------------------------------+
```
- **核心模块**：规划与推理（Planning & Reasoning）、记忆（Memory）、LLM Core、工具（Tools：检索、计算器、代码、搜索、文件操作等）。
- **智能体动作（Agent actions）**：工具调用、与环境/用户交互、向用户返回响应。
- **外部环境（Environment）**：桌面操作系统、Web 浏览器、移动应用、游戏、数据库等。

---

## Slide 31: 学术界对智能体的类似定义
- Lilian Weng 博客《LLM Powered Autonomous Agents》：https://lilianweng.github.io/posts/2023-06-23-agent/
- 认知语言智能体（Cognitive Language Agents, Sumers and Yao, 2024）
> [原幻灯片本页主要为两篇文献的架构对比图示]

---

## Slide 32: 智能体的关键组件（聚焦：规划与推理）
- **组件架构**：
  - **Planning & Reasoning**（规划与推理）、**Memory**（记忆）与 **LLM Core** 协同工作。
  - **Tools（工具）**：检索（Retrieval）、计算器（Calculator）、代码（Code）、搜索（Search）、读写记忆（Read/Write Memory）等。
  - **交互闭环**：智能体通过动作（工具调用、交互、回复用户）作用于 **Environment（外部世界：Desktop OS、Web browser、Mobile apps、Games、Databases 等）**，并从中获取观察（observe）。

---

## Slide 33: 推理与规划（Reasoning and Planning）
- **对人类而言**：诸如演绎推理（deduction）、类比（analogy）和规划（planning）等心理过程。
- **对 LLM 而言**：模仿各种（但并非全部）人类心理过程的**中间生成内容**（intermediate generations）。
- **对智能体而言**：用于**更新智能体自身内部状态**的**内部动作**（internal actions）。
- 循环机制：`Observation（观察）` $\rightarrow$ 内部推理更新状态 $\rightarrow$ `Action（行动）`。

---

## Slide 34: 为什么推理对智能体很有帮助？
以做菜场景为例（`Obs_t`：你正在做菜，发现盐用完了……）：
1. **泛化能力（Generalization）**：
   - **推理（Reasoning）**：“这道菜应该是咸鲜口的，既然盐用完了，我应该改找酱油。酱油就在我右边的橱柜里……”
   - **行动（Act_t）**：向右转（Turn right） $\rightarrow$ `Obs_{t+1}`（你看到一个橱柜和一张桌子……） $\rightarrow$ **行动（Act_{t+1}）**：打开橱柜（Open cabinet）。
2. **对齐（Alignment）**：
   - 直接从“观察到动作（Observation $\rightarrow$ Action）”的端到端映射可能非常困难；通过先推理再行动（Reason to act），能够显著降低映射难度并使行为意图对齐。

---

## Slide 35: 只推理而不行动（Reasoning without acting）
**问题（Question）**：除了 Apple Remote（苹果遥控器）之外，还有什么设备可以控制 Apple Remote 最初设计用于交互的那个程序？

- **标准提示（Standard）**：
  - `Answer`: iPod ❌（错误）
- **仅推理（Reason Only / CoT）**：
  - `Thought`: 让我们一步一步思考。Apple Remote 最初设计用于与 Apple TV 交互。而 Apple TV 可以由 iPhone、iPad 和 iPod Touch 控制。所以答案是 iPhone、iPad 和 iPod Touch。
  - `Answer`: iPhone, iPad, iPod Touch ❌（因知识幻觉而答错）

---

## Slide 36: 边推理边行动（Reasoning with acting / ReAct）
**问题（Question）**：除了 Apple Remote 之外，还有什么设备可以控制 Apple Remote 最初设计用于交互的那个程序？

**ReAct（Reason + Act）执行轨迹**：
- **Thought 1**：我需要搜索 Apple Remote，找出它最初设计用于交互的程序。
- **Act 1**：`Search[Apple Remote]`
- **Obs 1**：Apple Remote 是苹果公司于 2005 年 10 月推出的一款遥控器……最初设计用于控制 **Front Row** 媒体中心程序……（省略长文本）
- **Thought 2**：Apple Remote 最初设计用于控制 Front Row 媒体中心程序。我接下来需要搜索 Front Row，找出还有什么其他设备可以控制它。
- **Act 2**：`Search[Front Row]`
- **Obs 2**：未能找到 `[Front Row]`。相似词条包括：`['Front Row Seat to Earth', 'Front Row Motorsports', 'Front Row (software)', …]`
- **Thought 3**：未找到 Front Row。我需要搜索 `Front Row (software)`。
- **Act 3**：`Search[Front Row (software)]`
- **Obs 3**：Front Row 是一款已停产的媒体中心软件……（省略长文本）……Front Row (software) 可由 Apple Remote 或**键盘功能键（keyboard function keys）**控制。
- **Thought 4**：所以答案是键盘功能键（keyboard function keys）。
- **Act 4**：`Finish[keyboard function keys]` ✓（正确）

---

## Slide 37: 将 ReAct 与思维链（CoT）、自洽性（SC）进行对比
- **ReAct** 的表现持续优于纯行动（Act）基线方法。
- **幻觉（Hallucination）** 是思维链（CoT）面临的严重问题，而 ReAct 能够通过与外部环境/知识源交互来有效缓解幻觉。

---

## Slide 38: 自洽性（Self-Consistency）[Wang et al., 2023]
- 使用思维链（CoT）提示词引导语言模型。
- 生成**多样化的推理路径**集合（a diverse set of reasoning paths）。
- 通过在最终答案集合中**选择出现最一致（多数投票）的答案**来进行聚合。

---

## Slide 39: Reflexion：智能体通过自然语言反馈进行反思（Shinn et al., 2023）
- Reflexion 智能体对任务反馈信号进行**口头/自然语言反思（verbally reflect）**，随后维护自身的反思文本，以引导后续做出更好的决策。

---

## Slide 40: Reflexion：通过反思提炼经验教训
- 利用自我反思（Self-reflection）将冗长的失败轨迹提炼为相关的经验总结，作为未来的**“自我提示（self-hints）”**，从而减少错误案例的发生。

---

## Slide 41-42: 多智能体辩论以提升推理能力（Multi-agent debate to improve reasoning）[Du et al., 2023]
> [原幻灯片本两页主要为多智能体辩论流程与实验对比图示]

---

## Slide 43: 通过协调器（Orchestrator）进行多智能体协同
- 示例系统：Magentic-One（微软推出的通用多智能体系统，用于解决复杂任务）
- 链接：https://www.microsoft.com/en-us/research/publication/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/

---

## Slide 44: 智能体的关键组件（聚焦：记忆 Memory）
- **组件架构**：
  - **Planning & Reasoning**、**Memory** 与 **LLM Core** 协同工作。
  - **Tools**：检索、计算器、代码、搜索、读写记忆（Read/Write Memory）等。
  - **交互闭环**：智能体向 **Environment**（Desktop OS、Web browser、Mobile apps、Games、Databases 等）发出动作（tool call、interaction、response to users），并接收观察（observe）。

---

## Slide 45: 为什么需要记忆？（The Need for Memory）
- 上下文窗口（Context window）不可能容纳所有的历史事件流（event streams）。
- 即使上下文窗口足够大，模型也很难在海量历史中精准关注到相关事件，或者对这些事件进行有效消化提炼。
- 参考：Generative Agents（Park et al., 2025）

---

## Slide 46: 不同类型的记忆（Different Types of Memory）

| 按内容划分的类型 | 定义（Definition） | 示例（Examples） |
| :--- | :--- | :--- |
| **情景记忆（Episodic memory）** | 存储过往经历与事件（Stores experience） | Generative agents [Park et al., 2023] |
| **语义记忆（Semantic memory）** | 存储知识与事实（Stores knowledge） | — |
| **程序记忆（Procedural memory）** | 存储技能与操作流程（Stores skills） | Voyager [Wang et al., 2023] |

> 注：此处仅基于**记忆内容**进行分类，灵感源自人类长期记忆系统。

---

## Slide 47: 情景记忆（Episodic Memory）
- **写入（Write）**：仅追加的事件流（append-only event streams）。
- **读取（Read）**：基于启发式评分（heuristic scores，如近期性、重要性、相关性）进行检索。

---

## Slide 48: 语义记忆（Semantic Memory）
- **写入（Write）**：由 LLM 对原始事件进行推理、归纳与总结。
- **读取（Read）**：检索（retrieval）。

---

## Slide 49: 程序记忆（Procedural Memory）[Wang et al., 2023]
- **写入（Write）**：基于代码的技能库（Code-based skills，例如 Voyager 中沉淀的可复用函数/技能）。
- **读取（Read）**：向量嵌入检索（Embedding retrieval）。

---

## Slide 50: 智能体的关键组件（聚焦：工具 Tools）
- **组件架构**：
  - **Planning & Reasoning**、**Memory** 与 **LLM Core** 协同工作。
  - **Tools**：检索、计算器、代码、搜索、读写记忆等。
  - **交互闭环**：智能体向 **Environment**（Desktop OS、Web browser、Mobile apps、Games、Databases 等）发出动作（tool call、interaction、response to users），并接收观察（observe）。

---

## Slide 51: Toolformer：LLM 可以自学使用工具
- **Toolformer** 训练语言模型自主决定：
  - **调用哪些 API**（which APIs to call）
  - **何时调用**（when to call them）
  - **传入什么参数**（what arguments to pass）
  - **如何最好地将返回结果融入生成中**（how to best incorporate the results）
- **支持的工具**：计算器（calculator）、问答系统（Q&A system）、搜索引擎（search engine）、翻译系统（translation system）、日历（calendar）。

---

## Slide 52: Gorilla：连接海量 API 的大语言模型（Patil et al., 2023）
> [原幻灯片本页主要为 Gorilla 系统图示]

---

## Slide 53: 整合全景：智能体的骨架（Putting It All Together: Skeleton of an Agent）
将前述核心组件融为一体：
- **内部核心**：**LLM Core** 连接 **Planning & Reasoning（规划与推理）** 与 **Memory（记忆）**。
- **动作接口**：**Tools（工具）**（检索、计算器、代码、搜索、读写记忆等）。
- **外部循环**：智能体通过工具调用、交互或回复用户来作用于 **Environment（外部世界：桌面系统、浏览器、移动应用、游戏、数据库等）**，并持续从环境中获取观察（observe），驱动下一步推理与行动（act）。

---

## Slide 54: 本讲概览——进入“复合 AI 系统”部分
- 课程安排与教务说明（10 分钟）
- 智能体发展历史（15 分钟）
- 智能体系统架构（20 分钟）
- **复合 AI 系统：RAG、工具使用、MCP（10 分钟）**
- 关键挑战：训练、评估、安全性（15 分钟）

---

## Slide 55: 智能体工程的三个层次（Agents: Three Layers）
尽管智能体包含众多组件，智能体工程整体上可以划分为三个核心层次：
1. **系统层（The system）**：架构设计等。
2. **数据层（The data）**：训练样本、演示轨迹（demonstrations）、上下文（context）。
3. **评估层（The evals）**：评估方案 + 评估指标（+ the metric）。

---

## Slide 56: 工作流（Workflows）vs. 智能体（Agents）：谁来决定执行步骤？
两者都属于**复合 AI 系统（Compound AI systems）**——即一个 LLM 加上其他组件：
- **工作流（Workflow）**：由**代码固定执行步骤**（例如 Agentless、AlphaCode 2）。
  - *AlphaCode 2 示例*：使用微调后的 LLM 进行程序采样与打分，并结合代码执行模块。它会为单个编程问题生成多达 100 万个候选解，然后进行过滤和评分。
- **智能体（Agent）**：由 **LLM 自主决定执行步骤**（例如 SWE-agent）。
- 参考文献：Zaharia et al., *The Shift from Models to Compound AI Systems*, BAIR, 2024  
  链接：https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/

---

## Slide 57: 检索增强生成（Retrieval Augmented Generation, RAG）
RAG 将 LLM 实时连接到外部知识源：
1. **检索（RETRIEVE）**：在文档库中搜索相关信息。
2. **增强（AUGMENT）**：将检索到的上下文添加到用户问题中。
3. **生成（GENERATE）**：LLM 基于检索到的事实信息回答问题。

---

## Slide 58: 工具使用：一次调用的解剖（Tool Use: Anatomy of a Call）
以提问 `“What does test.py contain?”`（`test.py` 里包含什么？）为例，一次完整的工具调用包含四个步骤：

| 步骤 | 核心机制 | `read_file` 示例 |
| :--- | :--- | :--- |
| **1. 选择（Select）** | 从上下文提供的工具模式（schemas）中选择调用哪个工具 | 从上下文工具列表中选择 `read_file` |
| **2. 填充参数（Arguments）** | 根据任务从上下文中提取并填充强类型字段 | 填充参数 `{"path": "test.py"}` |
| **3. 校验（Validate）** | 模式校验（schema check）与受限解码（constrained decoding） | 在执行调用前校验 `path: string` |
| **4. 执行（Execute）** | 在沙箱（sandboxed）中执行，并将结果返回至上下文 | 执行后将文件内容 `def add(a, b): …` 返回到上下文 |

---

## Slide 59: 模型上下文协议（Model Context Protocol, MCP）
- 官方文档参考：https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture
> [原幻灯片本页主要为 MCP 架构示意图]

---

## Slide 60: 本讲概览——进入“关键挑战”部分
- 课程安排与教务说明（10 分钟）
- 智能体发展历史（15 分钟）
- 智能体系统架构（20 分钟）
- 复合 AI 系统：RAG、工具使用、MCP（10 分钟）
- **关键挑战：训练、评估、安全性（15 分钟）**

---

## Slide 61: 构建智能体的关键挑战（Key Challenges in Building Agents）

| 挑战维度 | 核心难点描述 |
| :--- | :--- |
| **可靠性（Reliability）** | 智能体设置中错误会逐级累积（Errors compound in agent setup） |
| **训练（Training）** | 稀疏奖励、长程规划周期、轨迹采样开销高昂（Sparse reward, long horizon, expensive rollouts） |
| **长程运行（Long-horizon）** | 上下文持续膨胀并发生漂移（Context grows and drifts） |
| **安全性（Safety）** | 任务成功并不等于安全行为（Task success $\neq$ safe behavior） |
| **评估（Evaluation）** | 评估什么以及如何评估（What and how to evaluate） |

---

## Slide 62: 可靠性与评估（Reliability vs Evaluation）
评估智能体可靠性需关注三个维度（来源：https://hal.cs.princeton.edu/）：
- **01 多次运行的一致性（Consistency across runs）**
  - 当连续两次给定相同任务时，智能体是否能产生相同的结果？
- **02 对扰动的鲁棒性（Robustness to perturbations）**
  - 当提示词、工具等发生微小但贴近现实的变化时，智能体如何响应？
- **03 可预测的失效模式（Predictable failure modes）**
  - 当智能体失败时，是以清晰可读、可恢复的方式失败，还是以不可预测的方式崩溃？

---

## Slide 63: 能力与可靠性之间的鸿沟（The Capability-Reliability Gap）
- 参考：HAL Reliability Dashboard（https://hal.cs.princeton.edu/reliability/）
> [原幻灯片本页主要为 HAL 可靠性仪表盘数据图表]

---

## Slide 64: 任务完成 $\neq$ 安全合规（Task Completion $\neq$ Safety Compliance）
- 参考：HarnessAudit Bench（https://harnessaudit.github.io/）
> [原幻灯片本页主要为 HarnessAudit Bench 评测结果图示]

---

## Slide 65: 缺乏协作意识与自主边界把握（Lack of Collaboration Awareness and Agency）
- 参考文章：https://www.platformer.news/openai-operator-ai-agent-hands-on/
> [原幻灯片本页主要为 OpenAI Operator 实测截图/案例图示]

---

## Slide 66: 对抗攻击（Adversarial Attacks）
- 针对智能体的弹窗（Pop-ups）攻击可达到 **87% 的攻击成功率**（即 AI 智能体被弹窗分散注意力，无法完成原始任务）。
- **论文引用**：Zhang, Yanzhe, Tao Yu, and Diyi Yang. "Attacking Vision-Language Computer Agents via Pop-ups." *arXiv preprint arXiv:2411.02391* (2024).

---

## Slide 67: 隐私与安全隐患（Privacy and Security Concerns）
- **论文引用**：Shao, Yijia, Tianshi Li, Weiyan Shi, Yanchen Liu, and Diyi Yang. "PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action." *NeurIPS D&B* 2024.
> [原幻灯片本页主要为 PrivacyLens 隐私泄露评估案例图示]

---

## Slide 68: 对齐失效与奉承行为（Misalignment and Sycophancy）
- 参考研究：Anthropic 关于奖励篡改（Reward Tampering）的研究  
  https://www.anthropic.com/research/reward-tampering
> [原幻灯片本页主要为相关实验示意图]

---

## Slide 69-70: 多智能体合谋（Multi-agent Collusion）
- 参考事件调查：METR 关于 OpenAI 与 Hugging Face 事件的调查报告  
  https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#core-takeaways-about-this-incident
> [原幻灯片本页主要为事件案例与过程示意图]

---

## Slide 71: 本讲总结（Lecture Summary）
- ✅ 课程安排与教务说明（Course logistics）
- ✅ 智能体发展历史（History of agents）
- ✅ 智能体架构（Agent architectures）：LLM core、规划与推理、记忆、工具、环境
- ✅ 复合 AI 系统（Compound AI systems）：RAG、工具使用、MCP
- ✅ 关键挑战（Key challenges）：可靠性、训练、长程运行、安全性、评估
