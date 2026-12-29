# 第 7 讲：智能体记忆架构（Agent Memory Architectures）

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 07 — `Lecture07_Agent_Memory_Architectures` |
| **课程标题** | 智能体记忆架构（Agent Memory Architectures） |
| **授课日期** | 2026 年 10 月 14 日（Wed Oct 14, 2026） |
| **讲师团队** | Diyi Yang, Michael Ryan, John Yang |
| **官方课件（PDF）** | https://web.stanford.edu/class/cs329z/slides/lecture07.pdf |
| **课程视频** | https://youtu.be/qh5tP6PBZ6U |
| **总页数** | 103 页 |

### 本讲核心概览

- **动机与价值**：长期运行、跨多轮会话（Multi-session）的智能体必须依赖记忆机制，否则会面临流程丢失、知识遗忘与进度中断；记忆带来个性化（Personalization）、从经验中学习（Learning from Experience）与有状态性（Statefulness）。
- **记忆分类（CoALA 框架）**：区分工作记忆（Working Memory，即上下文窗口）、情景记忆（Episodic Memory，过往行为轨迹与对话日志）、语义记忆（Semantic Memory，世界事实与用户偏好）和程序记忆（Procedural Memory，完成任务的技能与规则），并对比参数化记忆（Parametric Memory）与上下文记忆（Context Memory）。
- **记忆架构与四大设计模式**：围绕「存什么（What）、何时触发（When）、如何存储与检索（How）」三大问题，介绍文件系统（Filesystem）、数据库（Database）与知识图谱（Knowledge Graph）三类底层载体，并剖析四种核心模式——从经验中学习流程（Voyager、AWM、Skill Files）、分层记忆架构（MemGPT、MemoryOS）、反思式记忆整合（Reflexion、Generative Agents）以及后台记忆维护（Sleep Time Compute、A-Mem、Mem0）。
- **记忆评估基准**：理想评估应满足真实性（Realistic）、长上下文（Long-Context）、高挑战性（Challenging）与可验证性（Verifiable），涵盖 LoCoMo、PersonaMem、LongMemEval-v2 与 MemoryArena 的演进。
- **挑战与开放问题**：包括记忆取舍（记住什么与遗忘什么）、信任/隐私与用户控制（程序记忆投毒与隐私泄露），以及正确使用记忆（避免过度个性化与盲目迎合上下文）。

---

## Slide 1: 封面 — 智能体记忆架构
- **课程**：CS329Z: Engineering AI Agents
- **主题**：智能体记忆架构（Agent Memory Architectures）
- **讲师**：Diyi Yang, Michael Ryan, John Yang

## Slide 2: 课程通知（Announcements）
- Laude Institute 通过与 AWS 合作，为每位同学额外提供了 200 美元的 Amazon 云额度（credits）！
- 领取该额度的具体细节将于近期发送给大家。
- **HW1 截止时间**：10 月 30 日（还剩 2 周零 2 天！）。

## Slide 3: 引言示例（一）
> [原幻灯片本页主要为图示/图片]

- `…`
- 图片来源：https://andonlabs.com/blog/ai-bosses-2

## Slide 4: 引言示例（二）
> “也检查一下这个收件箱，建议一下哪些邮件可以归档或删除，在我指示你之前不要采取行动。”
>
> （原文：“Check this inbox too and suggest what you would archive or delete, don’t action until I tell you to.”）

- 图片来源：https://x.com/summeryue0/status/2025774069124399363

## Slide 5: 核心论点
- 对于长期运行（long-running）、跨多轮会话（multi-session）的智能体而言，记忆至关重要。
- 本讲将介绍智能体记忆的类型，以及几种具体的智能体记忆架构。

## Slide 6: 学习目标（Learning Objectives）
- 认识到记忆在多会话、面向用户的智能体系统中的重要性。
- 能够根据设计模式区分不同的智能体记忆架构。
- 识别智能体记忆领域当前面临的持续性挑战。

