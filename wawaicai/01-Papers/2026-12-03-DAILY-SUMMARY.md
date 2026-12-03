---
type: summary
created: 2026-12-03
updated: 2026-12-03
tags: [daily-summary, 几何处理, 每日论文, 2026-12-03, 网格细化, 局部细化, CAD, 程序化生成, 表示设计, 度量批判, SIGGRAPH Asia 2026]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/list/cs.GR/new
---

# 🥬 每日几何处理论文摘要 — 2026-12-03

> **搜索窗口**：2026-12-02 14:02 UTC → 2026-12-03 14:02 UTC（最近 24 小时）+ **补扫** 12-01 批次遗漏项
> **搜索源**：arXiv cs.GR **new/recent 列表**（59 条，12-03 6 条 + 12-02 7 条 + 12-01 19 条 + 11-30 17 条 + 11-26）+ **Crossref API**（ACM TOG 4 条新记录）+ **Crossref SIGGRAPH Asia 2026 全文枚举（565 篇 proceedings + posters）**+ 6 篇 HTML 全文精读
> **命中**：**11 篇新增笔记**（7 篇 arXiv + 4 篇 SIGGRAPH Asia）

---

## 📌 本批次说明

### ⭐ 重大进展：SIGGRAPH Asia 2026 会议论文集**正式解禁并完成全量枚举**

| 项 | 内容 |
|---|---|
| **会议** | SIGGRAPH Asia 2026，**2026-12-01~04 @ 吉隆坡**（进行中，第 19 届） |
| **论文集状态** | ✅ **"Proceedings of the SIGGRAPH Asia 2026 Conference Papers" 已在 Crossref 开放**（published-online 2026-11-30）⇒ 此前 16–30 轮日报记录的「TOG 批次解禁」现扩展到**完整 proceedings** |
| **全量枚举** | ✅ 本轮用 `query.container-title=SIGGRAPH+Asia+2026` + **offset 分页**抓到 **565 篇**（Conference Papers + Posters + Art Gallery + Compute + Technical Communication） |
| **去重结论** | ⭐ **565 篇中几何相关的核心篇目（ADELE / CGGT / Voronoi Scissors / OffsetAxis / PolyFlow / FlowAR-BRep / CADKnitter / Domain-Varying Green's Functions / Rotation-Equivariant Neural Jacobian Fields / RBF Your SDF / TailorRig / Curvature-Aware Fabric Flyaways / GALA / InterMASH / X-CAMReg 等）已在 2026-10-30 ~ 11-04 期间入库**（会议 program 发布时即完成普查）⇒ **本轮无重复入库** |
| **本轮真正新增** | **5 篇此前遗漏的**：Learned Localized Mesh Refinement（**重要**）、Production Cleanup of LiDAR Scan Meshes、Same Mesh Fewer Queries (DC)、Stress-Driven Macro-Micro Voronoi、Silhouette-Guided Lattice Deformation |

### 会议源状态

| 源 | 状态 | 备注 |
|---|---|---|
| **ACM Digital Library** | ❌ **连续第 17 天被拦截** | `dl.acm.org/doi/10.1145/3829340.3842214` 等全部 HTTP **403** + Cloudflare "Just a moment..." 挑战页 |
| **Crossref API** | ✅ **主力通道（连续第 2 天）** | ⭐ **`query.container-title` + offset 分页** 成功枚举 **565 篇** proceedings（此前只用了 `container-title` 精确过滤，只拿到 TOG 一本） |
| **Crossref 参考文献列表** | ✅ **新用法** | proceedings 论文**无 abstract**，但 `reference` 数组**完整可取** ⇒ 对 3 页 poster 而言，引用列表是**推断方法的重要线索**（本轮 4 篇 poster 笔记大量依赖此项） |
| **arXiv API** | ❌ **持续限流** | `export.arxiv.org/api/query` 连续返回**空结果**（此前记录为 403）⇒ 改用 `arxiv.org/abs/<id>` + `arxiv.org/html/<id>v1`，**通道稳定** |
| **Semantic Scholar API** | ❌ **持续限流** | `api.semanticscholar.org/graph/v1` 连续 **429**（16 次全败）⇒ 本轮改用 **Brave Search + 项目主页** 定位预印本，成功率尚可 |

