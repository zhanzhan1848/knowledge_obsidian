---
title: Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling
arxiv: 2612.29009
date: 2026-12-17
tags: [几何处理, 几何, 高斯泼溅, 铰接建模, 三平面表示, 正向运动学, 关节类型学习, 模型压缩]
source: arxiv
---

# Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling

## 一句话总结
MP-TVGS 把 TV-GS 的紧凑三平面高斯表示与**显式的部件级正向运动学**解耦耦合——在 canonical 空间学习 anchors 与 triplane 特征，用 SE(3) 部件变换生成各铰接状态——从而在保持旋转/移动关节稳定优化的同时，把模型体积压缩到比 SOTA ArtGS 小约 33 倍（MPEG QP=10 压缩后 < 1 MB）。

## 问题定义
**铰接物体建模（articulable object modeling）**是 VR/AR、机器人与仿真中交互式数字孪生的基础。3DGS 能提供高保真新视角渲染，但现有方法大多为静态场景设计，**难以提供可控的部件级铰接与紧凑模型体积**。这一缺口在真实物体上尤其关键：多部件结构、跨状态遮挡、混合关节类型使联合学习与几何重建都很困难。

论文列出铰接表示的四重困难：
1. **跨状态的多部件对应本质歧义**：单个部件可能有多铰接状态，状态间关联不一致会导致运动学习不稳定。
2. **部分可观测性**：在状态 A 被遮挡的表面可能只在状态 B 可见，需要跨多状态联合重建几何。
3. **运动歧义**：状态监督稀疏时，多个关节配置都能拟合同一批观测，常导致不合理形变。
4. **模型效率**：朴素 3DGS 参数冗余大，抬高存储/传输成本，限制实时部署。

现状的断裂：铰接 GS 方法（GART、Template-free Articulated GS、PhysTwin、4D-Gaussians、Deformable-GS、MANUS、HHAvatar、ArtGS、ArticulatedGS、REArtGS）大多依赖**稠密显式高斯参数化**；高效三平面 GS（TV-GS）虽紧凑但**几何嵌在隐式三平面特征空间里**，无法直接用于铰接。**二者从未同时满足「精确的部件级铰接」与「紧凑表示」。**

## 核心方法
MP-TVGS = **canonical 多部件三平面神经高斯表示** + **统一运动学建模（显式 SE(3) 正向运动学）** + **正则化损失与 warm-up 训练**。

### 3.2 多部件三平面神经高斯表示
给定 3D anchors $\{\bm{x}_v\in\mathbb{R}^3\}_{v=0}^{N_v-1}$（由带部件标签的点云初始化），每个 anchor 有标签 $l_v\in\{0,\dots,L-1\}$。坐标按通道归一化：
$$\hat{\bm{x}}_v=\frac{\bm{x}_v-\bm{x}_{\min}}{\bm{x}_{\max}-\bm{x}_{\min}}$$
把归一化 anchor 投影到三个正交平面（XY / YZ / XZ），**双线性采样**平面特征并拼接，得到位移特征与属性特征。沿用 TV-GS，用**两组三平面**：
- 位移三平面 $\mathbb{M}^d=\{\mathbb{M}^d_{XY},\mathbb{M}^d_{YZ},\mathbb{M}^d_{XZ}\}$
- 属性三平面 $\mathbb{M}^a=\{\mathbb{M}^a_{XY},\mathbb{M}^a_{YZ},\mathbb{M}^a_{XZ}\}$

每平面 $N_f$ 通道，每组三平面共 $3N_f$ 通道；平面分辨率固定（如 128×128），定义在 $[0,1]$ 的归一化坐标上。**为支持多部件，所有部件共享同一三平面表示**（而非每部件一个），这是效率的关键。MLP 把特征解码为神经高斯属性，每个可见 anchor 生成 $N_k$ 个高斯。视角相关属性额外输入视线方向：
$$\bm{\omega}_{vc}=\frac{\bm{x}_c-\bm{x}_v}{\|\bm{x}_c-\bm{x}_v\|_2}$$
**只对可见 anchor 子集跑 MLP** 以省算力；MLP 是 2 层轻量结构（沿用 TV-GS）。

