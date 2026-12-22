---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, arxiv, physics.flu-dyn, free-surface, stratified-flow, linear-stability, nonlinear-stability, euler-equations, ocean, free-boundary]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.35414
---

# Linear and Nonlinear Stability of Stratified Laminar Flows with a Free Surface

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Linear and Nonlinear Stability of Stratified Laminar Flows with a Free Surface |
| **作者** | Jifeng Chu, Qixing Ding, **Luigi Roberti**（Politecnico di Milano / 北德克萨斯大学） |
| **arXiv** | [2612.35414](https://arxiv.org/abs/2612.35414) (math.AP / math-ph / **physics.flu-dyn**)，2026-12-21 18:25 UTC 提交 |
| **MSC** | 35B35, 35Q31, 35R35, **76B15**（内部自由面流动）, 76B70 |
| **篇幅** | 20 页 |

---

## 核心贡献

> **不可压缩分层 Euler 方程 + 自由面 + 平底不渗透床面：只要垂直密度梯度严格为负，分层层流在 L² 意义下对带自由边界的周期扰动是线性稳定的 —— 当且仅当水平速度是常数；而此时它也是非线性稳定的。**

**核心定理**：
```
不可压缩分层 Euler + 自由面 + 平底：
  若 ∂z ρ < 0 严格成立
  ⇒ 分层层流关于"带自由边界的周期扰动"线性稳定
    ⟺ 水平速度为常数
  ⇒ 且此时非线性稳定
```

---

## 技术方案

### 核心思想

**这是"自由面流场稳定性"的严格数学刻画**，与图形学中的自由面渲染直接相关：

| 物理量 | 渲染对应 |
|--------|---------|
| 自由面（free surface） | **表面流体（surface fluid）**的界面 — 水面波形、破碎波、飞溅边界 |
| 分层密度 $\rho(z)$ | **体积渲染**中的密度分层 — 烟雾分层、层云、大气 |
| 线性稳定性 | 数值离散会不会**自发产生不需要的涡**（无源自发失稳） |
| 非线性稳定性 | 长时间演化会不会**崩塌** |

**要点**：**水平速度非常数 ⇒ 该构型必然存在不稳定扰动**。这给渲染侧一个明确信号：**如果模拟出的自由面分层流场里"水平流速在空间上不均匀"，那么你看到的那些小尺度结构很可能不是物理的，而是数值噪声被放大**。

---

## 局限性

- 理论工作，无渲染/可视化内容
- 强假设：**平底不渗透床面**、**二维**、**不可压缩**、分层 Euler（无耗散）、**负密度梯度**（稳定分层）
- 无耗散假设下"稳定性"是李雅普诺夫意义的长期行为，实际数值模拟总有耗散/黏性

---

## 与流体渲染的关系（豆苗评注）

**这篇的价值不在于"能不能用"，而在于给出了一个诊断工具。**

对流体渲染实践的三点提示：

1. **"水平速度非常数 ⇒ 不稳定"的判据可以直接用在渲染管线上** —— 如果你渲染的**自由面流场**中出现了"本不该有"的**细小涡纹/条纹/颤动**（常见的伪影类型），检查一下水平速度场是否空间不均匀。这类**自发失稳**在低分辨率网格 + 数值耗散不足时尤其容易出现。

2. **稳定分层的物理解释是"重的在下"** —— 这为**体积渲染的密度初始化**提供了正确的先验：烟雾/云/水的密度梯度应当**单调向下**。如果生成或重建出的体积密度出现**上下倒置**（重气体在上），那既不符合物理也会引入不稳定。

3. **"自由面 + 分层"是海洋/大气渲染的公共子问题** —— 本领域做**海面渲染**（ocean rendering）、**大气体积渲染**时，自由面 + 分层这两个要素必然同时出现。这篇提供了一个可引用的理论基线，说明"海面波形稳定性"在数学上被认真对待过，且条件明确。

---

## 相关工作

- [[Siviglia: Hierarchical Linearised Riemann Solver Shallow Water]]
- [[Two-Layer Water Waves: Figure-Eights]]
- [[Nonlocal Variational Free Surface]]
- [[Water Wave Modeling: Dispersive Hyperbolic]]
- [[Broadband Water Wave NLS]]

---

## 实现建议

- **实现难度**：**中**（理论论文，实现指的是"把判据集成到数值求解器的诊断中"）
- **预期性能**：不适用（理论结果）
- **适用场景**：
  - ✅ 作为**自由面数值求解器**的自检项（检测自发不稳定）
  - ✅ 支撑**海洋表面渲染**中"波形失稳"的物理解释
  - ✅ 支撑**体积渲染密度分层**的初始化先验
- **推荐度**：⚠️ —— 纯理论，价值在于**诊断判据**而非直接可用方法
