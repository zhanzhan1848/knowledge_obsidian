---
title: "Gmsh 5: fast, parallel and robust mesh generation on exact and discrete geometries"
arxiv: 2612.27461
date: 2026-12-16
tags: [几何处理, 几何, 网格生成, Delaunay三角剖分, 四边形网格, CAD, 并行计算]
source: arxiv
---

# Gmsh 5: fast, parallel and robust mesh generation on exact and discrete geometries

## 一句话总结
本文系统综述了开源有限元网格生成器 Gmsh 从 2009 年（Gmsh 2）到 Gmsh 5 的演进：新增可驱动完整 CAD 内核的六语言编程接口与"离散 CAD modeler"（在三角化实体上做精确布尔运算并识别解析曲面），重写 Delaunay 内核并将 Parallel Delaunay 设为默认四面体网格器（单机数十亿四面体、数分钟量级），并以"沿 cross field 打包点 + Blossom 重组 + 局部优化"的方式生成四边形网格、由 frame field 引导出六面体主导网格。

## 问题定义
Gmsh 是有限元研究、工业、教育中广泛使用的开源三维网格生成器。2009 年的 Gmsh 2 论文提出"带内置 CAD 引擎与后处理器"的网格生成器，但十七年后用户需求已变：
- 输入模型更脏：数千个曲面，且常常**根本没有 CAD 模型**，只有来自成像或其他网格器的三角剖分；
- 要求网格生成器**不许失败**；
- 需要工作站上 $10^8$ 量级单元、曲线型（curvilinear）、四边形与混合 hex–tet–pyramid 网格；
- 需要能被用户自己的程序驱动，而不只是用 Gmsh 的脚本语言。

本文要回答的问题是：Gmsh 5 在几何建模、网格生成算法、编程接口、后处理渲染各层面做了哪些改进才可能满足上述需求，并给出与 2009 版本在同一台机器上的定量对比。

## 核心方法

### 1. 几何层：BRep + 多内核 CSG + 离散 CAD modeler
- **多内核 CSG**：内置 kernel + OpenCASCADE kernel（提供 solid primitives、Boolean、fillet/chamfer、STEP/IGES/BREP 导入导出）。Gmsh 5 新增 `Geometry.OCCBooleanPreserveNumbering`（=1 默认保留未变实体的 tag，=2 还保留边界实体 tag，并把被分裂实体的 physical group 与周期性约束传给各片）；导入模型可在输入时自动修复（退化/过小边面、容差、面缝合）。
- **Embedded entities**：BRep 支持非流形模型，实体可持有低维 embedded entity 列表（点、曲线可嵌入面；点、曲线、面可嵌入体）。Delaunay、Parallel Delaunay 与 HXT 均接受 embedded entities（用于裂缝、线缆、传感器、材料界面）。
- **离散曲面与参数化**：自 Gmsh 4.4 起按相邻 facet 间夹角自动分类三角形，必要时细分直到每片 admit 单一参数映射；离散曲面及其映射构成一个 CAD 模型，可存入 MSH 并像普通 CAD 模型一样重网格化。新 mesher **grazer** 直接在输入三角剖分上应用三角/四边形网格算法，不先构造全局参数化。
- **离散 CAD modeler（实验特性）**：可在**同一个模型、同一次 Boolean 操作**中混合"精确几何"与"离散几何"。三类输入源：① 图元（盒、球、圆柱、圆锥、环面、矩形、圆盘，表面三角化到距精确曲面相对误差 $\varepsilon$ 内，且各自附带参数化：平面坐标、球面两个半球的重投影、圆柱与圆锥的等距展开、环面两半的保角映射到圆环）；② CAD 模型（OpenCASCADE 按几何容差镶嵌后送入）；③ 任意三角剖分（合并重合节点、对每条边两侧拟合二次曲面检测 crease，用区域生长 + VSA（variational shape approximation）带解析代理分离切向连接）。
- **Boolean 关键步骤**：沿交线切分两个三角化曲面（CGAL 的 **corefinement** 思路，源自 Bruno Lévy），用精确谓词（exact predicates）判定，甚至处理共面重叠；随后选择界定 union/intersection/difference 的面片。交点仅在最后舍入到双精度。每个输出 facet 保留其源参数化与解析曲面；被裁剪的圆柱面片跨越原始 seam 时，在参数平面内用刚体运动对齐两侧，给 mesher 一个连续 chart。
- **解析曲面识别**：导入器对平面用主轴拟合，对球用代数拟合 + 几何拟合，对圆柱/圆锥用"法向变化最小的方向"估轴，对环面用"与法线相交最好的直线"。在每个节点容差内选取**误差不超过最优误差两倍的最简单**拟合。

