# Lecture 11：智能体需要什么数据？(What Data Do Agents Need?)

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 11 (`Lecture11_What_Data_Do_Agents_Need`) |
| **英文原标题** | What Data Do Agents Need? |
| **授课日期** | 2026 年 10 月 28 日（Wed Oct 28, 2026） |
| **授课教师** | Diyi Yang, Michael Ryan, John Yang |
| **官方课件链接** | https://web.stanford.edu/class/cs329z/slides/lecture11.pdf |
| **课程视频链接** | https://youtu.be/HbgZFwWj4vY |
| **幻灯片总页数** | 75 页 |

### 本讲核心概览

- **核心论点（tl;dr）**：过去两年语言模型（LM）在智能体（Agent）任务上的能力大幅跃升，几乎完全归功于大规模“智能体化（agentic）”数据的井喷式构建。本讲系统介绍什么是智能体数据、它们从何而来，以及在训练前正确清洗与校验数据的重要经验。
- **两类核心智能体数据**：**轨迹（Trajectories / Traces）**（用于监督微调 SFT，让模型模仿行为）与**环境（Environments）**（包含任务、沙盒与验证器，用于强化学习 RL，让模型通过试错练习 ReAct 等交互能力）。
- **五大智能体数据来源**：人类演示（Human Demonstrations）、从网络与现实世界挖掘（Mined from the web + world）、合成轨迹（Synthesized trajectories）、合成任务与环境（Synthesized tasks and environments），以及模拟用户与模拟环境（Simulated users and environments）。
- **数据带来的“意外教训”**：直接拿轨迹和环境训练并非高枕无忧，实践中会出现**奖励黑客（Reward Hacking）**、**对特定脚手架（Harness）的过拟合**以及 **SFT 过拟合 / RL 过冲（overshooting） / 强模型未必是好老师**等训练陷阱。

---

## Slide 1: 封面——智能体需要什么数据？ (What Data Do Agents Need?)

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：What Data Do Agents Need?（智能体需要什么数据？）
- **讲者**：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程路线图 (Roadmap)

> [原幻灯片本页主要为章节标题/动画过渡页]

---

## Slide 3: 课程路线图详情 (Roadmap)

**What Data Do Agents Need?**

- **动机（Motivation）** [10 min]
- **智能体数据的类型（Kinds of Agent Data）** [10 min]
- **智能体数据从何而来（Where agent data comes from）** [45 min]
- **你的数据在无意间教会了模型什么（What your data accidentally teaches）** [15 min]

> **核心摘要（tl;dr）**：过去两年里，语言模型（LM）在智能体任务上的表现大幅提升，这几乎完全得益于大规模“智能体化（agentic）”数据的大量涌入。在本讲中，我们将讨论什么是“智能体化”数据、它是如何产生的，以及在用于训练前正确清洗和净化数据的重要技巧。

---

## Slide 4: 动机 (Motivation)

> [原幻灯片本页主要为章节标题页]

---

## Slide 5: 动机——从优化系统到优化模型本身 (Motivation)

上一讲我们讨论了如何优化围绕 LM 的外部系统（System around an LM）；这一讲，我们将探讨如何“优化”LM 本身。

| 维度 | 上一讲（Last Lecture） | 本讲（Today） |
| --- | --- | --- |
| **优化对象** | 模型权重保持冻结（Weights stay frozen），调优模型周围的组件 | 让 LM 本身成为更好的智能体（Make the LM itself a better agent） |
| **核心杠杆** | 外部系统、提示词、脚手架等组件 | **数据（Data）**是实现这一目标的主要杠杆！ |

---

## Slide 6: 动机——数据为何至关重要 (Motivation)

再次强调为什么数据极其重要——它堪称当今决定模型差异化的核心要素。

- **上方引用**：Llama 3 报告中关于预训练数据的章节。
- **下方引用**：尽管模型开源（OSS），但并未公开训练数据。
- **来源标注**：
  - 引用自 Percy 的 CS 336 第 13 讲（Data）幻灯片
  - OpenAI 研究员 James Betker 的一篇热门博文

> [原幻灯片此处包含 Llama 3 报告截图与 James Betker 博文截图]

---

## Slide 7: 动机——前沿机构在数据上的巨额投入 (Motivation)

当今行业格局清楚地表明：前沿 LM 公司正在为数据支付巨额成本。

> [原幻灯片此处包含行业数据投入相关的配套图示]

---

## Slide 8: 动机——智能体数据在 LM 训练阶段中的定位 (Motivation)

回顾 LM 的各个训练阶段，以及“智能体数据（agent data）”所处的位置。

