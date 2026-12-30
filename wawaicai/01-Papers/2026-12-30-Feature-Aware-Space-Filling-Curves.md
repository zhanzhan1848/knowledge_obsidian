---
type: paper
created: 2026-12-30
updated: 2026-12-30
tags: [paper, 几何处理, 空间填充曲线, 数据线性化, 可视化, 层次聚类, 特征连贯性, 多变量场]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2612.46443
---

# Feature-Aware Space-Filling Curves

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Feature-Aware Space-Filling Curves |
| **作者** | Marius Schmitz, Lars Linsen（University of Münster, 德国明斯特大学） |
| **发表** | 2026-12-29 提交 arXiv (2612.46443v1)；已被 IEEE TVCG 接收（PacificVis 2027 journal track）；21 页正文，25 张图，含补充材料 |
| **链接** | [原文](https://arxiv.org/abs/2612.46443) ／ [代码](https://github.com/m-schmitz-code/feature_aware_space_filling_curves) |
| **许可** | arXiv.org perpetual non-exclusive license |
| **分类** | cs.GR |

---

## 核心贡献

> 把「空间邻接」从代价项提升为**硬约束**，用连通性约束的层次聚类做递归二分，从而构造出**每一层聚类区域都占据连续片段**的线性化，并引入第三个评价轴「特征连贯性（feature coherence）」。

1. **Chained Bisection（链式二分）**：在连通无向邻域图上做自顶向下递归二分，每一步用「连通性约束的凝聚聚类」把当前区域切成两个仍连通、且与遍历序列的前驱/后继图邻接的子区域。**构造上保证层次聚类的每一级区域在最终线性化中占据连续片段**。
2. **两个变体**：**FAL（Feature-Aware Linearization）** 在全分辨率上保留每个节点的首次出现（牺牲连续性以保住片段性）；**FA-SFC（Feature-Aware SFC）** 在 superblock（2D 2×2 / 3D 2×2×2）粒度上做链式二分，用预计算的局部查表 + Hamiltonian 环构造消除跳变（牺牲细节以保住连续性）。
3. **Feature Coherence（特征连贯性，第三评价轴）**：定义两个可量化的量——**平均位移（average displacement）**（特征在序列中被压缩成连续块所需的最小总位移，为 0 当且仅当特征连续）与 **invalid transitions（非邻接转移）**（相邻片段在域中不相邻的转移次数）。实验证明 attribute/spatial coherence 这两个既有轴**无法反映**特征连贯性：OLO 在每一个样本上都会发明邻接关系，但自相关指标对此只降低约 **0.16** 的空间连贯性。

---

## 技术方案

### 问题设定

线性化（linearization）把多维域映射为一维序列。既有评价有两个轴：

- **Attribute coherence（属性连贯性）**：序列中位置相近的元素，数据值也相近；
- **Spatial coherence（空间连贯性）**：序列中位置相近的元素，空间中也相近。

Hilbert 曲线保空间但打散值；seriation / OLO 保值但打散空间；拓扑型线性化（temporal merge tree maps）和数据驱动 SFC（context-based、data-driven）兼顾两者，但**没有一个能同时保证「连通特征保持连续」和「特征按空间邻接顺序排列」**。

作者提出第三个轴 **feature coherence**：相连且属性相似的区域应占据连续片段，且只允许空间相邻的区域前后相继。

**关键设计选择**：特征在一般数据上没有标准定义，因此本文把「特征」操作化为**层次凝聚聚类中保持空间连通性的区域**（region = 非空节点子集，其诱导子图连通）。因此一个特征是否被保持连续，取决于底层聚类能分出什么。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Chained Bisection** | 自顶向下单趟递归：每轮取**节点数最大**的可分区域 R（理由：大区域暴露更多满足邻接约束的候选切分，有更大自由度跟随特征几何），将其切为两个连通子区域 R1/R2，就地替换遍历序列中 R 的那个位置 |
| **Entry / Exit anchors** | 在 R 中定义入口锚点集与出口锚点集（分别与前驱 / 后继相邻的节点）。合法切分要求：R1 含入口锚点、R2 含出口锚点。边界区域（无前驱/后继）则取全部节点为锚点 |
| **Constrained Partitioning（约束切分）** | 在 R 内做 **Ward linkage**（欧氏属性距离）的凝聚聚类，且**只合并在邻域图中相邻的聚类**（保证两侧连通）。额外修改合并代价：若某次合并会把**全部锚点并入同一聚类**，则该合并代价为无穷（原文 Eq. 2）。这把无穷代价只施加在「无约束切分本身非法」的情形——典型是**被另一特征完全包围的嵌套特征**：约束聚合无法形成该聚类，改为把包围特征切成两段把被包围者**夹在中间（bracket）**，下一轮二分再把它恢复出来 |
| **Bridging（桥接）** | 若 R 的前驱与后继都只通过**同一个节点** z 与 R 相连，则不存在合法切分。此时令 R = {z}，遍历序列扩展为「R 前驱 → z → R → z → R 后继」，z 被访问两次，形成**主轨迹之外的分支（branch）**。若移除 z 会让 R 断开，则每个连通分量各自成为一个分支 |
| **Hierarchy caching（层次缓存优化）** | 层次聚合是瓶颈：每次二分都对当前区域的全部节点重做一次约束凝聚。改为**缓存被丢弃的层次**：下次切分前先检查缓存的切分对当前锚点集是否仍满足链约束——只需对每个节点邻域做线性扫描直到找到边界节点，远比重算便宜；不满足才从头重算 |
| **Attribute-Position Blending（属性-位置混合）** | 把空间坐标按权重 α 混入属性向量，构造联合属性向量（原文 Eq. 3）：对属性与坐标分别做 min-max 归一化，坐标块按维度数归一化以保证两段在平方欧氏距离中贡献可比，且开方使 α 在平方距离层面**线性**。只影响聚类代价，不改变图约束（可选配的硬约束集合不变） |
| **FAL（Feature-Aware Linearization）** | 链式二分直到所有区域为单点，得到主轨迹 + 分支。**只保留每个节点的首次出现**，丢弃分支重复访问 → 每次切分都变成「一个条目替换为两个连续条目」，于是**每一级每一区域的层次结构都占据连续片段**；代价是分支末端产生**跳变（jump）**，跳变长度不设上界（跨越所有嵌套分支） |
| **FA-SFC（Feature-Aware SFC）** | 把输入聚合为 superblock（2D 2×2，3D 2×2×2，属性取块内均值），奇数尺寸裁剪或插值到最近偶数。在 superblock 图上做链式二分，主轨迹 superblock 的内部节点按「进入面 / 离开面」查表排序（2D 进入 4 面、离开 3 面 → 12 种组合；crossing point 附加配置共 36 种；3D 共 450 种，均用穷举构建并随代码发布）。分支用 Zhou et al. 的 Hamiltonian 环构造解决：把 crossing point 作为生成树的叶子，环必定保留一条朝向它的边，剪开该边即得无缝衔接的开放序列 |
| **Coherence Metrics** | 属性连贯性 = 线性化后标量值序列的自相关；空间连贯性 = 线性化后「到原点的距离」序列的自相关（注意：只捕捉**径向**而非完整空间局部性）。自相关曲线在移位上限内取平均聚合成单值，按图像相对 Hilbert 曲线归一化（Hilbert 置于原点）。综合评分 = α·(归一化空间连贯性) + (1−α)·(归一化属性连贯性) |
| **统计检验** | 逐图像/逐场配对 Wilcoxon 符号秩检验，对所有权重 α 与所有比较做 **Holm 校正**，使报告的区间同时成立；胜者画粗线，不显著劣于胜者画细线 |

---

## 关键公式

```math
% 遍历的邻接约束（硬约束，非代价项）
E(R_i, R_{i+1}) \neq \emptyset, \quad \forall i
```

```math
% 约束聚合的修改代价（Eq. 2）：把全部锚点并入同一聚类的合并被禁止
\mathrm{cost}_{\mathrm{modified}}(C_1, C_2) = +\infty
\quad \text{若} \quad A_{entry} \cup A_{exit} \subseteq C_1 \cup C_2
```

```math
% 属性-位置混合（Eq. 3）：\alpha 为混合权重，\Vert\cdot \Vert 为维度归一化
\mathbf{v}_{blend} = \left[\,\frac{\mathbf{v}_{attr}}{\|\mathbf{v}_{attr}\|_2},\;
\alpha \cdot \frac{\mathbf{p}_{spatial}}{\|\mathbf{p}_{spatial}\|_2}\,\right]
```

```math
% 特征平均位移（Eq. 4）：特征 f 排序位置 p_1 < p_2 < ... < p_n
D(f) = \sum_{i=1}^{n} \left| p_i - \bar{p} \right|, \quad
\bar{p} = \frac{1}{n}\sum_{i=1}^{n} p_i
```

```math
% 报告的平均位移：对所有特征取平均，并按特征大小加权
\mathrm{AvgDisp} = \frac{1}{|\mathcal{F}|}\sum_{f \in \mathcal{F}} D(f)
```

```math
% 综合连贯性评分（\alpha = 0 纯属性连贯，\alpha = 1 纯空间连贯）
S(\alpha) = \alpha \cdot \tilde{C}_{sp} + (1-\alpha) \cdot \tilde{C}_{attr},
\quad \tilde{C} \text{ 为相对 Hilbert 归一化后的值}
```

---

## 实验结论

- **数据集**：
  - 2D：Fashion-MNIST、Tiny ImageNet、UC Merced Land Use、MedMNIST 的 12 个 2D 子集，每个数据集最多采样 **1000 张**图像，用原始分辨率；RGB 图像转灰度（取平均亮度）。
  - 3D：MedMNIST 的 6 个 3D 子集（器官、血管、突触体），每个子集采样 **100 个**体数据。
  - 合成多变量场：随机形状/大小的**四边形与椭圆**，按尺寸降序渲染使其重叠；每个特征赋同一个 **6 维**基向量（方向均匀分布，幅值独立采样于 **0.25–1**），再对每个属性维加**随机强度的高斯噪声**，保证特征内变化小于特征间对比度。重叠形成的连通子区域即 ground-truth 特征。
  - 案例研究：Medical Segmentation Decathlon 的四模态脑扫描（FLAIR / T1w / T1gd / T2w），含 edema、non-enhancing tumor、enhancing tumor 三类标注，尺寸 **120×148×122**。
  - 基线：Hilbert、Z-order、scanline、merge tree maps [Kopp & Weinkauf 2022]、context-based SFC [Dafner et al. 2000]、data-driven SFC [Zhou et al. 2020]（MATLAB 原实现，locality 参数用推荐默认值，并额外用会退化为 context-based 的设置）；多变量场另加 OLO 与 OLO-C（SciPy 实现）。merger tree 原实现只在 Inviwo 框架内可用，作者做了 Python 重实现但**无法做定量验证**；data-driven SFC 的多变量重实现则**与原 MATLAB 实现产生完全相同的排序**（已验证）。

- **结果**（以下百分比为相对 Hilbert 曲线归一化的连贯性差值，均经 Holm 校正的配对 Wilcoxon 检验，p < 0.05）：

  | 方法 | 属性连贯性增益（2D） | 属性连贯性增益（3D） | 空间连贯性损失（2D） | 空间连贯性损失（3D） |
  |------|------|------|------|------|
  | Merge tree | +0.5 | +0.5 | −0.5 | −0.6 |
  | Context-based SFC | +0.11 | +0.06 ~ +0.07 | −0.03 ~ −0.08 | −0.13 ~ −0.26 |
  | Data-driven SFC | +0.11 | +0.06 ~ +0.07 | −0.03 ~ −0.08 | −0.13 ~ −0.26 |
  | **FAL** | **+0.31** | **+0.46** | 介于 data-driven 与 Hilbert 之间 | 同左 |
  | **FA-SFC** | **+0.26** | **+0.28** | 同上（3D 略优于 FAL） | 同上 |

  - **综合评分权重区间（谁最优）**：FAL 在 **β ∈ [0.29, 0.93]（2D）** 和 **β ∈ [0.11, 0.83]（3D）** 的全部中间权重上取得最高平均综合分，并**显著优于所有其他方法**（即占据超过一半的权重空间）；merge tree 只在 β < 0.29（2D）/ β < 0.11（3D）时最优，Hilbert 只在 β > 0.93（2D）/ β > 0.83（3D）时最优。Z-order 与 scanline 在两个轴上都落后于 Hilbert。
  - **绝对连贯性值**（相对 Hilbert 归一化，Table 4）：2D FAL 属性连贯性 **0.817**、空间连贯性 **0.980**（Hilbert 参考点属性 0.510、空间 1.000）；3D FAL 属性 **0.969**、空间 **0.908**。
  - **特征连贯性（合成多变量场，Table 6 / Fig. 7）**：FAL 与 FA-SFC 在**所有测试样本中都没有产生任何一次非邻接特征转移**；两个 OLO 变体则在**每个样本中至少引入一次**非邻接转移，OLO 中位数接近**全部转移次数的一半**，OLO-C 接近**三分之一**。
    - **平均位移中位数**：**FAL ≈ 10**（均值 10.2，标准差 3.1）、**FA-SFC ≈ 50**（均值 51.3，标准差 15.2），而 **Hilbert / data-driven / context-based 均 > 250**。OLO 与 OLO-C 达到 **0**——但那是靠「发明邻接」换来的，与前两者不在同一尺度上。
    - 发明邻接转移对空间连贯性的影响仅约 **0.16**，说明既有自相关指标几乎捕捉不到这类结构缺陷。
  - **标量场版本（附录 I）**：merge tree 的无效转移中位数约 **20**、平均位移中位数约 **300**——但这反映的是「其特征定义（超/次水平集连通分量 + 持久性排序）与本文度量不同」，不代表它没有保住自己的拓扑特征。
  - **运行时（C++ 实现，约束凝聚聚类基于 Higra）**：
    - 合成 2D 标量场（合成数据规模 4×4 至 **2048×2048**，即最多约 419 万元素；Intel Core Ultra 9 285K，8 次运行取均值±标准差）：
      - 单次 Ward 凝聚聚类（参考基线）：**46.6 ± 1.93 s**
      - **FAL（有层次缓存）：74.3 ± 9.58 s**；**FAL（无层次缓存）：113 s**（缓存约省 1/3 时间）
      - **FA-SFC：18.0 ± 2.46 s**（约为 FAL 的 1/4，因为 superblock 降采样 4 倍）
      - Merge tree：26.3 ± 1.33 s
      - OLO（SciPy）：在 64×64 尺度上已需 **332 ± 104 s**（其 OLO 步骤是**三次方**增长），到 2048×2048 已不可行（表中为「–」未跑）
      - Data-driven SFC（原 MATLAB 实现）：64×64 时 3.67 ± 0.197 s，更大尺寸未跑（作者归因于实现而非方法本身，理论上其最小生成树步骤与静态边权同复杂度，应与本方法相当或更快）
    - **脑扫描（120×148×122）**：**FAL 31 s，FA-SFC 2.7 s**。
    - 定位：该构造被定位为**预计算**（ordering 算一次后复用），而非交互式渲染。
  - **参数研究（附录 C）**：混合权重 α 的取值在 Tiny ImageNet 上形成 Pareto 权衡曲线；α 增大时排序逐渐趋近 Hilbert 结构。α **不是调参目标**，其目的是在属性差异消失的均匀区域里**稳定**排序（否则纯属性驱动的排序变得任意、产生可见伪影），因此小值是预期工作区间。作者在所有数据集与实验中统一使用 **α = 0.2**，不做逐数据集调参。

---

## 局限性

- **特征恢复继承聚类的假设**：属性空间上重叠的特征（如 ensemble、时空数据中漂移的特征）可能无法被聚类分开，排序只能保持它能分出的区域连续。对 ensemble 而言，共享排序的做法是把各成员值当作属性向量，但**成员间漂移的特征会碎裂成交集**。
- **FAL 的跳变长度不设上界**：会打断细长或强分支特征（跳变跨越所有嵌套分支）。
- **FA-SFC 无法分辨比 superblock 更细的特征**，且分支内部排序由 Hamiltonian 环构造决定，**忽略层次结构**。作者建议未来方向：superblock 尺寸自适应特征边界 + feature-aware 的分支环构造，以兼两者之长。
- **实验仅限规则网格**：FAL 原则上适用于任意连通邻域图，但未在非结构化网格/粒子数据上评估；FA-SFC 依赖 2D/3D 预计算局部模式，推广到更高维时局部配置数组合爆炸，必须用闭式而非穷举来生成。
- **两个特征连贯性度量都需要已知特征区域**，因此只适用于合成场与标签纯由属性决定的标注数据；无 ground truth 时仍只能用既有轴。
- **多变量 merge tree 被排除**，因其不适用于多变量场且特征定义不同。
- **细节承载上限**：与任何线性化一样，单条 strip 内可分辨的元素数量是有限的。

---

## 相关工作

- **Space-Filling Curves（§1.1）**：Peano 曲线 [29]；Hilbert 曲线 [18] 与 Z-order (Morton) 曲线 [26] 是可视化中最常用的两种，Hilbert 通过旋转/反射保持相邻因而局部性最强，Z-order 可通过坐标位交错高效计算但在块边界产生长跳变。SFC 也是降维（如 Isildr [8]）与图布局（[27], [38]）的工具。
- **SFC in Visualization（§1.2）**：像素导向技术 [19]；MotionRugs [4] 及其扩展 SpatialRugs [21] / VIS [39] / VoroMap [34]；ensemble 与敏感性分析 [44], [12]；神经影像 [16]。数据驱动 SFC 源自 Matias & Shamir 的 **cover-and-merge** 构造 [24]，Dafner et al. [9] 用图像代价加权合并，Zhou et al. [44] 扩展到 3D 并加显式局部性项，Evers et al. [12] 用于参数敏感性，Chen et al. [7] 用 GNN 学习合并权重。
- **cover-and-merge 的两个结构性局限**（本文论证）：① 只产生**单一闭环**，跨越分隔域的特征必须至少穿越两次，即使完美权重也无法避免特征被切成两段；② 合并沿**最小生成树贪心**进行，每次只考虑两个相邻 circuit 的连接代价，局部最优会累积成反复离开又回到同一连贯区域的遍历。
- **Topology-Based Linearization（§1.3）**：contour tree / merge tree [6, 11]、topological landscapes [37]、nested tracking graphs [23]、**temporal merge tree maps** [20]（最相关的拓扑基线，基于树的线性化，但仅在有限程度上考虑空间排布，且只定义于单一标量场）。
- **Attribute-Based Linearization（§1.4）**：seriation 与矩阵/网络重排 [22, 3, 10]，谱方法（Fiedler vector）、通用降维 [31]、层次聚类 + **OLO**（Bar-Joseph et al. [2]）。这类方法的共同点是**只按差异度排序**，空间位置只能作为额外优化项而非硬约束；因此适用于无网格结构的数据（地理点集 [17]、图 [27]）。
- **与 OLO 的关系**：即便用**连通性约束的层次**（OLO-C）再事后按属性距离排叶子，OLO 仍会把等值但不连通的区域并排——即「事后排序步骤」的固有缺陷，实验证明链约束无法补救。

---

## 实现建议

- **实现难度**：**中—高**。核心链条（链式二分 + 约束凝聚 + 桥接 + superblock 查表 + Hamiltonian 环）逻辑清晰但边界情况多；作者已提供 Python + C++ 双实现且两版产出**完全相同的线性化**（有测试保证），可直接作为参考实现基线。
  - 对几何处理工程师而言，**最可复用的是核心的链式二分**：它与几何对象的拓扑无关，只依赖「连通邻域图 + 节点属性向量」，因此可以嫁接到网格简化、点云排序、体绘制切片排序等场景。
- **数值稳定性**：
  - Ward linkage 依赖平方欧氏距离 → 属性与坐标必须先做 min-max 归一化；坐标块要按维度数归一化，否则 3D 里坐标项会天然压过属性项。
  - **α 的取值不要调大**：作者明确指出 α 的作用是在均匀区域稳定排序，小值才是预期工作区间；坐标项权重过大反而会破坏属性连贯性（形成 Pareto 曲线的另一端）。
  - **约束代价的无穷值**：实现时不要真用 `inf` 参与浮点比较导致 NaN；建议用大常数或独立的可行性判定（判定只需「每个聚类含多少锚点」，是常数代价）。
  - **锚点测试是常数代价**：只需统计每个聚类含的锚点数，不必真的做邻接图遍历。
  - **数值精度**：所有比较（属性差、均值属性向量距离、方向选择）建议用 double；FA-SFC 的局部查表用整数索引，避免浮点比较。
- **适用场景**：
  - **线性化驱动的可视化**：spatio-temporal 堆叠显示（MotionRugs 风格）、ensemble 敏感性分析、地理空间数据、神经影像——凡是「把序列当域的地图来读」的场景都应报告 feature coherence。
  - **多模态医学影像的层级式选择**：FA-SFC 支持两级选择（先选 edema，再在 edema 内解析出两个不连通的肿瘤区域），这正是「不连通但属性相似的区域必须能被分别选中」的需求。
  - **不适合**：需要交互式实时重算的场景（构造被定位为预计算）；非规则网格数据（FA-SFC 不支持，FAL 尚待验证）。
- **开源参考**：
  - 作者代码：https://github.com/m-schmitz-code/feature_aware_space_filling_curves （C++ 核心 + Python 版，含 superblock 查表与验证脚本）
  - **Higra**（Perret et al. 2019）：作者用它做约束凝聚聚类的底座 —— `higra::graph::hierarchical_clustering`、`higra::graph::labeling_ZKW_HU` / `labeling_minima`、以及 `higra::graph::` 的 MST 工具。若要自研，C++ 侧可参考 Higra 的互斥集/并查集式结构；Python 侧可用 `scipy.cluster.hierarchy`（但需自行实现连通性约束与锚点规则，效率远低于 Higra）。
  - **libigl**：本文不涉及网格算子，但若要迁移到三角网格/点云邻域图，可借 `igl::adjacency_matrix`、`igl::massmatrix`、`igl::points_inside_component` 构造 1-ring / k-NN 邻域图，并用 `igl::winding_number` 或 `igl::signed_distance` 做隐式场符号一致性检查。
  - **CGAL**：`CGAL::Polygon_mesh_processing::connected_components`（求连通子区域，替代自写 BFS）、`CGAL::Graph_traits` / `CGAL::adjacency_list`（建邻域图并跑约束凝聚）、`CGAL::Unique_hash_map`。
  - **Zhou et al. 的 Hamiltonian 环构造**（data-driven SFC）用于 FA-SFC 分支解决；原 MATLAB 实现见 https://github.com/liaoyang/space-filling-curves 。

---

## 相关笔记

- [[2026-12-30-DAILY-SUMMARY]]
