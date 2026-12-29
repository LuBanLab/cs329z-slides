# 第九讲：优化（Lecture 09: Optimization）

| 属性 | 内容 |
| :--- | :--- |
| **课程** | Stanford CS329Z: Engineering AI Agents（AI 智能体工程） |
| **讲次与标识** | `Lecture09_Optimization` |
| **课程标题** | Optimization（优化） |
| **讲师** | Diyi Yang, Michael Ryan, John Yang |
| **上课日期** | Wed Oct 21, 2026 |
| **官方 PDF 链接** | https://web.stanford.edu/class/cs329z/slides/lecture09.pdf |
| **课程视频链接** | https://youtu.be/e_m99aR7_3Q |
| **总页数** | 125 页 |

### 本讲核心概览
- **优化的前提条件**：优化 AI 系统需要**数据（Data）**、**系统或模型（System or Model）**与**评估及指标（Evaluation + Metric）**三大支柱，核心价值在于实现特定场景的“最后一公里（Last Mile）”适配，从而提升可靠性、降低成本与延迟并从经验中持续学习。
- **上下文/提示词优化（Context Optimization）**：涵盖少样本优化（Few-shot Optimization，如排序优化、STaR、DSPy 自举推理）与反思式优化（Reflective Optimization，如 OPRO、MIPROv2、TextGrad、GEPA），无需改动模型权重即可快速、高样本效率地提升系统表现。
- **权重优化（Weight Optimization）**：涵盖面向智能体的监督微调（SFT，如 OpenThoughts-Agent、FireAct）、强化学习（RL，对比 PPO 与 GRPO）以及同策略蒸馏（On-Policy Distillation），适合在有充足数据或需将强教师模型蒸馏为更小更便宜学生模型时使用。
- **智能体自主优化（Optimization with Agents）**：探讨智能体作为优化器进行自我改进与自主实验的范式，包括 Darwin Gödel Machine、Meta-Harness 与 Auto-Research，此时评估指标与防作弊控制成为关键。
- **策略选择指南**：对比上下文优化与权重优化的适用场景（如 API 访问限制、样本效率、上下文膨胀、模型指令遵循能力），并介绍两者结合的混合策略（如 BetterTogether）。

---

## Slide 1: CS329Z: Engineering AI Agents — 优化（Optimization）

**CS329Z: Engineering AI Agents**  
**Optimization（优化）**  
讲师：Diyi Yang, Michael Ryan, John Yang

---

## Slide 2: 课程通知（Announcements）

- 下周一将有特邀嘉宾讲座（Guest Lecture）！
- 第二次作业（Homework 2）将于下周一发布。
- 第一次作业（Homework 1）将于下周五截止，期中报告（Midway report）将在再下一周提交。

---

## Slide 3: 快速投票：哪个提示词（Prompt）在 PaLM 2-L-IT 上表现最佳？

| 选项 | 提示词内容 | 准确率 |
| :---: | :--- | :---: |
| **A** | `[Math Problem] Let’s think step by step.`（让我们一步一步思考。） | **71.8%** |
| **B** | `[Math Problem] Take a deep breath and work on this problem step-by-step.`（深吸一口气，一步一步地解决这个问题。） | **80.2%** |
| **C** | `[Math Problem] Let’s combine our numerical command and clear thinking to quickly and accurately decipher the answer.`（让我们结合数学掌控力与清晰思维，快速准确地破解答案。） | **74.5%** |

---

## Slide 4: 优化的核心定位

> 优化（Optimization）使我们能够通过**数据（Data）**和**评估（Evals）**来明确意图，并不断改进我们的系统。  
> 今天我们将拆解常见的优化算法，以及何时使用它们。

---

## Slide 5: 学习目标（Learning Objectives）

- 识别何时应对 AI 系统使用优化。
- 描述各种常见的上下文优化（Context Optimization）与权重优化（Weight Optimization）算法。
- 区分不同优化策略的适用时机。

---

## Slide 6: 本讲大纲（Lecture Overview）

- 优化的条件（Conditions for Optimization）—— 5 分钟
- 上下文优化（Context Optimization）—— 25 分钟
- 权重优化（Weight Optimization）—— 25 分钟
- 基于智能体的优化（Optimization with Agents）—— 10 分钟
- 策略选择（Which Strategy to Use）—— 10 分钟

---

## Slide 7: 第一部分：优化的条件（Conditions for Optimization）

> 导航进度：**Conditions** | Context/Prompt | Weights | Agents | Which to Use?

---

## Slide 8: AI 系统的三大支柱（Three Pillars of AI Systems）