### 3.3 动态建模（核心创新）
**问题**：TV-GS 流水线中，高斯属性由 anchor 位置查询归一化三平面特征得到。训练后 **anchor 位置与其三平面特征紧密绑定**；移动 anchor 而三平面不动，会让它查到**错误的特征**，产生不准确的高斯属性。

**解法：把三平面表示与运动解耦。** 定义可学习的 canonical 状态 $\mathcal{G}^0$ 与部件级运动参数 $\Psi=\langle\psi,\phi\rangle$（$\psi$ 为关节参数、$\phi$ 为连接参数）。任意状态的高斯由**逐高斯全局 SE(3) 变换**导出：
$$\mathcal{G}^t=\ddot{T}^{0\to t}\mathcal{G}^0,\quad t\in[0,1]$$
这保持了 anchor 在 canonical 空间从而特征查询一致，同时支持显式部件级运动。

**关节类型建模**
- **移动关节（Prismatic）**：沿单位方向 $\bm{d}$ 平移距离 $s$
$$T_{\mathrm{pris}}(\bm{d},s)=\begin{bmatrix}I&s\cdot\bm{d}\\\bm{0}^\top&1\end{bmatrix}$$
- **旋转关节（Revolute）**：绕关节原点 $\bm{m}$ 与旋转轴 $\bm{a}$ 转 $\theta$
$$T_{\mathrm{rot}}(\bm{m},\bm{a},\theta)=\begin{bmatrix}\bm{R}(\bm{a},\theta)&\bm{m}-\bm{R}(\bm{a},\theta)\bm{m}\\\bm{0}^\top&1\end{bmatrix}$$

**部件局部变换参数**
$$\psi_i=[\delta_i,\bm{m}_i,\bm{d}_i,\bm{a}_i,u_i,r_i]\in\mathbb{R}^{12}$$
其中 $\delta_i$ 为关节类型 logit、$\bm{m}_i$ 为关节中心、$\bm{d}_i$ 为移动方向、$\bm{a}_i$ 为旋转轴；$u_i,r_i$ 分别控制移动与旋转的运动幅度。状态相关的运动量：
$$\theta_i(t)=\pi\cdot\tanh(r_i),\quad s_i(t)=u_i t,\quad \alpha_i=\sigma(\delta_i)\in[0,1]$$
局部变换为两者的软插值：
$$T_i(t_i,\psi_i)=(1-\alpha_i)\cdot T_{\mathrm{pris},i}(\bm{d}_i,s_i(t_i))+\alpha_i\cdot T_{\mathrm{rot},i}(\bm{m}_i,\bm{a}_i,\theta_i(t_i))$$
**限制只允许这两种关节类型**，以缩小运动搜索空间、提升优化稳定性，同时保持物理可解释性。

**正向运动学（Forward Kinematics）**
每个部件关联两组参数：one-hot 父连接向量 $\phi_i$（定义层级中的父部件）与关节参数 $\psi_i$。据此构建**层级连通树**（部件自选父则视为根）。从根到所有节点遍历定向树，递归计算全局变换：
$$\ddot{T}_i=\begin{cases}\bm{I},&\text{if root}\\\ddot{T}_{\tau_i}T_i,&\text{otherwise}\end{cases}$$

### 3.4 Anchor 增删（动态自适应）
- **Anchor Growing**：根据神经高斯位置的梯度信息，在高梯度区域增加 anchor 以提升空间分辨率与表达力。梯度在 100 个 epoch 上累积并按 anchor 平均；平均梯度模长超阈值的 anchor 被判为高梯度；候选新位置取自关联神经高斯的位置，**新 anchor 继承其来源 anchor 的标签**（保证语义一致）。
- **Anchor Pruning**：利用神经高斯的不透明度；每个训练 epoch 累积各 offset 对 anchor 的不透明度贡献，累积近零的 anchor 被移除。

