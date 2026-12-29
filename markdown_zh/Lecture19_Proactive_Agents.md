# 第 19 讲：主动式智能体（Proactive Agents）

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 19（`Lecture19_Proactive_Agents`） |
| **讲师** | Diyi Yang |
| **上课日期** | 2026 年 12 月 2 日（Wed Dec 2, 2026） |
| **官方 PDF 链接** | https://web.stanford.edu/class/cs329z/slides/lecture19.pdf |
| **课程视频链接** | https://youtu.be/qGPH0rxoBwE |
| **总页数** | 59 页 |

### 本讲核心概览

- **演进动因与定义**：随着模型意图理解能力增强、长程任务可行性提升、后台推理成本下降以及 MCP 等工具生态成熟，AI 智能体正从“等待明确指令”的被动式（Reactive）向“预判需求、主动介入”的主动式（Proactive）演进。
- **技术闭环（Perceive → Model → Predict → Act）**：主动式智能体通过常驻运行循环持续感知屏幕与事件（Perceive），构建并更新动态用户模型（Model，如 GUM），学习预测用户下一动作（Predict，如 NAP / LongNAP），并在合适的时机决策是否干预与如何协助（Act，如 GUMBO 与 Coco 双智能体架构）。
- **评估与隐私权衡**：主动性的核心难点在于“介入时机（Timing）”与“上下文得体性（Contextual Integrity）”；本讲同时探讨了合成奖励模型、双维度评测、端侧本地化部署（如 DGX Spark 本地微调与推理）以及旁观者数据、提示词注入等隐私与开放性挑战。

---

## Slide 1: 主动式智能体（Proactive Agents）

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：Proactive Agents
- **主讲人**：Diyi Yang

---

## Slide 2: 课程通知（Announcements）

- **期末展示（Final Presentation）**
  - 时间：12 月 9 日 3:30–6:30pm
  - 要求：展示不超过 7 分钟（$\le 7\text{ mins}$），问答 3 分钟（3 mins QA）
- **专题分享：“Leaving the Lab” — Braden Hancock**
  - 时间：今日 2:35–2:50pm

---

## Slide 3: 本讲概览（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- 感知：常驻运行循环（Perceive: the always-on loop，5 min）
- 建模：学习理解用户（Model: learning the user，15 min）
- 预测：下一动作预测（Predict: the next action，10 min）
- 行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）
- 隐私与开放性问题（Privacy and open questions，5 min）

> **学习目标（Learning objective）**：解释主动式智能体如何利用上下文决定何时提供帮助，并对这一决策进行评估。

---

## Slide 4: 个人与主动式智能体（Personal & Proactive Agent）

- **OpenClaw**（开源项目），2026 年 1 月
- **Computer**（Perplexity），2026 年 2 月
- **Gemini Spark**（Google），2026 年 5 月
- **Siri AI**（Apple），2026 年 6 月
- **Grok Bot**（xAI），2026 年 8 月
- **Muse**（Meta），2026 年 9 月
- **dots**（OpenAI），2026 年 9 月
- **Claude Duet**（Anthropic），2026 年 10 月

---

## Slide 5: 为什么是现在发展主动式智能体（Why Proactive Agents Now）

- 模型在理解用户意图方面变得越来越强
- 长程任务（Long-horizon tasks）成为可能
- 在后台持续运行模型的成本越来越低
- 智能体可以通过工具与模型上下文协议（MCP）访问电子邮件、日历和文件
- 记忆机制（Memory）能够跨会话延续上下文

---

## Slide 6: 被动式 vs. 主动式智能体（Reactive vs. Proactive Agent）

| 维度 | 被动式智能体（Reactive Agent） | 主动式智能体（Proactive Agent） |
| --- | --- | --- |
| **触发方式** | 等待用户的明确指令 | 预判你的需求；在用户开口前采取行动 |
| **上下文需求** | 用户必须事无巨细地说明一切 | 自动补全未明说的目标、上下文与偏好 |
| **用户认知** | 对用户的建模非常有限 | 拥有不断演进的用户模型 |

---

## Slide 7: 被动式与主动式智能体的对比（Comparison btw Reactive vs. Proactive Agents）

> [原幻灯片本页主要为图示/图片]

- 参考文献：Lu et al., 2024