## Slide 7: 本讲大纲（Lecture Overview）
1. **引入智能体记忆的动机**（Motivating Agent Memory，5 分钟）
2. **回顾：智能体记忆的类型**（Review: Types of Agent Memory，10 分钟）
3. **智能体记忆架构**（Agent Memory Architectures，35 分钟）
4. **评估智能体记忆**（Evaluating Agent Memory，15 分钟）
5. **挑战与开放问题**（Challenges and Open Problems，10 分钟）

## Slide 8: 第一部分 — 引入智能体记忆的动机
- **主题**：Motivating Agent Memory
- **进度导航**：**动机（Motivation）** | 记忆类型（Memory Types） | 架构（Architectures） | 评估（Evaluation） | 挑战（Challenges）

## Slide 9: 没有记忆会带来哪些问题？
- **流程丢失（Loss of procedure）**：每次都需要重新教智能体如何完成同一项任务。
- **知识丢失（Loss of knowledge）**：重要的事实、规则和用户偏好在跨会话之间可能会丢失。
- **进度丢失（Loss of progress）**：随着会话变长，智能体可能会忘记自己做过什么、早期的目标以及先前的指令等。

## Slide 10: 智能体记忆带来的收益
- **个性化（Personalization）**：智能体能够学习并记住用户的个人偏好。
- **从经验中学习（Learning from Experience）**：智能体可以在一次会话中学到技能，并在后续会话中复用。
- **有状态性（Statefulness）**：你可以在新对话中从上次中断的地方继续（例如：“重新打开我们之前正在处理的那份提案”）。

## Slide 11: 个性化示例 [Jiang et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2504.14225v2#page=2

## Slide 12: 从经验中学习示例 [Wang et al., 2024]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2409.07429

## Slide 13: 有状态性示例 [Du et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2505.20231v2#page=1

## Slide 14: 第二部分 — 智能体记忆的类型
- **主题**：Types of Agent Memory
- **进度导航**：动机（Motivation） | **记忆类型（Memory Types）** | 架构（Architectures） | 评估（Evaluation） | 挑战（Challenges）

## Slide 15: 语言智能体的认知架构（CoALA）[Sumers et al., 2024]
- **Cognitive Architectures for Language Agents (CoALA)** [Sumers et al., 2024]

## Slide 16: CoALA 架构图 [Sumers et al., 2024]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2309.02427

## Slide 17: 工作记忆（Working Memory）
- 通常是大模型的**上下文窗口（Context Window）**。
- 指智能体当前所看到并正在进行推理的信息。
- 包括环境观察（observations）、目标（goals）、用户输入（user input）以及内部推理过程（internal reasoning）。
- 图片来源：https://www.anthropic.com/engineering/building-effective-agents

## Slide 18: 情景记忆（Episodic Memory）
- 记录智能体过往行为的序列（即**执行轨迹 Trajectories**）。
- 在聊天机器人（chatbots）中，它表现为所有历史对话的存储库。
- 通常是所发生事件的原始日志（raw logs）。
- 图片来源：https://arxiv.org/pdf/2304.03442

## Slide 19: 语义记忆（Semantic Memory）
- 存储关于世界的事实性知识。
- 关于用户的详细信息、偏好设置、通用知识等均属于语义记忆。
- 这正是人们在谈论聊天机器人“记忆”时最常想到的类型。
- 图片来源：https://openai.com/index/memory-and-new-controls-for-chatgpt/

## Slide 20: 程序记忆（Procedural Memory）
- 可作用于工作记忆、用以决定智能体行为的一组规则集合。
- 本质上就是智能体的**技能（skills）**。
- 即关于**如何（HOW）**完成任务的知识。
- 图片来源：https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction

## Slide 21: 参数化记忆 vs. 上下文记忆（Parametric vs Context Memory）

