---
title: Fast Normal Integration for Photometric Stereo Using Coarse-to-Fine Meshing
arxiv: 2612.30313
date: 2026-12-18
tags: [几何处理, 几何, 光度立体, 法向积分, 自适应网格化, 四次误差度量, 三角网格]
source: arxiv
---

# Fast Normal Integration for Photometric Stereo Using Coarse-to-Fine Meshing

## 一句话总结
把光度立体的法向积分从「自顶向下（高分辨率网格 + 逐级删点）」翻转为「自底向上（低分辨率 CDT + 按 QEM 收益逐级加点）」的 coarse-to-fine 自适应网格生成框架，使网格生成不再是瓶颈，在保持 SOTA 精度的同时把整个积分流水线提速一个数量级。

## 问题定义
**法向积分（normal integration）** 是光度立体（photometric stereo）的核心步骤：由观测到的法向场 $\bm{n}:\Omega\to S^2$ 重建连续曲面 $\bm{x}:\Omega\to\mathbb{R}^3$。

传统**像素级**方法在规则图像网格上最小化能量泛函，需要求解巨大的稀疏线性系统。致命缺陷是**二次方标度**：分辨率翻倍则变量数变为 4 倍，现代高分辨率相机的积分耗时可达数小时。根本原因是规则网格无法自适应——为了重建一小块精细细节，必须在整个图像（含大片平坦区）用均匀高分辨率。

近期的**基于网格（mesh-based）**方法用稀疏自适应三角网格代替像素网格，根据法向图提取局部表面复杂度、局部自适应调整三角形密度，把线性系统规模大幅缩减，积分时间从数小时降到数分钟。但它们引入了**新瓶颈**：

> 现有网格方法都是 **top-down**：先用高分辨率网格初始化（每像素两三角形），再花大量算力识别并删除过采样区域中的冗余顶点。**网格创建阶段处理的大部分顶点最终并不属于最终网格。**

论文要解决的就是这个结构性浪费。

## 核心方法
**Coarse-to-fine 自适应网格生成框架**，三阶段：

### 4.1 初始化：极低分辨率 CDT
- 提取图像前景的**多边形轮廓**并简化去除阶梯伪影。
- 对简化后的多边形轮廓构造 **Conforming Delaunay Triangulation (CDT)**，保留轮廓点与轮廓边，**非凸边界与内部孔洞自动处理**。
- 关键洞察：**前景的像素面积随空间分辨率二次增长，而轮廓周长只线性增长** —— 因此初始网格的规模与像素数解耦。

### 4.2 细分：通过边分裂选择性加点
用**边分裂**插入顶点。对边 $e\in\mathcal{E}$ 分裂产生新顶点 $v_{\rm new}$，只有与 $e$ 共享面的 4 个顶点（两个端点 + 两个对顶点）受影响。论文不去重算昂贵的 QEM，而是**估计保守上下界**：

- **相邻顶点** $v_1,v_3$：分裂使其 star 缩小 $S'_v\subset S_v$，被积函数非负故 $q'_v\le q_v$；理想情况最多把两个分裂面的贡献降到 0，故
$$q'_v\ge q_v-\sum_{f\in\mathcal{F}_e}Q_f(\bm{x}_v)\quad\text{（记为 }\mathcal{Q}'_v\text{）}$$
- **对顶点** $v_2,v_4$：分裂只把 star 分割成更多三角形，不改变积分域，故近似 $q'_v\approx q_v$。
- **插入顶点**：原边两侧的两个三角形成为新顶点的 star，最优分裂位置为
$$\bm{x}_{\rm new}=\arg\min_{\bm{x}\in e}\left(\sum_{f\in\mathcal{F}_e}Q_f(\bm{x})\right)$$
用该最优值作 $q'_{v_{\rm new}}$ 的上界、0 作下界。