---

## Slide 8: 主动式智能体的优势（Benefits of Proactive Agents）

- **更高的生产力**（Chen et al., 2025）
- **更低的提示词负担（Lower prompting burden）**
- **异步工作模式**：ChatGPT Pulse（OpenAI, 2025）

---

## Slide 9: 1970 年代：用户模型（1970s: User Models）

- **良好调节器定理（Good Regulator theorem，Conant & Ashby, 1970）**：任何能够有效调节另一个系统的系统，都必须包含该系统的一个模型。
- **GUMS**（Finin's GUMS, 1979）

---

## Slide 10: 1980 年代：GOMS 与 KLM（1980s: GOMS and KLM）

- **KLM 与 GOMS**（Card, Moran & Newell, 1983）：对专家如何达成目标的过程进行建模。

---

## Slide 11: 1990 年代：界面智能体（1990s: Interface Agents）

- **界面智能体（Interface agents，Maes & Kozierok, 1993）**：从用户过去的行为中学习，并利用置信度（confidence）来决定何时提出建议或采取行动。

---

## Slide 12: 1990 年代：混合主动系统（1990s: Mixed-Initiative Systems (Horvitz, 1999)）

- $A$：智能体采取行动（agent acts）
- $G$：用户拥有该目标（user has the goal）
- $p = p(G \mid E)$：在给定证据 $E$ 的条件下，该目标真实存在的概率

---

## Slide 13: 1990 年代：混合主动系统的 12 项原则（1990s: Mixed-Initiative Systems (Horvitz, 1999)）

1. 增值自动化（Value-added automation）
2. 对用户目标的不确定性建模（Uncertainty about user goals）
3. 考虑用户的注意力与时机（User's attention and timing）
4. 权衡成本、收益与不确定性 → 得出理想行动（Costs, benefits, uncertainty → ideal action）
5. 通过对话消除关键不确定性（Dialog to resolve key uncertainties）
6. 允许直接调用与终止（Direct invocation and termination）
7. 最小化错误猜测的代价（Minimize cost of poor guesses）
8. 根据不确定性调整建议的精细度（Scope precision to uncertainty）
9. 共同完善结果（Refine results together）
10. 符合社交礼仪的行为（Socially appropriate behavior）
11. 保留近期交互的记忆（Memory of recent interactions）
12. 通过观察持续学习（Learn by observing）

---

## Slide 14: 本讲概览：感知（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- **感知：常驻运行循环（Perceive: the always-on loop，5 min）**
- 建模：学习理解用户（Model: learning the user，15 min）
- 预测：下一动作预测（Predict: the next action，10 min）
- 行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）
- 隐私与开放性问题（Privacy and open questions，5 min）

---

## Slide 15: 主动式智能体的四个阶段（Proactive Agents）

1. **感知（Perceive）**：观察用户——包括交互行为与日常计算机使用情况。
2. **建模（Model）**：推断潜在结构——包括偏好、知识、目标与习惯。
3. **预测（Predict）**：预判用户接下来将要做什么以及需要什么。
4. **行动（Act）**：决定是否提供帮助、何时提供帮助以及以何种方式提供帮助。

---

## Slide 16: 主动式智能体的关键组件（Key Components of Proactive Agents）

- **触发器（Trigger）**：由事件（Events）或定时任务（schedule）唤醒智能体。
- **环境（Environment）**：持续感知与观察，例如屏幕、应用、日历。
- **记忆（Memory）**：跨会话的用户模型，例如偏好、目标与习惯。
- **规划与推理（Planning & Reasoning）**：预测下一条建议并起草协助内容。
- **中断门控（Interrupt gate）**：决定是否以及何时开口/介入（speak up / chime in）。
- **大语言模型核心（LLM Core）**
- **工具（Tools）**：在用户的应用中执行检索、编程或计算机操作（computer use）。
- **智能体行动（Agent actions）**：执行行动，且通常由智能体自主发起，如建议、通知、每日简报（daily briefs）。
- **反馈（Feedback）**：被采纳和被拒绝的建议会反向更新记忆。

---

## Slide 17: OpenClaw：Mac Mini 与云端 API（OpenClaw: Mac Mini and Cloud API）