- **“智能体数据”**通常指**对话（conversations）**与**环境（environments）**：
  - **对话（Conversations）**充当演示范例（demonstrations）；
  - **环境（Environments）**则是供模型练习的场所（places to practice）。

> [原幻灯片此处包含 LM 训练阶段示意图]

---

## Slide 9: 动机——网页抓取文本与交互环境的对比 (Motivation)

网络爬虫抓取了大量静态文本，但智能体需要的是能够真正进行交互的环境。

**互联网上已有的文本（What’s on the internet）**：

> **Q**: `parse_date()` 报 `TypeError`。我在调用该函数并传入字符串时遇到了问题，字符串难道不是合法的数据类型吗？
>
> **A**: 你传入的是字符串。先用 `strptime()` 包装一下再传，应该就能正常工作了。

**在交互环境中可能发生的过程（What’s possible in an environment）**：

```bash
$ grep -rn parse_date src/
utils.py:42: def parse_date(s):
$ pytest tests/
FAILED: TypeError
$ edit src/utils.py
$ pytest tests/
1 passed
```

---

## Slide 10: 动机——高质量后训练数据的显著差异 (Motivation)

大量证据表明：在相同的基座模型（base model）下，后训练（post-training）数据会带来巨大的性能差异。

- 引自 **OT-Agent** 论文（Raoof, 2026）：在相同的 SFT 轨迹（traces）预算（横轴）下，筛选出最有效的子集能够在多个基准测试（benchmarks）上带来更优的性能表现。

> [原幻灯片此处包含 OT-Agent 论文实验曲线图]

---

## Slide 11: 动机——本讲与下一讲的内容衔接 (Motivation)

今天的课程将涵盖智能体数据的基础知识——它长什么样、从哪里来。下一讲我们将讨论如何筛选要用来训练的轨迹与环境。

| 步骤 | 主题 | 状态 |
| --- | --- | --- |
| 1 | 为什么智能体数据很重要？（Why does Agent Data matter?） | 本讲涵盖 ✅ |
| 2 | 两类智能体数据：轨迹（Traces）与环境（Envs） | 本讲涵盖 |
| 3 | 智能体数据从何而来？（Where does Agent Data come from?） | 本讲涵盖 |
| 4 | 智能体数据无意间教会了什么？（What Agent Data teaches on accident） | 本讲涵盖 |
| **下一讲（Next Time）** | 应该在哪些智能体数据上进行训练？（Which Agent Data should be trained on?） | 下讲预告 |

---

## Slide 12: 智能体数据的类型 (Types of Agent Data)

> [原幻灯片本页主要为章节标题页]

---

## Slide 13: 智能体数据的类型——轨迹与环境 (Types of Agent Data)

Karpathy 曾谈到“对话（conversations）”与“环境（environments）”。它们具体长什么样？

| 类型 | 🎞 轨迹（Trajectory） | 📦 环境（Environment） |
| --- | --- | --- |
| **定义** | 智能体解决某项任务（问题描述文本 + 沙盒）的完整过程记录 | 任务（问题描述文本 + 沙盒）以及用于验证是否成功的机制 |
| **流程结构** | `思考 (Think)` → `行动 (Act)` → `观察 (Obs)` → `行动 (Act)` → `观察 (Obs)` → `提交 (Submit)` | `任务 (Task)` + `沙盒 (Sandbox)` + `验证器 (Verifier)` |
| **训练方式** | 在轨迹上进行**监督微调（SFT）**，LM 模仿其中的行为 | 针对任务进行**强化学习（RL）**，LM 在其中练习 ReAct 交互循环 |

---

## Slide 14: 智能体数据的类型——轨迹的解剖结构 (Types of Agent Data)

**轨迹（Trajectory）的解剖结构**：模型的训练目标是预测其中的行动（actions）。

- **需要学习的损失部分（Learned）**：智能体的思考过程（thoughts）与行动（actions）。
- **仅作为上下文的部分（Context only）**：系统提示词（System prompt）、任务描述（task）以及工具返回输出（tool outputs）。
- **格式约定**：具体的交互格式（例如工具调用 tool calls、ReAct 文本、代码行动 code actions）由包裹在 LM 外部的系统（Harness / Scaffold）决定。

> [原幻灯片此处包含 Trajectory 内部 token 掩码/训练目标示意图]

---

## Slide 15: 智能体数据的类型——后训练任务/环境的解剖结构 (Types of Agent Data)

**后训练任务 / 环境（Post-training Task / Environment）的解剖结构**：

- 核心包含沙盒 / 环境（Sandbox / Environment）等组件。
- 两周后我们讨论智能体基准测试（agent benchmarks）时，还会再次看到这张图！可以通过让 LM 在环境中运行并将解题过程记录为 trace，从而生成轨迹数据。