**收益分数**定义（用 $d(x,y)=|x-y|$，$d(x,\mathcal{Y})=\min_{y\in\mathcal{Y}}d(x,y)$）：
$$\beta_e:=\sum_{v\in\mathcal{V}_e}\big(d(\tau,q_v)-d(\tau,\mathcal{Q}'_v)\big)-d(\tau,\mathcal{Q}'_{\rm new})$$
即分裂使「QEM 到目标阈值 $\tau$ 的绝对偏差总和」减少量为正则有益（$\beta_e>0$）。这一「绝对偏差减少」的思路模拟了后续对齐步骤的预期行为，并呼应 **Gersho 猜想**（对齐后 QEM 在各顶点上近似均匀分布）。

若直接给**顶点目标数**（令 $\tau=0$），收益简化为
$$\beta_e=\sum_{v\in\mathcal{V}_e}\sum_{f\in\mathcal{F}_e}Q_f(\bm{x}_v)$$
即边端点邻接面对 QEM 贡献越大越值得分裂，退化为贪心边选择。

算法按收益从大到小处理边分裂，分裂后更新受影响边的收益，直到无有益分裂或达到目标顶点数。

### 4.3 顶点与边对齐
交替进行「细分 + 对齐」（对齐用 Heep et al. 的 QEM 对齐：移动顶点与翻转边，使顶点与边对齐到表面的脊与谷）。**不做一次性到位**——因为一次性细分后对齐虽能改善 QEM，但顶点会落在「若早期正确对齐本不需要」的区域，留下 CDT 伪影。迭代交替使误差逐轮下降。

### 4.4 完整流水线
网格分辨率两种控制方式：**顶点目标数** 或 **质量目标阈值 $\tau$**。细分摊到 **10 次迭代**，每次后接对齐；中间步用更低的顶点目标/更高的误差阈值，从 CDT 初始顶点数或 $Q_v$ 初始均值**指数逼近**最终目标。

### 背景：基于法向泛函的积分
采用 Cao et al. 的法向（而非梯度）泛函形式，统一正交/透视投影：
$$E_{\text{Int}}=\int_{\Omega}\left\|\langle\bm{n},\bm{r}\rangle\cdot\begin{pmatrix}\partial_u z\\ \partial_v z\end{pmatrix}+D\cdot\begin{pmatrix}n_x\\ n_y\end{pmatrix}\right\|^{2}du\,dv$$
正交投影时 $\bm{r}=\bm{e}_z,\ D=1$；透视时 $\bm{r}=\bm{C}^{-1}(u,v,1)^T$，$D$ 为焦距倒数。真实深度为 $\exp(z)$。泛函只含 $z$ 的导数 → 尺度二义性（单目 PS 的固有限制）。

### 屏幕空间重网格化能量（QEM 度量）
$$E_{\rm Mesh}(\{\bm{x}_v\}_{v\in\mathcal{V}}):=\sum_{v\in\mathcal{V}}\int_{S_v}\|\bm{x}_v-\bm{y}\|_{\bm{M}(\bm{y})}^2\,dA(\bm{y})$$
其中各向异性度量
$$\bm{M}(\bm{y})=(\bm{n}\otimes\bm{n})(\bm{y})+\lambda\cdot\bm{I}_3$$
捕捉局部形状，小 $\lambda$ 正则在平坦区给出良定义行为。逐面积分 $Q_f$ 可**只用法向图**算出（$\bm{x}_v$ 与 $\bm{y}$ 共面，平面可由法向快速估计，无需完整积分），再按 star 组装 $Q_v=\sum_{f\in\mathcal{F}_v}Q_f$。

## 创新点
- 提出**从粗到细**的三角网格生成方案：从极低分辨率 CDT 出发，仅在欠采样的细节区域按 QEM 引导选择性加点，**只处理最终会保留的顶点**。
- 首次用**保守上下界**（相邻顶点 / 对顶点 / 插入顶点三类）代替 QEM 全量重算，把边分裂的收益判据做成 $O(1)$ 局部可计算。
- 提出基于「QEM 到阈值 $\tau$ 的绝对偏差减少量」的**可解释收益分数** $\beta_e$，同时支持顶点数与质量阈值两种分辨率控制。
- **细分与对齐交替**的迭代策略（而非一次性细分 + 后对齐），消除了残留的 CDT 伪影。
- 大量实验证明：mesh creation 阶段的加速直接转化为整条积分流水线的加速，同时保持甚至提升 SOTA 精度。

## 关键公式与算法流程
**离线（每帧法向图输入）**
1. 提取前景多边形轮廓 → 简化去阶梯 → 构造 **CDT** 得到极粗初始网格。
2. 初始化 $Q_v$（每顶点 star 的 QEM 累加），按目标数或阈值 $\tau$ 设定分辨率策略。

**迭代（10 轮）**
3. 对所有边计算收益 $\beta_e$（顶点目标模式用 $\beta_e=\sum_{v}\sum_f Q_f$）。
4. 按 $\beta_e$ 降序选边；用 $\arg\min_{\bm{x}\in e}\sum_f Q_f(\bm{x})$ 计算新顶点位置，执行边分裂（更新四个受影响顶点的 $Q$ 界与新顶点的界）。
5. 执行 QEM 对齐：移动顶点 / 翻转边，使顶点与边贴合表面脊谷。
6. 中间步的目标数/阈值按指数逼近最终值。

**积分**
7. 用三角网格上的法向泛函离散（Cao et al. 的连续深度图离散化，Heep et al. 的变体）求解稀疏最小二乘 → 得到每顶点深度，逐顶点线性插值出像素级深度。

**误差度量**
$$\min_{\mu}\frac{1}{|\mathcal{P}|}\sum_{p\in\mathcal{P}}\begin{cases}(\hat z_p-z_p+\mu)^2&\text{orthographic}\\(\hat z_p-\mu\cdot z_p)^2&\text{perspective}\end{cases}$$
（与 GT 刚性对齐后，吸收尺度二义性）

## 复杂度分析
- **像素基线**：$O(N_{\rm pix})$ 变量 + 稀疏线性求解，$N_{\rm pix}$ 随分辨率二次增长（8192×8192 → 6.7e7 变量），求解数小时级。
- **Top-down 网格方法**（isotropic / anisotropic）：$O(N_{\rm pix}\log N_{\rm pix})$ 建网格（**大部分顶点被丢弃**）+ $O(N_{\rm mesh})$ 积分。
- **本文 coarse-to-fine**：CDT 初始网格 $O(|C|)$（$|C|$ = 轮廓点数，随分辨率仅线性增长）；每次细分步只处理**新增**的边，累积 $O(N_{\rm final}\log N_{\rm final})$；**只处理最终保留的顶点**，无冗余工作 → 网格生成阶段显著低于 top-down。
- **积分阶段**：$O(N_{\rm mesh})$ 变量（稀疏），$N_{\rm mesh}\approx 200\text{k}$ vs 像素 $6.7\times10^7$。
- **空间复杂度**：$O(N_{\rm mesh})$（顶点/面/稀疏矩阵），比像素法省 2–3 个数量级。

## 实验与结果
**数据集**：DiLiGenT-MV（55 物体 × 2020 视图，612×512）、LUCES（14 物体单视图，2048×1536）、合成高分辨率（3 物体，512×512 到 8192×8192）。

**基线**：像素级 SfG、IPF、BNI、ShadowPatch（后两者关闭不连续处理以保证公平）；网格级 isotropic (Heep et al. 的 'low/mid/high' 质量设置) 与 anisotropic（按匹配顶点数）。

**Fig. 1 主结果**（8192×8192 法向图）：

| 方法 | 顶点/像素 | 耗时 | RMSE |
|---|---|---|---|
| Pixel-based (Cao et al.) | 1.72 M 像素 | 77 s | 12.95 |
| Isotropic 网格 | 54 k 顶点 | 116 s | 13.73 |
| Anisotropic 网格 | 10 k 顶点 | 421 s | 14.96 |
| **本文** | **200 k 顶点** | **73 s** | **12.70** |

在相同耗时下，像素法只能处理 2048×2048 分辨率；本文在几何分辨率高 3 倍的情况下误差反而更低、耗时相近。

- **质量-时间曲线（Fig. 3）**：在相同 runtime 下，本文优于像素级与网格级全部基线；顶点数比前景像素少约 **95%**，耗时约为像素法的 **10%**。
- **DiLiGenT-MV（Table 1）**：最高质量设置下本文 RMSE 一致优于两个网格基线，并达到甚至超过像素基线水平；同时 'high' 质量网格的顶点数通常比前景像素少 **90%**。
- **LUCES（Table 2，透视投影）**：通过 $\tau\in\{2,64,2048\}$ 间接控制网格密度；$\tau=2$（最高质量）时结果非常接近像素基线 ShadowPatch；$\tau=2048$ 保留整体形状与粗略特征，$\tau=2$ 甚至能重建胸像底部的铭文细节。
- **消融（Fig. 6，LUCES 的 Squirrel，5000 顶点）**：单次直接细分 **2.62 mm** → 单次细分+后对齐 **2.32 mm** → 交替细分+对齐（本文）**2.27 mm**。单次细分留下可见 CDT 伪影，后对齐可消除但仍不如交替策略。
- **代码**：https://moritzheep.github.io/coarse-to-fine-screen-meshing

## 局限性
- **尺度二义性未解决**：能量泛函只含 $z$ 的导数，单目光度立体无法确定绝对尺度；作者提出未来与**多视图重建**框架结合以规避。
- **只面向连续曲面**：不连续性（尖锐棱边）难以融入基于网格的积分，主要因为**难以让网格边对齐到这些几何边界**。
- **单视图方法**：无多视图一致性约束。
- **依赖 CDT 质量**：初始 CDT 的边长分布与后续插入策略耦合，形态学各向异性网格的 CDT 退化问题仍需处理。
- **收益分数是保守近似**：对顶点取 $q'_v\approx q_v$、对新顶点取下界 0，可能低估部分分裂的真实收益。
- **未与连续组件法（continuous components / patch 对齐）结合**：论文把后者视为互补技术而非替代。

## 实现建议与开源参考
- **CDT 构造**：CGAL 的 `CGAL::Polygon_mesh_processing::triangulate_polygon`（带洞处理）或 `CGAL::Triangulation_2`；`libigl::triangle` 也支持 CDT（`igl::triangle` 的 `CDT`/`refine` 选项，`M`/`q` 开关控制 constrained/quality）。
- **轮廓提取与简化**：OpenCV `findContours` + `approxPolyDP` / `Douglas–Peucker`；或 `CGAL::Polygon_mesh_processing::simplify`。
- **QEM 与边分裂**：这是标准的**二次误差度量边坍缩**的逆操作——可参考 `libigl::quadric_edge_collapse` / `igl::edge_collapse`（`igl/collapse.cpp`）、OpenMesh 的 `osg::...` 无直接对应、但 **`MeshLab` 的 `Simplification: Quadric Edge Collapse Decimation`** 插件、以及 `pymeshlab` 的 `filter_quadric_edge_collapse_decimation`；`CGAL::Polygon_mesh_processing::simplify` 亦基于 QEM。边分裂的保守界是本文自创，需自行实现。
- **网格对齐（顶点移动 + 边翻转）**：OpenMesh 的 `osg::TriConnect` / `TriConnect::flip`；`libigl::flip_edge`、`igl::edge_collapse`；`CGAL::Polygon_mesh_processing::flip_edge`。
- **Laplacian / 数值求解**：稀疏 Cholesky 用 `Eigen::SimplicialLDLT` / `libigl::min_quad_with_fixed`；也可用 `CHOLMOD`/`Suitesparse`。
- **法向→离散**：论文用 Cao et al. 的法向泛函三角网格离散（Heep et al. 变体），可用 `libigl::harmonic` 或自写 per-triangle stencil。
- **相机模型**：透视投影 $\bm{r}=\bm{C}^{-1}(u,v,1)^T$ 直接用 `Eigen`。
- **合成数据**：可用 Blender / Mitsuba 渲染高分辨率法向图做 benchmark。
- **代码**：https://moritzheep.github.io/coarse-to-fine-screen-meshing

## 与已有笔记的关系
- [[2026-11-23-RemeshingAgent-Iterative-Repair-Based-Decimation]] — 同属网格简化/重网格化的 QEM 家族；本文是 QEM 的**逆向**（加点而非删点），可与之对照阅读。
- [[2026-11-24-DiffSimp-Differentiable-Mesh-Simplification]] — 可微网格简化，与本文"边分裂 + QEM 收益判据"在优化形式上互补（本文收益分数本身是可微的潜在设计目标）。
- [[2026-12-13-LCQRemesh-Loop-Constrained-Quad-Remeshing]] — Loop 约束的**四边形**重网格化，对照本文的三角网格自底向上加密。
- [[2026-12-13-ADELE-Adaptive-Delaunay-Grids]] — 自适应 Delaunay 网格，与本文的 CDT 初始化直接相关。
- [[2026-11-13-Delaunay-Based-Nearest-Neighbor-Search-Grid-Accelerated]] — Delaunay 数据结构的加速，可用于本文顶点插入时的邻域查询。
- [[2026-11-23-ParaBMG-Parallel-Block-Multigrid-Unstructured-Meshes]] — 非结构网格上的并行多网格求解，对应本文稀疏线性系统的求解加速。
- [[2026-12-14-Efficient-Open-Boundary-Poisson-Solves]] — Poisson 方程的高效求解，法向积分的本质就是 Poisson 方程。
- [[2026-12-09-SDForcer-单元局部表面距离约束]] — 局部表面距离约束，与本文的局部 QEM 判据同属"局部化几何误差度量"的思路。
- [[2026-04-03-Dual-Contouring-Signed-Distance-Data]] — 另一种从隐式/法向数据生成网格的路线，可作对照。
- [[2026-04-21-Superpower-Contouring-Unsigned-Distance]] — 无符号距离场等值面提取，对照"从法向重建表面"。

## 可视化建议
1. **管线流程图**：前景轮廓 → CDT 初始化 → 细分（边分裂）↔ 对齐 交替 → 三角网格法向积分 → 深度图（复刻 Fig. 2）。
2. **逐步加密序列图**：10 次迭代中每一轮的网格线框图叠加法向图，直观呈现"从粗到细"的稀疏化分布（细节区密、平坦区疏）。
3. **顶点数-时间双轴散点**：三种方法的 (顶点数, 耗时, RMSE) 3D 散点，本文点云应明显低于 top-down 曲线。
4. **质量-时间 Pareto 曲线**（复刻 Fig. 3）：横轴 runtime，纵轴 RMSE，本文曲线应全面位于左下。
5. **网格生成阶段耗时占比堆叠图**（复刻 Fig. 4）：bar 内部按「网格生成 / 对齐 / 积分」分段，直观展示瓶颈转移。
6. **CDT 伪影消融三联图**：单次细分（2.62mm）/ 后对齐（2.32mm）/ 交替（2.27mm）的 Squirrel 表面 + 误差热图。
7. **QEM 场可视化**：把 $q_v$ 映射为顶点颜色，叠加 $\tau$ 阈值等值面，展示欠采样区域与分裂位置。
8. **LUCES 的 $\tau$ 扫描图**：$\tau\in\{2,64,2048\}$ 三档的网格 + 重建结果 + 胸像铭文细节放大。
9. **DiLiGenT-MV 逐物体 RMSE 条形图**：本文 vs 像素基线 vs 网格基线。
10. **8K 极限对照**：本文 200k 顶点 vs 像素 1.72M 像素的深度图与误差图并排。
