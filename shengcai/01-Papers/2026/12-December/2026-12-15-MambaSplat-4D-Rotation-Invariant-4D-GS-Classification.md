---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, 渲染, 高斯泼溅, 等变网络, 旋转不变性, Mamba, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.22444
---

# MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences |
| **作者** | Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars (Leiden University / TU Delft) |
| **发表** | arXiv 2026-12-14（cs.CV）· **Accepted at ACCV 2026** |
| **链接** | [原文](https://arxiv.org/abs/2612.22444) |
| **DOI** | [10.48550/arXiv.2612.22444](https://doi.org/10.48550/arXiv.2612.22444) |
| **代码** | [github.com/lumiad-bv/MambaSplat-4D](https://github.com/lumiad-bv/MambaSplat-4D) |
| **篇幅** | 17 页 |

---

## 核心贡献

> 直接在**完整的 14 参数前馈 3DGS 表示**（位置、四元数、尺度、不透明度、DC 颜色）上做旋转不变的时序分类：① **Gaussian Lifting** 把所有系数映射到等变特征空间，用 **Vector Neuron (VN) transformer** 建模高斯间关系；② **VN-In bridge** 在时空边界处做学习到的等变标架投影，把特征转为**旋转不变标量**；③ **Mamba** 状态空间模型在线性时间内编码时序动态。

1. **等变 → 不变的分层结构**：VN transformer 保证等变（保留旋转信息），VN-In bridge 一次性转成不变标量。
2. **VN-In 桥恢复 \(\mathrm{SO}(3)\) 不变量**：当池化特征满秩时，最多可恢复 **\(3C-3\)** 个独立 \(\mathrm{SO}(3)\) 不变量。
3. **构造性旋转不变**：投影对任何学习到的标架都成立 → 预测在**任意（逐帧）\(\mathrm{SO}(3)\) 旋转**下不变（by construction）。
4. **Mamba 线性时间时序建模**，避免 Transformer 的 \(O(L^2)\) 代价。
5. 发布 **AeroSplat-4D** 合成数据集（时序 4DGS 序列 + 航拍物体类别）。

---

## 技术方案

### 核心思想

3DGS 已成为实时渲染的主力表示，但「把 3DGS 序列当作可分析的场景表示」这条线尚未充分展开。要直接吃 3DGS 表示做下游任务（分类、检测、检索），有三个障碍：

1. 现有方法多用点云 → 丢掉了 3DGS 的完整信息（尺度、旋转、不透明度、颜色）；
2. 缺乏**保证的旋转不变性**；
3. 无法处理**时序序列**。

MambaSplat-4D 的三段式结构正对应这三点。

| 阶段 | 作用 | 关键机制 |
|------|------|-----------|
| **Gaussian Lifting** | 14 参数 → 等变特征 | VN transformer 捕捉高斯间关系 |
| **VN-In bridge** | 等变特征 → 不变标量 | 学习到的等变标架投影（空间-时间边界） |
| **Mamba SSM** | 时序建模 | 线性时间状态空间 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **14 参数完整表示** | position(3) + quaternion(4) + scale(3) + opacity(1) + DC color(3) = 14 |
| **Vector Neuron (VN)** | 保留 \(\mathrm{SO}(3)\) 等变性的线性层替代（对标量特征做轴向变换） |
| **VN-In bridge** | 把等变特征投影到旋转不变标量；权重远少于 VNStdFeature 基线（**75×** 更少） |
| **\(3C-3\) 不变量** | C 维输入的等变向量空间最多有 \(3C-3\) 个独立不变量（因 3 维轴向变换冗余） |
| **Mamba SSM** | 线性时间 \(O(L)\) 时序编码 |
| **AeroSplat-4D** | 合成数据集：时序 4DGS + 航拍物体类别，含生成管线 |

---

## 公式

### 等变特征的旋转行为

高斯的协方差由四元数 \(\mathbf{q}\) 与尺度 \(\mathbf{s}\) 构成：

```math
\boldsymbol{\Sigma} = \mathbf{R}(\mathbf{q})\,
  \mathrm{diag}(\mathbf{s}^2)\,
  \mathbf{R}(\mathbf{q})^{\!\top}
```

旋转 \(\mathbf{U}\in\mathrm{SO}(3)\) 作用在高斯参数上：

```math
\boldsymbol{\mu}' = \mathbf{U}\boldsymbol{\mu},
\qquad
\mathbf{q}' = (\mathbf{U}\,\mathbf{q}_r,\, \mathbf{q}_s),
\qquad
\mathbf{s}' = \mathbf{s},
\qquad
\boldsymbol{\alpha}' = \boldsymbol{\alpha},
\qquad
\mathbf{c}' = \mathbf{c}
```

**VN-In bridge**：学习一个标架映射 \(\mathbf{W}\in\mathbb{R}^{3\times C}\)，把等变特征投影到标量：

```math
\pi(\mathbf{f}) = \mathbf{W}^{\!\top}\mathbf{f}
\quad\text{with}\quad
\mathbf{W} \leftarrow \mathbf{U}\mathbf{W}
```

对任意 \(\mathbf{U}\)，投影结果满足：

```math
\pi(\mathbf{U}\mathbf{f}) = (\mathbf{U}\mathbf{W})^{\!\top}(\mathbf{U}\mathbf{f})
  = \mathbf{W}^{\!\top}\mathbf{f} = \pi(\mathbf{f})
```

**构造性不变性**：由于标架由学到的 \(\mathbf{W}\) 给出，预测在任意（逐帧）\(\mathrm{SO}(3)\) 旋转下严格不变。

### 满秩时的 \(\mathrm{SO}(3)\) 不变量数量

对 \(C\) 维等变向量，轴向表示的冗余度为 3：

```math
\#\text{invariants} = 3C - 3
\qquad (\text{full-rank pooled feature})
```

### 时序聚合（Mamba）

```math
\mathbf{h}_t = \mathrm{SSM}\big(\mathbf{h}_{t-1},\, \pi(\mathbf{f}_t)\big),
\qquad
\hat{y} = \mathrm{Head}\big(\mathbf{h}_T\big)
```

SSM 的线性复杂度使序列长度 \(L\) 的代价为 \(O(L)\)：

```math
\mathbf{h}_t = \mathbf{A}\mathbf{h}_{t-1} + \mathbf{B}\pi(\mathbf{f}_t)
```

---

## 代码片段

```python
# 概念实现：VN-In bridge（等变 -> 旋转不变标量）
import torch, torch.nn as nn

class VNInBridge(nn.Module):
    """
    学习一个标架 W (3 x C)；对任意 U in SO(3)，
    W <- U W 时投影 pi(f) = W^T f 保持不变。
    """
    def __init__(self, C):
        super().__init__()
        self.W = nn.Parameter(torch.randn(3, C) / C**0.5)

    def forward(self, f):                    # f: (B, T, C)
        return torch.einsum('btc,cd->btd', f, self.W)

    def rotate(self, U):                    # U: (B,3,3) in SO(3)
        """数据增强：同时旋转标架与特征，保持不变性"""
        W = torch.einsum('bij,jc->bic', U, self.W)     # (B,3,C)
        return torch.einsum('btc,bcd->btd', f_rot, W)


def rotate_gaussian(mu, quat, R):
    """对高斯参数施加旋转 U (3x3)"""
    q_r, q_s = quat[..., :3], quat[..., 3:]
    q_r_rot = torch.einsum('ij,bj->bi', R, q_r)
    return torch.einsum('ij,bj->bi', R, mu), torch.cat([q_r_rot, q_s], -1)
```

---

## 实验结论

- **数据集**：静态 3DGS 基准 + 时序 4D 基准 + **AeroSplat-4D**（新发布的合成时序 4DGS 数据集）。
- **基线**：点云方法（缺乏完整 3DGS 信息）、非旋转不变方法、**VNStdFeature**（标准特征 bridge 基线）。
- **结果**：
  - 静态 3DGS 基准上，VN-In 在约 **27k bridge 预算**下与 VNStdFeature **持平（level）**；
  - **时序 4D 基准上达到 VNStdFeature 的精度，但 bridge 参数少 75×**；
  - 旋转不变性为**构造性保证**（任意逐帧 \(\mathrm{SO}(3)\) 旋转下预测不变）；
  - Mamba 带来**线性时间**时序编码。

---

## 局限性

- 任务定位是**分类**，不是渲染/重建——属于"用渲染表示做下游感知"方向，本身不改进渲染质量。
- 依赖**前馈 3DGS**（feed-forward / instant-NGP 类）产生的表示；优化式 3DGS 训练的 3DGS 无时间序。
- 等变网络的**计算与内存开销**高于普通 transformer（VN 层需处理轴向分量）。
- \(3C-3\) 不变量的**满秩假设**在实际数据上未必总满足。
- AeroSplat-4D 是**合成数据**，与真实动态场景有域差距。

---

## 相关工作

- [[3D Gaussian Splatting]]
- [[前馈高斯重建]]
- [[等变神经网络]]
- [[Vector Neuron]]
- [[Mamba]]

---

## 实现建议

- **实现难度**：**中高**（VN transformer + 等变桥接 + Mamba 的组合，实现细节多；但开源代码已提供）
- **预期性能**：静态持平、时序 75× 参数效率优势；时序线性复杂度
- **适用场景**：**3DGS 表示的语义理解**——场景检索、动态场景分类、4D 内容标注；作为"渲染表示可分析性"的基线设施
- **落地建议**：若我方已有 3DGS 资产库，MambaSplat-4D 可直接用作**资产检索/聚类**工具；AeroSplat-4D 可作为自建 4D 数据集的参考生成管线
- **优先级**：中（偏下游感知，非渲染核心）

---

## 🥩 评述

这篇的真正价值在于**方法论**：它证明了"前馈 3DGS 的完整 14 参数表示"是可以直接喂进学习模型并获得**构造性旋转不变性**的。对我方更实际的启示是——如果未来要做"渲染资产的可检索/可分类"，这提供了无需重新设计的即插即用方案。另外 VN-In bridge 用 **75× 更少参数**达到基线精度，说明等变 → 不变的转换本身可以非常轻量。

**已记录。**
