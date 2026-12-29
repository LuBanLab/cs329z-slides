# 第 05 讲：框架与编排（Frameworks & Orchestration）

## 课程元信息

| 项目 | 内容 |
| :--- | :--- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | `Lecture05_Frameworks_and_Orchestration` |
| **授课教师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | 2026 年 10 月 7 日（Wed Oct 7, 2026） |
| **官方课件（PDF）** | https://web.stanford.edu/class/cs329z/slides/lecture05.pdf |
| **课程视频** | https://youtu.be/q0Q-Hy8TTps |
| **配套代码仓库** | https://github.com/cs329z/lecture5-frameworks |
| **幻灯片总页数** | 132 页 |

## 本讲核心概览

- **什么是“工程化构建”智能体（Engineering Agents）**：AI 系统工程建立在三大支柱之上——**数据（Data）**、**系统或模型（System or Model）**与**评估与指标（Evaluation + Metric）**。随着控制流从程序代码逐步移交给 AI 模型，系统呈现出 `模型（Model） -> 工作流 / 复合 AI 系统（Workflow / Compound AI System） -> 智能体（Agent）` 的自主性光谱（Spectrum of Control Flow / Agency）。
- **工作流与程序开发框架（DSPy 与 LangGraph）**：框架通过抽象隐藏底层系统细节。**DSPy** 使用签名（Signatures）、模块（Modules）与优化器（Optimizers）声明式地定义输入输出契约并自动优化提示词或权重；**LangGraph** 则基于共享状态（State）、节点（Nodes）与边/条件边（Edges / Conditional Edges）显式编排图状控制流。
- **开源智能体框架/套壳引擎（Agent Harnesses）**：对比 Mini SWE-Agent、OpenHands、Pi Agent 与 OpenClaw 等代表性 Harness 在工具集、历史存储、终端持久性、防卡死机制与记忆管理上的工程权衡，说明 Harness 的设计对模型表现具有显著影响（甚至催生了 Meta-Harness 等自动优化方向）。
- **编排与可观测性（Orchestration & Telemetry）**：针对长时运行智能体易受故障影响的问题，介绍 **Temporal** 的持久化执行（Durable Execution）模型（Client、Server、Activity/Workflow Workers、Task Queues、Execution History & State），以及 **MLflow**、**LangSmith**、**LangFuse** 等遥测与追踪工具。
- **最佳实践与挑战**：遵循从简原则（先工作流、必要时再引入智能体）、让失败可观测且可恢复、构建贴合自身领域的评估（Custom Domain Eval）而非盲目刷通用基准，并始终理解框架抽象之下的底层运行机制。

---

## Slide 1: 课程标题页

**CS329Z: Engineering AI Agents**  
**框架与编排（Frameworks & Orchestration）**  
授课人：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程公告（Announcements）

- **项目提案（Project Proposal）** 截止时间为本周五 10/9 晚 11:59（太平洋时间），请在 Gradescope 上提交！
  - 请以小组为单位提交，切勿个人重复提交同一份提案！
- **Google Credits** 申请截止时间为本周五！已选课的同学应该已收到 John 发送的邮件。
- 感谢 Laude 提供的支持，大家现在应该已经可以使用 **OpenRouter Credits**。
- **第一次作业（Homework 1）** 已发布，截止时间为 10 月 30 日（周五）晚 11:59。
  - 请尽早开始！这是一份全新的作业，篇幅相当长！

---

## Slide 3: 快速课堂投票（Quick Poll）

在座各位中有多少人用过【对应 AI 框架】？

> [原幻灯片本页主要为图示/图片，展示用于课堂投票的框架 Logo]

---

## Slide 4: 框架中的抽象（Abstractions in Frameworks）

- **手写反向传播（Writing Backprop by hand）** vs. **使用 PyTorch 编写反向传播（Writing Backprop with PyTorch）**

> [原幻灯片本页主要为对比示意图]

---

## Slide 5: 学习框架抽象的意义

框架（Frameworks）抽象并隐藏了一部分底层系统细节。  
在本课程的其余部分，你必须亲手实现并理解这些系统细节。  
而**今天的目标是学习这些抽象本身**。

---

## Slide 6: 学习目标（Learning Objectives）