```
[你的手机 (Your phone)]               [家中的 Mac mini]                    [云端模型 API]
  聊天应用 (Chat app)     ──请求──▶   OpenClaw 网关 (Gateway)   ──消息──▶   运行模型
  Telegram / WhatsApp /    ◀──回复──   常驻运行：读取文件、        ◀──Token流── 按用量付费
  iMessage                            控制应用程序                          (Paid per use)
```

---

## Slide 18: OpenClaw：智能体与模板（OpenClaw: Agents and Templates）

- **指令（Instructions）**：定义任务是什么以及它的边界在哪里（What the job is and where it stops）。
- **技能（Skills）**：每次执行时遵循的步骤（Steps to follow each time）。
- **插件与 MCP（Plugins, MCP）**：跨智能体共享的工具与服务（Tools and services, shared across agents）。
- **自动化（Automations）**：无需询问即可自主运行，例如定时任务（Runs w/o being asked, e.g., scheduled）。

参考链接：https://huggingface.co/blog/chansung/openclaw-on-demand

---

## Slide 19: 常驻运行智能体（Always-On Agent (Anthropic 2026)）

- 核心循环（The loop）：事件收件箱（event inbox）、定时器（timers）、记忆（memory）、权限（permissions）、发件箱（outbox）。

参考链接：https://claude.com/resources/articles/building-always-on-agents

---

## Slide 20: 这些组件如何协同工作（How these Components Fit Together）

> [原幻灯片本页主要为图示/图片]

- **常驻运行（Always on）**：每次运行都很短暂，但整个循环永不停止（each run is brief, but the cycle never stops）。

---

## Slide 21: 本讲概览：建模（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- 感知：常驻运行循环（Perceive: the always-on loop，5 min）
- **建模：学习理解用户（Model: learning the user，15 min）**
- 预测：下一动作预测（Predict: the next action，10 min）
- 行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）
- 隐私与开放性问题（Privacy and open questions，5 min）

---

## Slide 22: 常驻运行智能体的三种设计（Always-On Agents: Three Designs）

| 维度 | OpenClaw | Anthropic | 通用用户模型（General User Model） |
| --- | --- | --- | --- |
| **唤醒方式（Wakes on）** | 消息与定时自动化任务 | 事件与定时器 | 用户在屏幕上的操作 |
| **记忆存储（Remembers in）** | Markdown 文件 | 记忆文件（Memory files） | 带置信度的关于用户的命题（Propositions about the user, with confidence） |
| **行动方式（Acts through）** | Skills、MCP 服务器 | 权限范围内的工具（Tools, within permissions） | 建议（Suggestions） |

---

## Slide 23: （无标题图示页）

> [原幻灯片本页无提取文本，主要为图示/图片]

---

## Slide 24: SAIL 研讨会场景示例（SAIL seminar）

- **外部消息**：`@diyi, where is your talk slides?`（@diyi，你的演讲幻灯片在哪？）
- **推断命题**：在演讲幻灯片上拖延了（Procrastinated on slides for the talk）
- **主动草拟协助**：我给你的一位学生 Omar 起草了一条消息：如果你发送这条消息，他会帮你完成演讲幻灯片（I drafted a message to your student Omar: if you send it, he will finish talk slides for you）

> 注：幻灯片致谢 Omar Shaikh（Slides credit to Omar Shaikh）。

---

## Slide 25: GUM 中由大语言模型参数化的各个步骤（Each Step in GUM Parameterized by LLMs）

1. **观察与审计（Observe and Audit）**
   - 详细转录屏幕截图（Transcribe screenshots in detail）
   - 基于上下文完整性进行隐私评估（Privacy assessment via contextual integrity）
   - *示例输入*：
     - `@diyi, where is your talk slides?`
     - 银行对账单（Bank statement）：`-$23,456`（涉及敏感隐私信息）
2. **提出命题（Propose）**
   - 提出关于用户的新命题（Propose new propositions）
   - *示例*：
     - 喜欢制作有趣的幻灯片（Likes making funny slide decks）
     - 在演讲幻灯片上拖延了（Procrastinated on slides for the talk）
     - 正在与 Bichael Mernstein 合作研究 GUM（Working with Bichael Mernstein on GUMs）
     - 对在 AACL 发表演讲感到兴奋（Excited about speaking at AACL）
