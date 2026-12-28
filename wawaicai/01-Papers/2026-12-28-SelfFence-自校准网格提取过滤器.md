---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 几何处理, 网格提取, TSDF融合, MarchingCubes, 高斯泼溅, 点云重建, 自适应阈值, 离群点剔除, 掠射角, 法向一致性]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2612.38340
arxiv: 2612.38340v1
venue: VISAPP 2027 (Accepted)
---

# SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting |
| **作者** | Yukun Shi, Zhentao Huang, Minglun Gong（University of Guelph, 加拿大） |
| **发表** | arXiv 2612.38340v1 (cs.CV)，2026-12-23 提交；**VISAPP 2027 录用**；CC BY 4.0 |
| **链接** | [arXiv](https://arxiv.org/abs/2612.38340) · [HTML 全文](https://arxiv.org/html/2612.38340v1) · [代码](https://github.com/Ricky-S/SelfFence) |
| **基座模型** | PGSR、2DGS、RaDe-GS（三种架构迥异的 GS 表面重建） |
| **数据集** | DTU（15 扫描）、Tanks and Temples（6 场景） |

---

## 核心贡献

> GS 表面重建方法（PGSR / 2DGS / RaDe-GS）**提取网格的方式完全一样**：渲染深度图 → **TSDF 融合** → Marching Cubes，且**每个像素被同等对待**。本文用**每图自校准**的规则替代手工固定角度阈值，**无需训练、无需逐数据集调参**，是一个**即插即用**的过滤器。

**关键洞见**：

> "破坏 TSDF 融合的像素活在**每张图角度分布的上尾**，而这个尾巴**随视角、骨干网络和数据集移动**，所以**没有哪个单一标量能处处落在正确位置**。"

论文用两个硬证据说明固定阈值不可行：
- 在 PGSR 上找到的**最佳固定阈值**会让 **RaDe-GS 的 DTU 误差恶化 27.5%**
- **纯数据导出的栅栏（fence）在 T&T 的三个骨干中有两个会静默退化成近似 no-op**

**因此规则必须自校准**：每个阈值 = 该角度**逐图分布的中位数 + 2σ**，并**在统计量失去物理意义处**用几何掠射角兜底。

---

## 技术方案

### 核心思想

**两个早已知的逐像素可靠性线索**（都不是新东西，但从未在 TSDF 提取阶段组合使用，也从未从数据推导阈值）：

| 线索 | 起源 | 含义 |
|---|---|---|
| **深度入射角** $\alpha_d$ | 经典 MVS 可靠性信号（COLMAP 的 incident-angle prior） | 掠射观测放大深度误差 |
| **法向一致性角** $\alpha_n$ | 表面对齐 GS 中的训练时正则项 | 渲染法向与深度导出法向不一致 |

**问题**：标准 RGB-only 渲染深度管线中，提取阶段**最多只用其中一个**，且阈值**手工按数据集设定**（例如 PGSR 在 T&T 上开了 80° 深度角过滤，但在 DTU 上不开）。

**SelfFence 的做法**：从**渲染器自身的统计量**推导阈值。

### 关键技术

| 技术 | 说明 |
|------|------|
| **深度导出法向** | 对反投影 3D 点 $\mathbf{P}(\mathbf{p}) = D(\mathbf{p})\tilde{\mathbf{d}}(\mathbf{p})$ 做**中心差分**：$\mathbf{N}_D = \mathbf{w}/\|\mathbf{w}\|$，$\mathbf{w} = \Delta_u\mathbf{P}\times\Delta_v\mathbf{P}$，**排除边界像素** |
| **深度入射角** | $\alpha_d(\mathbf{p}) = \arccos(|\mathbf{d}(\mathbf{p})\cdot\mathbf{N}_D(\mathbf{p})|)$ —— **绝对值消除深度导出法向的符号歧义** |
| **法向一致性角** | $\alpha_n(\mathbf{p}) = \arccos(|\mathbf{N}(\mathbf{p})\cdot\mathbf{N}_D(\mathbf{p})|)$ |
| **🔴 掠射放大的几何根源** | 沿法向的扰动 $\delta$ 导致深度扰动 $\delta/\cos\alpha_d$：**80° 时放大 5.76×**，**85° 时 11.47×**，$\alpha_d\to90°$ 时发散 → 这正是 **80° 兜底的几何依据** |
| **逐图栅栏** | $\tilde\theta_c^{(k)} = \mathrm{median}(\alpha_c^{(k)}|_{V_k^c}) + 2\sigma(\alpha_c^{(k)}|_{V_k^c})$。$2\sigma$ 是**常用单侧离群阈值**；栅栏位置由**每图自己的中位数与散布**决定 |
| **两轴顺序测试** | 深度轴用**所有有效深度像素** $V_k^d = \{\mathbf{p}: D_k(\mathbf{p})>0\}$；法向轴用**通过深度测试的像素** $V_k^n$ |
| **🔴 几何兜底（仅深度轴）** | 若 $\tilde\theta_d^{(k)} > 90°$（分布过宽或偏向掠射）→ 改用 $\theta_{\text{cap}} = 80°$。**法向轴无需兜底**（六个组合的全部视图中仅一次超过 90°） |
| **🔴 为什么必须要有兜底** | 没有兜底时，这些视角**完全不过滤**（逐像素角按构造被 90° 界住），而**其它视角仍在拉高平均指标 → 掩盖了最差视角上的静默失败**。这是论文方法论上最关键的设计 |
| **保留判定** | 像素**两个轴都通过**才保留 |
| **无需额外推理/训练** | 两个轴用的都是**渲染深度图和法向图里已有的逐像素信号** |

### 重要实测观察

- **深度轴栅栏超过 90° 的视角比例**：DTU **11%–31%**，T&T **82%–85%**（依骨干而异）→ **在 T&T 上，深度轴几乎完全由兜底主导**，自校准主要来自**法向轴**
- **逐图角度分布是偏斜的，远非正态** → 这正是不能用"固定 σ 倍数 × 标准差"或正态分位数的原因，也是论文用**中位数 + 2σ** 而非均值的原因

---

## 公式

```math
% 深度导出法向（中心差分，排除边界像素）
\mathbf{N}_D(\mathbf{p}) = \frac{\mathbf{w}}{\|\mathbf{w}\|},
\qquad \mathbf{w} = \Delta_u\mathbf{P}(\mathbf{p}) \times \Delta_v\mathbf{P}(\mathbf{p}),
\qquad \mathbf{P}(\mathbf{p}) = D(\mathbf{p})\,\tilde{\mathbf{d}}(\mathbf{p})

% 两个角度（绝对值消符号歧义）
\alpha_d(\mathbf{p}) = \arccos\big(|\mathbf{d}(\mathbf{p})\cdot\mathbf{N}_D(\mathbf{p})|\big)
\alpha_n(\mathbf{p}) = \arccos\big(|\mathbf{N}(\mathbf{p})\cdot\mathbf{N}_D(\mathbf{p})|\big)

% 掠射放大：深度扰动 = δ / cos α_d
%   80° → 5.76×    85° → 11.47×    90° → 发散

% 逐图栅栏（式 5）
\tilde\theta_c^{(k)} = \mathrm{median}\big(\alpha_c^{(k)}|_{V_k^c}\big) + 2\,\sigma\big(\alpha_c^{(k)}|_{V_k^c}\big)

% 几何兜底（式 6）：仅深度轴
\theta_d^{(k)} = \begin{cases}\tilde\theta_d^{(k)} & \tilde\theta_d^{(k)}\le 90^\circ\\[2pt] \theta_{\text{cap}}=80^\circ & \text{otherwise}\end{cases},
\qquad \theta_n^{(k)} = \tilde\theta_n^{(k)}

% 保留判定
\text{keep}(\mathbf{p}) \iff \alpha_d(\mathbf{p}) \le \theta_d^{(k)} \;\wedge\; \alpha_n(\mathbf{p}) \le \theta_n^{(k)}
```

---

## 实验结论

### 跨组合主结果（表 1，**一套固定配置**用于全部 6 个骨干×数据集组合）

| 骨干 | 数据集 | 指标 | 基线 | +SelfFence | Δ | 逐场景胜 |
|---|---|---|---|---|---|---|
| PGSR | DTU | CD (mm) ↓ | 0.520 | **0.489** | **−5.9%** | **15/15** |
| 2DGS | DTU | CD (mm) ↓ | 0.768 | **0.726** | **−5.5%** | **15/15** |
| RaDe-GS | DTU | CD (mm) ↓ | 0.505 | **0.481** | **−4.6%** | 13/15 |
| PGSR | T&T | F-score ↑ | 0.506 | **0.518** | **+2.2%** | 5/6 |
| 2DGS | T&T | F-score ↑ | 0.326 | **0.371** | **+13.8%** | 5/6 |
| RaDe-GS | T&T | F-score ↑ | 0.514 | **0.526** | **+2.3%** | **6/6** |

- **6 个组合的均值全部改善**；**63 个骨干-场景案例中赢 59 个（93.7%）**
- 提取对已训练模型是**确定性**的 → 显著性检验**跨场景**做：配对检验显示这种一致性 **$p < 10^{-9}$**

### 与已发表方法对比（DTU，标准 no-ICP 协议）

| 方法 | 类型 | DTU 平均 CD (mm) ↓ |
|---|---|---|
| VolSDF | 隐式 | 0.86 |
| NeuS | 隐式 | 0.84 |
| Neuralangelo | 隐式 | 0.61 |
| 3DGS | 显式 | 1.96 |
| SuGaR | 显式 | 1.33 |
| GOF | 显式 | 0.74 |
| MILo | 显式 | 0.68 |
| QGS | 显式 | 0.54 |
| GS-2M | 显式 | 0.53 |
| PGSR（本文复现） | 显式 | 0.520 |
| **PGSR + SelfFence** | 显式 | **0.489** |

**PGSR + SelfFence 的均值低于表中所有已发表方法**，且在 **15 个扫描中 12 个最佳、余下 3 个次佳**。（复现的 PGSR no-ICP 均值 0.520 与其官方报告 0.52 一致。）

### Tanks and Temples

- **RaDe-GS + SelfFence = 0.526**，为对比表中**最高均值**（超过 CoMe 0.521、Neuralangelo 0.50）
- **2DGS 收益最大（+13.8%）**，逐场景最高 **+24.3%**
- **PGSR 最大单场景增益**：Truck **+9.1%**
- **两处回退**：PGSR Courthouse **−3.7%**，2DGS Meetingroom **−12.9%**

### 消融结论

- **各轴贡献**：两个轴都有正贡献
- **栅栏 vs 裁剪 vs 兜底**：三者都需要 —— 纯数据栅栏在 T&T 两个骨干上**退化为近似 no-op**，这正是需要几何兜底的原因
- **固定阈值 vs 全局阈值**：在某个组合上调优的固定/全局阈值**至少让另一个组合回退**
- **软加权不如硬过滤**

---

## 局限性

1. **需要渲染逐像素深度 + 法向** → 只能用于**TSDF 型 GS 管线**；不适用于直接生成显式网格的方法
2. **不改变 TSDF 融合与 Marching Cubes 本身** → 只清理输入观测，**不修复融合阶段的其它问题**（如 TSDF 截断阈值、体素分辨率）
3. **T&T 上深度轴几乎完全靠兜底**（82%–85% 视角）→ **T&T 的自校准实质上主要来自法向轴**，深度轴的自适应价值被压缩
4. **4 处回退未完全解释**（论文在 §4.5 分析但未完全消除）
5. **精度 vs 召回的权衡**：过滤必然**丢弃信息** → 对**稀疏视角**或**极端掠射**的场景可能丢失有效观测（论文在 §4.5 专门讨论"增益从哪来"与"precision vs recall"）
6. **没有理论保证** —— 中位数 + 2σ 是启发式；论文自己指出角度分布**偏斜且远离正态** → 2σ 的"标准差"含义并不严格
7. **额外开销**：需要对每张深度图做中心差分求法向 + 逐图统计（论文 §4.5 有开销分析，但**未给出绝对时间数字**于摘要）
8. **只在 DTU / T&T 上验证** —— 室内扫描与室外场景，未覆盖弱纹理、强反射等困难条件
9. **不保证水密性或拓扑正确性** —— 过滤只影响观测，TSDF→MC 仍可能产生非流形

---

## 实现建议

- **实现难度**：**低**（对几何处理工程师而言）。**这是本轮最值得立刻上手的一篇** —— 约 100 行 Python，纯后处理，无需训练、无需改模型
- **适用场景**：
  - ✅ **任何"渲染深度 → TSDF → Marching Cubes"管线的最后一公里**
  - ✅ **已有 GS 模型，想提精度但不愿重训**（这正是论文的定位）
  - ✅ **多视角重建的观测筛选**（不止 GS，任何渲染深度的 MVS 管线都适用）
- **可落地切入点**：
  1. **🔹 直接在现有 TSDF 提取代码里加这一个过滤器** —— 收益立竿见影（DTU −5~6% CD）
  2. **🔹 把"逐图自校准 + 几何兜底"的思路推广**到你自己的逐像素可靠性判据上（如置信度、方差、多视几何一致性）
  3. **更激进**：把"是否保留该像素"扩展为**TSDF 融合的权重**（当前是硬过滤 → 可试置信度加权）
- **数值稳定性提示**：
  - **绝对值很重要**：$\arccos(|\cdot|)$ 消除了深度导出法向的**符号歧义**（中心差分的叉积方向依赖顶点绕向，不保证一致）→ 漏掉绝对值会让角度在 0° 和 180° 之间乱跳
  - **中心差分必须排除边界像素**：否则 $\Delta_u\mathbf{P}$ 或 $\Delta_v\mathbf{P}$ 在边界处为零向量 → $\mathbf{w}=\mathbf{0}$ → **除零产生 NaN** → NaN 传播到角度统计 → 中位数/σ 全被污染 → 整幅图的栅栏失效。**这是最优先要处理的边界情况**
  - **深度有效性掩码**：$V_k^d = \{D_k(\mathbf{p})>0\}$；渲染深度常有 **0 或 inf**（未命中高斯）→ 必须先掩掉，否则 $\mathbf{P}=\mathbf{0}$ → 同样的 NaN 问题
  - **中位数 + 2σ 的数值稳定性**：σ 用**总体标准差**（与论文一致）；若某图有效像素极少，σ 估计噪声大 → 建议加**最小有效像素数**，不足则回退到 80° 兜底
  - **兜底逻辑的顺序**：先算 $\tilde\theta_d$，**再判断是否 > 90°**；不能用 "> 80° 就用 80°" 这种写法（那会让栅栏永远等于 80°，退化成固定阈值）
  - **80° 的来源不是任意的**：$80°$ 时放大 5.76×、$85°$ 时 11.47× → 论文选在放大倍数还"可接受"的位置。换几何（如用正交深度图）时这个阈值需重新推导
  - **两轴串联的顺序**：深度轴用**全部有效深度像素**统计，法向轴用**通过深度测试的像素**统计 → 若把顺序反过来，栅栏的计算基数改变，结果不可复现
  - **Marching Cubes 前**过滤 → 过滤掉的像素在 TSDF 融合中**完全不贡献**（而非降权）→ 会造成**空洞**；TSDF 的截断距离需足够大以跨越被删区域
- **开源参考**：
  - **代码** — https://github.com/Ricky-S/SelfFence
  - **TSDF 融合** — Curless & Levoy (1996)；Open3D `ScalableTSDFVolume` / `TensorVoxel`；Voxblox；nvSDF
  - **Marching Cubes** — Lorensen & Cline (1987)；`skimage.measure.marching_cubes`；VTK
  - **COLMAP 入射角先验** — COLMAP 稠密 MVS 的视角选择
  - **基座** — PGSR (Chen et al., 2025)、2DGS (Huang et al., 2024)、RaDe-GS (Zhang et al., 2026)
  - **评测** — DTU / Tanks and Temples 官方评测脚本（no-ICP 协议）；CD 与 F-score
  - **MVS 可靠性线索** — PatchMatch 的角度加权、MVSNet 的置信度

---

## 相关工作

- [[2026-12-28-DAILY-SUMMARY]] — 2026-12-28 几何处理论文速览
- [[2026-12-23-Watertightization-Defective-Mesh-Single-Cross-Consistency]] — 缺陷网格水密化
- [[2026-12-23-TorchCAD-Differentiable-Implicit-Geometry-Kernel]] — 可微隐式几何核
- [[2026-12-28-TopoFT-拓扑感知在线后训练-网格生成]] — 同日：拓扑感知网格生成后训练
- [[2026-12-27-Beyond-the-Final-Surface-CAD-Construction-Element-Recovery]] — 从点云恢复构造元素
