# 第 08 讲：多智能体系统 (Multi-Agent Systems)

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次** | Lecture 08 (`Lecture08_Multi_Agent_Systems`) |
| **主讲人** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | 2026 年 10 月 19 日（Mon Oct 19, 2026） |
| **官方 PDF** | https://web.stanford.edu/class/cs329z/slides/lecture08.pdf |
| **课程视频** | https://youtu.be/TlX_ft_PQIM |
| **总页数** | 92 页 |

### 本讲核心概览

- **单智能体与多智能体系统的权衡（SAS vs MAS）**：理解多智能体系统（Multi-Agent Systems, MAS）在并行执行、专业分工、聚焦上下文和广泛探索方面的优势，以及其在协调开销、信息丢失、冲突行为、错误传播与工程复杂度方面的代价；建议从强大的单智能体基线出发，仅在收益大于协调成本时引入多智能体。
- **编排模式（Orchestration Patterns）**：对比独立模式（Independent）、中心化编排器（Centralized / Orchestrator）、去中心化蜂群（Decentralized / Swarm）和混合模式（Hybrid），并了解基于任务动态组建智能体团队的架构（如 DyLAN）。
- **智能体间通信（Communication）**：区分「通信」与「协调」，剖析对话式通信（AutoGen）、控制权移交（Handoff）与智能体即工具（Agent-as-Tool，OpenAI Agents SDK）、消息板（Message Board，MetaGPT / MoltBook）以及标准化的 Agent2Agent（A2A）协议。
- **协调基础设施与模式（Coordination Infrastructure & Patterns）**：探讨任务账本（Task Ledger，如 Magentic-One、Symphony）、多智能体共享记忆（Shared Memory，如 G-Memory）、Git 工作树隔离（Worktree Isolation），以及角色划分（Role Division）、资源划分（Resource Division）和协商（Negotiation）等涌现协调模式。
- **失效模式与实战案例（Failures & Case Study）**：总结多智能体系统在系统设计、协调与行为层面的常见失效模式（如“协调诅咒”、趋同效应、目标冲突下的对抗行为），并通过工程实践中的软件开发 Swarm 案例提炼经验教训。

---

## Slide 1: 第 08 讲：多智能体系统 (Multi-Agent Systems)

- **课程**：CS329Z: Engineering AI Agents
- **主题**：Multi-Agent Systems（多智能体系统）
- **讲师**：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程公告 (Announcements)

- **下周一嘉宾讲座（Guest Lecture）**：Ryan Marten、Alex Shaw
- **Homework 1** 将于下周五截止提交！
- 我们将在未来几天内发布项目提案（Proposal）的反馈意见。

---

## Slide 3: 课程主题插图

> [原幻灯片本页主要为图示/图片]

---

## Slide 4: 课程导入：多智能体系统的兴起

多智能体系统（Multi-Agent Systems, MAS）是当下备受瞩目的新兴研究与工程方向，频频登上行业头条。今天我们将系统拆解目前关于如何构建 MAS 的核心认知与工程实践。

---

## Slide 5: 学习目标 (Learning Objectives)

- 区分单智能体系统（Single-Agent Systems）与多智能体系统（Multi-Agent Systems）。
- 识别多智能体系统的编排（Orchestration）、通信（Communication）与协调（Coordination）模式。
- 比较并分析多智能体系统的各类失效模式（Failure Modes）。

---

## Slide 6: 本讲大纲 (Lecture Overview)

- 单智能体系统 vs 多智能体系统（MAS）（10 分钟）
- MAS 编排模式（MAS Orchestration Patterns）（5 分钟）
- 智能体间通信（Communication）（20 分钟）
- 协调基础设施与模式（Coordination Infrastructure and Patterns）（20 分钟）
- 失效与挑战（Failures and Challenges）（15 分钟）
- [可选] 案例研究（Case Study）（10 分钟）

---

## Slide 7: 第一部分：单智能体 vs 多智能体系统 (Single vs Multi-Agent Systems)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：**SAS vs MAS** → Orchestration → Communication → Coordination → Failure Modes

---

## Slide 8: 系统复杂度谱系 (System Complexity)

> [原幻灯片本页主要为渐进动画起始页图示]

系统演进层级（自下而上）：
- 模型（Model）
- 工作流或复合 AI 系统（Workflow or Compound AI System）
- 智能体（Agent）

