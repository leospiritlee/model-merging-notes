# 第9章 Model Breadcrumbs：稀疏掩码与规模化

**一句话**：`Model Breadcrumbs` 用稀疏掩码挑出真正有用的权重改动，让合并配方随任务数量增长仍保持稳定。

**为什么需要它**：前面的方法在专家数增多时会遇到一个共同问题：配方失效。综合报告口径说，超过五个专家后收益递减，专家数超过四个就开始明显衰减。`Model Breadcrumbs` 的摘要提出它的出发点：We introduce a new simple method, `Model Breadcrumbs`, which consists of a sparsely defined weight set that guides model adaptation within the weight space of a `pre-trained model`。它要解决的就是规模化下的噪声与超参问题。

**核心结构**：

| 环节 | 语料原词 | 作用 |
|---|---|---|
| 构造 | subtracting the weights before and after `fine-tuning` | 得到改动 |
| 稀疏化 | `sparsification` | 去 outlier 与 negligible perturbation |
| 合并 | follow the trajectories | 按强度参数合成 |
| 免验证 | `validation-free` | 减少对留出集的依赖 |

**关键设计**：语料把构造过程写得很具体：breadcrumbs are constructed by subtracting the weights from a `pre-trained model` before and after `fine-tuning`, followed by a `sparsification` process that eliminates `weight outliers` and `negligible perturbations`。也就是先相减，再去掉两端——特别大的离群值和特别小的扰动都不要。这与 TIES 只处理小改动不同，面包屑两头都裁。

**拆解**：

### 为什么要去掉 outlier

outlier 是幅度异常大的改动，可能来自某个任务的极端样本或训练不稳定。让它们进入合并，会让一个模型的异常值主导整体方向。综合报告口径提到自适应密度估计是趋势之一——按参数冲突程度动态调密度。面包屑的裁剪是这一思路的简化版：先把异常值与噪声都剔除，只留下稳定的中间部分。

### negligible perturbation 为什么该丢

极小的扰动与 `DARE` 面对的冗余增量类似，贡献微弱却占用合并预算。语料明确说稀疏化 eliminates `weight outliers` and `negligible perturbations`，把两端都视为该去掉的东西。这与第 6 章的「冗余参数」呼应，但面包屑把它做成显式的掩码，而不是靠修剪率一刀切。

### 规模化的证据

摘要给出关键承诺：`Model Breadcrumbs` not only yields competitive multi-task models but also provides hyperparameters that generalize effectively as the number of tasks increases。综合报告口径也把分层合并与自适应密度估计列为当前最可能落地的改进方向，发现前馈层比注意力层更稀疏、可更激进剪枝。两条证据指向同一件事：随任务数增长不失效的配方，比单次实验的高分更有工程价值。

### `validation-free` 的意义

语料提到 `Model Breadcrumbs` 研究了 `validation-free` setting，即不用留出数据调合并超参。这对数据稀缺场景很有吸引力，但要和综合报告口径的评价纪律一起读——三套评测集仍然必要，私留集最后用一次。免验证省的是调参用的开发集，不是省掉所有评测。把它理解成「不用评测」是危险的误读。

**今天怎么做**：（延伸，非语料原文）在 mergekit 里配置一次 `Model Breadcrumbs` 合并，记录稀疏掩码保留的比例。再逐步增加参与合并的专家数，每加一个就测一次能力矩阵，画出「专家数对最低任务保留率」的曲线。看曲线从哪个点开始明显下滑，把那个点记成你的规模上限。

<div class="chapend" markdown="1">

**容易误解的地方**：以为面包屑只是另一种修剪。它同时去离群值与微小扰动，产出的是稀疏掩码，不是单一阈值。另一个误解是把 `validation-free` 当成不用评测；综合报告口径把留出纪律称为生命线，这条纪律不因方法改名而失效。

**记住这一句**：随任务数增长不失效的配方，比单次高分更值钱。

</div>