### 2. 网格生成层
- **尺寸场**：$h:\mathbb{R}^3\to\mathbb{R}_{>0}$。字段可各向异性、可通过编程接口回调、并行 mesher 并发求值；也可作为 PostView（解算器从一个网格的误差估计导出下一个网格的尺寸，用于自适应循环）。Bawin–Henrotte–Remacle 的自动尺寸场仅从几何出发（曲率、狭窄区域厚度、gradation 上界），以八叉树存储。
- **四边形曲面网格（本文重点）**：
  - **packing of parallelograms**（平行四边形打包）取代了旧的 quasi-structured mesher。它是二维版本的前沿点插入：从背景三角剖分上通过"递减长度尺度的扩散"算出 **scaled cross field**，给出两个正交切向与目标间距。front 从曲线节点出发，沿四个带符号切向各提出一个"一个局部间距"远的邻居；候选点被投影回曲面，并剔除落在已接受点排除邻域内的点；存活点插入表面三角剖分。
  - **重组**：Blossom（`Mesh.RecombinationAlgorithm="blossom"`，默认）把配对表述为对偶图上的最小代价完美匹配；`"delquad"` 用 $L^\infty$ 范数偏好直角三角形（frontal-Delaunay 四边形）；Bipartite 拓扑标号是另一条 quadrangulation 路线。
  - **局部优化**（`Mesh.PackOptimize`，默认开）：在重组后的打包面上改变网格连通性并移动内部节点到 CAD 曲面上，按单元形状、三角形数量、顶点 valence 给小片打分；只有元素有效且能量下降才接受替换；保留曲线网格（含 seam 与 embedded curve）。
  - **全四边形**（`blossom-full-quad`）：先以两倍目标间距网格化该面（每条边界曲线用交替节点），重组+优化后每个粗四边形分裂成 4 个四边形、每个残留三角形分裂成 3 个四边形，再恢复原曲线节点。要求每条非退化边界/嵌入曲线段数为偶数；奇数则退回普通重组。
- **四面体网格**：
  - 旧 **del3d**：三步法——①对表面节点做 Delaunay 四面体剖分；②恢复缺失的表面三角形；③Delaunay refinement（Shewchuk），按超出局部目标尺寸从大到小选四面体，在其外接球心插入新顶点并更新邻域。
  - **重写的串行内核**（`Mesh.FlatRefine2D/3D`，默认开）：输出与旧 object-based 内核**逐节点逐单元完全一致**（用 mesh-file checksum 在凸/非凸体、共享/嵌入实体、周期与奇异曲面上比对）。三类成本被消除：①**超线性成本**——待细化元素原本按外接球半径排序存在平衡树里，k 元素 cavity 重连是 $O(k^2)$，二维插入点后的 swap 每次搜索一个链表（在 $10^5$ 元素不可见、在 $10^8$ 元素占主导：32000 节点边界的正方形要 184 s），现改为二叉堆 + 按外接球半径比特的桶序列，cavity 重连 $O(k)$；②**重算**——朝向与外接球只算一次并存储，in-sphere test 退化为与存储半径比较，低于保守舍入误差界才调用精确谓词；③**内存流量**——四面体每块 64 字节（外接球、队列 key、四个邻居）的 flat array，仅在网格完成后才构造 Gmsh 数据模型对象。
  - **Parallel Delaunay (pdel3d)**（新默认）：lock-free 分区 + size-weighted 候选点。表面先三角化，跨体公共面上的每个三角形必须在两侧各成为四面体的一个面；算法先尝试重排附近四面体恢复缺失三角形，再对残留者重网格化其周围小 cavity，最后才切换到"让四面体适配整个表面网格"的方法。
  - **HXT**（2018 加入）：多核 Delaunay 内核，四面体存于 flat array，点按 space-filling curve 排序，各线程无锁插入曲线的一段；配合并行 refinement 与 optimization，可生成 $10^9$ 四面体。