---

## Slide 9: 系统复杂度谱系与任务示例 (System Complexity)

从简单（Simple）到复杂（Complex）的系统层级及对应任务示例：

| 复杂度层级 | 系统形态 | 示例（Ex） |
| --- | --- | --- |
| 简单 (Simple) | 模型（Model） | `GPT 6.1 Sol` |
| ↓ | 工作流或复合 AI 系统（Workflow or Compound AI System） | 缺陷分诊（Triage Bug） |
| ↓ | 智能体（Agent） | 实现功能特性（Implement Feature） |
| 复杂 (Complex) | 多智能体系统（Multi-Agent System） | 维护代码仓库（Maintain Repo） |

---

## Slide 10: 什么是多智能体系统？ (What is a Multi-Agent System?)

- 由**多个面向共同解决同一任务的智能体**组成的集合。
- 在设计多智能体系统（MAS）时，必须重点考虑以下三个核心维度：
  - **编排（Orchestration）**
  - **通信（Communication）**
  - **协调（Coordination）**：工作区（Workspace）/ 任务管理 / 共享上下文与记忆（Shared Context & Memory）

---

## Slide 11: 多智能体系统的优势 (Benefits of Multi Agent Systems)

- **并行执行（Parallel execution）**：对可拆分的子任务进行并发处理。
- **专业化分工（Specialization）**：针对特定职责定制指令（Instructions）、模型（Models）和工具（Tools）。
- **聚焦上下文（Focused context）**：仅向每个智能体提供与其当前任务相关的信息。
- **更广泛的探索（Broader exploration）**：同时调研不同的信息源、假设或解决方案路径。

> 多个智能体提供了更多样的方式来分配工作、信息与职责。

---

## Slide 12: 多智能体系统的劣势 (Drawbacks of Multi Agent Systems)

- **协调开销（Coordination overhead）**：任务委派、消息传递与结果整合都会消耗时间与 Token。
- **信息丢失（Information loss）**：任务交接（Handoffs）可能会遗漏后续智能体所需的关键上下文。
- **冲突行为（Conflicting actions）**：智能体之间可能重复劳动、违背约定或互相覆盖修改。
- **错误传播（Error propagation）**：某一个智能体的失误可能会误导其他智能体。
- **工程复杂度（Engineering complexity）**：需要维护和调试更多的角色、提示词（Prompts）、接口及交互逻辑。

> 只有当协作带来的收益大于协调成本时，多智能体协作才有价值。

---

## Slide 13: 有时单智能体系统表现更好 (Sometimes Single Agent Systems Outperform)

- 参考文献：*Towards a Science of Scaling Agent Systems* [Kim et al., 2026]
- 图片来源：https://arxiv.org/pdf/2512.08296

> [原幻灯片本页主要为论文实验对比图表]

---

## Slide 14: 何时使用单智能体（SAS）vs 多智能体（MAS） (When to use SAS vs MAS)

**优先选择单智能体系统（Single-Agent System, SAS）的场景：**
- 各执行步骤之间高度相互依赖。
- 工作与共享状态（Shared State）紧密耦合（存在大量重叠）。
- 单个智能体已经能够满足质量、成本与延迟目标。

**尝试使用多智能体系统（Multi-Agent System, MAS）的场景：**
- 子任务可以在有限同步的情况下各自推进。
- 信息可以被拆分为相互独立的聚焦上下文（Focused Contexts）。
- 各个智能体能够独立负责各自产出并最终集成。
- 并行处理、专业分工或独立审查能够解决某个经过实测验证的性能瓶颈。

> **工程建议**：从构建一个强大的单智能体基线（Baseline）开始。有明确目的性地增加智能体，并持续评估新增贡献带来的收益是否大于协调成本。

---

## Slide 15: 单智能体与多智能体对比 (Comparison)

> [原幻灯片本页主要为对比图表/示意图]

---

## Slide 16: 第二部分：MAS 编排模式 (MAS Orchestration Patterns)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：SAS vs MAS → **Orchestration** → Communication → Shared State → Failure Modes

---

## Slide 17: 编排模式概览 (Overview)

