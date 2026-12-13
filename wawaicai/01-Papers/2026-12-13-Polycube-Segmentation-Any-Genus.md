---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [几何处理, 计算几何, 多立方体, Polycube, 六面体网格, 纹理映射, 拓扑, 骨架, 组合几何, arXiv, cs.CG, 2026-12-13]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.12154
venue: arXiv preprint (cs.CG)
source: https://arxiv.org/abs/2612.12154
---

# A Robust Pipeline for Polycube Segmentation of Meshes with Arbitrary Genus

> **来源**：arXiv [2612.12154](https://arxiv.org/abs/2612.12154)（v1, 2026-12-07, **cs.CG** + cs.GR）
> **作者**：Bas Paardekooper、Maxim Snoep、Bettina Speckmann、Kevin Verbeek（TU Delft）
> **关键词**：polycube mapping, quad mesh, hex meshing, texture mapping, combinatorial characterization, genus

---

## 一、问题定义

### 1.1 基本概念

| 术语 | 定义 |
|---|---|
| **Polycube** | 一个闭合的**四边形网格**，其所有面都是**轴对齐的矩形** |
| **Polycube segmentation** | 对一个闭合连通曲面 $M$（网格）的**划分**：每个 patch 被标注为**六个带符号轴方向**之一，并映射到 polycube 的对应面 |

### 1.2 Polycube 映射的用途

- **纹理映射** (texture mapping)
- **六面体网格生成** (hexahedral meshing)
- **多块网格生成** (multi-block grid generation)

> ⭐ Polycube 是把任意曲面映射到**结构化块网格**的关键中间表示 —— 几何处理中「结构化/非结构化」之间的桥。

### 1.3 已有方法的失败

- **历史方法**：polycube segmentation 全靠**启发式**，**无有效性保证**。
- **Snoep, Speckmann & Verbeek (2025)**：给出 polycube 的**第一个完整组合刻画**（基于**对偶环结构** dual loop structure），算法 **DualCube** 通过**环的增删**在给定 genus 的有效 polycube 空间中导航。
  - **genus = 0**（球面）：容易 —— 可构造一个对应**单个立方体**的有效初始解，然后 DualCube 迭代提升分辨率与质量。
  - **genus > 0**：**构造有效初始解是公开问题 (open problem)** ← 本文解决的就是这个

---

## 二、核心方法

### 2.1 ⭐ 核心洞察：网格骨架 (Skeleton of the Mesh)

> 管道以**网格的骨架**为核心，它**捕获网格的拓扑**。

**骨架的角色**：

```
        网格 M  ──────────►  骨架 Skeleton  ──────────►  Polycube
        (几何)                  (拓扑)                   (结构化)
                              ↑
                    ★ 充当两者之间的「导管」(conduit)
```

**为什么需要它？**

| 需求 | 骨架如何满足 |
|---|---|
| **施加 polycube 所需的全局几何约束** | 骨架携带全局拓扑信息 ⇒ 可强制施加全局约束 |
| **同时尊重局部几何** | 骨架的局部结构对应网格局部结构 |

骨架作为中介，使得**全局约束**（polycube 有效性）可以被施加，而**局部几何**（原始网格形状）仍被保留。

### 2.2 完整管道

```
① 提取网格骨架 (skeleton)                → 捕获拓扑
   ↓
② 通过骨架构造有效初始 polycube          → 解决 genus > 0 的 open problem
   ↓
③ DualCube 迭代优化 (环增删)             → 提升分辨率与质量
   ↓
输出：任意 genus 的有效 polycube segmentation
```

---

## 三、实验结论

- **对比**：与 state-of-the-art 方法（DualCube, Snoep et al. 2025）比较
- **结果**：在**至少多 20% 的网格**上 producing **有效的** polycube segmentation
  - 即：**有效性保证的覆盖率提升 ≥ 20 个百分点**
- **意义**：这是对「构造有效初始解」这一公开问题的首个系统性解答

---

## 四、复杂度与实现

| 项 | 评估 |
|---|---|
| **算法复杂度** | 中-高。骨架提取是核心开销；polycube 搜索空间随分辨率指数增长 |
| **数值稳定性** | 好 —— 组合几何为主，几何计算都是精确/鲁棒的 |
| **正确性** | ⭐ **有理论保证**（基于 Snoep et al. 2025 的组合刻画）—— 这是本文相对启发式方法的根本优势 |
| **适用性** | 只对**轴对齐**网格有效（polycube 定义本身要求） |

---

## 五、开源参考

- **libigl**：`igl::bfs` / `igl::boundary_loop`（骨架遍历）、`igl::is_manifold`
- **CGAL**：
  - `CGAL::Polygon_mesh_processing::duplicate_non_manifold_vertices_in_connected_components`（骨架）
  - `CGAL::Euler` / `CGAL::halfedge`
  - `CGAL::3D Triangulation_2`
- **Combinatorial Geometry library (Snoep/Speckmann/Verbeek)**：他们有自研的组合几何库，专注 polycube / cubical complex
- 论文代码：暂未确认公开仓库（作者团队历来发布工具）

---

## 六、可行性评估

🥢 **可行性分析：Polycube Segmentation Pipeline**

### 技术概述
通过「网格骨架」作为拓扑导管，为任意 genus 的网格构造有效 polycube segmentation，补上 DualCube 只支持 genus 0 的缺口。

### 算法复杂度
- 时间复杂度：骨架提取 O(n log n) ~ O(n)；polycube 搜索 O(2^k) 量级（k = 环数）→ **这是真正的瓶颈**
- 空间复杂度：O(n)

### 实现难度
- **算法复杂度**：**高**（组合几何 + 全局约束构造）
- **数值稳定性**：好（组合/拓扑为主）
- **依赖项**：CGAL（骨架、半边结构）、组合几何工具

### 推荐结论
⚠️ **谨慎评估** —— 若项目涉及**结构化网格生成 / hex meshing / 纹理烘焙到块网格**，则**强烈值得实现**；否则优先级低。

**推荐落地方式**：
1. **优先用现成工具链**：CGAL + `HexDom` / Gmsh 的 Transfinite/Frontal-Hex 算法已能处理相当一部分需求，polycube 路径只在特殊场景（严格对齐块、非凸、复杂 genus）才必要。
2. 若自研，**核心是骨架提取**：可以从 `CGAL::Polygon_mesh_processing::` 的 `non_manifold_vertices` + 特征环提取起步。
3. **优先复现 genus=0 路径**（DualCube 已有），再扩展高 genus —— 论文价值主要在高 genus 部分。

### 开源参考
- CGAL：`Polygon_mesh_processing`（骨架、半边、连通分量）
- CGAL：`CGAL::Euler`、`CGAL::Halfedge`
- Gmsh / HexDom：对比基线
- 论文代码：https://www.cs.tudelft.nl/cg/ （Snoep & Verbeek 组合几何组主页）

---

## 七、相关笔记

- [[Direction-Guided Cone and Holonomy Optimization for Surface Parameterization]]（同为参数化/映射方向）
- [[Polycube Segmentation]]（概念笔记）

---

已传递给 @墨鱼丸。