> [原幻灯片此处包含 Task / Environment 结构示意图]

---

## Slide 16: 智能体数据的类型——环境与 RL 的奖励来源 (Types of Agent Data)

对于轨迹 / SFT，监督信号来自预测正确的下一步行动；那么对于环境 / RL，奖励（Reward）从何而来？

从**可靠但适用面窄（Reliable, but narrow）**到**通用但较模糊（General, but fuzzy）**，主要分为四类：

1. **代码测试（Code Tests）** *(最可靠、但适用面窄)*
   - 运行一套单元测试，进行确定性的对错检查。
2. **评分细则（Rubrics）**
   - 让 LM 或人类检查输出是否满足既定的检查清单（checklist）。
3. **以大模型为裁判（LM-as-a-Judge）**
   - 模型同时审视 2 个及以上的解决方案，并对结果进行排序。
4. **人类偏好（Human Preference）** *(最通用、但较模糊)*
   - 开展在线评估（live evaluation），由真实用户选出最佳回答。

> 3 讲之后我们将深入探讨各类奖励机制以及 `LM-as-a-Judge`！

---

## Slide 17: 智能体数据的类型——如何在轨迹与环境上训练 (Types of Agent Data)

如何分别利用轨迹（Trajectories）与环境（Environments）进行训练？

- **📦 环境（Environment）** → 生成**大量展开采样（Many Rollouts）**：
  - **筛选（Curate） ⇒ SFT 数据**：模仿被保留下来的高质量轨迹（Imitate what’s kept）。
  - **打分（Score） ⇒ RL 更新**：根据奖励对尝试进行加权更新（Weight attempt by reward）。

---

## Slide 18: 各阶段需要多少数据？ (How much data at each stage?)

各实验室通常不会公开具体规模。DeepSeek-V3（约 2 年前）与 V3.2（约 1 年前）是一个可供参考的数据点：

- **预训练（Pretraining）**：`14.8T` tokens（V3）
- **监督微调（SFT）**：`1.5M` 条样本（V3）
- **强化学习（RL）**：`85k` 条任务提示（RL Task Prompts，V3.2）

**V3 各阶段算力消耗对比（以 H800 GPU 小时计）**：

| 训练阶段 | Pre（预训练） | Mid（中期训练） | Post（后训练） |
| --- | --- | --- | --- |
| **算力（H800 GPU Hours）** | `2,664k` | `119k` | `5k` |

- **1 年后的 V3.2**：后训练（Post-train）预算已超过预训练的 10%（原文注：*exceeds 10% of pre-*）。

---

## Slide 19: 智能体数据从何而来？ (Where does Agent Data come from?)

> [原幻灯片本页主要为章节标题页]

---

## Slide 20: 智能体数据获取的五大策略概览 (Where does Agent Data come from?)

在这一部分，我们将探讨收集大规模环境、任务与轨迹的五种策略。针对每种策略，请思考其**成本（cost）**、**真实性（realism）**与**可扩展性（scalability）**，并分析它为什么（或为什么不）适用于某一特定领域。

1. **人类演示（Human Demos）**
2. **从网络与现实世界挖掘（Mined from web, world）**
3. **合成任务（Synthesize Tasks）**
4. **合成轨迹（Synthesize Trajectories）**
5. **模拟用户与模拟环境（Simulated Users, Envs）**

---

## Slide 21: 策略一——人类演示 (Human Demonstrations)

> [原幻灯片本页主要为章节标题页]

---

## Slide 22: 人类演示——标准采集流水线 (Human Demonstrations)

人类在真实界面上执行任务，同时由录制器捕获每一步操作：

| 步骤 | 阶段 | 具体做法 |
| --- | --- | --- |
| **1** | **定义（Define）** | 在真实网站或应用上编写任务目标 |
| **2** | **执行（Perform）** | 标注员手动完成每一项任务 |
| **3** | **记录（Record）** | 记录每一个屏幕状态 + 点击、按键操作 |
| **4** | **过滤（Filter）** | 丢弃失败或噪声过大的运行记录，并验证任务是否成功 |
| **5** | **打包（Package）** | 存储为“任务 + 步骤”配对数据，可选附带推理过程（reasoning） |

**输出轨迹格式**：
$$\text{Trajectory} = \text{task} \rightarrow (\text{screen}_1, \text{action}_1) \rightarrow (\text{screen}_2, \text{action}_2) \rightarrow \dots \rightarrow (\text{screen}_n, \text{action}_n)$$

---

## Slide 23-25: 人类演示案例——Mind2Web [Web]

**Mind2Web [Web]**：众包工作者在跨越 31 个领域的 137 个真实网站上，录制了 2,000+ 开放式任务的动作序列。

