---
title: "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
arxiv: 2612.29510
date: 2026-12-17
tags: [几何处理, 几何, 高斯泼溅, 3DGS, 训练加速, CUDA核优化, GPU系统优化]
source: arxiv
---

# InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training

## 一句话总结
InstantGS 通过「evidence-guided density control（证据引导的密度控制）」算法 + 全流水线 GPU 执行重构（kernel fusion、CUDA Graphs、融合参数更新、多视图批量光栅化、MXFP8/MXINT8 精度布局），在单张 RTX 5090 上把 3DGS 的逐场景训练压到 **0.31–0.60 秒**，比原始 3DGS 快 960–2900×、比 LiteGS 快 49–66×，且不使用任何预训练重建模型。

## 问题定义
3D Gaussian Splatting (3DGS) 能实时渲染照片级真实场景，但**逐场景训练仍是交互式重建的瓶颈**。每张新图都要从图像优化出高斯表示，常见耗时数十到数百秒，导致重建与拍摄分离为离线阶段——拍摄时无法即时评估质量、发现覆盖缺口、决定补拍哪些视角。

已有加速路线有三类：
1. **减少优化迭代数**（SAD-GS、DashGaussian、Taming-3DGS、ShorterSplatting、FastGS 等）
2. **降低处理高斯的成本**（EAGLES、LightGaussian、gsplat、VkSplat 等）
3. **降低单 kernel 执行时间**（ARC、Faster-GS 等）

第四类是**预训练模型直接预测场景表示**（pixelSplat、MVSplat、LRM 等），但质量在训练分布外会退化。

InstantGS 的目标是：**不依赖预训练模型**实现快速逐场景优化。关键洞察是——当单次操作越来越快后，**内存搬运、kernel 启动、CPU–GPU 同步这些 pipeline 级开销成为主要约束**，必须"协调式重构"整个训练管线。论文明确类比 InstantMimic（GPU-native 强化学习训练设计）。

## 核心方法

### 3.1 基础管线（Base Pipeline）
从 SAD-GS 出发组装：
- **算法侧**：Improved-GS 的 Long-Axis Split；GDAGS 的「对像素梯度冲突的高斯加权」。
- **效率侧**：LiteGS 的 **Morton 排序**、heavy-first tile 调度、移除永不可见高斯、**16×8 光栅 tile + 半精度混合**。
- **参数更新**：只更新可见高斯（Taming-3DGS）；AdamW-GS 的 scales 解耦属性正则。
- **渐进分辨率**：训练分辨率从 1/4 → 1/2 → 全分辨率（ResGS）。
- **不透明度正则**：用 SuGaR 的二值熵把 opacity 推向 0 或 1，以 ShorterSplatting 为目标但用不同正则器实现（缩短每像素高斯列表）。
- **损失**（沿用 SAD-GS，加 $\mathcal{L}_2$ 项加速收敛）：
$$\mathcal{L}=(1-\lambda)\mathcal{L}_1+\lambda\,\mathcal{L}_{\text{D-SSIM}}+\lambda_2\mathcal{L}_2$$

### 3.2 算法加速：Evidence-Guided Density Control
**核心思想：用训练中累积的统计量决定「在哪里创建子高斯」和「剪掉哪些高斯」，且不增加额外的渲染开销。**

**① 选择性子高斯创建（Selective child creation）**
SAD-GS 会把投影尺寸超过局部纹理波长（由预计算的结构张量图估计）的高斯，沿各主轴一次性细分成 $n_x\times n_y\times n_z$ 的规则网格子高斯。InstantGS 只创建**局部证据表明需要**的子高斯。

因为候选子位置只在分裂时确定，论文**事先在固定的 $3\times3\times3$ 探针点格**（放在近似子高斯位置）上累积统计量。一个子高斯被创建，当且仅当其关联探针同时满足父高斯的分裂判据、且指示**剩余重建误差显著**。误差代理用探针投影像素处的**损失梯度模长** $\|\partial\mathcal{L}/\partial\bm{C}\|_1$（$\bm{C}$ 为渲染颜色），相对于格点均值归一化。