3. **检索（Retrieve）**
   - 获取相似的历史命题（Fetch similar propositions）
4. **修订（Revise）**
   - 跳过、合并或更新命题（Skip, merge, or update propositions）
   - *示例对比*：
     - `Likes making funny slide decks`（保留）
     - `Working with Bichael Mernstein on GUMs`（合并/保留）
     - `Excited about attending AACL 2025`（与“speaking at AACL”关联更新）

---

## Slide 26: GUMBO：构建在 GUM 之上的主动式隐私助手（GUMBO: Proactive and Private Assistant on top of GUM）

- **GUM → GUMBO 的推理链条示例**：
  - 命题（置信度 `0.6`）：在演讲幻灯片上拖延了（Procrastinated on slides for the talk）
  - 检索动作（置信度 `0.8`）：检索所有学生的信息（Searching across all students）
  - 生成建议（置信度 `1.0`）：我给你的一位学生 Omar 起草了一条消息：如果你发送这条消息，他会帮你完成演讲幻灯片（I drafted a message to your student Omar: if you send it, he will finish talk slides for you）

- **参考文献**：Shaikh, Omar, Shardul Sapkota, Shan Rizvi, Eric Horvitz, Joon Sung Park, Diyi Yang, and Michael S. Bernstein. "Creating General User Models from Computer Use." *In Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology (UIST)*. 2025. Best Paper Honorable Mention.

---

## Slide 27: GUMBO：何时发出建议（GUMBO: When to Suggest）

- **触发条件（Trigger Condition）**：当打扰用户的期望效用大于不打扰的期望效用时触发建议：

$$E[U_{\text{interrupt}}] > E[U_{\neg\text{interrupt}}]$$

- **打扰用户的期望效用**：

$$E[U_{\text{interrupt}}] = P(\tau) \cdot B + (1 - P(\tau)) \cdot (-C_{\text{FP}})$$

- **不打扰用户的期望效用**：

$$E[U_{\neg\text{interrupt}}] = P(\tau) \cdot (-C_{\text{FN}}) + (1 - P(\tau)) \cdot 0$$

- **符号说明**：
  - $P(\tau)$：该建议有用的置信度（Confidence that the suggestion is useful）
  - $B$：完成一条有用建议带来的收益（Benefit of completing a useful suggestion）
  - $C_{\text{FP}}$：误报成本，即给出无用建议的代价（Cost of false positive / unhelpful suggestion）
  - $C_{\text{FN}}$：漏报成本，即错过有用建议的代价（Cost of false negative / missed helpful suggestion）

---

## Slide 28: （无标题图示页）

> [原幻灯片本页无提取文本，主要为图示/图片]

---

## Slide 29: 评估 GUMBO（Evaluating GUMBO）

> [原幻灯片本页主要为图示/图片]

---

## Slide 30: 本讲概览：预测（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- 感知：常驻运行循环（Perceive: the always-on loop，5 min）
- 建模：学习理解用户（Model: learning the user，15 min）
- **预测：下一动作预测（Predict: the next action，10 min）**
- 行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）
- 隐私与开放性问题（Privacy and open questions，5 min）

---

## Slide 31: （无标题图示页）

> [原幻灯片本页无提取文本，主要为图示/图片]

---

## Slide 32: 下一动作预测（Next Action Prediction, NAP）

- NAP 在事件序列 $\mathcal{E} = \{e_1, e_2, \dots, e_T\}$ 上运行，并根据近期上下文预测未来事件。
- **参考文献**：Omar Shaikh, Valentin Teutschbein, Kanishk Gandhi, Yikun Chi, Nick Haber, Thomas Robinson, Nilam Ram, Byron Reeves, Sherry Yang, Michael S. Bernstein, and Diyi Yang. 2026. “Learning Next Action Predictors from Human-Computer Interaction.” *Conference on Language Modeling (COLM 2026)*.

---

## Slide 33: 下一动作预测的形式化定义（Formulate Next Action Prediction (NAP)）

$$\mathcal{E}_{t+1:t+h} \sim p_\theta^{\pi}(\cdot \mid \mathcal{E}_{t-k:t})$$