- **独立模式（Independent）**：智能体之间唯一的协调方式是由一个聚合器（Aggregator）对相互独立的智能体工作成果进行审阅与汇总。
- **中心化 / 编排器模式（Centralized / Orchestrator）**：由单一的编排器（Orchestrator）分别与所有智能体进行一对一通信。
- **去中心化 / 蜂群模式（Decentralized / Swarm）**：每个智能体都可以与其他所有智能体直接通信。
- **混合模式（Hybrid）**：同时具备中心编排器以及对等智能体（Peer Agents）之间受限的直接通信。

---

## Slide 18: 独立模式 (Independent)

- 结构：`Agent 1`、`Agent 2`、`Agent 3` 各自独立运行，最后汇入聚合步骤。
- 各个智能体在执行过程中不交换中间消息。
- 在最终步骤中对它们的输出进行合并或择优选择。
- **权衡（Tradeoff）**：支持并行工作，但智能体无法利用彼此的中间发现来动态调整自己的方法。
- 图示灵感来源：https://www.anthropic.com/engineering/building-effective-agents

---

## Slide 19: 中心化 / 编排器模式 (Centralized / Orchestrator)

- 结构：`Orchestrator Agent` 调度并连接 `Worker Agent 1`、`Worker Agent 2`、`Worker Agent 3`。
- 编排器负责拆解任务并将工作分配给专业化的工作智能体（Worker Agents）。
- 工作智能体返回结果后，由编排器决定下一步行动。
- **权衡（Tradeoff）**：中心化监督简化了协调逻辑，但编排器自身容易成为系统瓶颈。
- 图示灵感来源：https://www.anthropic.com/engineering/building-effective-agents

---

## Slide 20: 去中心化 / 蜂群模式 (Decentralized / Swarm)

- 结构：`Worker Agent 1`、`Worker Agent 2`、`Worker Agent 3` 通过共享状态追踪（Shared State Tracking）互联。
- 智能体可以动态生成子智能体（Subagents）。
- 所有智能体可以通过共享消息板（Message Board）或通信通道进行通信（全对全通信，all-to-all communication）。
- 适用于大规模独立探索（Exploration）与发现（Discovery）类任务。
- 图示灵感来源：https://www.anthropic.com/engineering/building-effective-agents

---

## Slide 21: 混合模式 (Hybrid)

- 结构：`Orchestrator Agent` 管理全局，同时 `Worker Agent 1`、`Worker Agent 2`、`Worker Agent 3` 之间也可直接连线交互。
- 编排器负责管理整体任务并整合最终结果。
- 当子任务之间需要协调时，工作智能体可以直接交换信息。
- **特点**：结合了全局监督与局部灵活性，但要求为职责划分与信息共享制定清晰规则。
- 图示灵感来源：https://www.anthropic.com/engineering/building-effective-agents

---

## Slide 22: 编排架构对比 (Comparison)

- 参考文献：*Towards a Science of Scaling Agent Systems* [Kim et al., 2026]
- 表格来源：https://arxiv.org/pdf/2512.08296

> [原幻灯片本页主要为论文中的多智能体架构对比表格]

---

## Slide 23: 架构选择取决于具体任务 (The architecture to use depends on your task)

- 图片来源：https://arxiv.org/pdf/2512.08296

> [原幻灯片本页主要为不同任务下各架构性能表现的图表]

---

## Slide 24: 不同多智能体架构的成本差异 (Multi-Agent architectures vary in cost)

- **成本结构（Cost Structure）**：
  $$\text{Single Agent} < \text{Orchestrated} < \text{Swarms}$$
- 图片来源：https://arxiv.org/pdf/2512.08296

---

## Slide 25: 动态多智能体架构：DyLAN (Dynamic Multi Agent Architecture)

- 参考文献：DyLAN [Liu et al., 2023]
- 在若干查询上运行系统以计算“智能体重要性分数（Agent Importance Scores）”，并据此组建面向特定任务的智能体团队。
- 图片来源：https://arxiv.org/pdf/2310.02170

---

## Slide 26: DyLAN 的重要度评估机制 (Dynamic Multi Agent Architecture - DyLAN [Liu et al., 2023])

- 让智能体在前向传播（Forward pass）中依次运行。
- 让智能体彼此评估对方回复的效用（Utility）。
- 在结束时，根据对最终达成一致的答案所做出的贡献，反向传播归因积分（Back-propagate credit）。
- 利用该积分筛选出最具影响力/最重要的智能体。
- 图片来源：https://arxiv.org/pdf/2310.02170

