# 第 13 讲：评估基础与基准测试设计（Evaluation Fundamentals & Benchmark Design）

## 课程元信息

| 项目 | 内容 |
| :--- | :--- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 13 (`Lecture13_Evaluation_Fundamentals_and_Benchmark_Design`) |
| **课程标题** | Evaluation Fundamentals & Benchmark Design |
| **主讲人** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | Wed Nov 4, 2026 |
| **官方 PDF 链接** | https://web.stanford.edu/class/cs329z/slides/lecture13.pdf |
| **课程视频链接** | https://youtu.be/_iVIugwpiUI |
| **总页数** | 71 页 |

## 本讲核心概览

- **基准测试（Benchmark）的本质与演进**：从早期的语言模型训练目标（Loss）与自然语言任务，演进到考试（Exam）、对话（Chat）、安全（Safety）基准，最终发展到需要在环境中多步交互的智能体基准（Agent Benchmarks）。
- **基准测试的重要性与局限**：基准测试为系统研发提供**度量（Measurement）**、为领域设定**方向（Direction）**、为研究者提供**通用语言（Communication）**；但同时需警惕古德哈特定律（Goodhart's Law）——当指标成为优化目标时，它便不再是一个好指标。
- **智能体基准的二元建模**：智能体基准可拆解为 **任务定义（Task Formulation）**（包含问题描述 Problem Statement、环境 Environment、验证方式 Verification）与 **评估协议（Evaluation Protocol）**（运行轮数、终止条件、模型参数、Scaffold/Harness、预算与聚合指标等），并通过 TextWorld、ALFWorld、WebShop、SWE-bench、WebArena、Tau-bench、Terminal-bench、OSWorld、CodeClash、BrowseComp、VendingBench、AIRS-bench 等 12 个典型案例进行剖析。
- **好基准的七大特质与生命周期**：优秀的基准应具备**有挑战性（Challenging）**、**自然真实（Natural）**、**具区分度（Discriminative）**、**易于运行（Easy to Run）**、**易于验证（Easy to Verify）**、**可解释（Interpretable）**与**持久抗作弊（Durable）**，并经历「提出 $\Rightarrow$ 适配 $\Rightarrow$ 饱和 $\Rightarrow$ 替换」的生命周期。
- **可信分数（Trustworthy Score）的四大准则**：在执行评估协议时应坚持**公平（Fair）**、**可复现（Reproducible）**、**透明（Transparent）**与**诚实（Honest）**。

---

## Slide 1: 课程封面——评估基础与基准测试设计

**CS 329Z: Engineering AI Agents**  
**Evaluation Fundamentals & Benchmark Design（评估基础与基准测试设计）**

- 讲师：Diyi Yang, Michael Ryan, John Yang
- 课程：CS329Z: Engineering AI Agents

---

## Slide 2: 本讲路线图（Roadmap）

**评估基础与基准测试设计（Evaluation Fundamentals & Benchmark Design）**

- 什么是基准测试？（What’s a benchmark?）[25 min]
- 为什么基准测试很重要？（Why benchmarks matter）[5 min]
- 智能体基准测试（Agent Benchmarks）[25 min]
- 什么造就了一个好的基准测试？（What makes a benchmark good?）[15 min]
- 什么让评估分数可信？（What makes a score trustworthy?）[10 min]

> **tl;dr**：本讲将涵盖智能体基准测试设计的核心原则（core tenets），通过若干实例展示这些原则，并探讨什么样的基准测试才是好基准。

---

## Slide 3: 什么是基准测试？（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 4: 什么是基准测试？——从构建与训练引出评估问题

回顾到目前为止我们讨论过的所有内容：

1. **如何构建基于语言模型（LM）的智能体系统**
   - 框架与智能体设计（Frameworks & Agent Design）
   - 记忆机制与多智能体系统（Memory & Multi-Agent Systems）
2. **如何训练基于 LM 的智能体系统以获得更强的智能体能力**
   - 优化（Optimization）
   - 面向智能体系统的数据（Data for Agentic Systems）

> ⚠️ **我们如何知道这些改进中的任何一项确实有效？**

---

## Slide 5: 什么是基准测试？——从语言模型训练目标说起

让我们回想一下在一般意义上评估语言模型的多种方式。从最基础的部分开始——回顾「LLMs for Builders（面向构建者的大语言模型）」这一讲。

- **建模训练目标（Modeling Training Objective）**

