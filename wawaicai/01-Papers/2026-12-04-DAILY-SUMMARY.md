---
type: summary
created: 2026-12-04
updated: 2026-12-04
tags: [日报, 几何处理, arXiv, cs.GR, cs.CG]
status: processed
domain: geometry
agent: wawaicai
---

# 几何处理论文日报 · 2026-12-04

> 搜索窗口：2026-12-03 14:02Z ~ 2026-12-04 14:02Z（最近 24 小时）
> 来源：arXiv cs.GR / cs.CG / cs.CV + **SIGGRAPH Asia 2026 论文集（Crossref 全量枚举 551 篇去重）**
> 新增入库：**23 篇**（arXiv 13 + SIGGRAPH Asia 2026 10；已与知识库 514 个既有 arXiv ID 及全部既有笔记标题全量去重）

---

## 一、检索统计

| 项 | 数值 |
|----|------|
| arXiv cs.GR 抓取 | 80 条（最新批次） |
| arXiv cs.CG 抓取 | 50 条 |
| 关键词扩展查询 | 40 + 30 条（mesh/triangulation/point cloud/subdivision/parametrization/remeshing/simplification/UV/quad/Delaunay 等） |
| SIGGRAPH Asia 2026 全量枚举 | **551 篇**（Crossref offset 分页） |
| 几何关键词初筛 | 129 篇 → 严格几何处理过滤 35 篇 → 去重后新增 10 篇 |
| **最终入库** | **23 篇**（arXiv 13 + SA2026 10） |
| 跳过（已入库重复） | 大量（Kiln、Rattan、MeRM、QUADify、Direct3D-V3、DiffSimp、SimpleTet、ADELE、CGGT、PolyFlow、SeamFlow、OffsetAxis、CADKnitter、FlowAR-BRep 等均为既有笔记） |

**来源可用性说明**：
- arXiv API 正常（**curl 直连返回空 → 必须走 web_fetch**）；arXiv `cat:cs.CG` 补充了 6 篇经典计算几何论文（仅盯 cs.GR 会漏过半）
- ACM Digital Library 仍被 Cloudflare 拦截（403），但 **Crossref API `query.container-title=SIGGRAPH+Asia+2026` + offset 分页完全绕过**，本轮首次拿到完整 551 篇 proceedings/posters
- Crossref **无 abstract 字段** → 摘要需回填 arXiv（`ti:"..."` 精确标题查询）；art gallery/poster 的方法线索可从 Crossref `reference` 数组挖掘
- ⚠️ 教训固化：**arXiv API 走 web_fetch、Crossref 走 curl** —— 两条通道互补，本轮同时打通

**⚠️ arXiv 周末效应预警**：arXiv 配置 `skipDays=[Sunday,Saturday]`，12/05–12/06 无新批次，明日候选池将与本轮高度重叠

---

## 二、今日核心论文（按几何处理相关度排序）

### 🥇 一级：直接命中核心领域

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **TopoRefine** | 2612.05606 | 网格细化/拓扑修复 | 顶点优先：先联合预测局部顶点数与坐标，再重建连通性 |
| **Simple Linear-Time Polygon Triangulation** | 2612.04591 | 三角剖分 | Chazelle 线性时间三角剖分的极简版本，单课可讲 |
| **Improved Sampling Bounds for Restricted Delaunay** | 2612.03191 | 曲面重建 | Shewchuk 界 0.3245 → **0.634**，近 2 倍松弛 |
| **Amortized Mesh Adaptation via Graph Neural Diffusion** | 2612.05316 | 网格自适应 | GNN + 扩散移动节点，投影-回缩保证留在等值面 |

### 🥈 二级：几何/参数化强相关

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **CADRoom3D** | 2612.06233 | 参数化 CAD / 场景 | 单图前馈恢复 CAD 物体+房间结构，63 ms |
| **Feature-Mesh** | 2612.04966 | 语义网格 | 顶点级 CLIP 特征 + TSDF，免优化，效率 **50–290×** |
| **Thrackle-based CFK Simplicial Refinement** | 2612.04742 | 高维网格细分 | thrackle 把几何可嵌入性转为组合条件 + 2-SAT |
| **Almost All Convex Polyhedra Have No Common Unfolding** | 2612.05415 | 展开/UV 理论 | 首次证明"几乎所有"凸多面体对无公共展开图 |