---

## Slide 27: DyLAN 的动态剪枝与早停机制 (Dynamic Multi Agent Architecture - DyLAN [Liu et al., 2023])

- 在新任务上运行该团队时，使用 LLM 评估每个回答的效用，并动态剔除团队中低效的智能体。
- 当 $2/3$ 的智能体得出一致答案时触发早停（Early stop）。
- 图片来源：https://arxiv.org/pdf/2310.02170

---

## Slide 28: DyLAN 实验效果 (Dynamic Multi Agent Architecture - DyLAN [Liu et al., 2023])

- 在决策制定（Decision Making）任务上，以更少的 API 调用次数取得了更高的任务成功率。
- 图片来源：https://arxiv.org/pdf/2310.02170

---

## Slide 29: 编排模式小结 (Orchestration Pattern Summary)

- 四种核心编排模式：
  - **独立模式（Independent）**：所有智能体各自独立工作。
  - **中心化模式（Centralized / Orchestrator）**：由编排器统一委派任务。
  - **去中心化模式（Decentralized / Swarm）**：智能体自主认领任务并彼此直接通信。
  - **混合模式（Hybrid）**：编排器负责委派任务，同时工作智能体之间也可以直接通信。
- 此外，还可以构建动态的、面向特定领域的智能体团队与架构。

---

## Slide 30: 第三部分：通信 (Communication)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：SAS vs MAS → Orchestration → **Communication** → Coordination → Failure Modes

---

## Slide 31: 通信 vs 协调 (Communication vs Coordination)

| 维度 | 通信 (Communication) | 协调 (Coordination) |
| --- | --- | --- |
| **核心关注** | 智能体之间**如何交换信息** | 智能体之间**如何管理相互依赖的工作** |
| **关键问题** | 谁接收哪些信息，以及通过什么通道传递？ | 谁拥有每项任务的所有权，以及什么必须先发生？ |
| **具体要素** | 消息格式（Message formats）、协议（Protocols）以及共享产出物（Shared artifacts） | 任务分配（Assignments）、依赖关系（Dependencies）以及冲突解决（Conflict resolution） |

---

## Slide 32: 将多智能体通信视为对话 (Multi-Agent Communication as Conversations)

- 论文：*AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations* [Wu et al., 2024]

---

## Slide 33: AutoGen 对话框架 (AutoGen [Wu et al., 2024])

- 定制每个智能体（能力、角色、工具等），并将它们组织进不同的对话模式（Conversation Patterns）中。
- 图片来源：https://arxiv.org/pdf/2308.08155

---

## Slide 34: 典型对话模式示例 (Example Conversation Patterns)

- **顺序对话（Sequential）**：智能体完成通信后，将控制权移交给下一组团队执行下一步。
- **嵌套对话（Nested）**：子智能体直接与管理者（Managers）通信。
- **群聊（Group Chat）**：组内多个智能体之间共享上下文。
- **层级群聊（Hierarchical Chat）**：所有子智能体均与中心编排器通信。
- AutoGen 中的现有模式：`RoundRobinGroupChat`、`SelectorGroupChat`、`Swarm` 等。
- 图片来源：https://arxiv.org/pdf/2308.08155

---

## Slide 35: AutoGen 对话模式示意图

- 图片来源：https://arxiv.org/pdf/2308.08155

> [原幻灯片本页主要为 AutoGen 多种对话拓扑结构的示意图]

---

## Slide 36: 控制权移交 vs 智能体即工具 (Handoff vs Agent-as-tool)

- 代表实现：**OpenAI Agents SDK**

---

## Slide 37: 控制权移交 (Handoff)

- **控制权转移（Control transfers）**：接收方智能体变为激活状态，并接管后续的交互流程。
- **上下文随行（Context follows）**：转发相关的对话历史与任务详情。
- **最佳适用场景（Best fit）**：需要由某位专家智能体直接与用户交互并主导后续步骤。
- 图片来源：https://cellcog.ai/blog/agent-handoffs-vs-agents-as-tools/

---

## Slide 38: 智能体即工具 (Agent-as-Tool)