| 对比维度 | 参数化记忆（Parametric） | 上下文记忆（Context） |
| --- | --- | --- |
| **存储位置** | 内置在模型权重（model weights）中 | 添加到模型的上下文（model context）中 |
| **语义记忆（Semantic）** | 预训练知识（Pre-trained knowledge） | 检索到的事实（Retrieved Facts） |
| **程序记忆（Procedural）** | 指令遵循能力（Instruction following） | 检索到的技能（Retrieved Skills） |
| **情景记忆（Episodic）** | 不适用（Not Applicable） | 检索到的历史对话（Retrieved conversations） |
| **更新与管理方式** | 可通过微调（fine-tuning）注入更多知识或技能 | 由上下文管理器（context manager）动态拉取恰当的记忆 |

## Slide 22: 回顾（Recap）
> [原幻灯片本页主要为表格/图示]

- 表格来源：CS329Z Lecture 1

## Slide 23: 第三部分 — 智能体记忆架构
- **主题**：Agent Memory Architectures
- **进度导航**：动机（Motivation） | 记忆类型（Memory Types） | **架构（Architectures）** | 评估（Evaluation） | 挑战（Challenges）

## Slide 24: 核心问题：存什么、何时存、如何存？（What, When, and How?）
- **存/取什么（What will get stored to/retrieved from memory）？**
  - 事实（具体的与通用的）、流程（Procedures）、对话进展（Conversation Progression）等……
- **何时触发记忆存储/检索（When will we trigger the memory storage/retrieval）？**
  - 智能体工具（按需调用，on-demand）、后台工作进程（background workers）、事件驱动（event-driven）等……
- **如何存储与检索记忆（How will we store memories/retrieve from memory）？**
  - 文件系统（Filesystem）、数据库（检索，retrieval）、知识图谱（knowledge graphs）等……

## Slide 25: “如何存”：三大底层记忆系统（How: Three Systems for Memory）
- 在记忆底层，我们需要某种方式将信息持久化存储到磁盘并从中读取。
- 最常见的三种实现方案是：**文件系统（Filesystem）**、**数据库（Database）**和**知识图谱（Knowledge Graphs）**。

## Slide 26: 记忆系统一：文件系统（Filesystem）
- 每一条记忆都是一个文件（Every memory is a file）。
- 可以让智能体自主管理自己的记忆。
- 天然自带层级结构（Adds hierarchy by default）。
- `grep`、`ls` 以及其他 bash 命令本身就是记忆操作工具。
- 图片来源：https://www.langchain.com/blog/how-we-built-agent-builders-memory-system

## Slide 27: 记忆系统二：数据库（Database）
- 可以构建向量数据库（vector database）并从中检索记忆。
- 如果需要对元数据（metadata）进行检索，也常配合使用 SQLite 数据库。
- 对于精确词项查找（exact term lookup），可以使用 BM25。
- 回顾我们此前的检索增强生成（RAG）课程内容！

## Slide 28: 记忆系统三：知识图谱（Knowledge Graph）[Rasmussen et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 代表系统：**Zep**
- 图片来源：https://www.getzep.com/
- 图片来源：https://blog.dailydoseofds.com/p/hands-on-build-an-ai-agent-with-human

## Slide 29: 设计模式概览（Pattern Overview）
- **模式一：从经验中学习流程（Learning Procedures from Experience）**：召回过往成功的执行轨迹。
- **模式二：分层记忆体系（Tiered Memory Hierarchy）**：组织与调度长期记忆和短期记忆。
- **模式三：反思式记忆整合（Reflective Memory Consolidation）**：在将记忆存入库前先进行反思与提炼。
- **模式四：记忆维护（Memory Maintenance）**：清理、删除以及更新过时或冲突的旧记忆。

## Slide 30: 模式一：从经验中学习流程
- **Pattern 1: Learning Procedures from Experience**

## Slide 31: Voyager [Wang et al., 2023]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2305.16291

## Slide 32: Voyager 技能库（Voyager Skill Library）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2305.16291

## Slide 33: Voyager 技能库的效果
- 技能库（Skill Library）使 Voyager 能够在 **102 次提示词迭代（prompt iterations）**内合成出钻石工具（diamond tools）。
- 如果没有技能库，这一目标此前从未达成过。
- 图片来源：https://arxiv.org/pdf/2305.16291

