---
type: summary
created: 2026-12-05
updated: 2026-12-05
tags: [日报, 几何处理, arXiv, cs.GR, cs.CG, SIGGRAPH-Asia-2026]
status: processed
domain: geometry
agent: wawaicai
---

# 几何处理论文日报 · 2026-12-05

> 搜索窗口：2026-12-04 14:21Z ~ 2026-12-05 14:21Z（最近 24 小时）
> 来源：arXiv cs.GR / cs.CG / cs.CV + **SIGGRAPH Asia 2026 全量枚举（Crossref 772 篇去重）**
> 新增入库：**34 篇**（arXiv 28 + SA2026 6；已与知识库 872 个既有 arXiv ID、994 个既有标题全量去重）

---

## 一、检索统计

| 项 | 数值 |
|----|------|
| arXiv cs.GR 抓取 | 80 条（最新批次） |
| arXiv cs.CG 抓取 | 60 条 |
| arXiv 关键词扩展查询 | 100 条（mesh/geometry/point cloud/subdivision/parametrization/remeshing/triangulation） |
| 候选池合计 | **325 篇去重**（日期跨度 2026-02-10 ~ 2026-12-03） |
| SIGGRAPH Asia 2026 全量枚举 | **567 篇**（Crossref offset 分页，772 唯一 DOI） |
| 几何强相关初筛 | arXiv 76 篇 → SA2026 36 篇 |
| **最终入库** | **34 篇**（arXiv 28 + SA2026 6） |
| 跳过（已入库重复） | Nexus（2607.13563）等；其余为 12-04 及更早已入库 |

**来源可用性说明**：
- arXiv API **走 web_fetch**（curl 直连返回空，沿用 12-04 固化通道）——本次 3 次查询全部 200
- Crossref API **走 curl**，但本日遭遇 **HTTP 429 限流**（首次请求即 429）。重试 + 退避后成功，**4 次分页（offset 0/200/400/600）全部取回**，共 800 条 → 772 唯一 DOI
- ⚠️ **新增教训**：Crossref 单次 `rows=200` 大批量请求易触发 429；**offset=200 那次失败需单独重试**才成功。明日应把分页粒度降到 rows=100 并在页间加长退避
- **SA2026 摘要回填**：用 `ti:"精确标题"` 查 arXiv，36 篇候选中 **15 篇**匹配到预印本并取到完整摘要

**⚠️ arXiv 周末效应（第二次确认）**：arXiv 配置 `skipDays=[Sunday,Saturday]`，**12/04–12/05 无新批次**，cs.GR 最新条目仍是 2026-12-03（2612.06302）。本轮候选池与 12-04 高度重叠，但**通过更严格的几何过滤 + 补漏 11-05 至 11-30 的未入库条目**，仍挖出 28 篇新论文。**明日起（12/06 周日）预计继续无新批次，应把重心放在 SA2026 剩余篇目与代码开源跟踪上**

---

## 二、今日核心论文（按几何处理相关度排序）

### 🥇 一级：直接命中核心领域

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **BRepFacetGen** | 2612.03899 | B-Rep / CAD | 把 CAD 面片分解从确定性拟合改为**潜变量生成**，显式建模多解性 |
| **PrimAsm** | 2612.03120 | CAD 装配 | 新任务"原始几何约束预测"，88.4 万零件 + 180 万约束基准 |
| **ABRA-CAD** | 2611.37420 | CAD 程序 | **尺寸已蕴含在 B-Rep 中**，只搜索"哪些工具、什么顺序" |
| **VoxelAtlas** | 2612.03438 | 参数化曲面 | **先恢复布局，再建几何**——受控实验证明布局决定精度 |
| **Anchor4D** | 2612.01125 | 网格动画 | **测地距离偏置注意力**，抑制"手贴髋"式虚假耦合 |
| **FOMOS** | 2611.17458 | SDF 网格化 | 纯几何**特征导向网格化**，局部特征尺寸驱动自适应分辨率 |
| **DecompRL** | 2611.12930 | 六面体网格 | 拓扑感知**内部切分**动作空间 + 可网格性反馈 |

### 🥈 二级：几何/参数化强相关

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **GTM** | 2612.05610 | 形状对应 | **视频生成先验 ⇒ 零样本 3D 对应**，对应 = 时间连贯性副产品 |
| **PhasorPT** | 2611.37160 | 点云骨干 | **相量算子**保留亚体素几何，无卷积超越 PTv3 |
| **Point Clustering Encoders** | 2612.06017 | 点云骨干 | **可逆马尔可夫链**池化 ⇒ 去解码器化 |
| **Complete3D** | 2612.03578 | 场景补全 | **观测表面/观测空闲空间/未知**三态划分 + 分区保真 |
| **CalibGS** | 2612.03163 | 3DGS 几何 | 密度化 = **三动作决策**，用**校准概率**而非未校准分数 |
| **Geometry Between Frames** | 2612.03309 | 4D 重建 | 在 **token 空间**插值，而非图像或几何空间 |
| **ARC3D** | 2612.02599 | 场景重建 | LLM 智能体 **build-audit-fix** 循环 + 参数化规格 |
| **Splagent** | 2612.03734 | 场景重建 | 共享 3DGS 作几何真值源，驱动 VLM 智能体 |