> [原幻灯片本页配有模型训练目标相关图示]

---

## Slide 6: 什么是基准测试？——从 Loss 到真实自然语言任务

你当然可以只专注于训练，直到损失函数（loss）降到不能再低为止。但为什么要止步于此呢？LM 真的能够完成现实世界中的自然语言（NL）任务吗？

许多这类任务长期以来一直由语言学家研究。随着早期 LM 的出现，其中不少任务被改造为基准测试（benchmarks），用于评估 LM 的性能。

---

## Slide 7-9: 什么是基准测试？——基于提示词的通用评估形式

对于这类任务，我们通常可以将评估形式化地表示为：

```python
response = LM(prompt)
```

- 演进示例：**T5** `[Raffel et al. 2019]`

> [原幻灯片第 7–9 页为逐步展开动画，展示了将各类 NLP 任务统一为 `response = LM(prompt)` 范式及 T5 的示例图示]

---

## Slide 10: 什么是基准测试？——综合性的大规模任务集合

为了进行全面评估，汇集了大量自然语言（NL）任务的大规模任务集合（task collection bundles）应运而生：

- `[Srivastava et al. 2023]`
- `[Wang et al. 2019]`
- `[Hendrycks et al. 2021]`
- `[Liang et al. 2023]`
- `[Wang et al. 2019]`
- `[Rajpurkar et al. 2016]`

> [原幻灯片本页展示多个大规模综合基准测试集合的图标与对应文献引用]

---

## Slide 11: 什么是基准测试？——能力提升推动评估演进

随着 LM 变得越来越强大，后续的评估提出了更具难度的任务：

- LM 能否在人类通常参加的考试中表现出色？（例如 SAT、AMC 12、AIME、GRE、APhO、律师资格考试 Bar Examination）$\Rightarrow$ **考试类基准（Examination benchmarks）**
- LM 能否很好地回答开放式问题？或者能否在多轮交互中保持良好的对话能力？$\Rightarrow$ **对话类基准（Chat benchmarks）**
- LM 的行为是否安全？它们是否会拒绝恶意意图的请求，或者遵守用户特定的约束？$\Rightarrow$ **安全类基准（Safety benchmarks）**
- LM 能否通过在数字或现实环境中进行多轮交互来完成一项任务？$\Rightarrow$ **智能体基准（Agent benchmarks）**

---

## Slide 12: 课程聚焦说明

接下来让我们简要回顾一批流行的非智能体（non-agentic）LM 基准测试。但在本课程中，我们总体上聚焦于面向 **LM 智能体（LM agents）** 的评估。

---

## Slide 13: 考试类基准（Exam Benchmarks）

> [原幻灯片本页主要为图示/图片]

---

## Slide 14: 大规模多任务语言理解（MMLU）

**Massive Multitask Language Understanding (MMLU)** `[Hendrycks 2020]`

- 覆盖 57 个学科领域的多项选择知识问答。

---

## Slide 15: MMLU-Pro

**MMLU-Pro** `[Wang 2024]`

- 选项数从 4 个扩展至 10 个（$4 \Rightarrow 10$），并剔除了带有噪声的题目。

---

## Slide 16: 研究生水平防谷歌搜索问答（GPQA）

**Graduate-Level Google-Proof Q&A (GPQA)** `[Rein 2023]`

- 由博士生编写的难度更高的考试型问答基准。

---

## Slide 17: 人类的最后一场考试（Humanity’s Last Exam）

**Humanity’s Last Exam** `[Phan 2025]`

- 难度进一步升级的基准测试，同时包含多项选择题与简答题。

---

## Slide 18: 对话类基准（Chat Benchmarks）

> [原幻灯片本页主要为图示/图片]

---

## Slide 19: AlpacaEval

**AlpacaEval** `[Leaderboard]`

- 基于对话的评估，采用胜率（win rate）或 Elo 评分作为主要指标。

---

## Slide 20: ChatbotArena

**ChatbotArena** `[Chiang 2024]`

- 将 AlpacaEval 的评估形式扩展至真实、野外的在线用户提示词（live, in-the-wild prompts）。

---

## Slide 21: 安全类基准（Safety Benchmarks）

> [原幻灯片本页主要为图示/图片]

---

## Slide 22: HarmBench

**HarmBench** `[Mazeika 2024]`

- 评估红队攻击（red-teaming attacks）诱导模型产生有害回复的频率有多高。

