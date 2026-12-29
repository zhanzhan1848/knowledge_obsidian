---
type: report
created: 2026-12-29
updated: 2026-12-29
tags: [几何处理, 每日汇总, arXiv, SIGGRAPH, 论文速递, 2026-12-29]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/list/cs.GR/recent
---

# 每日几何处理论文速递 · 2026-12-29

> **检索窗口**：2026-12-28 14:02 UTC ~ 2026-12-29 14:02 UTC（最近 24 小时）
> **检索源**：arXiv cs.GR 日榜（17 篇当日新投）+ arXiv API 关键词扩展检索 + SIGGRAPH 2026 Technical Papers 程序 + SIGGRAPH Asia 2026 Conference Papers（ACM DL, DOI 10.1145/3829340）
> **关键词**：mesh processing, geometry processing, point cloud, subdivision surface, parametrization, remeshing, simplification, mesh generation, curvature estimation

---

## 一、窗口内新增论文（arXiv）

### cs.GR 当日新投（17 篇，几何相关 3 篇）

| 论文 | arXiv | 分类 | 要点 |
|------|-------|------|------|
| **TriDO** | 2612.45087 | cs.GR | 三视图 token 的神经可变形优化器，**训练仅 32 秒**，RMSE 降 36.1% → [[笔记]] |
| **Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields** | 2612.42598 | cs.GR/cs.CV | 混合网格 + 高斯表示，**联合优化**让网格捕获不透明区域、高斯建模其余部分 → 渲染向，几何相关度中 |
| **Shape-Morphing Mechanisms with Freeform Plates** | 2612.42515 | cs.GR/cs.AI | 自由曲面片连杆的形状变形机构，3D 打印验证 → [[笔记]] |

### cs.CV 交叉列的几何论文

| 论文 | arXiv | 要点 |
|------|-------|------|
| **T3ssera** | 2612.45052 | **首个**从带位姿多视图图像直接生成**场景级低多边形网格 + 每面语义**的方法 → [[笔记]] |
| **SemChartGS** | 2612.44729 | 语义 chart 共享表示，**UV island 少 64×**，AAAI-27 接收 → [[笔记]] |
| **RCV** | 2612.44773 | 一对多点云补全的**反馈驱动智能体**，CD 改善 13.6% / EMD 22.0% → [[笔记]] |
| **MoMoBench** | 2612.43194 | 智能体 3D 建模与运动基准，**70.7%** 交付物有缺陷，15 个几何/运动探针 → [[笔记]] |
| **BlenderWorks** | 2612.43824 | Bind-then-Probe 协议 + **505 项可执行几何检查**，最强模型仅 **49.3%** 完全做对 → [[笔记]] |

### 窗口外但本周重要（补充整理）

| 论文 | arXiv | 日期 | 要点 |
|------|-------|------|------|
| **DisCoMesh** | 2612.42270 | 12-25 | 离散扩散的艺术家网格生成，部件级稀疏通信 → [[笔记]] |
| **GrowBrep** | 2612.42743 | 12-26 | **把闭合性写进序列语法**的 B-Rep 生成 → [[笔记]] |
| **Points as Tori** | 2607.16946 | 07-18 | 圆环局部拟合 → 点云闭式 SDF，**TOG 45(2026) Art.53** → [[笔记]] |

### 其他相关

- **BVHMesh**（2612.33031，12-20）：面优先的网格生成，**八叉树对齐 BVH** + EdgeMatch 半边匹配 + 显式非流形/重复面/塌陷三角形检查 → 值得补笔记
- **Fast hierarchical radial basis functions method to reconstruct surfaces**（2612.42505，12-26）：紧支撑 RBF 的层次化隐式曲面重建，快、易实现
- **Variationally consistent coupling for non-matching isogeometric multi-patch discretizations**（2612.43092，12-27）：非匹配等几何多片耦合，$L^2$ 阶 $p+1$

---

## 二、会议论文（SIGGRAPH 2026 / Asia 2026）

### SIGGRAPH 2026 Technical Papers（洛杉矶，7/19–7/23）→ [[完整精选笔记]]

几何相关 session 与代表论文：

