---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 超弹性, 有限元, 凸化, 客观性, 可微材料, 几何处理]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.12586
---

# Procrustes atoms: Structure-preserving approximation of objective polyconvex hyperelasticity

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Procrustes atoms: Structure-preserving approximation of objective polyconvex hyperelasticity |
| **作者** | Matti Schneider |
| **发表** | arXiv:2612.12586v1 2026/12/08（投 Journal of Elasticity） |
| **分类** | Computational Engineering (cs.CE), Analysis of PDEs (math.AP) |
| **链接** | [原文](https://arxiv.org/abs/2612.12586) · [PDF](https://arxiv.org/pdf/2612.12586) |
| **备注** | 31 页 |

---

## 核心贡献

> **用有限的「Procrustes 原子」近似任意客观多凸超弹性能量**：原子通过在旋转群上最大化变形梯度、余子式与行列式的仿射函数获得，**同时保留凸性、客观性与可显式数值求值**。

---

## 摘要

We introduce Procrustes atoms as finite building blocks for objective polyconvex hyperelastic models. The atoms are obtained by maximizing affine functions of the deformation gradient, its cofactor, and its determinant over the rotation group. This construction preserves convexity and objectivity and admits an explicit numerical evaluation. We prove that finite Procrustes architectures can approximate arbitrary objective polyconvex energies that admit a finite convex representation, without assuming isotropy. Smooth variants approximate both the strain energy and the associated first Piola-Kirchhoff stress uniformly on compact sets, even when the selected convex lift in minor space is not differentiable. We further develop mechanically normalized finite lifts whose physical pullbacks are globally non-negative and constitutively coercive, vanish exactly on the rotation group, and possess a stress-free reference configuration. Any self-adjoint positive-definite linear elastic stiffness can be prescribed independently of the target finite-strain response without reducing physical $C^1_{\mathrm{loc}}$ expressivity. Thus, the reference stiffness determines the infinitesimal response but does not identify the nonlinear material law within the class considered here.

---

## 技术分析

### 背景：客观多凸超弹性的困难

**超弹性材料**的能量 $\psi(F)$（$F$ 为变形梯度）有两个硬性要求：
1. **客观性**（objectivity）：能量不能依赖刚体旋转 —— $\psi(FQ)=\psi(F)$，$Q\in SO(3)$；
2. **多凸性**（polyconvexity）：$\psi$ 可写成 $F$ 的凸函数（借助余子式与行列式的提升）。

**根本张力**：多凸性要凸（⇒ 可微、要求"提升到次空间"），客观性要"消除旋转"（⇒ 只能通过 $\min_Q$ 或群上的极值实现 ⇒ **非光滑**）。传统解法（$Q(F)=\text{polar}(F)$ 的对数分解）**导数在奇异点有奇异性**。

### 方法：Procrustes 原子

**原子的定义**：对变形梯度 $F$、其**余子式** $\operatorname{cof}(F)$、其**行列式** $\det F$ 的仿射函数，在**旋转群 $SO(3)$ 上取极大值**：

$$
a(F) \;=\; \max_{Q \in SO(3)} \; \ell\big(F,\ \operatorname{cof}(F),\ \det F;\ Q\big)
$$

- 这正是 **Procrustes 问题**（最小二乘最佳旋转）的对偶形式 —— **名字的由来**；
- 该构造**天然同时保留凸性与客观性**，且**可显式数值求值**（Procrustes 有闭式解：SVD → 修正 → 旋转矩阵）。

**四条主要定理**：
1. **逼近性**：任意具有有限凸表示的客观多凸能量，都可被**有限 Procrustes 架构**逼近，**且不假设各向同性**；
2. **一致逼近**：光滑变体可在紧集上**一致逼近**应变能与一阶 Piola-Kirchhoff 应力 —— **即使所选的凸提升在余子式空间中不可微**；
3. **力学归一化**：可构造"力学归一化的有限提升"，其物理拉回**全局非负**、**构成性强制（coercive）**、**在旋转群上恰好为零**（即刚体旋转不产生能量）、且**具有无应力参考构型**；
4. **刚度解耦**：任意**自伴正定线性弹性刚度**都可**独立指定**，且不损失物理 $C^1_{\mathrm{loc}}$ 表达力。**结论**：参考刚度决定**无穷小响应**，但不唯一确定**非线性材料律**。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 每个原子的求值 = 一次 SVD（$O(1)$，固定 3×3）+ 旋转修正；$K$ 个原子的架构为 $O(K)$（且可**并行**求值后加权求和） |
| **空间复杂度** | $O(K)$（$K$ = 原子数），远小于隐式网络表示 |
| **算法复杂度** | 🟢 **低-中** —— 构造清晰，SVD 是成熟数值工具；难点在**原子的选取与权重优化**（需离线优化） |
| **数值稳定性** | 🟢 **好** —— 旋转由 SVD 给出，**无导数奇异性**（这正是相对 polar 分解法/polar 分解 log-map 的核心优势）；但需注意 $\det F \to 0$ 时余子式/行列式项的数值范围 |
| **依赖项** | 线性代数（SVD）、有限元求解器（FEniCS / deal.II）、凸分析工具 |

### 批判性评估

**优点**：
- ✅ **解决了真实痛点**：客观性 + 多凸性的"光滑化"通常引入导数奇异性，本文通过**有限原子求和**绕开，**且保留可微性** —— 这对**可微 FEM**（伴随法、拓扑优化、形状优化）至关重要；
- ✅ **构造显式**：Procrustes 有闭式解，**无需训练**、无需网络推理；
- ✅ **刚度与非线性解耦**：第 4 条定理对**材料标定**很有实际价值 —— 可以先定小应变刚度（实验容易测），再定非线性部分；
- ✅ **不假设各向同性** —— 覆盖更广的材料（纤维、晶体）。

**风险**：
- ⚠️ **逼近误差的量化不足**：论文证明「可逼近」，但**收敛速率与所需原子数 $K$** 的具体界需要查全文 —— 这决定了实用性；
- ⚠️ **原点选择仍需优化**：原子集合与权重的离线优化可能是一个非凸问题，可能需要大量工程调参；
- ⚠️ **严格多凸 vs 数值多凸**：理论上"多凸"的能量在有限元中可能**不再严格多凸**，影响数值求解的全局性保证；
- ⚠️ **适用域是连续体力学**，与我们的**网格处理主线**是**邻接而非核心**。

### 可行性结论

✅ **推荐实现（限于可微 FEM / 拓扑优化方向）** ——
- 若我们有**基于 FEM 的几何优化**（如结构驱动的网格变形、拓扑优化生成四边形/六面体网格），这篇提供的**无导数奇异性客观性构造**是一个可直接落地的能量模型；
- **建议实测项**：与现有 polar/log-map 能量模型对比 —— (a) 收敛阶，(b) 网格质量改善幅度，(c) 优化稳定性（尤其接近 $\det F \to 0$ 的压缩区域）。
- **同时建议**：把「Procrustes 原子」这一「用闭式旋转最优化实现客观性」的技巧记入**几何工具箱** —— 该技巧可能对**网格变形中的刚体不变性**（如 ARAP 约束的变体）有启发。

---

## 相关笔记

- [[2026-12-09-保结构参数化有限元-高阶结构保持]]
- [[2026-12-08-LE-Filter-点云去噪]]
- [[2026-12-08-自适应Octree-轮廓化AOC]]
- [[2026-12-05-Programmable-Geometry-Kirigami-Auxetic]]
- [[有限元-FEM]]

---

## 开源参考

- 作者：Matti Schneider（KIT — Karlsruhe Institute of Technology）
- 关键组件：SVD（NumPy / Eigen）、FEniCSx 或 deal.II（有限元）、PETSc
- 可用工具：libigl（变形与 ARAP 类约束）、CGAL
