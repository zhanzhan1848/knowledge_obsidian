---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, BoundaryLayer, Stability, OrrSommerfeld, Squire, PorousWall, Poroelastic, Modal, NonModal, LiftUp]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.24901
---

# Three-dimensional modal and non-modal stability of the asymptotic suction boundary layer over porous and poroelastic walls: the reach of Squire's theorem

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Three-dimensional modal and non-modal stability of the asymptotic suction boundary layer over porous and poroelastic walls: the reach of Squire's theorem |
| **作者** | Ressa Octavianty, Triwanto Simanjuntak |
| **发表** | arXiv 2612.24901v1, 2026-12-15 |
| **链接** | [原文](https://arxiv.org/abs/2612.24901) · [PDF](https://arxiv.org/pdf/2612.24901) |
| **分类** | physics.flu-dyn (primary) |

---

## 核心贡献

> 首次系统计算多孔/孔弹（poroelastic）壁面下渐近抽吸边界层 (ASBL) 的三维模态与非模态稳定性，并厘清 **Squire 定理的适用边界**：刚壁成立，弹-渗耦合壁则失效。

1. 给出刚壁基准的高精度验证：$(Re_c, \alpha_c) = (54378.7, 0.1555)$，与 Yalcin 等人的超几何函数解在 $Re_c$ 上吻合到 **0.0001%**
2. 证明刚壁下 $\beta$ 扫描得到的中性曲线是二维中性曲线的**精确重最小化镜像**（Squire 定理）
3. 揭示**孔弹壁面上 Squire 定理不成立**（频率依赖导纳把斜模映射到更"硬"的二维问题），但二维扰动仍最危险
4. 关键物理发现：渗透率把模态失稳阈值降低两个数量级以上，却**几乎不影响**非模态 lift-up 亚临界机制

---

## 技术方案

### 核心思想

Squire 定理（1928）断言边界层失稳总是二维的——这在**刚壁**上成立。孔弹（多孔 + 可变形）壁面通过渗透（速度滑移）与柔顺（位移）改变边界条件，破坏了定理的前提。

本文用**修正 Orr-Sommerfeld 方程**统一处理三类壁面（刚壁 / 多孔壁 / 孔弹壁），其中孔弹壁用**频率依赖导纳 (frequency-dependent admittance)** 表征，把斜模（$\beta \neq 0$）映射为一个**更硬的二维壁面**上的二维问题。

### 关键技术

| 技术 | 说明 |
|------|------|
| **修正 Orr-Sommerfeld 方程** | 处理吸力边界层 + 穿透/柔顺壁的联合边界条件 |
| **频率依赖导纳** | 描述孔弹壁的阻抗随频率变化，是 Squire 定理失效的根源 |
| **模态稳定性** | 求解 $\alpha$-$\beta$ 空间的离散特征值问题，找最小 $Re_c$ |
| **非模态稳定性 (lift-up)** | 最优瞬态增长，通过能量最优化问题（adjoint/直接优化）求最大增长率 |
| **直接展向波数扫描** | 绕开 Squire 假设，直接扫描 $\beta$ 验证二维扰动的主导性 |
| **参考数据校验** | Yalcin 等 (2021) 超几何函数解作为刚壁基准 |

### 关键结果数据

- **刚壁基准**：$\beta = 0$ 时 $Re_c = 54378.7$，$\alpha_c = 0.1555$
- $\beta$ 扫描使 $Re_c$ 上升**因子 2.32**（Squire 定理的精确镜像）
- **孔弹壁参数区间**：$0.4 \le a \le 1$
- **不稳定多孔核心分支**：在 $Re_c = \mathcal{O}(10^2)$ 即失稳——阈值**仅由渗透性决定**，与 ASBL 实际转捩的雷诺数同量级但更低
- **非模态最优增长**：对渗透率**几乎不敏感**（把模态阈值降低两个数量级的渗透率，基本不改变亚临界 lift-up 机制）

---

## 公式

刚壁基准与 Squire 映射：

$$(Re_c, \alpha_c)_{\beta=0} = (54378.7,\; 0.1555), \qquad \frac{Re_c(\beta)}{Re_c(0)} = 2.32 \text{ (最大)}$$

孔弹壁的失稳阈值标度：

$$Re_c^{\text{porous}} = \mathcal{O}(10^2), \qquad 0.4 \le a \le 1$$

---

## 实验结论

- **方法**: 解析/半解析稳定性分析（修正 Orr-Sommerfeld）+ 展向波数直接扫描
- **基准**: Yalcin et al. 超几何函数解（$Re_c$ 误差 < 0.0001%）
- **结论**:
  - 刚壁上 Squire 定理精确成立
  - 孔弹壁上 Squire 定理**不成立**（斜模映射到不同硬度的二维壁面问题）
  - 尽管如此，直接扫描显示**二维扰动在所考察壁面上仍然最危险**——Tollmien-Schlichting 分支与不稳定多孔核心分支皆然

---

## 局限性

- 仅考察参数区间 $0.4 \le a \le 1$ 的孔弹壁
- 基于渐近抽吸边界层 (ASBL) 理论，未覆盖有限长度平板的真实转捩
- 非模态分析结论限于所选的线性化模型

---

## 相关工作

- [[2026-12-16-slip-velocity-finite-size-fibers-turbulence]] — 湍流中纤维滑移（另一篇今日湍流工作）
- [[2026-12-15-two-parameter-velocity-profile-stratified-ABL-LieGroup]] — 分层 ABL 剖面
- [[2026-12-15-second-grade-fluids-measure-valued-singular-limits]] — 二阶流体奇异极限

---

## 实现建议

- **实现难度**: 🟡 中 — 修正 Orr-Sommerfeld 求解 + 特征值问题，可用 Chebyshev 配点或谱方法
- **预期性能**: 线性稳定性计算开销小，可作为参数扫描工具
- **适用场景**: 多孔涂层飞机、透气壁面边界层转捩预测、主动抽吸控制设计
- **验证要点**: 必须先复现刚壁基准 $Re_c = 54378.7$，再讨论多孔/孔弹结果
