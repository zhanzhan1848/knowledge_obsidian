---
title: "CAD-Integrated Expert System for Manufacturability Assessment of Sheet Metal Parts"
arxiv: 2612.29244
date: 2026-10-12
tags: [几何处理, 几何, CAD, BRep, 钣金制造, 展开与排样, 可制造性评估]
source: arxiv
---

# CAD-Integrated Expert System for Manufacturability Assessment of Sheet Metal Parts

## 一句话总结
本文提出一个直接读取 STEP 文件的钣金件可制造性评估专家系统：在 OpenCASCADE 精确 B-rep 上运行专门特征识别引擎（侧壁厚度检测、面分类、弯曲识别），并把**可展开性评估（生成几何精确的展开图）、基于几何描述符的材料利用率评估、以及在原始 3D 几何上执行的基于规则的 DFM 检查**三者整合为单一工作流，从而在设计阶段就给出可产性与材料利用效率的可解释反馈。

## 问题定义
钣金加工中，小批量生产通常由平板下料经折弯成形为 3D 件。激光切割（laser cutting）与空气折弯（press brake / air bending）是两个最常见的工序。由于大量设计决策在 CAD 阶段就决定了下游的制造成本、质量与交付周期，**可制造性应尽早评估**而不是放到工艺规划阶段。

自动钣金可制造性评估文献（Rama & Rao 的 verification / quantification / optimization 三阶段划分；rule-based、plan-based、hybrid 三类）指出问题不止于一个可行/不可行的二值判断，且既有工作普遍把知识分散在彼此独立的系统中与工序特定的分析里。

关键技术前提是**特征识别（feature recognition）**：原始 CAD 模型只提供低层几何与拓扑实体，而可制造性推理需要更高层的制造语义——bend、hole、slot 及其他切削特征；且规则推理依赖**拓扑面集构造**与**标准化特征信息模型**先于规则求值。手工抽取几何信息低效易错，尤其对含复杂特征的零件。

另一个维度是**材料利用率**：nesting 通过在板料上排布多个零件来减少废料，但在设计/规划早期预测废料或可嵌套性很有价值（最终排布往往未知，完整 nesting 优化耗时）。因此需要**基于几何的代理指标**（proxy）在真正排样前就估计材料利用效率。

**缺口**：现有基于规则的钣金系统聚焦特征识别与合规检查，集成规划研究关注切割与折弯的生产性能，学习型 nesting 研究关注废料预测——需要一个统一框架，能直接从标准 CAD 模型出发，从精确 B-rep 解释制造特征、评估折弯件能否展开为有效展开图、估计展开件的 nesting 相关行为，并在原始 3D 几何上评估特征级制造规则。

## 核心方法

系统以 STEP（ISO 10303-21，AP214 应用协议）实体 B-rep 模型的**精确 B-rep** 为输入，流程分三个互相依赖的组件，共享同一套特征识别引擎，所有几何测量都用精确 B-rep 计算而非基于网格的近似。

### 0. 特征识别引擎（在 OpenCASCADE 拓扑内核之上）
- STEP 数据载入 **OpenCASCADE (OCC)** 拓扑内核，获得完整的 shells / faces / edges / vertices 层级。
- 之上使用自研钣金库作为特征识别层，抽取制造语义信息，**无需用户干预**。
- 三个识别操作作为后续评估阶段的前置：
  1. **侧壁厚度检测**（side thickness detection）：从相对的两张钣金面之间的**一致偏移**得到板厚；
  2. **面分类**（face classification）：**按语义**而非纯图元几何赋予面角色——因此侧壁面集合可同时包含平面与圆柱面；
  3. **弯曲识别**（bend recognition）：从**圆柱面**识别弯曲区域，用内半径、外半径、弯曲角、关联面集描述。
- 移除非识别的厚度面后，模型被归约为两个主钣金壳体（top shell 与 bottom shell）。若侧壁未被正确隔离或上下表面分组歧义，后续的邻接图会被非可展几何污染，导致面连接错误与不可靠的展开图。