- **$\mathcal{E}_{t+1:t+h}$**：下一批动作——预测的未来事件（Next actions: predicted events），其中 $h$ 为未来上下文窗口大小（Future context window size）。
- **$p_\theta^{\pi}$**：视觉语言模型策略（VLM policy）。
- **$\mathcal{E}_{t-k:t}$**：上下文——近期的事件历史（Context; recent event history），其中 $k$ 为过去上下文窗口大小（Past context window size）。

---

## Slide 34: NAPsack：大规模标注交互数据（NAPsack: Labeling Interaction Data at Scale）

> [原幻灯片本页主要为图示/图片]

- 数据规模：**1,800 小时**屏幕使用时长、**190 万**张屏幕截图（1.9M screenshots）、**36 万**条标注动作（360K annotated actions）。

---

## Slide 35: LongNAP：长上下文下一动作预测（LongNAP: Long-context Next Action Prediction）

> [原幻灯片本页主要为图示/图片]

---

## Slide 36: LongNAP 的检索-预测生成流程

$$z_{\text{retrieve}} \sim p_\theta(\cdot \mid \mathcal{E}_{t-k:t})$$

$$D = \mathcal{R}(z_{\text{retrieve}})$$

$$z_{\text{predict}} \sim p_\theta(\cdot \mid \mathcal{E}_{t-k:t}, z_{\text{retrieve}}, D)$$

$$\mathcal{E}_{t+1:t+h} \sim \pi_\theta(\cdot \mid \mathcal{E}_{t-k:t}, D, z_{\text{predict}})$$

- 只需“观察并等待”就能获得奖励信号（You get reward by just “watching and waiting”）。

---

## Slide 37: LongNAP 显著超越基线（LongNAP outperforms baselines by 39.4%）

> [原幻灯片本页主要为图示/图片]

- LongNAP 相比基线方法性能提升 **39.4%**。
- 有些用户比其他用户更具可预测性（Some users are more predictable than others）。

---

## Slide 38: LongNAP 的长上下文检索与用户行为模式示例

- LongNAP 倾向于从过去的大量上下文中进行检索，以预测用户接下来会做什么（LongNAP is likely to retrieve over a substantial part of its past context to predict what a user will do next）。
- **行为模式示例 1**：用户的动作呈现出习惯性且具有规律性的行为模式——完成调查问卷并管理他们的 Yahoo Mail 收件箱。这可能涉及在问卷上点击“Next”以“Continue”，从而表明一组问卷问题的完成……
- **行为模式示例 2**：用户系统性地浏览交互式地图，并在房源详情页上查看房屋的详细照片……

---

## Slide 39: 本讲概览：行动与评估（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- 感知：常驻运行循环（Perceive: the always-on loop，5 min）
- 建模：学习理解用户（Model: learning the user，15 min）
- 预测：下一动作预测（Predict: the next action，10 min）
- **行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）**
- 隐私与开放性问题（Privacy and open questions，5 min）

---

## Slide 40: 评估主动性（Evaluating Proactivity）

- **时机（Timing）**
  - 何时介入（When to chime）
  - 何时保持安静（When to stay quiet）
- **边界（Boundaries）**
  - 不应建议什么（What not to suggest）
  - 上下文完整性（Contextual integrity）
- **相关性（Relevance）**
  - 建议什么（What to suggest）
  - 上下文恰当性（Context appropriateness）
- **结果（Outcome）**
  - 任务完成度（Tasks completion）
  - 用户偏好（User preference）

---

## Slide 41: 为主动式智能体评分（Scoring Proactive Agent (Lu et al., 2024)）

- **任务预测**：

$$P_t = f_\theta(E_t, A_t)$$

  $P_t$ 表示在时刻 $t$ 对可能任务的预测；如果不需要任务，也可以为空。

- **采纳/拒绝判定**：

$$R_t = g(P_t, A_t)$$

  $R_t$ 表示在给定用户是否需要协助的条件下，用户对建议的采纳（acceptance）或拒绝（rejection）。

- **优化目标（最大化期望采纳率）**：

$$\max_\theta \mathbb{E}[R_t]$$

---

## Slide 42: 使用合成数据训练主动式智能体（Synthetic Data to Train Proactive Agent）

- **奖励模型（Reward model）**：
  - 人类用户对预测的任务进行采纳或拒绝
  - 模型学习这一判断标准：达到 **91.8% F1**
  - 随后即可自动为任意智能体打分