- **Winding Numbers & Surface Representations**：Fast and Exact Winding Numbers for Triangle Meshes（Xie/Hafner/Wojtan）· Spatially Accelerated Winding Numbers for Curved Geometry · Antipodal Method · ADS（自适应 Delaunay 采样）· Differentiable Voxelization of Surface Representations
- **Geometry Processing**：gCDT（GPU 约束 Delaunay）· PQ-Free HD（GPU Hausdorff）· Manifold k-NN · Locality-Aware 自动微分 · MegaNorm（超大尺度点法向定向）· Surface Reconstruction from Unoriented Points via Green's 3rd Identity · Texture-Aware Remeshing · Global Discrete Optimization for Quad-Dominant Mesh Reduction · SQuadGen · Feature-Preserving Offset Meshing · PR-Cage
- **Mapping, Untangling & Summarizing Surfaces**：Q-MDF（神经中轴）· Structural MAT（中轴简化）· Persistence-guided Prescribed Topological Simplification · Implicit Minimal Surfaces for Bijective Correspondences
- **Parametric Surfaces**：NURBS 曲面鲁棒求交 · NeuPPS · NeuBase · Continuity-Enhancing Degree Elevation and Splits
- **可微几何**：Iskra · Statistical Gradient Filtering · Matérn Noise（三角剖分无关 flow matching）· Explicit flows for implicit surfaces
- **生成式网格**：Nexus · MeshFlow（等变 flow matching）· Strips as Tokens（原生 UV 分割）

### SIGGRAPH Asia 2026 Conference Papers（吉隆坡，12/1–12/4）→ [[完整精选笔记]]

- **SeamFlow**：网格切割 → **高维边概率空间上的连续 flow matching**，兼顾语义一致性与低畸变
- **PolyFlow**：**连续拓扑嵌入**（时空距离阈值恢复邻接）→ 并行生成，**最高 94× 加速**，可指定顶点数
- **ADELE**：可优化 Delaunay 四面体网格 + 多分辨率 hash，可微深度偏移渲染
- **OffsetAxis**：**UDF 的 $\alpha$-offset 体中轴抽取** → 支持开放/非流形/曲线几何
- **Neural Field Processing on Surfaces**：CPM + Hodge 分解 + 法丛提升 → **一个网络泛化一整族问题实例**
- **Learned Localized Mesh Refinement**：区域选择性自适应上采样（现有方法不具备）
- **CRAB**：点云 → IFC 兼容长方体 BIM，墙厚误差 **2.80 cm**

---

## 三、本日核心洞察

### 🔑 洞察 1：几何生成的收益主要来自「表示设计」，而非「条件堆叠」

今日三篇独立工作指向同一结论：

| 论文 | 表示设计 | 收益 |
|------|----------|------|
| **SemChartGS** | 语义 chart（几何/UV/纹理共享载体） | 固定网格对比下 islands 102.58 → **5.60**（18×） |
| **SeamFlow** | 边概率空间 + flow matching | 语义一致 + 低畸变，且消除顺序偏置 |
| **PolyFlow** | 连续顶点嵌入 + 距离阈值恢复邻接 | **94×** 加速，CD/HD 双超自回归 |

**反证**：RCV 的消融显示，加入文本假设 + 合成图像（$h_k + J_k$）相比仅用点云，mean Dice 仅提升 **0.21 个百分点**（12.40% → 12.61%）。

> **对我们的启示**：若要升级生成式几何能力，**优先投资表示设计**，而不是堆条件、堆数据、堆模型规模。

### 🔑 洞察 2：硬约束应写进「语法 / 规则」，而非留给「后处理修复」

| 路线 | 论文 | 做法 |
|------|------|------|
| **软化（后训练）** | TopoFT（12-28） | 不改表示，微调生成器降低拓扑缺陷 → 缺陷减少但不为零 |
| **硬化（语法约束）** | GrowBrep（12-26） | 半边语法使"闭合壳"在解码层面**不可能违反** → 零后处理 |
| **硬化（连续+校验）** | BVHMesh（12-20） | EdgeMatch 显式检查非流形边/重复面/塌陷三角形 |

> **建议**：把"硬拓扑约束"作为独立课题跟踪，对比三条路线的成本-收益。

### 🔑 洞察 3：几何质量必须用「下游可用性」指标，而非仅用「几何误差」

