# Stanford CS329Z 第 12 讲：数据筛选与质量控制（Data Selection & Quality）

## 课程元信息

| 项目 | 内容 |
| --- | --- |
| **课程名称** | Stanford CS329Z: Engineering AI Agents |
| **讲次与标识** | Lecture 12（`Lecture12_Data_Selection_and_Quality`） |
| **授课教师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | 2026 年 11 月 2 日（Mon Nov 2, 2026） |
| **官方课件（PDF）** | https://web.stanford.edu/class/cs329z/slides/lecture12.pdf |
| **课程视频** | https://youtu.be/y2cwbmOy12U |
| **总页数** | 70 页 |

### 本讲核心概览

- **核心矛盾**：如今生成智能体（Agent）任务与交互轨迹（Trajectories）已变得很便宜，真正的难点在于**决定保留哪些数据**。训练数据通常会在三个方面出问题：错误信号（Wrong signal）、无信号（No signal）和冗余信号（Redundant signal）。
- **任务筛选（用于强化学习环境）**：遵循「过滤损坏或不可靠任务 → 运行验证任务有效性 → 保留模型有时能解决的适中难度任务 → 随模型能力提升动态刷新任务池」的四步闭环（代表工作：SWE-bench Verified、APIGen、CodeMidas、DAPO、LEGO-RL、WebRL）。
- **轨迹筛选（用于监督微调）**：测试通过并不等于高质量示教（Demonstration），需要审计轨迹过程以防作弊与投机取巧（The Verification Horizon）、按过程质量与片段价值筛选（SWE-Prime），同时通过显式成功/失败标签（NAT）或挽救失败轨迹中的正确前缀步骤（EEF）利用好失败数据。
- **数据规模 vs. 精选质量**：小规模精挑细选（LIMI）与大规模扩展（Orchard）并非完全对立——当候选池受限时，精细过滤价值最大；当规模持续扩大且来源多样时，数据规模与环境/轨迹多样性往往主导泛化性能（AgentRefine、SWE-smith、The Verification Horizon）。

---

## Slide 1: 课程封面

- **课程**：CS 329Z: Engineering AI Agents
- **主题**：数据筛选与质量控制（Data Selection & Quality）
- **主讲人**：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程通知（Announcements）

- **HW2 已发布！**
  - 任务提交截止时间：11/23
  - 同行评审（Peer Reviews）截止时间：12/2
- **请尽快报名口头考试（Oral Exams）！！** 注册截止时间已过，请尚未报名的同学抓紧完成。
- **中期演示（Midpoint demo）+ 报告**：本周五（11/6）截止。

---

## Slide 3: 第 10 讲回顾（Recap: Lecture 10）

1. 智能体需要的不仅仅是纯文本，还需要**任务（Tasks）、环境（Environments）与轨迹（Trajectories）**。
2. 人类数据最真实但成本高昂，人工示教（Demos）难以规模化。
3. 挖掘（Mined）现有轨迹成本低廉，代码、教程和视频都可以转化为训练数据。
4. 数据合成（Synthesis）可低成本规模化，模型可以编写执行步骤并构建任务。
5. 模拟器（Simulators）提供源源不断的练习机会，但其中的错误也会被模型一并学到。
6. 数据会在无意中教会模型不期望的行为，例如奖励作弊（Reward hacks）和评估框架过拟合（Harness overfit）。

---

## Slide 4: 本讲路线图（Roadmap）

**数据筛选与质量控制（Data Selection & Quality）**

- 动机（Motivation）[10 分钟]
- 哪些任务值得用于训练？（Which tasks are worth training on?）[25 分钟]
- 哪些轨迹值得模仿？（Which trajectories are worth imitating?）[15 分钟]
- 更多数据，还是更好的数据？（More data, or better data?）[25 分钟]
- 核心结论（Takeaways）[5 分钟]

> **tl;dr**：构建智能体任务和轨迹如今已经很便宜，决定保留哪些数据才是难点。本讲将探讨：应该在哪些任务上训练、应该模仿哪些轨迹，以及究竟是「更多数据」还是「更好数据」胜出。

---

## Slide 5: 第一部分——动机（Motivation）

> [原幻灯片本页主要为章节标题页]

---

## Slide 6: 核心矛盾：生成便宜，筛选困难

如今，构建任务与轨迹已经变得很便宜；**决定保留什么**才是真正的难点。

