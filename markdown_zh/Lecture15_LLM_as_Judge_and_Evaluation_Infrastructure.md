# 第 15 讲：作为评判者的大语言模型与评测基础设施（LLM-as-Judge & Evaluation Infrastructure）

## 课程元信息

| 项目 | 内容 |
| :--- | :--- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 15 (`Lecture15_LLM_as_Judge_and_Evaluation_Infrastructure`) |
| **讲题** | LLM-as-Judge & Evaluation Infrastructure |
| **授课日期** | 2026 年 11 月 11 日（Wed Nov 11, 2026） |
| **授课教师/讲者** | Diyi Yang, Michael Ryan, John Yang |
| **官方课件 PDF** | https://web.stanford.edu/class/cs329z/slides/lecture15.pdf |
| **课程视频链接** | https://youtu.be/J61-q-mk9y0 |
| **幻灯片总页数** | 88 页 |

### 本讲核心概览

- **研究动机与验证难题**：传统基于代码和单元测试的确定性验证难以覆盖开放式智能体（Agent）任务中的多种合理答案、执行过程、质量差异及部分得分；同时，校准不当的评分器（Grader）会引入假阳性或假阴性，且智能体执行具有非确定性。
- **三类评分器（Grader Types）**：系统对比了基于代码的评分器（Code-Based Graders）、人类评分器（Human Graders）以及基于语言模型的评判者（LM-as-a-Judge Graders）在成本、速度、可靠性、灵活性、规模化与细微差别捕捉上的权衡，以及如何面向最终环境状态或执行轨迹（Trajectory）进行组合聚合。
- **LM-as-a-Judge 的三阶段演进**：
  1. **Phase 1（NLP 指标替代）**：G-Eval、GPTScore 等工作探索用 LLM 替代传统文本重叠指标；
  2. **Phase 2（人类偏好对齐）**：从早期摘要与指令微调的奖励模型（RLHF / InstructGPT），到 MT-Bench + Chatbot Arena 验证 GPT-4 与人类偏好的一致性，再到开源可定制的 Prometheus；
  3. **Phase 3（智能体行动与环境评估）**：WebVoyager、Autonomous Evaluation of Digital Agents 与 Agent-as-a-Judge 将评估对象从静态文本拓展到截图轨迹与工作区交互验证。
- **偏差缓解与评判验证**：针对位置偏差（Position Bias）、长度偏差（Length Bias）及自我增强偏差（Self-enhancement Bias），介绍位置交换检测（Wang et al.）、长度受控回归去偏（Length-Controlled AlpacaEval）以及基于少量人类标注自动构建与校准评估指标的 AutoMetrics。
- **应对非确定性（Nondeterminism）**：区分 `pass@k`（至少一次成功的概率，适用于可重试且可自动筛选的场景）与 `pass^k`（连续 $k$ 次均成功的稳定性，适用于每次尝试都会直接作用于真实用户或外部世界的场景），并强调报告试验次数 $n$ 与 $k$ 的重要性。

---

## Slide 1: 课程封面——LLM-as-Judge 与评测基础设施

**CS 329Z: Engineering AI Agents**  
**LLM-as-Judge & Evaluation Infrastructure**  
讲者：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程路线图（Roadmap）

**LLM-as-Judge & Evaluation Infrastructure**

- **动机（Motivation）** `[7 min]`
- **评分器类型（Grader Types）** `[13 min]`
- **作为评判者的语言模型（LM-as-a-Judge）** `[35 min]`
- **偏差与评判验证（Biases + Validate Judgment）** `[20 min]`
- **处理非确定性（Handle Nondeterminism）** `[5 min]`

> **tl;dr**：上一讲我们讨论了关于智能体基准测试（Agent Benchmarks）的高层概念与最佳实践。本讲我们将聚焦于「验证（Verification）」的技术细节：通用方法、内部机制，以及如何确保评测的可靠性与客观性。

---

## Slide 3: 动机（Motivation）

> [原幻灯片本页主要为图示/图片]

---

## Slide 4-5: 动机：回顾基准任务构建的三要素

回顾上一讲内容：基准测试（Benchmark）任务构建的 3 个核心组成部分。

> [原幻灯片本页主要为图示/图片]

---

## Slide 6: 动机：基于代码的确定性验证

有哪些不同类型的验证技术？一种常见方法是将预期行为编码为单元测试（Unit Tests）形式的确定性检查。

| 任务类型 | 代表基准 | 验证规则 | 验证方式 |
| :--- | :--- | :--- | :--- |
| 查找事实（Find a Fact） | BrowseComp | `answer == gold` | 通过代码检查（Check w/ code） |
| 修复缺陷（Fix a Bug） | SWE-bench | `pytest all pass` | 通过代码检查（Check w/ code） |
| 下达订单（Place an Order） | Tau-bench | `order in orders.db?` | 通过代码检查（Check w/ code） |