要优化一个 AI 系统，这三大支柱缺一不可：

| 数据（Data） | 系统或模型（System or Model） | 评估与指标（Evaluation + Metric） |
| :--- | :--- | :--- |
| - 训练数据（Training Data）<br>- 轨迹采样（Rollouts）<br>- 示范样本（Demonstrations）<br>- 人类反馈（Human Feedback）<br>- …… | - 语言模型（Language Model）<br>- 复合 AI 系统 / 工作流（Compound AI System / Workflow）<br>- 智能体系统（Agentic System）<br>- …… | - 通过率（Pass Rate）<br>- 精确匹配（Exact Match）<br>- LLM 裁判（LLM-as-a-Judge / LLM Judge）<br>- 成本 / 延迟（Cost / Latency）<br>- …… |

---

## Slide 9: （上下文）优化真的有必要吗？（Is (Context) Optimization Necessary?）

- 我们真的还需要费心思去调提示词吗？
- 模型难道不会随着规模扩大（Scale）而自动变得足够好吗？
- **优化的价值在于“最后一公里（LAST MILE）”适配**：
  - 一旦我们明确了你的具体应用场景，就可以针对该场景进行专门适配。
  - 基础模型提供了一个优秀的通用解决方案，而我们可以针对具体细节进行优化。

- 图片来源：https://msukhareva.substack.com/p/the-last-mile-problem

---

## Slide 10: 何时进行优化（When to Optimize）

- 你拥有适合特定领域的**数据**和**评估（Evals）**。
- 有些需求很难在提示词或系统中完全用文字描述清楚，**示例（Examples）和反馈（Feedback）**能更好地传达这些要求。
- 有时候，恰当的评估能更清晰地传递意图，你可以直接针对评估指标来调优系统。
- 系统包含许多复杂组件，手动调优非常困难。

---

## Slide 11: 优化的收益（Benefits of Optimization）

- **更高的可靠性（Greater reliability）**：减少重复出现的错误，提高跨任务的一致性。
- **领域适配（Domain adaptation）**：提升系统在特定领域任务、工作流和专属要求上的表现。
- **更低的成本与延迟（Lower cost and latency）**：在使用更小的模型、更短的提示词或更少工具调用的同时保持输出质量。
- **从经验中学习（Learning from experience）**：将成功的执行轨迹（Trajectories）和失败反馈转化为持久性的系统改进。
- **强适应性（Adaptability）**：随着模型、工具和任务需求的变化，灵活调整系统行为。

---

## Slide 12: 第二部分：上下文优化（Context Optimization）

> 导航进度：Conditions | **Context/Prompt** | Weights | Agents | Which to Use?

---

## Slide 13: 少样本优化（Fewshot Optimization）

> [原幻灯片本页主要为图示/图片]

---

## Slide 14: 少样本提示（Fewshot Prompting）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2005.14165

---

## Slide 15: 少样本提示顺序优化（Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]）

在训练集上尝试多种不同的提示词（示例）排序，并衡量这如何改变在探测集（Probing Set）上的预测标签分布。有趣的是，我们会忽略探测集上的真实标签（Ground Truth Labels）。

- 图片来源：https://arxiv.org/pdf/2005.14165

---

## Slide 16: 探测集全局熵对比（Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]）

| 高全局熵（High Global Entropy） | 低全局熵（Low Global Entropy） |
| :--- | :--- |
| `the ending is universally panned` → `0` | `the ending is universally panned` → `0` |
| `features multiple endings` → `1` | `features multiple endings` → `0` |
| `quite hard to sit through` → `0` | `quite hard to sit through` → `0` |
| `nice movie` → `1` | `nice movie` → `0` |

---

## Slide 17: 探测集局部熵对比（Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]）

- **高局部熵（High Local Entropy）** vs **低局部熵（Low Local Entropy）**：
  - 在单个探测样本（例如 `"the ending is universally panned"`）上比较标签 `0` 和 `1` 的对数概率（`logprobs`）分布，并在整个探测集上取平均值（Average over probe set）。

---

## Slide 18: 探测集熵指标的效果（Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]）

使用探测集并衡量熵值，能够逼近“神谕排序准确率（Oracle Ordering Accuracy）”（即穷举所有排列以在开发集上找到最佳排序所能达到的上限）。

- 图片来源：https://arxiv.org/pdf/2005.14165

---

## Slide 19: 自举推理（Bootstrap Reasoning）

我们都知道思维链推理（Chain of Thought Reasoning）非常重要……但用于少样本提示（Few-shot）的标注数据通常并不自带推理过程。

