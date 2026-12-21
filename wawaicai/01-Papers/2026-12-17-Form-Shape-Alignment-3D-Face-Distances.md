---
title: "Form, Shape, Alignment: What Should 3D Face Distances Preserve?"
arxiv: 2612.29015
date: 2026-12-17
tags: [几何处理, 几何, 三维人脸, 形状分析, 点云深度学习, ICP配准, 形态测量学]
source: arxiv
---

# Form, Shape, Alignment: What Should 3D Face Distances Preserve?

## 一句话总结
本文指出人脸网格比较中"配准方式"隐式决定了距离度量的是 **form（保留物理尺寸）** 还是 **shape（去除尺寸）**，并提出两个**不需要逐对配准**的几何参考基准（form reference FR / shape reference SR），基于 Kendall 尺寸-形状分解给出"每脸一个尺寸估计 + 每对一个形状距离 → 毫米级 form 距离"的组合配方（使刚体 ICP 与可变形模型拟合在 15 个设定中的 14 个上与 FR 更一致），并用单次前向的学习编码器 **FORMA** 蒸馏该配方，使 10,000 个网格的全部两两距离在约 1 分钟内算完。

## 问题定义
不同扫描仪/重建方法产出的人脸网格拓扑不同，无法逐顶点直接比较。现有方法通常先**配准（align）**再比较，但配准会**掩盖**尺寸与形状上的重要差异：刚性配准保留尺寸差异、允许缩放则消除尺寸、非刚性配准更进一步形变表面（此时"测量形变后残差"与"用形变找对应点、在原始未形变表面上测距"是两个不同的问题，且结论相反）。

核心问题因此是：**一个 3D 人脸距离到底应该保留哪些几何差异？** 统计形状分析中的 form（保留物理尺寸与比例）与 shape（去掉整体尺寸、只比比例）各描述不同方面的面部几何，没有普适优胜者——物理尺寸对测量面部变异、区分个体重要，比例对感知相似性更重要。

困难在于：需要一个**不依赖被测配准方法本身**的几何参考，才能评估一个距离究竟保留了 form 还是 shape。

## 核心方法

### 1. 基准与两个参考距离
- 用 **FLAME 2020 模板**定义共同面部区域（1,478 个对应表面点），一次性转移到每个 3D morphable model 的平均模板上（固定自动映射）。
- 每个身份**做一次**不带缩放的刚性对齐到共同平均模板，坐标以**毫米**表达。HIFI3D 与 FaceVerse 未声明单位，故对每个模型施加一个缩放因子，使其平均瞳距为 63 mm（成人均值），身份间的尺寸差异不变。
- 面积加权质心 $\mu_i$；**质心尺寸** $S_i=\|\mathbf{a}_i-\mu_i\|_w$（$w$ 为固定面积权重、跨所有脸共享的 RMS 范数）；**归一化构型** $\mathbf{z}_i=(\mathbf{a}_i-\mu_i)/S_i$。
- **form reference (FR)**：$d_{\mathrm{FR}}(i,j)=\|\mathbf{a}_i-\mathbf{a}_j\|_w$（毫米级，保留尺寸）。
- **shape reference (SR)**：$d_{\mathrm{SR}}(i,j)=\|\mathbf{z}_i-\mathbf{z}_j\|_w$（只比比例，与物理尺寸无关）。
- 二者由经典 **Kendall 尺寸-形状分解**联系：
$$d_{\mathrm{FR}}^{2}(i,j)\approx (S_i-S_j)^2 + S_i S_j\,d_{\mathrm{SR}}^{2}(i,j). \tag{1}$$
  第一项是整体尺寸差，第二项是被两个脸的尺寸加权的形状差。该式略去了质心位移项（贡献可忽略）。

### 2. 评估协议
因各方法输出的距离尺度不同，比较**排名**而非数值：对同一身份对，计算方法排名与 FR/SR 排名的 **Spearman 相关系数**。
- **数据**：HIFI3D、FaceScape、FaceVerse（各 100 身份的验证集）；FaMoS（15 个被试的 150 个真实扫描，参考由 FLAME 配准获得）；Ava-256（200 个留出测试身份 + 56 个用于基线与少样本适配的独立被试）。
- **离散化**：每张脸生成 5 个网格变体——original / smoothed / decimated / upsampled / noisy；评估每对身份间**全部 20 种有序变体分配**，合成数据集每个 99,000 次比较，Ava-256 398,000 次，合计 695,000（未计配准失败）；FaMoS 贡献 105 个身份对。
- **预注册测试**：在看到 Ava-256 测试被试之前写下 9 个比较；仅这 9 个声称统计显著性（对 9 次检验做校正）。某测试在 >5% 比较失败时判为 unresolved。

