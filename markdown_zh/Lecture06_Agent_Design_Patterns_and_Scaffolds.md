# 第 06 讲：智能体设计模式与脚手架（Agent Design Patterns & Scaffolds）

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次标识** | `Lecture06_Agent_Design_Patterns_and_Scaffolds` |
| **课程标题** | Agent Design Patterns & Scaffolds |
| **上课日期** | 2026 年 10 月 12 日（Mon Oct 12, 2026） |
| **授课教师** | Diyi Yang, Michael Ryan, John Yang |
| **官方课件** | [lecture06.pdf](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) |
| **课程视频** | [YouTube 视频回放](https://youtu.be/JC_pLC5EX_w) |
| **总页数** | 86 页 |

## 本讲核心概览

- **工作流（Workflows）与智能体（Agents）的本质区别**：控制流（Control Flow）究竟掌握在程序代码还是大语言模型（LLM）手中；实际生产系统通常是两者的组合。
- **五种核心工作流设计模式**：提示链（Prompt Chaining）、路由（Routing）、并行化（Parallelization）、编排器-工作者（Orchestrator-Workers）与评估器-优化器（Evaluator-Optimizer），并结合 STORM 与 Archon 说明复合架构的组合与搜索。
- **智能体推理与行动模式（Reasoning & Acting）**：梳理 ReAct、Reflexion、CRITIC、CodeAct、ReWOO 与 LLMCompiler 等经典方法的核心洞察及其在当代推理模型与工具调用中的演进。
- **上下文工程与上下文管理模式（Context Management）**：围绕“聚焦上下文”与“保持连续性（含保留 KV Cache）”两大原则，剖析持久化事件日志（Persistent Event Log）、记忆卸载（Memory Offloading）、压缩（Compaction）、观测掩码（Observation Masking）与上下文隔离/渐进式披露（Context Isolation / Progressive Disclosure）。
- **生产级极简智能体框架案例研究（Case Study: Pi）**：分析极简 Harness（Pi）在工具集极简化、树状上下文与 ReAct 循环、上下文管理以及无内置安全护栏等方面的权衡取舍。

---

## Slide 1: 课程标题页

**CS329Z: Engineering AI Agents**  
**Agent Design Patterns and Scaffolds（智能体设计模式与脚手架）**  
授课团队：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程公告（Announcements）

- **Google 算力额度（Google credit）** 申请需尽快提交！如果今天还没有提交，请务必今天完成，详情见 Ed 论坛。
- **请严格注意 ICLR 提交格式**。我们在项目开题（proposal）阶段会相对宽松，但在中期报告（midpoint）和最终报告（final reports）阶段将严格执行格式要求。
- **第一次作业（Homework 1）** 截止日期为 10 月 30 日（周五）。
- **中期演示（Midpoint demo）** 截止日期为 11 月 4 日，**中期报告（report）** 截止日期为 11 月 6 日。

---

## Slide 3: 设计模式引入

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Refactoring.Guru - Singleton Design Pattern](https://refactoring.guru/design-patterns/singleton)

---

## Slide 4: 设计模式的本质

> “模式只是半成品——这意味着你总是需要自己动手完成它们，并将其适配到你自己的环境中。”  
> —— Martin Fowler（《企业应用架构模式》作者）

---

## Slide 5: 从模式到定制化实现

构建智能体系统时，你必须做出许多设计决策。今天我们将介绍常见的设计模式；而在实际工程实践中，你需要根据具体场景定制自己的解决方案。

---

## Slide 6: 学习目标（Learning Objectives）

- 定义工作流（Workflows）与智能体（Agents）的常见设计模式。
- 对比与分析面向智能体的不同上下文管理（Context Management）设计模式。
- 剖析生产级智能体运行框架（Agent Harness，例如 Pi）中所体现的设计决策。

---

## Slide 7: 本讲提纲（Lecture Overview）

1. **回顾：工作流 vs. 智能体**（5 分钟）
2. **工作流设计模式（Workflow Design Patterns）**（15 分钟）
3. **智能体设计模式：推理与行动（Reasoning/Acting）**（20 分钟）
4. **智能体设计模式：上下文（Context）**（20 分钟）
5. **案例研究：Pi**（10 分钟）

---

## Slide 8: 第一部分——回顾：工作流与智能体

**主线导航**：**Workflows vs Agents** | Workflow Designs | Reasoning Designs | Context Designs | Case Study

---

## Slide 9: 控制流位于何处？（Where does the control flow lie?）

| 系统形态 | 控制流归属 | 典型示例 |
| --- | --- | --- |
| **模型（Model）** | 更大系统中的一小部分 | GPT-6 Sol、Claude Fable 5.1 |
| **工作流或复合 AI 系统（Workflow or Compound AI System）** | 逻辑与编排位于**程序代码（Program）**中 | 邮件分类器（Email Categorizer）、新闻摘要器（News feed summarizer） |
| **智能体（Agent）** | **控制流是 AI 模型的职责** | 客服智能体（Customer Service Agent）、编程智能体（Coding Agent） |

---

## Slide 10: 控制流归属带来的权衡

- **工作流（Workflows）** 比智能体更具**可预测性（predictable）**，因为控制流掌握在程序逻辑中。
- **智能体（Agents）** 比工作流更具**适应性与灵活性（adaptable/flexible）**，因为控制流掌握在 LLM 的决策中。

> [原幻灯片本页包含架构对比示意图]

- 图片来源：[LangChain - How to Think About Agent Frameworks](https://www.langchain.com/blog/how-to-think-about-agent-frameworks)

---

## Slide 11: 工作流 vs. 智能体（示例）

> [原幻灯片本页主要为图示/图片]

---

## Slide 12: 工作流 vs. 智能体对比总览

| 对比维度 | 工作流（Workflows） | 智能体（Agents） |
| --- | --- | --- |
| **控制流（Control Flow）** | 代码（Code） | 大语言模型（LLM） |
| **适应方式（Adaptation）** | 固定（预先编程）的分支、路由与循环 | 基于观测结果（observations）动态选择下一步行动 |
| **最适用场景（Best Fit）** | 具有清晰、可重复结构的任务 | 需要探索与灵活决策的任务 |
| **应用示例（Example）** | 分类客服工单 -> 检索策略 -> 起草自动回复 | 使用工具调查并解决客服工单中的问题 |

> 注：真实系统通常会将工作流与智能体结合使用（Real systems often combine workflows and agents）。

---

## Slide 13: 第二部分——工作流设计模式

**主线导航**：Workflows vs Agents | **Workflow Designs** | Reasoning Designs | Context Designs | Case Study

---

## Slide 14: Anthropic 工作流分类体系（Anthropic Workflow Taxonomy）

> [原幻灯片本页主要为图示/图片]

- 参考链接：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 15: 五种核心工作流设计模式

- **提示链（Prompt Chaining）**：将问题分解为更小的连续步骤。
- **路由（Routing）**：将任务分发给最合适的 LLM。
- **并行化（Parallelization）**：将工作拆分到多个并行线程中执行。
- **编排器-工作者（Orchestrator-Workers）**：动态识别子任务并分派给工作者（workers）完成。
- **评估器-优化器（Evaluator-Optimizer）**：生成输出，对其提出批评或反馈，并在循环中不断迭代优化。

---

## Slide 16: 提示链（Prompt Chaining）

- 将一个较大的任务分解为一系列顺序执行的小步骤。
- 以**延迟（latency）换取更高的准确率（accuracy）**。
- 适用于任务较复杂、且能通过分步拆解显著受益的场景。

> [原幻灯片本页包含流程图示]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 17: 路由（Routing）

- 对输入进行分类，并将其路由到合适的 LLM（可针对不同情况切换不同的模型或提示词）。
- 当复杂任务包含多个可采用不同方式处理的类别时尤为有效。
- 也可用于**节省成本与时间**（例如用更轻量、廉价的模型处理简单请求）。

> [原幻灯片本页包含流程图示]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 18: 并行化（Parallelization）

- **分段并行（Sectioning）**：将相互独立的子任务拆分开并行执行（例如在主流程处理某条查询的同时，并行判定该查询是否安全）。
- **投票集成（Voting）**：一种推理时扩展（Inference-time scaling）方法，对同一输入多次并行处理，最后由聚合器（aggregator）汇总得出最终结论。
- 使每次模型调用都能专注于单一维度的问题。

> [原幻灯片本页包含流程图示]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 19: 编排器-工作者（Orchestrator-Workers）

- 由一个编排器 LLM 动态拆解任务，并将子任务委派给多个工作者（worker）LLM。
- 当预先难以预测所需子任务的性质和数量时非常有效。
- 与并行化模式相似，但核心区别在于此处的**子任务是动态生成的**。

> [原幻灯片本页包含流程图示]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 20: 评估器-优化器（Evaluator-Optimizer）

- 一个 LLM 负责生成响应，另一个 LLM 负责在循环中提供评估与反馈。
- 两个必要前提条件：
  1. 存在**清晰、可明确表述的反馈标准**；
  2. LLM 具备提供此类有效反馈的能力。
- 同样重要的是，生成器（generator）必须能够根据反馈不断改进输出。

> [原幻灯片本页包含流程图示]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 21: 工作流模式的组合（Composition of Workflow Patterns）

真实世界中的系统往往是这些基础模式的组合（compositions）。

> [原幻灯片本页主要为图示/图片]

---

## Slide 22: 案例：STORM

> [原幻灯片本页主要为图示/图片]

- 图片来源：[stanford-oval/storm (NAACL 2024 代码库)](https://github.com/stanford-oval/storm/tree/NAACL-2024-code-backup)

---

## Slide 23: 案例：STORM 架构流程

> [原幻灯片本页主要为图示/图片]

- 图片来源：[STORM 论文 (arXiv:2402.14207)](https://arxiv.org/pdf/2402.14207)

---

## Slide 24: 案例：STORM 中的工作流模式映射

原图在 STORM 流水线的不同阶段标注了对应的工作流设计模式：
- **提示链（Prompt Chaining）**
- **并行化（Parallelization）**
- **编排器-工作者（Orchestrator-Workers）***（\*注：在 STORM 的这一具体实例中，该环节接近于并行化模式）
- **近似“评估器-优化器”（Approximately “Evaluator-Optimizer”）**

- 图片来源：[STORM 论文 (arXiv:2402.14207)](https://arxiv.org/pdf/2402.14207)

---

## Slide 25: 案例：STORM 补充展示

> [原幻灯片本页主要为图示/图片]

- 图片来源：[STORM 论文 (arXiv:2402.14207)](https://arxiv.org/pdf/2402.14207)

---

## Slide 26: Archon：面向推理时技术的架构搜索框架

**Archon: An Architecture Search Framework for Inference-Time Techniques**

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 27: Archon 实验对比结果（输出表）

> [原幻灯片本页主要为实验结果表格图片，展示不同推理时架构组合的输出评估]

- 表格来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 28: Archon 搜索空间与组件示意

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 29: Archon 搜索结果架构示例

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 30: 工作流设计模式小结（Recap）

- 相较于智能体，工作流（Workflows）更易于复现与调试。
- 我们介绍了五种常见工作流模式：**提示链（Prompt Chaining）**、**路由（Routing）**、**并行化（Parallelization）**、**编排器-工作者（Orchestrator-Workers）** 与 **评估器-优化器（Evaluator-Optimizer）**。
- 在实践中，真实的工作流往往是由这些独立组件组合而成的更大型系统。

- 图片来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 31: 第三部分——智能体设计模式：推理与行动

**主线导航**：Workflows vs Agents | Workflow Designs | **Reasoning Designs** | Context Designs | Case Study

---

## Slide 32: 智能体（Agents）的推理与交互设计

除了工具（tools）本身之外，我们还需要设计 LLM **如何**进行推理并与环境交互。

> [原幻灯片本页包含智能体-环境交互循环示意图]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 33: ReAct (2023)

- **核心洞察（Key Insight）**：在采取行动之前先进行推理（reason before taking actions）。

---

## Slide 34: ReAct：推理 + 行动（Reason + Act）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[ReAct 论文 (arXiv:2210.03629)](https://arxiv.org/pdf/2210.03629)

---

## Slide 35: ReAct：针对智能体的微调（Finetuning for Agents）

- 有趣的是，原始论文发现需要通过**微调（fine-tune）**才能获得最佳性能。
- 如今，在后训练（post-training）阶段对模型进行微调以使其具备智能体能力，已成为业界普遍实践。

> [原幻灯片本页包含相关实验图表]

- 图片来源：[ReAct 论文 (arXiv:2210.03629)](https://arxiv.org/pdf/2210.03629)

---

## Slide 36: ReAct：推理的重要性

- 在执行动作前进行推理非常有用。
- 在发出动作（action）之前先输出思考过程（thoughts），至今仍然非常普遍。

> [原幻灯片本页包含消融/对比实验表格]

- 表格来源：[ReAct 论文 (arXiv:2210.03629)](https://arxiv.org/pdf/2210.03629)

---

## Slide 37: Reflexion (2023)

- **核心洞察（Key Insight）**：自我反思是有用的（self-reflection is useful）。

---

## Slide 38: Reflexion：算法框架

- **核心洞察**：将评估与反思结果转化为执行者（actor）LLM 的“记忆（Memory）”（即上下文）。

> [原幻灯片本页包含 Reflexion 算法架构图]

- 图片来源：[Reflexion 论文 (arXiv:2303.11366)](https://arxiv.org/pdf/2303.11366)

---

## Slide 39: Reflexion：轨迹示例（Example Trajectories）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Reflexion 论文 (arXiv:2303.11366)](https://arxiv.org/pdf/2303.11366)

---

## Slide 40: Reflexion：跨轮次迭代提升

- **Reflexion 会随着尝试轮次（trials）的增加而提升准确率**。
- 真正起作用的是 **LLM 的反思（reflection）**，而不仅仅是过去的历史轨迹本身。

> [原幻灯片本页包含准确率随试次变化的曲线图]

- 图片来源：[Reflexion 论文 (arXiv:2303.11366)](https://arxiv.org/pdf/2303.11366)

---

## Slide 41: 自我反思的局限性（Limitations of Self-Reflection）

- 当直接要求 LLM 评估其自身的响应时（无外部反馈），往往会导致性能下降。
- **Reflexion** 通过引入**外部环境反馈（external environment feedback）**绕开了这一问题。
- 这一发现早于推理模型（reasoning models）的出现；如今的推理模型在推理过程中已经展现出了令人印象深刻的自我纠错（self-correct）能力。
- 如今，自我反思通常会直接内建在 LLM 的推理过程中，而不再需要显式地从外部强制触发。

> [原幻灯片本页包含相关论文实验对比表]

- 表格来源：[arXiv:2310.01798](https://arxiv.org/pdf/2310.01798)

---

## Slide 42: CRITIC (2024)

- 为验证器（Verifier）接入**外部工具（External Tools）**非常有帮助！（即构建一个**智能体化的验证器 / agentic verifier**）。

> [原幻灯片本页包含 CRITIC 评估结果表]

- 表格来源：[CRITIC 论文 (arXiv:2310.01798)](https://arxiv.org/pdf/2310.01798)

---

## Slide 43: CodeAct (2024)

- **核心洞察（Key Insight）**：代码是表达智能体行动的正确形态（code is the right form factor for actions）。

---

## Slide 44: JSON 行动格式示例（JSON Actions）

- **任务指令**：确定购买智能手机型号“CodeAct1”最具性价比的国家。备选国家包括美国（USA）、日本（Japan）、德国（Germany）和印度（India）。

> [原幻灯片本页包含基于 JSON 格式进行多轮工具调用的交互对比图示]

- 图片来源：[CodeAct 论文 (arXiv:2402.01030)](https://arxiv.org/pdf/2402.01030)

---

## Slide 45: 代码行动格式示例（Code Actions）

- **任务指令**：确定购买智能手机型号“CodeAct 1”最具性价比的国家。备选国家包括美国（USA）、日本（Japan）、德国（Germany）和印度（India）。
- 示例结果片段：`Japan 904.0`（通过代码循环/调用查询各国家价格并直接计算比较 `"CodeAct 1", country`）。

> [原幻灯片本页包含基于 Python 代码作为行动的紧凑执行图示]

- 图片来源：[CodeAct 论文 (arXiv:2402.01030)](https://arxiv.org/pdf/2402.01030)

---

## Slide 46: CodeAct：更高准确率与更高效率

**以代码作为行动（Code as Action）** 不仅具有更高的任务成功率，而且能用**更少的交互轮次（fewer turns）**完成任务。

> [原幻灯片本页包含成功率与平均轮次对比图表]

- 图片来源：[CodeAct 论文 (arXiv:2402.01030)](https://arxiv.org/pdf/2402.01030)

---

## Slide 47: 先规划后执行（Planning then executing）

- **核心洞察（Key Insight）**：规划（planning）能够把智能体的行动执行重新转化回工作流（workflows）。

---

## Slide 48: ReWOO：无观测推理（Reasoning WithOut Observation, 2023）

> [原幻灯片本页主要为 ReWOO 架构图示]

- 图片来源：[ReWOO 论文 (arXiv:2305.18323)](https://arxiv.org/pdf/2305.18323)

---

## Slide 49: ReWOO：以更少 Token 实现更高准确率

**先规划、后执行（Planning, then executing）** 能够以**更少的 Token 消耗**取得更高的准确率。

> [原幻灯片本页包含 ReWOO 性能与 Token 效率对比图表]

- 图片来源：[ReWOO 论文 (arXiv:2305.18323)](https://arxiv.org/pdf/2305.18323)

---

## Slide 50: LLMCompiler (2024)

**与 ReWOO 的主要区别**：
- **并行执行（Parallel Execution）**
- **动态重规划（Dynamic Replanning）**

> [原幻灯片本页包含 LLMCompiler 架构示意图]

- 图片来源：[LLMCompiler 论文 (arXiv:2312.04511)](https://arxiv.org/pdf/2312.04511)

---

## Slide 51: LLMCompiler 工作流程

> [原幻灯片本页主要为图示/图片]

- 图片来源：[LLMCompiler 论文 (arXiv:2312.04511)](https://arxiv.org/pdf/2312.04511)

---

## Slide 52: LLMCompiler 性能与延迟表现

> [原幻灯片本页主要为图示/图片]

- 图片来源：[LLMCompiler 论文 (arXiv:2312.04511)](https://arxiv.org/pdf/2312.04511)

---

## Slide 53: 过渡回顾页（Recap）

> [原幻灯片本页主要为图示/图片]

---

## Slide 54: 推理与行动设计模式小结（Recap）

- **ReAct**：在行动之前先进行推理是有益的。
- **Reflexion**：如今，自我反思已内化融进模型的推理过程之中。
- **CodeAct**：代码是表达智能体行动的良好形态。
- **ReWOO / LLMCompiler**：编译工作流的思路在今天主要通过**并行工具调用（parallel tool calls）**来实现；但规划（planning）本身依然十分重要。
- 有时，工作流仍然会被用于“**子智能体（sub-agent）**”之间的编排。

- 图片来源：[Archon 论文 (arXiv:2409.15254)](https://arxiv.org/pdf/2409.15254)

---

## Slide 55: 第四部分——智能体设计模式：上下文管理

**主线导航**：Workflows vs Agents | Workflow Designs | Reasoning Designs | **Context Designs** | Case Study

---

## Slide 56: 智能体与上下文管理器（Agents: Context）

核心组件：**Context Manager（上下文管理器）**

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 57: 上下文工程（Context Engineering）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[Anthropic - Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

---

## Slide 58: 大海捞针测试（Needle in a Haystack）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[gkamradt/needle-in-a-haystack](https://github.com/gkamradt/needle-in-a-haystack)

---

## Slide 59: 上下文工程核心原则（Context Engineering: Principles）

| 原则 | 具体含义 |
| --- | --- |
| **聚焦上下文（Focus the Context）** | • 仅在上下文窗口中保留当前手头任务所需的信息。<br>• 无需把全部历史记录都塞进上下文中。<br>• 过多的冗余信息会造成**上下文膨胀（context-bloat）**。 |
| **保持连续性（Preserve Continuity）** | • 合理操控上下文，以保留核心需求、目标、约束条件与当前进展等。<br>• 在工程实践中，这也意味着要尽可能**保留 KV Cache（前缀缓存）**。 |

> [原幻灯片本页包含上下文检索热力示意图]

- 图片来源：[gkamradt/needle-in-a-haystack](https://github.com/gkamradt/needle-in-a-haystack)

---

## Slide 60: 上下文管理模式（Context Management Patterns）

> [原幻灯片本页主要为图示/图片]

---

## Slide 61: 上下文管理模式概览（Context Patterns Overview）

- **持久化事件日志（Persistent Event Log）**：从系统事件流中重建 LLM 上下文。
- **记忆卸载（Memory Offloading）**：将知识存储到外部记忆中，从而支持对当前上下文进行剪枝。
- **压缩（Compaction）**：将先前的上下文总结浓缩为一段紧凑的描述。
- **观测掩码（Observation Masking）**：隐藏或截断早期工具调用产生的冗长输出。
- **上下文隔离（Context Isolation）**：使用子智能体（subagents）处理特定任务，主上下文中仅保留当前任务真正需要的内容。

---

## Slide 62: 持久化事件日志：OpenHands

> [原幻灯片本页主要为图示/图片]

- 图片来源：[OpenHands 论文 (arXiv:2407.16741v3)](https://arxiv.org/pdf/2407.16741v3)

---

## Slide 63: 持久化事件日志：OpenHands 机制

- 所有发生过的事情都会被**原原本本地保留下来**，即使送入 LLM 的输入视图需要调整也不例外。事件日志历史可以是**不可变的（immutable，仅追加 append-only）**。
- 每次调用 LLM 时，输入都会从事件日志中**重新构建（reconstructed）**。
- 事件日志还支持挂载**钩子（hooks）**，方便外部观察者实时监控系统状态。

- 图片来源：[OpenHands SDK Architecture - Events](https://docs.openhands.dev/sdk/arch/events)

---

## Slide 64: 记忆卸载：MemGPT

将信息存储到外部记忆（memory）或文件中，可以腾出上下文空间以进行剪枝（prune）。

> [原幻灯片本页包含 MemGPT 分层记忆示意图]

- 图片来源：[MemGPT 论文 (arXiv:2310.08560)](https://arxiv.org/pdf/2310.08560)

---

## Slide 65: 压缩（Compaction）

- 让 LLM 对先前的**推理（reasoning）、行动（action）和观测（observation）**实例进行摘要总结。
- 将冗长的历史压缩成更少的 Token。
- 让“压缩”这一过程本身也成为**智能体化的（agentic）**往往会非常有帮助。

---

## Slide 66: 观测掩码（Observation Masking）原理

> [原幻灯片本页主要为图示/图片]

- 图片来源：[arXiv:2508.21433v3](https://arxiv.org/pdf/2508.21433v3)

---

## Slide 67: 观测掩码（Observation Masking）机制

- 不同于让 LLM 将历史上下文压缩成摘要，你可以直接把较早的**观测输出（observations）截断或隐藏**。
- 对于**编程智能体（coding agents）**而言尤其有用，因为代码工具返回的观测结果往往非常冗长。

- 图片来源：[arXiv:2508.21433v3](https://arxiv.org/pdf/2508.21433v3)

---

## Slide 68: 观测掩码（Observation Masking）实验效果

> [原幻灯片本页主要为图示/图片]

- 图片来源：[arXiv:2508.21433v3](https://arxiv.org/pdf/2508.21433v3)

---

## Slide 69: 上下文隔离（Context Isolation）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[LangChain - Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents)

---

## Slide 70: 上下文隔离：渐进式披露（Progressive Disclosure）

你不需要在初始提示词（initial prompt）中塞入全部工具和上下文；你可以在后续需要时再按需披露（例如通过 **skill 文件**）。

> [原幻灯片本页包含 Agent Skills 渐进式披露示意图]

- 图片来源：[Anthropic - Equipping Agents for the Real World with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

---

## Slide 71: 上下文管理策略的兼容性

> **注意（NOTE）**：上述所有策略都是**相互兼容的**。你可以先将知识卸载到外部记忆中，再对上下文进行压缩；也可以同时使用事件日志来构建上下文，并对历史观测结果进行截断。真实世界中的系统往往是其中多种甚至全部策略的组合。

---

## Slide 72: 过渡回顾页（Recap）

> [原幻灯片本页主要为图示/图片]

---

## Slide 73: 上下文管理分类体系（Context Management Taxonomy）

> [原幻灯片本页主要为图示/图片]

- 图片来源：[LangChain - Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents)

---

## Slide 74: 上下文管理分类体系与后续课程预告

- **本周三（This Wednesday）**：深入讲解记忆（Memory）相关分支。
- **下周一（Next Monday）**：深入讲解其余上下文管理分支（如工具/检索/上下文工程进阶）。

> [原幻灯片本页包含标注了本周三与下周一讲授范围的分类树示意图]

- 图片来源：[LangChain - Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents)

---

## Slide 75: 上下文管理设计模式小结（Recap）

- **事件日志（Event Logs）**、**记忆（Memory）**、**压缩（Compaction）**、**观测掩码（Observation Masking）** 与 **上下文隔离（Context Isolation）** 构成了上下文管理的几项核心设计模式。
- 真实系统会将这些模式组合在一起，共同管理上下文。
- 上下文工程由两大核心原则驱动：**保持上下文聚焦（keep the context focused）** 与 **保持连续性（preserve continuity）**。

- 图片来源：[Anthropic - Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

---

## Slide 76: 第五部分——案例研究：Pi

**主线导航**：Workflows vs Agents | Workflow Designs | Reasoning Designs | Context Designs | **Case Study**

---

## Slide 77: Pi 极简智能体脚手架（Pi Minimalist Agent Harness）

> [原幻灯片本页主要为图示/图片]

---

## Slide 78: Pi 的设计哲学（Pi Design Philosophy）

> “Pi 是一个极简的智能体脚手架（minimal agent harness）。让 Pi 去适应你的工作流，而不是反过来让你去适应它。”

Pi 是一个极其基础的 Harness，社区开发者在它之上构建了大量扩展（extensions），以补齐其他主流 Harness 所具备的各种功能。

**Pi 刻意缺失的功能（Things Pi is lacking）**：
- 没有子智能体（No Sub-Agents）
- 没有权限检查（No Permission Checks）
- 没有规划模式（No Plan Mode）
- 没有智能体待办清单（No agent to-do lists）
- 没有后台 bash 执行（No bash in the background）

---

## Slide 79: Pi 的工具集（Pi Tools）

- 默认仅启用四个工具：**`read`**、**`bash`**、**`edit`** 和 **`write`**。
- **极简工具膨胀（Minimal tool bloat）**。
- 其他所有工具本质上都是 `bash` 的子集。

> [原幻灯片本页包含 Pi 默认工具列表图示]

- 图片来源：[Pi Docs - CLI Tools](https://pi.dev/docs/latest/cli#tools)

---

## Slide 80: Pi 的智能体循环（Pi Agent Loop）

- Pi 采用 **ReAct 风格**的循环：在通过 **JSON 工具调用（JSON tool calls）** 执行行动前先进行推理。
- 上下文以**树状结构（tree）**构建，你可以随时回溯到先前的某个分支，继续沿着另一条对话线索推进。

---

## Slide 81: Pi 的上下文管理（Pi Context Management）

1. **事件日志到 LLM 输入的转换（Event Log to LLM Input Conversion）**
2. **通过 Skill 文件实现的渐进式披露（Progressive Disclosure through Skill Files）**
3. **上下文压缩（Compaction）**

- 图片来源：[Pi Docs - Compaction](https://pi.dev/docs/latest/compaction)

---

## Slide 82: Pi 的安全性（Pi Safety）

Pi 以当前进程的同等权限运行，且**没有任何弹窗请求用户授权**；因此应将其视为**始终处于无任何保护措施的自动模式（auto-mode）**下运行。

---

## Slide 83: Pi 案例研究小结（Recap）

- Pi 被设计为一个**极简主义的脚手架（minimalist harness）**。
- 社区围绕它构建了丰富的扩展生态。
- 默认工具仅为 `bash`、`read`、`write` 和 `edit`。
- Pi 是一个 ReAct 风格的智能体。
- 其上下文通过**事件日志、渐进式披露与压缩**来管理。
- Pi 没有内置任何安全护栏（safeguards）。

---

## Slide 84: 全讲总结导航（Summary）

**主线导航**：Workflows vs Agents | Workflow Designs | Reasoning Designs | Context Designs | Case Study

---

## Slide 85: 全讲总结（Summary）

- **回顾**：工作流（Workflows）vs. 智能体（Agents）
- **工作流设计模式（Workflow Design Patterns）**
- **智能体设计模式**：推理与行动（Reasoning/Acting）
- **智能体设计模式**：上下文管理（Context）
- **案例研究**：Pi

---

## Slide 86: 下节课预告

记得周三来上课，届时我们将深入讨论 **记忆（Memory）**！