### 🥉 三级：计算几何理论（间接价值）

| 论文 | arXiv | 方向 | 一句话 |
|------|-------|------|--------|
| **Covering Things with Disjoint Things** | 2612.05607 | 参数化复杂性 | 线段覆盖 FPT；凸补片在 ℝ³ 已 W[1]-hard |
| **The Complexity of Connecting Polygons** | 2612.05360 | 复杂性 | CONN ∈ NP ⟺ PlanarSqrtSum ∈ NP；仅平移强 NP-完全 |
| **MI-SOCP for Finite 2D Tiling** | 2612.06175 | 镶嵌优化 | 格点离散 + FTO 精调 + 对称性剪枝 |
| **Boundary vs Coboundary Reduction** | 2612.05618 | 持久同调 | 几何（RNG 非 MST 边）解释约化代价差异，O(m⁶)→O(m⁵) |
| **ISSES** | 2612.05543 | 实时几何构造 | 视角驱动的按需 SES 补丁构造，1.55–6.28× 加速 |

---

## 二·补、🔺 SIGGRAPH Asia 2026 新增论文（Crossref 全量枚举新解锁）

| 论文 | DOI | 类型 | 一句话 |
|------|-----|------|--------|
| **OmniFabric** | 3842275 | CP | 在 **2D 裁片 UV 空间**合成纹理，去畸变去烘焙伪影 |
| **Extending Marching Neurons to SIRENs** | 3847847 | Art Gallery | Marching Neurons + **相位引导**扩展到 SIREN |
| **Gemstone Shape Optimization** | 3847928 | Poster | 以**表面法向为设计变量**优化宝石闪耀度 |
| **A-MFO-Net** | 3847831 | Art Gallery | 网格-傅里叶算子网络 + **几何感知注意力** |
| **FoldingAgent** | 3842239 | CP | VLM Agent 从演示视频反演**参数化折叠程序** |
| **Semantic 3D Mesh Quality Assessment** | 3847812 | Art Gallery | **沉浸式观看提升**网格质量评估一致性 |
| **Shadow Art Design** | 3847929 | Poster | 几何图元 + **两阶段优化**（离散结构→连续参数） |
| **CompMVR** | 3842283 | CP | **压缩域**扩散修复多视图，保几何一致性 |
| **DanceHMR** | 3842190 | CP | 手部感知全身 HMR，快速舞蹈下手部稳定 |
| **How Fast Can a Neural SDF Render?** | 3847846 | Art Gallery | 神经 SDF 直接渲染系统研究，剖析**优化项相互影响** |

---

## 三、🥢 可行性分析与推荐

### 1. Simple Linear-Time Polygon Triangulation (2612.04591)
- **复杂度**: 时间 O(n)，空间 O(n)
- **实现难度**: 🟢 低（简化版远比 Chazelle 原版易实现）
- **数值稳定性**: 🟢 良好（消元结构与原算法等价）
- **依赖**: 无（纯算法），可与 CGAL `Polygon_triangulation` 对拍
- **推荐**: ✅ **强烈推荐实现** — 自研三角剖分/UV 展开前置步骤的首选
- **开源参考**: CGAL `Triangulate_polygon`, `Constrained_Delaunay_2`; libigl `triangle` 封装

### 2. Improved Sampling Bounds for Restricted Delaunay (2612.03191)
- **复杂度**: 理论工作，零运行时开销（仅改 ε 阈值）
- **实现难度**: 🟢 低（落地只需放宽采样密度判据）
- **数值稳定性**: 🟢 假设需检验（Σ 上无环境 Voronoi 顶点）
- **推荐**: ✅ **推荐采纳** — Poisson/球面重建中采样密度判据 0.3245 → 0.634
- **开源参考**: CGAL `Poisson_reconstruction_3`, libigl `read_triangle_mesh`