- 图片来源：https://arxiv.org/pdf/2201.11903

---

## Slide 20: 自举推理：STaR [Zelikman et al., 2022]

我们可以通过**拒绝采样（Rejection Sampling）**来挖掘出有效的推理轨迹（Reasoning Traces）。

- 图片来源：https://arxiv.org/pdf/2203.14465

---

## Slide 21: 自举推理：DSPy [Khattab et al., 2023]

我们甚至不需要微调（Fine-tune）模型；只需对成功的推理过程进行拒绝采样即可：

- **保留（Keep）**：`输入 (Input)` → `模型 (Model)` → `推理过程 (Reasoning)` + `输出 (Output)` → 经 `评估指标 (Metric)` 验证通过则保留。
- **丢弃（Discard）**：`输入 (Input)` → `模型 (Model)` → `推理过程 (Reasoning)` + `输出 (Output)` → 经 `评估指标 (Metric)` 验证未通过则丢弃。
- 随后在开发集（Devset）上测试不同的组合，以找出表现最佳的少样本示例集合。

---

## Slide 22: 自举推理的效果：DSPy [Khattab et al., 2023]

在训练集上自举生成推理过程和输出，然后进行随机搜索，其效果甚至可能优于直接提供人工编写的推理过程或标准答案（Gold Labels）。

- 图片来源：https://aclanthology.org/2024.emnlp-main.525.pdf
- 表格来源：https://arxiv.org/pdf/2310.03714

---

## Slide 23: 反思式优化（Reflective Optimization）

> [原幻灯片本页主要为图示/图片]

---

## Slide 24: 大语言模型即优化器（Large Language Models as Optimizers [Yang et al., 2024]）

让大语言模型（LLM）查看过去的指令及其对应的性能表现，然后要求 LLM 编写一条新的指令。

- 图片来源：https://arxiv.org/pdf/2309.03409

---

## Slide 25: OPRO 发现的有效策略（Large Language Models as Optimizers [Yang et al., 2024]）

能够自动发现诸如“Take a deep breath…”（深吸一口气……）这样有趣的提示词策略。

- 图片来源：https://arxiv.org/pdf/2309.03409

---

## Slide 26: MIPROv2 [Opsahl-Ong et al., 2024]

1. **自举示范样本（Bootstrap Demonstrations）**：如果程序包含思维链（CoT），则同时自举生成推理过程与输出。
2. **基于反思提议指令（Propose Instructions based on Reflection）**。
3. **搜索指令与示范样本的组合（Search the Combinations of Instructions and Demonstrations）**。

让我们通过一个具体示例来逐步演示！

- 图片来源：https://aclanthology.org/2024.emnlp-main.525.pdf

---

## Slide 27: MIPROv2 第一步：自举少样本生成（Bootstrap Fewshot Generation）

我们多次运行训练样本，收集程序执行成功的轨迹（Traces），并将其用作少样本示范（Few-shot Demonstrations）。

---

## Slide 28-33: MIPROv2 自举少样本生成流程演示（动画分步）

**程序定义（LM Program）**：
```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return ( )
```

**执行与筛选流程**：
1. 将训练输入（Training Input）传入 LM Program。
2. 程序输出物种预测的推理依据与结果（Species Prediction Rationale and Output），并送入评估指标（Metric）打分。
3. **若输出在指标上得分较低，则丢弃该轨迹（Discard the trace）**。
4. **若输出在指标上得分较高，则保留该轨迹（Keep the trace）**。

---

## Slide 34: MIPROv2 自举生成的轨迹示例

```text
petal_length: "1.4",
petal_width: "0.2",
sepal_length: "4.6",
sepal_width: "3.2",
rationale: "Let's think step by step in order to predict
the iris species. We know that the petal length is 1.4 cm,
which is relatively short compared to the other species.
The petal width is 0.2 cm, which is also relatively narrow.
The sepal length is 4.6 cm, which is relatively long, and
the sepal width is 3.2 cm, which is relatively wide. Based
on these characteristics, we can conclude that the iris
species is likely to be setosa.",
answer: "setosa"
. . .
```

---

## Slide 35: MIPROv2 第二步：基于上下文锚定的指令提议（Grounded Instruction Proposal with MIPROv2）

我们收集关于任务的多种细节信息，为负责提议提示词的语言模型（Prompt Proposal LM）提供充足上下文。

---

## Slide 36-38: 基于程序感知的锚定（1. Program-Aware Grounding）

**输入程序代码**：
```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return ( )
```