- 识别智能体系统工程（Agentic System Engineering）中常用的各类框架。
- 将这些框架引入的抽象概念与本课程所讨论的底层系统设计对应起来。
- 评估不同工具在智能体编排（Orchestration）与可靠性（Reliability）方面的实用价值。

---

## Slide 7: 本讲内容概览（Lecture Overview）

1. **什么是“工程化构建”智能体？（What does it mean to "Engineer" Agents?）**（10 分钟）
2. **用于工作流与程序的框架（Frameworks for Workflows and Programs）**（25 分钟）
3. **开源智能体 Harness（Open Source Agent Harnesses）**（15 分钟）
4. **编排与遥测（Orchestration and Telemetry）**（15 分钟）
5. **最佳实践与挑战（Best Practices and Challenges）**（15 分钟）

---

## Slide 8: 想跟着敲今天的代码吗？

本讲的配套 Notebook 预计只会消耗约 **1 美元或更少**的 OpenRouter 额度。

---

## Slide 9: 第一部分——什么是“工程化构建”智能体？

导航进度：**“Engineer” Agents?** | Workflows | Agent Harnesses | Orchestration | Best Practices

---

## Slide 10-12: AI 系统的三大支柱（Three Pillars of AI Systems）

AI 系统工程（AI System Engineering）由以下三大支柱共同构成：

| 支柱一：数据（Data） | 支柱二：系统或模型（System or Model） | 支柱三：评估与指标（Evaluation + Metric） |
| :--- | :--- | :--- |
| - 训练数据（Training Data）<br>- 轨迹采样 / Rollouts<br>- 示范数据（Demonstrations）<br>- 人类反馈（Human Feedback）<br>- …… | - 语言模型（Language Model）<br>- 复合 AI 系统 / 工作流（Compound AI System / Workflow）<br>- 智能体系统（Agentic System）<br>- …… | - 通过率（Pass Rate）<br>- 精确匹配（Exact Match）<br>- LLM 裁判（LLM Judge）<br>- 成本 / 延迟（Cost / Latency）<br>- …… |

- **Slide 10**：分别列出三大支柱（Data、System or Model、Evaluation + Metric）。
- **Slide 11**：**Data** 与 **System or Model** 结合构成 **AI System**。
- **Slide 12**：三大支柱（**Data** + **System or Model** + **Evaluation + Metric**）共同构成完整的 **AI System Engineering（AI 系统工程）**。

---

## Slide 13: 本课程脉络（This Course）

本课程的整体课程表按三大支柱与前沿主题组织：

- **系统或模型（System or Model）**：
  - 导论——什么是智能体系统？（Introduction — What Are Agentic Systems?）
  - 面向构建者的 LLM（LLMs for Builders）
  - 检索增强生成（Retrieval-Augmented Generation, RAG）
  - 工具使用与函数调用（Tool Use & Function Calling）
  - **框架与编排（Frameworks & Orchestration）** *(本讲)*
  - 智能体设计模式与脚手架（Agent Design Patterns & Scaffolds）
  - 智能体记忆架构（Agent Memory Architectures）
  - 多智能体系统（Multi-Agent Systems）
- **数据（Data）**：
  - 优化（Optimization）
  - 智能体需要什么数据？（What Data Do Agents Need?）
  - 数据选择与质量（Data Selection & Quality）
- **评估与指标（Evaluation + Metric）**：
  - 评估基础与基准设计（Evaluation Fundamentals & Benchmark Design）
  - LLM-as-a-Judge 与评估基础设施（LLM-as-Judge & Evaluation Infrastructure）
- **前沿专题（Emerging Topics）**：
  - 智能体安全与护栏（Agent Safety & Guardrails）
  - 编程与软件智能体（Coding & Software Agents）
  - 主动式智能体（Proactive Agents）
  - 前沿方向与开放问题（Frontiers & Open Problems）

---

## Slide 14-16: 框架生态全景（Framework Landscape）

沿着**控制流 / 自主性光谱（Spectrum of Control Flow / Agency）**从左到右演进：

| 光谱阶段 | Model（模型） | Workflow or Compound AI System（工作流或复合 AI 系统） | Agent（智能体） |
| :--- | :--- | :--- | :--- |
| **控制流定位** | 仅作为更大系统中的一小部分 | 逻辑与编排位于程序代码中 | 控制流由 AI 模型主导 |
| **代表 API / 工具** | OpenAI API、Anthropic API 等 | **Part 1**：工作流与程序框架（如 DSPy、LangGraph）等 | **Part 2**：智能体 Harness（如 Mini SWE-Agent、OpenHands 等） |