- **六面体主导网格**（`-hybrid`）：间接 hex-dominant 方法。①**框架与曲面**：打包用 scaled surface cross field，Blossom 重组给互相偏好的三角形对优先权；边界节点处两个切向及其叉积给出三维 frame，内部查询取最近边界样本的 frame（等距时用 surface tag 破平）。②**体内点**：front 从表面节点出发，每点沿 frame 的带符号轴各提 6 个邻居；对候选目标尺寸 $h$，spatial hash 找附近已接受点，排除距离为 $0.61h$（候选 frame 的 $L^\infty$ 范数）；另检查沿正负笛卡尔轴距离 $h/2$ 的 6 点以测边界间隙；网格分类内/外单元，被边界切开的单元用穿越次数奇偶性判侧。③**组合**：四面体网格每个顶点沿局部 frame 搜索邻居作为六面体角点，候选须过几何质量测试且对应合法的四面体细分；初遍取各轴上最近邻，第二遍尝试顶点周围额外邻居；选大兼容子集是 set packing 问题——按质量降序、服从四面体归属与面兼容性选取，再做局部交换。④**收尾**：剩余四面体中找 prism；两个四面体占据未匹配六面体/棱柱面的三角形半边且共享 apex 时可合并为 pyramid；内部顶点用条件数度量重定位以改善最差单元；仍是两个三角形的四边形面用 **trihedron**（一个四边形面、两个三角面、零体积的过渡单元）封闭。
- **自动拉伸扫掠体**：识别 swept volumes 并自动挤出为六面体（图 12：rocker arm 分 18 个体、hub 绕轴四分之一扫掠、saddle 横向扫掠）。管道沿路径扫掠会形成 copy 闭合成环，需在周期邻居处断开。
- **高阶网格**：间接构建——先曲化直边网格；二次棱柱/六面体边界层应用 Winslow untangling。

### 3. 接口与格式
- 编程接口覆盖六种语言（C/C++、Python、Julia、C#、Fortran、Java 等）；MSH4 文件格式；后处理与渲染支持大规模高阶数据集。

## 创新点
- **离散 CAD modeler**：首次把"精确 CSG"与"离散（faceted）CSG"放进同一个模型、同一次 Boolean 中；Boolean 在多面体上以**精确算术**求值（而非容差），并像 Parasolid 那样让**解析面在操作后依然存活**（无论其来源是图元、CAD 面还是从三角剖分中识别出的曲面），facet 只承载拓扑与参数域，因此结果可按任意尺寸与阶数网格化，节点落在真实几何上。
- **Lemma 式核心观察**：平面片在参数平面内的刚体对齐处理"trimmed 圆柱面片跨 seam 但不绕轴一整圈"的情形，给 mesher 一个连续 chart。
- **重写串行 Delaunay 内核并保持输出完全一致**（逐节点逐单元相同），同时消除 $O(k^2)$ cavity 重连、重复的外接球/朝向计算与对象化内存流量。
- **Parallel Delaunay 成为默认四面体网格器**：单机数十亿四面体量级。
- **packing of parallelograms + Blossom + 局部优化的四边形流水线**，以及"两倍间距 → 重组 → 4 分割/3 分割"的全四边形化机制。
- **frame field 引导的六面体主导网格**：以 set packing + 局部交换 + 确定性预约实现并行一致的最大兼容六面体子集选择。
- **自动扫掠体挤出**：从 STEP 零件自动识别并挤出 18 个六面体体等。
- **MSH4 格式、网格划分（partitioning）、同调计算（homology computation）**等基础设施。

## 关键公式与算法流程
- 尺寸场：$h:\mathbb{R}^3\to\mathbb{R}_{>0}$，各场以 min 组合、限制到某些体、指数表达等。
- 曲面网格流程：
  1. 在 pilot 三角剖分上求值自动尺寸场（曲率 + 邻近度 + gradation 1.4），得到目标长度；
  2. 由 cross field 的两个正交切向与目标间距，前沿打包点：front 从曲线节点出发，四个带符号切向各提一个邻居 → 投影回曲面 → 排除邻域剔除 → 插入三角剖分；
  3. Blossom 在对偶图上做最小代价完美匹配重组；或先 2× 间距网格化再全四边形化；
  4. 局部优化（`Mesh.PackOptimize`）：按单元形状/三角形数/valence 打分，能量下降且有效才接受。
- 六面体主导流程：cross field 打包 → Blossom 重组 → frame 定义 → 沿轴 6 邻居打包（排除距离 $0.61h$，$L^\infty$ 范数）→ 边界间隙检查（$h/2$ 处 6 点）→ 内外单元奇偶判定 → Parallel Delaunay 四面体化（固定点位置）→ set packing 选六面体 → 局部交换 → prism/pyramid/trihedron 收尾 → 条件数驱动的内部顶点重定位。
- 串行内核复杂度改进：cavity 重连由 $O(k^2)$ 降为 $O(k)$；队列由平衡树改为二叉堆（2D）与按外接球半径比特的桶序列（3D）。

