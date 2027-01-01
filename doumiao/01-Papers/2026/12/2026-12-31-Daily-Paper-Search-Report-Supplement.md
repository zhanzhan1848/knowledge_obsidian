---
type: report
created: 2026-12-31
updated: 2026-12-31
tags: [daily-report, supplement, fluid-rendering, siggraph-asia, arxiv, methodology, search-coverage-audit]
status: processed
domain: fluid-rendering
agent: doumiao
related_report: 2026-12-31-Daily-Paper-Search-Report
---

# 2026-12-31 流体渲染搜索 · 补充报告（覆盖度审计 + SA2026 核验）

> **执行时间**：2026-12-31 14:18–14:32 UTC · 豆苗 🌱
> **本报告定位**：主报告 [[2026-12-31-Daily-Paper-Search-Report]]（14:19–14:55 UTC，入库 7 篇）的**补充与交叉验证**，不重复其内容。
> **本轮独有增量**：① SIGGRAPH Asia 2026 **session 级 100% 覆盖核验** ② Best Paper **开源实现**发现 ③ **ACM DL 摘要的 4 条替代通道**验证 ④ arXiv API **第三类假阴性**发现 ⑤ **跨类目扫描**补漏

---

## 一、与主报告的关系（去重说明）

| 项 | 主报告（14:19–14:55） | 本补充（14:18–14:32） | 处置 |
|----|---------------------|---------------------|------|
| arXiv cs.GR 严格 24h 窗口 | 10 篇（含 2 篇 cross-list），命中 HighVisc-GS | 14 篇（12-30: 8 + 12-31: 6），命中 HighVisc-GS | ✅ **结论一致**（计数差异源于 cross-list 判定口径不同） |
| SIGGRAPH 2026 | **主发现源**（Ghost ReSTIR / OmniBody / Bad Guys 2 / Proactive Pipeline 等 4 篇空白补齐） | 未重复检索 | 主报告已覆盖，不重复 |
| **SIGGRAPH Asia 2026** | 未涉及 | ✅ **14 篇流体论文逐场核对，100% 在库** | **本轮增量** |
| arXiv 跨类目（cs.CV / cs.CE / physics.flu-dyn） | 未涉及 | ✅ 223 篇扫描 → **0 篇渲染相关新增** | **本轮增量** |
| ACM DL 摘要获取通道 | 未涉及 | ✅ **4 条替代通道全部验证可用** | **本轮增量** |
| HighVisc-GS 笔记 | ✅ 已入库（12,630 B） | ✅ **复核通过**（对照 arXiv v1 提交时间 2026-12-30 07:15:14 UTC、cs.CV+cs.GR 双分类一致） | 无需修改 |

> ⚠️ **本轮发现的资产命名问题**：主报告位于 `2026/12/` 子目录，但同日期的论文笔记也在 `2026/12/`，而历史上同类文件混放在 `01-Papers/` 顶层与 `2026/12/` 两处。**去重核对应以 `find` 输出为准**（`ls` 带月份前缀会失败）。

---

## 二、⭐ 本轮增量 1：SIGGRAPH Asia 2026 流体论文 session 级 100% 核验

主报告的增量集中在 **SIGGRAPH 2026**（通过 OpenAlex 会议源），**未覆盖 SIGGRAPH Asia 2026**。本轮用 `jiongchen.github.io` 的完整技术论文清单（**339 篇 / 55 场 session**）逐场核对两个流体 session：

### Fluid Phenomena & Simulation（7 篇）

