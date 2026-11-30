# 第3章 模型汤：平均为什么有效

**一句话**：模型汤把多个不同超参微调出来的权重直接平均，用零额外推理成本换到更好的准确率与鲁棒性。

**为什么需要它**：一次超参搜索会跑出几十个微调模型，通常只挑最好的那个上线，其余全丢。模型汤的摘要提出一个反问：为什么不把它们的权重平均起来？语料给出的答案是，平均 often improves accuracy and robustness，而且 unlike a `conventional ensemble`, we may average many models without incurring any additional inference or memory costs。对部署团队来说，这句话的价值极高——能力变强了，服务成本没变。

**核心结构**：

| 做法 | 语料原词 | 怎么选模型 | 特点 |
|---|---|---|---|
| 全平均 | `uniform soup` | 搜索里的全部微调模型 | 简单，可能被差模型拖累 |
| 贪心加入 | `greedy soup` | 按验证集表现逐个加 | 更稳，需要留出集 |
| 传统集成 | `conventional ensemble` | 多模型同时推理 | 成本随模型数增长 |

**关键设计**：语料把两种汤的做法写得很清楚。`uniform soup` averages all fine-tuned models in a random `hyperparameter` search over learning rate, weight-decay, iterations, data augmentation, mixup, and label smoothing。`greedy soup` adds models sequentially, keeping a model in the soup if accuracy on the `held-out validation set` does not decrease。两者的分水岭是有没有用 `held-out validation set` 做选择——这既是贪心汤的优势，也是它必须守住的评价纪律。

**拆解**：

### 低误差盆地是平均成立的前提

模型汤的引言说，微调大模型时，fine-tuned models often appear to lie in a single `low error basin`。同一盆地内的点彼此靠近，平均之后仍落在盆地里，不会因为走远而掉点。这个观察把第 1 章的「同一初始化」前提推进了一步：不仅起点相同，微调后的落点也不能散得太开。若某些微调配方把模型推得很远，`uniform soup` 就可能被它们拖累。

### 贪心汤为什么要留出集

贪心汤每加一个模型都要问一句：验证集准确率降了吗？没降才留下。这个动作看着简单，却是整本书评价纪律的缩影。综合报告口径强调三套评测集职责分离：开发集选配方、报告集出结论、私留集最后用一次。贪心汤用的是验证集，它属于选择环节，不能同时拿它当报告结论的地方。若你既用它选模型又用它宣布成绩，成绩里就混进了搜索的运气。

### 平均为什么不增加推理成本

传统集成要在服务时同时跑多个模型，再汇总它们的输出，延迟与显存随模型数增长。权重平均在离线阶段就把多个模型压成一个，线上只跑一个模型，推理路径和单模型完全一样。语料把这点写成 no additional inference or memory costs，并把结果命名为 `model soups`。对有严格延迟预算的服务，这是合并最有吸引力的地方。

### 汤的边界在哪

综合报告口径：同一任务、不同超参或训练阶段的检查点整合，首选模型汤，几乎零风险；但若是不同任务、能力互补的专家，简单平均会遇到符号冲突与任务干扰，需要后面章节的方法。另外，模型汤最初是在图像分类与自然语言处理的微调场景验证的，语料明确说 approach extends to multiple image classification and natural language processing tasks，也 improves `out-of-distribution` performance 与 `zero-shot` performance。把它外推到任意大模型任务时，要重新测，不能直接继承结论。

**今天怎么做**：（延伸，非语料原文）从同一基座跑出至少三个不同学习率的微调检查点。先做 `uniform soup`，再做 `greedy soup`（用一份没参与训练的验证集），在报告集上比较两者与最佳单模型。记录每个检查点的学习率、数据来源与验证集大小，形成配方卡。

<div class="chapend" markdown="1">

**容易误解的地方**：以为模型汤就是「随便平均一下」。语料里的 `uniform soup` 是在一次随机超参搜索上做的，不是把任意来源的模型混在一起；来源不同时它不成立。另一个误解是把贪心汤的验证集当最终成绩，那会把选择偏差算进结论。

**记住这一句**：同一盆地里的点可以平均，盆地外的点只能重训。

</div>