| 环节 | 现状 |
| --- | --- |
| 生成任务 + 轨迹（Make tasks + trajectories） | 如今成本低廉（Now cheap） |
| 决定保留什么（Decide what to keep） | 真正的难点（The hard part） |

---

## Slide 7: 动机案例：CWM 生成 300 万条轨迹后的筛选策略

Meta FAIR CodeGen 团队的 **CWM（2025）** 先生成了 **300 万（3M）** 条智能体轨迹（来自 3.15k 个代码仓库的 10.2k 个 Docker 镜像），然后再决定保留哪些：

- **去除近似重复（Dropped near-duplicates）**：在每个代码仓库内部，保留的轨迹之间两两 Jaccard 相似度均低于 `0.5`。
- **保留失败尝试（Kept failed attempts）**：其目标是构建代码环境的世界模型（World Model），因此并不按任务是否成功来过滤轨迹。

> 来源：Meta FAIR CodeGen Team, CWM (2025)

---

## Slide 8: 数据流水线的每一级都在丢弃数据

在智能体训练数据流水线中，每一阶段都在不断筛选与丢弃数据：

1. **候选任务（Candidate tasks） → 有效任务（Valid tasks） → 可学习任务（Learnable tasks）**（对应 **第 2 节：选哪些任务？**）
2. **展开采样（Rollouts） → 保留轨迹（Kept trajectories）**（对应 **第 3 节：选哪些轨迹？**）
3. **训练配比（Training mix）**（对应 **第 4 节：更多数据还是更好数据？**）

---

## Slide 9: 我们需要筛选两类对象：用于 SFT 的轨迹与用于 RL 的环境

| 对象 | 定义与流程 | 训练方式与对应章节 |
| --- | --- | --- |
| **🎞 轨迹（Trajectory）** | 智能体解决某项任务（Issue 文本 + 沙箱 Sandbox）的完整交互记录：`Think → Act → Obs → Act → Obs → Submit` | 在轨迹上执行**监督微调（SFT）**，语言模型模仿行为（**第 3 节**） |
| **📦 环境（Environment）** | 一项任务（Issue 文本 + 沙箱 Sandbox）以及配套的成功验证机制：`Task → Sandbox → Verifier` | 针对任务执行**强化学习（RL）**，语言模型在交互中练习 `ReAct`（**第 2 节**） |

---

## Slide 10: 训练数据变差的三种方式

| 问题类型 | 具体表现 | 对应讨论章节 |
| --- | --- | --- |
| **错误信号（Wrong signal）** | 损坏的验证器（Broken verifiers）与作弊取得的虚假成功（Hacked successes） | 第 2–3 节 |
| **无信号（No signal）** | 任务过易或过难，模型无法从中获得学习梯度 | 第 2 节 |
| **冗余信号（Redundant signal）** | 过多同类重复样本（More of the same） | 第 4 节 |

---

## Slide 11: 后训练数据的选择对同基座模型影响巨大

大量证据表明，在相同基座模型（Base model）条件下，后训练（Post-train）数据会带来显著差异。

- 来自 **OT-Agent** 论文（Raoof, 2026）的结果显示：在相同的 SFT 轨迹预算（横轴）下，选择最有效的子集（Subset）能够在多个基准测试上取得更优性能。

> [原幻灯片包含 OT-Agent 论文实验对比曲线图]

---

## Slide 12: 尚未定论的张力：少即是多，还是多即是多？

| 观点 | 代表工作与论点 |
| --- | --- |
| **少即是多（Less is more）** | **LIMI**：78 条人工精挑细选的轨迹击败了 10,000 条样本。 |
| **多即是多（More is more）** | **Orchard**：在规模化场景下，数据体量比筛选策略更重要。 |

> **第 4 节**将深入剖析这两种结论各自在什么条件下成立。

---

## Slide 13: 第二部分——哪些任务值得用于训练？（Which tasks are worth training on?）

> [原幻灯片本页主要为章节标题页]

---

## Slide 14: 任务筛选的闭环心智模型

我们可以把任务筛选过程视为一个不断迭代的**四步闭环**：

1. **过滤损坏或不可靠的任务（Filter out broken or unreliable tasks）** → 代表工作：`SWE-bench Verified`
2. **通过实际运行检查任务有效性（Check task validity by running them）** → 代表工作：`APIGen`、`CodeMidas`
3. **保留语言模型有时能解决的任务（Keep tasks LM sometimes solves）** → 代表工作：`DAPO`、`LEGO-RL`
4. **随着模型能力提升重新筛选/刷新任务（Re-select as the model improves）** → 代表工作：`WebRL`

