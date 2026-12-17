---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [几何处理, 参数化, 有理参数化, CAD, 摆动曲面, 旋转曲面, 代数几何, 双有理, 循环覆盖, NURBS, arXiv, 2026-12-17]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.27037
venue: arXiv preprint (math.AG) — MSC 14E08, 14Q10, 68W30
source: https://arxiv.org/abs/2612.27037
authors: Ananyo Dan, Miroslav Lávička, Juan Rafael Sendra, Jan Vršek
affiliation: CUNEF Universidad (Madrid) / University of West Bohemia in Pilsen
---

# Rationality criteria and Parametrizations of Swung Surfaces

> **来源**：arXiv [2612.27037](https://arxiv.org/abs/2612.27037)（v1, 2026-12-16 17:43 UTC, math.AG）
> **作者**：Ananyo Dan, Juan Rafael Sendra (CUNEF Universidad, Madrid), Miroslav Lávička, Jan Vršek (University of West Bohemia, Plzeň)
> **关键词**：swung surfaces, surfaces of revolution, rational parametrization, rationality, cyclic covers, product-quotient surfaces, CAGD
> **MSC**：14E08, 14Q10, 68W30（次：14J26, 14E20, 14B05, 65D17）

---

## 一、问题定义

**摆动曲面（swung surface）**是由两条平面代数曲线生成的曲面 —— 一条**轮廓线（profile）** $P$ 和一条**轨迹线（trajectory）** $T$ —— 就像旋转曲面由轮廓 + 圆生成。

代数定义（Zariski 闭包）：

$$\sigma: \mathbb{A}^2 \times \mathbb{A}^2 \to \mathbb{A}^3, \qquad \sigma([x_1,x_2],[y_1,y_2]) = [y_1x_1,\ y_2x_1,\ x_2] = [x,y,z]$$

**若** $P, T$ 有有理参数化 $(p_1,p_2)$ 与 $(q_1,q_2)$，**则**

$$(p_1q_1,\ p_1q_2,\ p_2)$$

**就是 $S$ 的有理参数化**。

### 核心问题

> 给定 $P$ 与 $T$，**判定 $S$ 是否为有理曲面**；若是，**从生成数据计算出有理参数化**。

### 为什么重要（CAGD 视角）

- 摆动曲面是 **CAD 中的经典构造**（Woodward 引入），**属于标准 NURBS 工具箱**
- 有理参数化是 NURBS 的自然格式；**等几何分析（IGA）直接用同一有理参数化做数值仿真**
- 因此有理摆动曲面**无需近似**即可接入 CAD/CAE 管线
- 反之，若**提前知道不存在有理参数化**，设计师就知道必须改用**根式参数化**（radical parametrization）或**分段有理近似**

### 直觉的陷阱

人们容易以为"$S$ 有理 $\iff$ $P$ 与 $T$ 都有理"。

- **右推左成立**（Lemma 3.1）：$P,T$ 有理 $\Rightarrow S$ 有理
- **左推右不成立**：存在 $S$ 有理但 $T$ **亏格为正**（genus > 0）的情况

**同一个轨迹曲线，按轮廓线的分支结构不同，可以给出有理或非有理两种摆动曲面**。

---

## 二、核心贡献

### 2.1 结构归约

设 $n$ 为兼容对称性的最大阶，约化曲线：

$$P_{\mathrm{red}} = P/\mathbb{Z}_n, \qquad T_{\mathrm{red}} = T/\mathbb{Z}_n$$

**定理 3.9 / 引理 3.12**：$S$ 双有理于商曲面 $(P\times T)/\mathbb{Z}_n$（对角作用 $\mathbb{Z}_n$），而 $S/\mathbb{Z}_n$ 双有理于 $P_{\mathrm{red}} \times T_{\mathrm{red}}$。

**推论 3.11**：$P_{\mathrm{red}}$ 与 $T_{\mathrm{red}}$ 的有理性是 $S$ 有理性的**必要条件**。

**引理 3.14 / 定理 3.15**：当该条件成立时，$P_{\mathrm{red}}, T_{\mathrm{red}}$ 的有理参数化确定两个一元多项式 $p(s), q(t)$（所有根重数 $\leq n-1$），使得

$$S \text{ 与曲面 } \{w^n = p(s)q(t)\}$$

之间存在**显式双有理映射**。

> **这就是归约**：两个平面曲线生成曲面的有理性，归结为**循环覆盖 $P \to P_{\mathrm{red}}$ 与 $T \to T_{\mathrm{red}}$ 的分支数据**问题。

### 2.2 有理性判据（核心定理）

设兼容对称性阶为 $n \geq 2$，约化曲线有理，$\ell_1, \ell_2$ 为两个覆盖的分支点数：

| 条件 | 结论 |
|---|---|
| **(1)** $\min(\ell_1, \ell_2) \leq 2$ | $S$ **有理**。可从 $P_{\mathrm{red}}, T_{\mathrm{red}}$ 的参数化 + 一个 **Möbius 变换 + Bézout 恒等式**显式构造有理参数化。**对另一条生成曲线的亏格无任何限制**（可任意大） |
| **(2)** $\ell_1, \ell_2 \geq 4$ | $S$ **非有理**。且 $S$ 的光滑模型的**第二 plurigenus 有下界**：$\geq (\ell_1 - 3)(\ell_2 - 3)$ |
| **(3)** $\min(\ell_1, \ell_2) = 3$ | **两种行为都可能出现**。论文给出一个 $\ell_1 = \ell_2 = 3$ 的**有理曲面族**的显式参数化 |

### 2.3 双有理性的精确定理（定理 3.4）

$\sigma$ 限制在 $P \times T$ 上**不是双有理的** $\iff$ 轨迹线在

$$[y_1,y_2] \mapsto [\zeta y_1, \zeta y_2]$$

下不变，**且**轮廓线在

$$[x_1,x_2] \mapsto [\zeta^{-1}x_1, x_2]$$

下不变，其中 $\zeta$ 是 $n$ 次本原单位根。

> **唯一涉及实对称的情形是 $n = 2$**（轴对称轮廓 + 中心对称轨迹）—— 备注 3.5。这在几何设计中**极为常见**。

### 2.4 算法化流程

给定 $P, T$ 的隐式方程，算法要么**构造有理参数化**，要么**证明非有理性**（除 $\ell = 3$ 边界情形）：

```
1. 求对称性阶 n
   ← 轨迹线非零齐次分量的次数（引理 3.3）
   ← 轮廓线方程中 x1 的指数
2. 构造约化曲线 P_red, T_red（显式单项式映射，示例 3.8）
3. 用标准有理曲线算法参数化 P_red, T_red
4. 由 p, q 的根重数（模 n）确定分支数 ℓ1, ℓ2
5. 应用判据 (1)/(2)/(3)
6. 若有理 → 用 Möbius 变换 + Bézout 恒等式显式构造参数化
```

---

## 三、理论支撑：非有理性的证明机制

由 **Castelnuovo 有理性判据**：光滑射影曲面有理 $\iff$ 不正则度与第二 plurigenus 皆为零。此处正则度消失，故须用**双典范型（bicanonical forms）**检测。

> **证明链条**：
> 1. 考虑商曲面 $X = (C \times D)/\mathbb{Z}_n$（$C, D$ 为对应循环覆盖的光滑模型）
> 2. $X$ 是带**循环商奇点**的正规曲面，奇点类型由分支数据**显式**确定（命题 5.3）
> 3. 用**环面（toric）解奇点**，建立 $C \times D$ 上不变 pluricanonical 型能延拓过例外因子的判据（命题 5.6）
> 4. 结合 pluricanonical 型的**特征空间分解**与 **Chevalley–Weil 公式**（定理 5.8），在 $\ell_1, \ell_2 \geq 4$ 时构造出足够多的双典范型于解上 → **证明非有理**

**方法论**：有理性结论是**构造性的**（依赖指数算术）；非有理性结论需要**更几何的方法**（依赖双有理不变量）。

---

## 四、示例：超二次曲面（Superquadrics）

超二次曲面由两条平面曲线的**球面乘积**构造 —— **正是摆动构造**。以超椭圆 $y_1^4 + y_2^4 = 1$ 为轨迹（亏格 3，兼容对称性阶 4，$\zeta = i$）：

| 轮廓线 | 生成的摆动曲面 | 分支数 | 结论 |
|---|---|---|---|
| $x_2 = x_1^4$ | $z = x^4 + y^4$ | $\ell_1 = 2$ | **有理**（尽管轨迹亏格为正）—— 判据 (1) |
| $x_1^4 + x_2^4 = 1$ | 超椭球 $x^4+y^4+z^4=1$ | $\ell_1 = \ell_2 = 4$ | **非有理**（其射影闭包是光滑四次曲面，即 **K3 曲面**）—— 判据 (2) |

> **这是全文最漂亮的结果**：同一条轨迹曲线，仅因轮廓线的分支结构不同，就分别给出有理与非有理曲面 —— 完全由判据预测。

---

## 五、算法复杂度与可实现性

| 项 | 评估 |
|---|---|
| **时间复杂度** | 主导开销在**代数运算**：隐式消元求约化曲线、gcd 与因式分解求分支数、多项式幂根求有理参数化。属**多项式时间**（符号代数层面），但常数因子大 |
| **空间复杂度** | 与输入曲线复杂度（次数）多项式相关 |
| **数值稳定性** | ⚠️ **主要风险**：分支点数 $\ell$ 由**根的重数模 $n$** 决定 —— 重根判定在数值上是**病态的**（小扰动即改变重数）。**必须用符号方法（exact arithmetic / resultant / subresultant）而非浮点** |
| **依赖项** | **SageMath / Mathematica / Maple**（多项式环运算、精确 gcd、隐式化）。论文风格属于**符号计算 + 代数几何**，不是纯数值几何库 |
| **实数域** | ⚠️ **重要限制**：全文在 $\mathbb{C}$ 上工作。$\mathbb{R}$ 上的问题**特别困难**（当 $\sigma$ 非双有理时，见备注 3.2）—— **实有理性超出本文范围** |

---

## 六、实现难度评估

| 项 | 评估 |
|---|---|
| **算法复杂度** | **高（理论门槛）**。需要：代数几何基础（双有理映射、循环覆盖、商奇异、pluricanonical 型、Chevalley–Weil 公式）。**不是**几何处理工程师的日常工具链 |
| **数值稳定性** | **必须符号计算**。分支点计数是重根问题，浮点不可靠 |
| **依赖项** | SageMath / Mathematica / Maple + 隐式化（$\mu$-basis）库 |
| **落地路径** | 不建议直接实现。可**将其作为"有理参数化存在性"的判定器**嵌入 CAD 管线：输入轮廓/轨迹 → 输出「有理 / 非有理」+ 非有理时的**几何障碍说明** |

---

## 七、局限性

1. **只在 $\mathbb{C}$ 上成立** —— 实有理性（CAGD 真正关心的）**未解决**。这是最大的实用性缺口
2. **边界情形 $\ell = 3$ 未完全解决** —— 只给出一个有理族，非有理性的情形需另行处理
3. **不覆盖一般代数曲面的有理参数化** —— 只针对摆动构造这一特定结构（这是优点也是局限）
4. **数值实现缺失** —— 全文是理论 + 少量示例，**没有软件实现与性能基准**
5. **与 $\mu$-basis 隐式化方法的关系**未充分展开 —— 论文提到基于 $\mu$-basis 的隐式化是相关工作，但未做对比

---

## 八、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 若管线涉及**摆动/旋转曲面的 CAD 建模**，引入「**先判定有理性，再选参数化方案**」的流程 | 避免在**根本不存在有理参数化**的曲面上反复尝试 NURBS 拟合。这是一条**零成本的前置检查** |
| **P0** | 采纳「**分支数据判据**」的思路 | 分支点数 $\ell$ 是决定有理性的**唯一相关量**。这提示：在更一般的参数化问题中，寻找**不变量级别的判据**比试算法更可靠 |
| **P1** | 关注「**有理 ⊥ 非有理**」二分的实用价值 | 论文的价值不只在参数化，更在**给出几何障碍的精确描述**（$p_2 \geq (\ell_1-3)(\ell_2-3)$）。这与 PNFSurf「强凸+唯一极小」、Spectral Frame Fields「放弃追单个特征函数」是同一趋势：**用可证明的结构换掉盲目优化** |
| **P1** | 注意「**$n=2$ 是唯一涉及实对称的情形**」 | 轴对称轮廓 + 中心对称轨迹在设计中极常见 → 这是**最可能踩坑**的实际配置，应优先测试 |
| **P2** | 跟踪实数域推广 | 若后续出现 $\mathbb{R}$ 上的判据，将显著提升 CAGD 实用价值 |

---

## 九、相关笔记

- [[2026-12-16-Conditioning-Aware-Surface-Parameterization]] —— 谱几何下的参数化条件数
- [[2026-12-16-Cone-Construction-Global-Seamless-Conformal]] —— 曲面构造与保形映射
- [[2026-12-15-Ideal-Polyhedra-Volume-Maxima-Irrational-Dihedral]] —— 同为代数几何 / 体积极值理论
- [[2026-12-16-Parameterized-Tractability-k-Steiner-Tree]]

---

## 十、原文摘录

```
We show that this happens precisely when the profile and the trajectory have
compatible cyclic symmetries, a phenomenon that is common in design practice.

If one of them has at most two branch points, the surface is rational, even when
the other generating curve has positive genus, and we give an explicit parametrization.

Based on cyclic quotient singularities and the extension of pluricanonical forms,
we show that if both have at least four branch points, the surface is not rational.

The only case involving real symmetries occurs when n=2, corresponding to an axially
symmetric profile and a centrally symmetric trajectory.

Throughout the paper, we work over C. The corresponding problem over R, which is
particularly relevant in computer-aided geometric design, involves additional
difficulties... Nevertheless, real rationality lies beyond the scope of the present work.
```