### 3. size-and-shape 组合配方
Kendall 分解给出直接配方：**每脸一个尺寸 + 每对一个形状距离 → form 距离**。
- **可变形模型拟合**：分别拟合 GNM Head 或 FLAME 2023；拟合出的身份网格有已知模型对应点，映射到共同 1,478 点区域（尺度保持参考系）。这些点的质心尺寸给出 $\hat S_i$，其归一化构型间距离给出 $\hat d_P(i,j)$。拟合会把身份拉向模型均值、低估形状差，故用 $k$ 调整两者相对权重。
- **刚体 ICP**：不拟合模型，$S_i$ 取整个输入网格的质心尺寸；把每个网格归一化到单位尺寸后做刚体 ICP，closest-point 残差给出 $\hat d_P(i,j)$（只近似 SR，因为不比较已知对应点）。
- **组合公式**：$d_F(i,j)=\text{Eq.}(1)$，以 $\hat d_P$ 代替 $d_{\mathrm{SR}}$，以常数 $c$ 代替 $k$。$c$ 在留出的合成对上学得（与 $k$ 同样规则），因为训练损失只把 code 距离固定到某个尺度。

### 4. FORMA 编码器
- **输出**：size head 回归中性脸的**对数质心尺寸** $s_i$，给出 $S^i=e^{s_i}$（毫米）；shape head 产生 **256 维** code $\mathbf{u}_i$，形状距离 $d_P(i,j)=\delta\|\mathbf{u}_i-\mathbf{u}_j\|$（$\delta=0.244$ 为训练目标的固定归一化尺度）；form 距离用 Eq.(1)（以 $c$ 代替 $k$）。
- **输入**：每个网格先中心化并定向到共同 face-forward 系。有已知模板的用模板对应点一次性确定的刚体旋转（**不做缩放**）；FaMoS 扫描用 7 个地标定向与裁剪，并把估计的尺度**撤销**以保留物理尺寸。**两种流程都不做身份对之间的对齐。**
- **架构**：FORMA 定义表示与训练目标而非特定网络。默认用 **DiffusionNet**（4 个宽度 128 的 block）；其几何算子做了归一化而输入坐标保留物理尺寸；不要求共享顶点顺序（但**不保证**对重网格化不变）。池化特征送入 size 与 shape 两个 head。也实现 PointNet 与 **DGCNN**（处理采样点而非网格）。
- **训练**：在 3D morphable model 的合成人脸上训练（对应点已知）。对每个训练身份算其中性质心尺寸与它到其他身份的 SR 距离，作为训练目标。**对应点只用于构造目标，推理时不需要任何参考对应点。**
  - size head：回归对数质心尺寸；
  - shape code：训练使 code 距离既在**相对幅度**上遵循 SR（用 stress loss），又在**顺序**上遵循 SR（用 ranking loss）；
  - 两个增强：① 同一身份的不同离散化/裁剪/表情共享其中性目标，**identity-consistency loss** 把它们的 code 拉近；② 网格被随机在 0.8–1.25 间缩放，迫使 size head 跟踪物理尺寸而非忽略它。
- **训练变体**：**FORMA-Compact**（BFM + ICT-FaceKit + GNM Head，是预注册测试用的模型）；**FORMA-Open**（GNM Head + ICT-FaceKit + FLAME 2023 Open，仅开放许可模型，且**看不到**三个验证生成器）；**FORMA-Full**（加入更多生成器含那三个，另加独立 FaMoS 被试，更大训练预算）。

## 创新点
- **显式的 form / shape 几何参考基准**：不依赖逐对配准，可用于评估任意方法究竟在测 form 还是 shape。
- **证明"对齐方式决定距离语义"**：在未见真实被试上，去除尺寸会使与 FR 的一致性显著下降；因此必须先声明距离意图。
- **size-and-shape 组合配方**：用 Kendall 分解把"每脸尺寸 + 每对形状距离"组合成毫米级 form 距离，无需任何额外网络训练（只标定常数 $k$ 或 $c$），却能提升既有注册与拟合方法（15 个设定中 14 个）。
- **FORMA**：把该配方蒸馏为单次前向的可复用表示（size + shape code），无需逐对配准、无需逐网格拟合即可给出 form 与 shape 两种距离。
- **人类感知与身份识别的分离结论**：保留尺寸有助于跨真实扫描识别同一身份，而人类相似性判断主要依赖 shape。
- **稳健的量化协议**：695,000 次跨 5 种离散化变体的比较 + 预注册检验 + "移除尺寸"效应的 18 种替代对齐验证。