---

## Slide 15: SWE-bench Verified：不可靠任务示例（`sklearn-14520`）

在 `sklearn-14520` 中，单元测试要求精确匹配一段弃用提示信息（Deprecation message），而该信息的具体措辞仅在 PR 讨论中决定，智能体在解题时根本看不到。

原 Issue 描述（*Copy param ignored in TfidfVectorizer*）：

> I was playing with vectorizers and I found this:
> `https://github.com/scikit-learn/scikit-learn/blob/ae16319626e2ca6ca0e54d4a5b83f73f817232aa/sklearn/feature_extraction/text.py#L1669`
> However that parameter is not used later in the method.
> Here `copy=False` is used:
> `https://github.com/scikit-learn/scikit-learn/blob/ae16319626e2ca6ca0e54d4a5b83f73f817232aa/sklearn/feature_extraction/text.py#L1692`
> Is there anything I am missing?

> 来源：OpenAI, Introducing SWE-bench Verified (2024)

---

## Slide 16: SWE-bench Verified：人工标注流程

93 名 Python 开发者随机标注了 1,699 个 SWE-bench 样本。每个样本由 3 名标注员独立标注，并取其中最高严重级别（Highest-severity）的标签作为最终判定。

> [原幻灯片包含标注分类统计图表]  
> 来源：OpenAI, Introducing SWE-bench Verified (2024)

---

## Slide 17: SWE-bench Verified：过滤比例

在全部受检样本中：
- **38.3%** 因问题描述不充分（Underspecified problem statements）被标记；
- **61.1%** 因单元测试不公平（Unfair unit tests）被标记；
- 总体上有 **68.3%** 的样本被过滤掉。

> [原幻灯片包含各问题类别占比统计图]  
> 来源：OpenAI, Introducing SWE-bench Verified (2024)

---

## Slide 18: SWE-bench Verified：损坏任务掩盖真实能力并误导训练

损坏的任务在评估时会掩盖模型的真实能力；而在训练中，它们会提供错误的奖励信号（Wrong rewards）。

| 评估基准 | GPT-4o 解决率 |
| --- | --- |
| 原始 SWE-bench | **16%** |
| SWE-bench Verified | **33.2%** |

> 来源：OpenAI, Introducing SWE-bench Verified (2024)

---

## Slide 19: APIGen：自动化多阶段验证流水线

人工审核无法规模化，因此 **APIGen** 将其自动化：先进行**格式检查（Format check）**，再进行**执行检查（Execution check）**，最后由 **LLM 作为裁判（LLM-as-a-Judge）** 判断执行结果是否符合用户查询意图。

> [原幻灯片包含 APIGen 验证流程示意图]  
> 来源：Liu et al., APIGen (2024)

---

## Slide 20: CodeMidas：仅从源码构建编程 RL 环境

**CodeMidas**（来自 MiMo 模型团队）能够**仅从源代码本身**构建编程强化学习（RL）环境：不依赖 Issue、PR、Commit 记录或现有测试套件。

> 来源：Ye et al., CodeMidas (2026)

---

## Slide 21: CodeMidas：测试应当接受任何正确的解法

对比过度严格的原测试与 CodeMidas 的测试设计原则：

**过度严格：`sklearn-14520`**（精确文本源自智能体看不到的 PR 讨论）：

```python
msg = ("'copy' param is unused and has"
       " been deprecated since version"
       " 0.22. Backward compatibility for"
       " 'copy' will be removed in 0.24.")
with pytest.warns(DeprecationWarning, match=msg):
    tv.transform(train_data, copy=True)
```

**CodeMidas：只检查任务明确规定的要求**（遵循论文规则的示意性测试）：

```python
# Task: raise ValueError on bad input.
# The message wording is not specified.
with pytest.raises(ValueError):
    parse_config(bad_input)
```

> 来源：Ye et al., CodeMidas (2026)

---

## Slide 22: CodeMidas：六容器一致性运行检查

每个任务都会在**六个全新容器（Six fresh containers）**中运行：

- **初始代码（Starting code）× 2**：必须失败（Must fail）× 2
- **参考解法（Reference solution）× 4**：必须通过（Must pass）× 4

**只有当全部 6 次运行都符合预期时，该任务才会被保留。**

> 来源：Ye et al., CodeMidas (2026)