**生成的程序摘要**：
> 该程序旨在解决的分类任务是根据给定的花瓣（petal）和萼片（sepal）尺寸，将鸢尾花分类为三个物种之一（setosa、versicolour 或 virginica）。程序利用语言模型通过对所提供尺寸的推理来预测所属物种。

---

## Slide 39-40: 基于数据感知的锚定（2. Data-Aware Grounding）

**训练数据表**：

| Sepal Length | Sepal Width (cm) | Petal Length (cm) | Petal Width (cm) | Species |
| :---: | :---: | :---: | :---: | :--- |
| 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 6.3 | 2.3 | 4.4 | 1.3 | Iris-versicolor |
| 5.4 | 3.7 | 1.5 | 0.2 | Iris-setosa |
| 6.9 | 3.1 | 5.1 | 2.3 | Iris-virginica |
| ... | ... | ... | ... | ... |

*(注：原幻灯片表头中拼写为 `Pedal Length (cm)` / `Pedal Width (cm)`。)*

**生成的数据集摘要**：
> 该数据集似乎包含三个类别：setosa、versicolor 和 virginica。每个类别在 `petal_length` 和 `petal_width` 变量上都有明显的分布特征。然而，`sepal_length` 和 `sepal_width` 变量的趋势似乎不那么清晰。此外，`species` 变量与 `answer` 变量重复，因此未能提供太多额外信息。 ---  
> 这样做对吗？我可以如何改进？如果有的话请告诉我。

---

## Slide 41-43: 成功的自举程序轨迹（3. Successful Bootstrapped Program Traces）

**调用示例**：
- `classify_iris(5.1, 3.5, 1.4, 0.2)` → `"versicolor"`
- `classify_iris(5.1, 1.8, 5.9, 3.0)` → `"verginica"` *(注：原片中如此拼写)*

**轨迹详情（`classify_iris(5.1, 1.8, 5.9, 3.0)`）**：
```text
petal_length: 5.1
petal_width: 1.8
sepal_length: 5.9
sepal_width: 3.0
rationale: Let's think step by step to produce the answer. We know that the
petal length of 5.1 is relatively long compared to the setosa species,
which typically has a petal length of around 4.8. The petal width of 1.8 is
also slightly wider than the setosa species, which typically has a petal
width of around 1.5. The sepal length and width are both relatively long
compared to the setosa species. Therefore, based on these characteristics,
we can conclude that the iris is likely to be either a versicolor or
virginica. However, the sepal length of 5.9 and the sepal width of 3.0 are
slightly more characteristic of the virginica species. Therefore, we can
answer: virginia
```

---

## Slide 44: 提示词技巧（4. Prompting Tips）

每次提议时只向模型展示以下提示词技巧中的一条：
- “不要害怕发挥创意（Don’t be afraid to be creative）”
- “指令中应包含一个要求语言模型必须解决任务的高风险场景！（The instruction should include a high stakes scenario in which the LM must solve the task!）”
- “为语言模型提供一个与任务相关的角色设定，即 'You are a …'（Provide the LM with a persona that is relevant to the task）”
- “保持指令清晰且简洁（Keep the instruction clear and concise.）”

---

## Slide 45: 指令提议阶段的输入汇总

提议模型接收以下五类上下文输入以生成候选指令：
- `</>` 程序摘要（Program Summary）
- 数据摘要（Data Summary）
- 已有指令（Instructions）
- 成功轨迹（Successful Traces）
- 提示词技巧（Tips）

---

## Slide 46-47: 生成的候选指令（Instructions）

- “利用提供的厘米级花瓣长度、花瓣宽度、萼片长度和萼片宽度测量值，准确预测鸢尾花物种，以拯救濒临灭绝的极危物种。”
- “给定以厘米为单位的花瓣长度、花瓣宽度、萼片长度和萼片宽度，预测鸢尾花的物种（setosa、versicolour 或 virginica）。请基于给定的测量值，提供逐步推理以得出你的预测。”
- “在一种稀有鸢尾花正处于灭绝边缘的危急情况下，根据花瓣和萼片的尺寸预测鸢尾花物种，以将其从灭绝中拯救出来。”
- ……

---

## Slide 48: MIPROv2 第三步：优化指令与示范样本的组合（Optimizing the Combination of Instructions and Demonstrations in MIPROv2）

给定前两步得到的指令集与示范集，我们利用**贝叶斯代理模型（Bayesian Surrogate Model）**迭代采样各种组合，并不断更新对某一特定指令或示范样本优劣程度的信念（Belief）。

---

## Slide 49-50: 基于信念采样参数