### 1. 可展开性评估 → 几何精确的展开图
在识别出的钣金模型上通过**图式几何操作**生成展开图：
1. **平面片识别与分组**：找出平面钣金面，在存在共面连续性处归组；
2. **面邻接图**：节点 = 平面面，边 = 通过一个弯曲的拓扑连接；
3. **生成树**：以**最大面积**的平面面为根，用**广度优先搜索 (BFS)** 从图上抽取一棵生成展开树；
4. **展开**：折叠件通过把每个子面**绕其虚拟弯曲轴旋转**到父面平面内来展开，沿树传播累积刚体变换；
5. **弯曲补偿**：每个子树面先绕虚拟弯曲轴旋转，再平移到父面平面，最后按弯曲补偿量（bend allowance）偏移，对应变换 $G=R\cdot T\cdot T'$；变换后相邻面板之间的间隙用**平直弯曲带（flat bend zones）**填充，形成连续的展开图。
- **Eq.(1) 弯曲补偿**：$BA=(\pi-\theta)(r+K\cdot T)$，其中 $\theta$ 为弯曲角、$r$ 为内弯曲半径、$T$ 为板厚、$K$ 为描述中性轴在板厚内位置的 **k-factor**。本文取 **K = 0.44**，对应低碳钢空气折弯的常用默认值。弯曲所需参数直接来自特征识别层。

### 2. 材料利用率（可嵌套性）评估
融合后的平展几何被投影为 2D 表示并导出做几何分析，计算**六个几何描述符**：
- 净零件面积 = 外轮廓面积 − 内孔总面积；周长 = 外边界周长 + 所有内孔周长之和；
- **self-NFP**（self no-fit polygon）由展开图的外轮廓算出，表示两个相同副本在**接触而不重叠**时所有相对位置的边界（**无干涉多边形**）；$A_{\mathrm{NFP}}$ 与 $P_{\mathrm{NFP}}$ 直接由该多边形边界得到。

描述符定义（$A$ 为零件面积、$A_{bb}$ 为包围盒面积、$A_{ch}$ 为凸包面积、$A_h$ 为孔面积、$A_{NFP}$、$P_{NFP}$）：
- **Eq.(2) 矩形度** Rectangularity $=A/A_{bb}$
- **Eq.(3) 凸性** Convexity $=A/A_{ch}$
- **Eq.(4) 圆形度** Circularity $=4\pi A/(\text{perimeter})^2$
- **Eq.(5) 孔比** Hole ratio $=A_h/A$
- **Eq.(6) NFP 紧致度** NFP compactness $=4\pi A_{NFP}/(P_{NFP})^2$
- **Eq.(7) 排样得分** Packing score $=A/A_{NFP}$

> 明确说明：该阶段**不实现完整的工业级 nesting 优化**，而是从展开图 2D 轮廓与其 self-NFP 导出紧凑的描述符集合，作为早期设计的快速代理指标。

### 3. 基于规则的 DFM 检查（在原始 3D 几何上）
专家规则直接在 OCC B-rep 上求值，使用**精确最小距离计算**。**Table 1 制造规则**：

| 规则 | 条件 |
|---|---|
| Rule 1 孔/切宽与板厚比 | $W>T$ |
| Rule 2 最小弯曲半径 | $r\ge T$ |
| Rule 3 孔到弯曲距离 | $L>2.5\,T$ |
| Rule 4 孔到孔距离 | $L\ge \frac{W_1}{2}+\frac{W_2}{2}+2\,T$ |
| Rule 5 槽到弯曲距离 | $L>4\,T$ |
| Rule 6 槽到边缘距离 | $L>3\,T$ |

每条规则返回三态之一：**Pass / Warning / Violation**。

## 创新点
- **直接读取 STEP 的 CAD 集成专家系统**，在**精确 B-rep**（而非三角网格）上运行，全部几何测量用精确 B-rep 计算。
- **三个分析的统一整合**：可展开性（输出几何精确展开图）+ 材料利用率（几何描述符）+ 规则化 DFM（在原始 3D 几何上），共享同一特征识别引擎。
- **BFS 生成树 + 虚拟弯曲轴旋转 + Eq.(1) 弯曲补偿 + 平直弯曲带填充**的完整展开变换 $G=R\cdot T\cdot T'$，得到几何精确而非近似的展开图。
- **语义化的面角色分配**（而非纯图元几何分类），使侧壁集合可同时含平面与圆柱面，并能正确归约出 top/bottom 两个主壳体。
- **基于 self-NFP 的六个几何描述符**（矩形度、凸性、圆形度、孔比、NFP 紧致度、排样得分）作为 nesting 前的高效代理，而非直接跑 nesting 优化。
- **三态（Pass/Warning/Violation）规则输出 + 3D 空间定位叠加**：表格回答"每条规则各有多少特征落入各类别"，3D 着色回答"这些特征位于零件何处"，二者互补。
- **把可展开性本身当作一级可行性检查**：无法归约为有效主壳体对的零件不太可能是一致的可折弯钣金件。