此外，在横跨整个光谱的底层保障层还有 **Part 3**：
- **可靠性（Reliability）** 与 **可观测性（Observability）** 框架（例如 Temporal、MLflow、LangSmith、LangFuse 等）。

> [注：Slide 14-16 为逐步展开的动画页，依次引入控制流光谱、各阶段代表工具与 Reliability/Observability 横切层，以及 Part 1 / Part 2 / Part 3 的课程结构划分。]

---

## Slide 17: 这些框架真的被广泛使用吗？

> [原幻灯片本页主要为图示/图片（展示相关框架在实际工程中的使用情况或统计图表）]

---

## Slide 18: 小结（Recap）

- 工程化构建 AI 系统需要三个核心组成部分：**数据（Data）**、**系统（System）**、**评估（Evals）**。
- AI 系统的自主性（Agency）光谱范围为：`模型（Models） ➡ 工作流（Workflows） ➡ 智能体（Agents）`。
- 光谱上的每一个层级都有对应的开发框架。
- 还有一部分框架专门用于提升智能体的**可靠性（Reliability）**与**可观测性（Observability）**。

---

## Slide 19: 第二部分——用于工作流与程序的框架

导航进度：“Engineer” Agents? | **Workflows** | Agent Harnesses | Orchestration | Best Practices

---

## Slide 20: 框架生态全景（聚焦 Part 1）

在控制流光谱中，聚焦 **逻辑与编排位于程序代码中的工作流 / 复合 AI 系统（Workflow or Compound AI System）** 及相关框架（同时与 Model、Agent 以及 Reliability / Observability 构成对比）。

> [原幻灯片本页主要为高亮 Part 1 区域的生态全景图]

---

## Slide 21: DSPy 主题页

> [原幻灯片本页主要为图示/图片（DSPy 标志页）]

---

## Slide 22: DSPy 核心三大抽象

- **Signatures（做什么 / What）**：严格定义语言模型的输入与输出契约（Inputs/Outputs）。
- **Modules（怎么做 / How）**：将签名（Signatures）与程序逻辑组合成可调用的函数。
- **Optimizers（优化器）**：优化程序的提示词（Prompts）或权重（Weights），以最大化评估指标。

---

## Slide 23: 现场编程演示（Live Programming Demo）

> [原幻灯片本页为 DSPy 现场代码演示过渡页]

---

## Slide 24-25: Signatures（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 26: Signatures（备用演示页）

- 批注：`Not good that these are not following same format…`（输出格式不统一是不理想的……）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 27-28: Signatures（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 29-34: Modules（备用演示页）