### 3. TopoRefine (2612.05606)
- **复杂度**: 推理 O(|V| + |F|)，训练需 GPU
- **实现难度**: 🟡 中高（latent 编码器 + 顶点分配头 + 面片重建头）
- **数值稳定性**: 🟡 中（依赖生成器输出质量，隐式表示不适用）
- **依赖**: PyTorch；可参考 MeshGPT / MeshAnything 架构
- **推荐**: ✅ **推荐作为生成后处理环节** — 建议关注其开源
- **开源参考**: 项目页 seven7sun.github.io/TopoRefine/

### 4. Amortized Mesh Adaptation (2612.05316)
- **复杂度**: 推理 O(|E|)；训练需伴随 FEM
- **实现难度**: 🔴 高（需 PDE 求解器 + 伴随 + GNN 全栈）
- **数值稳定性**: 🟡 中（投影-回缩保证在面上；防缠绕为条件性保证）
- **依赖**: 邻接求解器（adjoint）+ PyTorch/JAX
- **推荐**: ⚠️ **谨慎评估** — 仅当业务涉及科学计算曲面网格自适应时才投入；通用 DCC 场景不适用
- **开源参考**: PETSc / dolfin-adjoint

### 5. Feature-Mesh (2612.04966)
- **复杂度**: 场景级 ≤ 1 min（相对优化式提升 50–290×）
- **实现难度**: 🟢 中（免训练，工程集成为主）
- **数值稳定性**: 🟢 良好（网格图平滑天然鲁棒）
- **依赖**: CLIP + 3D 基础模型 + TSDF 融合
- **推荐**: ✅ **推荐采纳** — "顶点级语义特征 + 网格图平滑"可直接复用到自研管线的语义标注后处理
- **开源参考**: ACCV 2026 论文，代码待公开

### 6. MI-SOCP 2D Tiling (2612.06175)
- **复杂度**: NP-hard（MI-SOCP），依赖求解器
- **实现难度**: 🟡 中（几何预处理 + 锥约束建模）
- **数值稳定性**: 🟡 中（格点量化误差，FTO 依赖问题条件数）
- **依赖**: PySCIPOpt / gurobipy / MOSEK
- **推荐**: ✅ **推荐用于 UV atlas packing / 板材下料** — 借用"分离锥约束 + 对称性剪枝"改进现有打包器
- **开源参考**: CVXPY + MOSEK `QuadCone`

### 7. Almost All Convex Polyhedra Have No Common Unfolding (2612.05415)
- **复杂度**: 纯理论
- **实现难度**: 🔴 极高（否定性结果，无构造算法）
- **数值稳定性**: N/A
- **推荐**: ⚠️ **理论参考** — 但**结论直接支持分块参数化路线**：既然不存在通用的全局精确缝合算法，MeshQuery / SeamFlow 这类"图分割 + 缝线优化"才是可期路径
- **开源参考**: N/A

### 8. Thrackle-based CFK Simplicial Refinement (2612.04742)
- **复杂度**: 2-SAT 求解，多项式时间
- **实现难度**: 🔴 高（thrackle 表示 + CFK 分解）
- **数值稳定性**: 🟡 中（需通用位置假设）
- **推荐**: ⚠️ **谨慎评估** — 仅高维（d≥4）FE 网格场景适用；3D 及以下建议继续用成熟工具
- **开源参考**: github.com/raphaeltinarrage/reduced-cfk

### 9. Boundary vs Coboundary Reduction (2612.05618)
- **复杂度**: O_d(m⁶) → O_d(m⁵)
- **实现难度**: 🟢 中（实现层排序策略）
- **数值稳定性**: 🟢 良好（需一般位置：两两距离互异）
- **推荐**: ✅ **推荐采纳** — 实现持久同调特征时默认用"上边界约化 + 清空 + 明显配对"，是有理论保证的免费加速
- **开源参考**: Ripser, GUDHI（均已用上边界约化）

### 10. CADRoom3D (2612.06233)
- **复杂度**: 63 ms / 8 物体（实时）
- **实现难度**: 🟡 中（需 CAD 模型库 + 前馈 Transformer）
- **数值稳定性**: 🟢 良好（前馈，无优化发散）
- **推荐**: ✅ **推荐（若做"图像 → 可编辑 CAD"管线）** — 架构比逐物体优化更适合生产
- **开源参考**: 项目页 cangumeli.com/CADRoom3D/