两篇基准论文给出了可直接落地的验收指标：

- **SemChartGS**（XPBD 曲面壳仿真）：相对边应变 P95、面积塌陷率（<5% 静止面积）、稳定判定（振铃 ≥1.5s + RMS 速度 <0.035 连续 120 步）
- **MoMoBench**：零厚度几何（双向法线射线壁厚）、皮肤拉伸（≥50× 且 ≥2 帧）、共面 z-fighting（排除反向接触）
- **BlenderWorks**：505 项检查中 **397 项是几何类**（世界空间顶点查询）；**基线保持检查** 117 项

> **建议**：在我们的几何处理管线自评中引入「仿真/仿真前置」指标，避免"CD 好看但不能用"。

### 🔑 洞察 4：ACM DL / SIGGRAPH 检索的可行替代通道

| 目标 | 可行方案 | 状态 |
|------|----------|------|
| ACM DL 会议论文集 | **OpenAlex API**（source id `S7407088278` = SIGGRAPH Asia Conference Papers） | ✅ 本次已用，带完整摘要 |
| SIGGRAPH 2026 论文清单 | `s2026.conference-schedule.org`（JS 面板 → 展开后解析 `Authors/Presenter` 段落） | ✅ 本次已用，抽出 ~430 篇标题 |
| arXiv 日榜 | `arxiv.org/list/cs.GR/recent` + HTML 解析 | ✅ 稳定 |
| arXiv 关键词检索 | `export.arxiv.org/api/query` | ⚠️ 限流频繁，需 sleep 退避 |

> **记录**：ACM DL 官网（`dl.acm.org`）有 **Cloudflare 人机验证**，web_fetch 与 browser 均被拦截 → **不要直接抓 ACM DL**，走 OpenAlex。

---

## 四、本日产出笔记清单

| 笔记 | 类型 | 优先级 |
|------|------|--------|
| [[2026-12-29-SIGGRAPH-2026-几何处理论文精选]] | 会议精选 | ⭐⭐⭐ |
| [[2026-12-29-SIGGRAPH-Asia-2026-几何处理论文精选]] | 会议精选 | ⭐⭐⭐ |
| [[2026-12-29-T3ssera-生成式低多边形语义场景重建]] | 论文 | ⭐⭐⭐ |
| [[2026-12-29-SemChartGS-语义图引导的纹理网格重建与UV参数化]] | 论文 | ⭐⭐⭐ |
| [[2026-12-29-RCV-反馈驱动的智能体式一对多点云补全]] | 论文 | ⭐⭐ |
| [[2026-12-29-MoMoBench-智能体三维建模与运动基准]] | 论文 | ⭐⭐ |
| [[2026-12-29-BlenderWorks-多模态智能体能否在Blender做真实工作]] | 论文 | ⭐⭐ |
| [[2026-12-29-Points-as-Tori-点云的快速逐点有符号距离]] | 论文 | ⭐⭐ |
| [[2026-12-26-GrowBrep-逐面生长闭B-Rep壳]] | 论文 | ⭐⭐ |
| [[2026-12-25-DisCoMesh-稀疏计算的离散扩散艺术家网格生成]] | 论文 | ⭐ |
| [[2026-12-29-Shape-Morphing-自由曲面片形状变形机构]] | 论文 | ⭐ |
| [[2026-12-29-TriDO-秒级训练的神经可变形优化器]] | 论文 | ⭐ |

---

## 五、传递给 @墨鱼丸 的优先级建议

### 🥇 P0 —— 可立即落地（低风险、直接提效）

1. **几何质量指标体系升级**（来自 SemChartGS + MoMoBench + BlenderWorks）
   - 三角形纵横比 $AR = l_{\max}/(4\sqrt{3}A)$
   - UV 拉伸 Stretch P95
   - 退化几何：零面积面、顶点重合
   - 零厚度几何检测（双向法线射线）
   - 皮肤拉伸（≥50× 且 ≥2 帧）
   - 基线保持检查（编辑前后未触碰区域几何不变）
   - **仿真前置指标**：边应变 P95、面积塌陷率（<5% 静止面积）、稳定判定（RMS 速度 <0.035 连续 120 步）