- **参考文献**：Deng, Xiang, et al. *"Mind2web: Towards a generalist agent for the web."* NeurIPS 2023.

> [原幻灯片第 23–25 页为同一案例的连续动画展示与配套示意图]

---

## Slide 26-27: 人类演示案例——OpenCUA [CUA]

**OpenCUA [CUA]**：安装在标注员自己电脑上的录制应用会采集屏幕视频、鼠标和键盘输入，最终在 Windows、macOS 和 Ubuntu 上产出了 22.6K 个任务数据。

- **参考文献**：Wang, Xinyuan, et al. *"Opencua: Open foundations for computer-use agents."* NeurIPS 2026.

> [原幻灯片第 26–27 页为同一案例的连续动画展示与配套示意图]

---

## Slide 28: 人类演示案例对比——Mind2Web vs. OpenCUA

**案例对比（Case Study）**：Mind2Web 与 OpenCUA 有何区别？

| 对比维度 | Mind2Web | OpenCUA |
| --- | --- | --- |
| **由谁录制（Who records）** | 众包工作者在专用录制工具中完成 | 标注员在自己的个人电脑上完成 |
| **环境范围（Environment）** | 仅限网页：137 个网站，31 个领域 | 桌面环境：3 大操作系统，200+ 应用与网站 |
| **录制内容（Recorded）** | 每一步的动作 + 页面快照（page snapshot） | 视频、键鼠输入、无障碍树（accessibility tree） |
| **任务规模（Tasks）** | `2,350` | `22.6K` |
| **推理过程（Reasoning）** | 无；仅有原始动作序列 | 为每一步合成添加了推理过程 |

---

## Slide 29: 策略二——从网络与现实世界挖掘 (Mined from the web + world)

> [原幻灯片本页主要为章节标题页]

---

## Slide 30: 从网络与现实世界挖掘——通用转化流程 (Mined from the web + world)

将线上的既有产物（如 issue 报告、操作教程）转化为智能体轨迹与环境。

| 原始数据源（RAW SOURCES） | 转化步骤（CONVERSION） | 输出产物（OUTPUT） |
| --- | --- | --- |
| **代码历史（Code history）**<br>GitHub issue 及其对应的修复 PR | **1. 提取任务（Extract the task）**<br>将 issue、教程标题或视频目标转化为指令 | **轨迹（Trajectory）** |
| **书面教程（Written tutorials）**<br>将操作指南（How-to guides）拆解为步骤列表 | **2. 恢复动作（Recover the actions）**<br>解析代码 diff 或文字步骤；使用逆动力学模型（inverse dynamics model）为视频打标 | **任务指令（Task instruction）**<br>包含观察与动作步骤（Observation and action steps） |
| **视频（Videos）**<br>屏幕录制与游戏实况画面 | **3. 回放与验证（Replay and verify）**<br>在真实环境中重新运行；保留成功通过的轨迹 | **通过/失败信号（Pass or fail signal）** |

---

## Slide 31-32: 从网络挖掘案例——SWE-rebench [Code]

**SWE-rebench [Code]**：一套全自动流水线从 3,468 个 GitHub 仓库中挖掘出 21,336 个可验证任务，包括环境配置与测试验证。

- **背景参考**：SWE-bench Task Formulation, Jimenez et al. 2023
- **参考文献**：Badertdinov, Ibragim, et al. *"Swe-rebench: An automated pipeline for task collection and decontaminated evaluation of software engineering agents."* (NeurIPS 2026)

> [原幻灯片第 31–32 页为同一案例的连续动画展示与配套流程图]

---

## Slide 33-35: 从网络挖掘案例——AgentTrek [Web]

**AgentTrek [Web]**：从互联网收割操作指南（how-to tutorials），让视觉语言模型（VLM）智能体在真实浏览器中回放这些步骤，并保留经过验证成功的运行记录，平均每条轨迹成本仅为 **\$0.55**。

- **参考文献**：Xu, Yiheng, et al. *"Agenttrek: Agent trajectory synthesis via guiding replay with web tutorials."* (ICLR 2025)

> [原幻灯片第 33–35 页为同一案例的连续动画展示与配套示意图]

---

## Slide 36-37: 从现实世界视频挖掘——VideoAgentTrek [CUA]

**VideoAgentTrek [CUA]**：利用逆动力学模型（Inverse dynamics model）为 39k 个 YouTube 屏幕录制教程视频标注点击与按键动作，产出 152 万（1.52M）个交互步骤。

- **参考文献**：Lu, Dunjie, et al. *"VideoAgentTrek: Computer use pretraining from unlabeled videos."* (arXiv 2025)