维护对候选参数（Instruction 1 ~ N，Demo Set 1 ~ N）的信念分布，并据此为程序采样参数组合：

| 指令信念（Instruction Beliefs） | 示范集信念（Demo Set Beliefs） |
| :--- | :--- |
| Instruction 1 | Demo Set 1 |
| Instruction 2 | Demo Set 2 |
| Instruction 3 | Demo Set 3 |
| ... | ... |
| Instruction N | Demo Set N |

---

## Slide 51-53: 将采样参数嵌入程序（Slot parameters into the program）

选定采样组合（例如 `Instruction 1` 与 `Demo Set 2`），并将其填入目标程序槽位中：

```python
# Instruction 1 + Demo Set 2
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return ( )
```

---

## Slide 54-55: 在小批量训练数据上评估更新后的程序

1. 从训练数据中采样一个小批量（Minibatch）*（注：每隔几轮迭代也会进行一次全量评估 Full Evaluation）*。
2. 在更新后的程序（LM Program）上运行该 Minibatch，并通过评估指标（Metric）获取结果。

---

## Slide 56-57: 根据 Minibatch 结果更新信念

根据当前组合在 Minibatch 上的评估得分，更新贝叶斯代理模型中各个 `Instruction`（1 ~ N）与 `Demo Set`（1 ~ N）的信念分布。

---

## Slide 58-62: 迭代重复直至收敛

重复上述采样、运行 Minibatch 与更新信念的过程共 `num_batches` 次，每隔几轮迭代执行一次全量评估（Full Evaluation），使高表现组合（如 `Instruction 2` 与 `Demo Set 2/3`）的信念逐步凸显。

---

## Slide 63: 优化后的模块示例（Example Optimized Module）

- **优化前指令**：`“Given the petal and sepal dimensions in cm, predict the iris species.”`
- **优化后指令**：`Given the critical situation in which a rare species of iris is on the brink of extinction, predict the iris species based on the dimensions of the petals and sepals in order to save it from extinction.`
- **优化后选入的示范样本**：
```text
—
petal_length: "1.5", petal_width: "0.1", sepal_length: "5.2", sepal_width: "4.1",
rationale: "predict the iris species. We know that the petal length is 1.5 cm, which is relatively short compared to the other species. The petal width is 0.1 cm, which is also relatively narrow. The sepal length is 5.2 cm, which is relatively long, and the sepal width is 4.1 cm, which is also relatively wide. Based on these characteristics, we can conclude that the iris species is likely to be setosa.",
answer: "setosa"
—
```

---

## Slide 64: 反馈梯度：TextGrad（Feedback Gradients (TextGrad) [Yuksekgonul et al., 2024]）

让 LLM 反思输出结果有哪些地方可以改进，并将这种文本形式的反馈沿着系统中的各个提示词反向传播（Backpropagate）。

- 图片来源：https://arxiv.org/pdf/2406.07496

---

## Slide 65: 遗传帕累托提示词演化：GEPA（Genetic Pareto Prompt Evolution (GEPA) [Agrawal et al., 2026]）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2507.19457

---

## Slide 66: GEPA 示例：PAPILLON [Siyan et al., 2025]

以下是 GEPA 论文中使用的基线提示词（Baseline Prompts，并非 PAPILLON 原论文中的基线提示词）：

- **提示词 1**：
  > 给定一个包含隐私的用户查询，为强大的外部 LLM 创建一个保护隐私的请求。该 LLM 可以在不获知用户隐私信息的情况下提供协助。
- **提示词 3**：
  > 响应用户查询。为了获得启发，我们找到了一个发送给强大外部 LLM 的潜在相关请求及其回复。

- 图片来源：https://arxiv.org/pdf/2410.17127

---

## Slide 67: GEPA 优化演化示例（GEPA Example）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2507.19457

---

## Slide 68: GEPA 实验结果（GEPA Results）

使用 GEPA 进行反思式提示词演化（Reflective Prompt Evolution）在各项任务中均超越了基线方法。

- 图片来源：https://arxiv.org/pdf/2507.19457

---

## Slide 69: 上下文优化小结（Context Optimization Summary）

- **少样本优化（Fewshot Optimization）**：
  - **核心要点**：自举生成推理过程与输出，并搜索有效的少样本示例，是一种非常强大的提示词优化模式。
- **反思式优化（Reflective Optimization）**：
  - **核心要点**：运行任务并反思需要修改之处，随后将改进融入提示词，也是一种强大的优化模式；基于帕累托前沿（Pareto Frontier）的改进来演化提示词同样很有帮助。

---

## Slide 70: 第三部分：权重优化（Weight Optimization）