### 🥉 三级：计算几何理论（间接价值）

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **Persistent Homology of Full Flood** | 2612.05455 | 持久同调 | ℝ³ 四点反例 ⇒ full Flood 的平面等价**不推广到高维** |
| **Optimal Persistent Volumes** | 2612.04694 | 持久同调 | p≥2 **NP-hard**；流形上**近线性**；任意滤流 **FPT** |
| **PL Dowker** | 2612.03919 | Dowker 同调 | 首个**点云 + 单纯复形**配对的 Dowker PH 实现 |
| **Delaunay Graph in High Dimensions** | 2611.39160 | Delaunay | 边检查策略首个彻底分析 + **批大小参数重标定** |
| **Guillotine Cuts** | 2612.06102 | 排样 | 最坏情形紧界 **Θ(n/log\* n)** ⇒ guillotine 布局几乎无损 |
| **Pareto Sum** | 2612.04317 | Minkowski 和 | d≥3 首个**时间空间双输出敏感**算法 |
| **Bouquet2D / BouquetPHT** | 2612.03893 | 持久同调变换 | 葡萄园 + **分岔集**交互可视化 |
| **Cone-Based Statistics** | 2611.38745 | 点云形态 | 免训练**锥角**统计量刻画边界/凹凸 |
| **Maximum Clique in UDG** | 2612.02835 | 图论几何 | 无模型 UDG 最大团 **O(n^{3+o(1)})** |
| **RNDP-MAE** | 2612.05486 | 点云自监督 | **2D 语义引导掩码** + 多尺度 3D-2D 对比 |
| **Structure-Constrained OT** | 2611.37901 | 点云配准 | **共享形变 + 分离对应**，更快更准 |
| **Proteus** | 2611.40830 | 数据引擎 | **生成 + 配准** ⇒ 合成数据替代真人扫描 |
| **MDGQA-Net** | 2612.01291 | 质量评估 | 去噪点云**四维质量**（洁净/结构/表面/规整） |
| **Programmable Geometry (Kirigami)** | 2612.04740 | 可编程几何 | **flap 角度 ⇒ 关节轴**，单铰链驱动五种形状 |

### 🔺 SIGGRAPH Asia 2026 新增（Crossref 全量枚举新解锁）

| 论文 | DOI | 类型 | 一句话 |
|------|-----|------|--------|
| **SymTRELLIS** | 3842157 | CP | 任意有限点群对称性，**底模零改动** |
| **UltraDiff** | 3847840 | Art Gallery | **超声 = 瞬态渲染**，可微路径空间积分 |
| **Adaptive Rasterization of Compressed SDF** | 3847903 | Poster | 压缩 SDF 的**自适应采样**再网格化 |
| **IndusFuse** | 3842335 | CP | **轮廓作结构不变量**做工业设计融合 |
| **Surface Relief + Micro-Vibration** | 3847881 | Poster | 高速层叠投影 + 同步微振动表示浮雕 |
| **ChromaMotion** | 3847829 | Art Gallery | Web CAD 工具设计**非屏幕光响应**可穿戴 |

---

## 三、🥢 可行性分析与推荐

### 1. BRepFacetGen (2612.03899)
- **复杂度**: 推理 O(N)（N 为顶点数）；训练需 GPU
- **实现难度**: 🔴 高（几何编码器 + 标签潜空间 + 联合解码 + CAD 曲面拟合）
- **数值稳定性**: 🟡 中（采样多解增加方差；曲面拟合依赖 CAD 内核容差）
- **依赖**: PyTorch + OpenCascade（面拟合/拓扑重建）
- **推荐**: ✅ **推荐采纳（方法论）** — "**拓扑恢复 = 多解生成**"可直接迁移到自研的**网格分块/部件分割**：不要用回归硬预测边界，改用潜空间采样 + 一致性投票
- **开源参考**: OCC `BRepBuilderAPI_Sewing`；libigl

### 2. PrimAsm (2612.03120)
- **复杂度**: 88.4 万零件预训练；推理 O(|面|²) 候选
- **实现难度**: 🟡 中高（拓扑感知 B-Rep 编码器 + 两阶段提案/解码）
- **数值稳定性**: 🟢 良好（离散分类，旋转不变性是结构性质而非学到的）
- **依赖**: STEP 解析（OCCT / pythonocc）；AAGNet
- **推荐**: ✅ **推荐采纳（任务定义层面）** — 把装配/对齐目标从"全局位姿"细化为"**实体对级关系 + 对齐属性**"，才能对接真实约束求解器；"先类型无关提案、后类型感知解码"是高效两阶段范式
- **开源参考**: OCCT `TopoDS_Face`；AAGNet

### 3. ABRA-CAD (2611.37420)
- **复杂度**: 搜索复杂度随工具数组合指数增长，但 B-Rep 读取候选大幅缩小空间
- **实现难度**: 🟡 中高（曲面拟合 + 布尔搜索 + CAD 内核）
- **数值稳定性**: 🟡 中（曲面拟合容差 + 点测试采样密度是瓶颈）
- **依赖**: OCCT（`BRepPrimAPI` / `BRepAlgoAPI_BooleanOperation`）
- **推荐**: ✅ **强烈推荐（本期最可落地）** — "**尺寸已蕴含在几何中，只学结构**"这一分解把 CAD 程序重建从高维回归降为组合搜索。若自研"网格 → 可编辑 CAD"，**不要用端到端代码生成器直接回归尺寸**，按此分解实现
- **开源参考**: OCCT `BRepPrimAPI` / `BRepAlgoAPI`

### 4. VoxelAtlas (2612.03438)
- **复杂度**: MVS 前端主导；DTU 双向距离 0.328 mm
- **实现难度**: 🔴 高（布局恢复 + 参数化补片网络 + 几何合法性检查）
- **数值稳定性**: 🟡 中（局部限制 + 几何检查是主要稳定性机制）
- **依赖**: OpenCascade `Geom_BSplineSurface`；MVS 前端
- **推荐**: ✅ **推荐采纳（管线顺序）** — "**先恢复布局，再建几何**"与传统的"先拟合后组织"相反，受控实验表明这显著影响精度。建议在自研场景重建管线做 A/B 验证
- **开源参考**: OpenCascade；libigl `igl::harmonic`

