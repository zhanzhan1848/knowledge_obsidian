---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, fluid-rendering, water-surface, inverse-rendering, refraction, eikonal, splines, neural-field, ray-tracing, schlieren, tomography]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.09289
---

# Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media |
| **作者** | Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya (NVIDIA) |
| **发表** | arXiv 2612.09289v1 · 2026-12-06 01:15 UTC · cs.CV, cs.GR, cs.LG · 28 页, 23 图, 11 表（含补充材料） |
| **链接** | [原文](https://arxiv.org/abs/2612.09289) · [项目页](https://omkarv23.github.io/eikonal-splines) |
| **DOI** | — |
| **代码** | 论文未明确说明（项目页可查） |
| **关联笔记** | [[2026-12-17-Daily-Paper-Search-Report]] · [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] · [[2026-03-23-RefracGS-Refractive-Water-Surfaces-Gaussian-Rays]] |

---

## 核心贡献

> **时间变化的折射介质逆渲染 = 要在「未知的光学场」中反复追踪并微分弯曲光路。** 神经场有先验但求值/微分代价高；直接优化的三线性网格梯度在网格间跳变且在少视角下过拟合。**Eikonal Splines = 用 B 样条场把两者优点合起来。**

1. **问题的两难（论文的核心问题陈述）**：
   - **神经场 (neural field)**：提供有用的先验，但**对大量光线做求值与微分代价过高**；
   - **直接优化的三线性网格 (trilinear grid)**：梯度在**单元之间跳变**（gradients jump between cells），在**视角很少时过拟合**。
2. **本文方案：spatiotemporal feature-plane 神经网络 → 平滑的三次 B 样条场**：
   - 用**时空特征平面网络**生成**平滑的三次 B 样条场 (smooth cubic B-spline field)**；
   - 该场同时给出**折射率 (refractive index)** 与**其梯度**；
   - **前向光线追踪**：可高效查询折射率与梯度；
   - **反向光线追踪**：利用样条的**可微性 (differentiability)** 做高效的**伴随优化 (adjoint optimization)**。
3. **结果**：
   - 重建精度与**未见视角泛化**均**匹配或超过**网格基线与神经基线；
   - **训练比神经基线更快**；
   - 验证场景覆盖：空气与水中的**背景取向纹影 (background-oriented schlieren) 断层成像**、**动态梯度折射率优化**、以及**水面与水下物体联合重建**。

### 与流体渲染的关系（重点）

这篇是本次检索中**水面**方向最相关的一篇，价值点：

| 传统水面重建/渲染痛点 | Eikonal Splines 的解法 |
|---|---|
| 折射率场不连续 → 光路追踪中出现硬跳变 | B 样条场 C² 连续 → 光路平滑可微 |
| 未知折射率下无法做伴随优化（梯度缺失） | 样条解析梯度 → 端到端可微 |
| 少视角下网格过拟合 | 神经先验 + 样条平滑 → 强正则化 |
| 水面 + 水下物体无法联合求解 | 联合重建可行（联合优化表面与物体） |

**对实时渲染的启发**：C² 连续的 B 样条折射率场 → 可用于**实时曲光 (curved light) 渲染**的水/玻璃材质，比 SBRDF/屏幕空间折射更物理。

---

## 技术方案

### 核心思想

把「折射率」当作**待求解的连续标量场**，用样条基底参数化，从而同时获得**连续性**（消除网格梯度跳变）与**可微性**（支撑伴随优化）。

```
spatiotemporal feature-plane NN (θ)
        ↓  生成控制点 / 样条系数
平滑三次 B 样条场 n(x,t)  ← 折射率
        ↓
前向：光线步进时查询 n 与 ∇n → 弯曲光路
反向：∇n 可解析求导 → 伴随优化更新 θ
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Spatiotemporal feature-plane NN** | 用 2D 特征平面 + 时间维度的轻量网络生成样条系数，兼顾速度与表达力 |
| **Cubic B-spline field** | C² 连续 → 折射率梯度处处存在且平滑，这是能对弯曲光路求导的前提 |
| **Analytic spline gradients** | 解析梯度 → 伴随优化高效、梯度不跳变 |
| **Curved-ray forward tracing** | 沿光线按 eikonal 方程弯曲，查询折射率场 |
| **Adjoint backward optimization** | 反向光路 + 伴随法求参数梯度，避免逐条光线的中心差分 |
| **Joint water surface + submerged object reconstruction** | 水面与水下物体同时优化，避免误差耦合 |

---

## 公式

```math
% 三次 B 样条场（C^2 连续）
n(\mathbf{x}, t) = \sum_{i} c_i(\theta)\; B_i^3(\mathbf{x}, t)

% 解析梯度（无单元间跳变，区别于三线性网格）
\nabla_{\mathbf{x}} n(\mathbf{x}, t) = \sum_{i} c_i(\theta)\; \nabla B_i^3(\mathbf{x}, t)

% 曲光追踪（eikonal）：沿光线积分方向变化
\frac{d\mathbf{x}}{ds} = \frac{1}{n(\mathbf{x},t)}\left(k - \nabla n(\mathbf{x},t)\cdot \hat{\mathbf{v}}\,\hat{\mathbf{v}}\right)

% 伴随优化：反向传播解析梯度
\frac{\partial \mathcal{L}}{\partial \theta}
= \sum_{\text{rays}} \left\langle \frac{\partial \mathcal{L}}{\partial n}, \; \frac{\partial n}{\partial \theta} \right\rangle
```

> 注：以上为基于论文摘要的**概念性形式化表达**，非原文逐字公式。

---

## 代码片段

```python
# 概念伪代码：B 样条折射率场 + 曲光追踪
import torch
import torch.nn as nn

class EikonalSplineField(nn.Module):
    """时空特征平面网络 -> 三次 B 样条场"""
    def __init__(self, grid_res, n_spline_coeffs):
        super().__init__()
        self.feat_plane = nn.Linear(2 + 1, 64)   # (x, y, t) 特征平面
        self.coeff_head = nn.Linear(64, n_spline_coeffs)
        self.grid_res = grid_res

    def coefficients(self, t):
        """生成样条系数（随时间变化）"""
        return self.coeff_head(self.feat_plane(t))

    def query(self, x, t):
        """查询折射率 n 及其解析梯度 ∇n"""
        c = self.coefficients(t)
        n, dn = cubic_bspline_eval_and_grad(c, x, self.grid_res)
        return n, dn          # 梯度解析可得 -> 无单元跳变

def trace_curved_ray(x0, dir0, field, t, steps=64):
    """沿 eikonal 方程追踪弯曲光路"""
    x, d = x0, dir0
    for _ in range(steps):
        n, dn = field.query(x, t)
        # 法向分量随折射率梯度偏折
        d = refract_direction(d, dn, n)
        x = x + d * ds
    return x

# 伴随优化：反向光路 + 解析梯度（无需逐光线中心差分）
loss.backward()   # 梯度经由 dn = ∂n/∂θ 解析回传
```

---

## 实验结论

- **数据集**: 模拟与真实数据；应用场景为**空气与水中的背景取向纹影 (schlieren) 断层成像**、**动态梯度折射率优化**、**水面与水下物体联合重建**
- **基线**: 网格基线（trilinear grid 直接优化）与神经基线（neural field）
- **结果**:
  - 重建精度**匹配或超过**两类基线；
  - **未见视角泛化**匹配或更优；
  - **训练速度快于神经基线**；
  - 11 张表提供完整消融数据。

---

## 局限性

- 摘要未列出具体数值指标（需查全文表格）；
- **依赖足够密的多视角采样**来约束折射率场（虽比网格法更抗少视角过拟合，但仍需视角覆盖）；
- **时间变化的折射率场**建模使优化维度进一步增大；
- 代码未在摘要中明确公开；
- 面向**逆渲染/重建**而非实时前向渲染 —— 但样条场的可微性思路对实时曲光材质有参考价值。

---

## 相关工作

- [[2026-03-23-RefracGS-Refractive-Water-Surfaces-Gaussian-Rays]] — 3DGS + 折射水面的新视角合成（渲染侧对照）
- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — 水/空气两相流的模拟侧
- [[2026-12-06-Eikonal-Splines-Inverse-Rendering-Time-Varying-Refractive-Media]]（本篇）
- 概念：[[曲光渲染]] · [[eikonal方程]] · [[B样条场]] · [[伴随优化]] · [[纹影法]]

---

## 实现建议

- **实现难度**: **高** — 需要实现 B 样条求值 + 解析梯度 + 曲光追踪 + 伴随优化四条链路；建议用 PyTorch 自动微分承载伴随部分
- **预期性能**:
  - 训练**快于神经基线**（论文明确），主要来自样条场求值比 MLP 便宜；
  - 前向曲光追踪仍比直线光追贵（每步一次场求值 + 折射偏折）；
  - 论文提供 11 张表，应据全文基准表做定量选型。
- **适用场景**:
  - ✅ **水面 / 玻璃 / 流体透镜**的折射材质逆渲染
  - ✅ **纹影法**（schlieren）实验数据的定量反演（空气/水）
  - ✅ 需要**联合重建水面与水下物体**的场景
  - ⚠️ 实时渲染：可借鉴「C² 连续可微折射率场」实现实时曲光材质，但需自建实时化管线
  - ❌ 高帧率实时游戏 —— 曲光追踪成本过高