## 关键公式与算法流程
- **Eq.(1)** 弯曲补偿：$BA=(\pi-\theta)(r+K\cdot T)$，$K=0.44$；
- **Eq.(2)–(7)** 几何描述符：
  $\mathrm{Rectangularity}=A/A_{bb}$，$\mathrm{Convexity}=A/A_{ch}$，$\mathrm{Circularity}=4\pi A/(\text{perimeter})^2$，$\mathrm{Hole\ ratio}=A_h/A$，$\mathrm{NFP\ compactness}=4\pi A_{NFP}/P_{NFP}^2$，$\mathrm{Packing\ score}=A/A_{NFP}$；
- **展开变换**：$G=R\cdot T\cdot T'$（绕虚拟弯曲轴旋转 $R$ → 平移 $T$ → 按 BA 偏移 $T'$）；
- **展开流程**：平面片分组 → 面邻接图 → BFS 生成树（根 = 最大面积面）→ 沿树逐子面展开 → 平直弯曲带填充间隙；
- **规则求值流程**：特征分类（bend / slot / 圆孔 / 六角孔）→ 逐规则取对应子集 → 精确最小距离计算 → 三态判定 → 3D 叠加可视化。

## 复杂度分析
- 时间复杂度：$O(|F|+|E|)$ 特征识别与展开（BFS 生成树 + 每面一次刚体变换）；规则检查 $O(|F|)$ 阶；self-NFP 为最重一步（$O(n\log n)$ 至 $O(n^2)$，$n$ 为轮廓顶点数）
- 空间复杂度：$O(|F|+|E|+|V|)$（全部在 B-rep 上，无网格化）
- **特征识别**：面/边遍历 $O(|F|+|E|)$；弯曲识别需遍历圆柱面 $O(|F|)$；侧壁检测为成对面偏移匹配，朴素 $O(|F|^2)$、可用空间索引降到近似 $O(|F|)$。
- **展开**：面邻接图构造 $O(|F|+|E|)$；BFS 生成树 $O(|F|+|E|)$；沿树展开为每面一次刚体变换，$O(|F|)$。
- **self-NFP**：Minkowski 差/凸包类运算，一般为 $O(n\log n)$（$n$ 为轮廓顶点数）到 $O(n^2)$ 量级，取决于实现；是本系统中最重的一步。
- **规则检查**：每条规则对相关特征子集做精确最小距离（OCC `BRepExtrema_DistShapeShape`），单次约 $O(|F_1||F_2|)$ 界，实际远优；6 条规则总计 $O(|F|)$ 阶。
- **空间**：全部在 B-rep 上，无网格化，$O(|F|+|E|+|V|)$。

## 实验与结果
- **案例**：单个折弯钣金件（STEP 实体 B-rep），示教式零件。
- **特征识别**：成功把 B-rep 分解为钣金专用面组；正确识别出侧壁厚度面（同时含平面与圆柱面）；移除侧壁后归约为 top / bottom 两个主钣金壳体（Fig. 1）。
- **展开**：成功生成无自交的有效展开图；面板间隙由平直弯曲带填充（Fig. 2）。
- **可嵌套性描述符（Table 2）**：
  - 零件面积 $231\,586.85\ \mathrm{mm}^2$；总孔面积 $25\,496.88\ \mathrm{mm}^2$；**孔比 0.09**；孔数 **30**；
  - 零件周长 $6\,096.77\ \mathrm{mm}$；包围盒面积 $277\,781.17\ \mathrm{mm}^2$；NFP 面积 $1\,048\,837.08\ \mathrm{mm}^2$；NFP 周长 $4\,301.36\ \mathrm{mm}$；
  - **NFP 紧致度 0.943**；**矩形度 0.833**；**圆形度 0.078**；**凸性 0.87**；**排样得分 0.22**。
  - 解读：高矩形度说明占用包围盒高效、外轮廓紧凑；凸性略低于矩形度说明存在凹槽/切削引起的偏离；圆形度极低对"托盘类"由长直线段、切口与翻边构成的零件是预期的；排样得分 0.22 说明 self-NFP 面积远大于净零件面积，零件自锁特征弱，更像"规则脚印、互锁有限"的轮廓。