但仅靠代码检查就足够了吗？

---

## Slide 7: 动机：许多智能体任务不存在单一确定解

任务谱系从「确定性、可编程检查（Deterministic, Code）」延伸至「抽象、需主观判断（Abstract, Judgment）」：

- **确定性 / 代码级**：查找事实（BrowseComp） → 修复缺陷（SWE-bench）
- **中间过渡 / 开放质量**：撰写论文（Write a Paper） → 更好的代码可读性（Better Code Readability）
- **抽象 / 高度主观**：制作一部优秀的电视剧（Make a great TV Show）

单元测试（Unit tests）可能无法覆盖以下维度：

- **2 个及以上有效答案**：超出单一参考答案（beyond reference）
- **过程评价**：超出最终结果本身（beyond the outcome）
- **质量优劣**：超出简单的对错判断（beyond correctness）
- **部分得分（Partial credit）**：超出二元的通过/失败（beyond pass/fail）

---

## Slide 8: 动机：评分器校准偏差带来的分数失真

校准不当的评分器（Grader）可能会人为压低或虚高基准测试分数。

| 真实情况 \ 评分器判定 | 判定正确（Correct） | 判定错误（Incorrect） |
| :--- | :--- | :--- |
| **实际正确（Correct）** | **真阳性（True Positive）** | **假阴性（False Negative）**：在 $\tau^2$-bench 上，Claude Opus 4.5 找到了一个更优的解决方案，但评分器未能将其纳入考量。[Anthropic Blog] |
| **实际错误（Incorrect）** | **假阳性（False Positive）**：在 SWE-bench 中，部分补丁通过了 F2P（Fail-to-Pass）测试，却未能通过未注册的 P2P（Pass-to-Pass）测试。[Wang 2025] | **真阴性（True Negative）** |

---

## Slide 9: 动机：智能体的非确定性与结果汇报

智能体具有非确定性（Non-deterministic）。在同一任务上多次尝试时，部分运行会失败而另一些会成功。我们该如何刻画这种方差？

假设你在某项任务上运行了 5 次智能体采样（Rollouts / Trials），得到结果：`❌ ✅ ❌ ❌ ✅`

你会如何汇报这一结果？

- **平均值（40%）**：传达单次尝试的期望成功率。
- **至少成功一次（Yes）**：表明智能体是否完全具备解决该任务的能力。
- **每次都成功（No）**：表明你是否能够稳定信赖该智能体。

---

## Slide 10: 动机：不同汇报指标所掩盖的信息

假设你将一项任务运行 5 次，得到结果：`❌ ✅ ❌ ❌ ✅`

你会如何汇报这一结果？

- **平均值（40%）**：传达单次尝试的期望成功率。
  - $\Rightarrow$ **掩盖了**：每次尝试究竟像抛硬币一样随机，还是任务总是呈现全通过/全失败？
- **至少成功一次（Yes）**：表明智能体是否具备解决该任务的能力。
  - $\Rightarrow$ **掩盖了**：运气成分与重试成本。如果你任意将重试次数扩展到 $k$ 次会怎样？
- **每次都成功（No）**：表明你是否能信赖该智能体。
  - $\Rightarrow$ **掩盖了**：接近成功的尝试（Near-misses）以及潜在的基础设施故障。随着 $k$ 增大，该指标会趋向于 $0\%$。

---

## Slide 11: 动机：本讲聚焦的四个核心问题

今天这一讲的每个部分都围绕一个核心目标展开——如何为基准测试或具体任务构建**可靠且公平的验证器（Verifiers）**，重点回答以下几个关键问题：

- **评分器类型（Grader Types）**：存在哪些类型的评分器？何时该使用哪一种？
- **LM-as-a-Judge**：何时需要使用 LM-as-a-Judge？该如何搭建？
- **偏差与验证判断（Biases + Validating Judgment）**：如何确保评判结果值得信赖？
- **处理非确定性（Handling Non-determinism）**：多次运行之间存在方差，我们应如何合理度量与解释？

---

## Slide 12: 评分器类型（Grader Types）

> [原幻灯片本页主要为图示/图片]

---

## Slide 13: 评分器类型：多维度对比与评估对象

根据任务特点，不同评分器在权衡成本的同时，对任务产物的分析有效性也各不相同。

| 评分器类型 | 成本（Cost） | 速度（Speed） | 可靠性（Reliable） | 灵活性（Flexibility） | 可扩展性（Scale） | 细微差别捕捉（Nuance） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Code（代码）** | 低（Cheap） | 快（Fast） | 是（Yes） | 低（Low） | 高（High） | 低（Low） |
| **Human（人类）** | 高（Expensive） | 慢（Slow） | 部分（Partly） | 高（High） | 低（Low） | 高（High） |
| **LM Judge（模型评判）** | 中等（Moderate） | 快（Fast） | 部分（Partly） | 高（High） | 高（High） | 高（High） |