### 3.5 训练目标
$$\mathcal{L}=\mathcal{L}_{\rm render}+\mathcal{L}_{\rm reg},\qquad \mathcal{L}_{\rm render}=\lambda_{L1}\mathcal{L}_{L1}+(1-\lambda_{L1})\mathcal{L}_{SSIM}$$
$$\mathcal{L}_{\rm reg}=\lambda_{\rm joint}\mathcal{L}_{\rm joint}+\lambda_{\rm sharp}\mathcal{L}_{\rm sharp}+\lambda_{CD}\mathcal{L}_{CD}$$

- **关节-部件距离损失**（保证关节位置的物理意义）
$$\mathcal{L}_{\rm joint}=\frac{1}{L}\sum_{i=0}^{L-1}\min_{\bm{x}\in\bm{X}_i}\|\bm{m}_i-\bm{x}\|_2^2$$
- **关节类型锐化损失**（鼓励自信的二值决策）
$$\mathcal{L}_{\rm sharp}=\frac{1}{L}\sum_{i=0}^{L-1}\alpha_i(1-\alpha_i)$$
- **高斯形状损失**（Chamfer Distance，让生成的高斯位置贴合起止状态点云的部件级几何）
$$\mathcal{L}_{CD}=\frac{1}{L}\sum_{i=0}^{L-1}\mathrm{CD}(\bm{\mu}_v^i,\bm{P}_i)$$
- **Warm-up 训练调度**：前 5000 次迭代用软插值（Eq. 7）稳定关节类型优化；之后**量化关节类型**并专注于学习其余关节参数，用 **Straight-Through Estimator (STE)** 实现：
$$\hat{\alpha}_i=\mathbb{1}[\alpha_i>0.5]+\alpha_i-\alpha_i^{\rm detach}$$
反向传播用直通估计器近似梯度，$\alpha_i^{\rm detach}$ 阻止梯度流经二值化步骤。

## 创新点
- **canonical 表示与运动的解耦**：在 canonical 空间学 anchors 与三平面特征，用显式部件级正向运动学生成铰接状态——**从根本上消除「移动 anchor 查到错特征」的问题**。
- **多部件共享三平面**：不做每部件一份三平面，兼顾紧凑与多部件。
- **统一运动学建模**：用 $\alpha_i=\sigma(\delta_i)$ 的软权重统一处理旋转与移动关节，配合 STE warm-up 稳定学习关节类型。
- **可学习层级连通树**：one-hot 父连接向量 + 前向运动学递归计算全局变换，支持任意深度部件层级。
- **三类正则化损失**：关节-部件距离、关节类型锐化、部件级 Chamfer 高斯形状损失，显著提升关节估计精度与训练稳定性。
- **Anchor 增删带标签继承**：保持部件语义一致的自适应体素化。
- **极致压缩**：比 SOTA ArtGS 小约 **33×**；MPEG QP=10 压缩后 **< 1 MB**。

## 关键公式与算法流程
**训练流程**
1. 用 VGGT 从多视图多状态图像重建起止状态点云；对起止两套点云做 **Hungarian matching** 找到共享 base part，其余点用 **K-means** 聚成多个运动部件（部件数已知）。
2. 由带标签点云初始化 anchors，坐标归一化。
3. 共享三平面（位移 + 属性）+ 轻量 MLP 解码出 $N_k$ 个神经高斯/anchor。
4. 初始化零值关节参数；部件层级由父连接向量构建。
5. 前 5000 iter：软插值关节；之后 STE 量化关节类型。
6. 渲染时对每个部件施加 $T_i(t_i,\psi_i)$，再按正向运动学复合得 $\ddot{T}_i$，得到全局 $\ddot{T}^{0\to t}$ 施加到各部件高斯上。
7. 损失 = 渲染（L1 + SSIM）+ 三项正则。
8. Anchor Growing / Pruning 周期执行（新 anchor 继承标签）。