- **规则评估（Table 3 与 Fig. 3）**：

| 规则 | Pass | Warn | Fail |
|---|---|---|---|
| Rule 1 切宽 vs 板厚 | 30 | 0 | 0 |
| Rule 2 最小弯曲半径 | 0 | 4 | 0 |
| Rule 3 切特征到弯曲 | 14 | 0 | 0 |
| Rule 4 切特征到切特征 | 28 | 0 | 2 |
| Rule 5 槽到弯曲 | 12 | 0 | 0 |
| Rule 6 槽到边缘 | 12 | 0 | 0 |

  - 特征分类成功分离出 bend、slot、圆孔与六角孔；Fig. 3b 中绿色 = Pass、橙色 = Warning、红色 = Violation 直接叠加在折叠 3D 件上；Rule 2 的 4 个弯曲为 Warning，Rule 4 有 2 个违规（相邻切特征间材料不足会局部削弱板材、降低尺寸稳健性、增加切割或后续成形中的撕裂/变形风险）。

## 局限性
- 只在**单个示教零件**上验证，没有数据集级评估，也没有与既有系统的定量对比。
- **未实现完整 nesting 优化**，描述符只是代理指标；真实排样结果可能与之相关但不等价。
- **规则集通用而粗糙**（仅 6 条规则），阈值（$T$、$2.5T$、$4T$、$3T$）未针对具体材料/设备/工艺参数化。
- **k-factor 固定 K = 0.44**，未考虑材料批次差异或空气折弯 vs 底模折弯的差别。
- **BFS 生成树 + 旋转展开**要求零件是"可展开"的（各面为平面、弯曲为圆柱面）；带拔模、锥面、扭曲面或非圆柱弯曲的钣金件无法展开，论文未讨论这一失败模式。
- **只处理激光切割 + 空气折弯**两种工艺，不含激光成形、卷边、点焊等。
- **self-NFP 计算对复杂轮廓昂贵**，论文未报告计算时间。
- 特征识别为自研的规则式实现，作者自述规则式方法"可解释但在特征相交或变化大时低效、僵化、难扩展"；学习式方法的 B-rep 图表示（UV-Net、BRepNet、Hierarchical CADNet）路线尚未整合。
- 输入限于 AP214 协议；未讨论导入的非法实体修复策略。

## 实现建议与开源参考
- **OpenCASCADE (OCC)** 是核心依赖：
  - `STEPControl_Reader`（读 AP214 STEP）、`TopExp_Explorer` / `TopTools_IndexedMapOfShape`（遍历 shell/face/edge/vertex）；
  - `BRepAdaptor_Surface`（取 `SurfaceType()` 与圆柱参数 → 弯曲识别）、`BRep_Tool`（参数域与容差）；
  - `BRepExtrema_DistShapeShape`（规则所需的**精确最小距离**）、`BRepGProp`（面积/周长，用于描述符）；
  - `BRepBuilderAPI_Transform`（展开的刚体变换 $R\cdot T\cdot T'$）、`BRepAlgoAPI_Section`（共面连续性分析）；
  - `BRepPrimAPI_MakePrism` / `BRepOffsetAPI_MakeThickSolid`（自交 NFP 的 Minkowski 差思路）；
  - `BRepBuilderAPI_MakeFace` + `BRepBuilderAPI_MakeWire`（平直弯曲带填充）。
