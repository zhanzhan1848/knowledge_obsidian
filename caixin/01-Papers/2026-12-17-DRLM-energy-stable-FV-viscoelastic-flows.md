---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, viscoelastic, energy-stability, finite-volume, DRLM, OpenFOAM, deformation-gradient, polymer]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26407
---

# A Fully Discrete Energy-Stable Finite Volume Scheme Based on the DRLM Framework for Incompressible Viscoelastic Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Fully Discrete Energy-Stable Finite Volume Scheme Based on the DRLM Framework for Incompressible Viscoelastic Flows |
| **作者** | Yingxia Xiao, Yan Yu, Yong Wang, Changjuan Zhang（华南师范大学数学科学学院） |
| **发表** | arXiv:2612.26407 [math.NA], 2026-12-16；23 页，12 图，4 表 |
| **链接** | [原文](https://arxiv.org/abs/2612.26407) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26407 |
| **MSC** | 65M08, 76A10 |
| **关键词** | Incompressible viscoelastic flow; DRLM; Energy stability; Finite volume; **OpenFOAM** |

---

## 核心贡献

> **把动态正则化拉格朗日乘子 (DRLM) 框架推广到"以变形梯度表述的"不可压缩粘弹性流体模型，导出全离散能量稳定有限体积格式——与 OpenFOAM 的有限体积框架一致，每步只归结为两个线性子问题 + 一个标量方程。**

1. **模型层面**：不可压缩粘弹性系统（以变形梯度 $\mathbf{F}$ 表述）由 Lin et al. 引入，此前存在性、正则性已有若干结果，但**完整的数值分析仍缺失**。
2. **时间离散**：一阶 DRLM 格式**无条件稳定**（Theorem 2.1），保持**修正能量律 (modified energy law)**；离散能量**一致有界**（Remark 2.1）。
3. **空间离散**：单元中心有限体积，与 **OpenFOAM 框架一致**（速度、压力、变形梯度存于单元中心；质量通量定义在单元面上）。全离散格式满足**离散修正能量耗散关系 (discrete modified energy dissipation relation)**。
4. **计算效率**：每时间步**归结为两个线性子问题 + 一个关于辅助变量的标量方程**。

---

## 技术方案

### 核心思想

**DRLM (Dynamically Regularized Lagrange Multiplier)** 的核心思想：

不可压缩性约束通过拉格朗日乘子 $\lambda$ 施加，但**直接刚性施加**会带来刚性（stiffness）。DRLM 用一个**动态演化的辅助变量 $q$** 来正则化：

- 理想状态 $q = 1$（约束被精确满足）
- $q$ 偏离 1 表示约束的"松弛程度"，正则化参数 $\theta$ 控制其强度
- **关键**：$q$ 的演化方程使离散能量关系成立

在本文中，$q$ 相对于 1 的偏差是**可测量的诊断量**——论文专门研究了 $\theta$ 对该偏差的影响。

### 关键技术

| 技术 | 说明 |
|------|------|
| **DRLM 框架** | 动态正则化拉格朗日乘子，松弛不可压缩约束以获得能量稳定 |
| **修正能量律** | 不是原始能量，而是"修正"能量（加入正则化项 $\theta$）——这是正则化方法的代价 |
| **单元中心有限体积** | 速度、压力、变形梯度在单元中心；质量通量在单元面；与 OpenFOAM 框架一致 |
| **中心插值** | 非对流项的面值由中心插值得到 |
| **一阶迎风** | 对流项用一阶迎风格式（能量稳定的常规选择） |
| **中心差分扩散** | 扩散算子按相邻控制体中心距离离散 |
| **逐面张量散度** | 弹性应力贡献逐面处理 |
| **空间自收敛 + 时间自收敛** | 分别检验空间与时间收敛阶 |
| **通用空间维数** | 推导在任意维 $\Omega\subset\mathbb{R}^d$ 给出，2D/3D 直接适用 |

---

## 公式

### 不可压缩粘弹性系统（变形梯度表述）

$$
\partial_t \mathbf{u} + (\mathbf{u}\cdot\nabla)\mathbf{u} + \nabla p = \nu\Delta\mathbf{u} - \nabla\cdot\boldsymbol{\tau}(\mathbf{F}), \qquad \nabla\cdot\mathbf{u} = 0
$$

$$
\partial_t \mathbf{F} + (\mathbf{u}\cdot\nabla)\mathbf{F} = \nabla\mathbf{u}\,\mathbf{F}
$$

### 一阶时间离散 DRLM 格式（式 2.8）

$$
\begin{aligned}
\frac{\mathbf{u}^{n+1}-\mathbf{u}^{n}}{\Delta t} + (\overline{\mathbf{u}}^{n}\cdot\nabla)\overline{\mathbf{u}}^{n+1} + \nabla p^{n+1}
&= \nu\Delta\overline{\mathbf{u}}^{n+1} - \nabla\cdot\overline{\boldsymbol{\tau}}^{n+1} \\
\frac{\mathbf{F}^{n+1}-\mathbf{F}^{n}}{\Delta t} + (\overline{\mathbf{u}}^{n}\cdot\nabla)\overline{\mathbf{F}}^{n+1}
&= \overline{\nabla\mathbf{u}}^{n+1}\,\overline{\mathbf{F}}^{n+1} \\
q^{n+1} &= \dots \quad \text{(含正则化参数 }\theta\text{ 的动态方程)}
\end{aligned}
$$

### 能量稳定性（Theorem 2.1）

一阶 DRLM 格式**无条件稳定**：

$$
\frac{E^{n+1}-E^n}{\Delta t} \le 0
$$

**证明思路**（论文式 2.16–2.17）：
1. 动量方程内积 $\mathbf{u}$（离散版本）
2. 变形方程内积 $\mathbf{F}$
3. 代入格式 → 能量单调

> Remark 2.1：由 Theorem 2.1 可知，**离散能量一致有界**。

### 全离散修正能量耗散关系（3.2.2）

全离散格式满足离散形式的修正能量耗散关系：

$$
E^{n+1} + \underbrace{\text{耗散项}}_{\ge 0} = E^n + \text{（与 }\theta\text{ 相关的正则化修正项）}
$$

**注意**：由于使用了正则化，耗散关系是"修正"的——严格耗散被正则化项削弱。

---

## 代码片段

```python
# 概念伪代码：一个时间步（单元中心 FVM，与 OpenFOAM 一致）
def drlm_fv_step(u, p, F, q, theta, dt, mesh):
    # ---- 1) 预测：粘性 + 弹性应力 ----
    # 变形梯度：半隐式处理对流与梯度项
    F_conv = convect_F(F, u)                       # 一阶迎风
    F_new  = (F + dt*F_conv) / (I - dt*grad_u)    # 隐式梯度耦合

    # 弹性应力（Neo-Hookean 型）
    tau = compute_elastic_stress(F_new)

    # ---- 2) 求解动量方程（线性子问题 1）----
    # 中心插值 + 中心差分扩散 + 逐面张量散度
    A = assemble_linear_operator(u, p, mesh)       # 隐式部分
    rhs = u - dt*div(tau) - dt*convect(u, u)
    u_new = solve_linear(A, rhs)                   # ← 线性子问题 1

    # ---- 3) 压力/不可压缩投影 ----
    p_new = project_divergence_free(u_new, p)      # ← 线性子问题 2

    # ---- 4) 辅助变量 q 的标量方程（每个单元/整体各一）----
    q_new = solve_scalar_equation(q, u_new, F_new, theta, dt)  # ← 标量方程

    # ---- 5) 检验离散能量关系 + q 与 1 的偏差 ----
    verify_discrete_energy_dissipation(u_new, p_new, F_new, q_new)
    return u_new, p_new, F_new, q_new
```

---

## 实验结论

### 收敛性检验

- **时间收敛**：在足够细化的步长层级上达到**一阶时间收敛**
- **空间收敛**：在光滑短时间测试算例中观察到**更高的空间收敛阶**
- **离散能量关系**：通过数值检验验证

### 正则化参数 $\theta$ 的影响

- 系统研究了 $\theta$ 对**辅助变量 $q$ 偏离 1 的程度**的影响
- 这是本方法的关键诊断量：$q$ 偏离 1 越多 → 不可压缩性被松弛得越多 → 物理保真度下降

### 二维收缩-扩张通道

**设置：**
- 域长与高已给出，**平滑收缩段位于 $x \approx$ 某位置**
- 均匀网格，$x$、$y$ 方向各 $N$ 个单元
- $z$ 方向挤出**厚度仅 1 个单元**，前后边界视为二维边界
- 边界条件：
  - 速度：所有物理边界**齐次速度条件**
  - 变形梯度：**齐次零法向梯度**
  - 压力：指定出口 patch 上**固定为 0**，其余物理边界齐次零法向梯度
- 初值：
  - 速度场由给定函数规定 → **注意：初始速度场并非严格无散**
  - 第一次投影步中速度被修正以满足离散不可压缩约束
  - 初始变形梯度与压力另行给定

**结果：**
- 初始速度集中在收缩区附近
- 流动演化中，速度幅值在**粘性耗散 + 与变形梯度耦合**的共同作用下逐渐降低
- 几何收缩**修饰局地流动结构**，但**整体速度场在整个计算过程中保持光滑**
- 变形（以 Frobenius 范数度量）**主要集中在受初始流动与收缩影响的区域**
- **变形梯度在整个计算过程中保持有界**；存储解场中的最大 Frobenius 范数为某值；在终止时刻 $T$ 时，变形**逐渐松弛回参考构形**

---

## 局限性

1. **只有一阶时间精度** —— 对长时间粘弹性积分而言，一阶会累积误差，可能需要多子步
2. **能量关系是"修正"的** —— 正则化 $\theta$ 引入非物理耗散/能量修正；$\theta$ 的选取是精度-稳定性的折衷
3. **一阶迎风对流** —— 数值耗散大，与能量稳定性叠加；在高 $Re$ 下精度受限
4. **粘弹性本构单一** —— 只处理以变形梯度表述的不可压缩模型；未覆盖 Oldroyd-B / Giesekus / FENE-P 等具体本构
5. **$q$ 的偏差 = 物理保真度损失**，但论文未给出 $q$ 偏差的可接受阈值
6. 未给出开源代码链接（但明确声明与 OpenFOAM 框架兼容 → 实现成本低）

---

## 相关工作

- Lin et al. — 引入以变形梯度表述的不可压缩粘弹性系统（式 1.1）
- Larson — 聚合物流动本构模型标准参考
- DRLM 框架：Guo, Kaltenbacher &-color 等的动态正则化拉格朗日乘子系列
- 粘弹性流动数值方法：Logo/Hg 混合、FENE-P 稳定化
- OpenFOAM 有限体积框架

---

## 实现建议

- **实现难度**: ✅ **低-中** — 单元中心 FVM + 一阶迎风 + 隐式线性求解，与 OpenFOAM 现有框架**直接兼容**；无高阶算子、无非线性网格
- **预期性能**:
  - 每步：2 个线性子问题 + 1 个标量方程 → 与常规 SIMPLE 类求解器相当
  - 时间精度一阶 → 需要较小步长或子步
- **适用场景**:
  - ✅ **聚合物熔体/溶液的管道、收缩-扩张通道流**（工业最常见的粘弹性场景）
  - ✅ 需要**能量稳定**保证的长时间积分
  - ✅ 需要在 OpenFOAM 生态内快速落地粘弹性求解器
  - ⚠️ 高 $Re$ 弱可压缩流（一阶迎风耗散主导）
  - ❌ 需要高精度应力张量瞬态的场合
- **落地要点**:
  1. **监控 $q$ 与 1 的偏差**作为硬性诊断——偏差过大说明不可压缩性被过度松弛
  2. $\theta$ 需要标定：$\theta\to0$ 恢复刚性约束但失去无条件稳定；$\theta$ 大则稳定但物理失真
  3. 时间精度只有一阶，**建议做子步循环**（time sub-cycling）而非加大单步
  4. 变形梯度的对流用一阶迎风；若精度不足可考虑 MUSCL + 通量限制器，但会破坏能量关系（需重新论证）
  5. **能量关系的数值验证应作为回归测试**内置
  6. 2D 算例用 $z$ 方向 1 单元挤出 → 验证时注意这是 pseudo-2D
  7. 初始速度场可以非无散（投影修正），实现时先做投影再做第一步
