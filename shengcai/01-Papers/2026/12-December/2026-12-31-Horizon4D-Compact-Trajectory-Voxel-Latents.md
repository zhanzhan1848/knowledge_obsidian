---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, rendering, 4D-generation, mesh-animation, voxel, latent-space, motion, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.47492
---

# Horizon4D: Scaling Text-Driven 4D Mesh Generation with Compact Trajectory Voxel Latents

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Horizon4D: Scaling Text-Driven 4D Mesh Generation with Compact Trajectory Voxel Latents |
| **作者** | Zhangyu Jin¹, Chao Li², Xin Tong², Yuanming Hu², Andrew Feng¹ |
| **发表** | arXiv cs.CV 2026-12-29 |
| **链接** | [原文](https://arxiv.org/abs/2612.47492) |
| **DOI** | 10.48550/arXiv.2612.47492 |
| **机构** | ¹University of Southern California, Institute for Creative Technologies；²Meshy AI |
| **arXiv ID** | 2612.47492 (2026-12-29) |
| **项目页** | https://jinzhangyu.github.io/projects/Horizon4D/ |
| **数据集** | Horizon-1600h（艺术家/设计师制作的 4D mesh 数据集） |

---

## 核心贡献

> **T-Voxel（Trajectory Voxel）**：把运动绑定到**位置 + 网格连通分量**上——**相切的两个表面可以独立分离运动**（解决稀疏 voxel 表示的「顶点粘连」），同时保持拓扑一致；再通过 **T-Voxel VAE + T-Voxel Flow** 在空间与时间上双重压缩，支持长序列生成。

1. **T-Voxel 表示**：每个 voxel 内**按连通分量分别建 token**（而非稀疏 voxel 把整个 voxel 压成一个 token）。
2. **T-Voxel VAE**：把 $F$ 帧折入通道 → 纯 3D 稀疏 VAE 压缩 4D 运动；轨迹用**固定波（正弦）加权和**描述。
3. **T-Voxel Flow**：在压缩潜空间做 flow matching，支持按顺序文本提示生成长序列。
4. **Horizon-1600h 数据集**：设计师/艺术家制作，时长为现有最大 4D mesh 数据集的 **4 倍以上**，且是唯一提供全部附加标注的数据集。

---

## 技术方案

### 核心思想

**问题**：现有 4D mesh 生成方法在**空间与时间都复杂的运动**上力不从心，尤其是长序列。原因之一是表示：稀疏 voxel 表示把一个 voxel 内所有面压成**单个 token**，导致相切分量共用 token → 分离时面被拉伸 → **顶点粘连（vertex sticking）**。

**解法**：把连通分量作为 token 的一等公民，运动以**轨迹（trajectory）**而非坐标形式存储。

### 关键技术

| 技术 | 说明 |
|------|------|
| **T-Voxel 体素化** | 在 $R\times R\times R$ 网格上体素化静态网格，输出 $N$ 个 token；每个 token 有体素位置 $\mathbf{p}_i\in\mathbb{Z}^3$ 与**连通分量 id** $c_i\in\mathbb{Z}$；每 voxel 最多 $K$ 个 token |
| **轨迹存储** | token 随其面运动，存**相对静态位置的位移** $\mathbf{d}_i\in\mathbb{R}^{F\times 3}$（重心坐标加权）；全零 → 保持静态姿态 |
| **亚体素偏移** | 每个 token 存由自身面计算出的亚体素偏移 → 位于自己的表面上 |
| **T-Voxel VAE（3D VAE for 4D motion）** | 把 $F$ 帧折入特征通道 → **纯 3D 稀疏 VAE**；轨迹描述为 $F$ 个固定波（由慢到快的正弦）的加权和 → 利用帧间高相关性 |
| **T-Voxel Flow** | 潜空间 flow matching，支持顺序文本提示的长序列生成 |
| **顶点反解** | 用最小二乘拟合把 token 轨迹映射回顶点位移，面 $\mathcal{F}$ 保持不变 → 拓扑全序列一致 |
| **数据增强** | 镜像 + 绕竖轴 45° 倍数旋转 + 各轴 0.8–1.2 缩放 + 平滑形变；位移同步变换；**按物体划分**训练/测试（held-out 物体的静态网格训练时从未见过） |
| **静态网格朝向归一** | 推理时静态网格可能任意朝向 → 增强同时解决 T-Voxel 轴对齐网格与任意朝向输入的错配 |

### 关键公式

**4D 网格定义**（拓扑必须一致）：

```math
\mathbf{X}\in\mathbb{R}^{V\times T\times 3},\qquad \mathcal{F}\subseteq[V]^{3}
```

**token 轨迹（重心坐标加权的位移）**：

```math
\mathbf{d}_{i}=\textstyle\sum_{j\in f_{i}}b_{i,j}\,(\mathbf{X}_{j}-\mathbf{X}^{s}_{j})
```

> $j$ 遍历 $f_i$ 的三个顶点，$b_{i,j}$ 为重心权重。所有 $\mathbf{d}_i$ 为零时 4D 网格保持静态姿态。

**T-Voxel 表示**：

```math
\mathcal{S}=\{(\mathbf{p}_{i},c_{i},\mathbf{d}_{i})\}_{i=1}^{N}
```

**T-Voxel VAE 压缩**（空间 + 时间双重压缩）：

```math
\mathbf{d}_{\text{traj}}\in\mathbb{R}^{N\times F\times 3}\ \longrightarrow\ \mathbf{z}_{\text{traj}}\in\mathbb{R}^{L\times C_{z}}
```

---

## 实验结论

- **数据集**：
  - **Horizon-1600h**：115K 个物体、数百万训练窗口；时长为现有最大 4D mesh 数据集的 **4 倍以上**；标注涵盖动作（walk/run/attack/swing/sit/eat/talk）、主体（人物、真实动物、幻想生物、机器）；静态网格的**面数与骨骼数跨越若干数量级**，训练窗口的**运动幅度与速度亦跨越若干数量级**；30 fps；按物体划分
- **基线**：AnimateAnyMesh、Motion 3-to-4、ActionMesh、BiMotion、UniMate
- **4D Mesh VAE 重建**：T-Voxel VAE 在**所有序列长度、所有指标上误差最低**；空间与时间**各压缩 16×**；序列变长时现有 VAE 误差急剧上升，**本文误差保持稳定**
- **文本→4D 生成（主结果）**：

| 方法 | 条件 | CLIP-T ↑ | DS ↓ | FVD ↓ | CD-3D ↓ | MQ ↑ | TA ↑ |
|------|------|----------|-------|--------|---------|-----|------|
| AnimateAnyMesh | 3D + Text | 0.234 | 0.154 | 298.2 | 0.0906 | 6.0% | 6.4% |
| Motion 3-to-4† | 3D + T2V* | 0.231 | 0.165 | 170.5 | 0.0924 | 10.4% | 12.4% |
| ActionMesh | 3D + T2V* | 0.234 | 0.162 | 153.9 | 0.0927 | 19.3% | 21.3% |
| BiMotion† | 3D + Text | 0.235 | 0.144 | 195.9 | 0.0864 | 7.6% | 7.6% |
| UniMate† | Rig + Text | 0.236 | 0.151 | 199.3 | 0.0931 | 3.2% | 4.0% |
| **Horizon4D** | 3D + Text | 0.236 | 0.147 | **129.2** | 0.0909 | **53.4%** | **48.2%** |

- **零样本泛化（ActionBench，$T=64$）**：文本对齐与 VLM 判分最优，几何保真度有竞争力（† 方法训练集与该基准部分重叠，本方法对其为 OOD）
- **用户研究**（Prolific，$N=46$，Cohen's $w=1.7$，power > 99.9%）：

| 方法 | SQ ↑ | MQ ↑ | MD ↑ | TA ↑ |
|------|-------|-------|-------|------|
| AnimateAnyMesh | 0.2% | 1.0% | 1.4% | 0.5% |
| Motion 3-to-4 | 4.8% | 6.5% | 6.3% | 6.3% |
| ActionMesh | 3.9% | 2.7% | 5.3% | 4.6% |
| BiMotion | 5.6% | 3.1% | 2.7% | 2.4% |
| UniMate | 3.6% | 4.8% | 4.3% | 2.7% |
| **Horizon4D** | **81.9%** | **81.9%** | **80.0%** | **83.6%** |

- **重建指标**（VAE）：L1 **0.698**、DS **0.0088**、PSNR **35.85**、LPIPS **0.0052**、Str. **0.210**
- **消融**：数据规模、3D 生成静态资产、更长时序生成、每 voxel token 数、多尺度读出、静态网格朝向均有独立消融

---

## 局限性

- **仅接受文本提示作为条件**（作者自述）——视频作为条件可更精细地指定运动，列为未来工作
- **依赖静态网格输入**（$(\mathbf{X}^s,\mathcal{F})$ 给定），只建模位移 $\mathbf{X}-\mathbf{X}^s$；不生成拓扑
- **T-Voxel 定义在轴对齐网格上** → 推理时任意朝向的静态网格需靠增强归一
- **离散化分辨率 $R$ 的取舍**：位移是连续值而非网格坐标，可移出包围盒 → 大运动不降空间分辨率，但体素数 $N$ 仍随分辨率增长
- 评测依赖 VLM 判分（MQ/TA），存在评测模型偏差风险

---

## 相关工作

- [[2026-12-29-Shape-Morphing-Mechanisms-Freeform-Plates]]
- [[2026-12-29-TriDO-Neural-Deformable-Optimizers-Tri-View]]
- [[2026-12-29-SCLR-Structure-Constrained-Low-Rank-4D-Reconstruction]]
- [[2026-12-28-TES-Attn-Sparse-Attention-Tessellation-Moment-Matching]]

---

## 实现建议

- **实现难度**：**高**（需自建稀疏 3D VAE + flow matching + 数据集 1600h）
- **预期性能**：FVD 129.2（基线最好 153.9）；用户偏好 80–84%
- **适用场景**：
  - 需要**拓扑一致的长时间 4D 网格动画**（游戏/影视角色资产）
  - 相切部件需要独立运动的场景（手持道具、多部件机械体）
- **工程建议**：
  1. **「连通分量作为 token 的一等公民」是通用可迁移的设计**——任何体素化表示（稀疏 voxel、instant-NGP、occupancy grid）都存在同样的顶点粘连问题
  2. **折时间入通道 → 用 3D VAE 处理 4D** 的技巧简单有效，空间+时间各 16× 压缩
  3. **轨迹存为固定波加权和**是帧间相关性的显式利用，比直接堆帧更省算力
  4. **按物体划分数据集**是避免「静态网格泄露」的必要纪律，值得作为标准实践
- **优先级**：**中** — 数据集本身（1600h）是长期资产；表示设计有明确借鉴价值