**② 优化器引导的剪枝（Optimizer-guided pruning）**
除 3DGS 原有的低不透明度剪枝外，还剪掉「移除后损失增量最小」的高斯。移除高斯 $i$ 等价于把其不透明度置零，用二阶 Taylor 展开近似损失增量：
$$\Delta\mathcal{L}_i=\mathcal{L}\big|_{o_i=0}-\mathcal{L}\approx-\frac{\partial\mathcal{L}}{\partial o_i}o_i+\frac{1}{2}H_i o_i^2,\qquad H_i=\frac{\partial^2\mathcal{L}}{\partial o_i^2}$$
假设收敛（一阶项消失），$\Delta\mathcal{L}_i\approx\frac{1}{2}H_io_i^2$。Fisher 近似用训练视图上梯度的均方估计 Hessian，但直接计算需要每次剪枝都渲染所有视图。论文转而使用**优化器已经维护的二阶矩** $v_i$（不透明度梯度的滑动平均）。

由于优化器作用在 pre-sigmoid 参数 $\tilde{o}_i$ 上（$o_i=\sigma(\tilde{o}_i)$，$\partial o_i/\partial\tilde{o}_i=o_i(1-o_i)$）：
$$\Delta\mathcal{L}_i\approx\frac{1}{2}\,\mathbb{E}\!\left[\left(\frac{\partial\mathcal{L}}{\partial o_i}\right)^2\right]o_i^2=\frac{1}{2}\,\frac{\mathbb{E}\!\left[\left(\frac{\partial\mathcal{L}}{\partial\tilde{o}_i}\right)^2\right]\,o_i^2}{\left(o_i(1-o_i)\right)^2}\approx\frac{1}{2}\,\frac{v_i}{(1-o_i)^2}$$
每次密度控制步，移除估计损失增量最小的一部分高斯。

### 3.3 系统优化

**3.3.1 降低训练开销**
- **Kernel fusion**：把参数激活、密度化统计、密度控制操作融合进自定义 CUDA kernel，减少启动开销与中间显存流量；SAD-GS 的结构张量预计算同样融合（**从 0.55 s 降到 0.004 s/场景**）。
- **消除 CPU–GPU 同步**：可见性选择与密度控制的中间结果**留在 GPU 上**，不再逐次回读 CPU。
- **CUDA Graphs**：把可复用的 kernel 序列分组为 CUDA graph 跨迭代重放；高斯数量变化时只更新受影响的 grid dimension 与 kernel 参数，不重建 graph。
- **跳过无用计算**：视锥外高斯跳过投影；频率与密度化统计仅在需要时收集。
- **预计算与复用**：相机矩阵、GT 图像、光栅化缓冲一次性准备后跨迭代复用。

**3.3.2 高斯存储与参数更新**
- **精度与内存布局**：高阶 SH 系数存 **MXINT8**，优化器状态存 **MXFP8**（每 32 个连续高斯一个共享 scale）；把 $N$ 个高斯的 1–3 阶 SH 系数数组从 $N\times45$ 转置为 $45\times N$，使处理连续高斯的线程访问连续内存地址。
- **融合参数更新**：把参数更新融进 backward pass（借鉴 Faster-GS 与 VkSplat），每个高斯直接从其梯度更新参数与优化器状态，消除中间梯度写入/读回；不透明度与 scale 正则也在同一次更新中施加。
- **预分配内存**：为高斯参数、优化器状态、密度化统计预分配带余量的存储，容量耗尽才扩容；**只在每次密度控制步后（densification + pruning 之后）重组一次存储**，减少高斯数量变化时的重复拷贝。

**3.3.3 光栅化与损失计算**
- **排序**：高斯–tile 对数量随迭代变化，基础管线要回读 CPU 分配缓冲并做基数排序 → 强制同步。论文**预分配带余量的缓冲，基数排序直接从 GPU 显存读计数**；把高斯索引、tile 索引、量化深度打包成**单个 64-bit key**，消除独立的 value 数组。配合上述改动，训练迭代中**彻底移除 CPU–GPU 同步**，整个迭代可作为单个 CUDA graph 执行。
- **多视图批量**：基础管线对每个视图单独跑 forward/backward（批内重复执行开销）。论文**把所有视图当作一张大图**，构造一个统一的高斯–tile 对列表，每遍只执行一次 → 支持更大 batch、更少迭代。
- **负载均衡**：LiteGS 按高斯–tile 对数排序 tile 并先处理最重的。论文改为**把计数相近的 tile 分组**，以更低的调度成本保留近似 heavy-first 顺序；把重 tile 的 alpha 混合分布到多个 thread block（forward），backward 中多个 warp 处理 tile 内不同高斯段，每个 warp 在像素上并行、从 forward 保存的 per-pixel 混合状态边界开始。
- **半精度光栅化**：在 LiteGS 的半精度混合基础上，forward 中用 `half2` 打包指令**同时计算两个连续高斯的 alpha**。
- **直接损失梯度**：不显式求标量损失、不存储中间张量，**在单个 kernel 内直接计算完整图像空间训练损失的梯度**；SSIM 窗口从标准 11×11 缩小以省计算而几乎不影响质量。

