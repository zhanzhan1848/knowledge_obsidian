---
title: "Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig"
arxiv: 2612.27727
date: 2026-12-17
tags: [几何处理, 几何, 4D重建, 动态城市场景, 相机阵列, 高斯泼溅, 场景流测试, 结构光束法平差]
source: arxiv
---

# Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig

## 一句话总结
RigiTree 抓住「**同一相机阵列的所有相机共享一条本体轨迹**」这一几何约束，把它注入单目 4D 重建器（WorldTree/MoSca）——用 rig-aware SfM 从图像估计位姿、用 ego-motion 补偿的场景流测试替代对极线测试（从而能发现与自车同向行驶的车）、用跨相机关联把运动物体在相机间连成一条轨迹——实现**无外部位姿、无 LiDAR、无标注**的动态城市场景 4D 高斯重建，并发布 CARLA 基准 ReplayDrive。

## 问题定义
从 RGB 视频重建动态城市场景，需要**解耦相机运动、场景几何与物体运动**三件事。

已有方法的问题：
- **驾驶场景重建器**（OmniRe、Street Gaussians 等）：需要车辆定位给出的相机位姿，且大多需要**跟踪的 3D 框**，通常还配 LiDAR；有些（如 4DGF）会精化给定位姿，但**起点仍是给定位姿**。
- **单目 / 通用动态重建器**（MoSca、WorldTree、Deformable-GS）：把每个时刻当作单一视角，难以跟踪动态物体。
- **多相机动态方法**：要么假定相机静止（NoPo4D），要么从框标签学习哪些物体在动（DGGT），要么需要已知位姿与重叠视野。
- **利用 rig 结构估计位姿的方法**（COLMAP、GLOMAP、Rig3R、On-the-fly reconstruction）：只重建静态场景。全景方法要么假定静态，要么**移除**运动物体，要么依赖 LiDAR，要么用静态相机（Stitch4D）。

> **据作者所知，没有任何方法能在任何阶段都不使用外部位姿、LiDAR 或标注的前提下，从移动 rig 重建动态场景。**

**camera-only 设置的意义**：大量驾驶视频（仅相机车、消费级相机）拍摄时没有 LiDAR 或精确定位；而**多相机 rig 是常见采集配置**。极端情形是——**单个 360° 相机本身就是一个 rig**，它的四个水平立方体面共享同一光心。

## 核心方法
RigiTree **保留 WorldTree 重建器，改变三处**：如何检测运动内容、如何把 rig 的相机绑在一起、位姿从哪来。作为**逐场景优化**，**不需要新架构或新训练**——只有视图之间的连接变了。

### 3.1 检测运动车流
每相机点轨迹（CoTracker）提供候选，**场景流测试**在两个层级提供决策：像素级（播种动态轨迹）与轨迹级（给运动脚手架打标签）。

**为什么不用对极线测试**：MoSca 与 WorldTree 的对极线测试只测量「到对极线的距离」，因此**对沿对极线方向的运动完全失明**——而这正是与自车同向或反向行驶的车流的常见情形。场景流测试改为测量「与静态点预测位置之间的完整位移」。

