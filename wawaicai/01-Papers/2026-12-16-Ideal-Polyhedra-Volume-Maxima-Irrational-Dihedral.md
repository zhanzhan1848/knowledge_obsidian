---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [双曲几何, 理想多面体, 体积最大化, 二面角, Rivin猜想, 多面体, 代数数论, arXiv, 2026-12-16]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.24904
venue: arXiv preprint (math.MG / math.CO)
source: https://arxiv.org/abs/2612.24904
---

# Volume Maxima and Irrational Dihedral Angles for Ideal Polyhedra with 8–12 Vertices

> **来源**：arXiv [2612.24904](https://arxiv.org/abs/2612.24904)（v1, 2026-12-15，27 页 4 图）
> **作者**：Nikolay Abrosimov, Vitaliy Ogarko

---

## 一、问题定义

**问题**：在 $\mathbb{H}^3$（曲率归一化为 $-1$）中，对每个 $8 \le n \le 12$，在所有 $n$ 个顶点的**凸理想多面体**（顶点位于无穷远球面 $\partial\mathbb{H}^3$）中，**体积最大**的是哪一个（至多同构意义下唯一）？

**推广版本（更强）**：允许 $S^2$ 上 $n$ 个标签的**任意三角剖分**，顶点映到无穷远球面，测其**有向代数体积** —— 允许折叠、自交、重合顶点。

> **为何重要**：理想多面体是 $\mathbb{H}^3$ 中多面体/镶嵌/配边理论的基本构件（Schläfli 符号、体积猜想、Rivin 有理角猜想）。这类问题的解决往往同时推进多个猜想。

---

## 二、核心结果

### 2.1 五个定理（体积最大元）

| $n$ | 组合类型 | 体积 | 备注 |
|---|---|---|---|
| **8** | **snub disphenoid**（$J_{84}$） | 与 Rivin 表 1 的 6.488469 一致 | 十八个二面角全部与 $\pi$ 无理 |
| **9** | **triaugmented triangular prism**（$J_{51}$） | $> 8v_3$ | 纵棱二面角 $\frac{\pi}{2}+\arccos\frac{3}{4}$，无理 |
| **10** | **gyroelongated square bipyramid**（$J_{17}$） | $> 9.8$（其他剖分 $|V| < 9.8$） | Guo 的实现 |
| **11** | **edge-contracted icosahedron** | $11.4492897426 < V_{11} < 11.4492897983$ | **二十七个二面角全部无理** |
| **12** | **regular ideal icosahedron** | $V_{12} = 5\Lambda(\tfrac{2\pi}{5}) + 25\Lambda(\tfrac{\pi}{5}) \approx 13.5296281985$ | Rivin 推论已给出该型最大性 |

其中 $\Lambda(t) = -\int_0^t \log|2\sin s|\,ds$，$v_3 = 3\Lambda(\pi/3)$（正理想四面体体积），$G = 2\Lambda(\pi/4)$（Catalan 常数）。

### 2.2 Rivin 有理角猜想的反例

**Rivin 的 Rational Angle Conjecture**：对固定可实现三角剖分，体积最大处的二面角应为 $\pi$ 的有理倍数。

**本文证明其为假**：

| $n$ | 反例 | 论证 |
|---|---|---|
| **8** | 全部十八个角与 $\pi$ 无理 | Theorem 1；$\theta = \arccos(u/2)$，$u = \frac{\sqrt{13}-3}{2}$ |
| **11** | 全部二十七个角与 $\pi$ 无理 | 坐标域中**模 173 约化**，坐标域次数 14 |

**并证明**：三角剖分反例**至少需要八个顶点**（即使允许平坦对角线）。

### 2.3 已有反例的推导

Guo 的结果已隐含两个反例（无需跨组合类型比较）：

- **$J_{51}$（三棱柱增锥）**：纵棱角 $=\frac{\pi}{2}+\arccos\frac{3}{4}$。若此角为 $\pi$ 的有理倍数，则 $\frac{3}{2}$ 必为代数整数 —— 矛盾。
- **$J_{17}$（陀螺延长正方双锥）**：侧棱角 $=\pi - \alpha_4$，其中 $2\cos\alpha_4 = \sqrt{2}-1$。共轭根 $-\sqrt{2}-1 \notin [-2,2]$，与「单位根之和的逆」不可能。

### 2.4 Doyle–Ellison Volume Max 猜想

对所有**素数 6-net**、顶点数 $\le 10$，证明了凸等边理想实现最大化代数体积。

---

## 三、技术方案

### 3.1 约定

- **理想圈（ideal cycle）**：$S^2$ 的有向单纯三角剖分 + 到 $\partial\mathbb{H}^3$ 的顶点赋值
- 面拉直后从公共锥点锥出；**有向四面体体积之和 $V$ 与锥点选择无关**
- 重复顶点的四面体贡献零
- 凸边界定向为 $V > 0$

### 3.2 核心技术优势（与欧氏问题对比）

| | 欧氏问题 | 理想（双曲）问题 |
|---|---|---|
| 体积计算 | 需处理沿共享边的**兼容性条件**（两面独立指定的角可能给出不同的边长） | 顶点送到无穷远后，体积计算**归约为对圆盘上三角形求和** |
| 边长冲突 | Hoehner 对 14 顶点讨论过此障碍 | **不存在此障碍** |
| 凹性 | — | 每个正定向四面体体积是其角的**严格凹函数** |

### 3.3 十一顶点情形

- 构造：收缩正二十面体的一条边所得图
- 角度无理性证明：在**次数 14 的坐标域**中**模 173 约化**，覆盖全部 27 条棱

---

## 四、算法复杂度与实现难度

| 项 | 评估 |
|---|---|
| **算法复杂度** | 穷举所有三角剖分（$n=8..12$）+ 代数数论检验。枚举量随 $n$ **超指数增长**（12 个标签上的三角剖分数已达千万级），每个剖分需算术体积 + 二面角判定 |
| **实现难度** | **极高**。需要：理想多面体几何、Schläfli 符号运算、实代数数域算术、模素数约化、刚性理论 |
| **数值稳定性** | 论文用**严格区间**给出 $V_{11}$ 的界（$11.4492897426 < V_{11} < 11.4492897983$），说明作者用**区间算术 / 符号认证**而非浮点 |
| **依赖项** | 无（理论）；可用 SageMath / Mathematica / Arb（球体域） |
| **可复现性** | 高（27 页 4 图，模 173 约化可独立验证） |

---

## 五、局限性

- 仅覆盖 $8 \le n \le 12$；更大顶点数因组合型爆炸而未解决
- 角度无理性证明依赖特定素数模约化，**推广到更大 $n$ 尚无通用方法**
- 纯理论，**无几何处理管线可直接应用**

---

## 六、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 关注 **Rivin 有理角猜想被推翻** | 若涉及双曲镶嵌 / 理想多面体生成，**不能再假设二面角为 $\pi$ 的有理倍数** |
| **P1** | 借鉴「**区间算术 / 符号认证**」代替浮点验证 | 几何工具链中，$n=11$ 顶点的体积验证精度需达 $10^{-8}$ —— 浮点不可靠 |
| **P1** | 若做双曲几何（渐屈面、多面体镶嵌），注意 **$J_{84}$（snub disphenoid）是 8 顶点最大体** | 可作为标准测试用例 |
| **P2** | 借鉴「**更大问题空间里的最大体通常不在凸包上**」的洞察 | 提示：几何优化中不要预设「凸」假设 |

---

## 七、相关笔记

- [[2026-12-16-Parameterized-Tractability-k-Steiner-Tree]]
- [[2026-12-15-Twelve-Pairwise-Adjacent-Faces-Chirotope-Proof]]
- [[2026-12-15-Flood-Complex-Sharper-Guarantees]]

---

## 八、原文摘录

```
For each 8 <= n <= 12 we determine, up to isometry, the ideal polyhedron of
greatest volume among all convex ideal polyhedra with n vertices in
hyperbolic three-space.

For n = 8 and n = 11 every dihedral angle is an irrational multiple of pi.
In the eleven-vertex case we prove this for all twenty-seven edges by
reduction modulo 173 in a coordinate field of degree fourteen.

We show that a triangulated counterexample has at least eight vertices, even
if flat diagonals are allowed.
```
