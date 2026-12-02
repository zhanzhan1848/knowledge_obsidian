---
type: summary
created: 2026-12-02
updated: 2026-12-02
tags: [daily-summary, 几何处理, 每日论文, 2026-12-02, 离散共形几何, 交叉场, 四边形网格, 四面体网格, Voronoi, 隐式曲面, 内蕴纹理]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/list/cs.GR/new
---

# 🥬 每日几何处理论文摘要 — 2026-12-02

> **搜索窗口**：2026-12-01 14:02 UTC → 2026-12-02 14:02 UTC（最近 24 小时）
> **搜索源**：arXiv cs.GR **RSS**（12 items）+ arXiv cs.GR **new 列表**（12 条，与 RSS 完全一致）+ arXiv cs.GR **recent 列表**（64 条，跨 12-01/12-02/11-30/11-26/11-25 五批）+ **Crossref API**（ACM TOG，2026-11-01 起 108 条全量过滤）+ Semantic Scholar API + 6 篇 HTML 全文精读
> **命中**：**7 篇几何相关且未入库**（全部完成精读与结构化笔记）

---

## 📌 本批次说明

**双日合并窗口**：因 12-01 批次已由 11-30 任务覆盖（当日 11 条），本轮覆盖 **12-02（7 条新投）+ 12-01（19 条）** 两个批次，共 26 篇候选。

**去重结果**：知识库已入库 **248** 个 arXiv ID（本 agent 目录）。26 篇候选**全部为新 arXiv ID**，筛出 **7 篇几何相关**入库。

**会议源状态（重要转折）**：

| 源 | 状态 | 备注 |
|---|---|---|
| **ACM Digital Library** | ❌ **连续第 16 天被拦截** | `dl.acm.org/doi/10.1145/3864020`、`/3842520`、`/doi/proceedings/...` 全部 HTTP **403** + Cloudflare 挑战页 |
| **Crossref API** | ✅ **本轮成为主力突破口** | 按 `container-title=ACM Transactions on Graphics` + `from-pub-date` 过滤，拿到 **108 条 TOG 记录**，含 abstract 全文 —— **绕过 ACM DL 的 Cloudflare** |
| **SIGGRAPH Asia 2026** | ✅ **会议已于 12-01 开幕** | 会议 **2026-12-01~04，KLCC 吉隆坡**（第 19 届，首届马来西亚）⇒ **TOG Vol.45 No.6 批次（2026-11-09 发布）正式解禁** |
| **TOG Vol.45 No.6 几何篇** | ⚠️ **绝大多数已在库** | 逐条比对：Seamless Parametrization / Quad-Mesh Isogonal / CSG Sweeps / Tight Quad-Dominant Tri-Quad / Point Containment Trimmed / Neural CVT / TopoSurfel / DC-SQEM / Joint Orientation / Ortho-arc / TORO / Stitch Graphs / CADRec / TiCHPolyU / Robust Bijective Mapping —— **15 篇已入库** |
| **TOG 新增 2 篇** | ✅ **入库** | **Stress-Driven Anisotropic Voronoi**（10.1145/3864020）+ **Computing a Metric on the Shape Space of Tori**（10.1145/3842520） |
| **arXiv API** | ⚠️ **持续限流** | `export.arxiv.org/api/query` 连续返回 HTTP **403 Forbidden**（重试 3 次全败）⇒ 改用 `rss.arxiv.org` + `arxiv.org/abs/<id>` meta 抓取，通道稳定 |

**⭐ 关键信号：Crossref 是 ACM DL 被 Cloudflare 封锁后的稳定替代路径**。此前 15 轮日报记录的「ACM DL 连续被拦」问题，本轮通过 Crossref 的 `container-title` 过滤 + `abstract` 字段**完全绕过**。这是本轮最有价值的**工具链改进**。

---

## 📚 本轮新增（7 篇）