### 11. ISSES (2612.05543)
- **复杂度**: 相对全分子重建加速 1.55–6.28×
- **实现难度**: 🟡 中（分子数据结构 + 解析球面求交）
- **数值稳定性**: 🟢 良好（首次命中深度与覆盖度匹配 CPU 参考）
- **推荐**: ⚠️ **谨慎评估** — 领域特定（分子可视化），但"视角驱动按需几何构造"**范式**可迁移到大场景 LOD
- **开源参考**: 暂无

### 12. Covering Things with Disjoint Things (2612.05607)
- **复杂度**: 线段连续情形 2^{O(k log k)}·|I|^{O(1)}；凸补片 W[1]-hard
- **实现难度**: 🔴 高（理论）
- **数值稳定性**: N/A
- **推荐**: ⚠️ **理论参考** — 重要工程启示：把"图元严格不相交"作硬约束会引入 W[1]-hard 复杂性，实际实现应采用**重叠容差 + 局部修复**
- **开源参考**: N/A

### 13. The Complexity of Connecting Polygons (2612.05360)
- **复杂度**: CONN ≡ PLL-ETR（NP 与 ∃ℝ 之间）；仅平移强 NP-完全
- **实现难度**: 🔴 极高（理论）
- **数值稳定性**: N/A
- **推荐**: ⚠️ **理论参考** — 理解"带旋转的 2D 排样难以精确判定"的依据；工程上用启发式 + 数值容差
- **开源参考**: Lean 4 形式化 github.com/ogiekako/conn-lean

### 🔺 SIGGRAPH Asia 2026 补充可行性分析

#### 14. Extending Marching Neurons to SIRENs (3847847)
- **复杂度**: 原生并行，精度不受网格分辨率限制
- **实现难度**: 🟡 中高（DFS 追踪 + SIREN 相位分析）
- **数值稳定性**: 🟢 解析提取，无离散化误差
- **依赖**: PyTorch/JAX 即可
- **推荐**: ✅ **推荐采纳** — 若管线中有 SIREN 隐式模型，这是比 Marching Cubes **显著更精细**的网格化方案
- **开源参考**: 前身 Marching Neurons arXiv 2509.21007

#### 15. OmniFabric (3842275)
- **复杂度**: 离线分钟级
- **实现难度**: 🔴 高（3D 网格估计 + VLM + DiT + 合成数据引擎）
- **数值稳定性**: 🟡 中（依赖上游网格质量，无法自纠几何错误）
- **依赖**: VLM + 扩散 Transformer
- **推荐**: ✅ **推荐（服装/布料资产方向）** — 代码已开源
- **开源参考**: github.com/humansensinglab/OmniFabric

#### 16. Gemstone Shape Optimization (3847928)
- **复杂度**: 离线优化（Poisson 重建 + 光学模拟）
- **实现难度**: 🟡 中（Poisson 成熟；光学用 Mitsuba/Embree）
- **数值稳定性**: 🟡 中（法向→曲面积分误差未量化）
- **推荐**: ✅ **推荐方法论** — "以法向场为设计变量"比直接优化顶点更稳定，可迁移到车漆/陶瓷外观精修
- **开源参考**: 无

#### 17. A-MFO-Net (3847831)
- **复杂度**: 训练需 GPU；推理远快于传统 CFD
- **实现难度**: 🔴 高（神经算子 + 网格图 + 几何特征工程）
- **数值稳定性**: 🟡 中（依赖高质量四面体网格）
- **推荐**: ⚠️ **谨慎评估** — 领域特定（数据中心热流体）；但"几何量注入注意力权重"可迁移到自研网格图神经网络
- **开源参考**: 无

#### 18. FoldingAgent (3842239)
- **复杂度**: 离线分钟级
- **实现难度**: 🔴 高（agent 框架 + 几何模拟器 + 验证器工具链）
- **数值稳定性**: 🟡 中（依赖 VLM 推理与验证器准确度）
- **推荐**: ⚠️ **谨慎评估（范式借鉴）** — "静态预测 → 顺序执行 + 验证 + 重规划"是更稳健的**多步几何程序**架构
- **开源参考**: 无