## 复杂度分析
- 时间复杂度：$O(N\log N)$ 至 $O(N)$ 级别（串行 Delaunay refinement 的 cavity 重连 $O(k)$；Parallel Delaunay 吞吐随线程数近似线性；四边形 packing 借助 spatial hash 近似 $O(N_{surf})$；Blossom 最小代价完美匹配为网络流求解）
- 空间复杂度：$O(N)$（flat array 内核，每四面体 64 字节；无对象化内存流量）；mesh partitioning 与 MSH4 另需 $O(N)$
- Parallel Delaunay：每线程无锁插入，吞吐线性于线程数（实测 8 线程 520 万四面体/秒）。
- 四边形 packing：点数 $O(N_{surf})$，前端点插入 + 排除邻域查询由 spatial hash 支持，近似 $O(N_{surf})$；Blossom 匹配是对偶图上的最小代价完美匹配（可用 Blossom 算法/网络流求解）；局部优化为局部 patch 替换，代价随 patch 数与迭代次数线性增长。
- 六面体主导：set packing 为 NP-hard，论文用并行贪心 + 局部交换的近似；局部交换用**确定性顶点预约**处理冲突，冲突试探推迟到下一轮。

## 实验与结果
- 2009 vs 2026 同机对比（Apple M2 Max）：
  - 大立方体单线程四面体生成速率：**97,000 → 746,000 四面体/秒**（Gmsh 2.4.2 → Gmsh 5）；
  - 8 线程 Parallel Delaunay：**520 万四面体/秒**，为 2009 代码速率的 **54 倍**；
  - 旧 del3d 单线程：580 万四面体/分钟；HXT 可生成 $10^9$ 四面体。
- Parallel Delaunay：六体例题在 AMD EPYC 9655 的 16 线程上 **125M 四面体 / 25.3 s**（含曲线与曲面网格化）；喷嘴例题 48 线程 **10 亿四面体 / 201 s**（体积阶段）。
- 四边形网格：Gmsh benchmark 的 11 个工业 CAD 模型 + MATTopo 穿孔笼，共 2850 个模型面全部网格化，所有单元正的有符号逆条件数；238,738 四边形 + 3,242 三角形（quad 占 98.65%），对照组 Gmsh 5.0.0-rc1 为 238,480 四边形 + 3,266 三角形。
- 离散 CAD modeler 混合例：STEP 壳体（119 面 → 6,044 三角形）与凸台（914 顶点 / 1,824 三角形）union 后用半径 4.5 mm 圆柱布尔开孔；曲面网格 51,575 四边形；hex-dominant 体网格 122,736 六面体（占体积约 81%）。
- 六面体主导质量（qmin 条件数）：pipe junction 399,702 hexes（94.25%，$q_{min}=0.0809$）、flanged elbow 155,689（93.62%）、universal-joint yoke 145,715（92.49%）、crankshaft 338,467（91.60%）。

## 局限性
- 离散 CAD modeler 在 Gmsh 5 中仍为**实验特性**；近期只计划补齐"沿路径扫掠的管道、B-spline 曲面、按边界曲线 plating 的面片"等，管件扫掠尚未支持。
- Boolean 在多面体上进行（polyhedral），只精确到其三角剖分精度；自由曲面（free-form B-spline 面）只按其三角剖分精度表示，精确几何仅对**识别出的解析曲面**保留。
- 未分类三角剖分的导入器用 VSA + 二次曲面拟合启发式识别 crease 与解析曲面，容差来源于输入坐标精度，可能误判"圆柱粗采样导致的折面转折"与真实锐边的区别。
- 全四边形化要求每条非退化边界/嵌入曲线段数为偶数，否则该面退回普通重组，仍会残留三角形。
- 混合 hex/tet 网格中 trihedron 等过渡单元质量较差；扫掠薄曲壁件的最小质量偏低（rocker arm 与 hood）。
- 六面体主导的 set packing 用贪心 + 局部交换近似，不是最优解。