## Slide 34: Voyager 技能库（续）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2305.16291

## Slide 35: 智能体工作流记忆（Agent Workflow Memory, AWM）[Wang et al., 2024]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2409.07429

## Slide 36: AWM 归纳“工作流”（Inducing the “Workflows”）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2409.07429

## Slide 37: AWM 的“工作流”使用方式
- 在求解任务时，这些归纳出的工作流会作为上下文直接包含在系统提示词（system prompt）中。
- 图片来源：https://arxiv.org/pdf/2409.07429

## Slide 38: AWM 实验结果
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2409.07429

## Slide 39: 技能文件（Skill Files）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction

## Slide 40: 技能文件（续）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

## Slide 41: 局限性（Limitation）
- 这些程序记忆存储方案在动态环境（dynamic environments）中不够鲁棒。[Cao et al., 2026]
- 技能文件（Skill files）是面向通用用户的智能体中最常见的解决方案（且同样支持更新）。
- `???`（幻灯片标注待思考/存疑点）

## Slide 42: 模式二：分层记忆体系
- **Pattern 2: Tiered Memory Hierarchy**

## Slide 43: MemGPT [Packer et al., 2024]
- **核心洞见（Key Insight）**：赋予大语言模型（LLM）工具，让它自己管理自己的记忆。
- 图片来源：https://arxiv.org/pdf/2310.08560

## Slide 44: MemGPT [Packer et al., 2024]（架构细节）
- **核心洞见（Key Insight）**：赋予 LLM 工具，让它自己管理自己的记忆。
- 消息队列采用先进先出（FIFO）策略。
- 结合向量数据库（Vector Database）与字符串/日期检索（String/Date Lookup）。
- 图片来源：https://arxiv.org/pdf/2310.08560

## Slide 45: 记忆操作函数：写入与替换（Memory Functions: Write/Replace）
- **Working Context Write**（写入工作上下文）与 **Working Context Replace**（替换工作上下文）。
- 归档记忆（archival memory）具有类似的写入/操作工具，但召回记忆（recall memory）没有此类手动修改工具。
- 图片来源：https://arxiv.org/pdf/2310.08560

## Slide 46: 记忆操作函数：检索（Memory Functions: Search）
- 检索范围：**召回存储（Recall Storage）**与**归档存储（Archival Storage）**。
- 无需检索工作记忆（working memory），因为它本身已经处于当前上下文之中。
- 图片来源：https://arxiv.org/pdf/2310.08560

## Slide 47: MemGPT 实验结果
> [原幻灯片本页主要为图示/图片]

- 幻灯片来源：CS224N

## Slide 48: MemoryOS [Kang et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2506.06326

## Slide 49: MemoryOS 层级划分 [Kang et al., 2025]
- **短期记忆（Short Term Memory）**
- **中期记忆（Medium Term Memory）**
- **长期画像记忆（Long Term Persona Memory）**
- 图片来源：https://arxiv.org/pdf/2506.06326

## Slide 50: 模式三：反思式记忆整合
- **Pattern 3: Reflective Memory Consolidation**

## Slide 51: 温故：Reflexion [Shinn et al., 2023]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2303.11366

## Slide 52: 温故：反思的重要性（Importance of Reflecting）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2303.11366

## Slide 53-56: 生成式智能体（Generative Agents）[Park et al., 2023]
> [原幻灯片第 53-56 页主要为逐步展开的架构图示/图片]

- 图片来源：https://arxiv.org/pdf/2304.03442

## Slide 57: 模式四：记忆维护
- **Pattern 4: Memory Maintenance**

## Slide 58: 睡眠时间计算（Sleep Time Compute）[Lin et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2504.13171

## Slide 59: 睡眠时间计算（Sleep Time Compute）[Lin et al., 2025]（博客图示）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://www.letta.com/blog/sleep-time-compute/

## Slide 60: 睡眠时间计算（Sleep Time Compute）[Lin et al., 2025]（实验/机制图）
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2504.13171