## 关键公式与算法流程
- $S_i=\|\mathbf{a}_i-\mu_i\|_w$，$\mathbf{z}_i=(\mathbf{a}_i-\mu_i)/S_i$；
- $d_{\mathrm{FR}}(i,j)=\|\mathbf{a}_i-\mathbf{a}_j\|_w$，$d_{\mathrm{SR}}(i,j)=\|\mathbf{z}_i-\mathbf{z}_j\|_w$；
- **Eq.(1)**（Kendall 分解）：$d_{\mathrm{FR}}^{2}(i,j)\approx(S_i-S_j)^2+S_iS_j\,d_{\mathrm{SR}}^{2}(i,j)$；
- **Eq.(2)**（组合配方）：$d_F(i,j)$ 由 Eq.(1) 得到，$d_{\mathrm{SR}}$ 换成 $\hat d_P$，$S$ 换成 $\hat S$，并以标定常数 $c$ 代替 $k$；
- FORMA：$S^i=e^{s_i}$；$d_P(i,j)=\delta\|\mathbf{u}_i-\mathbf{u}_j\|$，$\delta=0.244$；
- 评估：Spearman 秩相关；人类判断一致性用 CCC（Lin's concordance）；身份识别用 rank-1 准确率与 mAP。

**算法流程（复现 FORMA 距离）**：
1. 预处理：中心化 + 定向到 face-forward 系（模板对应点刚体旋转，或 FaMoS 7 地标 + 撤销尺度）；
2. 单次前向编码器推理 → size head 输出 $s_i$（→ $S^i$）与 shape head 输出 $\mathbf{u}_i$；
3. 任意两网格：形状距离 $d_P=\delta\|\mathbf{u}_i-\mathbf{u}_j\|$；
4. form 距离：$d_F=\sqrt{(S^i-S^j)^2+S^iS^j\,d_P^2}$（式 (1) 的组合形式，$c$ 标定在合成对上）。

## 复杂度分析
- 时间复杂度：$O(N)$ 编码（DiffusionNet 4×128 block，$N$ 为顶点数）；两两距离 $O(M^2d)$（$M$ 网格数，$d=256$）；对比刚体 ICP 基线 $O(M^2N\log N)$、3DMM 拟合 $O(M\cdot\mathrm{opt})$
- 空间复杂度：$O(N)$ 编码特征 + $O(Md)$ 存储可复用表示（size + shape code），无需逐对配准结果
- **两两距离**：$O(M^2)$，$M$ 为网格数，但每对只需 $O(d)$（$d=256$）向量运算。10,000 个网格全部两两：DGCNN-Open **1.25 分钟**；DiffusionNet 编码器约 **42 分钟**；refined fits **14–35 分钟**；刚体 ICP 预计 **2.4 天**（均为 16 CPU 核 + 1 张 V100）。
- **刚体 ICP 基线**：每对 $O(N\log N)$（配准）且需 $O(M^2)$ 对配准 → 总体 $O(M^2N\log N)$，是 FORMA 的主要成本来源。
- **3DMM 拟合**：每网格一次优化（非成对），成本 $O(M\cdot\mathrm{opt})$。
- **参考距离构造**：每身份对 $O(P)$（$P=1478$ 对应点），全对 $O(M^2P)$。