### 4.1 训练配方调整
多视图光栅化使**每视图处理成本随 batch 增大而下降**，因此可以用更大 batch + **大幅减少优化迭代数**，并相应调整超参以在同等质量下最小化训练时间。

## 创新点
- **Evidence-guided density control**：用训练中累积的统计（$3\times3\times3$ 探针格上的损失梯度模长、优化器二阶矩）同时指导子高斯创建与剪枝，**无需额外渲染**即减少高斯数量（24–29%）与训练时间（9–18%），且质量几乎不变。
- **剪枝判据的二阶解析式**：把 Fisher Hessian 近似替换为**优化器已有的二阶矩 $v_i$**，推导出 $\Delta\mathcal{L}_i\approx\frac{v_i}{2(1-o_i)^2}$，避免"每次剪枝渲染所有视图"的巨大开销——这是本文最漂亮的一步。
- **全训练循环的 GPU-native 重构**：kernel fusion + CUDA Graphs + 消除 CPU–GPU 同步 + 融合参数更新 + 高斯存储预分配与一次重排。
- **混合精度内存布局**：MXINT8 存高阶 SH、MXFP8 存优化器状态 + SH 数组转置为 $45\times N$ 改善访存局部性。
- **多视图批量光栅化**：把多视图视作单张大图，一次 forward/backward 覆盖整个 batch。
- **直接损失梯度 kernel**：避免反传通过损失求值。
- **首次实现 3DGS 的亚秒级训练**（无需预训练模型），并把该加速移植到在线静态重建与**实时流式 4D 重建**。

## 关键公式与算法流程
**训练主循环（单次迭代）**
1. 多视图批量前向：所有视图拼成大图 → 构造统一高斯–tile 对列表 → 一次排序（64-bit key，无 CPU 回读）→ 一次 forward（heavy-tile 分组调度 + half2 alpha）。
2. 一次 backward（多 warp 分段处理 + per-pixel 状态复用）+ **融合的参数更新**（在 backward 内直接更新参数、优化器状态、正则项）+ **直接损失梯度 kernel**。
3. 密度控制（周期性）：GPU 上做可见性选择 → 计算探针格统计 → 决定子高斯创建（父分裂判据 + 探针误差代理）与剪枝（按 $\Delta\mathcal{L}_i$）→ **仅在此时重组一次存储**。
4. 整迭代以单个 CUDA graph 重放。

