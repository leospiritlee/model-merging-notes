# 第8章 DARE：随机丢弃再缩放

**一句话**：`DARE` 把微调增量里的大部分参数随机归零，再把剩下的按反比例放大，用极简操作逼近原模型行为。

**为什么需要它**：TIES 处理的是方向冲突，但还有另一个事实：微调增量本身就极度冗余。`DARE` 论文的摘要给出一组惊人的观察——SFT delta parameter value ranges are typically small with extreme redundancy，`DARE` can effortlessly eliminate a large fraction of them。论文标题把这件事说成「语言模型像超级马里奥」，靠吸收同类模型获得能力而不需要重训。这一章讲的就是这种「丢掉大部分、补齐一小部分」的稀疏化思路。

**核心结构**：

| 概念 | 语料原词 | 含义 |
|---|---|---|
| 增量参数 | `delta parameters` | 微调前后权重之差 |
| 丢弃 | `drop rate` | 随机把一部分增量设为零 |
| 重缩放 | `rescale` | 把剩余增量按反比例放大 |
| 参数融合 | `parameter fusing` | 把稀疏化后的多个模型合为一个 |

**关键设计**：语料把操作写得很直白：randomly sets certain `delta parameters` to zeros with a `drop rate` and subsequently rescales the remaining ones by a factor of one over one minus the `drop rate`。丢弃让向量变稀疏，减少合并时的相互干扰；重缩放让期望值回到原来的量级，避免整体幅度缩小。摘要还给出有效性解释：We attribute the effectiveness of `DARE` to its ability to approximate the `original embeddings`。

**拆解**：

### 为什么丢掉大部分还能工作

关键在于冗余。SFT 之后，大量 delta 参数只贡献很小的扰动，去掉它们对输出影响有限。语料说 `DARE` can eliminate a large fraction of `delta parameters` with minimal impact on the performance when the LM is large。注意条件——when the LM is large。综合报告口径补充：这些方法都假设增量很小，全参数大规模微调时前提不成立；分层工作显示只保留少量增量配合缩放仍可维持性能，但限于低秩适配微调场景。规模与微调方式是前提。

### 重缩放补的是什么

若把九成增量归零，剩下的一成如果原样保留，整体改动幅度只剩原来的十分之一，模型会退回到接近基座的状态。按一除以一减丢弃率放大，让剩余增量的期望和原向量一致，相当于用更稀疏的表示还原同样的平均效果。这一步是 `DARE` 与普通剪枝的分水岭：剪枝只丢，`DARE` 丢完还补。

### 随机性带来的复现问题

综合报告口径：`DARE` 用随机掩码，运行间的方差可能大于微小分差，必须覆盖多种随机种子。这意味着单次跑出的分数不能当结论——同样的配置换个种子可能涨也可能跌。工程上要把随机种子写进配方卡，并在多个种子上取分布而不是单点。忽略这一点，很容易把噪声当成方法改进。

### `DARE` 与 TIES 的分工

TIES 用修剪率去掉小改动，是确定性的；`DARE` 用随机丢弃，是不确定性的。前者针对符号冲突，后者针对增量冗余。综合报告口径把它们组合成 `DARE`-TIES，但提醒 `DARE`-TIES 在不少研究里表现不佳。正确的态度是把它们当作不同工序，按需组合并逐一验证，而不是默认叠加越多越好。

**今天怎么做**：（延伸，非语料原文）固定一个基座与两个 SFT 专家，在丢弃率 0.5、0.9、0.95 下各跑一次 `DARE`，每个丢弃率换三个随机种子。在能力矩阵上记录均值与方差。看方差是否大于方法之间的差距——若是，说明你的评测分辨率不够，先增加样本再谈选型。

<div class="chapend" markdown="1">

**容易误解的地方**：以为丢弃率越高越好。语料说在大模型上能丢掉很多，但综合报告口径强调前提是小增量与低秩适配场景。另一个误解是把 `DARE` 当成 TIES 的替代品；两者处理的问题不同，组合时也要分别验证。

**记住这一句**：随机丢弃要用多种子验证，单次高分可能只是噪声。

</div>