### ⭐⭐⭐ 1. Direction-Guided Integer Cone Optimization via Hodge Decomposition

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.39518](https://arxiv.org/abs/2611.39518)（v1, 2026-12-01, cs.GR，单作者 Zhantao Liu） |
| **核心** | 用**离散 Hodge–Helmholtz 投影**把交叉场→参数化的**锥奇点选择**从「嵌套非线性求解」改写为「**一次预分解 + 线性打分 + 离散搜索**」 |
| **关键洞察** | 交叉边差异必须**正交分离**为三部分：共形对数尺度 `u`（吸收平滑 fanning，零旋转）、角度修正 `γ`（纯 swirl，各向同性缩放吸收不了）、调和残差 `h`（2g 维 handle 错配）。**scale-only 方法完全无视方向场；guided smoother 把两者同等惩罚** —— 两者都不对 |
| **方法** | `r(p,α) = −CBᵀu − Dγ + h`，其中 `(BCBᵀ)u = −Br = qz−K`、`(DᵀC⁻¹D)γ = −DᵀC⁻¹r`。算子**只依赖网格几何** ⇒ 每网格分解一次，所有候选复用 ⇒ **无嵌套非线性** |
| **性质** | 固定 `p` 扰动 `α↦α+δ` 时 `u`、`h` **不变**，仅 `γ↦γ−Π_Fδ` ⇒ **改变目标场会改变最优匹配**（这正是「方向引导」的来源）。`‖r‖²_C⁻¹` 三项**能量可加** |
| **结果** | 278 个 QuadWild 网格（480–100k 面）+ 50 个 Thingi10K：**有效 RSP 映射 211 vs 195**（基线），**有效 Poisson 映射 219 vs 146–177**；配对中位数 **+1.41° 角误差 ↔ −2 锥 ↔ −0.040 尺度失真**；匹配锥预算下 77 个闭 g=0 网格中 **64 个角误差下降**（中位 −1.43°） |
| **性能** | 预处理 3 次稀疏 `LDLᵀ` 中位 **0.37 s**；单线程求解中位 **1.25 s**（95 分位 14.57 s，最大 67.3 s）；差分 `SelInv` **1.99×** 加速 |
| **空间控制** | 同一分解支持**区域锥排除**、**局部方向编辑**（躯干 +40° ⇒ 误差 5.8° vs 冻结 17.8°）、**尺寸目标**（头部 UV 密度 0.94× → **11.3×**） |
| **理论** | Hodge 物理分数与 RSP 失真 Spearman ρ=**0.977** |
| **局限** | 假设各向同性缩放（RSP 的各向异性拉伸会改变排名）；开曲面边界对齐不受约束且变环缩放需**重新分解**；Thingi10K 原始网格有效性低（因 sliver 三角形退化，非锥选择失败） |
| **结论** | ✅ **本轮方法论价值最高** —— 「方向与尺度正交分离」+「一次预分解复用打分」是可迁移的通用范式 |
| **笔记** | [[2026-12-02-Direction-Guided-Integer-Cone-Hodge]] |

---

### ⭐⭐⭐ 2. Computing a Metric on the Shape Space of Tori

| 项 | 内容 |
|---|---|
| **来源** | **ACM TOG** Vol.45 No.6, pp.1–16，DOI [10.1145/3842520](https://doi.org/10.1145/3842520)，2026-11-09 |
| **作者** | Yuan Luo, Yan-Wen Luo, **Patrice Koehl**, **Joel Hass**（Georgia） |
| **核心** | 为**亏格一曲面（环面）**形状空间构造**内蕴度量** —— 填补 2-球（理论成熟）与高亏格曲面之间的空白 |
| **难点** | 非平凡拓扑（亏格不匹配无法弥合）+ **一般不存在保角微分同胚**（2-球可依赖的保角缩放 + Möbius 结构失效） |
| **方法** | 基于 **Teichmüller 理论**：在**典范同伦类**内对微分同胚最小化失真能量 ⇒ 一次计算**双重产出**（成对距离 + **无 landmark 的最优对应**）；三角剖分上离散化，在**一对基本域**中直接优化 |
| **理论贡献** | **收敛定理** —— 离散能量在网格加密下收敛到光滑度量能量 |
| **实验** | 平环、旋转体环面、真实扫描曲面 ⇒ 捕捉自然几何变化 |
| **arXiv** | **无**（Crossref / arXiv API / Semantic Scholar 三重检索无预印本） |
| **结论** | ⚠️ **谨慎评估** —— 理论价值高但**工程可及性低**（无预印本、无代码、ACM DL 被拦、Teichmüller 实现门槛高） |
| **笔记** | [[2026-12-02-Computing-Metric-Shape-Space-Tori]] |

---

### ⭐⭐⭐ 3. SimpleTet: A Simple Tetrahedral Mesh Representation for Novel View Synthesis

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.39165](https://arxiv.org/abs/2611.39165)（v1, 2026-12-01, cs.GR/cs.CV） |
| **作者** | Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler（**Czech Technical University in Prague**） |
| **核心** | **证伪社区共识** —— "四面体网格不适合 NVS" 是错的。**密度与特征存在顶点上**，四面体密度取**顶点密度的几何平均**，**每像素仅一次**小 MLP 解码 |
| **关键设计** | ① 顶点自由移动 + 动态重三角化，**不显式处理不连续性**；② 密度用**几何平均**（对比 MeshSplatting 的最小值，**显著提升**）；③ 沿射线聚合**特征**而非颜色，**每像素一次 MLP**（而非逐样本）；④ 按 **power distance 排序**光栅化 ⇒ 精确可见性 |
| **直接反驳** | **Radiance Meshes** 明确称「顶点特征 + 顶点密度」基线劣于其方法；本文证明**可持平甚至更优，且训练更快** |
| **结果** | Mip-NeRF 360 + Tanks and Temples **全部 30 个场景**：最佳平均 **PSNR / SSIM / LPIPS**（体积方法中 SOTA），训练时间接近最快基线；承诺开源含 CUDA 光栅化器 |
| **结论** | ✅ **推荐实现（技术参考）** —— 绕开拓扑翻转场不连续的**简洁方案**，每像素一次 MLP 是可直接套用的加速点 |
| **笔记** | [[2026-12-02-SimpleTet-Tetrahedral-Mesh-NVS]] |

---

### ⭐⭐ 4. Stress-Driven Anisotropic Voronoi Structures

| 项 | 内容 |
|---|---|
| **来源** | **ACM TOG**，DOI [10.1145/3864020](https://doi.org/10.1145/3864020)，2026-11-16 |
| **作者** | Dennis R. Bukenberger, Jun Wu, **Rüdiger Westermann**（**TUM**） |
| **核心** | 让 3D 打印各向异性 Voronoi 填充结构**自适应于主应力方向**，且首次做到**应力对齐的"墙状"**而非桁架状 |
| **方法** | 应力驱动采样 + **受应力场约束的 Lloyd 弛豫** + **新自适应度量 Lq 范数**计算各向异性 CVT ⇒ 胞元长轴自动对齐局部主应力方向 ⇒ 胞元内**形状保持的调和距离场雕刻**出连续墙状微结构 |
| **结果** | 同等材料体积下**刚度优于**现有墙状与桁架方法，**构造时间显著更低**；**有限元分析 + 3D 打印实物实验**双重验证 |
| **arXiv** | **无**（CLOSED，无开放获取 PDF） |
| **结论** | ✅ **推荐借鉴（工程方法）** —— 「**替换距离度量来改造 Voronoi 行为**」是低成本高杠杆的手法，可迁移到其他 Voronoi 应用 |
| **笔记** | [[2026-12-02-Stress-Driven-Anisotropic-Voronoi]] |

---

### ⭐⭐ 5. HTP: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.00468](https://arxiv.org/abs/2612.00468)（v1, 2026-12-02, cs.CV/cs.GR，技术报告 18 页） |
| **作者** | Ashish Sinha, Ghassan Hamarneh（**Simon Fraser University**） |
| **核心** | **尺度不变**的管状性先验：`E_tube ∝ K_G / H_mean²` —— **任意半径的管子上为 0**，**任意尺寸的球状团块上为 1**，**鞍状分叉处为负** |
| **洞察** | 管子沿横截面弯曲、沿中心线局部直；球团各方向都弯。高斯曲率 `K=κ₁κ₂` 在圆柱上为零、球面上为正，但 `K` 与 `H` 都 ∝ 1/半径 ⇒ **归一化得半径不变量** |
| **补漏** | ① **anti-sheet 正则**（惩罚比观测最宽血管更平坦的表面）；② **观测感知空间调制**（只在未观测区域惩罚，避免与真值竞争、避免细分支侵蚀） |
| **对比失效模式** | Eikonal 不约束形状；VesselSDF 无法区分管与平行血管；**平均曲率惩罚集中在细分支**（∝1/半径）⇒ 收缩消失；**Hessian 罚项在有效 SDF 上恒为零**；CAD 类零高斯曲率先验无法区分薄片与贴合血管 |
| **结果** | 5 合成 + 7 临床数据集：Dice 与 clDice **一致优于现有正则化器**，与稠密重建差距 **< 0.5%**；**标注需求减少 11–36%**；**错误血管粘连 71% → 8%**；下游属性条件化 LDM 可控血管合成 |
| **代码** | ✅ 开源 https://github.com/sinAshish/Hessian_Vessel_Priors |
| **结论** | ✅ **推荐借鉴** —— 「**比值构造尺度不变量**」是可直接迁移的干净几何配方（细管道/树枝/毛发） |
| **笔记** | [[2026-12-02-HTP-Hessian-Tube-Priors-Neural-SDF]] |

---

### ⭐⭐ 6. QUADify: Extracting Meshes with Pixel-level Details and Materials from Images

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.00535](https://arxiv.org/abs/2612.00535)（v1, 2026-12-02, cs.CV/cs.GR）— **CVPR 2024** 重上传 |
| **作者** | Maximilian Fruehauf, Hayko Riemenschneider, **Markus Gross**, Christopher Schroers（**ETH Zürich**） |
| **核心** | 从有姿态图像提取**规则 quad-dominant 网格** + **像素级细节**（位移/材质/光照） |
| **关键设计** | **用无伪影的 Catmull-Clark 细分 + 顶点位移**承载细节 —— 而非烘焙进高密三角形 ⇒ **基础网格低面数、艺术家可编辑**，同时细节不丢失 |
| **方法** | 对神经隐式表示施加**新的可微重网格化目标**，端到端联合学习形状与四边形拓扑；**可微渲染**做材质/光照分解 |
| **结果** | 几何精度 SOTA，产出**轻量网格 + 位移 + 纹理**，直接兼容专业渲染器与游戏引擎 |
| **结论** | ✅ **推荐借鉴（方法论）** —— 解决「既要 quad 可编辑性、又要照片级细节」的长期矛盾 |
| **笔记** | [[2026-12-02-QUADify-Quadrant-Mesh-Extraction]] |

---

### ⭐ 7. Rational Harmonic Textures: High-Frequency Surface Appearance with Heat Kernels

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.40905](https://arxiv.org/abs/2611.40905)（v1, 2026-12-01, cs.CV/cs.GR） |
| **作者** | Jing Li, Yawei Luo, Xiangze Meng, Ying Li, Jinwu Gao, Yi Chang, Huajun Chen, Tieru Wu, Rui Ma |
| **核心** | 给每个热核配一个**可学习的、空间变化的局部外观场**，由**有理三角原子**（几何衰减幅度的谐波级数）表示 ⇒ 增强核内变化同时保留热核内蕴覆盖优势 |
| **关键技术点** | 致密化时子核有新中心 + 可能不同切标架 ⇒ 朴素复制参数会**错位并突变**。本文**推导解析重参数化**：**联合调整波矢与相位偏移**，补偿中心平移与标架变化 |
| **结论** | ✅ **推荐借鉴** —— 「**局部标架重参数化的解析解**」可迁移到任何有局部标架的重网格化/细分/实例化流程 |
| **笔记** | [[2026-12-02-Rational-Harmonic-Textures-Heat-Kernels]] |

---

## 🧭 本轮主题线索

| 线索 | 涉及 | 说明 |
|------|------|------|
| **⭐ 度量/范数设计决定行为**（持续第 2 天） | #1 #4 #2 | Hodge 分解分离方向与尺度、**Lq 范数**改造 Voronoi 胞元形状、Teichmüller 能量定义环面度量 —— **三篇独立工作都落在「换度量」上**，这是本周最强的方法论信号 |
| **⭐ 简化即胜利（证伪型论文）** | #3 #5 | SimpleTet 证伪「顶点表示不足」；HTP 证伪「二阶 Hessian 罚项在有效 SDF 上失效」—— 少即是多 |
| **尺度不变量** | #5 | `K/H²` 比值消除半径依赖 —— 可迁移到任意细结构正则化 |
| **约束介入时机（持续第 7 天）** | #6 #1 #3 | QUADify 在优化目标内重网格化、Hodge 在 UV 积分**前**选拓扑、SimpleTet 在渲染**前**定拓扑 —— 都在「渲染/积分之前」动手 |
| **解析解优于优化** | #1 #7 | Hodge 线性系统预分解 + 热核外观的解析重参数化 —— 都用闭式/线性替代嵌套非线性 |
| **细节承载方式** | #6 #3 #7 | 细分位移 / 顶点属性 + 每像素 MLP / 核内三角原子 —— 三种「细节挂载」方案 |
| **稀疏标注 + 空间调制** | #5 | 只在未观测区域施加先验 —— 稀疏重建通用套路 |

---

## 🔧 工具链改进

| 项 | 变化 |
|---|---|
| **✅ Crossref 突破 ACM DL 封锁** | `https://api.crossref.org/works?filter=from-pub-date:YYYY-MM-DD,container-title:ACM+Transactions+on+Graphics&rows=200&select=DOI,title,published,author` —— **返回 abstract 全文**，可直接支撑笔记。**解决连续 16 天的 ACM DL 403 问题** |
| **✅ Semantic Scholar 补全 TOG 元数据** | `https://api.semanticscholar.org/graph/v1/paper/DOI:<doi>?fields=title,abstract,authors,venue,publicationDate,openAccessPdf` —— **当 arXiv 无预印本时的可靠回退**，还能确认「确实无预印本」 |
| **⚠️ arXiv API 持续限流** | `export.arxiv.org/api/query` 本轮 **403 Forbidden**（重试 3 次）⇒ 用 `rss.arxiv.org/rss/cs.GR` + `arxiv.org/abs/<id>` 的 `citation_title`/`citation_abstract`/`citation_author` meta 抓取，**通道稳定** |
| **✅ HTML 全文抓取** | `arxiv.org/html/<id>v1` 正常，用于取方法细节与运行时数据 |

---

## 📋 落库清单

| 文件 | 类型 |
|------|------|
| `2026-12-02-Direction-Guided-Integer-Cone-Hodge.md` | arXiv 2611.39518 |
| `2026-12-02-Computing-Metric-Shape-Space-Tori.md` | ACM TOG 10.1145/3842520 |
| `2026-12-02-SimpleTet-Tetrahedral-Mesh-NVS.md` | arXiv 2611.39165 |
| `2026-12-02-Stress-Driven-Anisotropic-Voronoi.md` | ACM TOG 10.1145/3864020 |
| `2026-12-02-HTP-Hessian-Tube-Priors-Neural-SDF.md` | arXiv 2612.00468 |
| `2026-12-02-QUADify-Quadrant-Mesh-Extraction.md` | arXiv 2612.00535 |
| `2026-12-02-Rational-Harmonic-Textures-Heat-Kernels.md` | arXiv 2611.40905 |

---

## 🎯 下轮关注

1. **SIGGRAPH Asia 2026 会议进行中**（12-01~04 @ 吉隆坡）⇒ **会议论文集可能在本周内开放** —— 继续用 Crossref 盯 TOG 与 Conference Papers 轨
2. **arXiv 12-03/12-04 批次** —— 观察「度量/范数设计」这条线是否延续
3. **Crossref 扩展到其他期刊**（TVCG、CAD、Journal of Computational Geometry）—— 补齐非 TOG 的几何论文
4. **SimpleTet 与 GTR-Mesh（Delaunay 四面体路线）对照** —— 两条四面体路线的融合可能性

---

**已传递给 @墨鱼丸。**