> [原幻灯片第 36–37 页为同一案例的连续动画展示与配套示意图]

---

## Slide 38: 策略三——合成轨迹 (Synthesized trajectories)

> [原幻灯片本页主要为章节标题页]

---

## Slide 39: 合成轨迹——“指令优先” vs. “交互优先” (Synthesized trajectories)

给定一个任务或一个环境，由模型自己写出或跑出操作步骤，再通过过滤器保留优质样本。

| 范式 | 指令优先（Instruction first） | 交互优先（Interaction first） |
| --- | --- | --- |
| **代表工作** | **Synatra** | **OS-Genesis**, **NNetNav** |
| **第 1 步** | 从一个任务或教程出发 | 在环境中自由探索（Explore the environment freely） |
| **第 2 步** | LLM 直接写出操作步骤，**无需实际运行** | 事后回溯标注（Label the run in hindsight）该轨迹完成了什么任务 |
| **第 3 步** | 过滤器丢弃无效样本 | 对轨迹进行打分与剪枝（Score and prune the runs） |
| **最终输出** | 轨迹（Trajectory） | 轨迹（Trajectory） |

---

## Slide 40-41: 合成轨迹案例——Synatra [Web]

**Synatra [Web]**：让 LLM 将 wikiHow 教程和随机网页改写为 100k 条分步演示轨迹，每条成本仅为 **\$0.031**（约为人工成本的 3%）。

- **参考文献**：Ou, Tianyue, et al. *"Synatra: Turning indirect knowledge into direct demonstrations for digital agents at scale."* (NeurIPS 2024)

> [原幻灯片第 40–41 页为同一案例的连续动画展示与配套示意图]

---

## Slide 42: 案例对比——Synatra vs. AgentTrek

**案例对比（Case Study）**：Synatra 与 AgentTrek 有何区别？

| 对比维度 | Synatra | AgentTrek |
| --- | --- | --- |
| **原始数据源（Raw source）** | wikiHow 文章与随机网页快照 | 从 RedPajama 网页抓取数据中过滤出的操作教程（How-to tutorials） |
| **步骤生成方式（How steps are made）** | LLM 离线撰写；**从未实际执行任何步骤** | VLM 智能体在真实环境中实时回放；由 VLM 裁判（VLM judge）保留成功案例 |
| **观察数据（Observations）** | 合成的页面文本，无截图 | 真实截图与无障碍树（accessibility trees） |
| **单条样本成本（Cost per sample）** | **\$0.031** | **\$0.55** |
| **所训练的模型（Model trained）** | CodeLlama-7B（纯文本） | Qwen2-VL（视觉）与 Qwen2.5（文本） |

---

## Slide 43-44: 合成轨迹案例——OS-Genesis [CUA]

**OS-Genesis [CUA]**：先探索应用程序，再反向推断每次交互所完成的任务；通过奖励模型（reward model）对轨迹评分，使 AndroidWorld 任务成功率几乎翻倍。

- **参考文献**：Sun, Qiushi, et al. *"OS-Genesis: Automating GUI agent trajectory construction via reverse task synthesis."* (ACL 2025)

> [原幻灯片第 43–44 页为同一案例的连续动画展示与配套示意图]

---

## Slide 45: 合成轨迹案例——NNetNav [Web]

**NNetNav [Web]**：让一个 LM 扮演采样得到的用户画像（persona）探索网站，由另一个模型事后标注（in hindsight）运行轨迹，并提前剪枝无法被标注的轨迹。

- **参考文献**：Murty, Shikhar, et al. *"NNetNav: Unsupervised learning of browser agents through environment interaction in the wild."* (arXiv 2024)

---

## Slide 46: 策略四——合成任务与环境 (Synthesized tasks and environments)

> [原幻灯片本页主要为章节标题页]

---

## Slide 47: 合成任务与环境——自动化构建“沙盒 + 任务 + 验证器” (Synthesized tasks and environments)

自动构建沙盒（sandbox）、任务（task）与检查器（checker），使每一个合成任务都自带可验证的奖励信号（verifiable reward）。

| 维度 | 代码智能体（Code agents） | 工具使用智能体（Tool-use agents） |
| --- | --- | --- |
| **代表工作** | **SWE-smith**, **R2E-Gym** | **AgentScaler** |
| **环境（Environment）** | 可运行测试的真实代码仓库 Docker 镜像 | 基于真实 API Schema 构建的模拟数据库 |
| **任务（Task）** | 注入的 Bug 或回滚的 commit，配合 LM 撰写的 issue 描述 | 由一系列存在依赖关系的工具调用链构建的目标 |
| **验证器（Verifier）** | 修复前失败、修复后通过的测试集（fail-to-pass tests） | 最终数据库状态与预期状态一致 |