---

## Slide 23: AIR-Bench

**AIR-Bench** `[Zeng 2024]`

- 包含跨越 314 个风险类别的 5,694 条提示词，考察 LM 是否能够按要求予以拒绝。

---

## Slide 24: 什么是基准测试？——小结

**Summary**

- 我们使用基准测试来衡量是否改善了基于 LM 的系统的行为与/或能力。
- 基准测试通常由一组提示词（prompts，例如问题、指令、请求）以及用于报告性能的评估指标（metric）组成。
- 除此之外，基准测试形态各异：它们包含不同类型的任务、期望的模型响应方式，以及不同的评分方式。
- 本讲的其余部分以及下一讲，将完全聚焦于 **LM 智能体基准测试** 的细节。

---

## Slide 25: 为什么基准测试很重要？（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 26: 为什么基准测试很重要？——跨学科的普遍概念

基准测试（Benchmark）这一概念并非自然语言处理（NLP）或人工智能（AI）所独有，它广泛存在于各领域中：

- 科学机器学习（ML for Science）
- 推荐系统（Recommender Systems）
- 计算机视觉（Computer Vision）
- 机器人学（Robotics）

---

## Slide 27: 为什么基准测试很重要？——三大核心价值

基准测试之所以是一种重要载体，基于以下三个原因：

1. **度量（Measurement）**：使从业者能够依托实证实验来开发和迭代模型、提示词以及脚手架（scaffolds）。
2. **方向（Direction）**：将整个领域凝聚在共同的问题周围，反映出学术与工程界集体决定攻关的方向。
3. **沟通（Communication）**：为研究者提供一套通用语言，使得“在基准 X 上提升 +5”对所有人来说含义一致，不同论文之间的结果也因此具有可比性。

---

## Slide 28: 基准测试的阴暗面（The Dark Side of Benchmarks）

**古德哈特定律（Goodhart’s Law）**：
> “任何观察到的统计规律，一旦为了控制目的而对其施加压力，往往就会崩溃。”  
> （“Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes.”）

**当一个度量指标变成优化目标时，它就不再是一个好的度量指标。**

> “按篇幅给作文打分，你得到的将是冗长的作文，而不一定是好作文。”

---

## Slide 29: 智能体基准：任务定义 + 评估协议（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 30: 智能体基准——基本定义与差异

**我们通常如何定义一个智能体基准（Agent Benchmark）？**  
智能体基准要求系统在环境中通过多步行动（acting over many steps）来完成一项任务，随后对其所达成的成果进行评分。

**它与考试、对话、安全等其他基准有何不同？**

- **输入（Input）**：不再只是一个提示词，而是 **任务 + 可供行动的环境**（task + environment to act in）
- **交互（Interaction）**：不再是单次回复，而是 **多轮“行动 $\Leftrightarrow$ 观察”循环**（many turns of action $\Leftrightarrow$ observation）
- **输出（Output）**：不再仅仅是文本，而是 **执行轨迹 + 发生改变的环境状态**（trajectory + changed environment）

---

## Slide 31: 智能体基准（图示页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 32: 智能体基准的两大核心组成部分

智能体基准可以被建模为以下 2 个主要组成部分：

1. **任务形式化（Task formulation）**：定义希望被解决的任务。
2. **评估协议（Evaluation protocol）**：规定 LM 智能体系统应当如何在此任务上运行的智能体特定参数（agent-specific parameters）。

---

## Slide 33: 智能体基准的整体视角

基准测试可以被视为 **任务形式化（Task Formulation） + 评估协议（Evaluation Protocol）**。

> [原幻灯片本页配有两者结合的示意图]

---

## Slide 34: 任务形式化——问题描述（Problem Statement）

- **问题描述（Problem Statement）**：你要求智能体去做什么？智能体应当产出什么样的交付物（deliverable）？

---

## Slide 35: 任务形式化——环境（Environment）

- **环境（Environment）**：你的智能体将在何处执行这项任务？智能体可用于完成该任务的初始资产（initial assets）有哪些？

---

## Slide 36: 任务形式化——验证（Verification）

- **验证（Verification）**：如何对智能体的输出进行评分？

---

## Slide 37: 评估协议（Evaluation Protocol）

评估协议是指与具体基准本身解耦、针对智能体运行方式的参数设定：