**状态导出与变换**
$$\mathcal{G}^t=\ddot{T}^{0\to t}\mathcal{G}^0,\qquad \ddot{T}_i=\ddot{T}_{\tau_i}T_i$$
$$T_i=(1-\alpha_i)T_{\mathrm{pris},i}(\bm{d}_i,u_it_i)+\alpha_iT_{\mathrm{rot},i}(\bm{m}_i,\bm{a}_i,\pi\tanh(r_i))$$
$$T_{\mathrm{pris}}(\bm{d},s)=\begin{bmatrix}I&s\bm{d}\\\bm{0}^\top&1\end{bmatrix},\quad T_{\mathrm{rot}}(\bm{m},\bm{a},\theta)=\begin{bmatrix}\bm{R}(\bm{a},\theta)&\bm{m}-\bm{R}(\bm{a},\theta)\bm{m}\\\bm{0}^\top&1\end{bmatrix}$$

**损失**
$$\mathcal{L}=\lambda_{L1}\mathcal{L}_{L1}+(1-\lambda_{L1})\mathcal{L}_{SSIM}+\lambda_{\rm joint}\mathcal{L}_{\rm joint}+\lambda_{\rm sharp}\mathcal{L}_{\rm sharp}+\lambda_{CD}\mathcal{L}_{CD}$$
超参：$\lambda_{L1}=0.8,\ \lambda_{\rm joint}=0.1,\ \lambda_{\rm sharp}=0.01,\ \lambda_{CD}=0.25$。

**超参**：三平面特征维度 $N_f=8$（每平面 8 通道 × XY/YZ/XZ），三平面分辨率 128×128，每 anchor 生成 $N_k=10$ 个神经高斯，训练 25,000 迭代。MLP 与外观参数 lr 从 $10^{-2}$ 衰减到 $10^{-4}$（delay multiplier 0.01）；**关节参数单独一套 lr 从 $10^{-2}$ 衰减到 $10^{-5}$** 以稳定学习。

## 复杂度分析
- **渲染**：$O(N_v^{\rm vis}\cdot N_k\cdot N_f\cdot 3)$ 特征采样 + MLP；**只对可见 anchor 跑 MLP**，故实际是 $O(N_v^{\rm vis})$，比稠密 3DGS 的 $O(N_{\rm G})$ 参数存储小 1–2 个数量级。
- **参数存储**：$\underbrace{6\cdot N_f\cdot H^2}_{\text{六张 }128\times128\text{ 三平面}}+$ 两个轻量 MLP + $N_v$ 个 anchor（坐标 + 标签）。相比 ArtGS 稠密高斯，**体积降低约 33×**。
- **运动学**：正向运动学树遍历 $O(L)$（L 为部件数），每步一次 $4\times4$ 矩阵复合，$O(L)$ 复杂度。
- **训练**：25,000 迭代，每迭代 $O(N_v^{\rm vis})$ 的 MLP 前向 + $O(L)$ 运动学 + 渲染；相比稠密 3DGS 的 $O(N_{\rm G}\cdot T_{\rm tile})$ 大幅降低。
- **anchor 增删**：Growing 为 $O(N_v)$ 梯度累积（100 epoch 摊薄），Pruning 为 $O(N_v)$。
- **压缩**：三平面是 2D 图，可用 2D 视频编解码器（MPEG）压缩；QP=10 时模型 < 1 MB。

## 实验与结果
**数据集**：PARIS（10 个 SAPIEN 合成物体 + 2 个真实物体，每个为**两个部件**结构：一静一动）与 **ArtGS-Multi**（3–6 个可动部件，**混合旋转与移动关节**，更具挑战）。两数据集每状态每物体提供 100 张多视图训练图；只有 PARIS 提供新视角测试图。

**指标**：**轴角误差**（预测与 GT 关节方向的角偏差）、**轴位置误差**（预测与 GT 3D 关节轴的最短距离，仅旋转关节）、**PSNR**（新视角合成质量）、**模型体积 (MB)**。

**基线**：Ditto、Paris、ArticulatedGS、**ArtGS**（SOTA）、DTA。

