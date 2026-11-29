---
type: summary
created: 2026-11-29
updated: 2026-11-29
tags: [daily-summary, 几何处理, 每日论文, 2026-11-29, 可微几何, Voronoi, 稀疏编码, 网格提取, 神经隐式, 组合几何]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://export.arxiv.org/api/query?search_query=cat:cs.GR
---

# 🥬 每日几何处理论文摘要 — 2026-11-29

> **搜索窗口**：2026-11-28 14:00 UTC → 2026-11-29 14:00 UTC（最近 24 小时）
> **搜索源**：arXiv cs.GR **API**（60 篇按提交日期降序，覆盖 2026-11-16 → 2026-11-25）+ arXiv cs.GR **RSS**（交叉验证）+ arXiv **全库 6 组几何关键词查询**（mesh processing / geometry processing / point cloud / parametrization / remeshing / simplification，232 篇去重候选）+ 4 篇 PDF 全文精读 + SIGGRAPH Asia 2026 官网
> **命中**：**7 篇几何相关且未入库**（全部完成精读与结构化笔记）

---

## 📌 本批次说明

**周末效应（连续第 2 天）**：2026-11-29 是**周日**，arXiv RSS 明确配置 `skipDays = [Sunday, Saturday]` —— cs.GR **当日无新公告批次**（RSS 返回 892 字节 / **0 个 item**）。arXiv API 的 `cat:cs.GR` 最新提交日期仍为 **2026-11-25**（周三），与上轮一致。

**本轮策略调整**：不再只扫 cs.GR 分类，而是把搜索面扩展到 **arXiv 全库 6 组几何关键词**，从 232 个去重候选中筛出真几何论文。这捞出了 3 篇 cs.GR 之外的关键论文（**TopSDF 在 cs.CV、VoroPlex 在 cs.CG、SPAC 在 cs.CV**）。**教训：几何处理论文大量投在 cs.CV / cs.CG / math.*，仅盯 cs.GR 会漏掉过半。**

**会议源状态**：

| 源 | 状态 | 备注 |
|---|---|---|
| **ACM Digital Library** | ❌ **连续第 14 天被拦截** | `dl.acm.org/action/doSearch` 返回 HTTP **403** + Cloudflare `Just a moment...` 挑战页 |
| **SIGGRAPH Asia 2026** | ⚠️ **论文列表仍未发布** | 官网（asia.siggraph.org/2026/submissions/technical-papers/）HTTP 200，但内容仍是投稿 FAQ；会议 **2026-12-01~04，KLCC 吉隆坡**（第 19 届，首届在马来西亚）—— **距开幕仅 2 天**，下轮重点盯 |
| **Eurographics** | ✅ 非会议窗口期 | 无新增 |
| **SIGGRAPH 2026** | ✅ 已有 10 篇归档 | 维持不变 |
| **ACM TOG（单篇）** | ✅ **本轮突破** | **TopSDF** 确认为 **ACM Trans. Graph. (SIGGRAPH) 2026 年 11 月**，29 页 |

**去重结果**：知识库已入库 **763** 个 arXiv ID（151 篇笔记）。本轮候选中 **7 篇**为几何相关且未入库（全部为 arXiv ID 全新，无版本更新）。

---

## 📚 本轮新增（7 篇）