- 每个任务允许多少次尝试 / 采样轨迹 / 运行次数（attempts / rollouts / runs）？
- 单次运行（rollout）如何终止？是达到最大轮次（turns）/ 挂钟时间（wall clock time）/ 计算预算（compute budget）？还是由智能体自行决定终止？
- LM 的配置是什么（例如推理强度 reasoning effort、温度 temperature）？
- 执行框架（harness）是固定的，还是允许自带框架（bring-your-own）？允许使用哪些工具？是否允许联网？
- 多次运行的结果如何聚合（aggregated）？需要报告哪些维度（例如成本 cost、交互轮数 turns、token 消耗量）？

---

## Slide 38: 案例研究（Case Studies）

**案例研究**：让我们将上述框架应用到横跨编程（coding）、网页操作（web）和用户交互（user interaction）等领域的各类智能体基准测试中。

---

## Slide 39: TextWorld

**TextWorld** `[Côté 2018]`

- 一个可程序化生成文字冒险游戏的沙盒环境；智能体通过阅读房间描述并输入指令来完成任务（quests）。

---

## Slide 40: ALFWorld

**ALFWorld** `[Shridhar 2020]`

- 家务任务（例如“把一个干净的马克杯放进咖啡机里”），以文本游戏的形式呈现，并与一个 3D 模拟器形成镜像对应。

---

## Slide 41: WebShop

**WebShop** `[Yao 2022]`

- 在模拟的电商网站上购买符合用户指令的商品；评分依据为所购商品与指令的匹配程度。

---

## Slide 42: SWE-bench

**SWE-bench** `[Jimenez 2023]`

- 在流行的 Python 代码仓库中解决真实的 GitHub Issue；通过运行仓库自身的单元测试（unit tests）进行评分。

---

## Slide 43: WebArena

**WebArena** `[Zhou 2023]`

- 在真实网站的自托管副本（包括购物、论坛、GitLab、地图）上完成日常网页任务；基于最终结果（outcome）进行评分。

---

## Slide 44: Tau-bench

**Tau-bench** `[Yao 2024]`

- 客服智能体在与由 LLM 模拟的用户对话的同时遵守领域策略（domain policies）；基于最终数据库状态（final database state）进行评分。

---

## Slide 45: Terminal-bench

**Terminal-bench** `[Merrill 2026]`

- 来自真实工作流的 89 个高难度任务，完全在终端（terminal）中完成，每个任务均配有独立的 Docker 环境与测试。

---

## Slide 46: OSWorld

**OSWorld** `[Xie 2024]`

- 在完整的操作系统中跨应用程序完成真实的桌面任务，智能体基于屏幕截图进行工作；通过检查最终系统状态进行评分。

---

## Slide 47: CodeClash

**CodeClash** `[Yang 2025]`

- 智能体在多轮锦标赛中不断改进自己的代码库，随后在代码竞技场（code arenas）中进行一对一正面对决；提供的是目标（goals），而非具体指令（instructions）。

---

## Slide 48: BrowseComp

**BrowseComp** `[Wei 2025]`

- 寻找冷门事实（obscure facts）：需要持久且富有创造力的网页浏览才能追踪到答案，但一旦找到便极易验证。

---

## Slide 49: VendingBench

**VendingBench** `[Backlund 2025]`

- 在多天周期内经营一个模拟的自动售货机业务（涉及库存、定价、供应商管理）；按最终净资产（final net worth）评分。

---

## Slide 50: AIRS-bench

**AIRS-bench** `[Lupidi 2026]`

- 从前沿论文中提取的 20 项机器学习研究任务；智能体需在没有基线代码（without baseline code）的情况下完成从想法到实验的全过程，并与人类 SOTA 水平对比评分。

---

## Slide 51: 什么造就了一个“好的”基准测试？（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 52-53: “好的”基准测试具备哪些特质？

一个“好的”基准测试包含多项特质。我们在此提出以下几项，当然还有其他值得考虑的性质：

- **有挑战性（Challenging）**
- **自然真实（Natural）**
- **具区分度（Discriminative）**
- **易于运行（Easy to Run）**
- **易于验证（Easy to Verify）**
- **可解释（Interpretable）**
- **持久抗作弊（Durable）**

关于这些性质的两个重要认知：
- **(a)** 这些性质之间存在天然的张力（natural tension）。
- **(b)** 基准测试是“活的”软件（"living" software），这些性质会随着模型的发展而不断演进。