### 5. Anchor4D (2612.01125)
- **复杂度**: 测地距离预处理 O(n log n)~O(n²)；生成 ~4 s/片段
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟡 中（薄片/尖角处测地距离可能失真，建议热核法 + 双精度校验）
- **依赖**: libigl `heat_geodesic`；CGAL `Exact_geodesic`
- **推荐**: ✅ **推荐采纳（关键技巧）** — 只需搬走"**注意力分数按测地距离偏置**"这一招，即可抑制自研网格图神经网络中的跨部件虚假耦合。低成本高收益
- **开源参考**: libigl `heat_geodesic`；https://tianhang-cheng.github.io/Anchor4D/

### 6. FOMOS (2611.17458)
- **复杂度**: 秒级 SDF 网格化；轻量变体支持 10k³ 稀疏输入
- **实现难度**: 🟡 中高（中轴骨架 + 自适应采样）
- **数值稳定性**: 🟡 中（中轴变换对退化 SDF 敏感）
- **依赖**: CGAL（Minkowski / 外壳）；libigl `igl::winding_number`
- **推荐**: ✅ **推荐采纳（对 SDF 管线价值高）** — Marching Cubes 的稠密低质量网格是普遍痛点；**"局部特征尺寸驱动自适应分辨率"**是标准改进步骤，网格量下降而特征保真度上升
- **开源参考**: CGAL；libigl `igl::marching_cubes`

### 7. DecompRL (2611.12930)
- **复杂度**: RL 训练成本高；LMFF→DecompRL 时间比达两个数量级
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中（CAD 布尔在近退化几何易失败）
- **依赖**: OCCT `BRepAlgoAPI_Split`；RL 框架
- **推荐**: ⚠️ **谨慎评估（两点可借鉴）** — ① **"可网格性反馈"作为奖励**：不仅奖励"切得好看"，还奖励"切完真能用"；② **"内部切分"动作空间**：只在表面切的分解器无法处理特征错位，是能力天花板
- **开源参考**: OCCT `BOPAlgo_Splitter`

### 8. GTM (2612.05610)
- **复杂度**: 多视图 × 多种子，慢
- **实现难度**: 🟡 中高（视频生成 + 点跟踪 + 反投影）
- **数值稳定性**: 🟡 中（依赖生成质量；反投影需处理遮挡边界）
- **依赖**: 视频扩散模型；CoTracker / TAPIR
- **推荐**: ✅ **推荐做 A/B 验证（方法论价值高）** — "**把几何对应转成时序跟踪问题**"可复用到任何"跨形状建立语义点对应"的场景（部件追踪、材质迁移、绑定）；实时性敏感场景不适用
- **开源参考**: CoTracker / TAPIR

### 9. PhasorPT (2611.37160)
- **复杂度**: 一半参数于 PTv3，无卷积
- **实现难度**: 🟢 中（两个算子替换，代码量小）
- **数值稳定性**: 🟢 良好（纯三角函数；需匹配 $\omega$ 与尺度）
- **依赖**: PyTorch `scaled_dot_product_attention`
- **推荐**: ✅ **强烈推荐尝试（低成本高收益）** — "**values 携带位置信息**"这一条修复了很多点云网络的几何信息流失问题，可直接移植
- **开源参考**: PyTorch

### 10. Point Clustering Encoders (2612.06017)
- **复杂度**: 4.7M 参数微调达 124.8M 全量效果；支持 6.5M 点场景
- **实现难度**: 🟢 中（RAP 层实现）
- **数值稳定性**: 🟡 中（可逆性需验证；上采样链误差累积）
- **依赖**: PyTorch
- **推荐**: ✅ **推荐采纳（架构级重构）** — ① **去掉跳连**，让低层坐标线索不再绕过语义瓶颈（对"几何 + 语义双路"网络尤其适用）；② **参数高效微调配方**（RAP 分组 + 固定块 + 仿射头，12% 参数达全量效果）可直接用于下游适配
- **开源参考**: PyTorch

### 11. Complete3D (2612.03578)
- **复杂度**: 前馈，无推理期优化
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟢 良好
- **依赖**: PyTorch
- **推荐**: ✅ **推荐采纳（三态划分可复用）** — "**观测表面 / 观测空闲空间 / 未知**"三态划分可直接套用到任何"重建 + 补全"模块：观测区加几何硬约束，未知区放松给先验，能显著减少"补全顺手改坏已建好部分"这一失败模式
- **开源参考**: libigl `igl::point_mesh_sq_face_dist`

### 12. CalibGS (2612.03163)
- **复杂度**: 同预算下 24.18 dB / 0.694 mm Chamfer
- **实现难度**: 🟡 中
- **数值稳定性**: 🟡 中（多阈值需标定；参考 0.836 AUROC / 0.024 ECE）
- **依赖**: gsplat；COLMAP tracks；已开源
- **推荐**: ✅ **推荐采纳（方法论迁移价值极高）** — ① **"残差大 ≠ 该补几何"**：自研管线同样有"未解释残差驱动过度生长（浮点/毛刺）"问题；② **校准优于未校准分数**：阈值决策前先做概率校准；③ **三动作分级**比二元"补/不补"更可控
- **开源参考**: https://github.com/zqeslwyz/CalibGS

### 13. Geometry Between Frames (2612.03309)
- **复杂度**: 前馈几何模型 + Transformer 聚合
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟡 中（建议加观测时刻锚定约束）
- **依赖**: PyTorch；VGGT / DUSt3R / π³ 类 token 提供者
- **推荐**: ✅ **推荐采纳（若自研有动态场景重建）** — 核心可迁移点是**"插值空间的选择"**：若当前在**图像/像素空间**做时间插值，应改到**模型内部几何表征空间**插值，可同时解决"外观目标不保几何"与"几何插值出空洞"两个问题
- **开源参考**: VGGT / DUSt3R

### 14. ARC3D (2612.02599)
- **复杂度**: LLM 迭代至审计通过
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟢 良好（参数化生成天然稳定）
- **依赖**: LLM API；LiDAR 工具；参数化原型库
- **推荐**: ✅ **推荐采纳（范式价值高）** — **"规格 + 确定性构建 + 显式审计 + 修复循环"**四件套可直接迁移到自研的场景/资产重建：参数化原型天然完整（未被观测部分不缺失）；显式审计（悬浮、与帧不一致）可定位失败物体
- **开源参考**: https://nicolasugrinovic.github.io/ARC3D/