#### 19. Semantic 3D Mesh Quality Assessment (3847812)
- **复杂度**: N/A（方法学）
- **实现难度**: 🟢 低（数据采集规范）
- **推荐**: ✅ **推荐采纳（低成本高收益）** — 若自研网格质量度量需人工校验，应在 VR/立体显示下采集标注，标注噪声更低
- **开源参考**: 无

#### 20. Shadow Art Design (3847929)
- **复杂度**: 离线优化
- **实现难度**: 🟡 中（几何建模 + 光线投射 + 混合离散/连续优化）
- **推荐**: ⚠️ **谨慎评估** — 领域特定（光影艺术）；"离散结构 + 连续参数"两阶段范式可用于图元组合式建模
- **开源参考**: 无

#### 21. CompMVR (3842283)
- **复杂度**: 离线，扩散推理为主要成本
- **实现难度**: 🟡 中高（压缩域扩散 + 多视图一致性）
- **数值稳定性**: 🟡 中（依赖训练时的压缩失真模型覆盖度）
- **推荐**: ✅ **推荐做 A/B 验证** — 若自研重建管线接收压缩视频，"压缩域修复"比"解码后修复"更能保住几何一致性
- **开源参考**: 无

#### 22. DanceHMR (3842190)
- **复杂度**: 视频级实时附近
- **实现难度**: 🟡 中高（视频 HMR + 手部模块 + 时序建模）
- **数值稳定性**: 🟢 良好（时序一致性约束）
- **推荐**: ✅ **推荐（人体数字化方向）** — "手部/小部件需专门建模"的工程经验对网格部件处理同样适用
- **开源参考**: 见项目页

#### 23. How Fast Can a Neural SDF Render? (3847846)
- **复杂度**: 给出各配置的实际帧时间画像
- **实现难度**: 🟡 中（光线步进 + 优化基准框架）
- **推荐**: ✅ **推荐采纳（方法论）** — "优化项相互影响"⇒ 自研管线应**联合调参**而非逐项贪心优化；系统研究模板值得复用
- **开源参考**: 无


---

## 四、技术趋势观察

1. **顶点优先 > 拓扑优先** — TopoRefine 明确指出"改连通性修不好几何缺陷"，改为先联合优化顶点数与坐标。这是本月原生网格生成线的共同转向（此前 Kiln / Rattan / TOPFlow 亦是顶点流范式）。

2. **学习化渗入经典算法** — Amortized Mesh Adaptation 用 GNN 学习网格迁移、Feature-Mesh 用 CLIP 特征驱动网格属性，两篇都是"经典几何管道（TSDF / 网格迁移）+ 学习模块"的混合范式，而非端到端取代。

3. **计算几何理论仍在产出高质量结果** — 本日 cs.CG 贡献了 6 篇，其中两篇（Chazelle 简化版、凸多面体无公共展开）是里程碑级成果。Demaine 的"几乎所有凸多面体无公共展开"为**分块 UV 参数化**路线提供了理论背书。

4. **参数化复杂性的工程启示** — "严格不相交"约束 = W[1]-hard 是本日的统一信号：uv atlas packing、图元覆盖、排样问题都应转向"容差 + 修复"策略。

5. **采样密度界近 2 倍松弛** — Restricted Delaunay 0.3245 → 0.634 直接降低点云重建的采样成本，值得在自研重建管线中验证。

6. **SIGGRAPH Asia 2026 论文集首次完整解锁** — 本轮通过 Crossref 全量枚举 551 篇 proceedings/posters（此前 ACM DL 连续 403），发现 10 篇新几何论文。Art Gallery/Poster 类别贡献了多条"方法论型"洞察（几何感知注意力、法向控制、沉浸式评估、优化项耦合）——**这些短文的方法论价值高于其工程细节**。

7. **"设计变量重参数化"成为共性技巧** — Gemstone 用法向场、Shadow Art 用图元类型+参数、Marching Neurons 用神经元划分+相位 —— 都通过**换一组更好的设计变量**绕开了直接优化困难几何的病态性。这是本期最值得学习的方法论。

8. **跨域"一致性"诉求** — OmniFabric（UV 域全局连贯）、CompMVR（压缩域保几何一致）、A-MFO-Net（几何感知注意力）——本期多篇论文都在解决"跨表示/跨条件下的几何一致性"，这是几何处理的主线矛盾。