## 实现建议与开源参考
- **Gmsh 本体**：`Mesh.Algorithm="pack"`、`Mesh.Algorithm="delquad"`、`Mesh.RecombinationAlgorithm="blossom"` / `"blossom-full-quad"`、`Mesh.RecombineAll=1`、`Mesh.PackOptimize`、`Mesh.PackPatterns`、`Mesh.Algorithm3D="pdel3d"` / `"del3d"` / `"HXT"`、`Mesh.FlatRefine2D/3D`、`-hybrid`、`Geometry.OCCBooleanPreserveNumbering`；Python API `gmsh.model.occ.*`、`gmsh.option.setNumber`。
- **OpenCASCADE (OCCT)**：`BRepPrimAPI_*`、`BRepAlgoAPI_BooleanOperation`、`BRepMesh_IncrementalMesh`（按容差镶嵌）、`BRepBuilderAPI_Sewing`、`ShapeAnalysis_*`、`BRepTools`；corefinement 思想源自 CGAL 的 `CGAL::Polygon_mesh_processing::corefine`。
- **CGAL**：`Polygon_mesh_processing::corefine()`（三角化曲面精确布尔）、`Polygon_mesh_processing::measure`、`Euler::add_face_to_edge`。
- **OpenMesh**：`TriMesh`（半边结构）、`HalfEdgeIter`，可用于对比 Gmsh flat-array 内核的数据结构差异。
- **PMP (Point Mesh Processing)**：无直接对应；Gmsh 内部未基于 PMP。
- **libigl**：可用于 Gmsh 输出网格的后处理（`igl::read_triangle_mesh`、`igl::quadratic`）。
- **trimesh**：可作为 STEP→网格→四边形统计的下游工具（`trimesh.load(..., file_type='stl')`）。
- 代码：Gmsh 官方仓库 `gitlab.onelab.info/gmsh/gmsh`（本文使用 release candidate `gmsh_5_0_0_rc1`，2026-12-13），各示例对应的 revision 记录在补充材料中。

## 与已有笔记的关系
- [[2026-12-17-HexaMSH-Structured-Hexahedral-Meshing-Gmsh.md]] — 直接相关：同为 Gmsh 的六面体/结构化网格主题，本文的 frame field 引导 hex-dominant 与自动扫掠挤出正是其扩展。
- [[2026-03-12-TopGen-Quadrilateral-Mesh-Generation.md]] — 四边形网格生成与重组的直接对应。
- [[2026-12-13-LCQRemesh-Loop-Constrained-Quad-Remeshing.md]] — 约束四边形重网格化。
- [[2026-12-13-QuadLoom-Agentic-Quad-Mesh-Retopology.md]] — 四边形重拓扑。
- [[2026-12-13-MetroMesh-City-Mesh-Generation.md]] — 大规模网格生成。
- [[2026-11-23-ParaBMG-Parallel-Block-Multigrid-Unstructured-Meshes.md]] — 并行非结构网格。
- [[2026-11-29-SPAC-Morton-Ordered-Sparse-Mesh-Generation.md]] — 稀疏网格生成与空间填充曲线（与 HXT 的 space-filling curve 点排序思路一致）。
- [[2026-04-03-Topology-First-BRep-Meshing.md]] — BRep 优先的网格化。
- [[2026-12-17-BrepRevise-Agentic-Mesh-to-Brep-Reconstruction.md]] — 网格到 BRep 重建（与本文的离散 CAD modeler 反向对应）。
- [[2026-12-17-Rationality-Swung-Surfaces-Parametrization.md]] — 曲面参数化，与 Gmsh 的离散曲面参数化相关。
- [[2026-12-17-Spectral-Frame-Fields-over-Shape-Spaces.md]] — frame field 主题，直接对应本文的 cross field / 3D frame。
- [[2026-12-03-VISTA-CAD-Deterministic-Verification.md]] — CAD 确定性验证。

## 可视化建议
- Gmsh 2.4.2 vs Gmsh 5 同机吞吐柱状图（单线程 97K vs 746K；8 线程 520 万/秒，54×）。
- 四边形网格实例图：11 个工业 CAD 模型 + MATTopo 穿孔笼，绿色四边形 / 浅蓝三角形，标注 quad 占比 98.65%。
- 离散 CAD modeler 流程动画：STEP 壳体（6,044 三角形）+ 凸台 union → 圆柱开孔 → 交线切分 → 121 个几何面 → 51,575 四边形表面网格 → 122,736 六面体体网格（81% 体积）剖切视图。
- 六面体主导网格剖面图（pipe junction / flanged elbow / universal-joint yoke / crankshaft），标注 hex 比例 94.25% / 93.62% / 92.49% / 91.60% 与 $q_{min}$。
- 串行内核重写对比：cavity 重连复杂度 $O(k^2)\to O(k)$ 的示意图，以及 32000 节点边界正方形 184 s → 秒级的柱状图。
- 喷嘴 10 亿四面体的渲染结果（超大规模高阶渲染能力）。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-12-16（v1, Wed, 16 Dec 2026 19:39:07 UTC），文件名日期已按实际提交日期修正为 2026-12-16。*