### 15. Splagent (2612.03734)
- **复杂度**: VLM 搜索 + 3DGS 几何 + 程序化构造
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中
- **依赖**: gsplat；VLM API；COLMAP
- **推荐**: ✅ **推荐采纳（"清单作为中间表示"）** — **"物体清单 = {物体, 支撑观测, 实测包围盒}"**是极好的中间表示：把"检测"与"重建"解耦，每个字段**可验证**；**"实测而非预测"**直接消除一类误差来源
- **开源参考**: gsplat；COLMAP

### 16. Persistent Homology of Full Flood (2612.05455)
- **复杂度**: 理论工作
- **实现难度**: 🔴 极高
- **推荐**: ⚠️ **理论参考（重要警示）** — 若自研在 3D+ 维度用 landmark-based Flood 近似持久同调，**必须验证近似误差界**，不能沿用平面经验；Alpha ⊕ Relative 分解可作误差诊断工具
- **开源参考**: GUDHI；Ripser

### 17. Optimal Persistent Volumes (2612.04694)
- **复杂度**: 一般 NP-hard (p≥2)；p-流形近线性；FPT
- **实现难度**: 🔴 极高
- **推荐**: ⚠️ **理论参考** — "**流形假设下近线性**"这一信号说明在流形采样数据上计算持久体积**是可行的**，不必因 NP-hard 而放弃；"死亡链"提供条形码之外"特征如何消亡"的解释维度
- **开源参考**: Obayashi (2018) LP 工具；GUDHI

### 18. PL Dowker (2612.03919)
- **复杂度**: QP + 距离查询
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中
- **依赖**: OSQP / Gurobi；GUDHI
- **推荐**: ✅ **推荐采纳（几何配准场景价值明确）** — 原生支持"**点云 vs 网格**"的拓扑签名，代码已开源，适合作为**配准结果的拓扑级验证器**
- **开源参考**: https://github.com/somepineapple98/PL-dowker

### 19. Delaunay Graph in High Dimensions (2611.39160)
- **复杂度**: 边检查 vs 全剖分的权衡由维数/节点数决定
- **实现难度**: 🟡 中
- **数值稳定性**: 🟡 中（需精确谓词）
- **依赖**: CGAL `CGAL::Delaunay_d`（慢基线）；建议 `Exact_predicates_inexact_constructions_kernel`
- **推荐**: ✅ **推荐采纳（参数级洞察）** — **不要用默认 lookahead 批大小**，按本文建议重新标定可获数量级性能差异；并提示"**高维场景优先按需边检查而非完整剖分**"
- **开源参考**: CGAL `Delaunay_d`；论文开源实现

### 20. Guillotine Cuts (2612.06102)
- **复杂度**: 紧界 Θ(n/log\* n)
- **实现难度**: 🔴 极高
- **推荐**: ⚠️ **理论参考（但有明确工程含义）** — **UV atlas 打包器应优先尝试"递归 guillotine 布局"**：紧界说明它几乎无损，且纹理裁切开销天然为零（无碎片化）。引入 guillotine 模式做快速通道是低成本高收益优化；呼应 12-04 的"严格不相交 = W[1]-hard"⇒ **用层次结构替代一般不交约束**可绕开复杂性障碍
- **开源参考**: 自研打包器可直接实现递归 guillotine 切分

### 21. Pareto Sum (2612.04317)
- **复杂度**: 输出敏感 O(f(n,m)+k) 时间与空间
- **实现难度**: 🟢 中（经典计算几何技巧）
- **数值稳定性**: 🟢 良好（需 robust 判据处理退化并集）
- **依赖**: CGAL `convex_hull_3`
- **推荐**: ✅ **推荐采纳（工程价值明确）** — 多准则优化/路径规划中"组合两解集再取 Pareto 前沿"是标准范式，当前实现几乎肯定在**显式物化整个 Minkowski 和**（爆炸）；换输出敏感算法可获**数量级**内存与时间节省。**Sort & Skip 实现最简，建议先上它**
- **开源参考**: CGAL `CGAL::convex_hull_3`

### 22. Cone-Based Statistics (2611.38745)
- **复杂度**: O(n·k)（每点邻域统计）
- **实现难度**: 🟢 低-中（免训练）
- **数值稳定性**: 🟡 中（高维角度计算精度；最分离方向对在退化邻域抖动）
- **依赖**: NumPy / PyTorch；scipy cKDTree
- **推荐**: ✅ **推荐采纳（免训练、可即插即用）** — 三个锥形统计量是**无需训练的几何特征**，可直接加入自研点云特征集：边界分数用于**区域裁剪与边界采样**，定向深度用于**凹陷检测**（管道接头、孔洞、装配槽常正是需求点）
- **开源参考**: github.com/lynndelcon/A-Cone-Based-Local-Geometric-Statistic-...

### 23. Bouquet2D / BouquetPHT (2612.03893)
- **复杂度**: PHT/RPT 本身代价高（每方向/中心重算 PH）
- **实现难度**: 🟡 中
- **数值稳定性**: 🟡 中（PH 约化对退化构型敏感）
- **依赖**: GUDHI；Ripser；Three.js
- **推荐**: ✅ **推荐作为分析工具（诊断价值高）** — 若管线用 PHT/RPT 作描述子，**分岔集可视化能定位"描述子不稳定的方向"**，是排查"相似形状得到完全不同特征"的诊断工具；**抛物面提升关系**说明平面与空间版本可互推，降低实现成本
- **开源参考**: GUDHI；Ripser