上述每一类评分器都可以审视以下两个对象：

1. **最终环境状态（Final Environment State）**
2. **执行轨迹（Trajectory）**

---

## Slide 14: 基于代码的评分器（Code Based Graders）

将确定性检查编码为可执行脚本，直接作用于运行环境（env）或交互记录（transcript）。

**常见检查方式（Common Checks）**：

- 字符串 / 正则表达式匹配（String / regex match）
- 单元测试（Unit tests，如 F2P、P2P）
- 环境状态检查（Environment state checks）
- 静态分析（Static analysis）
- 工具调用检查（Tool-call checks，例如：是否调用了工具 X？）

---

## Slide 15: 基于代码的评分器：典型基准验证范围

不同任务的单元测试会针对智能体一次执行（Rollout）的不同组件进行检验。

| 验证侧重 | 代表基准 | 检查方式 |
| :--- | :--- | :--- |
| **检查代码库（Checks Codebase）** | **SWE-bench** | 检查代码仓库自带的 F2P（Fail-to-Pass）+ P2P（Pass-to-Pass）测试 |
| **检查代码库（Checks Codebase）** | **Terminal-Bench** | 检查在容器内运行的任务专属测试 |
| **检查环境（Checks Environment）** | **$\tau$-bench** | 对比最终数据库状态与预期状态 |
| **检查环境（Checks Environment）** | **OSWorld** | 运行针对单任务的脚本，检查文件、配置与应用状态 |

---

## Slide 16: 基于代码的评分器：局限性

但面向代码的评分并非完美无缺！它们只捕获其明确编写了规则的内容，此外别无他物。

- **强规范性（Prescriptive）**：如果测试检查了某个特定函数或类，解决方案就必须包含该函数或类。
- **静态固化（Static）**：测试不会随时间演化。一旦编写完成，便“一成不变（set in stone）”。
- **过度简化（Reductive）**：任何测试未覆盖的方面，都会被隐式地判定为“通过（pass）”。

---

## Slide 17: 人类评分器（Human Graders）

由人类直接对工作成果进行评判，对于更加开放式的任务非常有效。

**常见设置（Common Setups）**：

- **专家评审（Expert review）**：由领域专家进行评估
- **众包投票（Crowd votes）**：由大量非专家参与者投票
- **成对偏好（Pairwise preference）**：A 与 B 对比择优
- **真实使用反馈（Live use）**：真实用户与智能体协作后进行评分

---

## Slide 18: 人类评分器：不同评估场景的人群选择

根据评估主题的不同，各类评测会征询不同人群的意见。

| 评测项目 | 参与者（Who） | 评估方式（How） | 计分方式（Score） |
| :--- | :--- | :--- | :--- |
| **Chatbot Arena** | 匿名大众用户（anonymous crowd） | 在两个匿名模型的回复之间投票选择更优者 | 将投票聚合为 Elo 等级分（Elo ratings） |
| **GDPval** | 横跨 44 个职业的行业专家（occupational experts） | 对模型产出与人类专家交付物进行盲测对比 | 相对于专家的胜率（win rate vs. experts） |
| **Co-Gym (Real)** | 带着各自真实任务的真实用户（real users with their own tasks） | 在共享工作区中与智能体协作完成任务，随后打分 | 结果质量 + 协作过程（outcome + collaboration process） |

---

## Slide 19: 人类评分器：局限性

人类投票是黄金标准（对真实世界具有极高保真度），但数据收集耗时费力。

- **昂贵且耗时（Expensive）**：每出现一个新模型，就需要新一轮标注人员；每次评测往往需要数天甚至数周。
- **一致性分歧（Disagreement）**：两位标注者可能给出截然不同的判定；需要报告标注者间一致性（inter-annotator agreement）。
- **难以复现（Hard to Rerun）**：标注人群体和上下文会随时间变化，结果无法精确复现，交互会话也无法重放。

---

## Slide 20: LM-as-a-Judge 评分器

用语言模型（LM）替代人类评分器！通过向 LM 提供评分细则（Rubric）来进行提示。

**常见检查方式（Common Checks）**：

- **基于参考答案（Reference-based）**：输出是否与标准答案（gold answer）匹配？
- **细则打分（Rubric scoring）**：按 1–10 分进行评级
- **成对比较（Pairwise）**：哪一个更好？
- **断言判断（Assertions）**：关于该输出的某项陈述是否成立？

---

## Slide 21: LM-as-a-Judge 评分器：判断自由度谱系

不同基准测试对模型评判能力的要求程度不同，从「特定匹配」延伸到「开放式偏好」：