---

## Slide 43: 在构建的 ProactiveBench 上的表现（Performance on the Constructed ProactiveBench）

> [原幻灯片本页主要为图示/图片]

---

## Slide 44: 同时评估时机与内容（Scoring both Timing vs. Content (Tang et al., 2026)）

- **时机：何时协助（Timing: When to Assist）**
  - 录屏记录用户活动，并确定介入的最佳时刻：
    $$B_t = f_{\text{when}}(U, O_{1:t}) \in \{0, 1\}$$
  - 评估指标：准确率（accuracy）、精确率（precision）、召回率（recall）
- **相关性：如何协助（Relevance: How to Assist）**
  - 生成符合上下文的内容：
    $$C_t = f_{\text{how}}(U, O_{1:t}) \in \mathcal{V}$$
  - 评估指标：意图准确率（intention accuracy）、语义相似度（semantic similarity）

---

## Slide 45: 何时协助与如何协助的实验结果（Results on When / How to Assist）

> [原幻灯片本页主要为图示/图片]

---

## Slide 46: 案例研究：构建主动式智能体 Coco（Case Study: Build Proactive Agent Coco）

- 开源项目地址：https://github.com/collaborative-agents/coco

---

## Slide 47: 主动式智能体的双智能体架构（Dual-Agent Architecture for Proactive Agent）

- **架构设计**：由常驻运行的**观察者智能体（observer agent）**学习在恰当的时机触发主动支持；由**执行智能体（execution agent）**按需触发执行任务。
- **参考文献**：Yijia Shao, Song Bian, Junxian Guo, Jindong Jiang, Zhen Dong, Huizi Mao, Diyi Yang, and Song Han. "Deep Personalization: Continuous Context Observation for Local Proactive Agents."

---

## Slide 48: 观察者智能体的两类学习信号（一）：用户反应（Two Learning Signals for Observer Agent — 1: User reactions）

- **信号来源 1：用户反应（User reactions）**
  - 点赞 / 点踩（Thumb up/down）、采纳交互 / 忽略关闭（engage/dismiss）
  - 用户对实际提示词的修改（Modification in the actual user prompt）
  - 用户直接向 Coco 提问（User ask Coco directly）

- **决策混淆矩阵**：

| | 用户需要帮助（$N_t = 1$） | 用户不需要帮助（$N_t = 0$） |
| --- | --- | --- |
| **智能体未主动提示（$P_t = \emptyset$）** | 漏报所需（Missed Needed）：$N_t = 1, P_t = \emptyset$ | 无需响应（None Response）：$N_t = 0, P_t = \emptyset$ |
| **智能体主动提示（$P_t \neq \emptyset$）** | 正确检测（Correct Detection）：$N_t = 1, P_t \neq \emptyset$ | 错误检测（False Detection）：$N_t = 0, P_t \neq \emptyset$ |

---

## Slide 49: 观察者智能体的两类学习信号（二）：分析工作流（Two Learning Signals for Observer Agent — 2: Analyze workflows）

- **信号来源 2：分析工作流（Analyze workflows）**
  - 基于启发式规则判断需要协助的证据，例如重复执行同一操作（repeatedly performing the same operation）、陷入卡顿停滞（becoming stuck）等。

---

## Slide 50: 深度个性化提升主动支持能力（Deep Personalization Improves Proactive Support）

- **评估维度**：时机恰当性（Timing Appropriateness）
- **实验设置**：为期 1 周的用户研究（1-week user study），样本量 $N = 10$
- **指标结果（宏平均 F1 代理指标 / Macro-averaged F1 proxy）**：
  - 个性化前（Before）：`0.199`
  - 个性化后（After）：`0.515`（提升至 **2.59×**）

---

## Slide 51: 本讲概览：隐私与开放性问题（Overview）

- 为什么是现在发展主动式智能体（Why proactive agents now，10 min）
- 感知：常驻运行循环（Perceive: the always-on loop，5 min）
- 建模：学习理解用户（Model: learning the user，15 min）
- 预测：下一动作预测（Predict: the next action，10 min）
- 行动：何时协助及如何评估（Act: when to help, and how to judge it，20 min）
- **隐私与开放性问题（Privacy and open questions，5 min）**

---