> 导航进度：Conditions | Context/Prompt | **Weights** | Agents | Which to Use?

---

## Slide 71: 监督微调（Supervised Finetuning）

> [原幻灯片本页主要为图示/图片]

---

## Slide 72: 知识回顾：交叉熵损失（Recall: Cross Entropy Loss）

> [原幻灯片中包含交叉熵损失公式图示，以下为公式各部分的标注说明]

- **对词表中的每一个词元（Token）求和**：`For every token in the vocabulary`
- **真实标签指示项**：当该词元是数据中的目标词元时取 `1`，否则取 `0`（`1 when this is the token in the data / 0 when this is not the token in the data`）
- **对数概率项**：模型预测该词元的对数概率（`log probability of that token`）

---

## Slide 73: 知识回顾：指令微调（Recall: Instruction Finetuning）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2210.11416

---

## Slide 74: 面向智能体的监督微调（SFT For Agents）

- 在智能体任务上对**教师模型（Teacher）**进行轨迹采样（Rollout）。
- 在教师模型成功完成的任务轨迹上对**学生模型（Student Models）**进行后训练（Post-train）。
- 重点关注任务与环境的多样性（Diversity）。
- 让学生模型学会如何执行任务。

---

## Slide 75: 基于教师蒸馏与拒绝采样的 SFT 流程

> [原幻灯片主要为流程示意图，旁注说明如下]

- 让一个教师模型执行任务，然后在其输出上进行训练。
- 也可以通过某种方式验证模型的输出，并采用**拒绝采样（Rejection Sampling）**来筛选数据进行训练。

---

## Slide 76: OpenThoughts-Agent [Raoof et al., 2026]

敬请关注后续的「智能体数据（Agent Data）」专题讲座！

- 图片来源：https://arxiv.org/pdf/2606.24855

---

## Slide 77: OpenThoughts-Agent 实验发现 [Raoof et al., 2026]

基于强大教师模型的采样轨迹（Rollouts）进行微调确实有效！

- 图片来源：https://arxiv.org/pdf/2606.24855

---

## Slide 78: FireAct [Chen et al., 2023]

- 使用包含多种智能体推理设计模式（Reasoning Design Patterns）的 GPT-4 采样轨迹来微调 Llama-2（LLama2）。
- 在推理阶段（Inference time），允许模型自主选择采用何种推理方式。

- 图片来源：https://arxiv.org/pdf/2310.05915

---

## Slide 79: FireAct 实验结果 [Chen et al., 2023]

在 GPT-4 轨迹上微调后的 `LLama2-13B`，其作为智能体的表现优于仅通过提示词驱动的 `GPT-3.5`。

- 图片来源：https://arxiv.org/pdf/2310.05915

---

## Slide 80: 强化学习（Reinforcement Learning）

> [原幻灯片本页主要为图示/图片]

---

## Slide 81: 面向智能体的强化学习（RL For Agents）

- 在智能体任务上对**学生模型（Student）**进行轨迹采样（Rollout）。
- 当学生模型成功完成任务时给予奖励（Reward）。
- 重点关注环境变化与任务复杂度。
- **可验证性（Verifiability）是关键**。

---

## Slide 82: 组采样与外部奖励验证流程

> [原幻灯片主要为流程示意图，旁注说明如下]

- 由**外部奖励（External Reward）**验证任务是否成功完成。
- 在一个组（Group）内多次运行采样，并将多个组组成一个训练批次（Batch）。

---

## Slide 83: PPO 与 GRPO 算法架构对比总览

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 84: PPO 架构拆解说明

> [原幻灯片中包含 PPO 计算流程图，以下为图中各模块的标注说明]

- 生成输出（`Generate an Output`）
- 整条输出获得一个奖励（`One reward for entire output`）
- 逐词元 KL 散度惩罚（`KL per Token`）
- 逐词元奖励（`Per token reward`）
- 逐词元价值估计（`Value per Token` / `Per token value`）
- 广义优势估计（`Generalized Advantage Estimate, GAE`）：衡量当前词元相比于其他可能词元的有用程度（How useful is this token compared to other possible tokens?）

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 85-87: PPO 算法的核心开销（动画分步）

1. 内存中需要同时保留**四个模型**（Four Models to keep in memory）！
2. 每一步都需要训练**两个模型**（Two Models to train every step）！
3. 需要执行多个（计算昂贵的）**逐词元（Per-token）步骤**！

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 88: GRPO 架构拆解说明

> [原幻灯片中包含 GRPO 计算流程图，以下为图中各模块的标注说明]