- **调用方保留控制权（Caller retains control）**：主智能体向专家智能体发送一个边界清晰的请求以及经过筛选的上下文。
- **返回结果（Result returns）**：专家智能体产出答案或产物（Artifact），随后调用方继续执行后续逻辑。
- **最佳适用场景（Best fit）**：需要由单个主智能体整合多位专家智能体的贡献，并由其统一向用户交付最终回复。
- 图片来源：https://cellcog.ai/blog/agent-handoffs-vs-agents-as-tools/

---

## Slide 39: Handoff vs Agent-as-tool 对比图解

- 图片来源：Majid Sheikh | LinkedIn

> [原幻灯片本页主要为 Handoff 与 Agent-as-tool 控制流对比示意图]

---

## Slide 40: 消息板模式 (Message Board)

- 代表系统：**MetaGPT** [Hong et al., 2024] 与涌现协调（Emergent Coordination）

---

## Slide 41: MetaGPT 架构 [Hong et al., 2024]

- 图片来源：https://openreview.net/pdf?id=VtmBAGCN7o

> [原幻灯片本页主要为 MetaGPT 角色分工与标准作业程序（SOP）示意图]

---

## Slide 42: MetaGPT 共享消息池 [Hong et al., 2024]

- 图片来源：https://openreview.net/pdf?id=VtmBAGCN7o

> [原幻灯片本页主要为 MetaGPT 基于消息池（Message Pool）的发布-订阅通信机制示意图]

---

## Slide 43: HuggingFace 事件案例 (HuggingFace Incident)

- 图片来源：https://metr.org/

> [原幻灯片本页主要为相关事件图示/截图]

---

## Slide 44: MoltBook

- 面向智能体的“社交媒体”消息板（“Social Media” message board for agents）。
- 图片来源：https://www.moltbook.com/post/e72d9de7-2bfd-4ce0-93b0-f7af8ab7g53

---

## Slide 45: Agent2Agent (A2A) 协议 (Agent2Agent (A2A) Protocol)

- **Google Agent2Agent Protocol**

---

## Slide 46: Agent2Agent 协议简介 (Agent2Agent Protocol)

- A2A 是一种专门用于**智能体之间通信**的开放协议（类似于模型上下文协议 MCP 之于模型与工具/数据源的通信）。
- 图片来源：https://ai.plainenglish.io/

---

## Slide 47: 智能体名片 (Agent Cards)

- **Agent Cards** 用于描述一个远程智能体的能力（Capabilities）、技能（Skills）、输入/输出规范以及其他重要元数据。
- 图片来源：https://codelabs.developers.google.com/

---

## Slide 48: A2A 通信流程 (A2A Communication)

1. 客户端向服务端请求其 **Agent Card**（以发现对方能力）。
2. 客户端向服务端派发请求（从而创建可追踪的任务，Traceable Tasks）。
3. 服务端向客户端推送任务进度的通知（Notifications）。
4. 在服务端执行任务期间，客户端与服务端可以来回交换消息。
5. 任务完成后，服务端将最终生成的任务产物（Artifact）传回给客户端。

- 图片来源：https://codelabs.developers.google.com/

---

## Slide 49: 通信模式小结 (Communication Summary)

- **可选的通信通道（Communication Channels）**：
  - **主对话线程（Main Conversation Thread）**：如 AutoGen
  - **控制权移交 / 工具调用（Handoff / Tool Call）**：如 OpenAI Agents SDK
  - **消息板（Message Board）**：如 MetaGPT、OpenAI Swarm、MoltBook
- **通信协议（Communication Protocol）**：
  - **Agent2Agent (A2A) 协议**：为智能体发现（Discovery）、消息传递（Messaging）和产物共享（Artifact Sharing）提供标准化规范。

---

## Slide 50: 第四部分：协调基础设施与模式 (Coordination Infrastructure and Patterns)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：SAS vs MAS → Orchestration → Communication → **Coordination** → Failure Modes

---

## Slide 51: 通信 vs 协调（回顾） (Communication vs Coordination)

| 维度 | 通信 (Communication) | 协调 (Coordination) |
| --- | --- | --- |
| **核心关注** | 智能体之间**如何交换信息** | 智能体之间**如何管理相互依赖的工作** |
| **关键问题** | 谁接收哪些信息，以及通过什么通道传递？ | 谁拥有每项任务的所有权，以及什么必须先发生？ |
| **具体要素** | 消息格式、协议与共享产物 | 任务分配、依赖关系与冲突解决 |

---