> [原幻灯片第 29-34 页主要为 DSPy Modules 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 35: Optimizers（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 36: Optimizers 与三大支柱（备用演示页）

展示优化器如何连接 AI 系统工程的三大支柱：
- **Data**：Training Data、Rollouts、Demonstrations、Human Feedback 等
- **System or Model**：Language Model、Compound AI System / Workflow、Agentic System 等
- **Evaluation + Metric**：Pass Rate、Exact Match、LLM Judge、Cost/Latency 等

> [注：本页为备用幻灯片：This is a backup slide in case we cannot do the live demo.]

---

## Slide 37-38: Optimizers: 数据（The Data）（备用演示页）

> [原幻灯片第 37-38 页主要为优化器所需数据的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 39: Optimizers: 评估指标（The Metric）（备用演示页）

> [原幻灯片本页主要为优化器评估指标的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 40-44: Optimizers 运行与结果（备用演示页）

> [原幻灯片第 40-44 页主要为优化器编译与运行效果的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 45-48: Agents（备用演示页）

> [原幻灯片第 45-48 页主要为 DSPy Agents 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 49: ReAct

- 图示来源：https://arxiv.org/pdf/2210.03629 （*ReAct: Synergizing Reasoning and Acting in Language Models*）

> [原幻灯片本页主要为 ReAct 示意图]

---

## Slide 50: RLM

- 图示来源：https://arxiv.org/pdf/2210.03629

> [原幻灯片本页主要为 RLM 示意图]

---

## Slide 51: DSPy 总结（DSPy Summary）

- **Signatures（签名）** 定义了输入/输出契约。
- **Modules（模块）** 进行组合，并指定如何履行该签名契约：
  - `dspy.Predict`、`dspy.ChainOfThought`、`dspy.BestOfN` 等。
- **Optimizers（优化器）** 在给定数据（Data）与指标（Metric）的情况下，能够自动改进程序的提示词或权重。
- DSPy 内置了用于实现智能体以履行签名的模块：
  - `dspy.ReAct`、`dspy.RLM`

---

## Slide 52: LangGraph 主题页

> [原幻灯片本页主要为图示/图片（LangGraph 标志页）]

---

## Slide 53-57: LangGraph 工作流架构概览（Outline of a LangGraph Workflow）

通过逐步展开的动画介绍 LangGraph 工作流的核心元素：

1. **状态（State）** *(Slide 53)*：State 是整张图的共享工作区（Shared Workspace），你可以把它看作图在运行过程中不断修改的一个对象。
2. **起止节点（Start & End）** *(Slide 54)*：每一张图都需要一个 `Start`（开始）节点和 `End`（结束）节点。
3. **节点（Nodes）** *(Slide 55)*：节点是负责向共享状态读取和写入数据的函数。
4. **边与条件边（Edges & Conditional Edges）** *(Slide 56)*：边定义了控制流（Control Flow），其中部分边是条件边（Conditional Edges）。
5. **完整工作流图** *(Slide 57)*：将共享 State、Start/End、Nodes 与普通边/条件边组合成完整的有向工作流图。

---

## Slide 58: LangGraph 智能体架构概览（Outline of a LangGraph Agent）

展示典型的 LangGraph 智能体循环图结构：
- **状态（The State）**：可以是消息历史（Message History）。
- **核心节点与控制流**：`Start` -> `LLM` <-> `Tools` -> `End`（模型决策调用工具或结束任务，所有交互持续读写共享状态）。

> [原幻灯片本页为 LangGraph 智能体循环结构示意图]

---

## Slide 59: 现场编程演示（Live Programming Demo）

> [原幻灯片本页为 LangGraph 现场代码演示过渡页]

---

## Slide 60: 构建图（Building the Graph）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 61: 结构化输入输出（Structured I/O）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 62: State（备用演示页）

> [原幻灯片本页主要为 State 定义的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 63: Node（备用演示页）

> [原幻灯片本页主要为 Node 定义的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 64-65: Graph（备用演示页）

> [原幻灯片第 64-65 页主要为构建与运行 Graph 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 66: 条件边与工作流（Conditional Edges and Workflows）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 67: State（备用演示页）

> [原幻灯片本页主要为带条件分支工作流中 State 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 68: Nodes（备用演示页）

> [原幻灯片本页主要为工作流 Nodes 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 69: Conditional Edge（备用演示页）

> [原幻灯片本页主要为 Conditional Edge 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 70-72: Graph（备用演示页）

> [原幻灯片第 70-72 页主要为条件工作流 Graph 组装与运行的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 73-75: Agents（备用演示页）

> [原幻灯片第 73-75 页主要为 LangGraph Agents 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 76: LangGraph 总结（LangGraph Summary）

- LangGraph 在一张**图（Graph）**之上对**共享状态（Shared State）**进行操作。
- **节点（Nodes）** 负责读取和写入该状态。
- **边（Edges）** 定义了节点之间的控制流。
- 部分边可以是**条件边（Conditional）**（用于实现分支工作流）。
- LangGraph 提供了内置工具来创建智能体：`create_agent`。

---

## Slide 77: 小结（Recap）

- **工作流（Workflows）** 将模型调用、工具与程序逻辑组合成更大的 AI 系统。
- 不同框架暴露了不同的抽象：
  - **DSPy** 使用签名（Signatures）与模块（Modules）；
  - **LangGraph** 使用状态（State）、节点（Nodes）与边（Edges）。
- 由我们设计整体控制流，并决定在何处交由模型做决策。
- 系统的持续改进需要**数据（Data）**与**评估（Evaluation）**。DSPy 通过**优化器（Optimizers）**将这一点显式化。

---

## Slide 78: 第三部分——开源智能体 Harness（Open Source Agent Harnesses）

导航进度：“Engineer” Agents? | Workflows | **Agent Harnesses** | Orchestration | Best Practices

---

## Slide 79: 框架生态全景（聚焦 Part 2）

在控制流光谱中，聚焦**由 AI 模型主导控制流的智能体（Agent）**与开源 Agent Harnesses。

> [原幻灯片本页主要为高亮 Part 2 区域的生态全景图]

---

## Slide 80: 什么是 Agent Harness？

- 图示来源：CS329Z Lecture 1（*Introduction — What Are Agentic Systems?*）

> [原幻灯片本页主要为引用第 1 讲的 Agent Harness 架构示意图]

---

## Slide 81: 是什么造就了不同 Agent Harness 之间的差异？

- 构建一个智能体涉及诸多设计抉择：**工具（Tools）**、**记忆（Memory）**、**上下文管理（Context Management）** 与 **执行方式（Execution）**。
- 不同的 Harness 会根据各自的任务场景与运行环境做出不同的权衡（Tradeoffs）。
- 一个优秀的 Harness 需要在**任务成功率（Task Success）**、**成本（Cost）**、**延迟（Latency）** 与 **用户控制权（User Control）** 之间取得平衡，而最佳平衡点取决于具体用例。

---

## Slide 82: Mini SWE-Agent

- **除 `bash` 外没有任何其他工具**。
- **完全线性的历史记录（Linear History）**：智能体的每一步操作都只是简单地追加（append）到消息列表中，仅此而已。
- **通过 `subprocess.run` 执行动作**：每一次动作都是完全独立的（而不是维护一个有状态的持续 Shell 会话）。

---

## Slide 83: OpenHands（Open Hands）

- **将每一步存储为一个事件（Event）**：磁盘上每个事件对应一个 JSON 文件，每一步发送给模型的消息列表都会基于这些事件重新构建。
- **维护持久化终端（Persistent Terminal）**：使用 `tmux` 会话，因此 `cd` 切换目录、环境变量以及虚拟环境（virtualenvs）都会在多条命令之间保留。
- **卡死自停机制**：当检测到相同的动作与结果连续重复 **4 次** 时，检测器会自动终止运行。

---

## Slide 84: Pi Agent

- **仅有 4 个工具**：`read`、`write`、`edit` 和 `bash`，且系统提示词（System Prompt）不到 **1,000 tokens**。
- **无权限系统（No permission system）**：完全以你启动它时所拥有的系统权限运行。
- **以树状结构（Tree）而非列表（List）存储历史**：你可以回到早先的某一条消息，并从那里开启新的分支（Branch）。
- **刻意保持极简（Deliberately Simple）**：没有规划模式（Plan Mode），也没有子智能体工具（Sub-agent Tool）。

---

## Slide 85: OpenClaw（Open Claw）

- **每 30 分钟自我唤醒一次**：心跳轮次（Heartbeat Turn）按计划周期性运行，若无需响应，智能体回复 `NO_REPLY` 以保持静默。
- **作为单一常驻网关（Long-lived Gateway）运行**：由一个单独的进程统一接管所有聊天渠道（Chat Channels）。
- **通过 Markdown 文件构建自身身份**：`AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`USER.md` 和 `MEMORY.md` 会被注入到系统提示词中。
- **每晚整理存储记忆**：每天凌晨 3:00，后台定时任务会通读当天的笔记，并将值得保留的部分迁移至 `MEMORY.md`。

---

## Slide 86: Harness 会带来巨大的差异（The Harness can make a big difference）

- 图示来源：https://arena.ai/blog/coding-agents-harness-tax

> [原幻灯片本页主要为图示/图片，展示不同 Harness 对编程智能体性能的影响（Harness Tax）]

---

## Slide 87-88: Meta-Harness

- 图示来源：https://arxiv.org/pdf/2603.28052

> [原幻灯片第 87-88 页主要为 Meta-Harness 论文的系统框架与实验结果示意图]

---

## Slide 89: 融会贯通（Bringing it together）

- 构建智能体**没有唯一固定不变的方法**。
- 在本课程中，你们将亲手实验上述所有的设计抉择。
- 也许下一个广受欢迎的 Agent Harness 就出自你手 :D

---

## Slide 90: 第四部分——编排与遥测（Orchestration and Telemetry）

导航进度：“Engineer” Agents? | Workflows | Agent Harnesses | **Orchestration** | Best Practices

---

## Slide 91: 框架生态全景（聚焦 Part 3）

在整体架构中，聚焦横跨 Model、Workflow 与 Agent 的**可靠性（Reliability）与可观测性（Observability）**层。

> [原幻灯片本页主要为高亮 Part 3 区域的生态全景图]

---

## Slide 92: 为什么需要编排与遥测？（Why is orchestration/telemetry needed?）

- 图示来源：https://metr.org/time-horizons/

> [原幻灯片本页主要为 METR 任务时间跨度（Time Horizons）趋势图表]

---

## Slide 93: 为什么需要编排与遥测？

- 智能体会运行很长一段时间（尽管上一页图表横轴是“人类耗时 / human-time”），支撑它们的基础设施必须足够可靠。
- 拥有日志（Logs）与可观测性工具（Observability Tools）对调试（Debugging）非常有帮助。
- 这些都是来自优秀软件工程实践的宝贵经验教训，如今同样迁移到了智能体工程领域。

---

## Slide 94: Temporal 主题页

> [原幻灯片本页主要为图示/图片（Temporal 标志页）]

---

## Slide 95-98: Temporal 执行模型（Temporal Execution Model）

通过逐步展开的架构图说明 Temporal 如何将客户端代码与服务端持久化编排解耦：

1. **Activities（活动）** *(Slide 95)*：位于你的代码（Client）中，是**可能会失败的功能单元**（Functional units that can fail）。
2. **Workflows（工作流）** *(Slide 96)*：将各个 Activities 串联组织在一起。
3. **Workers（工作节点）** *(Slide 97)*：区分运行业务逻辑的 **Activity Workers** 与负责编排的 **Workflow Workers**，并与 **Server** 交互。
4. **队列与持久化存储** *(Slide 98)*：
   - **Server** 内部维护 **Task Queue**（包含 **Activity Queue** 与 **Workflow Queue**），以及 **Storage**（持久化存储 **Execution History & State**，即执行历史与状态）。
   - Client 侧的 **Workers**（**Activity Workers** 与 **Workflow Workers**）从队列拉取任务执行，并将状态推进记录回 Server。

---

## Slide 99: 现场编程演示（Live Programming Demo）

> [原幻灯片本页为 Temporal 现场代码演示过渡页]

---

## Slide 100: 持久化工作流（Durable Workflows）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 101: 构建持久化工作流：Activities（备用演示页）

> [原幻灯片本页主要为定义 Activities 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 102: 构建持久化工作流：Workflow（备用演示页）

> [原幻灯片本页主要为定义 Workflow 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 103: 构建持久化工作流：Worker（备用演示页）

> [原幻灯片本页主要为启动 Worker 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 104: 构建持久化工作流：运行（Run it）（备用演示页）

> [原幻灯片本页主要为触发运行 Workflow 的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 105-106: 构建持久化工作流（备用演示页）

> [原幻灯片第 105-106 页主要为持久化工作流执行过程的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 107: 重试机制（Retries）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 108-111: 重试不稳定活动（Retrying Flaky Activities）（备用演示页）

> [原幻灯片第 108-111 页主要为配置与观察不稳定 Activity 自动重试的演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 112: 基于服务端的编排（Server Based Orchestration）（备用演示页）

> [原幻灯片本页主要为演示代码截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 113-117: 基于服务端的计时与调度（Server Based Timing）（备用演示页）

> [原幻灯片第 113-117 页主要为服务端定时器与长时等待演示的截图/图示（备用幻灯片：This is a backup slide in case we cannot do the live demo.）]

---

## Slide 118: 其他可观测性框架（Additional Observability Frameworks）

> [原幻灯片本页为过渡标题页]

---

## Slide 119: MLflow

- 图示来源：https://notebooks.databricks.com/devrel/mlflow/2024-11-27-dspy.html

> [原幻灯片本页主要为 MLflow 对 DSPy 追踪（Tracing）的界面截图/图示]

---

## Slide 120: LangSmith

- 图示来源：https://www.langchain.com/blog/announcing-langsmith

> [原幻灯片本页主要为 LangSmith 界面截图/图示]

---

## Slide 121: LangFuse

- 图示来源：https://langfuse.com/

> [原幻灯片本页主要为 LangFuse 界面截图/图示]

---

## Slide 122: 小结（Recap）

- **编排（Orchestration）** 保证了智能体运行的可靠性。
- **可观测性（Observability）** 使调试与监控成为可能。
- 将软件工程领域的最佳实践与成熟工具引入进来，同样适用于智能体工程。
- 配置**评估（Evals）**、**监控（Monitoring）**、**持久化执行（Durable Execution）** 等能力，正是区分“搭建智能体（Building Agents）”与“工程化构建智能体（Engineering Agents）”的分水岭。

---

## Slide 123: 第五部分——最佳实践与挑战（Best Practices and Challenges）

导航进度：“Engineer” Agents? | Workflows | Agent Harnesses | Orchestration | **Best Practices**

---

## Slide 124: 保持简单（Keep it Simple）

结合控制流光谱（`Model -> Workflow or Compound AI System -> Agent`）：
- **Model**：仅作为更大系统中的一小部分。
- **Workflow or Compound AI System**：逻辑与编排位于程序代码中。
- **Agent**：控制流由 AI 模型主导。

实践建议：
- 你**并不总是需要构建一个智能体**，有时一个工作流（Workflow）就足以胜任任务。
- 当你确实需要构建智能体时，请审慎思考**应该为其配备哪些工具**。
- 如果你拥有充足的数据，甚至可以考虑对模型进行端到端优化（End-to-End Optimization）。

---

## Slide 125: 让失败可观测且可恢复（Make Failures Observable and Recoverable）

- **追踪（Trace）** 模型调用、工具调用、状态变更以及错误信息。
- 设置**超时时间（Timeouts）**、**重试上限（Retry Limits）** 与 **执行预算（Execution Budgets）**。
- 记录输出日志并诊断失败原因。
- 持续监控系统的运行状态。
- ……（例如：你可以将错误信息抛回给智能体，让它尝试自我纠正并重试。）

---

## Slide 126: 案例：Shepherd

- 图示来源：https://arxiv.org/pdf/2605.10913

> [原幻灯片本页主要为 Shepherd 论文的系统示意图]

---

## Slide 127: 运行评估（Run Evaluations）

- 做出设计决策的最佳方式，就是以**评估（Evals）**为依据。
- 评估是实现**优化（Optimization）**的前提。
- 构建一套恰当的评估体系，是打造 AI 系统过程中最重要的步骤之一。
- 明智地选择评估指标（如准确率 Accuracy、成本 Cost、延迟 Latency 等）。
- 测试具有代表性的任务、边界情况（Edge Cases）以及失败场景（Failure Scenarios）。

---

## Slide 128: 运行评估——构建你的专属领域评估（Your Custom Domain Eval!）

- **重点**：**你自己的专属领域评估（Your Custom Domain Eval!）**
- ……除非你正在开发一个通用的编程智能体 Harness，或者测试通用的智能体系统改进方案，否则**标准编程基准（Standard Coding Benchmarks）并不是你应该去刷榜的目标**。

---

## Slide 129: 挑战与局限（Challenges / Limitations）

- **抽象会让你远离底层系统细节**，因此务必确保自己清楚底层究竟在发生什么。
- 构建复杂的 AI 系统时，往往很难定位失败究竟源自何处——**一定要去查看追踪链路（Traces）！**
- 基于框架进行开发会引入外部依赖，并使系统依赖于外部库后续的长期维护。
- 图示来源：https://hamel.dev/blog/posts/prompt/

---

## Slide 130: 小结（Recap）

- 通过 **`构建（Building） -> 运行（Running） -> 评估（Evaluating） -> 改进（Improving）`** 的闭环来工程化构建智能体——工程过程本身就是一个迭代循环！
- **从简开始**，只为确有必要的复杂性买单。
- **面向失败与恢复进行设计**。
- 借助实证数据与评估来权衡质量、成本与延迟。
- 彻底理解你的系统是如何运作的。

---

## Slide 131: 总结过渡页（Summary）

导航进度：“Engineer” Agents? | Workflows | Agent Harnesses | Orchestration | Best Practices

---

## Slide 132: 本讲总结（Summary）

- 什么是“工程化构建”智能体？（What does it mean to "Engineer" Agents?）
- 用于工作流与程序的框架（DSPy、LangGraph）
- 开源智能体 Harness（Open Source Agent Harnesses）
- 编排与遥测（Temporal 等）
- 最佳实践与挑战（Best Practices and Challenges）