| 基准测试 | 评判者所见信息（Judge sees） | 评判决策（Decides） |
| :--- | :--- | :--- |
| **BrowseComp / HLE**（偏特定匹配） | 模型回复 + 标准答案（gold answer） | 最终答案是否等价？ |
| **MT-bench**（居中） | 多轮对话记录（Multi-turn conversation） | 打 1–10 分，或从两个回复中选出更好的一个 |
| **AlpacaEval**（偏开放式偏好） | 待测模型回复 vs. 参考模型回复 | 哪一个更好（计算长度受控胜率，length-controlled win rate） |

---

## Slide 22: LM-as-a-Judge 评分器：双重继承的挑战

它具备代码的扩展性，也能像人类一样做评判，但同时继承了两者的缺陷。

- **非确定性（Non-deterministic）**：相同输入可能得到不同的评判结果。
  - 应对思路：运行多个评判者或进行多次采样。
- **存在偏差（Biased）**：偏爱特定位置、更长的回答以及自身风格的文本。
  - 核心问题：如何处理这些偏差？
- **需要校准（Needs Calibration）**：其价值仅取决于与人类判断的一致性。
  - 后续我们将深入探讨如何对齐评判结果。

---

## Slide 23: 小结（Summary）

评测系统有时会组合使用多种评分器：尽可能使用确定性的基于代码的单元测试；在必要时使用 LM；审慎地引入人类专家。

有多种方式可以将不同的评测结果聚合在一起：

- **全部通过（All must pass）**：代码测试全部通过，且 LM 评分细则也判定代码整洁规范
- **加权求和（Weighted）**：各项得分加权累计达到设定阈值
- **校准抽检（Calibrate）**：由人类对 LM 的评判结果进行抽查，以持续维持一致性

---

## Slide 24: 作为评判者的语言模型（LM-as-a-Judge）

> [原幻灯片本页主要为图示/图片]

---

## Slide 25: LM-as-a-Judge 的发展三阶段

让我们回顾 LM-as-a-Judge 评分范式的兴起与演进历程：

- **[Phase 1] NLP 指标（NLP Metrics）**：LM 能否取代传统 NLP 任务（如对话生成、文本摘要）中的传统评测指标？
- **[Phase 2] 人类偏好（Human Preferences）**：LM 能否以忠实于人类倾向的方式，判断哪段生成结果更好？
- **[Phase 3] 人类行动（Human Actions）**：LM 能否像人类一样与数字世界或真实世界交互，并基于此类交互作出有意义的评判？

---

## Slide 26: [Phase 1] NLP 指标（NLP Metrics）

> [原幻灯片本页主要为图示/图片]

---

## Slide 27: G-Eval — 研究动机

**动机（Motivation）**：在评估开放式文本（如文本摘要 Text Summarization、对话生成 Dialogue Generation）时，LLM 能否比 n-gram 重叠度指标做得更好？

> 论文出处：Liu et al., “G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment,” EMNLP 2023

---

## Slide 28: G-Eval — 方法

**方法（Method）**：向 GPT-4 提供评估准则（例如“连贯性 coherence”），让其先写出具体的评估步骤/方法，然后给出 1–5 分。最终得分为 1、2、3、4、5 各分值似然概率的加权平均。

> 示例图注：给定新闻文章 + AI 生成摘要，GPT-4 为其事实一致性（factual consistency）赋予 1–5 分。

---

## Slide 29: G-Eval — 研究发现

**发现（Findings）**：在文本摘要任务上与人类评价的 Spearman 相关系数达到 **0.514**，大幅超越此前所有指标。

**早期预警**：该评判器可能会偏爱由 LLM 撰写的文本。

---

## Slide 30: GPTScore — 研究动机

**动机（Motivation）**：生成式语言模型（Generative LM）能否仅凭对该评估维度的自然语言（NL）描述，就对文本的任意维度进行打分？

> 论文出处：Fu et al., “GPTScore: Evaluate as You Desire,” NAACL 2024 (arXiv Feb 2023)

---

## Slide 31: GPTScore — 方法

**方法（Method）**：用描述评估维度的指令（例如“撰写一段关于……的摘要”）提示 LM，然后根据 LM 将候选文本作为续写内容时的生成概率（how probable the LM finds it as a continuation）来为其打分。

---

## Slide 32: GPTScore — 研究发现

**发现（Findings）**：在 4 个任务、22 个评估维度、37 个数据集上测试了 19 个语言模型（参数规模从 80M 到 175B）：在指令中同时清晰描述「任务」与「评估维度」，能使打分结果更加可靠。

---

## Slide 33: Can LLMs Replace Human Evaluation? — 研究动机

**动机（Motivation）**：人类评估难以复现且不够稳定。LLM 能否直接填写与人类评分员完全相同的评估问卷？

> 论文出处：Chiang & Lee, “Can Large Language Models Be an Alternative to Human Evaluations?” ACL 2023

---

## Slide 34: Can LLMs Replace Human Evaluation? — 方法