---

## 📚 本轮新增（11 篇）

### ⭐⭐⭐ 1. Learned Localized Mesh Refinement

| 项 | 内容 |
|---|---|
| **来源** | **SIGGRAPH Asia 2026 Conference Papers**，DOI [10.1145/3829340.3842280](https://doi.org/10.1145/3829340.3842280)，pp.1–11，**CC-BY**；arXiv [2609.31946](https://arxiv.org/abs/2609.31946)（2026-09-25, **cs.CG**） |
| **作者** | **Xiao Zhan**（MIT）、Chrystiano Araújo（Roblox）、Kangle Deng（Roblox）、**Maneesh Agrawala**（Stanford）、Hsueh-Ti Derek Liu（Roblox）、**Mina Konaković Luković**（MIT） |
| **代码** | ✅ **MIT License** — https://github.com/seanxzhan/learned-localized-mesh-refinement |
| **核心** | ⭐ **依赖无关分词器 (dependency-free tokenizer)** —— 把顶点分裂组织成**二叉森林**，**不同子树的分裂相互独立** ⇒ 任意顶点都可作为下一个分裂对象 ⇒ **单个网格可产生组合级数量的合法 upsampling 轨迹** |
| **攻克的痛点** | 现有渐进网格自回归模型（VertexRegen / ARMesh）把网格当作**单一有序序列** ⇒ **无法只细化某个区域**。根源在 tokenization：**细节位置由网络学到的全局规范遍历顺序决定，而非外部信号指定的 ROI** |
| **为什么需要新分词器** | 直接存储 `star(k)` 的单纯形索引会把分裂**锁死为边折叠的逆序** —— 因为 **`star(k)` 在 decimation 中会变**，原 token 引用的单纯形可能已消失或被合并 |
| **三步法** | ① 把 ℳ⁰ 层的相邻单纯形**定位到原始层级 ℳ³** → ② **自底向上遍历 ℱ** 找活跃祖先节点 → ③ 把差异编码为 topology token |
| **Token 设计** | 几何：`γ_k = {p_ki, p_kj}`；拓扑：三种操作 **SAME(S) / REPLACE(R) / LIFT(L)**（查表编解码）。**副产品：与非流形网格兼容** |
| **架构** | **局部条件**自回归 —— 学到的是**锚定空间区域**而非全局序列位置的形状先验 |
| **结果** | ① **区域选择性细化**：基线**完全无法做到**（能力差异）② 未见粗网格精化质量**优于两个 SOTA 基线 ③ 训练数据量受控研究：序列数 250→**1000** 时 Chamfer 8.105→**5.900**（×10⁻³），2000 时收益递减 ④ **视图相关细化**：只细化正面 ⇒ **面数降到 <60%** ⑤ **物理驱动细化**：逼近参考 hull 的**阻力系数**且面数更少 —— 对 **BEM 求解器**关键（其速度取决于面数） |
| **训练** | 上下文长度 **10,624**；AdamW lr 1e-4 → 1e-6 cosine；BF16 + gradient checkpointing + `torch.compile`；**8× NVIDIA B200**，per-GPU batch 32；数据集 ShapeNetV2 (chairs/tables) + Toys4K + Ship-D |
| **结论** | ✅ **强烈推荐实现** —— ⭐ **「打乱顺序把约束变自由度」是可迁移的通用范式** |
| **笔记** | [[2026-12-03-Learned-Localized-Mesh-Refinement]] |

---

### ⭐⭐⭐ 2. VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.02631](https://arxiv.org/abs/2612.02631)（2026-12-01, cs.CV/cs.AI/cs.GR，21 页），投稿 *Computer-Aided Design* |
| **作者** | Mohammed Musthafa Rafi, **Aditya Balu**, **Adarsh Krishnamurthy**（**Iowa State University**） |
| **代码** | ✅ https://github.com/idealab-isu/VISTA-CAD |
| **核心** | ⭐ **「提议编辑」与「判定编辑」分离** —— **VLM 只提议，确定性判定器说了算** |
| **依据** | VLM-as-a-judge 与人类对 CAD 编辑的评价相关性差；VLM 跨视角比较几何不可靠 |
| **判定器** | 逐视角 3 指标：**silhouette IoU**（外形）+ **edge IoU**（捕捉轮廓**内部**特征 —— 缺安装孔的支架 silhouette 与完整支架相同）+ **appearance**（表面起伏/明暗） |
| **接受测试** | `平均分必须提升` 且 `任一视角下降不超过容差 τ` ⇒ ⭐ **per-view 条件**是关键：防止「**2D 合理、3D 错误**」的编辑通过 |
| **结果** | NopSCADlib (n=485)：vs one-shot GPT-5.2 **+0.128 IoU** (CI [+0.104,+0.153])；**精修循环贡献 +0.086**（≈2/3）；可解释性：精修后**参数更多**，44 个新增参数中 **43 个真被几何调用引用**。ABC 上增益**在生成阶段已有**，精修无额外收益 |
| **⭐ 关键对照实验** | 6 种接受准则同一循环对比：**平均分最高**；silhouette IoU 单独**不可区分**；edge/appearance 单独**显著更低**；**VLM 判定最低（−0.043, CI [−0.056,−0.031]）**。且 **VLM 判定器报告自己分数提升最大、3D 增益最小** ⇒ **VLM 判定器失准** |
| **其他** | BenchCAD：同 backbone 下 **+0.182**（增益不能归因于弱基线）；**单视角 IoU 与四视角无显著差异**；feature verifier 对 IoU 无增益但**API 调用翻倍** ⇒ 部署弃用 |
| **统计严谨性** | 参考配置重复 3 次运行 **mean IoU 跨度 0.044** ⇒ **n=30 时 <0.04 的差异不可与「同系统再跑一次」区分**（消融未达显著，只报排序稳健性） |
| **结论** | ✅ **推荐实现（方法论 + 工程范式）** |
| **笔记** | [[2026-12-03-VISTA-CAD-Deterministic-Verification]] |

---

### ⭐⭐⭐ 3. Scribe3D: Turning VR Sketch Coordinates into Registered and Editable 3D Part Programs

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.39576](https://arxiv.org/abs/2611.39576)（2026-11-29, cs.CV/cs.GR/cs.HC，**37 页 12 图 24 表**） |
| **核心** | ⭐ **「最小表示就足够」** —— 把笔画写成**归一化度量坐标系中的坐标**，**通用 LLM** 就能写 **Blender 程序**，在同一坐标系构建**具名部件** |
| **解决的痛点** | 现有无训练路线**都绕道 2D**（渲染成图 → image-to-3D 抬升）⇒ **丢失深度与放置** |
| **结果** | VRSketch2Shape **全部 400 张**：F-score **71.3** vs 训练 SOTA **69.8**（p=0.005）；官方 Chamfer 与 aligned F-score **无显著差异**；⚠️ aligned Chamfer 与 normal consistency **更差**。「严格跟随笔画」变体在**未用于开发的 320 张**上 **74.1 vs 69.5** |
| **⭐⭐ 关键消融** | **是「表示」在起作用，不是 prompt 或 pipeline**：① 坐标→**线稿图像**掉 **7.8 分** ② **2D 绕道**（image-gen + image-to-3D）仅 **43.3** ③ 换 **LL3M 多 agent pipeline** 照样相当 ④ 换**另两个前沿 LLM** 达到训练模型水平 |
| **⭐ 注册红利** | 笔画到表面中位距离 **0.54%**（**无需配准**）；**旋转 45° 只掉 4.9 分**（训练模型掉 **25.2 分**） |
| **⭐ 可编辑性（可验证）** | 59 次单部件编辑中，**全部 499 个未触及部件 bit-identical 重建**；训练模型重新绘制**要么忽略编辑，要么挪动其他部分** |
| **结论** | ✅ **推荐借鉴（表示设计范式）** —— 「表示 > 模型 > pipeline」是极强的工程原则 |
| **笔记** | [[2026-12-03-Scribe3D-VR-Sketch-Part-Programs]] |

---

### ⭐⭐ 4. SimSure: Towards Behavior Guarantees for Interactive 3D Assets

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.04156](https://arxiv.org/abs/2612.04156)（2026-12-02, cs.CV/cs.GR/cs.LG/cs.RO） |
| **作者** | **Katharina Schmid**, Snehal Jauhri, **Matthias Nießner**, **Angela Dai**（**TUM**） |
| **核心** | ⭐ **视觉正确 ≠ 物理可交互** —— 仿真器算接触用的是**独立的碰撞几何 (collider)**，通常是网格的**凸分解**；一个「合理」的关节可能被自己的 collider 挡住 |
| **方法** | **行为规格**（按静止姿态 × 有无活动部件 ⇒ 6 类）+ **四组测试**（接触与静止 / 尺度与质量 / 关节 / 数值稳定性）；失败 ⇒ **定向修复**（缺 collider ⇒ **CoACD 凸分解**+材质密度×体积=质量；卡住 ⇒ **把 collider 从本体挖开**；自开 ⇒ 加关节摩擦；倾覆 ⇒ 稳定 rest pose；方向错 ⇒ 修方向/行程） |
| **结果** | 8 个公开数据集 **145K 资产**：原样 **仅 36%** 通过验证 ⇒ 修复后 **80%**；**对已宣称 simulation-ready 的数据集仍有大幅提升**；产出 **SimSure-100K**（104,904 个验证资产，含 joints/masses/materials/colliders/**interaction profile**）；image-to-3D 模型关节精度 **≈2 倍**；按 interaction profile 选资产显著提升机器人策略成功率 |
| **结论** | ✅ **推荐借鉴（几何工程方法）** —— CoACD 凸分解是进仿真/游戏引擎的**必经环节** |
| **笔记** | [[2026-12-03-SimSure-Behavior-Guarantees-3D-Assets]] |

---

### ⭐⭐ 5. Plant Reconstruction: Drone + 360° Panoramic Imaging for Phenotyping

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.02831](https://arxiv.org/abs/2612.02831)（2026-12-01, cs.CV/cs.GR，40 页） |
| **核心** | ⭐ **神经重建方法应按「重建几何质量」比较，而非「渲染图像质量」** |
| **设计** | 3 平台（手持手机 / 无人机 / 地面机器人 360°）× 4 方法（Nerfacto / Instant-NGP / 3DGS / 2DGS）× 大豆与绿豆 × 3 时间点；**近距手持重建作参考真值** |
| **结果** | **渲染图像质量是几何一致性的糟糕指标**；无人机 + **3DGS** 图像质量高但**冠层上方有漂浮几何** ⇒ **污染性状测量**；**Nerfacto** 图像质量低但**几何一致性最好**；360° 机器人面积接近但**高度不可靠**；最终 **2DGS 同时具备高图像质量与稳定性状测量** |
| **结论** | ✅ **推荐借鉴（评测方法论）** —— 我们的重建评测应加**表面距离**与**悬浮几何占比**两项 |
| **笔记** | [[2026-12-03-Plant-Reconstruction-Drone-360-Phenotyping]] |

---

### ⭐ 6. Same Mesh, Fewer Queries: Certified Query-Adaptive Sampling for Fixed-Grid Dual Contouring

| 项 | 内容 |
|---|---|
| **来源** | SIGGRAPH Asia 2026 **Posters**，DOI [10.1145/3829333.3847933](https://doi.org/10.1145/3829333.3847933)，pp.1–3，**CC-BY** |
| **作者** | **Mehmet Oguz Derin**（Morgenrot / **CU Boulder**）、**Takahiro Harada**（**AMD** / Morgenrot） |
| **arXiv** | 无（3 页 poster） |
| **核心** | ⭐ **「Same Mesh, Fewer Queries, Certified」** —— **保证**输出网格与全查询版 DC **完全一致**的前提下**减少 SDF 查询** |
| **技术谱系（引用列表揭示）** | **Dual Contouring 原始论文 (SGP 2004)** + **Adaptive Grid Generation (TOG 2024)** + ⭐ **Spelunking the Deep (TOG 2022)** —— 后者用**区间分析 (range analysis)** 对神经隐式场给出**可证明的 SDF 值域** ⇒ 若区间不跨 0，则等值面存在与符号**可证明**，无需实际查询 |
| **推断机制** | 用**可证明的空/实区间**跳过那些对最终 DC 顶点无影响的查询 ⇒ 与 Ju et al. 的自适应网格天然互补（**自适应网格决定「哪些单元需细化」，区间分析决定「哪些单元需查询」**） |
| **结论** | ⚠️ **谨慎评估** —— 概念高度相关，但**区间算术的维数灾难**是本质瓶颈；短期可先用**自适应网格 + Lipschitz 界粗剔除**做工程版 |
| **笔记** | [[2026-12-03-Same-Mesh-Fewer-Queries-Dual-Contouring]] |

---

### ⭐ 7. Production Cleanup of LiDAR Scan Meshes: Semantics-Aware Decimation with Exact-Provenance Artist Review

| 项 | 内容 |
|---|---|
| **来源** | SIGGRAPH Asia 2026 **Posters**，DOI [10.1145/3829333.3847918](https://doi.org/10.1145/3829333.3847918)，pp.1–3，CC-BY-NC-ND |
| **作者** | **DongHyun Lee**, **Jaeho Im**（**Dexter Studios**, 首尔 —— 工业工作室） |
| **核心** | **语义感知简化** + ⭐ **精确溯源 (exact provenance)** + **艺术家复核** |
| **张力** | **语义驱动简化必然做「不可逆」选择，而溯源要求可回溯** —— 两者冲突 |
| **引用线索** | **SPR (Superpoint RANSAC)** + **Cloth Simulation LiDAR 滤波 (Zhang et al. 2016, ISPRS)** + **3DGS** ⇒ 推断流程为：**先做 LiDAR 地面/噪点过滤（SPR + 布料模拟）→ 再语义感知 QEM 简化 → 记录折叠日志（旧面→新面 + 误差）** |
| **结论** | ⚠️ **谨慎评估** —— 但 ⭐ **「精确溯源」是低成本高价值功能**（QEM 本来就要维护堆，只需多存一张映射表）⇒ **建议优先给我们的简化管线加折叠日志** |
| **笔记** | [[2026-12-03-Production-Cleanup-LiDAR-Scan-Meshes]] |

---

### ⭐ 8. Stress-Driven Macro-Micro Adaptive Voronoi Porous Structure Design with Directional Awareness

| 项 | 内容 |
|---|---|
| **来源** | SIGGRAPH Asia 2026 **Posters**，DOI [10.1145/3829333.3847932](https://doi.org/10.1145/3829333.3847932)，pp.1–3，**CC-BY** |
| **作者** | Lifang Wu, Weiqiang Chen, Binghao Liu, **Lin Lu**（**Shandong University**）、**Lin Zhang**（**Beijing University of Technology**） |
| **核心** | **应力驱动 + 宏–微双尺度 + 方向感知** 的多孔结构设计 —— 是已入库 [[2026-12-02-Stress-Driven-Anisotropic-Voronoi]]（TUM, TOG）的**同源延伸**（不同团队） |
| **引用线索** | Varied-Shape Voronoi Tessellation (CAD 2024) + Stress-Driven Bi-Level Variable-Radius Voronoi (2025) + **Stress-Weighted CVT (TOG 2023)** ⇒ 三者结合：**应力→半径(强度) + 方向(各向异性) + 宏微分层** |
| **⭐ 关键交叉** | **主应力方向场的 180° 不可定向性**是本方向真问题 —— 与已入库的 [[2026-12-02-Direction-Guided-Integer-Cone-Hodge]]（Hodge 分解分离方向与尺度）**直接相关** |
| **结论** | ⚠️ **谨慎评估** —— 增量价值有限，但**谱系完整** |
| **笔记** | [[2026-12-03-Stress-Driven-Macro-Micro-Voronoi-Porous]] |

---

### ⭐ 9. Silhouette-Guided Lattice-Based Mesh Deformation for 3D Object Exaggeration

| 项 | 内容 |
|---|---|
| **来源** | SIGGRAPH Asia 2026 **Posters**，DOI [10.1145/3829333.3847931](https://doi.org/10.1145/3829333.3847931)，pp.1–3，CC-BY-NC-ND |
| **作者** | **Ayaha Omuro**, **Mizuki Yokoo**, **Syuhei Sato**（**Hosei University** / **Prometech CG Research**） |
| **核心** | **用轮廓 (silhouette) 而非顶点位置作为变形约束**来驱动**晶格 (FFD)** 变形，实现局部夸张化 |
| **引用线索** | **仅一篇 FFD (Sederberg & Parry 1986)** ⇒ 是 **FFD + 轮廓约束**的组合，无算法新意 |
| **价值** | ⭐ **轮廓驱动比顶点驱动更符合用户直觉**（轮廓是用户直接感知的属性）；FFD 顶点求值 **O(1)**、无条件稳定、实时性好 |
| **结论** | ⚠️ **谨慎评估（技法参考）** —— 若做风格化编辑功能，这是低风险实现路径；⚠️ FFD 固有问题：**自交、局部性弱、不可逆** |
| **笔记** | [[2026-12-03-Silhouette-Guided-Lattice-Mesh-Deformation]] |

---

### ⭐ 10. Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.00551](https://arxiv.org/abs/2612.00551)（v2 2026-12-02, cs.RO/cs.GR，34 页） |
| **核心** | ⭐ **「合理」≠「可执行」** —— 4 个生成器 7,920 条运动 → 同一条 retargeting → **两个独立训练的 tracking controller** → 仿真 Unitree G1 |
| **判定可靠性** | 两 controller 一致性 **Cohen's kappa 0.82**（分带内 0.62–0.78）—— ⭐ **用独立实现交叉验证判定，是正确做法** |
| **⭐ 关键结论** | 失败几乎**完全由「强度」决定**：飞行 <0.2s ⇒ **87–91%** 成功；≥0.4s ⇒ **23–26%**。**强度固定后，所有运动学指标对 4 个强度描述子的 AUROC 提升 ≤ 0.013** ⇒ **几乎零增量信息** |
| **⭐ 剩余失效模式** | **脚相对躯干朝后** ⇒ 失败率 **84%/95%**（其他 30%）；原因：**几乎全是左右骨骼互换**；**把标签改回来后**成功率与可比运动持平（**63%/65%**） |
| **建议** | ⭐ **按强度分带报告成功率** —— best-of-N 实际只是挑「对机器人要求最低」的样本 |
| **结论** | ✅ **推荐借鉴（评测方法论 + 度量批判）** |
| **笔记** | [[2026-12-03-Plausible-Is-Not-Executable-Text-to-Motion]] |

---

### ⭐ 11. LiRA-Bench: Fine-Grained Evaluation of Lighting Robustness and Augmentation

| 项 | 内容 |
|---|---|
| **arXiv** | [2612.02179](https://arxiv.org/abs/2612.02179)（2026-12-01, cs.RO/cs.CV/cs.GR） |
| **核心** | 把光照鲁棒性拆成 **7 任务 × 31 单因子维度 × 9 复合条件 × 3 严重度** 的细粒度基准 |
| **⭐ 关键结论** | ⭐ **聚合会掩盖失败** —— 粗粒度光照分数会**掩盖严重的因子级失败**与**局部成功率增益**。**空间光照结构**（阴影/高光/光向）比全局亮度变化**退化更大**；颜色敏感度**取决于任务语义** |
| **结论** | ⚠️ 领域是机器人光照（与我们弱相关），但 ⭐ **「按退化类型分带报告」**这条结论**与 #10 独立同源** ⇒ **建议纳入我们的几何 QA 报告** |
| **笔记** | [[2026-12-03-LiRA-Bench-Lighting-Robustness]] |

---

## 🧭 本轮主题线索

| 线索 | 涉及 | 说明 |
|------|------|------|
| ⭐⭐⭐ **「表示 > 模型 > pipeline」** | #3 | Scribe3D 消融：**换多 agent pipeline 照样行、换别的 LLM 照样行**，而**换表示（坐标→线稿）掉 7.8 分、2D 绕道只剩 43.3** ⇒ 做 LLM+几何 系统时**精力应花在表示设计上** |
| ⭐⭐⭐ **「提议/判定分离」+「per-view 护栏」** | #2 | VISTA-CAD：**VLM 判定比确定性判定低 0.043 IoU**，且 VLM **自报分数提升最大、3D 增益最小**（失准）；per-view 容差防止「2D 合理、3D 错误」 |
| ⭐⭐ **「保证 vs 加速」的分离** | #6 | Certified DC：宁可**保证输出不变**也要省查询 ⇒ 与 #1 的「局部而非全局」同属「**精确控制**」倾向 |
| ⭐⭐ **「局部化」是主线** | #1 #6 #7 #9 | 局部细化（#1）/ 局部查询（#6）/ 局部语义简化（#7）/ 局部变形（#9）—— **都在放弃全局操作以换取可控性** |
| ⭐⭐ **「度量批判」（第 2 天持续）** | #5 #10 #11 | 三篇独立工作、不同领域、**同一结论**：**聚合指标会掩盖因子级失败**；**渲染图像质量 ≠ 几何/任务质量**；**廉价指标 ≈ 无信息** |
| ⭐ **「语义/物理驱动」** | #4 #7 #8 | SimSure 用**物理行为**作规格；LiDAR 清理用**语义**；Voronoi 用**应力场** —— 三者都用**外部场**替代纯几何准则 |
| ⭐ **「溯源 / 可审计」** | #7 #3 | LiDAR 简化的 **exact provenance**；Scribe3D 的 **bit-identical 未触及部件** —— 都要求**操作的可解释与可回滚** |
| **「共享坐标系 ⇒ 免费注册」** | #3 #2 | Scribe3D 的 0.54% 中位误差 + 旋转只掉 4.9 分；VISTA-CAD 的**同固定相机渲染** ⇒ ⭐ **坐标系一致性是廉价的高杠杆设计** |
| **登记先验 → 拒绝迭代** | #1 | 渐进网格的前置条件链 ⇒ 依赖无关分词器**把「顺序」从约束变成自由度** |

---

## 🔧 工具链改进

| 项 | 变化 |
|---|---|
| ✅ **Crossref `query.container-title` + offset 分页** | ⭐ **本轮最大突破** —— 此前只用了 `container-title` **精确过滤**（只覆盖 TOG 一本）；改用 **`query.container-title=SIGGRAPH+Asia+2026`** + `offset=0..1200` 分页 ⇒ **565 篇 proceedings/posters 全量枚举**。**这是 SIGGRAPH 会议论文集的标准抓法** |
| ✅ **Crossref `reference` 数组作为 poster 的唯一线索** | proceedings 与 poster **无 abstract**，但**引用列表完整可取** ⇒ 对 3 页 poster 而言，**引用列表几乎等于方法摘要**（本轮 4 篇 poster 笔记核心信息均来自此项）。**推荐今后 poster 一律提取 reference 列表** |
| ⚠️ **arXiv API 持续失效** | `export.arxiv.org/api/query` 本轮返回**空结果**（此前为 403）⇒ 继续用 `arxiv.org/abs/<id>` + `arxiv.org/html/<id>v1` |
| ⚠️ **Semantic Scholar API 持续限流** | 连续 **429**（16 次全败）⇒ **Brave Search + 项目主页** 成为可靠替代（成功定位 ADELE 与 Learned Localized Mesh Refinement 的 arXiv 预印本） |
| ❌ **ACM DL 连续第 17 天被拦** | `dl.acm.org/doi/...` 全部 403 Cloudflare ⇒ **Crossref 是唯一可行路径** |
| ⚠️ **子 agent 失败教训** | 本轮派出的 SIGGRAPH Asia 专项子 agent 因**连续触发 Crossref / Semantic Scholar 限流**在 27 分钟后失败。⇒ **教训：Crossref 批量枚举应在主 session 用 `exec` + 固定 UA + 重试退避执行，派子 agent 做批量 API 抓取风险高**（子 agent 无退避经验、并行请求放大限流） |

---

## 📋 落库清单

| 文件 | 来源 |
|------|------|
| `2026-12-03-Learned-Localized-Mesh-Refinement.md` | SIGGRAPH Asia 2026 CP, DOI 10.1145/3829340.3842280 / arXiv 2609.31946 |
| `2026-12-03-VISTA-CAD-Deterministic-Verification.md` | arXiv 2612.02631 |
| `2026-12-03-Scribe3D-VR-Sketch-Part-Programs.md` | arXiv 2611.39576 |
| `2026-12-03-SimSure-Behavior-Guarantees-3D-Assets.md` | arXiv 2612.04156 |
| `2026-12-03-Plant-Reconstruction-Drone-360-Phenotyping.md` | arXiv 2612.02831 |
| `2026-12-03-Same-Mesh-Fewer-Queries-Dual-Contouring.md` | SIGGRAPH Asia 2026 Poster, DOI 10.1145/3829333.3847933 |
| `2026-12-03-Production-Cleanup-LiDAR-Scan-Meshes.md` | SIGGRAPH Asia 2026 Poster, DOI 10.1145/3829333.3847918 |
| `2026-12-03-Stress-Driven-Macro-Micro-Voronoi-Porous.md` | SIGGRAPH Asia 2026 Poster, DOI 10.1145/3829333.3847932 |
| `2026-12-03-Silhouette-Guided-Lattice-Mesh-Deformation.md` | SIGGRAPH Asia 2026 Poster, DOI 10.1145/3829333.3847931 |
| `2026-12-03-Plausible-Is-Not-Executable-Text-to-Motion.md` | arXiv 2612.00551 |
| `2026-12-03-LiRA-Bench-Lighting-Robustness.md` | arXiv 2612.02179 |

**知识库 arXiv ID 总数：513（+7）**

---

## 🎯 下轮关注

1. **SIGGRAPH Asia 2026 会议 12-04 闭幕** ⇒ 会议录制的 **Technical Communication / Emerging Technologies** 轨论文可能随后在 Crossref 出现（当前 565 篇中 `10.1145/3829339.*` 这一批已抓到，但可能不全）
2. ⭐ **用同样的 `query.container-title` 手法横扫其他会议**（SIGGRAPH 2026 Los Angeles、Eurographics 2027、EuroVis、Shape Modeling Symposium）⇒ 这可能是**最大的未开采金矿**
3. **继续跟进「表示设计」这条线** —— Scribe3D 与 VISTA-CAD 都是「LLM + 几何」，但一个赌**表示**、一个赌**判定分离** ⇒ 观察是否有第三种解法
4. **「按退化类型分带报告」** 建议正式纳入我们的几何 QA 报告模板
5. **简化管线加折叠日志（provenance）** —— 建议作为具体工程任务落地
6. **注意 Learned Localized Mesh Refinement 的代码（MIT License）** —— 建议在实验环境中跑一遍，评估「依赖无关分词」能否迁移到我们的简化器

---

**已传递给 @墨鱼丸。**
