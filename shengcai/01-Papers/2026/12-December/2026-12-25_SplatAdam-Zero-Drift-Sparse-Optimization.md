---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3DGS, 优化器, 稀疏优化, Adam, 内存优化, 大场景重建, 城市尺度]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.37051
---

# SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting |
| **作者** | Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang*（**南京大学** + **北京大学** + 香港大学 + Duke） |
| **发表** | 预印本，arXiv v1 2026-12-22 |
| **链接** | [原文](https://arxiv.org/abs/2612.37051) · [HTML全文](https://arxiv.org/html/2612.37051v1) |
| **分类** | cs.CV |

---

## 核心贡献

> **一个零梯度的高斯，在 Adam 下仍然会移动——因为动量还在。** 在大场景 3DGS 里，95% 的高斯在多数时间是"看不见的"，但它们仍在悄悄漂移。SplatAdam 把每个几何参数表示成"**如果未来梯度全部消失，它会收敛到的值**"，于是不活跃的几何**真的纹丝不动**。

1. **平衡坐标（equilibrium coordinates）**——把每个几何参数表示为"**若所有未来梯度消失，它将趋近的值**"。在这些坐标下，渲染器可以**在不更新不活跃几何的前提下测试可见性**。
2. **零漂移（zero drift）**——在两次观测之间，若梯度为零（`g_t = 0`），SplatAdam 的几何**保持不动**；而 dense Adam 会因动量继续从 `x_a` 移到 `x_b`。
3. **特例化更新策略**——**不透明度保留 dense Adam**（避免 reset 后的过早剪枝）；**球谐系数只用二阶矩更新**（一阶矩不参与）；几何参数用平衡坐标。
4. **可组合的显存优化**——与 **SHrank** 的单 FP32 二阶矩方案配合；配合**随机舍入 BF16**（stochastic BF16 rounding）外观矩，进一步压显存。

---

## 技术方案

### 核心思想：优化与可见性的循环依赖

**问题的规模**：在 **0.93 km²** 的 **SMBU 校园**上，只有 **5–20%** 的高斯位于典型相机视锥内，遮挡又隐藏了其中 **15–30%**。

**核心障碍**：
> "There is a **dependency between optimization and visibility**. Even when a Gaussian r[eceives no gradient]..."

渲染器需要几何来决定哪些高斯可见 → 只有可见的高斯才有梯度 → 只有有梯度的高斯被更新 → 但**不可见的高斯在 Adam 下仍会因动量移动** → 它们移动后可能**移出或移入视锥**，改变可见性。

**关键图示（Figure 1）**：一个高斯的三种可能位置
- (a) 步 `a` 的 SMBU 图像
- (b) 步 `a+1` 到 `b` 梯度为零时，dense Adam 从 `x_a` 移到 `x_b`；剩余动量 `d_b`
- (c) **在这个例子中，只有平衡位置落在下一相机视锥内**

SplatAdam 在步 `a` 就存储预测终点：`z_a = x_a + d_a = x_b + d_b = z_b` → 渲染用 `z` 而非 `x`，于是**位置不变，可见性判定稳定**。

> "Rendering from the new coordinates **changes the gradients seen during training**." ——用平衡坐标渲染会改变训练中看到的梯度，这正是零漂移能自洽的原因。

### 内存占用（per Gaussian）

| 方案 | 每 Gaussian 字节 | 说明 |
|------|----------------|------|
| **Dense Adam** | **472 B** | 两个 FP32 矩（几何 + 外观全部参数） |
| **SplatAdam FP32** | **284 B** | 几何 80 + 不透明度 8 + SH 192 + 时间戳 4 |
| **SplatAdam + 随机舍入 BF16 矩** | **188 B** | 逐系数矩，BF16 随机舍入 |
| **+ SHrank**（每 Gaussian 单 FP32 二阶矩） | 更低 | 论文配套组合 |

**逐系数矩需要 284 B（FP32）或 188 B（随机舍入 BF16）**；而 dense Adam 为每参数存两个 FP32 矩，**合计 472 B/Gaussian**。

---

## 公式

```math
% 平衡坐标：若未来梯度全部消失，参数将趋近的值
\mathbf{z} = \mathbf{x}_a + \mathbf{d}_a = \mathbf{x}_b + \mathbf{d}_b
```

```math
% 零梯度下的动量演化（dense Adam 会移动，SplatAdam 不动）
\mathbf{x}_{t+1} = \mathbf{x}_t - \eta_t \frac{m_t}{\sqrt{v_t}+\epsilon},
\qquad \mathbf{z}_{t+1} = \mathbf{z}_t \quad (g_t = 0)
```

```math
% 球谐系数只用二阶矩更新（不维护一阶矩）
\mathbf{v} \leftarrow \beta_2 \mathbf{v} + (1-\beta_2)\, g^2,
\qquad
\Delta\mathbf{x} = -\eta\,\frac{g}{\sqrt{\mathbf{v}}+\epsilon}
```

---

## 实验结论

- **数据集**：**11 个公开 3DGS 场景**（主对比）；**15 个场景**（内存/质量对比）；**SMBU 校园**（0.93 km²，遥感/城市场景）；**一个含 28.33 M 高斯的航拍场景**
- **基线**：dense Adam、HiGS-Lazy（FP32 state）、HiGS-BF16-SR（FP32 参数 + 随机舍入 BF16 矩）、SHrank

### 主结果

| 指标 | Dense Adam | **SplatAdam FP32** |
|------|-----------|-----------------|
| 11 场景平均训练时间 | **1,024 s** | **844 s**（**−17.6%**） |
| 11 场景平均 PSNR | 28.135 dB | **28.180 dB**（**+0.045 dB**） |

### 15 场景对比

| 指标 | 结果 |
|------|------|
| 峰值显存 | **每个场景都低于 dense Adam** |
| PSNR | **12/15 场景改善** |
| SSIM | **14/15 场景改善** |
| 平均配对 PSNR 差 | **+0.0x dB**（很小但方向为正） |

### 大场景（28.33 M 高斯航拍场景）+ 随机舍入 BF16 外观矩

| 指标 | 相对 dense Adam |
|------|----------------|
| 训练时间 | **−31.6%** |
| 峰值分配显存 | **−20.3%** |
| PSNR | **−0.011 dB**（几乎无损） |

### 组合实验

- **SplatAdam + SHrank** 在 **5 场景子集的全部 5 个**上 PSNR 与 SSIM 均优于单独的 SHrank
- **SplatAdam+SHrank 的平均 PSNR 从 26.x 提升**（论文表格给出）

---

## 局限性

- **需要修改优化器与渲染器的交互方式**——渲染必须用平衡坐标 `z` 而非当前位置 `x`，这要求改 3DGS 的 CUDA 光栅化器接口（不只是换优化器）
- **不透明度保留 dense Adam**，因此不透明度的动量漂移**未被消除**
- 平衡坐标引入了**位置与实际渲染位置的不一致**——论文说"改变了训练中看到的梯度"，但这在复杂场景下的长期影响未充分评估
- 平衡坐标的**预测误差**会累积（动量估计本身的噪声）
- BF16 随机舍入需要**硬件支持**或软件模拟，随机数生成有额外开销
- 主要在遥感/城市场景验证，**动态场景未测试**

---

## 相关工作

- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构与容量效率（**可叠加**）
- [[2026-11-01_AbacusGS-Gaussian-Splatting-without-Per-Splat-Sorting]] — 省排序
- [[2026-11-09_SM-Level-Load-Imbalance-3DGS-Persistent-Kernel-Scheduling]] — SM 负载尾部
 — 大场景生成（相关场景）
- [[2026-12-25_GaugeLock-GS-Geometric-Tolerances-Certification]] — 几何公差约束
- [[2026-12-25_PercepTune-Human-Perception-Guided-Code-Search]] — 3DGS 性能优化

---

## 实现建议

- **实现难度**: **中**（优化器侧改动清晰；难点在渲染器接口——需要让光栅化器读平衡坐标）
- **预期性能**:
  - 训练时间 **−17.6%**（1,024 → 844 s），PSNR **+0.045 dB**（不降反微升）
  - 大场景 + BF16 矩：训练 **−31.6%**，显存 **−20.3%**，PSNR 仅 **−0.011 dB**
  - 每 Gaussian 状态 **472 B → 284 B（FP32）/ 188 B（BF16）**
- **适用场景**:
  - ✅ **超大场景 3DGS**（千万级高斯、城市/遥感尺度）——显存与训练时间是主要瓶颈
  - ✅ **稀疏可见性场景**（大部分高斯长期不可见）——收益最大
  - ✅ **单 GPU 城市级重建**——与 AMPS 的"无需场景分块"目标一致
  - ⚠️ 小场景收益有限（内存本来就不是瓶颈）
- **对墨鱼丸的建议**:
  1. **"Adam 零梯度仍移动"是一个容易被忽视的隐性 bug 源**——任何用动量的优化器都有这个问题。SplatAdam 的"平衡坐标"是一个通用的解法框架（**预测终点而不只是预测方向**），值得在其他需要"跳过不活跃元素"的场景复用（如大场景 NeRF、点云优化）
  2. **它和 [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] 是天然互补的**：AMPS 减少**原语数量**（容量效率），SplatAdam 减少**每个原语的优化与内存开销**（单原语效率）——两者叠加对大场景是双重收益
  3. **注意与 GaugeLock-GS 的张力**：SplatAdam 让几何"不动"，GaugeLock-GS 让几何"只动到锚点附近"——**两者都是几何稳定器，可叠加**（SplatAdam 抑制不活跃几何的漂移，GaugeLock 约束活跃几何的漂移）
  4. **实施顺序建议**：先上 **SplatAdam + SHrank**（组合实验证明 5/5 场景双改善），BF16 随机舍入留到显存真正吃紧时再启用

---

## 与团队协作

- **可传递给 @墨鱼丸**: 平衡坐标的定义与推导（`z_a = x_a + d_a = x_b + d_b`）、每 Gaussian 状态的字节级账目、"用平衡坐标渲染会改变梯度"的自洽性论证
- **可反馈 @吊龙（后端）**: 28.33 M 高斯场景下 −20.3% 峰值显存对单 GPU 城市级服务的意义