**方法（Method）**：在故事生成（story generation）与对抗攻击（adversarial attacks）任务上，向 LLM 提供与人类专家评分员（英语教师）完全一致的指令、样本与问题。

---

## Slide 35: Can LLMs Replace Human Evaluation? — 研究发现

**发现（Findings）**：LLM 对文本的排序方式与专家一致，且在不同的指令措辞和采样设置下保持稳定。但对于不够自然的文本，LLM 的评分往往比专家更加宽容（more lenient）。

---

## Slide 36: [Phase 2] 人类偏好（Human Preferences）

> [原幻灯片本页主要为图示/图片]

---

## Slide 37: [Phase 2] 人类偏好：三个核心问题

Phase 1 探讨的是 LM 能否替代文本指标；Phase 2 则进一步追问：LM 能否判断人类会更偏好哪一个输出？

1. 能否从人类偏好中**学习（learn）**出一个评判模型？
2. 通过提示工程引导的 LM（prompted LM）能否直接替代人类评分员？
3. 如何让这些评判者变得更优秀、更值得信赖？

> **tl;dr**：同一个偏好评判器既可以用于为模型打分（评估，eval），也可以作为奖励信号（训练，training）。接下来的几篇论文将同时涵盖这两方面！

---

## Slide 38: 简要背景（A Brief Primer）

开发模仿人类偏好的神经网络方法有着悠久的历史。

> 论文出处：Christiano, Paul F., et al. "Deep reinforcement learning from human preferences." NeurIPS 2017.

---

## Slide 39: Learning to summarize from human feedback — 研究动机

**动机（Motivation）**：ROUGE 指标和参考摘要只是质量的粗糙代理指标。我们能否训练一个模型来直接预测人类的偏好，并以此作为优化目标？

> 论文出处：Stiennon et al., “Learning to summarize from human feedback,” NeurIPS 2020

---

## Slide 40: Learning to summarize from human feedback — 方法

**方法（Method）**：收集人类对不同摘要之间的成对比较偏好，训练一个奖励模型（Reward Model）来预测人类偏好的那一项，随后将其作为奖励函数，使用强化学习（RL）微调摘要生成模型。

---

## Slide 41: Learning to summarize from human feedback — 研究发现

**发现（Findings）**：生成的摘要击败了人类参考摘要以及规模更大的有监督模型；奖励模型比 ROUGE 更能准确预测人类偏好，并且能够泛化迁移到新闻领域。

---

## Slide 42: InstructGPT — 研究动机

**动机（Motivation）**：将“从人类反馈中学习摘要（Learning to Summarize…）”的策略推广至摘要之外的通用指令遵循任务。

> 论文出处：Ouyang, Long, et al. "Training language models to follow instructions with human feedback." NeurIPS 2022

---

## Slide 43: InstructGPT — 方法

**方法（Method）**：在“Learning to Summarize”中引入的三步走流程（SFT → 奖励模型训练 → PPO 强化学习）具有通用性，同样适用于更广泛的任务！

---

## Slide 44: InstructGPT — 研究发现

**发现（Findings）**：标注人员更偏好 **1.3B InstructGPT** 的输出，而非参数规模大 100 倍的 **175B GPT-3**。此外，模型也更诚实（more truthful）、有害内容更少（less toxic），且在常规基准上的性能退化极小。

---

## Slide 45: MT-Bench + Chatbot Arena — 研究动机

**动机（Motivation）**：在评估聊天机器人（Chatbots）时，语言模型能否作为人类偏好的替代评判者？

> 论文出处：Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena,” NeurIPS 2023

---

## Slide 46: MT-Bench + Chatbot Arena — 方法

**方法（Method）**：

- 收集人类偏好数据（包含 80 道多轮对话 MT-Bench 问题 + Chatbot Arena 的真实投票数据）
- 测试 3 种不同的评判模式（judge formats，如成对比较、单答案打分、参考答案辅助打分）

---

## Slide 47-48: MT-Bench + Chatbot Arena — 研究发现

**发现（Findings）**：GPT-4 与人类的一致率超过 **80%**，这与人类彼此之间达成一致的比率相当。但它同时也表现出**位置偏差（position bias）**、**冗长偏差（verbosity bias）**以及**自我增强偏差（self-enhancement bias）**。

---

## Slide 49: Prometheus — 研究动机

**动机（Motivation）**：能否专门训练一个开源模型（OSS model）来依据评分细则（rubrics）进行评判（从而替代闭源的 GPT-4）？

> 论文出处：Kim et al., “Prometheus: Inducing Fine-grained Evaluation Capability in Language Models,” ICLR 2024

---

## Slide 50: Prometheus — 方法

**方法（Method）**：在 **Feedback Collection** 数据集（包含 1K 条评分细则、20K 条指令、100K 条 GPT-4 生成的反馈）上微调 Llama-2-Chat-13B；模型输入中同时包含评分细则（rubric）和参考答案（reference answer）。

