---
title: On the Bernstein--Bézier form of Gauss--Legendre polynomials
arxiv: 2612.28521
date: 2026-12-18
tags: [几何处理, 几何, Bézier曲线, Gauss-Legendre求积, Bernstein多项式, 曲线转换, 数值分析]
source: arxiv
---

# On the Bernstein--Bézier form of Gauss--Legendre polynomials

## 一句话总结
用 Christoffel–Darboux 核把 Gauss–Legendre 多项式的 Bernstein–Bézier 表示系数表达为"对偶 Bernstein 多项式在 GL 零点处的部分和"，并为这些部分和推导二阶/三阶递推，从而在**节点与权重已知的前提下以 O(n²) 复杂度实现两种无需矩阵求逆的 Gauss–Legendre 曲线 → Bézier 曲线转换**。

## 问题定义

### 背景：两条曲线族

**Gauss–Legendre (GL) 多项式**（Moon et al. 提出，GL-kk 曲线由 Ramanantoanina & Hormann 推广）：

$$\int_{-1}^{1} P_k(x) P_\ell(x)\, \mathrm{d}x = \frac{2}{2k+1}\delta_{k\ell}, \qquad P_k(-x) = (-1)^k P_k(x)$$

节点与权重：

$$-1 < \tau_1 < \tau_2 < \cdots < \tau_n < 1, \qquad \omega_i := \frac{2}{n\,P_{n-1}(\tau_i)\,P_n'(\tau_i)}$$

求积公式对一切 $p \in \Pi_{2n-1}$ 精确：$\int_{-1}^1 p(x)\mathrm{d}x = \sum_{i=1}^n \omega_i p(\tau_i)$。

**GL 多项式 $F_i^n$** 由 $G_i^n$ 差分构成：

$$G_i^n(t) := \frac{nP_{n-1}(\tau_i)}{2}\int_{-1}^{t}\frac{P_n(x)}{x-\tau_i}\,\mathrm{d}x - \frac{1}{2}, \qquad F_i^n(t) := G_i^n(t) - G_{i+1}^n(t)$$

端点性质：$F_j^n(-1) = \delta_{j0}$，$F_j^n(1) = \delta_{jn}$；且 $\sum_{i=0}^n F_i^n(t) \equiv 1$（单位分解）。

**Bernstein 多项式**（经典）：$B_i^n(t) := 2^{-n}\binom{n}{i}(1+t)^i(1-t)^{n-i}$。

### 问题

GL 曲线在 CAGD 中越来越受欢迎，因为它们**紧密跟随控制多边形**（即使高阶），且控制多边形的边**直接给出曲线在 GL 节点处的切向量**。

但 CAGD 的绝大多数算法建立在 **Bernstein–Bézier 表示**上。因此需要**GL 曲线 ↔ Bézier 曲线的转换**：

- **Bézier → GL**：容易，由 $V_i = P_n(-1) + \sum_{j=1}^i \omega_j P_n'(\tau_j)$ 直接得到
- **GL → Bézier**：困难。Kim et al. (2022) 的方法需要**求逆**配点矩阵（collocation matrix）或边变换矩阵 —— 这带来 $O(n^3)$ 的代价与**数值病态**

**本文目标**：给出**无需矩阵求逆**的 GL → Bézier 转换算法，复杂度 O(n²)。

## 核心方法

### 核心思想：用 Christoffel–Darboux 核建立桥梁

不使用配点矩阵（collocation matrix），而是利用 **Christoffel–Darboux 核恒等式**把 Bernstein 基与 Legendre 基直接联系起来：

$$\sum_{i=0}^{n} B_i^n(x) D_i^n(t) = \frac{n+1}{2}\frac{P_{n+1}(x)P_n(t) - P_n(x)P_{n+1}(t)}{x-t}$$

其中 $D_i^n$ 是**关于经典 Legendre 内积的对偶 Bernstein 多项式**（满足 $\int_{-1}^1 B_i^n(x) D_j^n(x)\mathrm{d}x = \delta_{ij}$）。

**关键推论**：把 $n$ 换成 $n-1$、$t$ 换成 $\tau_i$（Legendre 多项式的零点，$P_n(\tau_i)=0$），得

$$\sum_{k=0}^{n-1} D_k^{n-1}(\tau_i) B_k^{n-1}(x) = \frac{nP_{n-1}(\tau_i)}{2}\frac{P_n(x)}{x-\tau_i}$$

两边在 $[-1,t]$ 上积分，利用

$$\int_{-1}^{t} B_k^{n-1}(x)\,\mathrm{d}x = \frac{2}{n}\sum_{j=k+1}^{n} B_j^n(t)$$

即可得到 $G_i^n$ 的 BB 形式。

### 关键技术

| 技术 | 说明 |
|------|------|
| **对偶 Bernstein 多项式 $D_i^n$** | 关于 Legendre 内积对偶的 Bernstein 族；满足 $D_i^n(t) = D_{n-i}^n(-t)$ |
| **Christoffel–Darboux 核** | 建立 Bernstein ↔ Legendre 联系的桥梁，避免配点矩阵 |
| **部分和 $s_j^{(i)}$** | $s_j^{(i)} := \sum_{k=0}^{j-1} D_k^{n-1}(\tau_i)$，BB 系数的核心量 |
| **二阶非齐次递推** | $\sum_{k=0}^{2} A_k(j)\, s_{j+k}^{(i)} = n\sigma_i d_j$，其中 $A_0(j) = (1-\tau_i)(j+1)$，$A_1(j) = (2j+2-n)\tau_i - n$，$A_2(j) = (1+\tau_i)(n-j-1)$ |
| **三阶齐次递推** | 由对偶 Bernstein 的一阶非齐次递推导出 |
| **对称性复用** | $s_j^{(i)} + s_{n-j}^{(n+1-i)} = \frac{n}{2}$；只需算 $1 \le i \le n$、$1 \le j \le \lfloor n/2 \rfloor$ |
| **前向/后向递推** | 控制点可从控制多边形**两端同时向内**计算，复用标量系数 $\frac{n\omega_i}{2}B_k^{n-1}(\tau_i)$ |

## 创新点

- **BB 系数的显式公式**：$G_i^n$ 与 $F_i^n$ 的 Bernstein–Bézier 系数可写成"对偶 Bernstein 多项式（degree $n-1$）在 GL 零点处的部分和"的闭式
- **部分和的二阶与三阶递推**：避免逐点重复求值对偶 Bernstein 多项式
- **两种无需矩阵求逆的 GL → Bézier 转换算法**：
  - **方法 A（控制点递推）**：直接用 $D_j^{n-1}(\tau_i)$ 的前向/后向递推算 $\mathbf W_j$
  - **方法 B（部分和递推）**：先递推算出 $s_j^{(i)}$，再代入公式算 $\mathbf W_j$
- **O(n²) 最优复杂度**：全部 $G_i^n, F_i^n$ 的 BB 系数共 $O(n^2)$ 个，算法渐近最优
- **对称性复用**：从控制多边形两端同时计算，标量系数可共用

## 关键公式与算法流程

### 对偶 Bernstein 多项式定义

$$\int_{-1}^{1} B_i^n(x) D_j^n(x)\,\mathrm{d}x = \delta_{ij}, \qquad i, j = 0,\dots,n$$

任意 $p \in \Pi_n$ 的 BB 形式：$p(t) = \sum_{i=0}^n b_i B_i^n(t)$，其中 $b_i := \int_{-1}^1 p(x) D_i^n(x)\,\mathrm{d}x$。

### 对偶 Bernstein 的一阶非齐次递推（Theorem 3.2）

$$(t-1)(i+1)D_i^n(t) + (t+1)(n-i)D_{i+1}^n(t) = a_{ni}\big[(n+1)P_n(t) + (n-2i-1)P_{n+1}(t)\big]$$

其中 $a_{ni} := \frac{(-1)^{n-i+1}(n+1)}{2}\binom{n+1}{i+1}$。

### $G_i^n$ 的 BB 系数（Theorem 4.1）

$$G_i^n(t) = \sum_{j=0}^{n} g_j^{(i)} B_j^n(t), \qquad g_j^{(i)} = \frac{2}{n}\sum_{k=0}^{j-1} D_k^{n-1}(\tau_i) - \frac{1}{2}$$

边界：$g_j^{(0)} = \frac{1}{2}$，$g_j^{(n+1)} = -\frac{1}{2}$。

### $F_i^n$ 的 BB 系数（Theorem 4.2）

$$F_i^n(t) = \sum_{j=0}^{n} f_j^{(i)} B_j^n(t), \qquad f_j^{(i)} = \frac{2}{n}\sum_{k=0}^{j-1}\Big[D_k^{n-1}(\tau_i) - D_k^{n-1}(\tau_{i+1})\Big]$$

边界：$f_j^{(0)} = 1 - \frac{2}{n}\sum_{k=0}^{j-1} D_k^{n-1}(\tau_1)$，$f_j^{(n)} = \frac{2}{n}\sum_{k=0}^{j-1} D_k^{n-1}(\tau_n)$。

### 部分和及其性质

$$s_j^{(i)} := \sum_{k=0}^{j-1} D_k^{n-1}(\tau_i) \qquad (1 \le i \le n,\ 0 \le j \le n)$$

- 边界：$s_0^{(i)} = 0$，$s_n^{(i)} = \frac{n}{2}$
- 对称：$s_j^{(i)} + s_{n-j}^{(n+1-i)} = \frac{n}{2}$
- 一阶：$s_{j+1}^{(i)} - s_j^{(i)} = D_j^{n-1}(\tau_i)$
- 二阶（Theorem 5.1）：$\sum_{k=0}^{2} A_k(j) s_{j+k}^{(i)} = n\sigma_i d_j$，$\sigma_i = (-1)^{n-i}\sqrt{\frac{1-\tau_i^2}{2\omega_i}}$
- 三阶：齐次三阶递推（由 Theorem 3.2 导出）

### 转换方法一：Bézier → GL（前向 + 后向递推）

前向（$V_0 = W_0$）：

$$\mathbf{V}_i = \mathbf{V}_{i-1} + \frac{n\omega_i}{2}\sum_{k=0}^{n-1} B_k^{n-1}(\tau_i)(\mathbf{W}_{k+1} - \mathbf{W}_k), \qquad i = 1,\dots,n$$

后向（$\mathbf{V}_n = \mathbf{W}_n$）：

$$\mathbf{V}_{n-i} = \mathbf{V}_{n-i+1} - \frac{n\omega_i}{2}\sum_{k=0}^{n-1} B_k^{n-1}(\tau_i)(\mathbf{W}_{n-k} - \mathbf{W}_{n-k-1})$$

使用前向递推算 $1 \le i \le \lfloor n/2 \rfloor$，后向递推算 $1 \le i \le \lfloor (n-1)/2 \rfloor$。

### 转换方法二：GL → Bézier

**整体形式（式 6.6）**：Bézier 控制点是 GL 控制点的重心组合

$$\mathbf{W}_j = \sum_{i=0}^n f_j^{(i)}\mathbf{V}_i \qquad (0 \le j \le n)$$

注意 $f_j^{(i)}$ **可能为负**（如 $n=2$：$f_1^{(0)} = f_1^{(2)} = \frac{1-\sqrt{3}}{2} < 0$，$f_1^{(1)} = \sqrt{3}$）⟹ **不是凸组合**。

**等价形式（式 6.7）**：

$$\mathbf{W}_j = \mathbf{V}_0 + \frac{2}{n}\sum_{i=1}^n s_j^{(i)}\,(\mathbf{V}_i - \mathbf{V}_{i-1}) \qquad (0 \le j \le n)$$

**方法 A（控制点递推，式 6.8 / 6.9）**：

$$\mathbf{W}_{j+1} = \mathbf{W}_j + \frac{2}{n}\sum_{i=1}^{n} D_j^{n-1}(\tau_i)(\mathbf{V}_i - \mathbf{V}_{i-1}), \qquad \mathbf{W}_0 = \mathbf{V}_0$$

$$\mathbf{W}_{n-j-1} = \mathbf{W}_{n-j} - \frac{2}{n}\sum_{i=1}^{n} D_j^{n-1}(\tau_i)(\mathbf{V}_{n-i+1} - \mathbf{V}_{n-i}), \qquad \mathbf{W}_n = \mathbf{V}_n$$

（**不需要**计算部分和 $s_j^{(i)}$。）

**方法 B（部分和递推，式 6.7 / 6.10）**：先递推求 $s_j^{(i)}$，再代入

$$\mathbf{W}_j = \mathbf{V}_0 + \frac{2}{n}\sum_{i=1}^n s_j^{(i)}(\mathbf{V}_i - \mathbf{V}_{i-1}), \qquad \mathbf{W}_{n-j} = \mathbf{V}_n - \frac{2}{n}\sum_{i=1}^n s_j^{(i)}(\mathbf{V}_{n-i+1} - \mathbf{V}_{n-i})$$

### 算法流程

```
输入：GL 控制点 V_0..V_n，Gauss-Legendre 节点 τ_i 与权重 ω_i（已知）
输出：Bézier 控制点 W_0..W_n

【方法 A：控制点递推】—— 不需要部分和
  W_0 ← V_0 ;  W_n ← V_n
  for j = 0 .. ⌊n/2⌋-1:
      W_{j+1} ← W_j + (2/n) Σ_{i=1}^n D_j^{n-1}(τ_i)(V_i - V_{i-1})     # 前向
      W_{n-j-1} ← W_{n-j} - (2/n) Σ_{i=1}^n D_j^{n-1}(τ_i)(V_{n-i+1} - V_{n-i})  # 后向
  （D_j^{n-1}(τ_i) 的值对前向与后向复用）

【方法 B：部分和递推】
  用二阶或三阶递推计算 s_j^{(i)}，仅需 1≤i≤n, 1≤j≤⌊n/2⌋（对称性）
  for j = 1 .. ⌊n/2⌋:
      W_j ← V_0 + (2/n) Σ_{i=1}^n s_j^{(i)}(V_i - V_{i-1})
      W_{n-j} ← V_n - (2/n) Σ_{i=1}^n s_j^{(i)}(V_{n-i+1} - V_{n-i})

【Bézier → GL】（式 6.4 / 6.5，前向+后向递推）
  V_0 ← W_0 ;  V_n ← W_n
  前向: V_i ← V_{i-1} + (nω_i/2) Σ_{k=0}^{n-1} B_k^{n-1}(τ_i)(W_{k+1} - W_k)
  后向: V_{n-i} ← V_{n-i+1} - (nω_i/2) Σ_{k=0}^{n-1} B_k^{n-1}(τ_i)(W_{n-k} - W_{n-k-1})
```

## 复杂度分析

- 时间复杂度：**O(n²)**
  - 对固定 $i$，部分和 $s_j^{(i)}$ 可用二阶或三阶递推在 **O(n)** 时间算完
  - 全部 $G_i^n, F_i^n$ 的 BB 系数（共 $O(n^2)$ 个）⟹ **O(n²)**，**渐近最优**（因为输出本身就有 $O(n^2)$ 个系数）
  - 两种曲线转换方法同样 **O(n²)**（利用对称性只需一半计算量）
  - **对比**：传统配点矩阵求逆为 $O(n^3)$ 且数值病态
- 空间复杂度：**O(n)**（存储一行的部分和 / 系数 + $n+1$ 个控制点）；若需要全部 $O(n^2)$ 个 BB 系数则 $O(n^2)$
- 前提假设：**精确算术、单位代价操作**（含开平方）；节点 $\tau_i$ 与权重 $\omega_i$ **已知**

## 实验与结果

- **论文性质**：**理论性工作**（作者明确说明"Our study is of a theoretical nature"）
- **主要结论**：
  1. 得到了 GL 多项式 $F_i^n$ 的 BB 形式系数的**显式公式**
  2. 部分和满足**二阶非齐次递推**与**三阶齐次递推**
  3. 用任一递推都可在**不显式求值对偶 Bernstein 多项式**的情况下，**二次时间**算出全部 BB 系数
  4. 提出**两种 GL → Bézier 转换方法**（控制点递推 / 部分和递推），**均不需要矩阵求逆**
  5. 借对称性可**从控制多边形两端同时计算**并复用标量系数
  6. 在节点与权重已知的前提下，全部方法**对曲线次数呈二次复杂度**
- **数值性质未评估**：作者明确将"所提方法的数值性质需要单独研究"列为超出本文范围（并指出对偶 Bernstein 多项式的精确求值算法本身是非平凡任务）

## 局限性

- **纯理论，无数值实验**：无误差表、无条件数分析、无与配点矩阵求逆法的精度对比曲线
- **数值稳定性未研究**：递推的累计误差、高阶（$n > 50$ 甚至 $n > 200$）下的表现完全未测。虽然避开求逆是优势，但**递推误差累积**同样是隐患
- **强前提假设**：节点 $\tau_i$ 与权重 $\omega_i$ **必须已知**。若需同时求节点，等价于求 Legendre 多项式零点，代价高昂（$O(n^2) \sim O(n^3)$，且对高阶数值不稳）
- **仅单向主打**：主要解决 GL → Bézier；Bézier → GL 虽然也给了（式 6.4/6.5），但那是"straightforward"的配角
- **未涉及曲线曲面推广**：只处理参数曲线，未推广到张量积曲面（CAD 中更常用）
- **未给出实现细节与代码**：论文摘要未提供代码链接，复现需自行实现对偶 Bernstein 求值（本身是非平凡任务）
- **部分和的高阶递推推导依赖 Theorem 3.2**，若要独立实现需一并实现一阶非齐次递推的求值

## 实现建议与开源参考

### 🥢 可行性分析：Gauss–Legendre ⟷ Bézier 无求逆转换

**技术概述**：用 Christoffel–Darboux 核建立 Bernstein ↔ Legendre 桥梁，把 BB 系数写成对偶 Bernstein 部分和，再用二/三阶递推逐行算出，最终实现 O(n²) 的双向曲线转换，全程不求逆任何矩阵。

**算法复杂度**
- 时间：O(n²)（系数计算与两种转换方法均是）
- 空间：O(n)（流式计算）或 O(n²)（存全部系数）
- 对比：传统配点矩阵求逆 O(n^3) + 病态

**实现难度**：**中**
- 数值稳定性：**较好但未验证**——
  - ✅ 优势：全程**无矩阵求逆**，避开了配点矩阵的条件数爆炸；标量系数来自平滑的数学结构
  - ⚠️ 风险点：① 二阶/三阶递推的**误差累积**（$O(n)$ 步累加，尤其高阶）；② $D_j^{n-1}(\tau_i)$ 的直接求值本身不易（论文引用专门的算法）；③ $\sigma_i = (-1)^{n-i}\sqrt{\frac{1-\tau_i^2}{2\omega_i}}$ 在 $\tau_i \to \pm 1$ 时的数值敏感
  - ⚠️ 建议：双精度 + Kahan 补偿求和；递推系数做条件数监控；与 `numpy.polynomial.legendre.leggauss` 的节点权重对齐
- 依赖项：**纯数值实现**（Python/NumPy 或 C++/Eigen 即可）；CAD 内核侧需对接 NURBS 构造器
- **工程难点**：① 实现对偶 Bernstein 多项式的可靠求值（或用本文的递推绕过）；② 高阶时的数值验证（对比配点矩阵求逆法作为真值）；③ 节点权重的来源（外部给定 vs 自行计算）

**推荐结论**：✅ **推荐实现（若涉及曲线表示转换 / 精确弧长参数化）**
- **价值点明确**：把 $O(n^3)$ + 病态求逆换成 $O(n^2)$ + 稳定递推，是纯粹的工程收益；且转换结果可作为 **GL 曲线包围盒**（Kim et al. 的 scaled convex hull ∩ Bézier 凸包）的中间件
- **验证成本低**：用 `numpy.polynomial.legendre.leggauss` 生成节点权重作为参考真值，自行实现递推并对比；同时可用「配点矩阵求逆」作为高精度真值做交叉验证
- **建议顺序**：先实现并验证 **GL → Bézier 方法 A（控制点递推，更简单、不需部分和）**，再补方法 B，最后补 Bézier → GL
- ⚠️ **注意**：务必先做**数值稳定性评估**（本文未做），特别是 $n \ge 20$ 的误差曲线
- ❌ **不建议**：若需求包含高阶曲面（张量积）转换，本文不覆盖，需自行推广

**开源参考**：
- `numpy.polynomial.legendre`：`leggauss(n)`（节点/权重参考实现）、`legval` / `legder`（Legendre 多项式与导数求值）
- `scipy.special`：`roots_legendre(n)`（高精度节点/权重）
- `scipy.interpolate`：`BPoly`（Bézier 基的多项式表示，可直接作为目标格式）
- `mpmath`：`mp.legendre` / `mp.polyroots`（高精度验证/任意精度复算）
- `sympy`：`sympy.polys.orthopolys.legendre_poly`（符号推导验证递推关系）
- **CGAL**：`CGAL::Bezier_curve_3`、`CGAL::Algebraic_kernel`（节点求根）、`CGAL::B_spline`（曲线基）
- **OpenCASCADE**：`Geom_BezierCurve`、`Geom_BSplineCurve`、`GeomConvert`（曲线转换）
- **libigl**：无直接对应（libigl 侧重网格；曲线由 CAGD 库处理）。若需在网格边上做曲线表示，可配 `igl::slice`、`igl::collocation`（配点求值）、`igl::harmonic`（调和映射）
- **OpenMesh / PMP**：无直接对应（网格曲面库，曲线表示需外部库）
- **Gmsh**：几何模型与曲线（`gmsh::Bezier`、NURBS）
- 论文代码：摘要未提供

**优先级建议**：**中**（若项目涉及 CAD 曲线/精确弧长参数化/NURBS 互转，收益直接且验证便宜；否则可暂缓）

## 与已有笔记的关系

相关笔记（已用 `ls ~/knowledge-vault/wawaicai/01-Papers/` 核对文件名）：
- [[2026/2026-12/2026-12-18-arXiv-2612.28521-Bernstein-Bezier-Gauss-Legendre-Polynomials]] — **同一篇论文的既有笔记**（嵌套目录下，2026-12-18 归档的简版；本篇为补充完整公式与算法伪码的详版）
- [[2026-03-17-Texture-Lookup-Bezier-Curve-GPU]] — Bézier 曲线求值（GPU 纹理查表），与本文的 Bernstein 基求值同源
- [[2026-10-17-2610-24425-Rectangular-Schoenberg-Whitney-Clamped-BSplines]] — B 样条（Schoenberg–Whitney 条件），是 Bézier 的推广族
- [[2026-10-26-2610-32044-Quadratic-Not-a-Knot-Spline-Interpolation]] — 三次样条插值（节点/权重视角）
- [[2026-10-19-2610-24569-Energy-Minimized-BSpline-Lofting-Closed-Contours]] — B 样条放样
- [[2026-11-24-Periodic-BSpline-Interlacing-Knots]] — 周期 B 样条的交错节点（节点理论）
- [[2026-05/2605-Explicit-Inversion-Planar-NURBS-Curves]] — 平面 NURBS 曲线的显式求逆
- [[2026-06-28/2606-07198-NURBS-Constraint-Optimization]] — NURBS 约束优化
- [[2026-12-13-CGGT-Parametric-Curve-Reconstruction]] — 参数曲线重建（曲线表示与拟合）
- [[2026-12/2026-12-20-SA2026-Precision-Controlled-Surface-Surface-Intersection-NURBS]] — NURBS 曲面求交

概念笔记：Bézier 曲线 · Gauss-Legendre 求积 · Bernstein 多项式 · 对偶基 · NURBS · 曲线转换 · 数值稳定性 · 矩阵求逆病态

## 可视化建议

1. **BB 形式示意对比图**：同一 $G_i^n$（或 $F_i^n$）在 Bernstein 基与 GL 基下的表示，画出 GL 曲线与其 Bernstein 控制多边形（说明 GL 曲线紧贴控制多边形的特性）
2. **节点/零点可视化**：$P_n$ 在 $[-1,1]$ 上的曲线 + 零点 $\tau_i$ 标记 + 权重 $\omega_i$ 的大小图（条形）
3. **部分和 $s_j^{(i)}$ 的热力图**：$i$（节点）× $j$（索引）的 $s_j^{(i)}$ 矩阵热力图，展示对称性 $s_j^{(i)} + s_{n-j}^{(n+1-i)} = n/2$ 的反对角结构
4. **递推阶数对比图**：一阶 / 二阶 / 三阶递推计算的部分和在 $n = 10, 30, 100$ 下的误差曲线（对数纵轴），展示递推误差累积趋势（本文未做，可自行验证）
5. **转换精度曲线**：GL → Bézier 的转换误差 vs 次数 $n$，对比"本文递推法"与"配点矩阵求逆法"（真值），画双线
6. **控制点递推 vs 部分和递推**：两种方法算出的 $\mathbf{W}_j$ 差异（若一致则互相印证）
7. **曲线形状对照**：$n = 2,3,5,10$ 下 GL 曲线、Bézier 曲线（转换结果）、原始 GL 表示三条曲线叠加，并画出两者的控制多边形，标出负重心系数 $f_j^{(i)} < 0$ 的位置（说明"非凸组合"）
8. **端点与切向验证图**：在 $\tau_i$ 处 GL 曲线的切向量与控制多边形边的对应关系（GL 曲线的独特性质）
9. **包围盒收紧示意**：Kim et al. 的 scaled convex hull ∩ Bézier convex hull 交集区域，作为本文转换方法的实用动机图