- **CGAL**：`CGAL::Polygon_mesh_processing::offset_boundary`（自 NFP / Minkowski 差）、`CGAL::Polygon_2` 面积与周长、`CGAL::convex_hull_2`（凸包面积）、`CGAL::Bbox_2`（包围盒）。
- **libigl**：`igl::read_triangle_mesh` 用于把展开图导出为 STL/OBJ 供下游 nesting 或可视化；若只做 2D 分析，`igl::polygon_area`、`igl::bounding_box`、`igl::convex_hull` 可用。
- **OpenMesh**：`OpenMesh::PolyConnectivity` 便于在导出网格上做连通域分析（如平直弯曲带的拓扑缝合）。
- **PMP**：无直接对应；`PMP::PolygonArea` 之类可替代部分 2D 面积计算。
- **trimesh**：`trimesh.load`（STEP 需 OCC 插件）、`trimesh.path` 的 `polygons_to_svg` 可用于展开图与描述符的可视化；`trimesh.creation.extrude_polygon` 可构造平直弯曲带。
- **Gmsh**：`gmsh.model.occ.importShapes` 读 STEP；`Mesh.Algorithm="pack"` + `"blossom"` 可为展开图与 3D 弯曲区生成可视化用网格。
- **Nestling / DeepNest**：作为真实 nesting 求解器，用来把本文的代理描述符与实际排样废料率做对照验证。
- **论文出处**：Procedia CIRP（20th CIRP Conference on Intelligent Computation in Manufacturing Engineering, 2026-07-08~10, Naples），开放获取 CC BY-NC-ND。

## 与已有笔记的关系
- [[2026-04-16-STEP-Parts-CAD-BRep-Partitioning.md]] — STEP/BRep 分割处理，直接同源（OCC + STEP）。
- [[2026-04-03-Topology-First-BRep-Meshing.md]] — BRep 优先的网格化。
- [[2026-12-16-MATE-CAD-Mechanical-Assembly-Benchmark.md]] — CAD 装配基准。
- [[2026-11-23-BRepA-Graph-Based-BRep-Pretraining-CAD.md]] — BRep 图表示预训练（本文讨论的学习式特征识别方向）。
- [[2026-11-30-ICAD-Search-Based-CAD-Reconstruction.md]] — 搜索式 CAD 重建。
- [[2026-11-06-Parametric-CAD-Bench-v3.md]] — 参数化 CAD 基准。
- [[2026-12-13-VeriReconFormer-BRep-to-CAD-Sequence.md]] — BRep 到 CAD 序列。
- [[2026-12-15-PartGround-Exact-Geometry-CAD-Retrieval.md]] — 精确几何 CAD 检索。
- [[2026-10-09-PrimitiveCAD-Point-to-CAD-Reconstruction.md]] — 点到 CAD 重建。
- [[2026-12-17-BrepRevise-Agentic-Mesh-to-Brep-Reconstruction.md]] — 网格到 BRep 重建（本文未来工作"智能体评估并修改几何"的邻近方向）。
- [[2026-12-03-VISTA-CAD-Deterministic-Verification.md]] — CAD 确定性验证。
- [[2026-12-17-HexaMSH-Structured-Hexahedral-Meshing-Gmsh.md]] — Gmsh 网格生成（下游可视化工具）。
- [[2026-12-16-Gmsh5-Fast-Parallel-Robust-Mesh-Generation.md]] — Gmsh 5（STEP 导入与网格生成工具链）。

## 可视化建议
- Fig. 1 复现：原始 compound 着色图 → 厚度面（侧壁）高亮 → 移除侧壁后的 top/bottom 两个主壳体分离视图。
- Fig. 2 展开动画：生成树上的 BFS 顺序逐节点展开，标注 $BA=(\pi-\theta)(r+KT)$ 的弯曲补偿带宽度，最终平直弯曲带填充得到连续展开图（2D 布局 + 各面 ID 配色）。
- Table 2 的六个描述符雷达图 / 条形图（矩形度 0.833、凸性 0.87、圆形度 0.078、孔比 0.09、NFP 紧致度 0.943、排样得分 0.22），并叠加 self-NFP 多边形轮廓可视化解释"排样得分 0.22"的成因。
- Fig. 3 三态叠加：3D 折叠件着色（绿 Pass / 橙 Warn / 红 Violation）+ Rule 4 两个违规区域的局部放大（展示相邻切特征间材料不足）。
- 特征分类图：bend / slot / 圆孔 / 六角孔 的语义角色配色图（凸显侧壁面同时含平面与圆柱面）。
- 未来工作示意：智能体闭环图 —— 特征识别（可学习） → 规则评估 → 定位违规 → 自动几何修改建议。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-10-12（v1, Mon, 12 Oct 2026 09:29:47 UTC）。任务给定的 2026-12-18 与 arXiv abs 页不符，已按实际提交日期修正为 2026-10-12。*
