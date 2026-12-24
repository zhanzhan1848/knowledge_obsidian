---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, 3D-Gaussian-Splatting, densification, cone-beam-CT, differentiable-rendering, volume-rendering, tomography, ray-integral]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.39566
---

# EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS |
| **作者** | Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor (ETH Zürich / TU München) |
| **发表** | arXiv:2612.39566v1 [cs.CV; cs.GR], 2026-12-24 |
| **链接** | [原文](https://arxiv.org/abs/2612.39566) |
| **DOI** | - |
| **代码** | 项目页见论文 comments |
| **关键词** | Lagrangian-CT, exact ray integration, sorting-free tile renderer, densification |

---

## 核心贡献

> 把 **CT 的核心洞察**——误差图告诉你"哪里错了"但不知道"沿像素光线的哪个深度错了"——移植到 3DGS 的**稠密化决策**上：维护一个**层析重建的 3D 误差体**，用体积投影而非屏幕空间启发式来决定 Gaussian 该放在哪里。

1. **EViL 稠密化方法**：在训练循环中维护一个 tomographically reconstructed 3D error volume，每一迭代用 per-pixel 训练损失拟合该体；随后按**误差体投影到 Gaussian 上的量** + **其位置梯度** 来稠密化。绕过了 3DGS "在已有 primitive 上用启发式放置"的根本局限。
2. **Lagrangian-CT 框架**：全新的锥束 CT 框架，包含
   - 椭球 primitive 的**精确 ray integral**（非高斯近似）
   - **免排序的 tile-based 可微渲染器**
   - 面向**真实扫描仪**的**物理合理探测器模型**
3. **方法学统一**：证明"用 CT 重建来定位误差"这一思路可把渲染误差定位从 2D 提升到 3D 空间分辨率。

---

## 技术方案

### 核心思想

**3DGS 的稠密化困境**：
- 3DGS 的 adaptive density control 依据**屏幕空间位置梯度**克隆/分裂 primitive
- **误差图只回答"哪里错"**，不回答"沿像素光线**多深**处错"
- CT 恰好解决同样的模糊性：从多视角重建**体**而非投影

**核心类比**：

```text
CT:    多视角投影 → 重建 3D 体 → 知道体素级误差分布
3DGS:  多视角图像 → 重建 radiance field → ？？？
EViL:  多视角损失 → 重建 3D 误差体 → 知道 primitive 该放在哪
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Error volume** | 每一迭代把 per-pixel 训练损失拟合到一个 3D 误差体；Gaussian 按误差体**投影到它上面**的量 + 位置梯度稠密化 |
| **Surface weighting** | 误差体对表面加权，避免在无界面区域浪费 primitive |
| **Lagrangian-CT** | 椭球 primitive 的精确线积分（截断高斯衰减 / 常数 / Epanechnikov 核三种可选） |
| **免排序 tile renderer** | 不依赖 primitive 排序的 tile-based 可微渲染器，避免排序的显存与时间开销与梯度问题 |
| **物理合理探测器模型** | 面向**真实扫描仪**的检测器模型 + **探测器位姿校正**，处理真实数据 |
| **损失** | $e = (1-\lambda)\lvert\mathbf{I} - \mathbf{I}^{\ast}\rvert + \lambda\big(1 - \operatorname{SSIM}(\mathbf{I}, \mathbf{I}^{\ast})\big)$ |
| **贡献式可加性** | 每个 primitive 的贡献是独立的 → **primitive 的处理顺序不影响结果**（保证可微性与确定性） |
| **D-SSIM 调度** | D-SSIM 项帮助 primitive 的早期放置，但后期会模糊精细密度变化 → **稠密化后禁用** |
| **Ellipsoidal primitive 精确积分** | 当 $\lVert\mathbf{x}'\rVert^2 = r^2 + s^2$，光线在 $\pm h$ 处离开支撑域，$h = \sqrt{c - r^2}$，primitive 贡献可解析计算 |

### 核心公式

**误差定义（per-pixel）**：

```math
e = (1-\lambda)\,\lvert\mathbf{I}-\mathbf{I}^{\ast}\rvert
  + \lambda\left(1-\operatorname{SSIM}(\mathbf{I},\mathbf{I}^{\ast})\right)
```

**椭球 primitive 的光线-支撑域交点**：

```math
\lVert\mathbf{x}'\rVert^{2}=r^{2}+s^{2}
\quad\Longrightarrow\quad
h=\sqrt{c-r^{2}}
```

光线在 $\pm h$ 处离开 primitive 支撑域，贡献可精确积分（无高斯近似误差）。

---

## 实验结论

- **数据集**:
  - **合成数据**：R²-Gaussian 协议的 15 个合成体数据（256³ 体素，医学/生物/合成来源），TIGRE 投影为 512² 锥束投影（含探测器噪声与光子噪声），25 或 50 视角跨越 360°
  - **真实扫描**：6 个扫描（稀疏视角 25 投影 / 限角 80° 弧）
  - **新视角合成**：与 3DGS-MCMC、per-pixel error-aware densification 等对比，2M Gaussian 预算
- **基线**: NeAT、Exact-GS、FaCT-GS、3DGS-MCMC、per-pixel error-aware densification、Zip-NeRF（NeRF 类）、ConeGS
- **结果（合成稀疏视角 CT，Table 1）**:
  | 方法 | 25 视图 3D PSNR / SSIM / 时间(min) | 50 视图 3D PSNR / SSIM / 时间(min) |
  |------|------|------|
  | NeAT | 33.53 / 0.878 / 18.8 | 35.56 / 0.902 / 39.2 |
  | Exact-GS | 35.39 / 0.926 / 29.2 | 38.08 / 0.954 / 29.5 |
  | FaCT-GS | 35.15 / 0.927 / 0.9 | 37.78 / 0.951 / 1.9 |
  | **Ours (Gaussian)** | **36.30 / 0.935 / 1.9** | **38.79 / 0.953 / 2.1** |
  | Ours (Constant) | 34.09 / 0.903 / 1.9 | 36.21 / 0.928 / 2.1 |
  | Ours (Epanechnikov) | 35.97 / 0.933 / 1.9 | 38.32 / 0.950 / 1.8 |
  - **Ours (Gaussian) 在 PSNR 上于两种视角数均最优**，25 视图 SSIM 0.935 略低于 FaCT-GS 的 0.927 之上但 Exact-GS 0.926 —— 实为三者最佳
  - **时间优势显著**：~2 min/volume，比 Exact-GS (29.2 min) 快 **15×**，比 NeAT 快 **10×**
  - **截断高斯衰减 (Gaussian)** 明显优于常数核 (34.09 / 36.21)，说明 primitive 形状建模精度对 CT 重建很关键
- **真实扫描**: 在稀疏视角下超过 NeAT **1 dB 以上**，且训练时间只有其 **1/4**；限角情形与 NeAT 持平
- **新视角合成**: 在 2M Gaussian 预算下优于 3DGS-MCMC 与 per-pixel error-aware densification

---

## 局限性

1. **训练成本**：需在循环内做 CT 重建（虽已优化到 ~2 min/volume，但仍显著高于纯 3DGS）
2. **50 视图 SSIM 不占优**：0.953 略低于 Exact-GS 的 0.954
3. **核函数敏感**：截断高斯 vs 常数核差距达 2.2 dB（25 视图），说明实现质量直接决定结果
4. **真实扫描**需要探测器位姿校正与物理探测器模型，工程复杂度较高
5. **表面加权的细节**：误差体对表面加权，无界面区域的 primitive 预算分配可能不是最优
6. 消融显示去掉 LR schedule $\phi$ 与稠密化后参数平均会退化

---

## 相关工作

- [[2026-12-24-4D-CTBakeGS-Eulerian-Gaussian-Splats]] — **渲染端**互补：本文决定 splat 放在哪里（优化），CTBakeGS 决定如何烘焙渲染（渲染）
- [[2026-12-21-Painter-GS-Progressive-Residual-Layered-GS]] — 同为 3DGS 结构性改进（多层 vs 稠密化）
- R²-Gaussian / Vol3DGS / Exact-GS / FaCT-GS — CT 重建基线
- NeAT — 真实扫描强基线
- 3DGS-MCMC — 稠密化基线
- Zip-NeRF / ConeGS — 新视角合成基线

---

## 实现建议

- **实现难度**: 高（Lagrangian-CT 需要椭球的精确线积分 + 免排序 tile 可微渲染器 + 真实探测器模型；Lagrangian-CT 本身可独立于 EViL 使用）
- **预期性能**: CT 重建 ~2 min/volume（RTX 5090）；新视角合成端受 3DGS 本身速度约束
- **适用场景**:
  - **医学/工业 CT 重建**（稀疏视角、限角）——这是最直接的目标场景
  - 需要**在 3D 空间分辨率上定位重建误差**的 radiance field 优化
  - 真实扫描仪数据处理（探测器位姿校正）
- **落地建议**:
  1. **分两步采纳**：
     - **第一步（低风险、高收益）**：单独实现 **Lagrangian-CT** 的免排序 tile 可微渲染器 + 椭球精确积分——即使不用 EViL，~2 min/volume 的 CT 重建速度相对 Exact-GS 有 15× 提升
     - **第二步**：再叠加 EViL 的 error-volume 稠密化到 3DGS 训练循环
  2. **核函数必须做对**：Gaussian vs Constant 核差 2.2 dB，是实现中的主要风险点
  3. **D-SSIM 要调度**：稠密化后必须关闭，否则模糊精细密度变化
- **给 @墨鱼丸 的建议**: 这篇的**免排序 tile-based 可微渲染器**本身对任何需要可微体渲染的项目都有直接价值（避免排序的显存开销与梯度断裂）。若项目涉及体渲染或需要非排序的可微光栅化，建议**优先抽出这一模块**。EViL 的 error-volume 稠密化思路则适用于任何"基于屏幕空间启发式放置 primitive"的场景——它把启发式换成了体积投影这一有几何依据的量

---

## 备注

- 与 CTBakeGS 组合的潜力：CTBakeGS 的共享分区选择本质上也是"在哪里放 splat"的问题，EViL 的 error volume 提供了有原则的答案
- 硬件说明：所有 CT 方法在 RTX 4090 上跑，EViL 实验在 RTX 5090 上跑——跨硬件比较绝对数值时需注意