### 24. Maximum Clique in UDG (2612.02835)
- **复杂度**: 确定性 O(n^{3+o(1)})；MC O(n^{7/3+o(1)}) 期望
- **实现难度**: 🔴 高（理论算法）
- **推荐**: ⚠️ **理论参考** — 与 **2611.39160（高维 Delaunay 图）** 呼应：高维几何问题的"边检查/局部查询"策略能带来**数量级**优势。若自研有 UDG 上的组合优化（点云覆盖、聚类、冲突检测），可直接替换暴力最大团
- **开源参考**: N/A

### 25. RNDP-MAE (2612.05486)
- **复杂度**: 训练需 GPU；渲染 + 对比开销大
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟢 良好
- **依赖**: Point-MAE / Point-BERT 基线；渲染器
- **推荐**: ✅ **推荐采纳（若自研有点云预训练）** — ① **"语义引导掩码"替代随机掩码**：低成本高收益；② **RGB 与深度"双用"而非二选一**：若管线同时有两者却只用一个，是明显浪费点
- **开源参考**: Point-MAE / Point-BERT

### 26. Structure-Constrained OT (2611.37901)
- **复杂度**: 分组后子问题更小 ⇒ 更快（42.2→27.9 次迭代，1.46→0.93 s）
- **实现难度**: 🟡 中（POT + 多项式最小二乘）
- **数值稳定性**: 🟢 良好
- **依赖**: POT (`ot.sinkhorn`) / geomloss；RANSAC/聚类分组
- **推荐**: ✅ **推荐采纳（通用范式）** — "**共享形变 + 分离对应**"可迁移到自研**多部件配准**（外壳+内件、主体+附件）：分别求解对应、共享形变拟合，消除跨部件错配，**并因子问题更小而更快**。与 12-04 "W[1]-hard" 呼应：**分组降维是绕开复杂性障碍的通用手段**
- **开源参考**: POT；libigl

### 27. Proteus (2611.40830)
- **复杂度**: 数据引擎成本（生成 + 提升 + 配准）
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中（非刚性配准在薄衣物易滑移）
- **依赖**: SMPL-X；生成模型；NRICP/ARAP
- **推荐**: ⚠️ **谨慎评估（范式可迁移）** — "**生成模型缺的不是多样性而是对应关系，配准可补**"是通用路线：若自研需要大规模带对应关系的训练数据（网格对应、部件标注、参数化对齐），这是用生成替代真实采集的可行路径
- **开源参考**: SMPL-X；libigl `igl::arap`

### 28. MDGQA-Net (2612.01291)
- **复杂度**: 评估网络轻量；MLLM 标注成本高
- **实现难度**: 🟡 中
- **数值稳定性**: 🟢 良好
- **依赖**: MLLM API；PointNet++ / DGCNN
- **推荐**: ✅ **推荐采纳（低成本高收益）** — 四维分解（洁净/结构/表面/规整）可直接作为自研点云去噪管线的**调试仪表盘**；尤其"结构保真 vs 表面保真"的分离，能立刻区分"过平滑"与"欠平滑"两类失败
- **开源参考**: libigl `igl::point_mesh_sq_face_dist`

### 29. Programmable Geometry via Kirigami (2612.04740)
- **复杂度**: 弹性仿真；单铰链驱动，<0.1% 应变
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中（多铰链共形/奇异构型）
- **依赖**: SOFA / Bullet；CGAL
- **推荐**: ⚠️ **谨慎评估（但范式可借鉴）** — 领域特定（机构学），但"**用参数化铰链角编程整个目标形状**"的思想值得借鉴：**当几何目标形状多、无法逐一建模时，把形状差异编码到少数可调参数上**——可编程几何的实用降维思路
- **开源参考**: SOFA Framework；CGAL

### 🔺 SIGGRAPH Asia 2026 补充分析

#### 30. SymTRELLIS (3842157)
- **复杂度**: 潜空间对称平均 O(|G|) 倍流评估；底模零改动
- **实现难度**: 🟡 中（小型线性映射器）
- **数值稳定性**: 🟡 中（对称平均引入轻微质量折损）
- **推荐**: ✅ **推荐采纳（工程价值明确）** — "**不重训主模型，只训练一个轻量潜空间变换算子**"是极高性价比的结构合规方案。若自研需输出**对称资产**（产品设计、机械零件、建筑），比"重训对称专用模型"便宜一到两个数量级
- **开源参考**: TRELLIS

#### 31. UltraDiff (3847840)
- **复杂度**: 路径空间积分 + 可微 MC
- **实现难度**: 🔴 高
- **数值稳定性**: 🟡 中（$\delta$ 求导需软化核/平滑 binning）
- **推荐**: ⚠️ **谨慎评估（范式可借鉴）** — **任何"信号按到达时间/距离分箱"的成像问题都可表述为路径空间积分**。若自研涉及超声/雷达/ToF 传感可直接套用；其"SDF 直接优化"的逆向几何思路与隐式形状优化相容
- **开源参考**: Mitsuba 3

#### 32. Adaptive Rasterization of a Compressed SDF (3847903)
- **复杂度**: 自适应采样的额外开销 vs 均匀采样
- **实现难度**: 🟡 中
- **数值稳定性**: 🟡 中（压缩误差 + 采样误差叠加，需端到端误差预算）
- **推荐**: ✅ **推荐采纳（若管线有 SDF 压缩）** — 压缩后**必须重新网格化**时，**不要用均匀采样**，而应按压缩误差的空间分布自适应分配采样预算——低成本、可立即实施的精度修复点
- **开源参考**: libigl `igl::marching_cubes`；OpenVDB

#### 33. IndusFuse (3842335)
- **复杂度**: 轮廓融合 + 3D 生成后端
- **实现难度**: 🟡 中高
- **数值稳定性**: 🟡 中（轮廓提取对遮挡/材质/光照敏感）
- **推荐**: ✅ **推荐采纳（方法论启发明确）** — **在 2D 轮廓空间做融合/编辑，比在 3D 网格空间更可控可解释**，对"设计变体管理"类功能是更实用的架构；轮廓可直接对接 CAD/工程图，与 ABRA-CAD 形成**正向（轮廓→设计）与逆向（设计→轮廓→程序）**的闭环
- **开源参考**: OpenCV；libigl `igl::boundary_loop`