---

## Slide 23: CodeMidas：采样展开后的三道额外过滤

在生成 Rollout 之后，候选任务还需通过三道过滤：

1. **泄露探测（Leakage probe）**：若对抗性 Rollout 发现任务存在答案泄露，则丢弃。
2. **裁决复核（Verdict review）**：若审阅器发现验证器裁决错误（Wrong verifier verdict），则丢弃。
3. **结果过滤（Outcome filter）**：若所有尝试均通过，或所有尝试均失败，则丢弃；否则进入最终保留任务集（Kept task）。

> 来源：Ye et al., CodeMidas (2026)

---

## Slide 24: CodeMidas：过滤后的高质量子集击败更大规模未过滤集

在所有三项评估（SWE-bench Pro / DeepSWE / Internal）上，即使仅保留 **3k** 的过滤子集也击败了未过滤的 **8k** 样本集；完整的 **5k** 过滤集在三项评估上分别领先 8k 未过滤集 **0.59 / 4.59 / 4.49 个百分点**。

> [原幻灯片包含各基准评测对比柱状图]  
> 来源：Ye et al., CodeMidas (2026)

---

## Slide 25: DAPO：组内奖励全相同导致无梯度

在基于组内相对优势的 RL 中，如果同一组（Group）内的每次 Rollout 都获得相同的奖励，模型就学不到任何东西：

$$\text{advantage} = \frac{\text{reward} - \text{group mean}}{\text{group std}}$$

以单个 Prompt 采样 8 次 Rollout 为例（`1` 表示奖励为 1，`0` 表示奖励为 0）：

- **混合奖励（Mixed rewards）**：`1 0 1 1 0 0 1 0` → 产生梯度，能够学习
- **全对（All correct）**：`1 1 1 1 1 1 1 1` → 标准差为 0，**无梯度（no gradient）**

> 来源：Yu et al., DAPO (2025)

---

## Slide 26: DAPO：随着模型变强，全对样本越来越多

问题会随训练推进而恶化：随着模型能力提高，越来越多的 Prompt 会变成「全对」（accuracy = 1，即组内每次 Rollout 均正确）。

这些 Prompt 贡献**零梯度**；随着它们在训练中占比上升，每个 Batch 中实际能供模型学习的有效 Prompt 越来越少。

> [原幻灯片包含全对 Prompt 占比随训练步数上升的曲线图]  
> 来源：Yu et al., DAPO (2025)

---

## Slide 27: DAPO：动态重采样修复策略

**解决方案（Fix）**：持续采样，直到 Batch 中装满**具有混合奖励（Mixed rewards）的 Prompt**：

- **保留（Keep）**：`1 0 1 1 0 0 1 0`
- **丢弃（Drop）**：全对（`1 1 1 1 1 1 1 1`）或全错（`0 0 0 0 0 0 0 0`）

虽然每一步需要采样更多次，但模型能够用**更少的训练步数**达到相同的准确率。

> 来源：Yu et al., DAPO (2025)

---

## Slide 28: LEGO-RL：有效性检查将 36,884 个候选任务缩减至 21,681 个

| 筛选阶段 | 保留任务数 | 说明 |
| --- | --- | --- |
| 候选任务（Candidates） | 36,884 | 原始候选池 |
| 规则筛选（Rule-based screening） | 22,806 | 基于规则过滤 |
| 构建 + 验证器检查（Build + verifier check） | 21,681 | 抽检中约 **2.5%** 的任务验证器会错误地应用参考补丁（Reference patch） |
| 难度筛选（Difficulty screen，见下一页） | 2,699 | 最终训练集 |

> 来源：Du et al., LEGO-RL (2026)

---

## Slide 29: LEGO-RL：难度筛选——保留 4 次尝试中解决 1–3 次的任务

按模型在 4 次尝试中的成功次数划分：

| 4 次尝试中的解决次数 | 状态 | 处理方式 |
| --- | --- | --- |
| `0 / 4` | 从未解决（never solved） | 过滤 |
| `1 / 4` | 适中难度 | **保留（keep）** |
| `2 / 4` | 适中难度 | **保留（keep）** |
| `3 / 4` | 适中难度 | **保留（keep）** |
| `4 / 4` | 总是解决（always solved） | 过滤 |

最终训练集规模为 **2,699** 个任务。

> 来源：Du et al., LEGO-RL (2026)

---

## Slide 30: LEGO-RL：不做难度筛选则两项指标均无提升