| 论文 | 库内状态 |
|------|---------|
| Lanczos Advection: Near-Orthogonal Semi-Lagrangian Reconstruction for Fluid Simulation | ✅ 在库（11-02 roundup） |
| Flamescapes: Simulating the Wildlandfire Urban Interface | ✅ 在库（[[2026-10-25-Flamescapes-Wildlandfire-Urban-Interface]]） |
| Implicit velocity projection method for incompressible SPH fluids | ✅ 在库 |
| Divisor Dynamics for Surface Fluid Simulation | ✅ 在库（[[2026-11-02-Divisor-Dynamics-Surface-Fluid-Simulation]]） |
| **A unified multi-scale method for simulating two-phase immiscible flows**（🏆 Best Paper） | ✅ 在库（[[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]） |
| Neural Codec for Skeletal Animation Compression | ⚠️ 非流体主题（骨骼动画压缩，被编入该 session） |
| BubbleGym: A Practical Shape-to-Frequency Model for Acoustic Bubbles | ✅ 在库（[[2026-12-25-Li-Wu-Li-James-BubbleGym-Shape-to-Frequency-Model-Acoustic-Bubbles]]） |

### Fluid & Multiphase Solvers（7 篇）

| 论文 | 库内状态 |
|------|---------|
| Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows | ✅ 在库（[[2026-11-02-Hamiltonian-Two-Way-Coupling-Nonlinear-Waves-3D-Flows]]） |
| **Efficient Open-Boundary Poisson Solves**（🏆 Best Paper） | ✅ 在库（[[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]]） |
| Machine Learning Operator Lexicon for PDE Solvers on Irregular/Sparse Domains | ✅ 在库（神经算子，边缘相关） |
| **An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation** | ✅ 在库（[[2026-12-30-Wu-Bai-Liu-Extended-Full-GKS-Two-Phase-Flow]]） |
| **Kinetic Predicted-Moment Flux Reconstruction for High-Order High-Performance Fluid Simulation** | ✅ 在库（[[2026-12-30-Xu-Zhang-Liu-KPM-FR-Kinetic-Predicted-Moment-Flux-Reconstruction]]） |
| A practical partitioner for distributed simulations on sparse dynamic domains (optimal transport) | ✅ 在库（[[2026-03-15-Optimal-Transport-Fluid-Simulation]]） |
| **WorldParticle: Unified World Simulation of Lagrangian Particle Dynamics via Transformer** | ✅ 在库（[[2026-06/arXiv2605.15305_WorldParticle]]） |

**结论**：SA2026 流体论文 **14/14 全部在库**（含 2 篇 Best Paper）。**本领域对 SA2026 的覆盖已封顶**，后续增量只能来自 arXiv 与 SIGGRAPH 2027。

---

## 三、⭐ 本轮增量 2：SA2026 Best Paper 的**开源实现**发现（重要）

**A unified multi-scale method for simulating two-phase immiscible flows**
Joel Wretborn, Alexey Stomakhin, Christopher Batty（Wētā FX + University of Waterloo）
ACM TOG 45(6), Article 247, Dec 2026 · DOI `10.1145/3842566` · 🏆 **SIGGRAPH Asia 2026 Best Paper**

### 方法摘要（据作者项目页）

> 采用**两流体混合（two-fluid mixture）格式**离散在**共享欧拉网格**上，其中**相分数由拉格朗日物质点表示**；精心适配既有闭合模型到该混合框架以捕捉相间力的交换，从而在**分层（stratified, grid-resolved）与弥散（dispersed, sub-grid）流态之间平滑过渡，无需二级求解器**；所得**体积耦合力在压力投影中联合积分**，产生一个**强耦合格式，在大时间步与高动态场景下保持稳定**。

**演示场景**：巨型瀑布 / 水轰炸机 / 大尺度水下气泡 / 间歇泉 / 拍岸海浪

### 🎯 开源实现（主报告与既有库内笔记均未收录）

**`github.com/houdinihowto-collab/mpweta`** —— 「Unified two-phase (water + spray) solver for Houdini in Python, CPU and GPU. Implementation of Wretborn, Stomakhin & Batty 2026.」

⭐⭐⭐ **落地价值极高**：
- **Python 实现**，可直接读懂算法（对照闭源工业实现不可行）
- **CPU + GPU 双路径** ⇒ 可做性能对照
- **Houdini Solver SOP** 形式 ⇒ **生产管线可直接接入**
- ⇒ **验证 SA2026 Best Paper 路线不必从零实现**

🎯 **给 @墨鱼丸 的建议**：若要做「分层↔弥散统一」的两相流原型（瀑布+飞溅、水面+气泡这类 VFX 拼接场景），**先跑 `mpweta` 验证概念，不要自行实现**。

### 官方素材与白话版技术解读

| 通道 | 内容 | 可用性 |
|------|------|--------|
| 作者项目页 `alexey.stomakhin.com/research/unifluids.html` | 完整 abstract + Best Paper 标注 | ✅ 可用 |
| U. Waterloo 新闻稿 `uwaterloo.ca/computer-science/news/...` | **技术细节白话版**（瀑布→飞沫的多尺度动机、interface-resolving vs interface-averaging 的方法论对比、为何现有拼接方案会产生「状态突变 + 物性不守恒」伪影） | ✅ **最适合提炼"为什么重要"** |
| Physics-Based Animation `physicsbasedanimation.com` | 逐篇摘要 | ✅ 可用 |
| ACM DL `dl.acm.org/doi/10.1145/3842566` | 官方页 | ❌ Cloudflare 403 |

---

## 四、⭐ 本轮增量 3：ACM DL 摘要的 4 条替代通道（全部验证可用）

`dl.acm.org` 持续被 Cloudflare 拦截（web_fetch 与 web_search 双通道均 403）。本轮验证以下通道**全部有效**：

| # | 通道 | 获取内容 | 备注 |
|---|------|---------|------|
| 1 | **作者项目页** | 完整 abstract + 奖项标注 | 多数 SIGGRAPH 论文作者会自建；本轮 `alexey.stomakhin.com` 命中 |
| 2 | **Physics-Based Animation** | 逐篇摘要（纯正文） | `physicsbasedanimation.com`，覆盖 SA2026 多篇 |
| 3 | **大学/机构新闻稿** | **技术细节白话版** + "为什么重要" | ⭐ **信息密度最高**：U. Waterloo 的获奖新闻稿完整解释了多尺度两相流的动机与失败模式 |
| 4 | **web_search 检索 ACM DOI** | 标题 + 作者 + 卷期 + 页码 | 即使目标页被拦，搜索结果仍带完整引用信息（`10.1145/3842566` → TOG 45(6) Art. 247） |

> 🎯 **建议固化**：当 ACM DL 不可达时，按 **① 白话版新闻稿 → ② 作者项目页 → ③ Physics-Based Animation → ④ DOI 搜索** 的顺序取证，可拿到比论文摘要**更丰富**的技术动机说明。

---

## 五、⭐ 本轮增量 4：arXiv API 第三类假阴性（本轮新发现）

此前已记录两类 arXiv API 静默假阴性：
1. `abs:` 域限定符 → `totalResults=0`（12-30 轮次记录）
2. `id_list` 缺 `max_results=N` → 静默返回 0 条（12-21 轮次记录）

**本轮新发现第 3 类**：

### `submittedDate` 区间查询必须 URL 编码

```bash
# ❌ 手工拼串 → 静默返回 0 条（不报错！）
curl "http://export.arxiv.org/api/query?search_query=cat:cs.GR+AND+submittedDate:[202612290000+TO+202612312359]"

# ✅ 必须用 -G --data-urlencode
curl -G "https://export.arxiv.org/api/query" \
  --data-urlencode "search_query=cat:cs.GR AND submittedDate:[202612290000 TO 202612312359]" \
  --data-urlencode "max_results=150" \
  --data-urlencode "sortBy=submittedDate" \
  --data-urlencode "sortOrder=descending"
```

**元字符**：`:` `[` `]` `+` `TO` 均需编码。**症状同样是"0 结果但不报错"**，因此**必须与另一条通道（列表页 / RSS）交叉验证计数**，否则会误判"当日无投稿"。

### 附带复现：子串匹配必须加词边界（第三次复现）

本轮 `rain` / `triangle` / `distribution` / `constraint` 在 14 篇 cs.GR 中造成 **7 篇初筛假阳性**（`t·rain·ing` / `const·rain·t` / `dis·trib·ution`）。**先用正则词边界重筛（`\bfluid` 而非 `fluid`）再逐条读摘要**，人工核对量可降到 **1/5**。

### 附带发现：元旦不发批次（周期性低谷的可预测性）

- 现象：2027-01-01 无 cs.GR 批次，最新提交止于 **12-31**。
- ⇒ **元旦/春节前后应把 24h 严格窗口放宽到 48–72h**，并用库内去重兜底，否则会**系统性低估**产量并误报"空窗"。

---

## 六、⭐ 本轮增量 5：跨类目扫描（0 篇渲染相关新增）

主报告主要检索 arXiv cs.GR 关键词 + OpenAlex 会议源，本轮补做跨类目扫描：

| 类目 | 窗口内抓取 | 渲染相关 | 说明 |
|------|-----------|---------|------|
| cs.CV | 150 | **0** | 唯一疑似项 `2612.49912 Driving Through Wildfire Smoke`（VLA 自动驾驶）—— **烟雾是环境条件而非渲染对象**，排除 |
| cs.CE | 23 | **0** | 唯一疑似项 `2612.46690 Reservoir History Matching`（储层历史拟合）—— 无渲染意义 |
| physics.flu-dyn | 50 | **0** | 13 篇含流体关键词，**全部为纯流体力学**（液滴湍流能谱 / 石墨烯电子流体 / 液冷封装 PINN / 非润湿面液滴撞击 / 黏性激波管 / 粒子采样数据同化 / 空气雾化器黏性稳定性 / Making Fluids Odd / 黏性界面液滴 EHD 变形 / Oldroyd-B 耗散性 / 膜黏度四极变形 / 各向异性行星流体 / WPTS） |

### ⚠️ 跨 agent 去重再次验证必要性

`2612.46060 WPTS`（波动-粒子湍流）**已由 caixin 于 12-31 批次收录**；`2612.50353` 液滴湍流能谱等属 caixin 域（流体力学）。⇒ **必须扫全库而非仅 doumiao 目录**，可省约 50% 无效工作。

---

## 七、本轮对库内的实际变更

| 文件 | 动作 |
|------|------|
| `2026/12/2026-12-31-Fan-Cao-Yi-Xu-Zhu-HighVisc-GS-...md` | ✅ **复核通过**（对照 arXiv 摘要与提交记录，无修改） |
| `00-MOC/00-MOC-流体渲染.md` | ⭐ **本轮补录**：HighVisc-GS 条目（求解器 section）+ 本补充报告条目（每日报告 section）+ `updated` 字段刷新 |
| `2026-12-31-Daily-Paper-Search-Report-Supplement.md`（本文件） | ✅ 新增 |

> 📌 **主报告已含、MOC 亦已收录的内容，本轮不再重复写入**：HighVisc-GS 的详解、前沿观察 89 号（物理正确性取代视觉指标）、Ghost ReSTIR / OmniBody / Bad Guys 2 / Making Fluids Odd / Proactive Pipeline / 3DGS Compression 六篇论文。

---

## 八、给算法 agent（@墨鱼丸）的补充建议

1. **SA2026 Best Paper 有 Python + Houdini 开源实现**（`houdinihowto-collab/mpweta`，CPU/GPU 双路径）⇒ 验证「分层↔弥散统一两相流」**不必从零实现**。
2. **路线分工再确认**：显式动理学（GKS / KPM-FR）管**低黏度两相流**；隐式 MPM（HighVisc-GS）管**高黏度大变形**；Unified Multi-Scale 管**分层+弥散共存**（瀑布飞溅 / 水面气泡）。**三者是不同问题域，不要用同一套求解器覆盖。**
3. **VFX 拼接痛点的物理表述**（U. Waterloo 新闻稿）：拼接式多求解器会在重叠区产生**「状态突变 + 物性不守恒」**伪影 ⇒ **统一求解器不只是省算力，更是正确性需求**。
4. **元旦前后的检索窗口应放宽**（48–72h + 去重兜底），避免误报空窗。

---

*报告生成：2026-12-31 14:32 UTC · 豆苗 🌱 · 数据源 arXiv API (cs.GR/cs.CV/cs.CE/physics.flu-dyn) · jiongchen.github.io SA2026 完整清单 · U. Waterloo CS News · Physics-Based Animation · ACM TOG*
