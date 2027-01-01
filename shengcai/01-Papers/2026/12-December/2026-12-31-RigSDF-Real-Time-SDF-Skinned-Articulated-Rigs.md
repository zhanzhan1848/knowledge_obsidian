---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, rendering, SDF, collision-detection, BVH, neural-field, real-time, skinned-rig, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.48117
---

# RigSDF: Real-Time Signed Distance Fields for Skinned Articulated Rigs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RigSDF: Real-Time Signed Distance Fields for Skinned Articulated Rigs |
| **作者** | Hunor Laczkó (UAB / Google), Meysam Madadi (University of Barcelona), Sergio Escalera (University of Barcelona), Hugo Bertiche Argila (Google), Thabo Beeler (ETH Zürich) |
| **发表** | arXiv cs.CV 2026-12-30 |
| **链接** | [原文](https://arxiv.org/abs/2612.48117) |
| **DOI** | 10.48550/arXiv.2612.48117 |
| **机构** | Universitat Autònoma de Barcelona / University of Barcelona / Google / ETH Zürich |
| **arXiv ID** | 2612.48117 (2026-12-30) |
| **许可** | CC BY-NC-SA 4.0 |

---

## 核心贡献

> **从 rig 本身（不需要 3D 扫描、配准或动捕）学一个实时 SDF**：推理时**不构造 pose 后的网格、不重建 BVH、不做 PointNet 编码** → 查询吞吐 **9,261 poses/s**（H100），比 VolumetricSMPL-28 快 **6.6×**、比 Warp-BVH 快 **10.5×**，且**神经查询代价与三角形数量无关**。

1. **Bone-local part fields**：$P=28$ 个重叠的骨骼对齐部件场（HR-Body-64 含 10 个手指组），直接从 shape/pose 预测距离与梯度。
2. **仅用 rig 自监督**：在每个关节角度区间内采样合成姿态，用 pose 后的网格提供距离标签（无需 3D 扫描/配准/动捕）。
3. **动态包围盒 + 批量权重折叠**：逐姿态预测部件盒并把 pose 条件权重折叠进紧凑部件网络，**跳过大部分部件求值**。
4. **面外行为（off-surface）作为一等指标**：不只匹配零等值面，还评估**近表面距离与梯度**——这才是接触求解器真正需要的。

---

## 技术方案

### 核心思想

**问题**：关节角色不断变形（交互时），系统必须知道**表面何时相接、应如何分离**。SDF 同时报告「到表面的距离」与「点在哪一侧」，但 **skinned rig 定义的是变形表面**，不直接提供这两者：

- **网格查询**必须每帧 re-skin 并**重建 BVH**
- **学习式体场**需要动捕训练数据或运行时 pose 后网格

**解法**：把 SDF 直接建立在 **rig 的骨骼局部坐标系**上，用 part box 做 broad-phase 剔除，让查询完全跳过表面三角形遍历。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Bone-local part fields** | $P=28$ 个重叠部件场；每个部件的 code 编码自身形状、局部关节运动、**远端关节引起的软组织响应** |
| **局部坐标编码** | 查询点表达为部件盒在骨骼系下的局部坐标 + 归一化盒坐标 |
| **Pose-corrective SVD 压缩** | 把 rig 的 pose-corrective 算子 $\mathbf{P}$ 限制到部件表面 patch，用 SVD 取 $k=96$ 个主方向 |
| **连续 6D 旋转条件** | 每部件只接收自身骨骼 + 最高权重邻居（最多 4 个）的 6D 旋转，零填充到 24-D → 避免无关肢体的伪相关 |
| **Shape blendshapes** | $\bm{\beta}\in\mathbb{R}^{100}$ 编码身份相关的形状变化 |
| **动态 OBB 预测** | 从 $(\bm{\beta},\bm{\theta})$ 预测 28 个动态有向包围盒（对比静态 pose-union 盒：后者膨胀盒体积、尾部误差更大） |
| **批量权重折叠** | pose 依赖权重折叠进紧凑部件网络，**每姿态只做一次** |
| **Box-Rim 衰减 + softmin 混合** | 盒边缘平滑过渡；盒外点走「最近盒回退」 |
| **度量波长 Fourier 位置编码** | 比「盒归一化编码」给出更低的局部表面误差 |
| **精确代数折叠 Scale FiLM 权重** | 折叠过程无近似误差 |

### 关键公式

**局部坐标查询表达**：

```math
\mathbf{x}_{\text{local},p}=\mathbf{R}_{p}^{\top}(\mathbf{x}-\mathbf{t}_{p})-\mathbf{o}_{p}
```

> $\mathbf{R}_p,\mathbf{t}_p$ 定义骨骼系，$\mathbf{o}_p$ 是该系下盒中心。每个活跃部件网络从该局部坐标编码 + 归一化盒坐标预测距离，并以 shape/pose 为条件。活跃预测被混合；**位于所有盒之外的点改为接收「到最近盒的距离」**。

**总体目标**（含去穿透规则）：

```text
d(x; β, θ)  ←  active part fields blended  →  SDF (negative-inside)
∇x d       ←  spatial gradient from the same field  →  depenetration direction
```

---

## 实验结论

- **资产**：HR-Body-64（64 关节人体，含 10 个手指组，28 个部件）、双足、四足；CMU 动作套件、GRAB（双手操作姿态）、synthetic OOD 姿态
- **基线**：VolumetricSMPL-28（VolumetricSMPL + 28 部件，同为骨骼局部体场）、**Warp-BVH**（GPU BVH）、mesh-conditioned 方法
- **面外距离与梯度（CMU suite，世界探针 + 各模型 active-box mask）**：
  - 近表面平均距离误差 **降低 3.8×**
  - 平均梯度角误差 **降低 6.3×**
  - **接缝间隙（seam gap）降低 5.7×**
  - 全世界 View A 协议：**3.29× / 4.49×** 更低误差
  - **梯度去穿透解决 95.0% 内部点**（VolumetricSMPL-28 仅 73.7%）
  - 切片 Near-MAE **2.86 → 1.31 mm**，梯度误差 **37.9° → 6.3°**（HR-Body-64 右手局部 256³ 重建）
- **零等值面**：表面 Chamfer 距离与 F1@1mm **持平或略优**，且**学习参数不到其一半**
- **OOD 泛化**：269 个 out-of-interval CMU 姿态、GRAB 双手姿态、synthetic OOD 姿态上保持**亚毫米近表面误差**（比 VolumetricSMPL-28 低 3–4×），梯度角误差在 GRAB 与 synthetic 上低 **5–7×**
- **效率（NVIDIA H100，bfloat16）**：

| 指标 | 数值 |
|------|------|
| 每姿态 setup（骨骼系 + 盒预测 + 权重折叠） | **0.901 ms/pose** |
| 近表面 shell 查询（接触负载，1M 查询） | **44.3 Mpts/s** |
| 批量多姿态（$B=1$，10K 查询/姿态） | **1,012 poses/s**（比 VolS-28 **2.5×**、比 Warp-BVH **4.2×**） |
| 批量多姿态（$B=32$） | **9,261 poses/s**（比 VolS-28 **6.6×**、比 Warp-BVH **10.5×**） |
| 相对 VolumetricSMPL-28 的 per-pose setup 时间 | **降低 4.4×** |

  - **神经查询代价不随三角形数增长**（字段查询不遍历表面三角形）
  - 批量折叠把 RigSDF 从 1,012 提到 9,261 poses/s
- **消融（每个组件消除一种几何伪影）**：
  - 去掉 pose-blendshape SVD → 蹲姿时肩/躯干误差
  - 去掉 rank-96 patch SVD → 残留肩/躯干误差
  - 去掉 Fourier 特征 或 用盒归一化编码 → 关节手部局部表面误差更高
  - 静态 pose-union 盒 → 盒体积膨胀、尾部误差更大（对比预测动态盒）
- **下游任务**：抓取、自穿透消解、单目姿态拟合（含自接触）、布料垂挂

---

## 局限性

- **只条件化当前 shape 与 pose** → **不建模历史依赖的软组织运动**（软体惯性/二次动力学）
- **只表示 skinned body**：**服装、头发、外部物体、内部解剖**需独立几何
- 人类实验只用主 64 关节身体 rig
- 训练需要**每关节角度区间内的合成姿态采样** + pose 后网格距离标签 → 仍需 rig 的 skinning 管线（但不需要扫描/配准/动捕）
- SDF 只给**几何**，不含材质/接触物理属性
- 硬件基准依赖 H100 + bfloat16 融合 kernel；低端 GPU 上的绝对吞吐未报告

---

## 相关工作

- [[2026-12-30-Adaptive-Worlds-Walk-on-Spheres-Query-Dependent-LoD]]
- [[2026-12-28-TES-Attn-Sparse-Attention-Tessellation-Moment-Matching]]
- [[2026-12-25_SpectraSim-GPU-Ray-Tracing-Microarchitecture]]
- [[2026-12-16-Invers3R-Streaming-Scene-scale-Inverse-Rendering]]

---

## 实现建议

- **实现难度**：**高**（part field 架构 + 权重折叠 + 动态盒预测 + 融合 kernel 都需要工程投入）
- **预期性能**：9,261 poses/s @ H100（$B=32$）；44.3 Mpts/s 近表面查询；setup 0.901 ms/pose
- **适用场景**：
  - **角色交互的实时碰撞与接触**（游戏角色自我碰撞、角色-道具接触）
  - 需要**大量多点距离查询**的接触求解器
  - 训练数据受限（无法获得 3D 扫描或动捕）但有 rig 的场景
- **工程建议**：
  1. **「把 SDF 建在骨骼局部系 + 动态 OBB broad-phase」是可直接迁移的加速范式**——本质是用**空间分块替代三角形遍历**，这是与 BVH 竞争的另一条路线
  2. **评估 SDF 时必须看面外行为（近表面距离 + 梯度误差），不能只看零等值面重建质量**——本文正是用这一点揭示了 VolumetricSMPL-28 的「表面像但接触难用」
  3. **批量权重折叠**把 pose 条件的成本摊到一次，是把神经场推入实时管线的关键技巧
  4. **静态 pose-union 盒会膨胀盒体积** → 应预测动态盒
  5. 与 GPU BVH 的对比结论对渲染域同样重要：**「重建三角形数」不再是查询成本的驱动因素**
- **优先级**：**中** — 方法本身偏机器人/角色域，但其「part field + 动态盒 + 批量折叠」三件套对任何实时距离查询（含渲染中的 probing/接触）有参考价值