### ⭐⭐⭐ 1. VoroPlex: A Python Framework for Multi-Threaded and Differentiable Voronoi Tessellation

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.33829](https://arxiv.org/abs/2611.33829)（v1, 2026-11-25, cs.CG/cs.DC/cs.LG/cs.MS） |
| **作者** | Peihang Lin, Shanmei Wanyan, Mucheng Zhu, Ying Jiang, **Chris H. Rycroft**, Chenfanfu Jiang, **Jiayin Lu**（UCLA / Yale / UW–Madison / LBNL） |
| **代码** | https://github.com/rycroft-group/voroplex（**BSD 3-clause**，Cython + 多线程 Voro++） |
| **核心** | **第一个把「并行」和「可微」同时带进 Python 的 Voronoi 剖分库**。破局点：**用「生成元标签」作可微性桥梁** —— 每个 Voronoi 顶点标注定义它的生成元，据此解析求 $\partial\mathbf{v}/\partial\mathbf{p}_i$，PyTorch 即可对 cell 面积/体积、界面面积反向传播 |
| **结果** | **100 万点 / 28 线程：2D 比 SciPy 快 46×，3D 快 39×**；提供 3 种表示（geometry / per-cell 带标签 / topology） |
| **性能剖面（3D GPU）** | 单次迭代 306 ms（剖分 123 / Forward 38 / Backward 88 / PyTorch 58）；**顶点导数在 GPU 上反而更慢**（88 vs CPU 33 ms，因导数在 CPU 算需数据往返） |
| **诚实之处** | **拓扑非精确一致**（双精度 ~1e-16），作者主张对实验数据不可解释；显存随 N 线性增长（3D 7×10⁵ 即超 11 GiB）；GPU 加速不完整 |
| **结论** | ✅ **推荐立即集成** —— 本批**开箱即用价值最高**，BSD 许可 + PyTorch 原生对接 |
| **笔记** | [[2026-11-29-VoroPlex-Differentiable-Voronoi-Tessellation]] |

---

### ⭐⭐⭐ 2. From Dense to Sparse: Morton-Ordered Sparse Mapping for Efficient 3D Mesh Generation (SPAC)

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.28913](https://arxiv.org/abs/2611.28913)（v1, 2026-11-21, cs.CV） |
| **作者** | Junjie Yang 等 13 人（华南理工 / 复旦 / UCSD / 清华 / SRIBD 等） |
| **代码** | https://github.com/yangjj007/SPAC + [SPAC-4B 权重](https://huggingface.co/Jack04810/SPAC-4B)（Qwen3-4B） |
| **核心** | 把稠密体素变成**可逆压缩的稀疏 SDF 词表**，让**一个共享 LLM 同时做 3D 理解与生成**。三件套：① **Sparse SDF VQ-VAE**（8× 下采样 R=256 → 32³ 格点 / 16 通道，保留显式坐标）；② **3D-BPE**（序列化**之前**按**面邻接 + 相对偏移**可逆合并 → macro token）；③ Morton 序列化后统一 LLM |
| **关键洞见** | **空间合并（3D-BPE）优于序列合并（1D）** —— 1D 邻近 ≠ 面邻接。3D-BPE 保留率 **0.754** < Morton 1D 0.803 < Hilbert 1D 0.820 < Random 1D 0.998 |
| **结果** | **序列长度 −45.4%**（6,873.2 → 3,753.1，P95 −42.2%，8,192 条规则 / 43,180 条记录）；**编码器 137.98 GFLOPs / 85.04 ms**（R=256，A100）vs ShapeLLM-Omni **41.38 TFLOPs / 4,227.84 ms** ⇒ **算力 ~300×、延迟 ~50×**；Objaverse captioning **五项指标全领先**（METEOR 21.50 / SimCSE 62.20）；文本→网格 FD **23.7** vs ShapeLLM-Omni 25.9；BBH 73.4 vs backbone 72.5（**没伤语言能力**） |
| **诚实之处** | 只生成**无纹理**网格；表面细节受限于 SDF 采样/码本/解码器；稀疏编码器成本仍近似二次增长；合并表离线冻结 |
| **结论** | ✅ **推荐实现** —— **3D-BPE 是与模型无关的纯序列压缩算法**，可单独移植到任何「网格→token」管线 |
| **笔记** | [[2026-11-29-SPAC-Morton-Ordered-Sparse-Mesh-Generation]] |

---

### ⭐⭐ 3. TopSDF: Topological Signed Distance Field for High-Quality Triangle Mesh Extraction from 3D Gaussian Splatting

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.18708](https://arxiv.org/abs/2611.18708)（v1, 2026-11-06, cs.CV） |
| **作者** | Khoi Do, Yu-kun Lai, Binh-Son Hua（Trinity College Dublin / Cardiff） |
| **发表** | 🔥 **ACM Trans. Graph.（SIGGRAPH）2026 年 11 月，29 页** |
| **核心** | 从 3DGS 提网格的瓶颈**不在渲染而在顶点自由度**。把 SDF 状态建模为**多元高斯随机场**，学习四面体顶点间潜在拓扑协方差 ⇒ 候选网格顶点可沿四面体**双极边**灵活放置；配合 **20-DoF 参数化**解决「一环邻域逼近妥协」 |
| **问题诊断（论文原词）** | 前人方法每格点只存**一个**标量 SDF ⇒ **梯度冲突（gradient collision）** + **几何挫败（geometric frustration）**，在复杂几何/薄结构/细细节上退化 |
| **关键洞见** | **把变分网格化能量直接注入 3DGS 与网格的联合优化**，并用**能量驱动的 GS 稠密化**取代启发式规则 ⇒ **可摆脱反侵蚀启发式惩罚项**，收敛更快更保真 |
| **结果** | **Mip-NeRF 360 网格化新视角渲染 +0.86 dB PSNR**（SOTA）；**三角形网格纵横比 0.37 → 0.49**（+32%）。数据集：Mip-NeRF 360 / Tanks & Temples / ScanNet++ |
| **诚实之处** | 潜在协方差推断**增加训练开销**；RKHS 连续网格化能量需跨多顶点查 kernel ⇒ **显存增加、限制四面体 batch**；网格上限极限仍可能代表性不足；训练耗时长于原生 3DGS |
| **结论** | ⚠️ **谨慎评估（全框架高难度）** —— 但**「变分网格化能量注入网格顶点优化」可独立摘取**，与生成模型解耦 |
| **笔记** | [[2026-11-29-TopSDF-Topological-SDF-Mesh-Extraction]] |

---

### ⭐⭐ 4. First-Hit Photoconsistency for Neural Surface Reconstruction

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.32998](https://arxiv.org/abs/2611.32998)（v1, 2026-11-24, cs.CV） |
| **作者** | Gabriel Lenain, Edmond Boyer, Jean Ponce（Inria Paris / ENS–PSL / Grenoble INP / NYU） |
| **核心** | 证明**神经隐式重建不需要联合优化几何与外观**：对每条参考光线做**球体追踪**求首个表面交点，用其位置+法向定义局部 patch，跨可见邻视图评估**光度一致性**。**无体渲染、无参数化外观模型、无前景掩码、单损失** |
| **问题诊断** | **几何-外观耦合歧义**：外观模型（颜色 MLP / 球谐）会**补偿几何误差**，照准图像但表面是错的。论文 Fig.2 实证：DTU scan 63 上 NeuS 渲染图与观测几乎一致，**几何却不准** |
| **结果** | **BlendedMVS 平均 Chamfer 最低**；**DTU 几何追平**主流方法。训练 ~5 h 10 min / 场景（H100，vs NeuS 4 h、Geo-NeuS 5 h、Neuralangelo 7 h），其中 ACMMP 初始化仅 ~10 min |
| **数值验证** | 球体追踪用 **192-bit Arb 区间算术**验证：L=6 步 **0 过冲、命中 99.83%**、Max 1.106、Max>1 仅 0.019% ⇒ 数值极可靠 |
| **工程坑（重要）** | **不要对法向求导**：穿过切平面法向反传 → **迭代时间 +20%、显存 +140%**，且 DTU 平均 CD1 反而更差（0.525 vs **0.478 mm**） |
| **结论** | ✅ **推荐实现** —— 概念简洁，「首个命中 + patch 光度一致性」可移植到任意表面监督 |
| **笔记** | [[2026-11-29-FirstHit-Photoconsistency-Neural-Surface-Reconstruction]] |

---

### ⭐ 5. Circle-Pattern Linear Systems for the Twenty Trivalent Delaunay Types of a Genus-Two Surface

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.29848](https://arxiv.org/abs/2611.29848)（v1, 2026-11-23, math.GT/math.CO/math.MG） |
| **作者** | Armando Rodado Amaris |
| **代码** | https://github.com/armandorodado/weierstrass-delaunay + **Lean 4 形式化**（Zenodo 10.5281/zenodo.23870957） |
| **核心** | 双亏曲面双曲商（6 个角为 π 的锥点）的 Delaunay 三角化有 **20 种三价组合类型**，但**只有 10 种真正可实现**。研究角系统 $A\mathbf{x}=\mathbf{1},\ \mathbf{x}\ge 0$（$A$ = 顶点-边关联矩阵，$\pi x_e$ = 相邻两外接圆交角） |
| **关键洞见** | **秩 ≠ 可行性**：全部 20 型 $\mathrm{rank}(A)=6$（含 6 型含环）⇒ 仿射解空间维数总是 Teichmuller 空间维数；但可行多面体 $P$ **只有 10 型是 6 维**，另 9 型维数 1/2/3（**非负性迫使楔角归零**），签名 (2,2,2,2,8,8) 型 **$P$ 为空** |
| **附加结论** | 9 型中的 5 型 + 空型**永不**作为 Delaunay 三角化出现；余 4 型仅作**非三价**分解的三角化出现；$P$ 所有顶点**半整数**；10 个满维型中每个 facet $x_e=0$ 都在 **Whitehead move 可容许**边处（反之不然）；自由展开增长率 **~7.093**。**所有有限性断言经独立程序 + Lean 4 双重验证** |
| **结论** | ⚠️ **理论参考** —— 但「秩 ≠ 多面体维数」对写网格优化求解器有直接工程价值 |
| **笔记** | [[2026-11-29-GenusTwo-Delaunay-Circle-Pattern-Systems]] |

---

### ⭐ 6. Star Triangulations

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.27936](https://arxiv.org/abs/2611.27936)（v1, 2026-11-20, math.CO，19 页 11 图） |
| **作者** | Dimitris Bogiokas, Franziska Donhauser |
| **核心** | 完全刻画**星型配置**（凸位置 $n$ 点 + 1 内部点，无三点共线）的全三角剖分。构造性双射：星型配置 ↔ 特定 **Young 图** ↔ 二进制序列 ↔ **黑白手镯**（编码二面体群轨道） |
| **结果** | 等价类恰有 $2^{n-1}-n$ 个；每个类的全三角剖分数有闭式公式（**Catalan 数** + 关联 Young 图的分拆；另有仅用 Catalan 数 + 手镯珠结构的公式）；点在保持星型约束下自由移动 ⇒ 存在 $\binom{2n-3}{n-3}$ 个**拓扑不同**的全三角剖分 |
| **结论** | ⚠️ **理论参考** —— 但**可作三角剖分器的完备性测试 oracle** |
| **笔记** | [[2026-11-29-Star-Triangulations]] |

---

### ⭐ 7. A Universal 8-Vertex Origami Torus Triangulation

| 项 | 内容 |
|---|---|
| **arXiv** | [2611.21909](https://arxiv.org/abs/2611.21909)（v1, 2026-11-16, math.MG，26 页 8 图） |
| **作者** | Peter Doyle, Fabian Lander, Richard Evan Schwartz, Steve Trettel |
| **核心** | 证明**每一个**平环面都能用**同一个 8 顶点三角剖分**实现为折纸环面（平环面到 $\mathbb{R}^3$ 的分片仿射等距嵌入），该剖分**度序列 $(4,6,6,6,6,6,7,7)$** ⇒ 折纸环面的 **8 顶点通用剖分** |
| **结论** | ⚠️ **优先级最低** —— 无工程产物；「固定拓扑承载一类几何」的思路对程序化几何有概念价值 |
| **笔记** | [[2026-11-29-Universal-8-Vertex-Origami-Torus]] |

---

## 🔧 可直接落地的技术点（给 @墨鱼丸）

| # | 技术 | 来源 | 难度 | 建议 |
|---|---|---|---|---|
| 1 | **可微 Voronoi（VoroPlex）** | VoroPlex | **低** | **直接装**。BSD 许可，PyTorch 原生；100 万点快 39–46×。做可微几何基元、CVT 优化、界面能最小化 |
| 2 | **3D-BPE 可逆合并** | SPAC | **中** | 与模型无关的纯算法，可套到任何「网格→token」管线。面邻接+相对偏移合并规则可离线统计，无需训练 |
| 3 | **首个命中 + patch 光度一致性** | First-Hit | **中** | 可替换现有体渲染分支，直接对表面做光度监督。⚠️ **不要对法向求导**（+140% 显存且更差） |
| 4 | **变分网格化能量注入顶点优化** | TopSDF | 中高 | 与生成模型解耦，可套到任何「网格+3DGS 联合优化」管线。⚠️ 先用**离散边长/角度能量**近似，避开 RKHS 显存墙 |
| 5 | **3D-BPE 消融指标体系** | SPAC | 低 | 压缩比 / 长度归一化 unigram cost / bigram-trigram 熵 / 保留率 —— 评估任何 token 化方案的标准尺子 |

---

## 📌 待办与跟踪

- ⏰ **SIGGRAPH Asia 2026 论文列表**：会议 **2026-12-01~04**（距今 **2 天**），下轮必查 —— 预计是本批"理论论文"的正式归宿
- ⚠️ **ACM Digital Library**：连续 **14 天** 403。需换路径（DOI 解析、Semantic Scholar API、或用 `dl.acm.org/doi/` 直达单篇）
- 🔍 **扩大搜索面**：本轮证实几何论文大量投在 **cs.CV / cs.CG / math.CO / math.GT / math.MG** —— 后续每日任务应保留全库关键词查询
- 🔗 **未入库但相关（留待下批）**：`Aqua2CAD`（水下立体点云 CAD 重建，Chamfer −60%，arXiv 2611.32835）、`PointX`（多视图一致内参，2611.33157）、`PhysDec`（物理约束形状分解，2611.31924）—— 本轮未达几何处理核心度，顺延至下一批候选

---

## 📊 本轮统计

| 项 | 数值 |
|---|---|
| 搜索窗口 | 2026-11-28 14:00 → 2026-11-29 14:00 UTC |
| arXiv cs.GR API | 60 篇（最新提交 2026-11-25，周末无新批次） |
| arXiv cs.GR RSS | 0 items（892 B，weekend skip 确认） |
| 全库关键词候选 | 232 篇去重 |
| 命中（几何相关且未入库） | **7 篇** |
| PDF 全文精读 | **4 篇**（SPAC / VoroPlex / First-Hit / TopSDF） |
| 新建笔记 | **8 个**（7 论文 + 1 摘要） |
| 已知 arXiv ID 去重库 | 763 → 770 |
| 会议源 | ACM DL ❌403 · SIGGRAPH Asia ⚠️未发布(倒计时2天) · EG ✅ |