## Slide 61: A-Mem：面向 LLM 智能体的智能体化记忆 [Xu et al., 2025]
- **A-Mem: Agentic Memory for LLM Agents** [Xu et al., 2025]
- **核心思路（Key Idea）**：专门构建一个智能体来负责记忆管理（Build an Agent just for Memory Management）。
- 图片来源：https://arxiv.org/pdf/2502.12110

## Slide 62: A-Mem 架构图 [Xu et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2502.12110

## Slide 63: Mem0 [Chhikara et al., 2025]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2504.19413

## Slide 64: Mem0 冲突检测与记忆更新机制 [Chhikara et al., 2025]
- 一个后台记忆工作流（background memory workflow）负责检测冲突并自动更新记忆。
- 定义了四种记忆解决操作：`ADD`（新增）、`UPDATE`（更新）、`DELETE`（删除）和 `NOOP`（无操作）。
- 图片来源：https://arxiv.org/pdf/2504.19413

## Slide 65-66: 回顾（Recap）
> [原幻灯片第 65-66 页主要为逐步展开的总结图表/图片]

## Slide 67: 第四部分 — 评估智能体记忆
- **主题**：Evaluating Agent Memory
- **进度导航**：动机（Motivation） | 记忆类型（Memory Types） | 架构（Architectures） | **评估（Evaluation）** | 挑战（Challenges）

## Slide 68: 理想评估基准的准则（Desiderata）
- **真实性（Realistic）**：记忆来源（大海捞针中的“干草堆” haystack）和查询问题都应反映真实应用场景。
- **长上下文（Long-Context）**：没有必要在短对话上评测记忆能力。
- **高挑战性（Challenging）**：如果基准测试太简单，就无法区分不同系统在失败模式上的差异。
- **可验证性（Verifiable）**：我们应当能明确判断系统在该任务上是成功还是失败。

## Slide 69: 评估基准概览（Overview）
- **LoCoMo**：基于智能体扮演用户进行多轮长模拟对话的多任务评估基准。
- **PersonaMem**：基于在多轮模拟用户对话中不断演化的个人偏好构建的选择题评估基准。
- **LongMemEval-v2**：针对 Web 智能体轨迹细节召回的评估基准，包含多样化的人工编写查询。
- **MemoryArena**：包含逐步递进子任务的多任务可验证完成度评估基准。

## Slide 70: LoCoMo [Maharana et al., 2024]
- **论文标题**：Evaluating Very Long-Term Conversational Memory of LLM Agents（评估 LLM 智能体的超长期对话记忆）

## Slide 71: LoCoMo 示例 [Maharana et al., 2024]
> [原幻灯片本页主要为图示/图片]

- 图片来源：https://aclanthology.org/2024.acl-long.747.pdf

## Slide 72: 构建 LoCoMo（Constructing LoCoMo）
- 采用了“生成式智能体（Generative Agents）”架构来生成对话数据。
- 图片来源：https://aclanthology.org/2024.acl-long.747.pdf

## Slide 73: LoCoMo 上的 RAG 实验结果
- 即使模型检索到了正确的记忆，它们也未必总能正确地利用这些记忆。
- 图片来源：https://aclanthology.org/2024.acl-long.747.pdf

## Slide 74: LoCoMo 特性评估
- 🟨 **真实性（Realistic）**：用户之间的模拟对话并不完全符合我们希望智能体在现实中检索的场景。
- 🟨 **长上下文（Long-Context）**：每段对话约 16.6k tokens。
- ✅ **高挑战性（Challenging）**：多任务、包含对抗性问题（adversarial）。
- ✅ **可验证性（Verifiable）**：问答任务具备标准答案（ground truth）。
- **演进方向**：人们会经历多段对话，且偏好会随时间变化；我们可以改为模拟“用户与助手智能体”之间的对话，而非用户与用户之间的对话 ➡

## Slide 75: PersonaMem [Jiang et al., 2025]
- **PersonaMem** [Jiang et al., 2025]
> [原幻灯片本页主要为图示/图片]