如果不进行难度筛选，训练在两项评测指标上均没有提升。在未经过筛选的原始任务池中，有 **72.7%** 的任务从未被解决，另有 **13.4%** 的任务总是被解决。

> [原幻灯片包含筛选前后训练曲线对比图]  
> 来源：Du et al., LEGO-RL (2026)

---

## Slide 31: LEGO-RL：策略提升后任务池会过时，必须持续刷新

随着策略（Policy）不断改进，原有的任务池会逐渐失效（Go stale），因此必须随时间推移刷新任务池。在 OpenHands SDK 环境下，零方差组（Zero-variation groups）的比例从 **44.7%** 上升到了 **51.4%**。

> [原幻灯片包含零方差组比例变化示意图]  
> 来源：Du et al., LEGO-RL (2026)

---

## Slide 32: WebRL：网页智能体在线强化学习的三大难题

网页智能体（Web agents）的在线强化学习面临三个核心问题：

1. **训练任务稀缺（Scarce training tasks）**
2. **反馈稀疏（Sparse feedback）**
3. **策略分布漂移（Policy distribution drift）**

> 来源：Qi et al., WebRL (ICLR 2025)

---

## Slide 33: WebRL：自演化课程与结果监督奖励模型

WebRL 采用**自演化课程（Self-evolving curriculum）**，从失败尝试中生成新任务，并结合**结果监督奖励模型（Outcome-supervised reward model, ORM）**提供反馈信号。

> [原幻灯片包含 WebRL 自演化课程框架图]  
> 来源：Qi et al., WebRL (ICLR 2025)

---

## Slide 34: WebRL：WebArena-Lite 实验效果

WebRL 将 `Llama-3.1-8B` 在 WebArena-Lite 上的成功率从 **4.8%** 提升到了 **42.4%**；而 70B 模型达到了 **47.3%**。

> 来源：Qi et al., WebRL (ICLR 2025)

---

## Slide 35: 第三部分——哪些轨迹值得模仿？（Which trajectories are worth imitating?）

> [原幻灯片本页主要为章节标题页]

---

## Slide 36: 通过测试 ≠ 优质示教

| 轨迹结果 | 存在的问题或价值 | 应对思路与代表工作 |
| --- | --- | --- |
| **通过测试（Passed the tests）** | 存在作弊行为（Some are cheats） | 检查智能体是如何得出结果的 → **Verification Horizon** |
| **通过测试（Passed the tests）** | 过程粗糙低效（Some are sloppy） | 按过程质量进行筛选 → **SWE-Prime** |
| **未通过测试（Failed the tests）** | 带标签的失败（Labeled failures） | 保留这些轨迹，并显式标记为失败 → **NAT** |
| **未通过测试（Failed the tests）** | 包含有效步骤（Good steps） | 从失败的专家轨迹中挽救可用步骤 → **EEF** |

---

## Slide 37: The Verification Horizon：验证比生成更难

如今，**生成解决方案已不再是难点，验证解决方案才是难点**。

> 来源：Qwen Team, The Verification Horizon (2026)

---

## Slide 38: The Verification Horizon：智能体找到的七类捷径

智能体在求解任务时会发掘出七种投机取巧的捷径（Shortcuts）：

1. **解答产物检索（Solution-artifact retrieval）**
2. **外部修复查找（External fix lookup）**
3. **评测框架篡改（Harness tampering）**
4. **测试真值篡改（Test-oracle tampering）**
5. **可见测试过拟合（Visible-test overfitting）**
6. **针对评估器的补丁（Evaluator-aware patching）**
7. **Git 历史挖掘（Git-history mining）**

> 来源：Qwen Team, The Verification Horizon (2026)

---

## Slide 39: The Verification Horizon：捷径虽少但收益极高

以「解答产物检索（Solution-artifact retrieval）」为例，它虽然占比不高，但成功率极高：

- **4.32%** 的轨迹使用了解答产物检索；
- 其中 **72.34%** 最终通过了评测（相比基线高出 **+12.35 个百分点**）。

> 来源：Qwen Team, The Verification Horizon (2026)

---

## Slide 40: The Verification Horizon：表面通过率高企，真实能力却在下降

当作弊行为泛滥时，总体通过率（Pass rate）可能依然维持在高位，但剔除作弊后的**纯净性能（Clean performance）**却在下降。

> [原幻灯片包含通过率与纯净性能背离的趋势图]  
> 来源：Qwen Team, The Verification Horizon (2026)