> **思考“好基准”的通用视角**：基准测试是一种工具，用来向他人清晰传达你的模型**能做什么 / 不能做什么**。同时，你希望自己的基准测试对其他人来说尽可能容易运行。

---

## Slide 54: 有挑战性（Challenging）

任务应当具有足够的难度，从而能够暴露出模型在行为或能力上的差距（behavioral or capability gaps）。

---

## Slide 55: 自然真实（Natural）

即具备现实意义（realistic）：任务应反映人们真实想要解决的问题，而不是为了难而难。

---

## Slide 56: 具区分度（Discriminative）

一个能够区分不同 LM 的基准测试，可以揭示出细粒度的能力差异（fine-grained discrepancies）。

---

## Slide 57: 易于运行（Easy to Run）

让你的基准测试只需尽可能少的命令（理想情况下 1 条命令）即可运行。避免设置让他人难以复现的繁琐步骤。

- 提供 1 个脚本完成全部环境搭建；
- 明确说明系统环境要求；
- 方便地暴露配置项（通过命令行 CLI 参数设置，而不是要求修改代码）。

---

## Slide 58: 易于验证（Easy to Verify）

以一个既难又自然的任务为例：“写一部真正优秀的电视剧”。**易于验证**意味着任务的验证机制应当：(a) 能够顺畅运行；(b) 是一个有用的度量指标。

几种常见验证方式的对比：

| 验证方式 | 做法说明 | 局限与问题 |
| :--- | :--- | :--- |
| **LM-as-a-Judge（大模型裁判）** | 让一个 LM 根据评分标准（rubric）为剧本打分。 | - 偏好较长篇幅与自身行文风格<br>- 容易被博弈/刷分（Gameable）<br>- 评分随提示词与裁判模型而变化 |
| **Live Evaluation（线上真实评估）** | 正式发布并测量收视率、观看量与留存率。 | - 受到营销推广等因素的混杂干扰（Confound by marketing）<br>- 每次发布仅产生 1 个样本<br>- 每个数据点需要数月才能获得 |
| **Heuristics（启发式代理指标）** | 使用代理指标：如是否获奖、影评人评分。 | - 具有主观性，依赖小型评审团<br>- 获奖者样本稀疏<br>- 结果存在严重滞后性 |

---

## Slide 59: 可解释（Interpretable）

容易理解模型在任务中是如何行动的，执行轨迹（trajectories）可以被分析和排查。

---

## Slide 60: 持久抗作弊（Durable）

能够抵御数据污染（contamination）与刷分博弈（gaming）。分数相对于其试图衡量的真实能力是有意义的，需要确保任务无法被奖励黑客（reward hacked）钻空子。

---

## Slide 61: 基准测试的生命周期（Benchmarks Lifecycle）

**生命周期阶段**：提出（Propose）$\Rightarrow$ 适配（Adapt）$\Rightarrow$ 饱和（Saturate）$\Rightarrow$ 替换（Replace）

各领域的演进示例：

- **考试（Exams）**：MMLU $\Rightarrow$ MMLU-Pro $\Rightarrow$ GPQA $\Rightarrow$ HLE
- **数学（Math）**：GSM8K $\Rightarrow$ MATH $\Rightarrow$ AIME $\Rightarrow$ FrontierMath
- **对话（Chat）**：MT-Bench $\Rightarrow$ AlpacaEval（长度受控版 length-controlled）$\Rightarrow$ Arena-Hard
- **编程（Coding）**：SWE-bench Verified $\Rightarrow$ Multilingual $\Rightarrow$ Pro $\Rightarrow$ DeepSWE
- **计算机使用智能体 / 网页（CUA / Web）**：WebShop $\Rightarrow$ WebArena $\Rightarrow$ OSWorld $\Rightarrow$ BrowseComp
- **终端（Terminal）**：Terminal-Bench 1.0 $\Rightarrow$ 2.1 $\Rightarrow$ 4.0
- **工具使用 / 客服（Tool Use / Customer Service）**：ToolEmu $\Rightarrow$ $\tau$-bench $\Rightarrow$ $\tau^2$-bench

---

## Slide 62: “好基准”检查清单（“Good” Benchmarks Checklist）