---

## Slide 51: Prometheus — 研究发现

**发现（Findings）**：在 45 条自定义评分细则上，与人类评分的 Pearson 相关系数达到 **0.897**，与 **GPT-4（0.882）** 持平，并大幅超越 **GPT-3.5（0.392）**。

---

## Slide 52: 简述：评分细则长什么样？（Pointwise vs. Pairwise）

向评判者提问有两种方式：“这个回答有多好？”或“哪一个回答更好？”

- **提示词（Prompt）**：向一名 10 岁儿童解释为什么天空是蓝色的。
- **回复 A（Response A）**：*“太阳光撞击空气分子，较短的波长会经历更强的瑞利散射，散射强度大约 $\propto 1/\lambda^4$。”*
- **回复 B（Response B）**：*“太阳光里混合了各种颜色。空气把蓝光四处弹射得最多，所以从天空各个方向进入你眼睛的都是蓝色。”*

两种评判范式：
- **单点打分（Pointwise）**：依据量表为每个回答单独评分
- **成对比较（Pairwise）**：将两者对比，判断哪一个更好

---

## Slide 53: [Phase 2] 人类偏好：阶段回顾

LM 能否判断人类会更偏好哪一个输出？

1. 能否从人类偏好中学习出一个评判模型？
   - *Learning from summarizing*, *InstructGPT*
2. 通过提示工程引导的 LM 能否直接替代人类评分员？
   - *MT-bench & Chatbot Arena*
3. 如何让这些评判者变得更优秀、更值得信赖？
   - *Prometheus*

---

## Slide 54: [Phase 3] 人类行动（Human Actions）

> [原幻灯片本页主要为图示/图片]

---

## Slide 55: [Phase 3] 人类行动：三个核心问题

Phase 2 主要聚焦于单轮或纯对话场景。Phase 3 则进一步追问：LM 能否评估智能体的**行动及其产生的影响（actions and their effects）**，而不仅仅是它输出的文字？

- LM 能否判断智能体的执行轨迹（trajectory）是否成功？
- 评判者本身能否像智能体一样行动，亲自检查环境状态？
- 与人类专家相比，这类评判者的可靠性如何？

> **tl;dr**：让我们尝试去评判行动、环境状态与执行轨迹（超越单纯的消息文本）。与 Phase 2 类似，同一个评判器既可以用于为智能体打分（评估，eval），也可以作为奖励信号（训练，training）。

---

## Slide 56: WebVoyager — 研究动机

**动机（Motivation）**：真实的在线网站（Live websites）没有预设的标准答案或数据库可供比对。视觉语言模型（VLM）能否通过观察智能体的操作过程，来判断任务是否成功完成？

> 论文出处：He et al., “WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models,” ACL 2024

---

## Slide 57: WebVoyager — 方法

**方法（Method）**：保存智能体网页浏览导航过程中的截图，随后让 GPT-4V 对完整轨迹和最终答案进行评判；同时由人类专家对相同任务打分，以检验模型评判的准确性。

---

## Slide 58: WebVoyager — 研究发现（一）

**发现（Findings）**：WebVoyager 在真实网站上达到了 **59.1%** 的成功率（纯文本基线为 **40.1%**）；GPT-4V 评判器的总体评分与人类标注非常接近（**57.1%**），但具体到单个网站时仍可能存在 **10 个百分点以上**的差异。

---

## Slide 59: WebVoyager — 研究发现（二）

**发现（Findings）**：GPT-4V 评判器与人类判断的一致率达到 **85.3%**（$\kappa = 0.70$），使得大规模评测真实在线网站成为可能。

---

## Slide 60: Autonomous Evaluation of Digital Agents — 研究动机

**动机（Motivation）**：网页智能体和设备操作智能体以往只能依靠人工编写的基准检查脚本来打分。模型能否自动评判一条执行轨迹，并利用该反馈来改进智能体本身？

> 论文出处：Pan et al., “Autonomous Evaluation and Refinement of Digital Agents,” COLM 2024

---

## Slide 61-62: Autonomous Evaluation of Digital Agents — 方法

**方法（Method）**：由视觉语言评估器（Vision-language evaluators）读取任务指令以及智能体执行轨迹的屏幕截图，直接输出任务「成功（success）」或「失败（failure）」的判定。

---

## Slide 63: Autonomous Evaluation of Digital Agents — 研究发现

**发现（Findings）**：与真实基准指标（oracle metrics）的一致率达到 **74.4% 至 92.9%**。当将其作为奖励信号用于训练与改进时，分别使 WebArena 智能体性能相对提升了 **29%**，使 iOS 智能体提升了约 **75%**。

---

## Slide 64: Agent-as-a-Judge — 研究动机