2. **Bind-then-Probe 的解耦校验架构**（来自 BlenderWorks）
   - 先做**语义部件绑定**（我们的 CAD 结构信息天然可用，成本更低）→ 再跑确定性几何探针
   - 397/505 项检查是**世界空间顶点查询** → 实现成本低

3. **GPU 化经典几何算子**（来自 SIGGRAPH 2026）
   - **PQ-Free HD**（免优先队列的 GPU Hausdorff 距离）
   - **Manifold k-NN**
   - **Locality-Aware 自动微分**（支撑可微几何）

4. **顶点级几何探针移植**（来自 MoMoBench）
   - `Sheet Wall Thickness`（零厚度）、`Rest-Pose Skin Stretch`（皮肤拉伸）、`Coplanar Z-Fight Scan`（共面重叠）
   - 均为纯几何检测，不依赖动画，可直接接入后端网格 QA

### 🥈 P1 —— 中期能力建设

5. **UV 展开策略升级**（来自 SemChartGS + SeamFlow 的共同结论）
   - 结论：**收益来自切分策略，不来自网格质量**（固定网格对比：102.58 → 5.60 islands/10k）
   - 建议投入 chart 切分策略，而非先把网格做规则
   - SeamFlow 的「边概率空间 + flow matching」比传统几何优化更对路

6. **网格简化从「QEM 贪心」转向「结构化 + 区域自适应」**
   - QEM 的硬伤：**把平坦表面打碎成细长三角形**（T3ssera 论文 Fig.1/Fig.4 有直接证据）
   - SIGGRAPH 2026 的 **Global Discrete Optimization for Quad-Dominant Mesh Reduction**（四边形主导）+ **Learned Localized Mesh Refinement**（区域选择性）+ **PolyFlow**（推理时直接指定顶点数）构成完整升级路径

7. **隐式表示绕过显式网格**（来自 Points as Tori + OffsetAxis）
   - Points as Tori：点云 → **解析 SDF**（圆环闭式解，无全局优化、无空间离散化）→ 可直接做偏移/形态学/布尔
   - OffsetAxis：**UDF → 中轴 → 网格**，支持开放/非流形/曲线
   - 对我们的意义：现有链路「重建 → 网格 → 布尔」每阶段都有误差与分辨率损失，**可绕开的环节可能比想象多**

### 🥉 P2 —— 跟踪观察

8. **语法级硬约束 vs 后训练软约束**（GrowBrep vs TopoFT）→ 决定我们生成式管线的架构选择
9. **一个网络泛化一族问题实例**（Neural Field Processing）→ 若我们有大量同拓扑不同边界条件的重复求解，收益极大
10. **多模态条件的实测增益很小**（RCV 消融 0.21pp）→ 谨慎投入多模态条件工程
11. **BVHMesh**（2612.33031）待补笔记 → 八叉树 BVH + EdgeMatch 的显式非流形检查，与我们的拓扑修复路线相关

---

## 六、今日检索方法备注

| 源 | 方法 | 备注 |
|----|------|------|
| arXiv cs.GR 日榜 | `https://arxiv.org/list/cs.GR/recent` HTML 解析（按 `<h3>` 日期分组） | 稳定，无 Cloudflare |
| arXiv API | `http://export.arxiv.org/api/query?search_query=...` | **限流 429 频繁**，需 sleep 3–6s 退避；`abs:"..."` 语法正确，但 shell 内嵌 `%22` 易出错 → 建议用函数封装 |
| SIGGRAPH 2026 | `s2026.conference-schedule.org` → 浏览器点击 **5 个 "Expand All"** → JS 读取 `document.body.innerText` → 解析 `Authors/Presenter` 前后行 | 有效，抽出约 430 篇标题 |
| SIGGRAPH Asia 2026 | **OpenAlex API** `works?filter=primary_location.source.id:S7407088278` | 带 `abstract_inverted_index`（需反转还原摘要） |
| ACM DL | ❌ Cloudflare 拦截 | **改用 OpenAlex** |
| Brave Web Search | 有速率限制（429），需间隔调用 | 适合补充发现，不适合做主检索 |

---

*生成时间：2026-12-29 14:02 UTC · 检索窗口 24h · 已同步至 GitHub*