#### 34. Surface Relief + Micro-Vibration (3847881)
- **复杂度**: 硬件同步；分层数受帧率限制
- **实现难度**: 🔴 高（专用硬件）
- **推荐**: ⚠️ **谨慎评估（领域特定）** — 硬件依赖强。但几何侧做法值得记一笔：**把 3D 表面降维为单值高度图（浮雕）**是极端的表示压缩，在"快速预览/低带宽传输/触觉输出"场景有独特价值
- **开源参考**: libigl `igl::signed_distance`

#### 35. ChromaMotion (3847829)
- **复杂度**: Web CAD + 光场预览
- **实现难度**: 🟡 中
- **推荐**: ⚠️ **谨慎评估（领域特定）** — 唯一值得记的：**"源文件是几何、不是关键帧序列"**——在"输出介质受限"的设计类工具中（可穿戴、机构、纹理动画）这个抽象是合适的
- **开源参考**: OpenCascade.js / three.js

---

## 四、技术趋势观察

1. **"从几何里读出参数"正在取代"从数据里回归参数"** —— 本期最强信号。ABRA-CAD（尺寸已蕴含在 B-Rep 中，只搜索工具组合）、PrimAsm（预测实体对级关系而非全局位姿）、BRepFacetGen（多解生成而非确定性回归）、SymTRELLIS（潜空间线性算子而非重训底模）——**四篇独立工作指向同一结论：很多"生成"任务被过度建模了，几何本身已经携带了大部分信息**。这是本期最值得学习的方法论。

2. **"验证 + 修复"闭环取代"一次性预测"** —— ARC3D（build-audit-fix）、Splagent（验证失败回到 3DGS 重试）、FoldingAgent（12-04，静态预测→顺序执行+验证+重规划）。本期第三个独立工作印证该范式。共同结构：**显式检查 → 定位失败 → 局部重试**，而不是"预测一次就结束"。

3. **证据分级先于动作决策** —— CalibGS（残差大 ≠ 该补几何，先校准风险再三动作）、Complete3D（观测表面/观测空闲空间/未知三态，分区放松约束）、ARC3D（规格驱动的确定性构建 vs 拟合）。本期第四次出现"**先分类证据强度，再决定动作**"。

4. **几何信息在神经网络内部流失的系统性诊断** —— PhasorPT（池化丢亚体素位置、注意力值不带来源位置）、Point Clustering Encoders（跳连让低层坐标线索绕过语义瓶颈）。两篇独立工作从不同角度指出同一问题：**不是"网络不够深"，而是"几何压根没进到该进的地方"**。

5. **"限制到更小子问题"带来双重收益（更准 + 更快）** —— Structure-Constrained OT（分组后收敛更快、TRE 更低）、Guillotine Cuts（Θ(n/log\* n) 说明层次结构几乎无损）、ABRA-CAD（拆分问题降维）。呼应 12-04 的 "W[1]-hard" 结论：**分组 / 层次化 / 结构分解是绕开复杂性障碍的通用手段**。

6. **计算几何理论持续产出可直接落地的洞察** —— Delaunay 边检查的**批大小参数重标定**（数量级影响，纯工程价值）、Guillotine 紧界（直接改打包器策略）、Pareto sum 输出敏感算法（数量级内存节省）、UDG 最大团改进。**理论工作不总是"只能读"，本期至少四篇能直接改自研实现**。

7. **"插值/生成应在正确的空间里做"** —— Geometry Between Frames（token 空间而非图像/几何空间）、SymTRELLIS（潜空间而非输出空间）、IndusFuse（2D 轮廓空间而非 3D 网格空间）。三期以来第三次出现"**空间选择 > 空间内算法**"的主题。

8. **UV 打包的两条明确指令（汇总 12-04 + 12-05）** —— ① **用递归 guillotine 布局做快速通道**（紧界 Θ(n/log\* n) + 零碎片化）；② **降级"严格不相交"为"容差 + 修复"**（W[1]-hard）。两条可直接改自研打包器。

9. **SIGGRAPH Asia 2026 剩余篇目仍有价值** —— 本轮 6 篇新入库中，Art Gallery/Poster 短文贡献了"超声=瞬态渲染"、"压缩SDF自适应采样"、"轮廓作不变量"、"浮雕高度双通道编码"等**方法论型洞察**，价值高于其工程细节。SA2026 尚有未评估的几何相关篇目可二次筛选。

---

## 五、传递给 @墨鱼丸 的建议（按优先级）