**动机（Motivation）**：智能体产出的是整个工作区（workspaces，包含文件、代码与状态），而不仅仅是文本答案。那么，评判者本身能否也是一个智能体？

> 论文出处：Zhuge et al., “Agent-as-a-Judge: Evaluate Agents with Agents,” ICML 2025

---

## Slide 65: Agent-as-a-Judge — 方法

**方法（Method）**：提出 **DevAI** 基准——包含 55 项 AI 开发任务及 365 个层级化需求。评判智能体（Judge agent）会主动探索工作区（定位文件、读取代码、搜索内容、检查执行轨迹）以完成验证。

---

## Slide 66: Agent-as-a-Judge — 研究发现

**发现（Findings）**：与人类专家的一致率达到约 **90%**（相比之下，传统 LLM-as-a-Judge 仅为约 **70%**），同时所需的时间与成本比由三位专家组成的评审团降低了约 **97%**。

---

## Slide 67: [Phase 3] 人类行动：阶段回顾（一）

Phase 3：LM 能否评估智能体的行动及其产生的影响，而不仅仅是其文字？

- **LM 能否判断智能体的执行轨迹是否成功？**
  - *WebVoyager*：读取屏幕截图的 VLM 与人类的一致率达到 85%，与基准真值检查（oracle checks）的一致率达到 74%–93%。
- **评判者本身能否像智能体一样行动，亲自检查环境状态？**
  - *Agent-as-a-Judge*：允许评判者主动探索工作区，使与专家的一致率从约 70% 提升至约 90%。

---

## Slide 68: [Phase 3] 人类行动：阶段回顾（二）

Phase 3：LM 能否评估智能体的行动及其产生的影响，而不仅仅是其文字？

- **与人类专家相比，这类评判者的可靠性如何？**
  - 已经足够可靠到可用于模型训练（例如 Pan 等人的工作在 WebArena 上带来了 +29% 的提升），但在某些细分切片上仍存在 10 个百分点以上的偏差（例如 WebVoyager 在不同网站间的表现差距）。

---

## Slide 69: 偏差与评判验证（Biases + Validating Judgment）

> [原幻灯片本页主要为图示/图片]

---

## Slide 70: 偏差与评判验证：核心挑战

语言模型评判者可能存在任意且系统性的偏差。下面我们来看看其中几种典型偏差，以及学界如何应对它们：

- LM 评判者可能会受到**答案呈现顺序**的偏差影响（位置偏差）。
- LM 评判者可能会受到**答案长度**的偏差影响（长度偏差）。
- 针对我自己的特定任务，如何构建一个**与人类判断相匹配**的评判器？

---

## Slide 71: LLMs Are Not Fair Evaluators — 研究动机

**动机（Motivation）**：当评判者对比两个回答时，哪一个被放在前面呈现是否会影响最终结果？

> 论文出处：Wang et al., “Large Language Models are not Fair Evaluators,” ACL 2024 (arXiv May 2023)

---

## Slide 72-73: LLMs Are Not Fair Evaluators — 方法

**方法（Method）**：DevAI：55 个 AI 开发任务与 365 个层级化需求。评判智能体探索工作区（定位、读取、搜索、检查轨迹）以进行验证。

> [注：原幻灯片此处文本框疑似误复用了前文 Slide 65《Agent-as-a-Judge》的文字模板；幻灯片主视觉部分为 Wang et al. 关于互换候选答案顺序检验位置偏差的图示与实验设计。]

---

## Slide 74: LLMs Are Not Fair Evaluators — 研究发现

**发现（Findings）**：与人类专家的一致率达到约 90%，对比 LLM-as-a-Judge 的约 70%，且所需时间和成本比三位专家评审团低约 97%。

> [注：原幻灯片此处文本框同样疑似误复用了前文 Slide 66《Agent-as-a-Judge》的文字模板；幻灯片图表展示的是《LLMs Are Not Fair Evaluators》关于位置偏差的实证结果。]

---

## Slide 75: Length-Controlled AlpacaEval — 研究动机

**动机（Motivation）**：LLM 评判者普遍偏爱更长的回答，而模型也学会了通过“写得更长”来刷高分数。我们能否在事后消除这种已知的偏差？

> 论文出处：Dubois et al., “Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators,” COLM 2024

---

## Slide 76: Length-Controlled AlpacaEval — 方法

**方法（Method）**：拟合一个回归模型（regression），利用待测语言模型（LM）、指令（instruction）以及回答长度差异（length difference）来预测评判者的偏好；随后反事实地询问：“如果两个回答的长度完全相等，评判者会偏好哪一个？”

---

## Slide 77-78: Length-Controlled AlpacaEval — 研究发现

**发现（Findings）**：这使得模型极难再通过“堆砌冗长文本（verbosity）”来钻空子刷分，并且该评测榜与 Chatbot Arena 的 Spearman 相关性从 **0.94** 提升至 **0.98**。