对相机 $c$ 第 $t$ 帧中深度为 $d$ 的像素 $\bm{x}$，若它是静态的则在下一帧 $t'$ 到达的位置为
$$\hat{\bm{x}}=\pi\!\left(\bm{K}\,\bm{E}_c^{-1}\,\bm{T}_{\rm body}(t'_c)^{-1}\bm{T}_{\rm body}(t_c)\,\bm{E}_c\,d\,\bm{K}^{-1}\tilde{\bm{x}}\right)$$
其中 $\tilde{\bm{x}}$ 为齐次像素坐标、$\bm{K}$ 为内参、$\pi$ 为透视投影、$\bm{E}_c$ 为相机 $c$ 的相机-本体外参、$\bm{T}_{\rm body}(t_c)$ 为其曝光时刻的本体-世界位姿。观测位置 $\bm{x}'$ 由光流（RAFT）给出。判为运动当且仅当：
$$m(\bm{x})=\big[\,\|\bm{x}'-\hat{\bm{x}}\|_{2}>\tau\,\big]$$
阈值 $\tau$ 在**一条不用于评测的 Argoverse 2 日志**上设定，并对所有数据保持不变。当轨迹多数样本为运动时，该轨迹标为动态（有仿真深度时，改用两个提升到 3D 的点之间的位移做阈值判定）。

### 3.2 The Rig
**① 每一时刻一个位姿**
把各视图独立的逐帧相机替换为**单一本体轨迹** $\bm{T}_{\rm body}(t)$ + 固定外参 $\bm{E}_c$（来自 rig 标定），相机 $c$ 在其曝光时刻被定位为 $\bm{T}_{\rm body}(t_c)\bm{E}_c$。**同一时刻的相机从此不可能对车辆在哪产生分歧。** 立方体各面同时曝光；Argoverse 2 的相机依次触发，故 $\bm{T}_{\rm body}$ 需**插值到每个相机自己的时间戳**。

**② 相机间互相匹配**
SfM 只匹配被指定的图像对；当每个相机被独立处理时，rig 会被重建为近乎互不相连的组件。由于每张图都属于某个「帧」（同一时刻曝光的相机集合），**一个被指定的图像对可扩展为两帧相机的所有组合**——在立方体 rig 上最多 16 对。错误配对不会产生几何验证的内点而被丢弃；正确的配对把相机绑在一起——**车辆前進时，前相机在时刻 $t$ 看到的正是侧相机在 $t+k$ 看到的**。

**③ 跨相机关联（Cross-camera association）**
动态跟踪器逐相机运行，所以离开一个视野的表面点会在下一个相机中被重新初始化为无关轨迹，**没有动态轨迹能跨越两个相机**。关联无需训练：每个样本通过共享轨迹提升为米制 3D 位置。在重叠很少或没有重叠时**没有同刻对应**；信号是**时间偏移**的——离开一个视野的点会在稍后进入下一个视野。于是把早先的轨迹片段沿其速度前推，再与后来的片段在公共时刻比较：

设 $\bm{X}_a(t)$ 为片段 $a$ 的米制 3D 位置，$\bm{V}_a(t)$ 为其有限差分速度，$t_a$ 为最后采样时刻。对来自另一相机、起始时刻不晚于 $t_a+G$ 个本体时间的片段 $b$，用 $\hat{\bm{X}}_a(t)=\bm{X}_a(t_a)+(t-t_a)\bm{V}_a(t_a)$ 前推（$t>t_a$ 时用观测位置），并在 $b$ 的前 $W$ 个样本 $\mathcal{T}_{ab}$ 上，若
$$\max_{t\in\mathcal{T}_{ab}}\|\hat{\bm{X}}_a(t)-\bm{X}_b(t)\|<r,\quad \max_{t\in\mathcal{T}_{ab}}\|\bm{V}_a(t_a)-\bm{V}_b(t)\|<\nu$$
则接受 $(a,b)$ 为候选。候选用**匈牙利算法**按平均距离 $c_{ab}=|\mathcal{T}_{ab}|^{-1}\sum_{t\in\mathcal{T}_{ab}}\|\hat{\bm{X}}_a(t)-\bm{X}_b(t)\|$ 一对一消解（仿 tracklet stitching），使每个片段至多一个前驱与一个后继，**从而一条轨迹可跨越多个相机链式连接**。

### 3.3 Rig-aware 姿态估计
完全不用外部定位估计所有位姿，**使用 COLMAP 的 rig 支持**。内参与 rig 外参固定，无任何位姿进入估计器。**米制尺度**来自输入深度与三角化深度之比的中位数，不做对齐；未注册或有离群的本体时刻的位姿用插值。作者比较 COLMAP 的增量 mapper 与全局 mapper **GLOMAP**，并为分离两种 rig 机制设计三个变体：独立相机、rig 扩展匹配但 mapping 时无共享位姿、两者兼有。**流水线采用完整 rig + GLOMAP。** 估计出的位姿随后**替换整个流水线中的真值**，所有依赖位姿的步骤（从动态轨迹播种到每个度量）都重算。

### 3.4 4D 重建
360° 全景被**拆成立方体面**，每面作为普通透视视频处理。逐面先验给出**度量深度**（Metric3D v2）、**点轨迹**（CoTracker）与**光流**（RAFT）。场景流测试标记轨迹为静态/动态；动态片段跨相机链接。高斯**附着在由动态轨迹构建的运动脚手架**上，然后按 3DGS / MoSca / WorldTree 做光度拟合，动态高斯被限制在运动掩膜内；真实数据上额外加**天空模型与逐相机仿射色彩校正**（同 OmniRe）。**动态场景按本体时间索引**，故同一时刻的所有相机约束同一场景状态。位姿来自 rig-aware SfM 并在拟合期间保持固定。

## 创新点
- **移动 rig 上的无标注、无位姿 4D 重建**：把 rig 结构引入既有单目 4D 重建器，附带一个能捕捉**沿自车运动方向**的动态物体的运动测试。
- **跨相机轨迹关联**：在重叠很少或完全没有重叠的情况下，把运动物体在相机之间保持为一条轨迹。
- **rig-aware 位姿估计的解剖式分析**：分别量化「跨相机匹配」与「共享位姿」两个机制的贡献——**跨相机匹配在 ReplayDrive 上降误差 3.0×，共享本体位姿再降 2.9×**（合计 9×）；在 Argoverse 2 上共享位姿更关键（**63×**）。
- **ego-motion 补偿的场景流测试**替代对极线测试：运动区域 IoU 从 **25.2% → 82.2%**（fit mask）、**10.9% → 38.7%**（seeding mask）。
- **发布 ReplayDrive**：CARLA 基准，含移动 360° 相机、精确位姿、逐 actor 轨迹与实例标签，且可沿**新路径重放交通**以评测「训练路径之外」的新视角合成。

## 关键公式与算法流程
**A. 位姿估计**
1. 把 rig 的每个相机当作普通透视帧；内参与外参固定。
2. 用 COLMAP/GLOMAP 的 rig 扩展匹配：把指定图像对扩展为两帧相机的所有组合（立方体 rig 最多 16 对）；RANSAC 几何验证剔除错误配对。
3. 共享一个本体轨迹 $\bm{T}_{\rm body}(t)$；米制尺度取深度比中位数；离群时刻位姿插值。

**B. 运动检测**
4. 逐相机跑 Metric3D v2（深度）、CoTracker（点轨迹）、RAFT（光流）。
5. 对每个轨迹样本计算静态预测位置 $\hat{\bm{x}}$（Eq. 1），与观测位置 $\bm{x}'$ 比对；$\|\bm{x}'-\hat{\bm{x}}\|_2>\tau$ 判为运动（Eq. 2）。轨迹多数样本运动 → 动态。
6. 得到 **seeding mask**（动态轨迹在哪里稠密化）与 **fit mask**（动态高斯被限制在何处）。

**C. 跨相机关联**
7. 每个轨迹样本经共享轨迹提升为米制 3D 位置。
8. 前推早先片段 $\hat{\bm{X}}_a(t)=\bm{X}_a(t_a)+(t-t_a)\bm{V}_a(t_a)$，与后来片段比对（位置阈值 $r$、速度阈值 $\nu$、时间窗口 $G$、样本数 $W$）。
9. 匈牙利算法按平均距离 $c_{ab}$ 一对一消解，链式连接成跨相机轨迹。

**D. 4D 高斯拟合**
10. 静态 3D 高斯建模背景；动态高斯附着在由动态轨迹构成的运动脚手架（节点沿链接后的轨迹运动）。
11. 光度拟合（3DGS + MoSca + WorldTree），动态高斯限于运动掩膜；真实数据加天空模型与逐相机仿射色彩校正。
12. 按本体时间索引场景；所有依赖位姿的步骤用估计位姿重算。

**关键公式**
$$\hat{\bm{x}}=\pi\!\left(\bm{K}\,\bm{E}_c^{-1}\,\bm{T}_{\rm body}(t'_c)^{-1}\bm{T}_{\rm body}(t_c)\,\bm{E}_c\,d\,\bm{K}^{-1}\tilde{\bm{x}}\right),\qquad m(\bm{x})=\big[\,\|\bm{x}'-\hat{\bm{x}}\|_2>\tau\,\big]$$
$$\hat{\bm{X}}_a(t)=\bm{X}_a(t_a)+(t-t_a)\bm{V}_a(t_a),\qquad \max_{t\in\mathcal{T}_{ab}}\|\hat{\bm{X}}_a(t)-\bm{X}_b(t)\|<r,\ \max_{t\in\mathcal{T}_{ab}}\|\bm{V}_a(t_a)-\bm{V}_b(t)\|<\nu$$
$$\bm{T}_{\rm body}^{\rm final}=\text{rig-aware BA 输出},\quad \bm{T}_{c}=\bm{T}_{\rm body}(t_c)\bm{E}_c$$

## 复杂度分析
- **位姿估计**：rig 扩展匹配使每对的比较数从 1 增至至多 16（立方体 4 面 × 4 面）→ 匹配阶段 $O(16N_{\rm pair})$；BA 为标准 rig-aware BA（COLMAP/GLOMAP），单次求解。
- **逐面先验**：$O(N_{\rm frames})$ 的 Metric3D / CoTracker / RAFT 前馈推理（每相机独立，可完全并行）。
- **场景流测试**：$O(N_{\rm track\,samples})$（每样本一次投影 + 距离计算）。
- **跨相机关联**：片段对比较 $O(K^2\cdot W)$（$K$ = 片段数，$W$ = 比对样本数）+ 匈牙利算法 $O(K^3)$。
- **4D 拟合**：3DGS 光度优化，$O(I\cdot N_{\rm G}\cdot T_{\rm tile})$，为整体主导成本。
- **空间复杂度**：$O(N_{\rm G}+N_{\rm tracks}+N_{\rm images})$。
- **作者明说**：方法是**基于优化的**，因此**序列长度受限**。

## 实验与结果
**Rigs**：① CARLA 中模拟的 360° 相机（cubemap，四个面共享同一光心，无重叠平铺），使用其 4 个水平面；② **Argoverse 2** 的 7 相机环绕 rig（相邻相机略有重叠、依次曝光，用各相机自己的时间戳处理；重采样到统一针孔模型）。

**ReplayDrive**（新基准）：360° 相机穿行车流，提供真实数据无法给出的精确位姿、深度、实例分割与每个 actor 的轨迹。**把记录的交通沿新 ego 路径重放**即可得到训练轨迹之外的地面真值。规模：**55 个序列 × 200 帧**，两个城镇，**199 个车辆 actor**；每 8 个前面帧留 1 个 → 每序列 **775 训练 / 25 测试视图**。Argoverse 2 上用 NeuRAD 选的 **10 个序列**。

**指标**：全图 PSNR/SSIM；**Valid** PSNR（有限深度像素，排除天空与自车车身）；**Dyn** PSNR（仅运动 actor，ReplayDrive 用实例标签，Argoverse 2 用速度 ≥ 1 m/s 的 actor 的投影 3D 框）；运动区域掩膜的 precision/recall/IoU；位姿的平移与旋转误差（Sim(3) 对齐后）。

**基线**：box 方法 **OmniRe**（去车身模型）与 **Street Gaussians**；无标签方法 **PVG** 与 **Deformable-GS**。内部基线：仅前面（mono）、全部相机但不做关联（rig base）。匹配输入时所有方法用同一份 Metric3D v2 深度（反投影为点云给竞争者）；原生输入（ReplayDrive）给它们仿真深度。

**① ReplayDrive 留出视图（Table 1）**
- **匹配输入**（camera-only 设定，即本文目标）：RigiTree 用**自己估计的位姿**却在**每一项指标上领先**，valid 像素高 **1.3 dB**、运动 actor 高 **0.8 dB**——而竞争者用的是**真值位姿**，且 OmniRe 与 Street Gaussians 还用了**真值 3D 框**。
- **原生输入**（oracle 设定，仿真深度 + 真值位姿）：RigiTree 同样全项领先，valid 高 **0.4 dB**、动态 actor 高 **1.3 dB**。

**② 训练路径之外（Table 2）**：沿**横向偏移至多 1.2 m（25 m 周期）**的路径渲染每模型，每序列 200 个视图，对比 CARLA 以重放交通重渲染的该路径（**只有视角变了**）。RigiTree 在路径上与路径外**都是最优**（PSNR 与动态 actor）。

**③ 真实数据 Argoverse 2（Table 3）**：留出帧（每 8 帧，前左与前右相机）上 RigiTree 的 valid PSNR 比最佳竞争者 OmniRe 高 **1.1 dB**，动态 actor 低 0.4 dB，且**未用其 3D 框**。留出相机（两个侧相机，训练中从未见过）测试从未训练视角的泛化：RigiTree 领先无标签的 PVG，与 Deformable-GS 在 valid 像素持平、在动态 actor 略领先，但落后 box 方法 0.3–0.4 dB（valid）与 0.3–0.8 dB（动态）。

**④ 位姿估计（Table 4，Sim(3) 对齐后）**
- **ReplayDrive**：完整 rig + 全局 mapper 达到 **2.1 cm**。**逐步加入**：跨相机匹配降误差 **3.0×**，共享本体位姿再降 **2.9×**（合计约 9×）。单相机对照：DROID-SLAM **36.9 cm**、COLMAP + 全局 mapper **29.7 cm**——**rig 约束才是把误差拉进厘米级的原因**。
- 用这些位姿重跑全流水线（**未对齐**，所有依赖位姿的步骤重算），fit mask 变化**不到 2 个百分点** → **替换真值位姿几乎没有代价**。
- **Argoverse 2**（对车辆定位，5 条日志）：增量 mapping 达 **5.2 cm / 0.16°**，全部日志注册，比独立相机**低 63×**。与 ReplayDrive 不同，**在真实数据上仅跨相机匹配是不稳定的**——没有共享本体位姿时，跨相机链接可能把错误结构绑在一起，**只有共享位姿才让它们可靠**。

**⑤ 无标签运动检测（Table 5）**
- 场景流测试替代对极线测试：**seeding mask IoU 从 10.9% → 38.7%**，**fit mask IoU 从 25.2% → 82.2%**。
- 全景输入带来精度增益：同召回下 **85.9%** vs 单目输入的 62.1%；完整 rig 相比 rig base 增加召回与 IoU。
- 对照 **OneFormer**（Cityscapes 预训练分割器，把所有可动类都当作运动）：在这些片段上分数更高，**但它需要语义标签且无法区分停放车辆与行驶车辆**，而本文的测试**直接检测运动、无需标签**。

**代码**：https://github.com/Irautak/Panoramic_rec4D

## 局限性
- **360° 设定只在仿真中测试**：真实数据只有 Argoverse 2 的 7 相机环绕 rig；真实全景移动 rig 未验证。
- **基于优化 → 序列长度受限**：逐场景优化无法扩展到长序列/长时间。
- **需要标定的 rig**：内参与 rig 外参必须已知（"a calibrated moving camera rig"）；自标定未做。
- **依赖单目先验（Metric3D / CoTracker / RAFT）**：其误差直接传递；跨相机关联的阈值 $r,\nu$ 与时间窗 $G$ 是手工超参。
- **运动检测仍不完美**：seeding mask IoU 仅 38.7%；OneFormer 等有监督方法在部分片段上更强。
- **真实数据上落后 box 方法**：留出相机上 valid PSNR 落后 0.3–0.4 dB。
- **动态 actor 上略逊**：Argoverse 2 留出帧上比 OmniRe 低 0.4 dB。
- **位姿在真实数据上需要插值**：Argoverse 2 相机依次曝光，单一刻画时刻不共享；跨相机链接仍可能有误。
- **仅支持刚性运动脚手架**：非刚性变形不在范围内（对比 Deformable-GS）。
- **需要实例级真值评测**：Dyn 指标依赖 simulator 标签或 3D 框投影。
- **静态/动态划分依赖阈值 $\tau$**：单一全局阈值可能不适应不同速度的交通。

## 实现建议与开源参考
- **rig-aware SfM**：直接用 **COLMAP**（其 rig 支持）或 **GLOMAP**（全局 mapper，论文采用）；两者均可 `pip install` / 源码编译，或用 `pycolmap`（Python 绑定）。
- **全景拆分**：360° cubemap → 4 个透视面可用 `nerfstudio` 的 `colmap`/camera 模型工具、`py360convert`（`cvt.cube_to_persp`）、或自写 cubemap 采样（`pytorch3d` 的 `CubemapToEquirecConversion` / `EquirectangularToCubemap`）。
- **深度**：**Metric3D v2**（论文使用）；备选 Depth Anything v2 / DA3（见 [[2026-12-21-Generative-World-Chronology]]）。
- **点轨迹**：**CoTracker**（论文使用）；光流 **RAFT**（`torchvision.models.optical_flow.raft_large`）；备选光流 **SEA-RAFT**。
- **跨相机关联（tracklet stitching）**：论文改编自 tracklet stitching 方法；匈牙利算法用 `scipy.optimize.linear_sum_assignment`；3D 位置提升与前推用 `numpy`/`torch`。
- **运动脚手架与 4D 高斯**：以 **WorldTree / MoSca** 为基座（论文保留其先验与表示）；底层光栅化用 **gsplat** 或 `diff-gaussian-rasterization`；深度/梯度先验用 MoSca 的 depth + track + flow 组合。
- **天空模型与逐相机仿射色彩校正**：参考 **OmniRe** 的实现。
- **相机模型与投影**：本体内外参可用 `torch` 手写 SE(3) 复合；`pytorch3d` 的 `PerspectiveCameras` 可做投影与深度 warp。
- **渲染评测**：`nerfstudio` 的 viewer + `lpips`/`torchmetrics`；PSNR/SSIM 用 `skimage` / `torchmetrics`。
- **CARLA 基准**：**CARLA Simulator** 的 `carla` Python API（可生成 ReplayDrive 类似的移动 360° rig 与交通重放）；参考代码 https://github.com/Irautak/Panoramic_rec4D
- **代码**：https://github.com/Irautak/Panoramic_rec4D

## 与已有笔记的关系
- [[2026-12-09-L4Re-低秩运动场无位姿4D重建]] — 同为「无位姿 4D 重建」，本文用 rig 几何约束，本文方法学上更工程、更可控。
- [[2026-11-06-FlowRig-Unified-Skeleton-3D-4D-Flow-Matching]] — 骨架/运动脚手架，与本文的 motion scaffold 直接对应。
- [[2026-11-07-4DPS-4D-Point-Splatting-mmWave-Radar]] — 4D 表示与点泼溅。
- [[2026-11-20-Facet-SLAM-Real-Time-Triangle-Splatting-SLAM]] — SLAM + splatting，涉及位姿估计与高斯表示的结合。
- [[2026-11-20-TRoPE-Topology-Aware-Relative-Positional-Encoding-4D]] — 4D 相对位置编码。
- [[2026-11-30-4EVER-4D-Ellipsoid-Volumetric-Video-Rendering]] — 4D 体渲染。
- [[2026-11-23-FFGaussType-FeedForward-Glyph-SVG-Gaussian.md]] — 高斯表示变体。
- [[2026-11-10-Martine-MultiView-Surface-Reconstruction-Benchmark]] — 多视图重建基准与评测方法。
- [[2026-11-23-ParaBMG-Parallel-Block-Multigrid-Unstructured-Meshes]] — 稀疏求解加速（BA 场景）。
- [[2026-12-14-Efficient-Open-Boundary-Poisson-Solves]] — 稀疏线性求解加速。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering]] — 神经渲染评测。

## 可视化建议
1. **方法总览图**（复刻 Fig. 2）：全景拆面 → 逐面先验（深度/轨迹/光流）→ rig-aware SfM（共享本体轨迹）→ 场景流测试 → 跨相机关联 → 4D 高斯拟合（含天空模型与色彩校正），用不同颜色区分三条改动。
2. **rig 几何约束示意**：8 相机环绕 rig 的本体轨迹 + 各相机外参，画出「同一时刻所有相机必须同意」的约束；对比「独立相机」的分裂重建。
3. **位姿误差分解柱状图**（Table 4）：ReplayDrive 与 Argoverse 2 上「独立 / +跨相机匹配 / +共享位姿」三段累加，标 3.0×、2.9×、63×。
4. **场景流测试 vs 对极线测试可视化**：并排显示两者的残差场，圈出「与自车同向行驶的车」——对极线测试在此漏检。
5. **运动掩膜对比图**：对极线测试掩膜 vs 场景流测试掩膜 vs GT actor 轮廓（红填充/绿描边，复刻 Fig. 4）。
6. **跨相机关联示意**：立方体四个面上同一辆车的轨迹片段，用不同颜色标出被链接的片段与前推预测位置 $\hat{\bm{X}}_a(t)$。
7. **渲染对比矩阵**：ReplayDrive 与 Argoverse 2 上 OmniRe / Street Gaussians / PVG / Deformable-GS / RigiTree 的裁剪放大图（复刻 Fig. 3），突出「丢失运动车 / 打碎成 splats / 模糊」vs「RigiTree 保持完整」。
8. **训练路径外渲染**：横向偏移 1.2 m 路径上的渲染序列 + CARLA 重渲染真值对比。
9. **漂移指标图**：按到首帧距离分箱的 PSNR（valid / dyn）曲线，标注 775/25 训练测试划分。
10. **复杂度/可行性图**：各阶段耗时分解（位姿估计 / 先验 / 运动检测 / 关联 / 拟合）。