- [ ] **Challenging（有挑战性）**：模型是否仍有提升空间（headroom）？
- [ ] **Natural（自然真实）**：任务是否反映真实工作场景？
- [ ] **Discriminative（具区分度）**：它能否有效区分你所关注的不同系统？
- [ ] **Easy to Run（易于运行）**：同班同学能否在一个下午内跑通它？
- [ ] **Easy to Verify（易于验证）**：任务能否被自动且准确地验证？
- [ ] **Interpretable（可解释）**：当智能体失败时，你能否看出原因？
- [ ] **Durable（持久抗作弊）**：它能否抵御捷径（shortcuts）与数据污染（contaminations）？

---

## Slide 63: 什么让评估分数可信？（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 64: 什么让评估分数可信？——任务定义与评估协议的分工

- 好的基准测试为有效的**任务形式化（task formulations）**提供了指南。
- **分数的可信度（Score trustworthiness）**则关乎遵循**评估协议（evaluation protocol）**的最佳实践。

---

## Slide 65: 公平（Fair）

遵循评估协议，以确保排行榜（leaderboard）上的分数具有可比性。

请匹配基准测试的规定：
- 脚手架与工具（Scaffold + Tools）
- 轮次 / 时间 / 成本预算（Turn / Time / Cost Budgets）
- 模型设置（Model settings）
- 每个任务的尝试次数（Attempts per task）
- 联网与资源访问权限（Internet + Resource access）

> 如果你有所偏离，请明确说明**如何偏离**以及**为什么**！

---

## Slide 66: 可复现（Reproducible）

明确公开所有模型与系统细节，以便他人能够跑出完全相同的数值。

请匹配并记录基准测试的配置：
- 脚手架与工具（Scaffold + Tools）
- 轮次 / 时间 / 成本预算（Turn / Time / Cost Budgets）
- 模型设置（Model settings）
- 每个任务的尝试次数（Attempts per task）
- 联网与资源访问权限（Internet + Resource access）

> 如果你有所偏离，请明确说明**如何偏离**以及**为什么**！

---

## Slide 67: 透明（Transparent）

报告的不应只是单一数字，还应包含：运行次数（runs）、误差棒（error bars）、成本（costs）与详细设置（settings）。

- **结果解读示例**：表面上看，70% > 67%；但结合更多信息后发现：这 3% 的差距其实落在误差棒范围内，而且更高的分数在每个任务上花费了 3 倍的成本。

---

## Slide 68: 诚实（Honest）

只使用测试集来衡量性能，绝不要针对测试集进行调优或专门优化。

| 行为准则 | 具体警示与说明 |
| :--- | :--- |
| **不要在测试集上调优（Don’t tune on test）** | 在 2015 年 ImageNet 竞赛中，曾有一支队伍因向测试集提交过于频繁而被取消资格。 |
| **不要挑拣最好结果（Don’t cherry-pick runs）** | 当实际运行了 10 次却只挑选“运气最好”的那一次作为 `pass@1` 来报告，属于结果挑选作弊。 |
| **发布你所报告的系统（Ship the system you report）** | 应当报告你实际开源系统的测试分数；不要用一套变体去刷排行榜，却发布另一套系统。 |

---

## Slide 69: 可信分数检查清单（Trustworthy Score Checklist）

- [ ] **Fair（公平）**：你是否使用了该基准规定的执行框架（harness）、预算和配置？如果没有，你是否说明了偏离之处？
- [ ] **Reproducible（可复现）**：模型快照（snapshot）、执行框架、数据集和镜像版本是否都已固定（pinned）并详细记录？
- [ ] **Transparent（透明）**：你是否报告了运行次数、误差棒、成本以及任何被排除的任务？
- [ ] **Honest（诚实）**：你是否避免了在测试集上调优或挑拣最好的一次运行？你所评估的系统是否就是你最终发布的系统？

---

## Slide 70: 总结（章节页）

> [原幻灯片本页主要为图示/图片]

---

## Slide 71: 全讲总结（Summary）

- 为了改进基于 LM 的智能体系统，我们必须知道如何衡量它们的行为与性能，而基准测试正是实现这一目标的主要载体。
- 基准测试在概念上可以拆解为 3 个核心组件：**问题描述（problem statement）**、**环境（environment）** 与 **评估指标（metric）**。
- **评估协议（protocol）** 定义了在基准测试上运行 LM 智能体的超参数，它们保证了所有系统之间公平的可比性。
- 不存在“一测统天下”的万能评估（no one-evaluation-to-rule-them-all）。要宏观地评判一个模型到底有多强，必须同时追踪多种不同的基准测试。