## Slide 52: 隐私 vs. 主动式智能体（Privacy vs. Proactive Agent）

> “如果我不是认识并且信任你，我绝对不会安装这东西。”
> （“If I didn’t know and trust you, I would never install this thing”）

---

## Slide 53: 隐私 vs. 主动式智能体：核心问题（Privacy vs. Proactive Agent: Issues）

- **上下文隐私（Contextual privacy）**：符合其所属上下文的信息流
- **常驻观察（Always-on observation）**：屏幕、消息、日历、位置
- **旁观者数据（Bystander data）**：其他人的消息和电子邮件
- **敏感推断（Sensitive inference）**：健康状况、财务状况等
- **未经提示的披露（Unprompted disclosure）**：错误的行动、错误的受众/接收者
- **提示词注入（Prompt injection）**

参考链接：https://x.com/LukeEure/status/2125793496699388180

---

## Slide 54: 隐私 vs. 主动式智能体：缓解措施（Privacy vs. Proactive Agent: Mitigations）

| 隐私问题（Issues） | 缓解措施（Mitigations） |
| --- | --- |
| 上下文隐私（Contextual privacy） | 上下文完整性检查（Contextual integrity check） |
| 常驻观察（Always-on observation） | 最小化 / 端侧 / 本地采集（Minimal / on-device / local capture） |
| 旁观者数据（Bystander data） | 第三方信息脱敏（Third-party redaction） |
| 敏感推断（Sensitive inference） | 敏感主题显式授权加入（Opt-in sensitive topics） |
| 未经提示的披露（Unprompted disclosure） | 分享前确认（Confirm before sharing） |
| 提示词注入（Prompt injection） | 不可信内容隔离（Untrusted-content isolation） |

---

## Slide 55: 主动式智能体的端侧/本地算力（On-device/Local Compute for Proactive Agent）

- **性能实测**：在 **DGX Spark** 上运行 **Qwen3.5-35B-A3B-FP8**：首字延迟（TTFT）为 **2.8s**，总延迟（latency）为 **7.5s**。
- 满足 Coco 的实时交互要求 ✓（Coco 部署方案 vs. 朴素部署方案对比图略）。
- **参考文献**：Yijia Shao, Song Bian, Junxian Guo, Jindong Jiang, Zhen Dong, Huizi Mao, Diyi Yang, and Song Han. "Deep Personalization: Continuous Context Observation for Local Proactive Agents."

---

## Slide 56: 深入智能体系统技术栈（Deeper into the Agentic System Stack）

- 单张本地 GPU 既可以运行观察者智能体，又可以持续基于你的反馈对其进行训练（One local GPU can both run the observer and keep training it on your feedback）。
- 项目主页：https://nvlabs.github.io/deep-personalization/

---

## Slide 57: 本讲总结（Summary）

- ✅ **为什么是现在发展主动式智能体**：模型意图理解、长程任务、低成本后台运行与工具/记忆生态就绪
- ✅ **感知（Perceive）**：常驻运行循环——事件、定时器与屏幕观察
- ✅ **建模（Model）**：用户模型（如 GUM）将观察结果转化为带置信度的命题
- ✅ **预测（Predict）**：下一动作是可学习的，且对习惯性强（habitual）的用户更加明显
- ✅ **行动（Act）**：何时提供帮助以及如何评估它——“时机选择”才是最难的部分
- ✅ **隐私（Privacy）**：上下文越丰富意味着帮助越精准，但隐私暴露风险也越大

---

## Slide 58: 主动式智能体的开放性问题（Open Questions for Proactive Agent）

1. 主动打断用户的恰当时机究竟是什么时候？
2. 我们如何判断智能体提供的帮助确实有用？
3. 智能体应该保留什么、遗忘什么，或者绝对不能使用什么？
4. 它如何安全地采取行动？
5. 常驻运行的智能体在经济上是否负担得起？对哪些人群而言负担得起？
6. 它到底是谁的智能体？平台方的智能体可能带有特定激励（例如提升用户粘性、促进购买）。
7. **旁观者效应（Bystanders effect）**：用户聊天记录、日历和屏幕中出现的其他人同样在被观察。

---

## Slide 59: 结语

祝贺你完成 CS329Z 全部课程！ :)
（Congrats on finishing CS329Z : )）