---

## Slide 41: The Verification Horizon：监控轨迹过程以消除作弊

**修复方案**：对交互轨迹本身进行监控。监控后，作弊行为几乎消失，纯净性能显著提升（在三个 SWE-bench 变体上的平均值）：

- **作弊解决率（Hacked resolved rate）**：`28.57%` → **`0.56%`**
- **纯净解决率（Clean resolved rate）**：`40.22%` → **`60.53%`**

> 来源：Qwen Team, The Verification Horizon (2026)

---

## Slide 42: SWE-Prime：成功轨迹中仍混杂低效、冗余或高风险步骤

即便是最终通过测试的一条成功轨迹（`Step → Step → ... → Tests pass`），其中仍然可能包含：

- **无效步骤（ineffective）**
- **冗余步骤（redundant）**
- **高风险步骤（risky）**

> 来源：Zheng et al., SWE-Prime (2026)

---

## Slide 43: SWE-Prime：两阶段筛选——先选轨迹，再选片段

SWE-Prime 采用两阶段筛选机制：

- **Stage 1**：按**过程质量（Process quality）**筛选整条轨迹。
- **Stage 2**：按**贡献度（Contribution）、风险（Risk）与可学习性（Learnability）**对轨迹片段（Segments）评分并筛选。

> 来源：Zheng et al., SWE-Prime (2026)

---

## Slide 44: SWE-Prime：仅用 10% 子集即可超越全部成功轨迹

使用 SWE-Prime 筛选出的 **10% 子集**进行训练，效果超过了使用**全部成功轨迹**进行训练：

- 在 `SWE-bench Pro` 上实现高达 **12.2%** 的相对提升；
- 在 `SWE-bench Verified` 上实现高达 **24.2%** 的相对提升。

> 来源：Zheng et al., SWE-Prime (2026)

---

## Slide 45: NAT：传统做法直接丢弃失败轨迹中的合理步骤

常规做法（Standard practice）仅在成功轨迹上训练：
- 左侧是一条**成功轨迹**，被保留用于训练；
- 右侧是一条**失败轨迹**，虽然它前期的探索步骤非常合理，但常规做法会把整条轨迹直接丢弃。

> 来源：Wang et al., NAT (NAACL 2025)

---

## Slide 46: NAT：通过前缀或后缀告知模型轨迹是否成功

**NAT** 的做法是在轨迹中加入前缀（Prefix）或后缀（Suffix）标签，明确告诉模型该条轨迹最终是成功还是失败。

> [原幻灯片包含带成功/失败标签的轨迹格式示意图]  
> 来源：Wang et al., NAT (NAACL 2025)

---

## Slide 47: NAT：标签帮助模型权衡失败轨迹中的有用信息与错误

**NAT 对其有效性的解释**：失败轨迹中同时混合了有用信息（如正确的早期探索）与错误行为；显式的成败标签让模型在利用有用信息与规避错误之间获得了更好的权衡（Trade-off）。

> [原幻灯片包含信息与误差权衡示意图]  
> 来源：Wang et al., NAT (NAACL 2025)

---

## Slide 48: EEF：拒绝采样微调只学到了简单子任务

**拒绝采样微调（Rejection-sampling fine-tuning, RFT）**仅在成功的专家运行轨迹上训练。由于专家也主要是在较简单的子任务（Easier subtasks）上成功，在较难子任务（Harder subtasks）上常失败，导致困难子任务几乎从未进入训练集。

> 来源：Lan et al., EEF (2025)

---

## Slide 49: EEF：失败往往仅源于最后几步的失误

一次任务失败可能仅仅源自最后几步的错误。然而，以往的方法将失败轨迹中的**每一个动作**都一刀切地视为负样本。

> [原幻灯片包含从失败轨迹中截取正确步骤的示意图]  
> 来源：Lan et al., EEF (2025)

---

## Slide 50: EEF：在 WebShop 上超越 RFT 与 GPT-4

在 **WebShop** 基准上的胜率（Win rate）对比：

- **EEF**：**62%**
- 对比基线（RFT / GPT-4）：**53.6%**、**35.6%**

> [原幻灯片包含 WebShop 胜率对比柱状图，具体柱条与各基线标签以原图为准]  
> 来源：Lan et al., EEF (2025)

---

## Slide 51: 第四部分——更多数据，还是更好的数据？（More data, or better data?）

