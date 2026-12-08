---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, fluid-rendering, shallow-water, exner, bedload, riemann-solver, morphodynamics, numerical-method]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.11443
---

# A Hierarchical Linearised Riemann Solver for the Shallow-Water–Exner Equations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A hierarchical linearised Riemann solver for the shallow-water–Exner equations |
| **作者** | Annunziato Siviglia (TU Delft / Lagrange) |
| **发表** | arXiv 2612.11443v1 · 2026-12-07 · physics.flu-dyn |
| **链接** | [原文](https://arxiv.org/abs/2612.11443) |
| **DOI** | — |
| **代码** | 未提供 |

---

## 核心贡献

> 面向**推移质形态动力学 (bedload morphodynamics)** 的浅水-Exner 方程组，提出一个**分层线性化 Riemann 求解器**：先解固定床浅水 Riemann 问题选线性化中心态，再解全耦合系统的线性 Riemann 问题；构造 **path-conservative 通量** 并以 flux 形式精确求值，保证**水与泥沙守恒到机器精度**。

1. **分层线性化**：利用水动力波速与形态动力学波速的**层级关系**，在每个界面先求解固定床浅水 Riemann 问题，得到用于线性化全耦合系统的状态 $U^*$。
2. **Path-conservative 通量精确求值**：从线性 Riemann 问题的中间态出发构造通量扰动，通量形式求值 → **守恒到机器精度**；配合 hydrostatic reconstruction 保持**静水 (lake at rest)** 性质。
3. **通用泥沙输运闭合**：支持一般形式的 bedload 闭合律（含阈值型公式）；泥沙输运为零时**自动退化为固定床浅水求解器**。
4. **性能与精度兼顾**：一阶/二阶精度，在亚临界/跨临界/超临界工况基准上与 Dumbser–Osher–Toro (DOT) 求解器相当，二维光滑基准上**床面高程精度相同但计算时间减少约 40%**。

---

## 技术方案

### 核心思想

浅水-Exner 方程组耦合了水动力学（浅水方程）与形态动力学（Exner 泥沙输运方程）：

$$\partial_t h + \partial_x (hu) = 0$$
$$\partial_t (hu) + \partial_x (hu^2 + \tfrac{1}{2}gh^2) = -g h z_b,$$
$$\partial_t z_b + \partial_x q_b = 0$$

全耦合系统的特征波速是水动力波速与形态动力学波速的混合，直接构造 Riemann 求解器困难。本文提出**分层（hierarchical）**策略：

**第一步 —— 固定床浅水 Riemann 问题**：在每个界面解标准浅水 Riemann 问题，得到通量 $F(U^*) = F_h(U^*) + F_m(U^*)$，其中 $F_h$ 为水动力通量、$F_m$ 为泥沙通量，$U^*$ 为固定床中心态。

**第二步 —— 全耦合线性 Riemann 问题**：以 $U^*$ 为中心态线性化全耦合系统，只用其**特征值**求解线性 Riemann 问题，得到中间态与波幅。

**第三步 —— 通量构造**：从线性解的中间态出发构造 path-conservative 通量扰动，并以 flux 形式精确求值：

$$F(U_L, U_R) = F_h(U^*) + F_m(U^*) + \tilde{F}(U_L, U_R; U^*)$$

其中 $\tilde{F}$ 沿由 $U_L$ 到 $U_R$ 的路径积分，保证任意路径都守恒。

**性质**：
- 与 hydrostatic reconstruction 结合 → 保持静水（lake at rest）解
- 支持任意 bedload 闭合律（含阈值公式）
- 泥沙输运项为零时 $\Rightarrow$ 精确退化为固定床浅水求解器

### 关键技术

| 技术 | 说明 |
|------|------|
| **分层线性化** | 先固定床、后全耦合，绕开耦合特征场的复杂性 |
| **线性 Riemann 问题求解** | 仅用线性化系统的特征值 |
| **Path-conservative 通量** | 沿路径积分构造，任意路径守恒 |
| **Hydrostatic reconstruction** | 保持静水性质 |
| **通用 bedload 闭合** | 含阈值型公式 |
| **退化一致性** | 泥沙项为 0 时退化为浅水求解器 |

---

## 公式

```math
% 浅水-Exner 方程组
\partial_t h + \partial_x(hu) = 0
\partial_t(hu) + \partial_x\left(hu^2 + \tfrac{1}{2}gh^2\right) = -g h z_b
\partial_t z_b + \partial_x q_b = 0

% 分层线性化通量
F(U_L, U_R) = F_h(U^*) + F_m(U^*) + \tilde{F}(U_L, U_R;\ U^*)

% U^*: 固定床浅水 Riemann 问题的中心态（由水动力波速层级选出的线性化中心）
```

---

## 实验结论

- **基准工况**：一维与二维；覆盖 **subcritical / transcritical / supercritical** 流动；含 **dam break**（溃坝）、**erosion of a bump**（冲刷土丘）、**migration of a conical dune**（锥形沙丘迁移）
- **基线**：Dumbser–Osher–Toro (DOT) 求解器
- **结果**：
  - 精度与 DOT 相当
  - 二维光滑基准上：**二阶精度的床面高程精度相同，但比最快的 DOT 实现少约 40% 计算时间**
  - 二维基准上，DOT 的床面高程精度以**二阶**达到同等水平，计算时间约减少 40%

---

## 局限性

- 泥沙输运闭合律为**经验性**，不同闭合（如 Meyer-Peter-Müller 类）的系数会显著影响结果；文中支持"一般 bedload 闭合"但未系统比较不同闭合的敏感性
- 线性化引入的耗散/精度损失与床面波陡度相关，强冲刷（陡峭沙坑）工况的稳健性需另行验证
- 未涉及多相/湍流/破碎波等渲染关注的现象
- 未给出 GPU 并行化设计

---

## 相关工作

- [[2026-12-08-Allery-Fernandez-Liberge-Operator-Inference-ROM-Two-Phase-Free-Surface]] — 水波降阶模型
- [[2026-12-08-Liu-McWilliams-AlShehhi-Eulerian-Doppler-Wave-Current-Model]] — 波-流耦合能量守恒
- [[2026-12-08-Hou-Li-Wang-Two-Layer-Water-Waves-Figure-Eights]] — 双层水波
- Dumbser & Osher (2003) — DOT 求解器
- Audusse et al. (2004) — hydrostatic reconstruction

---

## 实现建议

- **实现难度**: 中高 —— 需要浅水-Exner 的有限体积离散、通量分解与 path-conservative 构造、特征值求解
- **预期性能**: 相比 DOT 节省约 40% 计算时间（2D 光滑基准）；一阶/二阶精度可选
- **适用场景**:
  - ✅ **河床/海岸形态演化模拟**：沙丘迁移、冲淤、溃坝洪水后的地形变化 —— 这是做**沙滩/河床侵蚀渲染**的物理基础
  - ✅ **浅水特效网格生成**：为水体渲染提供随时间演化的地形（河床、滩涂）
  - ✅ **与浅水渲染器耦合**：浅水方程的解本身驱动水面渲染的顶点位移
  - ⚠️ **海洋波浪**：不适用于风浪/破碎波（缺湍流、频散、破碎）
  - ❌ **实时**：有限体积 + 特征求解的实时性需额外工作

### 对本领域的启示

1. **形态动力学是"地形动画"的物理基础**：做沙滩侵蚀/河床淤积的可视化，需要 Exner 型方程，而本文提供了稳健且守恒的求解器。
2. **path-conservative 通量 + 分层线性化**这套思路可迁移到**多相流界面**（水-气界面）的守恒离散。
3. 若目标是做"侵蚀驱动的地形网格 + 流体渲染"，可行的组合是：本文求解器 → 床面高程场 → 与水面解一起驱动等值面提取 → 实时水面着色。