**Evidence-guided 剪枝判据**
$$\Delta\mathcal{L}_i\approx-\frac{\partial\mathcal{L}}{\partial o_i}o_i+\frac{1}{2}H_io_i^2\ \xrightarrow{\text{converged}}\ \frac{1}{2}H_io_i^2\ \xrightarrow{\text{Fisher}}\ \frac{1}{2}\frac{\mathbb{E}[(\partial\mathcal{L}/\partial\tilde{o}_i)^2]\,o_i^2}{(o_i(1-o_i))^2}\ \xrightarrow{\text{use optimizer's }v_i}\ \frac{1}{2}\frac{v_i}{(1-o_i)^2}$$
其中 $v_i$ 为优化器维护的 $\left(\partial\mathcal{L}/\partial\tilde{o}_i\right)^2$ 滑动平均。

**子高斯创建判据**
$$\text{create child}\iff \text{probe satisfies parent's split criterion}\ \wedge\ \frac{\|\partial\mathcal{L}/\partial\bm{C}\|_1(\text{probe pixel})}{\text{lattice mean}}>\text{threshold}$$

**损失**
$$\mathcal{L}=(1-\lambda)\mathcal{L}_1+\lambda\,\mathcal{L}_{\text{D-SSIM}}+\lambda_2\mathcal{L}_2$$

## 复杂度分析
- **单次迭代**：$O(N_{\rm G}\cdot T_{\rm tile})$（高斯数 × tile 数），由多视图批量摊薄到 $O(\sum_v N_{\rm G}T_{\rm tile,v})$ 但只付一次执行开销；排序 $O(N_{\rm pairs})$ 基数排序。
- **总训练**：$O(I\cdot N_{\rm G}\cdot T)$，但 $I$（迭代数）因大 batch 大幅下降，$N_{\rm G}$ 因证据引导剪枝下降 24–29%，构成**双重缩减**。
- **GPU 空闲时间**：从基线的近零改善到几乎完全消除（Nsight Systems profile），是主要收益来源。
- **显存流量（L2↔VRAM）**：通过预分配 + 避免中间张量 + 精度压缩显著下降。
- **空间复杂度**：$O(N_{\rm G})$ 个高斯参数，但精度从 FP32 降至 MXINT8/MXFP8，参数显存降至约 1/4～1/8；预分配策略避免峰值时的碎片化。
- **对比**：原始 3DGS 训练 $O(30\,\text{k} \times N_{\rm G}\times T)$ 且 $N_{\rm G}$ 随稠密化增长；LiteGS 用 Morton 排序降访存但仍需 30k 迭代。

## 实验与结果
**设置**：PyTorch + 自定义 CUDA kernel，单张 NVIDIA RTX 5090。数据集沿用 3DGS：Mip-NeRF360（9 场景，室外下采样 4×4、室内 2×2）、Tanks&Temples（2）、Deep Blending（2），每 8 张留 1 张测试。

**基线**：3DGS、Faster-GS、DashGaussian、Taming-3DGS、ShorterSplatting、FastGS、SAD-GS、LiteGS，全部用作者官方实现、同一协议训练评估。训练时间对 SAD-GS 与 InstantGS **都不含结构张量预计算**（本文把它从 0.55 s 压到 0.004 s）。

**主结果（Table 1）**：
- 三个基准上**平均训练时间全部低于 1 秒**：Mip-NeRF360 **0.60 s**、Deep Blending 等基准在 **0.31–0.60 s** 区间。
- **相对原始 3DGS 加速 960–2900×**，**相对 LiteGS（最快基线）加速 49–66×**。
- 快速设置下：三个数据集 **SSIM 全部最优**；PSNR 在 Deep Blending 最优，Mip-NeRF360 与 Tanks&Temples 略低——主因是**迭代数减少后高斯位置未完全收敛**（SAD-GS 也有此现象）。
- 渲染速度在三个数据集上**全部最快**（得益于加速后的光栅化）。
- **InstantGS (Quality)** 变体：以最高渲染质量为目标调参，在三个数据集上**PSNR / SSIM / LPIPS 全部最优**，同时训练仍快于所有基线。

**定性（Fig. 4）**：尽管训练时间大幅缩短，InstantGS 保留了精细场景细节——flowers 与 bicycle 场景中的草纹理（3DGS/LiteGS 中模糊）、train 场景的山坡树木、drjohnson 场景的桌椅，比对比方法更清晰。

**消融（Table 2，从 SAD-GS 逐项累加）**：
| 组件 | 效果 |
|---|---|
| 基础管线（§3.1） | 训练时间降低 **20–36%**，质量相当 |
| Evidence-guided density control（§3.2） | 高斯数减少 **24–29%**，时间再降 **9–18%**，PSNR/SSIM 几乎不变；LPIPS 在 Mip-NeRF360 与 Tanks&Temples 略升（高斯少 → 高频细节少） |
| 系统优化（§3.3） | 三数据集时间再降，相对 SAD-GS 总加速 **20–28×**，质量几乎不变 |
| 训练配方（§4.1） | 大 batch + 远少迭代，总加速达 **68–132×**，PSNR/SSIM 与 SAD-GS 持平，LPIPS 略升 |

**GPU profile（Table 3，Nsight Systems + Nsight Compute）**：基线管线加速了 kernel、指令数减半以上但 **GPU 空闲时间几乎不变**；证据引导密度控制通过减少高斯降低显存流量与指令数；**降低训练开销消除了大部分空闲时间**并降低流量与指令；剩余空闲来自后续消除的操作（显存重分配、高斯–tile 对同步）；高斯存储与参数更新进一步降低显存流量；光栅化与损失改动消除剩余空闲时间并继续降低流量与指令；训练配方降低显存流量与指令数。

**在线重建（Table 4，集成进 i3DGS，不改其重建算法）**：Mip-NeRF360 的 garden/counter/bonsai 三条序列。
- 每关键帧 30 次迭代：延迟从 **230 ms → 24 ms**（约 10× 加速），质量相当。
- 用同等 230 ms 预算：InstantGS 跑 **500 次迭代/关键帧共 202 ms**，对比 i3DGS 30 次迭代 230 ms → **PSNR 提升 0.94 dB**，SSIM 更高、LPIPS 更低。
- 拍摄中重建**超过** i3DGS 拍摄后再离线精修 20 epoch 的结果：InstantGS **27.68 dB vs 27.36 dB**，SSIM/LPIPS 更好，且总处理时间更少（**48.1 s vs 84.6 s**）。

**流式 4D 重建（Table 5，MoRGS-s on N3DV，30 FPS 视频）**：每帧重建时间 **2755 ms → 24 ms**（约 **115×** 加速），低于 33 ms 的帧间隔 → **实时流式 4D 重建**；渲染速度 **633 FPS → 8439 FPS**。

**项目页**：https://jonggul2.github.io/instantgs/

## 局限性
- **快速设置下 PSNR 有损失**：迭代数大幅减少导致高斯位置未完全收敛，Mip-NeRF360 与 Tanks&Temples 的 PSNR 低于最优基线；需切到 Quality 变体才有最优 PSNR 但训练更慢。
- **LPIPS 轻微劣化**：高斯数减少 24–29% 意味着高频细节表达力下降。
- **强依赖具体硬件与实现**：加速来自深度定制的 CUDA kernel（MXINT8/MXFP8、half2、融合 kernel、CUDA Graphs），迁移到其他 GPU 架构（尤其无 tensor core 的老卡）收益会显著缩水。
- **结构张量预计算被排除在计时外**：虽然本文把它加速到 0.004 s，但对比协议上这一项对 SAD-GS 与本文都不计入，公平性依赖与所有基线一致的约定。
- **不覆盖质量上限**：加速的是收敛速度，而非最终可达到的质量；本方法的上限仍受基础管线（SAD-GS 系）限制。
- **数值稳定性依赖预条件**：$\frac{v_i}{(1-o_i)^2}$ 在 $o_i\to1$ 时发散，需依赖不透明度二值化正则（SuGaR 熵）压制。
- **只在 NVIDIA 上验证**：论文只报告了 RTX 5090。
- **在线/流式场景依赖外部算法**：4D 部分是把 InstantGS 的系统优化移植进 MoRGS-s，方法本身不含动态建模能力。

## 实现建议与开源参考
- **光栅化内核**：直接参考 **gsplat**（nerfstudio，模块化 CUDA kernel 库）与 **diff-gaussian-rasterization**（3DGS 官方）；InstantGS 的多视图批处理可借 gsplat 的 `fully_fused_projection` 与 tile 化设计。
- **排序**：LiteGS 的 **Morton 排序** + heavy-first 调度；64-bit 打包 key 参考 **VkSplat** 的量化深度打包。
- **精度格式**：`MXINT8`/`MXFP8` 是 Blackwell（RTX 50 系）新引入的 block-scaled 格式，需 CUDA 12.8+ 与 sm_100+；在旧卡上可退化为 FP16 + FP8（`__nv_fp8_e4m3`）或纯 FP16。
- **优化器**：Adam 的二阶矩复用即为标准 Adam 的 `exp_avg_sq`——**无需新优化器**，只需剪枝判据读取该 buffer；AdamW 解耦权重衰减参考 `torch.optim.AdamW`。
- **CUDA Graphs**：`torch.cuda.CUDAGraph` + `torch.cuda.graphs.make_graphed_callables`；高斯数量变化时更新 graph 的 kernel 参数需自定义捕获。
- **参数更新融合**：参考 **Faster-GS**（优化器融入 rasterizer backward）与 **VkSplat**。
- **半精度 alpha 混合**：CUDA `__half2` 内建（`__hmul2`/`__hfma2`）。
- **直接损失梯度**：可参考 SSIM 的可微实现（`pytorch-msssim`），或自定义 kernel 直接写 `atomicAdd` 到梯度缓冲。
- **P3M / Morton 编码**：可用 `torchmorton` 或 `pytorch3d` 的 Morton 工具；`libigl` 无关。
- **几何工具**：本论文几乎不涉及显式网格几何（3DGS 是点/椭球表示），故 libigl/CGAL/OpenMesh 关联很弱；若需要**从 3DGS 导出网格**，可用 `libigl::signed_distance`（SDF→等值面）或 `CGAL::Polygon_mesh_processing::Marching_cubes_ball`；`trimesh` 可直接载入 .ply 高斯点云。
- **项目页**：https://jonggul2.github.io/instantgs/（代码发布状态需查证，论文未在摘要中给出仓库链接）

## 与已有笔记的关系
- [[2026-10-13-SplatQ-Quadratic-Pruning-3DGS]] — 3DGS 的剪枝策略，本文 evidence-guided pruning 是同族方法（用损失增量估计而非贡献度），可直接对比判据设计。
- [[2026-09-05-TileGS-Tile-Local-Depth-Binning-Gaussian-Splatting]] — tile 化光栅化，本文的多视图批量与 tile 负载均衡直接相关。
- [[2026-11-07-HIBS-Hierarchical-Incremental-Beta-Splatting]] — 增量式 splatting 加速，与本文的批量/迭代削减思路同轨。
- [[2026-11-12-DepthGS-Depth-Guided-Gaussian-Splatting-Surface-Reconstruction]] — 深度引导的 3DGS 表面重建，本文未涉及几何但同属 3DGS 家族。
- [[2026-10-09-Dirichlet-Splatting-Coherent-Imaging]] — 3DGS 的变体基线。
- [[2026-11-06-T2-Splat-Adaptive-Topology-Mesh-Splatting]] — 自适应拓扑的 splatting，与本文"自适应高斯数量"呼应。
- [[2026-03-17-4D-Synchronized-Fields-Motion-Language-Gaussian-Splatting]] — 4D 高斯与语言驱动，本文第 4.6 节流式 4D 重建相关。
- [[2026-12-09-L4Re-低秩运动场无位姿4D重建]] — 无位姿 4D 重建，方法论对照。
- [[2026-11-10-Martine-MultiView-Surface-Reconstruction-Benchmark]] — 多视图重建评测。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering]] — 渲染质量评测基准，可用于本文 PSNR/SSIM/LPIPS 的横向比较。

## 可视化建议
1. **训练循环时间线对比图**（复刻 Fig. 2）：SAD-GS（每视图一次 forward/backward，灰色间隙=GPU 空闲）vs InstantGS（整个 batch 一次 pass），颜色标训练阶段。
2. **每 iteration 时间堆叠图**：算法贡献 vs 系统贡献 vs 训练配方的三段累加（对应 Table 2 的 20–36% / 9–18% / 20–28× / 68–132×）。
3. **GPU 空闲时间 / 显存流量 / 指令数 三联柱状图**（复刻 Table 3），突出"消除空闲时间"这一核心机制。
4. **质量-时间 Pareto 散点**：13 个基线 + InstantGS 两个变体，横轴训练时间（对数），纵轴 PSNR/SSIM/LPIPS。
5. **高斯数量 vs 训练轮次的双曲线**：SAD-GS 与 InstantGS 的 densification 曲线对比（InstantGS 少 24–29%）。
6. **证据引导剪枝可视化**：每个高斯按 $\Delta\mathcal{L}_i=\frac{v_i}{2(1-o_i)^2}$ 着色，标出被剪掉的高斯位置。
7. **探针点格示意**：$3\times3\times3$ 探针格 + 高斯投影 + 纹理波长阈值 + 损失梯度代理热图（复刻 Fig. 3）。
8. **存储布局图**：$N\times45$ → $45\times N$ 转置前后，连续高斯线程访存的 cache line 利用率对比。
9. **半精度/混合精度收益图**：FP32 vs MXFP8/MXINT8 的显存占用与精度对比。
10. **在线重建延迟条形图**：230 ms → 24 ms，以及 500 iter@202ms vs 30 iter@230ms 的 PSNR 对照。
11. **流式 4D 帧率时间线**：2755 ms/frame → 24 ms/frame 与 30 FPS 输入间隔的对比条。
12. **定性结果四联**（flowers/bicycle/train/drjohnson），标训练时间与 SSIM。