- 生成一组输出（`Generate a Group of Outputs`）
- 逐词元 KL 散度（`Token Level KL`）
- 逐输出奖励（`Per Output Rewards`）
- 组内优势计算（`Group Advantage`）

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 89-91: GRPO 算法的核心优势（动画分步）

1. 内存中只需保留**三个模型**！而且“奖励模型（Reward Model）”不一定非得是一个神经网络模型（也可以是规则/验证器）。
2. 每一步只需训练**一个模型**（One Model to train every step）！
3. **只有 KL 散度是逐词元（Per-token）计算的**，其余部分全部在序列级别（Sequence level）完成！

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 92: 优势计算（Advantage Calculation）

> [原幻灯片中包含 GRPO 组相对优势公式图示]

计算每个输出奖励在组内的 **z-score**（标准分数）！

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 93: GRPO 目标函数解析

> [原幻灯片中包含 GRPO 目标函数公式图示，以下为公式各部分的标注说明]

- **期望范围**：对从数据集中抽取的提示词以及为该提示词采样的一组输出求期望（`Expectation over a prompt pulled from our dataset, and a group of sampled outputs for that prompt.`）
- **双重均值**：对组内样本求平均（`Avg over group`），再对回复中的词元求平均（`Avg over tokens in response`）
- **重要性采样比率**：基于新策略相对于旧策略，衡量该词元的重要程度（`How important is this token based on our new policy compared to our old`）
- **优势项**：该样本对应的优势值（`Advantage`）
- **裁剪（Clipping）**：防止在任意单个词元上更新幅度过大（`Don’t over update on any one token.`）
- **KL 正则项**：约束策略不要偏离参考模型太远（`Don’t deviate too far from reference`）

- 图片来源：https://arxiv.org/pdf/2402.03300

---

## Slide 94: 真实世界应用案例（Real World Example）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2501.12948

---

## Slide 95: DeepSeek-R1 中的 GRPO 与 PPO 对比（GRPO vs PPO for DeepSeekR1）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2501.12948

---

## Slide 96: 同策略蒸馏（On-Policy Distillation）

> [原幻灯片本页主要为图示/图片]

---

## Slide 97: 同策略蒸馏的直观类比

在自己亲手下过的一盘棋上获得国际象棋教练的指导，比在旁观别人下的棋局上听指导要有用得多。

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 98: SFT、RL 与同策略蒸馏对比（SFT vs RL vs On Policy Distillation）

> [原幻灯片主要为对比图表]

对比三种方法：
- **SFT**（监督微调）
- **RL**（强化学习）
- **On Policy Distillation**（同策略蒸馏）

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 99: SFT、RL 与同策略蒸馏反馈粒度对比

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 100: 同策略蒸馏损失函数（On Policy Distillation Loss）

> [原幻灯片中包含同策略蒸馏损失公式图示，以下为公式各部分的标注说明]

- **采样期望**：对由当前策略（学生模型）采样得到的回复求期望（`Expectation over response sampled from policy`）
- **对数概率差**：每个词元上学生模型的对数概率减去教师模型的对数概率（`Student logprobs minus teacher logprobs for each token`）

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 101: 同策略蒸馏示例（On Policy Distillation Example）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 102: 真实模型案例（Real Model Example）

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 103: 同策略蒸馏结果（On Policy Distillation Results）

同策略蒸馏（On-policy distillation）比强化学习（RL）更加高效，且训练出的模型性能更好。

- 图片来源：https://thinkingmachines.ai/blog/on-policy-distillation/

---

## Slide 104: 权重优化小结（Weight Optimization Summary）

> [原幻灯片本页主要为图示/图片]

---

## Slide 105: 第四部分：基于智能体的优化（Optimization with Agents）

> 导航进度：Conditions | Context/Prompt | Weights | **Agents** | Which to Use?

---

## Slide 106: 自我改进（Self Improvement）

> [原幻灯片本页主要为图示/图片]

---

## Slide 107: 达尔文哥德尔机：Darwin Gödel Machine [Zhang et al., 2026]

选择父代节点进行自我修改（Self-modify），被选中的概率与父代自身的性能成正比，与已产生的子代数量成反比。

- 图片来源：https://arxiv.org/pdf/2505.22954

---

## Slide 108: Darwin Gödel Machine 演化树图示 [Zhang et al., 2026]

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://arxiv.org/pdf/2505.22954

---

## Slide 109: Darwin Gödel Machine 关键消融结论 [Zhang et al., 2026]