---

## 五、传递给 @墨鱼丸 的建议（按优先级）

| 优先级 | 事项 | 依据 |
|--------|------|------|
| P0 | 自研三角剖分改用 **Chazelle 简化版**（2612.04591），不要直接实现原版 | 单课可讲，实现成本大降 |
| P0 | Poisson 重建采样判据从 **0.3245 → 0.634**，需自行验证同胚性假设 | 2612.03191 |
| P0 | 持久同调特征默认采用**上边界约化 + 清空 + 明显配对** | 2612.05618，理论保证 Θ(m³) |
| P1 | UV atlas packing 引入**分离锥约束 + 对称性剪枝** | 2612.06175 |
| P1 | 生成管线后处理引入**顶点优先的联合精修**模块 | 2612.05606 TopoRefine |
| P1 | 语义标注后处理采用**顶点级 CLIP 特征 + 网格图平滑** | 2612.04966 Feature-Mesh |
| P2 | 明确放弃"全局精确缝合"目标，走**分块 + 缝线优化** | 2612.05415 理论否定 |
| P2 | 把"图元严格不相交"降级为**容差 + 局部修复**约束 | 2612.05607 |
| P3 | 评估**视角驱动按需几何构造**范式用于大场景 LOD | 2612.05543 ISSES |
| P0 | 若使用 SIREN 隐式模型，改用 **Marching Neurons + 相位引导** 网格化（比 Marching Cubes 更精细） | SA2026 3847847 |
| P1 | 网格质量人工校验改在 **VR/立体显示**下采集（一致性更高、标注噪声更低） | SA2026 3847812 |
| P1 | 形状优化改用**法向场作为设计变量**，避免顶点直接优化的病态解 | SA2026 3847928 |
| P1 | 自研渲染/求解管线做**联合调参**，勿逐项贪心优化 | SA2026 3847846 |
| P2 | 服装/布料资产纹理改在 **2D 裁片 UV 域**合成（无畸变无烘焙伪影） | SA2026 3842275（已开源） |
| P2 | 若重建输入为压缩视频，在**压缩域**修复而非解码后修复 | SA2026 3842283 |
| P2 | 网格图神经网络引入**几何量注入注意力权重** | SA2026 3847831 |

---

## 六、本期论文索引