## Slide 76-77: PersonaMem 详情 [Jiang et al., 2025]
> [原幻灯片第 76-77 页主要为逐步展开的图示/图片]

- 图片来源：https://arxiv.org/pdf/2504.14225

## Slide 78: PersonaMem 对比/展示 [Jiang et al., 2025]
> [原幻灯片本页主要为图示/图片]

## Slide 79: PersonaMem 实验结论 [Jiang et al., 2025]
- 记忆/RAG 至关重要，而 Mem0 有助于处理偏好演化（preference evolution）和近期偏好（recent preferences）。
- 图片来源：https://arxiv.org/pdf/2504.14225

## Slide 80: PersonaMem 特性评估
- 🟨 **真实性（Realistic）**：模拟用户与智能体之间的对话是一个进步，但多项选择题并不能真实反映智能体在实际中需要如何使用记忆信息。
- ✅ **长上下文（Long-Context）**：单段对话最长接近 1M tokens。
- 🟨 **高挑战性（Challenging）**：带有干扰项（distractors）的多项选择题。
- ✅ **可验证性（Verifiable）**：多项选择题具备标准答案（ground truth）。
- **演进方向**：如果我们构建针对“智能体执行轨迹（agent trajectories）”而非仅仅是对话的记忆评测，会怎么样？ ➡

## Slide 81: LongMemEval-v2 [Wu et al., 2026]
- **LongMemEval-v2** [Wu et al., 2026]
> [原幻灯片本页主要为图示/图片]

## Slide 82-83: LongMemEval-v2 概览 [Wu et al., 2026]
> [原幻灯片第 82-83 页主要为逐步展开的图示/图片]

- 图片来源：https://arxiv.org/pdf/2605.12493

## Slide 84: LongMemEval-v2 构建方法（Construction）
- 使用 Codex（GPT-5.2 和 GPT-5-mini）在四个 WebArena 环境中获取执行轨迹（rollouts）。
- 人工筛选并构造涵盖 5 个类别的问题。
- 确保只有极少数轨迹能够回答对应的问题。
- 生成庞大的干扰轨迹库（haystack，包含 100–500 条无法回答该问题的无关轨迹）。
- 图片来源：https://arxiv.org/pdf/2605.12493

## Slide 85: LongMemEval-v2 实验结果
- 在该基准上，基于文件系统的记忆（Filesystem memory）优于基于检索的记忆（retrieval），不过其中也存在更强模型带来的优势。
  - **基于检索的记忆**：使用 Qwen3.5 9B
  - **基于文件系统的记忆**：使用 GPT-5.4-mini
- 图片来源：https://arxiv.org/pdf/2605.12493

## Slide 86: LongMemEval-v2 特性评估
- 🟨 **真实性（Realistic）**：引入智能体执行轨迹对智能体而言更加真实，但本质上仍在针对过往观察结果做多项选择题。
- ✅ **长上下文（Long-Context）**：轨迹总长度达到数亿（hundreds of millions）tokens。
- ✅ **高挑战性（Challenging）**：在巨大的干扰轨迹库（haystack）中只有极少数轨迹包含答案。
- ✅ **可验证性（Verifiable）**：多项选择题具备标准答案（ground truth）。
- **演进方向**：我们能否直接测试智能体解决真实且多样化问题的能力，而不是做选择题？ ➡

## Slide 87: MemoryArena [He et al., 2026]
- **MemoryArena** [He et al., 2026]
> [原幻灯片本页主要为图示/图片]

## Slide 88-90: MemoryArena 详情 [He et al., 2026]
> [原幻灯片第 88-90 页主要为逐步展开的图示/图片]

- 图片来源：https://arxiv.org/pdf/2602.16313

## Slide 91: MemoryArena 实验结果 [He et al., 2026]
- 在该基准上，记忆控制器（Memory controllers）反而是表现**最弱（weakest）**的方法。仍有巨大的提升空间！
- 由于这是一项真实且复杂的任务，失败不能完全归因于记忆模块本身。
- 图片来源：https://arxiv.org/pdf/2602.16313