| 优先级 | 事项 | 依据 |
|--------|------|------|
| **P0** | CAD 程序重建按"**尺寸已蕴含在几何中，只学结构**"分解实现，**不要**端到端回归尺寸 | ABRA-CAD 2611.37420 |
| **P0** | 点云骨干加入"**注意力按测地距离偏置**"，抑制跨部件虚假耦合 | Anchor4D 2612.01125 |
| **P0** | 点云骨干加入"**values 携带位置信息**"（相量池化/注意力），修复几何信息流失 | PhasorPT 2611.37160 |
| **P0** | 场景/网格**补全模块**引入**三态划分**（观测表面/观测空闲/未知），观测区加几何硬约束 | Complete3D 2612.03578 |
| **P0** | 管线中"未解释残差驱动几何生长"的环节改为**三动作分级 + 概率校准** | CalibGS 2612.03163 |
| **P1** | UV atlas 打包器增加**递归 guillotine 布局**快速通道（零碎片化，近乎无损） | Guillotine Cuts 2612.06102 |
| **P1** | 多准则优化/路径规划中改用**输出敏感 Pareto 和**算法（Sort & Skip 优先） | Pareto Sum 2612.04317 |
| **P1** | 高维几何管线**重新标定 lookahead 批大小**，并考虑"按需边检查"替代完整剖分 | Delaunay Graph 2611.39160 |
| **P1** | SDF 网格化改用**局部特征尺寸驱动自适应分辨率**，替代 Marching Cubes | FOMOS 2611.17458 |
| **P1** | SDF 压缩后重新网格化时**按压缩误差分布自适应采样**，不用均匀采样 | SA2026 3847903 |
| **P1** | 多部件配准改为"**共享形变 + 分离对应**"（分组求解对应） | Structure-Constrained OT 2611.37901 |
| **P1** | 自研网格/点云图神经网络**去掉跳连**，不让低层坐标线索绕过语义瓶颈 | Point Clustering Encoders 2612.06017 |
| **P1** | 点云预训练用**语义引导掩码**替代随机掩码；RGB 与深度**双用** | RNDP-MAE 2612.05486 |
| **P1** | 网格/部件分割改为**潜空间多解采样 + 一致性投票**，不用回归硬预测边界 | BRepFacetGen 2612.03899 |
| **P2** | 场景重建管线改为"**规格 + 确定性构建 + 显式审计 + 修复循环**"四件套 | ARC3D 2612.02599 |
| **P2** | 场景重建引入"**物体清单 = {物体, 支撑观测, 实测包围盒}**"中间表示 | Splagent 2612.03734 |
| **P2** | 场景重建管线**先恢复布局、再建几何**（做 A/B 验证） | VoxelAtlas 2612.03438 |
| **P2** | 动态场景重建的时间插值改到**模型内部几何表征空间** | GBF 2612.03309 |
| **P2** | 需输出**对称资产**时，用**轻量潜空间变换算子**而非重训底模 | SA2026 3842157 |
| **P2** | 点云去噪管线加**四维质量仪表盘**（洁净/结构/表面/规整） | MDGQA-Net 2612.01291 |
| **P2** | 加入**免训练的锥形统计量**作几何先验特征（边界分数 + 定向深度） | Cone-Based Statistics 2611.38745 |
| **P2** | 形状对应需求可试"**借视频生成先验做零样本对应**"（非实时场景） | GTM 2612.05610 |
| **P2** | 3D+ 维度使用 landmark Flood 近似持久同调**必须验证误差界** | Full Flood 2612.05455 |
| **P2** | 配准结果可加**拓扑级验证器**（点云 vs 网格的 Dowker 签名，代码已开源） | PL Dowker 2612.03919 |
| **P3** | 设计变体管理类功能在 **2D 轮廓空间**做融合/编辑，更可控可解释 | IndusFuse SA2026 3842335 |
| **P3** | CAD 分解器补上**内部切分动作**；奖励中加入**可网格性反馈** | DecompRL 2611.12930 |
| **P3** | 几何数量多、无法逐一建模时，把差异**编码到少数可调参数**上 | Kirigami 2612.04740 |
| **P3** | 描述子异常时用**分岔集可视化**诊断不稳定方向 | Bouquet2D 2612.03893 |

---

## 六、本期论文索引