---

## Slide 79: AutoMetrics — 研究动机

**动机（Motivation）**：真实用户的反馈是黄金标准，但对于新任务而言往往十分稀缺。我们能否仅凭少量人工标注，就自动生成并构建出一个与人类判断高度一致的评判器？

> 论文出处：Ryan et al., “AutoMetrics: Approximate Human Judgments with Automatically Generated Evaluators,” ICLR 2026

---

## Slide 80: AutoMetrics — 方法

**方法（Method）**：从 48 个已有评估指标（MetricBank）以及自动生成的 LLM-judge 评估准则中收集候选指标；随后在人类标注数据上拟合回归模型，以自动挑选并加权组合这些指标。

---

## Slide 81: AutoMetrics — 研究发现

**发现（Findings）**：仅使用不足 **100 条**人类标注，与人类评分的 Kendall 相关系数就比传统 LLM-as-a-Judge 提升了 **+33.4%**；并且它作为代理奖励（proxy reward）在强化学习训练中表现与可验证奖励（verifiable reward）同样出色。

---

## Slide 82: 偏差与评判验证：阶段回顾

- **LM 评判者可能会受到答案呈现顺序的影响**：
  - 位置偏差、长度偏差、自我偏好（self-preference）：这些都是始终朝同一方向倾斜的系统性误差，因此单纯增加测试样本数量无法将其抵消。
- **LM 评判者可能会受到答案长度的影响**：
  - 代表工作：Wang et al. 2023（位置偏差）、Length-Controlled AlpacaEval（长度偏差）。
- **针对我的任务，如何构建匹配人类判断的评判器？**
  - *AutoMetrics*：基于一小批人类标注样本来自动构建并校验评判器。

---

## Slide 83: 处理非确定性（Handling Nondeterminism）

> [原幻灯片本页主要为图示/图片]

---

## Slide 84: 处理非确定性：重温 5 次采样问题

回顾前文：假设你将一项任务运行 5 次，得到结果：`❌ ✅ ❌ ❌ ✅`

你会如何汇报这一结果？

- **平均值（40%）**：传达单次尝试的期望成功率。
  - $\Rightarrow$ **掩盖了**：每次尝试究竟像抛硬币一样随机，还是任务总是呈现全通过/全失败？
- **至少成功一次（Yes）**：表明智能体是否具备解决该任务的能力。
  - $\Rightarrow$ **掩盖了**：运气成分与重试成本。如果你任意将重试次数扩展到 $k$ 次会怎样？
- **每次都成功（No）**：表明你是否能信赖该智能体。
  - $\Rightarrow$ **掩盖了**：接近成功的尝试（Near-misses）以及潜在的基础设施故障。随着 $k$ 增大，该指标会趋向于 $0\%$。

---

## Slide 85: `pass@k`

由 **HumanEval（Chen et al., 2023）** 引入。

`pass@k` 的定义是：“在 $k$ 次相互独立的求解尝试中，**至少有一次成功**的概率”。

---

## Slide 86: `pass^k`

由 **$\tau$-bench（Yao et al., 2024）** 引入。

`pass^k`（原文此处写作 `pass@k`）的定义是：“从 $n$ 次试验中任选 $k$ 次的所有组合里，**这 $k$ 次尝试全部通过**的组合所占的比例是多少？”

---

## Slide 87: 为什么不能只汇报平均值？

两个智能体可能拥有完全相同的平均成功率，但其行为可靠性截然不同：

| 智能体 | 平均值（Average） | `pass@2` | `pass^2` |
| :--- | :--- | :--- | :--- |
| **Agent A** | 50% | 83% | 17% |
| **Agent B** | 50% | 50% | 50% |

- **Agent A**：多次重试能带来巨大帮助，但你无法指望任何单次运行必定成功。
- **Agent B**：重试不会带来额外收益，但凡是它能解决的任务，每次都能稳定解决。

---

## Slide 88: 到底该选用哪一个指标？

这完全取决于你的智能体在实际中是如何被使用的。

| 指标 | 适用前提 | 典型应用场景 |
| :--- | :--- | :--- |
| **`pass@k`** | 允许重试，且存在验证机制能从中挑出正确结果 | • **带测试的代码生成**：采样 $k$ 个补丁，保留通过测试的那一个<br>• **研究或搜索任务**：只要找到任意一个正确答案即可 |
| **`pass^k`** | 每一次尝试都会直接触达用户，或对真实世界产生不可逆改变 | • **客服场景**：每位客户只有 1 次交互机会<br>• **通用原则**：凡是智能体执行真实世界操作（如付款下单、发送邮件）的场景 |

> **关键规范**：无论使用哪一个指标，都必须同时汇报 $k$ 值以及总试验次数 $n$。没有注明 $k$ 值的数字毫无意义。