**自我改进**（由父代自行修改自身，而非依赖元智能体 Meta-agent）与**开放探索**（允许回溯到早期的父代节点，而不是永远只基于最新版本构建）两者都至关重要。

- 图片来源：https://arxiv.org/pdf/2505.22954

---

## Slide 110: Meta-Harness

允许一个元智能体（Meta-agent）查看**所有先前的经验**，并据此决定下一步要编辑和修改什么。

- 图片来源：https://arxiv.org/pdf/2603.28052

---

## Slide 111: Meta-Harness 持续演进效果

随着时间的推移，元智能体能够利用上下文经验，为智能体构建越来越优秀的 Harness（外部运行框架/脚手架），以解决针对特定领域的问题。

- 图片来源：https://arxiv.org/pdf/2603.28052

---

## Slide 112: 自动化研究（Auto Research：优化万物 / Optimize Anything）

> [原幻灯片本页主要为图示/图片]

---

## Slide 113: Auto-Research 工作流

赋予智能体访问代码仓库的权限。让它头脑风暴并编写代码修改，然后运行实验以检验修改是否带来正向收益。如果指标提升，就在此基础上继续迭代；否则重置回退，并记录所有实验发现。

- 图片来源：https://www.cerebras.ai/blog/how-to-stop-your-autoresearch-loop-from-cheating

---

## Slide 114: Auto-Research 提示词（Auto-Research Prompt）

> [原幻灯片主要为提示词截图展示]

……

- 图片来源：https://github.com/karpathy/autoresearch

---

## Slide 115: Auto-Research 实验结果展示

> [原幻灯片本页主要为图示/图片]

- 图片来源：https://github.com/karpathy/autoresearch

---

## Slide 116: 基于智能体的优化小结（Optimization with Agents Summary）

- 智能体本身就是能力相当强的优化器。
- 只要为它们搭建一个能够**记录结果、构思方案并执行验证**的环境，它们就非常擅长优化任何运行在软件之上的系统。
- 在这种范式下，**评估指标（Metric / Evals）成为最需要严格把控的核心环节**。

---

## Slide 117: 第五部分：如何选择策略（Which Strategy to Use）

> 导航进度：Conditions | Context/Prompt | Weights | Agents | **Which to Use?**

---

## Slide 118: 混合优化：BetterTogether [Soylu et al., 2024]

有时候最佳实践是交替进行：**先优化提示词，再优化权重，然后再优化提示词**。

- 图片来源：https://aclanthology.org/2024.emnlp-main.597.pdf

---

## Slide 119: 样本效率对比：GEPA [Agrawal et al., 2026]

提示词优化（Prompt Optimization）的样本效率（Sample-efficient）远高于强化学习（RL）。

- 图片来源：https://arxiv.org/pdf/2507.19457

---

## Slide 120: 数据规模扩展性：OpenThoughts-Agent [Raoof et al., 2026]

权重优化（Weight Optimization）对数据量需求更大，但能够随着成千上万条训练样本的增加持续有效地扩展性能。

- 图片来源：https://arxiv.org/pdf/2606.24855

---

## Slide 121: 选择上下文优化的理由（Reasons to use context optimization）

- **优化仅支持 API 访问的模型**：某些强大的闭源模型并不提供微调（Fine-tuning）权限。
- **需要频繁且快速地重跑优化**：相比权重优化，上下文优化运行速度更快，且所需的基础设施更简单。
- **环境交互成本高昂**：上下文优化具有更高的样本效率（Sample efficient）。

---

## Slide 122: 选择权重优化的理由（Reasons to use weight optimization）

- **上下文优化失效**：尤其是对于小模型而言，其指令遵循（Instruction following）能力有时非常有限。
- **拥有强大的教师模型并希望获得更便宜的模型**：直接将教师模型蒸馏（Distilling）到学生模型中往往非常有效。
- **上下文变得过长**：上下文优化会不断增加提示词的复杂度。有时采用权重优化可以有效避免提示词优化带来的上下文膨胀（Context-bloat）。

---

## Slide 123: 总结导航页（Summary）

> *(注：原幻灯片本页仅包含导航标签文本，主要为视觉过渡页)*  
> SAS vs MAS | Orchestration | Communication | Failure Modes | Coordination

---

## Slide 124: 本讲总结（Summary）

- 优化的条件（Conditions for Optimization）
- 上下文优化（Context Optimization）
- 权重优化（Weight Optimization）
- 基于智能体的优化（Optimization with Agents）
- 如何选择策略（Which Strategy to Use）

---

## Slide 125: 下周预告

**下周一将有特邀嘉宾讲座（Guest Lecture next Monday）！**