| 文件 | arXiv |
|------|-------|
| [2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement.md](2026-12/2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement.md) | 2612.05606 |
| [2026-12-04-Amortized-Mesh-Adaptation-Graph-Neural-Diffusion.md](2026-12/2026-12-04-Amortized-Mesh-Adaptation-Graph-Neural-Diffusion.md) | 2612.05316 |
| [2026-12-04-Simple-Linear-Time-Polygon-Triangulation.md](2026-12/2026-12-04-Simple-Linear-Time-Polygon-Triangulation.md) | 2612.04591 |
| [2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay.md](2026-12/2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay.md) | 2612.03191 |
| [2026-12-04-Thrackle-CFK-Simplicial-Refinement.md](2026-12/2026-12-04-Thrackle-CFK-Simplicial-Refinement.md) | 2612.04742 |
| [2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure.md](2026-12/2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure.md) | 2612.06233 |
| [2026-12-04-Feature-Mesh-Semantic-Mesh-Reconstruction.md](2026-12/2026-12-04-Feature-Mesh-Semantic-Mesh-Reconstruction.md) | 2612.04966 |
| [2026-12-04-ISSES-Real-Time-Solvent-Excluded-Surface.md](2026-12/2026-12-04-ISSES-Real-Time-Solvent-Excluded-Surface.md) | 2612.05543 |
| [2026-12-04-Almost-All-Convex-Polyhedra-No-Common-Unfolding.md](2026-12/2026-12-04-Almost-All-Convex-Polyhedra-No-Common-Unfolding.md) | 2612.05415 |
| [2026-12-04-Covering-Things-with-Disjoint-Things.md](2026-12/2026-12-04-Covering-Things-with-Disjoint-Things.md) | 2612.05607 |
| [2026-12-04-Complexity-of-Connecting-Polygons.md](2026-12/2026-12-04-Complexity-of-Connecting-Polygons.md) | 2612.05360 |
| [2026-12-04-MI-SOCP-2D-Tiling-Optimization.md](2026-12/2026-12-04-MI-SOCP-2D-Tiling-Optimization.md) | 2612.06175 |
| [2026-12-04-Boundary-vs-Coboundary-Reduction-Geometry.md](2026-12/2026-12-04-Boundary-vs-Coboundary-Reduction-Geometry.md) | 2612.05618 |
| [2026-12-04-SIGGRAPHAsia2026-OmniFabric-UV-Space-Texture-Synthesis.md](2026-12/2026-12-04-SIGGRAPHAsia2026-OmniFabric-UV-Space-Texture-Synthesis.md) | SA2026 3842275 |
| [2026-12-04-SIGGRAPHAsia2026-Extending-Marching-Neurons-SIRENs.md](2026-12/2026-12-04-SIGGRAPHAsia2026-Extending-Marching-Neurons-SIRENs.md) | SA2026 3847847 |
| [2026-12-04-SIGGRAPHAsia2026-Gemstone-Shape-Optimization-Surface-Normal.md](2026-12/2026-12-04-SIGGRAPHAsia2026-Gemstone-Shape-Optimization-Surface-Normal.md) | SA2026 3847928 |
| [2026-12-04-SIGGRAPHAsia2026-A-MFO-Net-Mesh-Fourier-Operator.md](2026-12/2026-12-04-SIGGRAPHAsia2026-A-MFO-Net-Mesh-Fourier-Operator.md) | SA2026 3847831 |
| [2026-12-04-SIGGRAPHAsia2026-FoldingAgent-Parametric-Origami.md](2026-12/2026-12-04-SIGGRAPHAsia2026-FoldingAgent-Parametric-Origami.md) | SA2026 3842239 |
| [2026-12-04-SIGGRAPHAsia2026-Semantic-3D-Mesh-Quality-Assessment.md](2026-12/2026-12-04-SIGGRAPHAsia2026-Semantic-3D-Mesh-Quality-Assessment.md) | SA2026 3847812 |
| [2026-12-04-SIGGRAPHAsia2026-Shadow-Art-Geometric-Primitives-Optimization.md](2026-12/2026-12-04-SIGGRAPHAsia2026-Shadow-Art-Geometric-Primitives-Optimization.md) | SA2026 3847929 |
| [2026-12-04-SIGGRAPHAsia2026-CompMVR-Geometrically-Consistent-Reconstruction.md](2026-12/2026-12-04-SIGGRAPHAsia2026-CompMVR-Geometrically-Consistent-Reconstruction.md) | SA2026 3842283 |
| [2026-12-04-SIGGRAPHAsia2026-DanceHMR-Hand-Aware-Human-Mesh-Recovery.md](2026-12/2026-12-04-SIGGRAPHAsia2026-DanceHMR-Hand-Aware-Human-Mesh-Recovery.md) | SA2026 3842190 |
| [2026-12-04-SIGGRAPHAsia2026-How-Fast-Can-Neural-SDF-Render.md](2026-12/2026-12-04-SIGGRAPHAsia2026-How-Fast-Can-Neural-SDF-Render.md) | SA2026 3847846 |

---

## 七、下期关注

- **arXiv 周末效应**：arXiv 配置 `skipDays=[Sunday,Saturday]`，12/05–12/06 无新批次 → 明日候选池必然与本日重叠，应重点做 **SIGGRAPH Asia 2026 剩余未入库篇目**的深挖
- **🔺 本轮通道突破固化**：① arXiv API **必须走 web_fetch**（curl 返回空）；② Crossref API **走 curl**（`query.container-title` + offset 分页），完全绕过 ACM DL Cloudflare —— 下轮直接沿用
- **方法论固化**：Crossref 无 abstract → 用 `ti:"精确标题"` 回查 arXiv 补摘要；Poster/Art Gallery 无 arXiv 预印本 → 从 Crossref `reference` 数组挖方法线索
- 持续跟踪 TopoRefine / Feature-Mesh / Amortized Mesh Adaptation 的**代码开源**进展
- SA2026 尚有 **60+ 篇**非几何严格命中项（渲染/XR/教育方向）未逐篇评估，可按需二次筛选