## 实验与结果
- **数据**：HIFI3D / FaceScape / FaceVerse（合成 3DMM，验证）；FaMoS（15 被试 150 真实扫描）；Ava-256（200 留出测试身份 + 56 独立被试）；1,478 个对应表面点。
- **基线**：刚性 ICP、尺寸归一化 ICP、逐对尺度估计（NoW 式）、成对非刚性 ICP、非刚性残差、非刚性对应点残差、模板注册、FLAME / GNM Head 拟合、varifold / currents / Gromov-Wasserstein 距离、渲染特征（DreamSim 类）、PointNet / DGCNN 编码器、FORMA 三种训练配置。
- **关键数字**：
  - 逐网格尺寸归一化使与 FR 的 Spearman 一致性下降 **0.119**；逐对尺度估计下降 **0.127**（两者在预注册检验中均显著）；反之尺寸归一化使与 SR 的一致性**上升 0.123**（95% CI [0.070, 0.173]），但 FaceScape / FaceVerse 上不成立。
  - 尺寸在 Ava-256 上只占 FR 平方距离的中位 **17%**，但**仅靠尺寸**排序身份对的相关已达 **0.686**——小部分距离决定了大部分排名。
  - 非刚性**仅用作找对应点**、在原始刚性对齐面上测距：在 FaceScape 验证子样本上使与 FR 的一致性比刚体 ICP **提高 0.172**；约五分之一的拟合失败被剔除。
  - **组合配方**（无需训练网络，只标定 $k$/$c$）：跨 5 个数据集在 **14/15** 个设定中提升与 FR 的一致性；Ava-256 上刚体 ICP 从 **0.624 提升到 0.712**（+0.087，95% CI [0.042, 0.138]）；refined GNM 与 FLAME 拟合同样改善。唯一例外是 FaceVerse 上的刚体 ICP（那里尺寸只占 FR 平方的 4%）。
  - **FORMA-Open / FORMA-Full / DGCNN-Open** 在 Ava-256 上与 FR 一致性达 **0.735**（高于刚体 ICP 0.11，但与"组合后的刚体 ICP"仅差 0.02 且区间含 0）。
  - **毫米级误差**：FORMA-Compact 中位偏 6.6 mm；FORMA-Open 0.86 mm；FORMA-Full 0.87 mm；DGCNN-Open 1.08 mm；带精修与组合的拟合更差；刚体 ICP + 组合最低。
  - **人类判断一致性**：去除尺寸的距离（FORMA-Open shape 距离、尺寸归一化刚体 ICP、DreamSim）与人的一致率都在 **76%–77%**；保留尺寸的距离差得多——FORMA-Open form 距离仅 **23%**，刚体 ICP **45%**。人像实验中 **77%** 的回答偏好 shape reference。
  - **重网格化稳健性**：FORMA-Compact 与 DGCNN-Open 在离散化改变或重采样到另一模板时，rank 相关保持 **>0.93**；FORMA-Open 在 FaceScape 上较不稳定。
  - **检索后验证（retrieve-then-verify）**：FaMoS 上 FORMA-Open 先排全库，刚体 ICP 只对最好的 10 个候选重排；ICP 只跑 **9.4%** 的配对却恢复出全对 ICP 的 rank-1 准确率 **0.947**；配合 DGCNN-Open 阶段，10,000 扫描预计 **8 分钟**（但 mAP 低于全对 ICP）。
  - **预注册结论**：FORMA-Compact **未**被证明比刚体 ICP 更准（差约 0.02，不显著）；只在"配准到共同模板"上显著更优；两项对成对非刚性 ICP 的测试因配准失败率 >5% 而 unresolved。

## 局限性
- 论文**明确**主张 FORMA 是"更低成本、相近误差"，而非"更准的距离"；FORMA-Compact 未被证明优于刚体 ICP。
- FR/SR 是**几何约定**而非独立的解剖学 ground truth；FORMA 又是用同样方式构造的参考来训练的（循环性）。
- 参考区域（FLAME 2020 上的 1,478 点）是人工选择的；FaMoS 上用于拟合的区域选在被评估的扫描上；用于给组合拟合打分的面部区域是在看过 Ava-256 结果之后才选的——这些"事后选择"限制了结论强度。
- 距离评估基于**排名相关**（Spearman），不是绝对量纲一致；不同方法尺度不同不可直接比较。
- 配准方法有可观失败率（成对非刚性 ICP 约 9% 失败，Ava-256 上导致测试 unresolved）；拟合约五分之一失败并被剔除。
- **在可见面部区域变化或表情强烈时，编码器性能会显著退化**。
- DiffusionNet 虽不需共享顶点顺序，但**不保证**对重网格化不变（仅实测 rank 相关 >0.93）。
- 尺寸的"解耦"依赖 $c$/$k$ 的标定，需在合成对上做（几何约定）。
- 人类研究的部分结论为 post hoc 分析。