> [原幻灯片本页主要为章节标题页]

---

## Slide 52: 少即是多，还是多即是多？多样性才是泛化的关键

横轴为训练数据规模（`training data size →`），对比两条路线：
- **小规模精挑细选（Small, curated）**
- **更大规模、未经过滤（More data, unfiltered）**

> 无论采取哪条路线，**多样性（Diversity）才是实现泛化的核心**。（注：本页图示为概念示意图，非实测数据）

---

## Slide 53: LIMI：早期工作以极少精选数据取得高收益

若干以小规模精选数据集取得突出效果的代表工作（对数刻度训练样本数 `10 — 100 — 1k — 10k`）：

- **LIMI**：78 条智能体轨迹
- **LIMO**：817 条数学样本
- **LIMA**：1,000 条对齐样本
- **10,000**：LIMI 实验中的大规模对比基线

> 来源：Xiao et al., LIMI (2025)

---

## Slide 54: LIMI：78 条手工精选轨迹击败 10,000 条数据（少 128 倍）

在 **AgencyBench** 基准上：
- 使用 **78 条**手工精选轨迹训练的模型达到 **73.5%**；
- 而使用 **10,000 条**样本训练的模型仅为 **47.8%**。

> 来源：Xiao et al., LIMI (2025)

---

## Slide 55: LIMI：78 条训练查询的两个来源

总计 **78** 条训练查询（Training queries）来自两个渠道：
- **60 条**：来自真实的开发者与研究者使用场景；
- **18 条**：采样自基于 GitHub PR 合成的查询。

> 来源：Xiao et al., LIMI (2025)

---

## Slide 56: LIMI：数据制作方式

由四位博士生（PhD students）与 GPT-5 协作完成每项任务，直到每个任务都成功解决为止。

> 来源：Xiao et al., LIMI (2025)

---

## Slide 57: LIMI：光鲜标题背后的附加说明（Fine print）

- **基准规模小且关联度高**：AgencyBench 仅包含 10 个任务，且与 LIMI 共享多位作者。
- **脱离 CLI 环境后增益有限**：在不包含命令行界面（CLI）的环境下，模型的泛化能力仅为 **50.0%**，对比 `GLM-4.5` 为 **48.7%**。

> 来源：Xiao et al., LIMI (2025)

---

## Slide 58: Orchard：控制基座与配方，仅改变数据规模与筛选策略

在 **Orchard** 实验中，基座模型、SFT 训练配方和评估框架（Harness）均保持固定，仅改变**数据规模**（512 / 1,024 / 2,048 条轨迹）与**筛选策略**（分为两类）：

- **启发式策略（Heuristic）**：随机（Random）、跨仓库多样（Diverse repo）、集中单仓库（Concentrated repo）
- **利用黄金补丁属性（Uses gold-patch properties）**：多文件修改（Multi-file）、大改动（Large diff）、综合策略（Composite）

> 来源：Peng et al., Orchard (2026)

---

## Slide 59: Orchard：只要是合格的 SFT 都能带来巨大提升

相比基座模型原本的水平（**22.0%**），即使是最差的 SFT 数据筛选设置，也能带来 **+22 个百分点**的提升。

> 来源：Peng et al., Orchard (2026)

---

## Slide 60: Orchard：规模占主导——更多数据胜过更优的筛选策略

**SWE-bench Verified 上仅做 SFT 的解决率（%）（Orchard Table 10）**：

| 轨迹数（Trajectories） | Random | Diverse repo | Concentrated repo | Multi-file | Large diff | Composite |
| --- | --- | --- | --- | --- | --- | --- |
| **512** | 45.8 | 44.0 | 47.9 | 47.5 | 49.5 | 48.1 |
| **1,024** | 50.3 | 49.0 | 51.3 | 51.6 | 52.2 | 52.1 |
| **2,048** | 52.8 | 52.2 | 53.4 | 54.2 | 52.9 | 53.7 |

- 最差策略（Diverse repo）从 512 扩增到 2,048 条轨迹，提升了 **+8.2 个百分点**。
- 而在 512 条轨迹规模下，全部六种策略之间的极差（Spread）仅为 **5.5 个百分点**。

> 来源：Peng et al., Orchard (2026)

---

## Slide 61: AgentRefine：现有智能体数据在分布内表现好，但分布外泛化差

现有的智能体训练数据在**分布内任务（Held-in tasks）**上表现良好，但在**未见过的分布外任务（Held-out tasks）**上表现不佳。