**结果**：
- **PARIS-synthetic（Table 2）**：MP-TVGS 优于多数方法，轴角误差与轴位置误差具竞争力；新视角 PSNR 高，多数样本超过此前方法。
- **模型体积（Fig. 5）**：比此前 SOTA **ArtGS 小近 33 倍**；再用 MPEG 编码器以 **QP=10** 压缩后，**模型体积 < 1 MB** 且性能相当。
- **ArtGS-Multi（Table 3）**：随**可动部件数增加**，MP-TVGS 相对其他方法的性能优势扩大，说明其部件建模能泛化到超越简单两部件运动的情形。
- **PARIS-real（Table 4，2 个真实物体）**：泛化良好，仍具竞争力。
- **定性（Fig. 4，未见状态推理）**：与 SOTA ArtGS 对比不同 $[0,1]$ 中间状态的插值，MP-TVGS 的**部件运动连贯、外观稳定**；放大后**部件边界清晰，避免严重模糊伪影**。
- **消融（Table 5，ArtGS-Multi）**：
  - 去掉 warm-up → **Fail**（无法学到准确关节类型）。原因：STE 输出或为 prismatic 或为 revolute、只优化对应参数，**两种关节类型之间的过渡不连续**，难以在训练中切换并朝相反类型优化。
  - 高斯形状损失对**跨两状态学到准确关节参数**很重要——它促使生成的高斯位置贴合起止状态点云几何。
  - 关节-部件距离约束**轻微**提升性能，帮助约束关节位置与对应部件的空间关系，使训练更稳定、物理上更合理。
- **发表**：CVPR 2026 Workshops, pp. 5641–5650。

## 局限性
- **需要带部件标签的初始点云**：依赖 VGGT 重建 + 已知部件数的 Hungarian/K-means 划分。真实场景中部件数通常未知，且点云噪声会影响 anchor 质量。
- **依赖"起止两个状态"的训练假设**：从 $t=0$ 与 $t=1$ 两状态学习，中间状态靠运动学插值，无法建模真实的多状态序列或复杂轨迹。
- **只支持两种关节类型**：球窝、螺旋等不建模；限制搜索空间换稳定性的代价。
- **部件层级需假设为树结构**：one-hot 父连接向量假定每个部件唯一父节点，无法表达闭链机构。
- **warm-up 依赖迭代数阈值（5000）**：与训练总长绑定，迁移到不同数据集需重调。
- **关节参数与外观参数用不同 lr 调度**：手工调参负担。
- **三平面共享限制了部件间的几何解耦**：极端情况下（如两个部件占据相似空间）可能产生特征串扰。
- **缺少真实动态场景验证**：PARIS-real 只有 2 个物体；ArtGS-Multi 是合成数据。
- **未报告推理/渲染速度**：只报告模型体积与精度。

## 实现建议与开源参考
- **三平面表示**：TV-GS 的实现（`nielsr/TVGS`）是最直接的参照；三平面采样用 `torch.nn.functional.grid_sample`（bilinear）即可；显式网格化 → `trimesh` / `open3d` 的 `voxel` → `marching_cubes`。
- **神经高斯光栅化**：3DGS 官方 `diff-gaussian-rasterization` 或 **gsplat**（nerfstudio）；神经高斯属性（位置、协方差、SH、opacity）按 TV-GS 的解码格式适配。
- **视角编码**：SH 系数（1–3 阶）+ 视线方向，按 TV-GS 规范布局。
- **部件级高斯渲染**：可按部件分别渲染再 alpha 合成，或把全局变换 $\ddot{T}_i$ 烘焙进高斯属性；`gsplat` 支持自定义 per-Gaussian transform。
- **正向运动学**：`numpy` / `torch` 手写即可；SE(3) 用 `scipy.spatial.transform.Rotation`（SciPy）或 `pytorch3d.transforms`；关节类型软插值 + STE 是标准 PyTorch 技巧。
- **点云处理**：**Open3D**（`KDTree`、`voxel_down_sample`、RANSAC 平面去除）、**trimesh**（包围盒、K-means）；Hungarian matching 用 `scipy.optimize.linear_sum_assignment`；K-means 用 `scipy.cluster.vq.kmeans2` 或 `sklearn.cluster.KMeans`。
- **前馈多视图重建**：**VGGT**（论文用于生成起止状态点云）；备选 DUSt3R / MASt3R / InstantSplat。
- **Chamfer Distance**：`torch.cdist` + `torch.cdist` 双向取均值，或 `pytorch3d.loss.chamfer_distance` / `KeplerNet` 的 chamfer。
- **视频编码压缩三平面**：**ffmpeg / PyAV** 抽帧 → H.264/HEVC 编码（QP=10 对应较高质量）→ 解码回三平面；与 TV-GS 的 MPEG 压缩方案一致。
- **代码**：论文摘要未给出仓库链接；CVPR 2026 Workshops 版可关注后续发布。