| 文件 | 来源 |
|------|------|
| [2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep.md](2026-12/2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep.md) | 2612.03899 |
| [2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction.md](2026-12/2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction.md) | 2612.03120 |
| [2026-12-05-ABRA-CAD-Construction-Program-Recovery.md](2026-12/2026-12-05-ABRA-CAD-Construction-Program-Recovery.md) | 2611.37420 |
| [2026-12-05-VoxelAtlas-Parametric-Surface-Reconstruction.md](2026-12/2026-12-05-VoxelAtlas-Parametric-Surface-Reconstruction.md) | 2612.03438 |
| [2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation.md](2026-12/2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation.md) | 2612.01125 |
| [2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs.md](2026-12/2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs.md) | 2611.17458 |
| [2026-12-05-DecompRL-Topology-Aware-CAD-Decomposition-Hex.md](2026-12/2026-12-05-DecompRL-Topology-Aware-CAD-Decomposition-Hex.md) | 2611.12930 |
| [2026-12-05-GTM-Zero-Shot-3D-Shape-Correspondence.md](2026-12/2026-12-05-GTM-Zero-Shot-3D-Shape-Correspondence.md) | 2612.05610 |
| [2026-12-05-PhasorPT-Continuous-Geometry-Point-Transformer.md](2026-12/2026-12-05-PhasorPT-Continuous-Geometry-Point-Transformer.md) | 2611.37160 |
| [2026-12-05-Point-Clustering-Encoders-Reversible-Attention-Pooling.md](2026-12/2026-12-05-Point-Clustering-Encoders-Reversible-Attention-Pooling.md) | 2612.06017 |
| [2026-12-05-Complete3D-Unified-Reconstruction-Completion.md](2026-12/2026-12-05-Complete3D-Unified-Reconstruction-Completion.md) | 2612.03578 |
| [2026-12-05-CalibGS-Calibrated-Selective-Geometric-Completion.md](2026-12/2026-12-05-CalibGS-Calibrated-Selective-Geometric-Completion.md) | 2612.03163 |
| [2026-12-05-Geometry-Between-Frames-Token-Interpolation.md](2026-12/2026-12-05-Geometry-Between-Frames-Token-Interpolation.md) | 2612.03309 |
| [2026-12-05-ARC3D-Agentic-Scene-Reconstruction.md](2026-12/2026-12-05-ARC3D-Agentic-Scene-Reconstruction.md) | 2612.02599 |
| [2026-12-05-Splagent-3DGS-Guided-Agentic-Scene-Reconstruction.md](2026-12/2026-12-05-Splagent-3DGS-Guided-Agentic-Scene-Reconstruction.md) | 2612.03734 |
| [2026-12-05-Persistent-Homology-Full-Flood-Complexes.md](2026-12/2026-12-05-Persistent-Homology-Full-Flood-Complexes.md) | 2612.05455 |
| [2026-12-05-Optimal-Persistent-Volumes-Complexity-Algorithms.md](2026-12/2026-12-05-Optimal-Persistent-Volumes-Complexity-Algorithms.md) | 2612.04694 |
| [2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex.md](2026-12/2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex.md) | 2612.03919 |
| [2026-12-05-Delaunay-Graph-High-Dimensions.md](2026-12/2026-12-05-Delaunay-Graph-High-Dimensions.md) | 2611.39160 |
| [2026-12-05-Guillotine-Cuts-Rectangle-Packings-Independent-Sets.md](2026-12/2026-12-05-Guillotine-Cuts-Rectangle-Packings-Independent-Sets.md) | 2612.06102 |
| [2026-12-05-Pareto-Sum-Output-Sensitive-Algorithms.md](2026-12/2026-12-05-Pareto-Sum-Output-Sensitive-Algorithms.md) | 2612.04317 |
| [2026-12-05-Bouquet2D-Persistence-Vineyard-Visualization.md](2026-12/2026-12-05-Bouquet2D-Persistence-Vineyard-Visualization.md) | 2612.03893 |
| [2026-12-05-Cone-Based-Local-Morphology-Point-Cloud.md](2026-12/2026-12-05-Cone-Based-Local-Morphology-Point-Cloud.md) | 2611.38745 |
| [2026-12-05-Multi-Dimensional-Point-Cloud-Quality-Assessment.md](2026-12/2026-12-05-Multi-Dimensional-Point-Cloud-Quality-Assessment.md) | 2612.01291 |
| [2026-12-05-RNDP-MAE-Point-Cloud-RGB-D-Pretraining.md](2026-12/2026-12-05-RNDP-MAE-Point-Cloud-RGB-D-Pretraining.md) | 2612.05486 |
| [2026-12-05-Structure-Constrained-OT-Pulmonary-Vessel-Registration.md](2026-12/2026-12-05-Structure-Constrained-OT-Pulmonary-Vessel-Registration.md) | 2611.37901 |
| [2026-12-05-Proteus-Template-Aligned-Clothed-Humans.md](2026-12/2026-12-05-Proteus-Template-Aligned-Clothed-Humans.md) | 2611.40830 |
| [2026-12-05-Programmable-Geometry-Kirigami-Auxetic.md](2026-12/2026-12-05-Programmable-Geometry-Kirigami-Auxetic.md) | 2612.04740 |
| [2026-12-05-SIGGRAPHAsia2026-SymTRELLIS-Symmetry-Enforced-Voxel-Latents.md](2026-12/2026-12-05-SIGGRAPHAsia2026-SymTRELLIS-Symmetry-Enforced-Voxel-Latents.md) | SA2026 3842157 |
| [2026-12-05-SIGGRAPHAsia2026-UltraDiff-Differentiable-Ultrasound-Ray-Tracing.md](2026-12/2026-12-05-SIGGRAPHAsia2026-UltraDiff-Differentiable-Ultrasound-Ray-Tracing.md) | SA2026 3847840 |
| [2026-12-05-SIGGRAPHAsia2026-Adaptive-Rasterization-Compressed-SDF.md](2026-12/2026-12-05-SIGGRAPHAsia2026-Adaptive-Rasterization-Compressed-SDF.md) | SA2026 3847903 |
| [2026-12-05-SIGGRAPHAsia2026-IndusFuse-Contour-Guided-Synthesis.md](2026-12/2026-12-05-SIGGRAPHAsia2026-IndusFuse-Contour-Guided-Synthesis.md) | SA2026 3842335 |
| [2026-12-05-SIGGRAPHAsia2026-Surface-Relief-Layered-Projection-MicroVibration.md](2026-12/2026-12-05-SIGGRAPHAsia2026-Surface-Relief-Layered-Projection-MicroVibration.md) | SA2026 3847881 |
| [2026-12-05-SIGGRAPHAsia2026-ChromaMotion-Web-CAD-Light-Reactive-Wearable.md](2026-12/2026-12-05-SIGGRAPHAsia2026-ChromaMotion-Web-CAD-Light-Reactive-Wearable.md) | SA2026 3847829 |

---

## 七、下期关注

- **arXiv 周末效应（第三次预期）**：12/05–12/06 无新批次，**12/06（周日）候选池将与本轮几乎完全重叠**。下轮应：① 深挖 **SA2026 剩余未入库篇目**（仍有 30+ 篇几何相关候选未逐篇评估）；② 补漏 **12-05 之前的未入库条目**（本轮已补入 11-05 ~ 11-30 的 15 篇，说明此前过滤偏严）；③ 追踪本期开源进展（CalibGS 已开源、PL Dowker 已开源、Anchor4D 项目页已建）
- **🔺 通道教训固化**：① arXiv API **必须走 web_fetch**；② Crossref API **走 curl 但本日 429**，应把 `rows` 从 200 降到 100、页间退避加长到 15 s、并**对失败页单独重试**（offset=200 那次单独重试才成功）；③ SA 摘要回填用 `ti:"精确标题"` 查 arXiv，命中率 15/36
- **方法论固化**：本期最强信号"**从几何里读出参数，而非从数据里回归参数**"——ABRA-CAD / PrimAsm / BRepFacetGen / SymTRELLIS 四篇独立印证。下轮检索时可用"**该任务是否已有几何可读的参数**"作为筛选问题，优先找这类论文
- **待跟踪开源**：ABRA-CAD（CAD 程序重建）、PrimAsm（88.4 万零件基准）、BRepFacetGen（ECCV）、FOMOS（中轴网格化）、DecompRL（六面体分解）、PhasorPT、Point Clustering Encoders
- **SA2026 二次筛选**：本轮严格过滤只留 6 篇，但宽口径候选有 36 篇。剩余篇目（如 Art Gallery 的 G3AR / SemTex / UltraDiff 类方法论短文）可按需二次评估