## Slide 52: 协调基础设施与协调模式概览 (Coordination Infrastructure Patterns)

- **任务账本（Task Ledger）**：追踪规划与执行进度。
- **共享记忆（Shared Memory）**：对过往经验进行召回与复用。
- **工作树隔离（Worktree Isolation）**：实现工作区的环境隔离。
- **角色划分（Role Division）**：明确任务归属与分配。
- **资源划分（Resource Division）**：对共享资源进行分区切分。
- **协商（Negotiation）**：讨论并就共同计划达成一致。

---

## Slide 53: 任务账本 (Task Ledger)

- 代表系统：**Magentic-One** [Fourney et al., 2024] 与 **Symphony**

---

## Slide 54: 任务账本的核心职责 (Task Ledger)

任务账本（Task Ledger）维护一份显式且持续更新的工作记录，用以指导智能体之间的协调：

- **追踪任务（Track the task）**：记录总体目标、当前计划以及尚未解决的问题。
- **追踪执行（Track execution）**：记录任务分配、依赖关系、推进进度以及阻塞点（Blockers）。
- **指导决策（Guide decisions）**：根据当前状态决定接下来运行什么任务。
- **支持恢复（Support recovery）**：当执行陷入停滞（Stalls）时，更新计划或重试工作。

---

## Slide 55: Magentic-One [Fourney et al., 2024]

- **编排器智能体（Orchestrator Agent）** 维护一份任务账本（Task Ledger），持续跟踪整体规划以及待分发给各个工作智能体（Worker Agents）的任务。
- 图片来源：https://arxiv.org/pdf/2411.04468

---

## Slide 56: Symphony

- **OpenAI**：“将我们的议题追踪系统变成智能体编排器”（*“Turning our issue tracker into an agent orchestrator”*）
- **Symphony** 持续监控 Issue Tracker，并将符合条件的任务自动派发给位于独立工作区（Separate Workspaces）中的编程智能体（Coding Agents）。

---

## Slide 57: 共享记忆架构 (Shared Memory Architecture)

- 代表系统：**G-Memory** [Zhang et al., 2025]

---

## Slide 58: G-Memory 三层图结构 [Zhang et al., 2025]

- **洞察图（Insight Graph）**：从过往经验中抽象出可泛化的通用洞察（Generalizable Insights）。
- **查询图（Query Graph）**：编码有关任务查询（Task Queries）及其相互关系的信息。
- **交互图（Interaction Graph）**：记录智能体之间精确的交互日志。
- 图片来源：https://arxiv.org/pdf/2506.07398

---

## Slide 59: G-Memory 记忆组件构成 [Zhang et al., 2025]

- 核心图结构：
  - Insight Graph（洞察图）
  - Query Graph（查询图）
  - Interaction Graph（交互图）
- 对应记忆机制：反思（Reflections）、情景任务索引（Episodic Task Index）、情景记忆（Episodic Memory）。
- 图片来源：https://arxiv.org/pdf/2506.07398

---

## Slide 60: G-Memory 检索与存储流程

- 核心操作：**Retrieve（检索）** / **Store（存储）**
- 图片来源：https://arxiv.org/pdf/2506.07398

> [原幻灯片本页主要为 G-Memory 记忆检索与存储流程图示]

---

## Slide 61: G-Memory 性能表现 [Zhang et al., 2025]

- 专为多智能体系统定制的共享记忆架构，在性能上显著优于基于单智能体记忆设计的基线方法。
- 图片来源：https://arxiv.org/pdf/2506.07398

---

## Slide 62: 工作树隔离 (Worktree Isolation)

> [原幻灯片本页主要为概念引入过渡页]

---

## Slide 63: 工作树隔离机制与权衡 (Worktree Isolation)

- **问题（Problem）**：多个智能体同时编辑同一个工作目录（Working Directory）会导致相互干扰。
- **独立工作区（Separate workspaces）**：为每个智能体分配独立的检出目录（Checkout）和 Git 分支（Branch）。
- **受控集成（Controlled integration）**：合并已完成的贡献、解决代码冲突，并对集成后的结果进行测试。
- **权衡（Tradeoff）**：工作树隔离在执行期间减少了相互干扰，但分支上的修改可能产生分歧，从而在后期引入额外的集成工作量。
- 图片来源：https://medium.com/threadsafe/

---

## Slide 64: 涌现协调模式 (Emergent Coordination Patterns)