## Slide 92: MemoryArena 特性评估
- ✅ **真实性（Realistic）**：四个互不相同且贴近真实的评估环境。
- ✅ **长上下文（Long-Context）**：轨迹包含数十万（hundreds of thousands）tokens。
- ✅ **高挑战性（Challenging）**：需要解决包含大量递进约束条件的真实任务。
- ✅ **可验证性（Verifiable）**：解的约束条件是可程序化验证的。

## Slide 93: 评估部分回顾（Recap）
> [原幻灯片本页主要为图示/图片]

## Slide 94: 评估部分回顾与总结（Recap）
- 好的智能体记忆评估应当具备：**真实性（realistic）**、**长上下文（long-context）**、**高挑战性（challenging）**和**可验证性（verifiable）**。
- 上述基准都是当前热门且相当优秀的代表案例！
- 图片来源：https://arxiv.org/pdf/2605.12493

## Slide 95: 第五部分 — 挑战与开放问题
- **主题**：Challenges and Open Problems
- **进度导航**：动机（Motivation） | 记忆类型（Memory Types） | 架构（Architectures） | 评估（Evaluation） | **挑战（Challenges）**

## Slide 96: 挑战与开放问题概览
- **选择记住什么与遗忘什么（Choosing what to remember and to forget）**：记忆创建之时，它在未来的相关性往往是未知的。
- **信任、隐私与用户控制（Trust, Privacy, and User Control）**：记忆是攻击智能体的一个攻击面（attack vector）；同时，用户记忆也涉及重要的隐私问题。
- **正确使用记忆（Using Memory Correctly）**：由于误用记忆而导致的过度个性化（over-personalization）案例屡见不鲜。

## Slide 97: 选择记住什么与遗忘什么
- 在记忆被创建时，它未来的相关性是未知的。
- 保留所有记忆会显著增加检索、上下文窗口占用以及维护成本。
- 遗忘记忆则可能删掉有用的证据或尚未解决的承诺（unresolved commitments）。
- **核心困惑**：这到底是一条值得记住的记忆，还是只是一句玩笑（Memory or joke???）？应该记住其中的哪一个维度？
- 引用：[Ma et al., 2026]

## Slide 98: 信任、隐私与用户控制：程序记忆投毒 [Chen et al., 2024]
- 攻击者有可能诱发模型基于被投毒的程序记忆（poisoned procedural memories）采取危险行为。
- 图片来源：https://arxiv.org/pdf/2407.12784

## Slide 99: 信任、隐私与用户控制：隐私泄露风险 [Shao et al., 2025]
- 智能体在与外部世界交互时，往往并未完全理解用户希望保密的内容边界。
- 携带记忆进行交互时，可能会无意中泄露用户的个人隐私细节。
- 图片来源：https://arxiv.org/pdf/2409.00138

## Slide 100: 正确使用记忆 [Hu et al., 2026]
- 大语言模型有时会“过度积极（over-eager）”地使用上下文中出现的记忆内容。
- 这一问题可以通过更好的检索机制，或训练 LLM 学会忽略不重要的上下文来缓解，但两条路径目前都尚未完全解决。
- 此外，不同用户对个性化的接受和喜爱程度也各不相同。
- 图片来源：https://arxiv.org/pdf/2601.13722v2#page=33

## Slide 101: 总结
- **主题**：Summary
- **进度导航**：动机（Motivation） | 记忆类型（Memory Types） | 架构（Architectures） | 评估（Evaluation） | 挑战（Challenges）

## Slide 102: 课程总结（Summary）
- 引入智能体记忆的动机（Motivating Agent Memory）
- 智能体记忆的类型（Types of Agent Memory）
- 智能体记忆架构（Agent Memory Architectures）
- 评估智能体记忆（Evaluating Agent Memory）
- 挑战与开放问题（Challenges and Open Problems）

## Slide 103: 下节预告
- 周一见，届时我们将探讨**多智能体系统（Multi-Agent Systems）**！（See you Monday for Multi-Agent Systems!）