## 实现建议与开源参考
- **代码**：https://github.com/Pampaj7/FORMA （含基准代码与从授权源数据生成参考的实现；FORMA-Open 与 FORMA-DGCNN-Open 权重在许可审核后发布）。
- **libigl**：`igl::read_triangle_mesh` 读网格；`igl::signed_distance` / `igl::point_mesh_squared_distance` 可实现"closest-point 残差"（刚体 ICP 的形状距离）；`igl::signed_distance` 也可用于生成形变对应点。
- **OpenMesh / trimesh**：`trimesh.load` + `trimesh.proximity.closest_point` 可替代 `igl::point_mesh_squared_distance`；`trimesh` 的 `sample_surface` 供 DGCNN 的点采样。
- **CGAL**：`CGAL::Point_set_3` / `CGAL::AABB_tree`（`AABB_tree` + `_squared_distance`）实现高效的最近点查询与 ICP 的可容许对应搜索。
- **PyTorch Geometric**：DiffusionNet 实现（4×128 block，`DiffusionNet` 的 edge/vertex 卷积）；DGCNN 实现（EdgeConv + `max` 池化）。
- **可变形模型**：FLAME 2020 / FLAME 2023 Open（`flame` PyPI 包）、GNN Head、ICT-FaceKit、BFM（Basel Face Model）。
- **PMP**：无直接对应；`PMP::Normal` 与本文的形变/对应无关。
- **Gmsh / trimesh 的网格工具**：`trimesh` 的 `remesh.subdivide` 可生成 decimated/upsampled 变体做稳健性测试；`gmsh` 可对网格做 uniform remeshing 作为 "remeshing" 鲁棒性测试的替换。
- **统计**：Kendall 尺寸-形状分解（Dryden & Mardia 统计形状分析）；Spearman、CCC（Lin's concordance）、stress loss（Chambert 三角不等式型）、ranking loss（pairwise margin ranking）。

## 与已有笔记的关系
- [[2026-04-03-Non-Rigid-3D-Shape-Correspondences.md]] — 非刚性形状对应，与本文的配准/对应策略直接相关。
- [[2026-11-11-Geo-FlashAttention-Spatial-Spectral-Shape-Correspondence.md]] — 形状对应与匹配。
- [[2026-11-23-FACET-Regional-Parametric-Head-Model.md]] — 参数化头部模型（与 FLAME/GNM 类 3DMM 相对应）。
- [[2026-11-23-FaceRiff-Text-to-3D-Face-Asset-Geometric-Conditioning.md]] — 人脸资产的几何条件化。
- [[2026-11-23-FaceRiff-Text-to-3D-Face-Asset-Geometric-Conditioning.md]] / [[2026-11-23-FACET-Regional-Parametric-Head-Model.md]] — 人脸几何处理主题。
- [[2026-12-16-SA2026-Test-of-Time-Region-Annotation-3D-Shapes.md]] — 3D 形状区域标注。
- [[2026-12-02-Computing-Metric-Shape-Space-Tori.md]] — 度量形状空间，与 form/shape 分解思想相通。
- [[2026-10-16-AdaHIsomap-Homology-Preserving-Dimensionality-Reduction.md]] — 降维表示学习。
- [[2026-11-03-Mesh-Agnostic-Refinement-Body-Shapes.md]] — 网格无关的身体形状。
- [[2026-11-30-ICAD-Search-Based-CAD-Reconstruction.md]] — 搜索式重建。
- [[2026-09-05-Self-Supervised-Surface-Consistency-Point-Editing.md]] — 自监督表面一致性。

## 可视化建议
- Figure 1 复现：R / A / B 三张脸 + 逐顶点到 R 的距离着色；对比"刚性配准（保留尺寸）找 B 更近"与"逐对缩放 / 尺寸归一化 + 非刚性配准（去除尺寸）找 A 更近"，并标注 75% 人类偏好 A。
- Figure 3 复现：三条"对齐流水线"（尺寸归一化 → 逐对尺度 → 非刚性残差）逐步损失与 FR 的 Spearman 一致性，附 95% 置信区间；Ava-256 上标 unresolved 的开口标记。
- Table 2 热图：5 个数据集 × FR/SR 两列 × 各方法（rigid ICP、size-normalized ICP、non-rigid ICP、FLAME fit、GNN fit、DreamSim、PointNet、DGCNN、FORMA-Compact/Open/Full）的 Spearman ρ，标注 0.735 / 0.712 等关键值。
- 成本-精度散点图（Fig. 4）：横轴为 10,000 网格全对比较时间（对数轴，1.25 min → 2.4 天），纵轴为与 FR / SR 的 Spearman；标出 DGCNN-Open、FORMA-Open、refined fits、rigid ICP。
- 人类一致性条形图：FORMA-Open shape 77%、rigid ICP shape 76%、DreamSim 76% vs FORMA-Open form 23%、rigid ICP form 45%。
- 毫米误差条形图：FORMA-Compact 6.6 mm、FORMA-Open 0.86、FORMA-Full 0.87、DGCNN-Open 1.08。
- 重网格化稳健性热图（Table 4）：离散化改变 vs 重采样到另一模板的秩相关矩阵。
- 检索-验证流水线示意：FORMA 粗排 → ICP 对 top-10 精排 → rank-1 0.947、ICP 配对仅 9.4%。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-12-17（v1, Thu, 17 Dec 2026 16:01:35 UTC），文件名日期按实际提交日期修正为 2026-12-17。*