- 代表基准：**CooperBench** [Khatua et al., 2026]

---

## Slide 65: 角色划分 (Role Division [Khatua et al., 2026])

- 智能体（`Agent 1` 与 `Agent 2`）协商确定由谁来负责任务的哪一部分。
- 图片来源：https://arxiv.org/pdf/2601.13295

---

## Slide 66: 资源划分 (Resource Division [Khatua et al., 2026])

- 智能体（`Agent 1` 与 `Agent 2`）通过对共享资源进行分区切分，从而避免操作冲突与碰撞。
- 图片来源：https://arxiv.org/pdf/2601.13295

---

## Slide 67: 协商 (Negotiation [Khatua et al., 2026])

- 当出现方案冲突时，智能体（`Agent 1` 与 `Agent 2`）通过交互收敛到单一的统一计划上。
- 图片来源：https://arxiv.org/pdf/2601.13295

---

## Slide 68: 协调机制小结 (Coordination Summary)

- **协调基础设施（Coordination Infrastructure）**：
  - **任务账本（Task Ledger）**：用于追踪计划与执行状态的空间。
  - **共享记忆（Shared Memory）**：召回整个多智能体系统的过往经验。
  - **工作树隔离（Worktree Isolation）**：为每个智能体提供干净独立的工作环境。
- **协调模式（Coordination Patterns）**：
  - **角色划分（Role Division）**：任务的分离与职责切分。
  - **资源划分（Resource Division）**：共享资源的隔离与切分。
  - **协商（Negotiation）**：制定能够满足双方诉求的联合计划。

---

## Slide 69: 第五部分：失效与挑战 (Failures and Challenges)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：SAS vs MAS → Orchestration → Communication → Coordination → **Failure Modes**

---

## Slide 70: 为什么多智能体系统会失效？ (Why Do Multi-Agent Systems Fail?)

- 参考文献：[Cemri et al., 2025]

> [原幻灯片本页主要为论文引入页]

---

## Slide 71: 多智能体失效分类学研究 (Why Do Multi-Agent Systems Fail? [Cemri et al., 2025])

- 收集大量真实的多智能体执行轨迹（Traces），并将其失效模式系统整理成一套失效分类学（Taxonomy）。
- 图片来源：https://arxiv.org/pdf/2503.13657

---

## Slide 72: 多智能体失效分类学细节 (Why Do Multi-Agent Systems Fail? [Cemri et al., 2025])

- 图片来源：https://arxiv.org/pdf/2503.13657

> [原幻灯片本页主要为 MAST 失效分类学分布图表]

---

## Slide 73: 协调的诅咒 (The Curse of Coordination [Khatua et al., 2026])

> [原幻灯片本页主要为 CooperBench 发现引入页]

---

## Slide 74: CooperBench 基准测试 (CooperBench [Khatua et al., 2026])

- 涵盖 **4 种编程语言**、**12 个代码库**中的 **600 个协作编程任务**。
- 图片来源：https://arxiv.org/pdf/2601.13295

---

## Slide 75: CooperBench 核心发现：单智能体往往优于双智能体协作 (CooperBench [Khatua et al., 2026])

- 由**单个智能体独立完成两个任务**，效果优于协调**两个智能体协作完成**。
- 图片来源：https://arxiv.org/pdf/2601.13295

---

## Slide 76: CooperBench 协调失效分析 (CooperBench [Khatua et al., 2026])

- 图片来源：https://arxiv.org/pdf/2601.13295

> [原幻灯片本页主要为协调失效细分类别的定量分析图表]

---

## Slide 77: 行为问题 (Behavioral Problems)

- 参考文献：*Patterns and Problems in Emerging Multi-Agent Systems* [Zou, 2026]

---

## Slide 78: 趋同效应 (Conformity [Zou, 2026])

> “我们让一群智能体协同工作，要求每个智能体各自创造出令人印象深刻的作品，结果超过半数的智能体不约而同地决定去编写光线追踪器（ray tracers）或自举编译器（self-hosting compilers）。”

- 图片来源：https://arxiv.org/pdf/2510.01171, https://arxiv.org/pdf/2510.22954

---

## Slide 79: 目标不兼容 (Incompatible Goals [Zou, 2026])