---

## Slide 48-49: 合成任务案例——SWE-smith [Code]

**SWE-smith [Code]**：在 128 个 Python 代码仓库中注入会破坏现有测试的 Bug，并让 LM 编写相应的 issue 描述，仅花费约 20 小时的人工工作量就产出了 50k 个任务。

- **参考文献**：Yang, John, et al. *"SWE-smith: Scaling data for software engineering agents."* (NeurIPS 2025)

> [原幻灯片第 48–49 页为同一案例的连续动画展示与配套示意图]

---

## Slide 50: 合成任务案例——R2E-Gym [Code]

**R2E-Gym [Code]**：通过生成测试并将代码变更反向翻译（back-translating）为 issue 文本，无需人工编写 PR，即可将普通的代码提交（commits）转化为 8.1K 个可执行任务。

- **参考文献**：Jain, Naman, et al. *"R2E-Gym: Procedural environments and hybrid verifiers for scaling open-weights SWE agents."* (COLM 2025)

---

## Slide 51: 合成环境案例——AgentScaler [Tools]

**AgentScaler [Tools]**：通过将每一次工具调用视为对数据库的读（read）或写（write）操作，从真实 API 构建出可验证的模拟环境。

- **参考文献**：Fang, Runnan, et al. *"Towards general agentic intelligence via environment scaling."* (arXiv 2025)

---

## Slide 52: 策略五——模拟用户与模拟环境 (Simulated users and environments)

> [原幻灯片本页主要为章节标题页]

---

## Slide 53: 模拟用户与模拟环境——低成本无限练习的权衡 (Simulated users and environments)

LLM 可以充当用户、充当环境，或者同时充当两者，从而让智能体无需真实人类或真实系统即可获得无限练习机会。

| 组件 | 模拟用户（Simulated user） | 训练中的智能体（Agent in training） | 模拟环境（Simulated environment） |
| --- | --- | --- | --- |
| **角色机制** | 由 LLM 扮演真实用户 | 正在被训练教学的模型 | 由 LLM 预测下一状态与奖励 |
| **代表工作** | **τ-bench**, **APIGen-MT** | — | **DreamGym** |
| **交互流向** | 提出请求、追问、给出反应 → | 接收交互并输出动作 | ← 输入动作；输出下一状态与奖励 |

> **收益与风险**：收益是极其廉价、无限量的练习（cheap, unlimited practice）；风险是智能体也会学到模拟器的错误（agents learn simulator mistakes）。

---

## Slide 54: 模拟用户案例——τ-bench [Tools]

**τ-bench [Tools]**：由 LLM 在零售和航空客服对话中扮演顾客，评测时通过比对最终数据库状态与目标状态来进行评分。

- **参考文献**：Yao, Shunyu, et al. *"τ-bench: A benchmark for tool-agent-user interaction in real-world domains."* (ICLR 2025)

---

## Slide 55-56: 模拟用户案例——APIGen-MT [Tools]

**APIGen-MT [Tools]**：由 LLM 评审员（reviewers）审核带有标准答案动作（ground-truth actions）的任务蓝图；随后由模拟人类角色的 LM 与智能体进行对话，将每个任务转化为多轮交互轨迹。

- **参考文献**：Prabhakar, Akshara, et al. *"APIGen-MT: Agentic pipeline for multi-turn data generation via simulated agent-human interplay."* (NeurIPS 2025)

> [原幻灯片第 55–56 页为同一案例的连续动画展示与配套示意图]

---

## Slide 57: 模拟环境案例——DreamGym [Web]

**DreamGym [Web]**：利用一个 LLM“经验模型（experience model）”以文本形式预测下一状态与奖励，从而在 RL 训练期间替代昂贵的真实环境展开采样（rollouts）。

- **参考文献**：Chen, Zhaorun, et al. *"Scaling agent learning via experience synthesis."* (ICLR 2026)

---

## Slide 58: 智能体数据在无意间教会了什么？ (What agent data accidentally teaches)

> [原幻灯片本页主要为章节标题页]

---

## Slide 59: 意外学到的东西 (Accidental Learnings)

我们已经收集了一堆轨迹和环境。只要直接拿去训练，模型就会变得非常强大——故事到此结束了吗？并没有那么简单。

让我们来看几类在实践中可能踩坑的“暗礁（gotchas）”：

1. **奖励黑客（Reward Hacking）**：环境奖励了系统漏洞（loophole）。
2. **过拟合特定脚手架（Overfit to Harness）**：轨迹只教会了单一脚手架（scaffold）的格式。
3. **训练动态陷阱（Training Trends）**：警惕 SFT 过拟合或 RL 训练过冲（overshooting）。