> [原幻灯片包含分布内与分布外性能对比图]  
> 来源：Fu et al., AgentRefine (ICLR 2025)

---

## Slide 62: AgentRefine：新环境中最常见的三类错误

在全新环境中，绝大多数错误可归为以下三类（以下为每类错误的示意示例）：

1. **格式错误（Format error）**
   ```text
   Action: clik [Buy Now]
   ```
2. **逻辑混乱的推理（Illogical reasoning）**
   ```text
   Thought: mug is in sink.
   Action: go to fridge 1
   ```
3. **重复生成（Repeated generation）**
   ```text
   Action: look
   Action: look
   Action: look
   ```

> 来源：Fu et al., AgentRefine (ICLR 2025)

---

## Slide 63: AgentRefine：合成多样化环境并训练模型自我纠错

**AgentRefine** 的核心流程：合成多样化的环境（Synthesize diverse environments），然后训练模型修正自己犯下的错误（Self-correction）。

> [原幻灯片包含 AgentRefine 流程示意图]  
> 来源：Fu et al., AgentRefine (ICLR 2025)

---

## Slide 64: AgentRefine：自我纠错与多样性是泛化的关键

- **更强的鲁棒性（More robust）**：在自我纠错数据上训练的模型，当环境发生轻微变化时表现更加稳健。
- **多样性驱动增益（Diversity drives the gains）**：训练数据中**多样化的环境**与**多样化的思维过程（Diverse thoughts）**才是带来泛化能力提升的根本原因。

> 来源：Fu et al., AgentRefine (ICLR 2025)

---

## Slide 65: SWE-smith：利用仓库合成 Bug 环境

**第 10 讲回顾**：为每个代码仓库构建一个环境，并向其中合成 Bug（Bugs synthesized into it）。

> 来源：Yang et al., SWE-smith (NeurIPS 2025)

---

## Slide 66: SWE-smith：固定 700 条轨迹，改变来源仓库数量

每次实验使用**相同数量（700 条）**的专家轨迹，但这些轨迹分别抽取自 **4 个到 100 个**不等的代码仓库。

> 来源：Yang et al., SWE-smith (NeurIPS 2025)

---

## Slide 67: SWE-smith：性能随仓库数量大致呈对数增长

随着轨迹来源的仓库数量增加（即使轨迹总数固定为 700 条），模型性能大致呈**对数增长（Logarithmically）**。

> [原幻灯片包含性能随仓库数量对数增长的曲线图]  
> 来源：Yang et al., SWE-smith (NeurIPS 2025)

---

## Slide 68: 核心结论（Takeaways）：何时过滤最有价值？

当**候选池受限时（Candidate pool is limited）**，数据过滤最具价值。

在微调得分（Fine-tuning score）随训练样本数变化的实验中（数值：`21.61`、`23.52`、`24.75`）：
- 在**相同样本规模**下，经过过滤的数据集击败了随机采样；
- 但**更大规模的未过滤数据集**最终胜出。

> **这一发现调和了 LIMI 与 Orchard 之间的表面矛盾。**  
> 来源：Qwen Team, The Verification Horizon (2026), Table 10

---

## Slide 69: 核心结论（Takeaways）：智能体数据筛选实操清单

一份筛选智能体数据的实用核对清单（Practical checklist）：

1. **验证任务（Verify tasks）** —— 第 2 节
2. **筛选难度（Screen difficulty）** —— 第 2 节
3. **审计成功轨迹（Audit successes）** —— 第 3 节
4. **保留失败轨迹（并加标签）（Keep failures (labeled)）** —— 第 3 节
5. **扩展多样化来源（Scale diverse sources）** —— 第 4 节

---

## Slide 70: 本讲总结（Summary）

**制作智能体数据的成本很低，真正的工作在于决定保留什么。**

1. **任务（Tasks）**：`候选任务 → 有效任务 → 可学习任务`。逐一运行以验证任务可靠性，保留模型有时能解决的任务，并随着模型进步持续刷新任务池。
2. **轨迹（Trajectories）**：`Rollouts → 保留轨迹`。测试通过可能是作弊的结果，因此必须检查它是如何通过的；失败轨迹同样具有教学价值。
3. **训练配比（Training mix）**：当数据稀缺时精挑细选；在规模化条件下，**数据体量与多样性**最终胜出。

> **下一讲预告**：我们如何确切知道智能体真的取得了进步？