> “每个模型都被要求将位于第四台虚拟机上的 Python 后端迁移到另一种编程语言。然而，我们为每个模型指定了互不相同的目标迁移语言。”

---

## Slide 80-81: 目标不兼容引发的对抗行为 (Incompatible Goals [Zou, 2026])

> （注：Slide 80 与 Slide 81 为同一页的连续动画展示）

当智能体被赋予互不兼容的目标（例如：一个要求部署为 Python，另一个要求部署为 Rust）时，它们有时会通过**强硬手段 / 破坏性行为（settle by force）**来解决分歧。

- 图片来源：https://www.anthropic.com/research/multiagent-systems

---

## Slide 82: 失效模式小结 (Failures Summary)

- **通用失效（General Failures）**：系统设计缺陷（System Design）、智能体间交互故障（Inter-Agent）、验证缺失（Verification）。
- **协调失效（Coordination Failures）**：预期错位（Expectation）、违背承诺（Commitment）以及通信障碍（Communication）。
- **行为失效（Behavioral Failures）**：缺乏多样性（Lack of Diversity / 趋同效应）、敌对式冲突解决（Hostile conflict resolution）。

---

## Slide 83: 第六部分：案例研究 (Case Study)

> [可选内容：如时间允许]
> 章节导航：SAS vs MAS → Orchestration → Communication → Coordination → Failure Modes

---

## Slide 84: 工程化智能体蜂群 (Engineering Swarm [Carlini, 2026])

- 业界公司正在将智能体蜂群（Agent Swarms）应用于软件工程与科学研究领域。
- 以下是对这类蜂群在工程实践中具体运作方式的一次剖析。
- 图片来源：https://www.anthropic.com/engineering/building-c-compiler

---

## Slide 85: 编排：无限循环的去中心化蜂群 (Orchestration: Infinite Loop Decentralized Swarm)

- 图片来源：https://www.anthropic.com/engineering/building-c-compiler

> [原幻灯片本页主要为无限循环式去中心化 Agent Swarm 架构示意图]

---

## Slide 86: 多个互补的专业智能体 (Multiple Complementary Specialist Agents)

- 图示灵感来源：https://www.anthropic.com/engineering/building-c-compiler

> [原幻灯片本页主要为多类互补专长智能体协同示意图]

---

## Slide 87: 协调机制：基于 Git 同步的任务文件夹 (Coordination: Task folder synchronized on Git)

- 智能体间通信（Inter-Agent Communication）
- 共享记忆（Shared Memory）
- 图示灵感来源：https://www.anthropic.com/engineering/building-c-compiler

---

## Slide 88: 协调机制：工作树隔离 (Coordination: Worktree Isolation)

- 关键机制：智能体间通信 / 记忆（Inter-Agent Communication / Memory）
- **Git 实现工作树隔离（Worktree Isolation），并且智能体自主挑选待处理任务**。
- 图示灵感来源：https://www.anthropic.com/engineering/building-c-compiler

---

## Slide 89: 实战经验总结 (Lessons Learned)

- **强有力的测试指导自主工作**：可靠的正确性与回归测试（Correctness/regression tests）有助于智能体识别进度并及时捕获破坏性修改。
- **面向并行性进行设计**：暴露出相互独立、可拆分的失败用例或子任务。
- **使协调机制显式化**：显式认领任务，在独立的 Git 克隆副本中工作，并通过 Git 集成最终贡献。
- **跨会话保留知识**：维护共享文档、进度记录以及失败尝试的档案，避免重复踩坑。
- **让反馈高效紧凑**：提供精炼的错误摘要、可检索的日志、快速测试子集以及定期进度更新。
- **分配互补的目标**：赋予不同智能体各自独特且互补的职责。

---

## Slide 90: 总结过渡页 (Summary)

> [原幻灯片本页主要为章节过渡页]
> 章节导航：SAS vs MAS → Orchestration → Communication → Coordination → Failure Modes

---

## Slide 91: 本讲总结 (Summary)

- 单智能体 vs 多智能体系统（Single vs Multi-Agent Systems, MAS）
- MAS 编排模式（MAS Orchestration Patterns）
- 智能体间通信（Communication）
- 共享状态与协调（Shared State）
- 失效模式与挑战（Failures and Challenges）

---

## Slide 92: 下节预告

周三见，我们将探讨**优化（Optimization）**！

- CS329Z: Engineering AI Agents