## 与已有笔记的关系
- [[2026-10-09-USDCraft-Articulated-3D-Asset]] — 铰接 3D 资产生成，是最直接的铰接建模对照。
- [[2026-11-06-FlowRig-Unified-Skeleton-3D-4D-Flow-Matching]] — 骨架/4D 运动表示，本文用显式正向运动学 + 关节类型，可与其骨架化思路比较。
- [[2026-11-20-MODL-Watertight-Mesh-Optimization-Textured-Objects]] — 显式网格优化，本文用隐式三平面 + 神经高斯，是表示形式的另一极。
- [[2026-10-16-STRUCTPARTS-Part-Decomposed-Generation-Dual-Frame.md]] — 部件分解生成，与本文的多部件分解建模同题。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering]] — 神经渲染评测。
- [[2026-11-09-Dynamic-GPU-Sparse-Grids-NanoVDB]] — 三平面/体素稀疏表示的 GPU 实现参考。
- [[2026-12-02-HTP-Hessian-Tube-Priors-Neural-SDF.md]] — 神经隐式场 + 先验，与三平面隐式几何的可微优化相关。
- [[2026-12-09-SDForcer-单元局部表面距离约束]] — 局部距离约束类正则，与本文 Chamfer 形状损失同属"几何一致性正则"。
- [[2026-10-13-3DRAG-3D-Native-Drag-Editing-Generative-Models.md]] — 部件级编辑，可作为本文铰接模型的交互应用出口。
- [[2026-03-17-4D-Synchronized-Fields-Motion-Language-Gaussian-Splatting.md]] — 4D 高斯与语言驱动运动。

## 可视化建议
1. **管线总览图**（复刻 Fig. 1）：canonical MP-TVGS + 部件级运动参数 → SE(3) 变换 → 铰接状态渲染。
2. **部件级运动参数示意**（复刻 Fig. 2）：4 部件示例的连接参数（one-hot 父向量）与关节参数（$\delta,\bm{m},\bm{d},\bm{a},u,r$）并列，叠加层级树。
3. **canonical vs 铰接状态对比**：同一 anchor 集在 canonical 空间的位移三平面采样结果 vs 施加 $\ddot{T}^{0\to t}$ 后的位置，高亮"特征查询一致性"。
4. **关节类型学习可视化**：训练过程中 $\alpha_i=\sigma(\delta_i)$ 随迭代变化曲线 + STE 量化时刻标记 + 对比去掉 warm-up 的失败案例。
5. **模型体积-性能散点图**（复刻 Fig. 5）：Ditto/Paris/ArticulatedGS/ArtGS/DTA/MP-TVGS 的 (MB, PSNR) 散点，标出 33× 与 <1 MB 箭头。
6. **多平面可视化**：位移三平面与属性三平面的六张 feature map 热图（128×128）。
7. **部件部件级 Chamfer 距离热图**：生成的神经高斯中心 vs 点云部件的 CD 逐锚点着色。
8. **未见状态插值序列**：$t\in[0,1]$ 均匀采样的渲染帧序列（本文 vs ArtGS），放大部件边界。
9. **部件分离渲染**：按部件标签着色的高斯分布图，展示部件边界清晰度。
10. **消融四联**：w/o warm-up（Fail）、w/o 高斯形状损失、w/o 关节-部件距离、完整方法的关节误差对比。
11. **ArtGS-Multi 多部件场景矩阵**：3–6 部件场景 × 各方法的轴角/轴位置误差热图。
12. **压缩曲线**：QP 从低到高时模型体积与 PSNR 的帕累托曲线。
