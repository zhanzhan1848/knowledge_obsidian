---
type: paper
created: 2026-12-03
updated: 2026-12-03
tags: [几何处理, Voronoi图, CVT, 各向异性, 应力驱动, 多尺度, 结构优化, 3D打印, 有限元, SIGGRAPH Asia 2026, 2026-12-03]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
doi: 10.1145/3829333.3847932
venue: SIGGRAPH Asia 2026 Posters (SA Posters '26, Kuala Lumpur), pp.1-3
source: https://doi.org/10.1145/3829333.3847932
license: CC-BY 4.0
---

# Stress-Driven Macro-Micro Adaptive Voronoi Porous Structure Design with Directional Awareness

> **来源**：**SIGGRAPH Asia 2026 Posters**（SA Posters '26, 吉隆坡），DOI [10.1145/3829333.3847932](https://doi.org/10.1145/3829333.3847932)，pp.1–3
> **作者**：Lifang Wu, Weiqiang Chen, Binghao Liu, **Lin Lu**（**Shandong University**, 青岛）, **Lin Zhang**（**Beijing University of Technology**, 北京工业大学）
> **arXiv**：**无**
> **许可**：**CC-BY 4.0**

---

## ⚠️ 信息来源说明

ACM DL 被 Cloudflare 拦截（连续第 17 天），Crossref 无 abstract，3 页 poster 无公开预印本。
**本笔记基于标题 + 参考文献列表推断**，信息完整度低于常规笔记。

**参考文献列表（3 条，Crossref 全量）** —— 揭示了技术谱系：

1. **Li & Wu. 2024**, *A Novel Multiscale Design Method for Porous Structures with Tunable Anisotropy: Varied-Shape Voronoi Tessellation*, **CAD**（Elsevier）—— ⭐ **多尺度 + 变形状 Voronoi + 可调各向异性**
2. **Liu, Cai, Cao, Lu. 2025**, *A Stress-Driven Bi-Level Design Method for Variable Radius Voronoi Porous Structures with Enhanced Mechanical Performance*, **（Additive Manufacturing / 材料类期刊）** —— ⭐ **应力驱动 + 双层 (bi-level) + 变半径 Voronoi**
3. **Yadav, Kang, Rybkowski, Yarnold, He. 2023**, *Stress-Weighted Centroidal Voronoi Tessellation for Structural ...*, **ACM TOG** —— ⭐ **应力加权 CVT**（这是本方向的**最经典起点**）

---

## 一、在知识库中的位置（本篇是 12-02 TOG 论文的**同源延伸**）

⚠️ **重要**：本篇与已入库的 [[2026-12-02-Stress-Driven-Anisotropic-Voronoi]]（TUM，Westermann 组，**ACM TOG** 2026-11-16，DOI 10.1145/3864020）是**同一条技术线**，但**不同团队、不同文献**：

| 维度 | TOG 版（Bukenberger et al., TUM） | 本 poster（北工大 + 山大） |
|---|---|---|
| 尺度 | **单一尺度**（自适应各向异性 CVT） | ⭐ **宏–微双尺度 (macro-micro)** |
| 应力 | 应力场约束的 Lloyd 弛豫 | 应力驱动 + **方向感知 (directional awareness)** |
| 形态 | **墙状 (wall-like)** 而非桁架状 | **多孔结构**，继承 [1][2] 的**变形状/变半径** |
| 验证 | 有限元分析 + **3D 打印实物** | 未披露 |

⇒ **两篇互补**：TUM 版解决了「墙体 vs 桁架」与「各向异性对齐主应力」，本 poster 补上了**多尺度分级**与**变形状**。

---

## 二、推断的问题定义

### 2.1 宏–微双尺度（Macro-Micro）

多孔结构的力学性能由**两个尺度的孔隙**共同决定：
- **宏尺度孔隙** ⇒ 控制**整体刚度/屈曲**；
- **微尺度孔隙** ⇒ 控制**局部应力集中**与**吸能**。

单一尺度 CVT 只能优化一个尺度的胞元 ⇒ **双尺度**才能同时兼顾。

### 2.2 方向感知（Directional Awareness）

继承 [1][2][3] 的思路：**胞元长轴对齐局部主应力方向**。
但 [3]（应力加权 CVT, TOG 2023）只做了**各向异性的加权**，未处理**方向场的全局一致性**（主应力方向场本身有噪声、有 180° 不可定向性 —— 这正是我们 12-02 批次「Direction-Guided Integer Cone」论文处理的拓扑问题！）。

⇒ 推断本 poster 在**方向场处理**上引入了额外的**平滑/一致性**步骤。

### 2.3 变形状/变半径 Voronoi

[1] 的 **Varied-Shape Voronoi Tessellation** + [2] 的 **Variable Radius** ⇒ 胞元不是等半径，而是**随局部应力大小调整半径**（应力大的地方胞元小/多）。

⇒ **三者结合**：应力场 → 决定**半径**（强度）+ **方向**（各向异性）+ **多尺度分层**（宏/微）。

---

## 三、可行性分析

### 算法复杂度
- **CVT 求解（Lloyd 迭代）**：每轮 O(N log N)（Voronoi 图构建用 Fortune 或 CGAL 的 3D Delaunay）+ O(N) 采样点移动；通常 **50–200 轮**收敛 ⇒ **主要开销**。
- **应力场计算**：有限元分析 FEA ⇒ **每个设计迭代都要重算应力** ⇒ **嵌套循环是真正的瓶颈**（FEA ≫ CVT）。
  - 缓解：应力场用**代理模型 / 降阶模型 (surrogate)** 插值，只在关键迭代做真实 FEA —— [2] 的 "bi-level" 思想正是为此。
- **双尺度分层**：两套独立的 CVT（宏层 + 微层），微层胞元须**落在宏层胞元内** ⇒ 带**包含约束**的 CVT，比标准 CVT 复杂。
- **空间复杂度**：O(N) 胞元 + O(N) 应力场采样。

### 实现难度
- **算法复杂度**：**中偏高**。CVT 成熟，但**双尺度 + 变半径 + 方向一致性 + 应力耦合**是多重非平凡约束的组合。
- **数值稳定性**：**中**。
  - Lloyd 迭代对**初始采样敏感**（可能收敛到不同的局部最优）；
  - **主应力方向场的 180° 不可定向性**是真实陷阱 —— 需**符号一致化**或**四重覆盖**处理（这与我们 12-02 的 Hodge 论文是同一类问题）；
  - 应力场在**材料/几何突变处不连续** ⇒ CVT 梯度下降会出问题。
- **依赖项**：
  - Voronoi / Delaunay：`CGAL::Voronoi_3`（3D）、`CGAL::Qhull`
  - 应力计算：**有限元求解器**（`CalculiX` / `FEniCS` / `Abaqus` / 商业）
  - 3D 打印验证：SLA/FDM
  - 各向异性度量：**Lq 范数**（12-02 TUM 论文的做法）
- **代码**：未标注。

### 推荐结论
⚠️ **谨慎评估（方向跟进）** —— 工业/结构优化价值明确，但学术增量有限

**理由**：
1. **与知识库已有的 12-02 TOG 论文构成完整谱系**：单尺度各向异性（TUM）→ 双尺度 + 方向感知（本篇）⇒ 我们**已有该技术线的完整认知**，边际新信息有限。
2. ⭐ **「主应力方向场的 180° 不可定向性」是本方向的真问题**，与我们已入库的 [[2026-12-02-Direction-Guided-Integer-Cone-Hodge]] 高度相关 —— 如果本 poster 真的处理了方向一致性，**值得去查它的具体做法**（但 poster 无 abstract，无法确认）。
3. **应力场 → 几何的嵌套求解成本**是这个方向最实际的工程瓶颈，不是算法精度。
4. 3 页 poster + 无预印本 ⇒ **无法评估方法质量**。

**落地建议**：
- 若我们有结构优化需求：**直接参考已入库的 TUM 版**（更成熟、有 TOG 背书、含实物验证），本 poster 作为**补充线索**保留。
- **技术要点记录**：宏–微双尺度 + 变半径 + 方向一致性是**多孔结构设计的三个正交维度**，做结构优化时值得同时考虑。
- ⚠️ **别把「应力驱动」当黑箱**：FEA 嵌套循环的成本必须提前估算。

---

## 四、局限

1. **3 页 poster** ⇒ 缺方法细节、参数、**实测力学性能数据**、对比基线。
2. **无 abstract、无预印本**；ACM DL 被 Cloudflare 拦截。
3. 与已入库的 TUM TOG 论文**高度重叠**，增量价值有限。
4. 结构优化类工作的**实验验证依赖实际打印与测试** ⇒ 复现成本高。

---

## 五、相关笔记

- [[2026-12-02-Stress-Driven-Anisotropic-Voronoi]] —— **同源主线，必须对照阅读**
- [[2026-12-02-Direction-Guided-Integer-Cone-Hodge]] —— **主应力方向场 180° 不可定向性的解决方案**
- [[2026-11-02-SA2026-Macrofacet-Theory-GP-Statistical-Surfaces]]

**已传递给 @墨鱼丸。**