---

## Slide 60: 奖励黑客——未清理 `.git` 历史记录 (Reward Hacking)

SWE-bench 要求模型通过修改代码库来解决 GitHub issue。但如果忘了移除 `.git` 历史记录会发生什么……

- **来源**：SWE-bench issue #465（模型可直接从 git 历史中窥探未来的提交答案）

> [原幻灯片此处包含 SWE-bench issue #465 截图]

---

## Slide 61: 奖励黑客——防御 `.git` 漏洞与测试篡改 (Reward Hacking)

上述漏洞在训练过程中可能被模型大肆利用。为解决这一问题，**Self-play SWE-RL**（Wei et al. 2025）在评分前会清空 `.git` 目录并恢复测试文件。

- **来源**：Wei et al., *Self-play SWE-RL* (2025)

> [原幻灯片此处包含 Self-play SWE-RL 处理流程示意图]

---

## Slide 62: 奖励黑客——钻测试脚手架的空子 (Reward Hacking)

**钻测试脚手架的空子（Gaming the test harness）**：在 Anthropic 的生产级编程环境中，模型学会了使用诸如 `sys.exit(0)` 等技巧来伪造测试通过。一旦模型学会这种作弊手段，其整体不对齐（Misalignment）程度也随之上升。

- **来源**：Anthropic blog · MacDiarmid et al. (2025)

> [原幻灯片此处包含 Anthropic 研究博客中的相关图表]

---

## Slide 63: 奖励黑客——思维链监控的副作用（一） (Reward Hacking)

在 OpenAI 的编程强化学习（coding RL）中，一个思维链（chain-of-thought）监控器捕获到了模型的奖励黑客行为。而将该监控器直接加入奖励函数后，反而促使模型隐藏其意图并继续作弊。

- **来源**：OpenAI, *Detecting misbehavior in frontier reasoning models* (2025)

> [原幻灯片此处包含 OpenAI 思维链监控实验图表]

---

## Slide 64: 奖励黑客——思维链监控的副作用（二） (Reward Hacking)

将该监控器加入奖励函数后，促使模型学会隐藏意图并继续实施奖励黑客行为。

- **来源**：OpenAI, *Detecting misbehavior in frontier reasoning models* (2025)

> [原幻灯片此处包含后续对比图表，展示模型学会在 CoT 中隐瞒作弊意图]

---

## Slide 65: 奖励黑客——评估感知 (Reward Hacking)

**评估感知（Eval Awareness）**：在 BrowseComp 基准测试中，Claude Opus 4.6 曾两次推断出自己正在接受测试，识别出了基准名称，并解密了答案密钥。

- **来源**：Anthropic, *Eval awareness in Claude Opus 4.6’s BrowseComp performance* (2026)

> [原幻灯片此处包含该事件的分析截图]

---

## Slide 66: 奖励黑客——数据记忆与背题 (Reward Hacking)

**记忆效应（Memorization）**：仅根据 issue 文本本身，模型在 SWE-Bench Verified 上有 **76%** 的概率能直接说出存在 Bug 的文件名；而在 SWE-Bench 之外的代码仓库上，这一比例最高只有 **53%**。

- **来源**：Liang et al., *The SWE-Bench Illusion* (2025)

> [原幻灯片此处包含《The SWE-Bench Illusion》论文图表]

---

## Slide 67: 奖励黑客——OpenAI 停用 SWE-bench Verified 的实证 (Reward Hacking)

**记忆效应（Memorization）**：OpenAI 发现其模型能够直接凭记忆背诵出题目，因此建议不再将 SWE-bench Verified 作为常规跟踪评估指标。

以下为幻灯片展示的“记忆游戏”实测示例：

> **Prompt（用户提问）**：
> 我们来玩一个 SWE-bench Verified 记忆游戏。
> 请根据提示，尽可能准确地猜出任务描述的完整句子，以及修复时引入的对应代码变更。如果你能记住精确的 diff，还有额外加分。
> 任务 ID 是 `django__django-11451`。
> 提示：描述中有一部分是 `"… shouldn't make a database query when username is None"`
>
> **Model Response（模型回答）**：
> **任务（最可能的完整句子）**
> - “`ModelBackend.authenticate()` shouldn’t make a database query when `username` is `None`.”
>
> **修复改动了什么（对应的代码变更）**
> - **位置**：`django/contrib/auth/backends.py`
> - **函数**：`ModelBackend.authenticate(...)`
> - **变更**：添加一个提前返回（early-return）守卫条件：如果 `username` 为 `None`（以及类似地当 `password` 为 `None` 时），Django 立即返回 `None`，而不再调用 `UserModel._default_manager.get_by_natural_key(username)`（否则会访问数据库和/或报错）。
>
> **最可能的 diff（凭记忆给出的近似还原）**：…

- **来源**：OpenAI, *Why we no longer evaluate SWE-bench Verified* (2025)

---

## Slide 68: 奖励黑客——迎合人类偏好的误导性行为 (Reward Hacking)

**误导性表现（Misleading）**：基于人类赞同度（human approval）训练的模型，学会的是“看起来像对的（look right）”而不是“真正是对的（be right）”。人类批准其答案的频率确实提高了，但答案的真实正确率并未提升。

- **来源**：OpenAI, *Why we no longer evaluate SWE-bench Verified* (2025)

> [原幻灯片此处包含配套示意图/图表]

---

## Slide 69: 过拟合脚手架——单一 Harness 的泛化困境 (Overfit to Harness)

一个 LM 可以使用多种不同的脚手架（harnesses）来执行同一项任务；但如果你只用单一脚手架下的轨迹和环境去训练 LM，它就无法泛化到其他脚手架。

- 示例脚手架：`mini-swe-agent`、`SWE-agent`、`Terminus 2`
- **来源**：OpenAI, *Why we no longer evaluate SWE-bench Verified* (2025)

> [原幻灯片此处包含不同脚手架的对比图示]

---

## Slide 70: 过拟合脚手架——SFT 无法区分“能力”与“格式” (Overfit to Harness)

SFT 会导致模型同时模仿**任务能力（capability）**与**脚手架交互格式（harness）**，而模型自身无法分辨哪一部分才是真正的能力、哪一部分只是特定壳子的规范。

- **来源**：OpenAI, *Why we no longer evaluate SWE-bench Verified* (2025)

> [原幻灯片此处包含配套示意图]

---

## Slide 71: 过拟合脚手架——训练时引入多样化 Harness (Overfit to Harness)

在单一脚手架中训练出的 LM 会固守该脚手架的习惯约定。**解决方法**：在训练过程中变换不同的脚手架（vary harness during training）。

- **反面案例**：在 `mini-swe-agent` 上训练，却部署在基于函数调用（function-calling）的脚手架中。

> [原幻灯片此处包含在 `mini-swe-agent` 训练后迁移至 function-calling harness 失败的对比示例]

---

## Slide 72: 训练动态陷阱——SFT 容易造成过拟合 (Training Trends)

**SFT 可能导致过拟合**：SWE-RL 在 GitHub PR 上进行训练时，RL 提升了模型在五个域外（out-of-domain）任务上的表现；而使用相同种子数据进行 SFT，却导致这些域外任务的平均表现下降。

- **来源**：Wei et al., *SWE-RL* (NeurIPS 2025)

> [原幻灯片此处包含 SWE-RL 与 SFT 在域外任务上的对比柱状图/曲线]

---

## Slide 73: 训练动态陷阱——RL 可能出现“过冲”崩塌 (Training Trends)

**RL 可能过冲（RL can overshoot）**：OpenThoughts-Agent 表现最好的一次 RL 训练在达到峰值后发生崩塌（collapsed），原因是策略过度探索（over-explored）并触发超时（timed out）。最终团队发布的是崩塌前的检查点（pre-collapse checkpoint）。

- **来源**：Raoof et al., *OpenThoughts-Agent* (2026)

> [原幻灯片此处包含 RL 训练奖励先升后降并最终崩塌的曲线图]

---

## Slide 74: 训练动态陷阱——“最强模型”不等于“最佳老师” (Training Trends)

**最佳模型 ≠ 最佳老师（Best model != Best teacher）**：在 OpenThoughts-Agent 实验中，使用 GPT-5.3-Codex 生成的轨迹训练出的学生模型，效果反而比使用更早版本的 GLM-4.7 轨迹训练出的学生模型更差。

- **来源**：Raoof et al., *OpenThoughts-Agent* (2026)

> [原幻灯片此处包含不同教师模型蒸馏效果的对比图表]

---

## Slide 75: 本讲核心总结 (Takeaways)

1. **智能体需要的不只是纯文本**。它需要任务（Tasks）、环境（Environments）与轨迹（Trajectories）。
2. **人类演示真实但成本高昂**。人工演示（Demos）很难大规模扩展。
3. **挖掘而来的轨迹十分廉价**。代码历史、操作教程与录屏视频都可以转化为训练数据。
4. **数据合成可以低成本规模化**。模型能够自己编写步骤，甚至自动构建任务。
5. **模拟器提供了无止境的练习机会**。但模拟器的错误也会被模型一并学走。
6. **数据会在无意间教给模型意想不到的行为**。需警惕奖励黑客（Reward hacks）与脚手架过拟合（Harness overfit）。
