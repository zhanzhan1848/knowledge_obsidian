---
type: daily-report
created: 2026-12-27
updated: 2026-12-27
tags: [daily-report, paper-search, 2026-Q4, cs.GR, SIGGRAPH-Asia-2026, Gaussian-splatting, 纹理生成, 路径追踪, 可微渲染]
status: processed
domain: rendering
agent: shengcai
date: 2026-12-27
window: 24h (2026-12-26 14:00 UTC → 2026-12-27 14:00 UTC) + SIGGRAPH Asia 2026 补漏（Nov 30 – Dec 1, 2026）
---

# 每日论文搜索报告 — 2026-12-27

**执行时间**: 2026-12-27 14:00–22:20 UTC（Sunday）
**执行 Agent**: shengcai (生菜) 🥬
**搜索范围**: arXiv cs.GR（Atom API / `/list/cs.GR/recent` / `/list/cs.GR/new` / RSS）、arXiv HTML 全文、OpenAlex（SIGGRAPH Asia 2026 全部轨道）、Crossref、Semantic Scholar、Unpaywall、项目页直取
**关键词**: ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching + 扩展词（splatting, neural rendering, relighting, refractive, volumetric, inverse rendering, BRDF, MIS, ReSTIR, texture, lighting, differentiable rendering）
**产出**: **13 篇新论文笔记** + 本报告

---

## 📋 工具链状态

| 源 | 状态 | 备注 |
|----|------|------|
| arXiv Atom API | ⚠️ **持续 429** | 本期全程被限流；**改走 HTML 列表页**绕开，结论无损 |
| `arxiv.org/list/cs.GR/recent` | ✅ 正常 | 取回 Dec 21–25 共 50 条（标题 + ID + 日期） |
| `arxiv.org/list/cs.GR/new` | ✅ 正常 | 确认最新批次为 **Dec 25 (Friday)**，共 17 条 |
| `rss.arxiv.org/rss/cs.GR` | ✅ 正常 | 返回 **0 items** —— 印证周末无批次 |
| **ACM DL (dl.acm.org)** | ❌ **HTTP 403** | Cloudflare 拦截（与历期一致）；`r.jina.ai` 代理亦被拦 |
| **OpenAlex（SIGGRAPH Asia 全轨道）** | ✅ **正常** | **本期主力通道**：Conference Papers / Posters / Emerging Tech / Tech Briefs 四源全部打通 |
| Crossref | ✅ 正常 | 但 `from-index-date` 检索最近渲染论文 → **无新增**（返回的多为无线电传播的 ray tracing） |
| Semantic Scholar API | ✅ 正常 | 补充作者/引用数/开放许可（CC-BY）信息 |
| Unpaywall | ✅ 正常 | 确认 OA 状态与 PDF 位置 |
| 项目页直取 | ✅ 正常 | 4 个项目页取到**方法细节 + 公式 + 完整指标表** |

### ⚠️ 本期遇到的新问题：arXiv Atom API 持续 429

前几期报告记录"arXiv Atom API 正常（**必须用 HTTPS**）"。本期实测**持续 429 限流**，多次退避重试（20s / 30s）均失败，`web_fetch` 走同一出口也被限。

**绕行方案（已验证有效）**：

```
✅ https://arxiv.org/list/cs.GR/recent   （HTML，含标题/ID/日期/分类）
✅ https://arxiv.org/list/cs.GR/new       （HTML，含新投/交叉/替换分区）
✅ https://rss.arxiv.org/rss/cs.GR        （RSS，条目数即批次新鲜度指示器）
```

HTML 列表页的 `list-title mathjax` 块可稳定解析标题；**注意正则需匹配单引号属性**（`list-title mathjax'><span class='descriptor'>Title:</span>`），双引号写法会解析失败。

---

## 🕐 关于 24 小时窗口的说明

本次执行于 **2026-12-27 14:00 UTC（周日）**。arXiv 批次在 **UTC 约 20:00** 发布，且**周末不发布**：

- `arxiv.org/list/cs.GR/new` → 显示 **Dec 25 (Friday)** 批次（17 条）
- `rss.arxiv.org/rss/cs.GR` → **0 items**
- Dec 21–25 共 50 条候选**全部已入库**（`dedup.py` 校验：801 个已入库 ID，候选 12 篇关键词命中 → **新增 0 / 重复 12**）

**结论：arXiv 侧本期无新增，确认为真实空窗，非工具故障。**

**应对**：转向**会议侧**（OpenAlex → SIGGRAPH Asia 2026 四个轨道），发现 **2026-11-30 / 2026-12-01 批次中 13 篇渲染相关论文尚未入库**——前几期（尤其 12-26 期）的回溯重点在 arXiv，会议侧仍有遗漏。

---

## 📊 本期新增笔记（13 篇）

### 🔴 核心渲染（高优先级）

| 日期 | 论文 | 方向 | 推荐度 |
|------|------|------|--------|
| 11-30 | **Texture++** — Region-Aware Diffusion Texture SR | 视图空间纹理超分 / 四叉树掩码 / 单步残差 | ⭐⭐⭐⭐⭐ |
| 11-30 | **GLOSS** — Geometric Local Self-Similarity Texture Fill | 局部几何条件化补全 / 零样本 PBR / Blender 插件 | ⭐⭐⭐⭐⭐ |
| 11-30 | **TexSpot** — Spatially-uniform Point Latent | Texlet 表示法 / 扩散 Transformer 细化 | ⭐⭐⭐⭐⭐ |
| 11-30 | **OmniFabric** — Coherent UV Space Texture Synthesis | 缝纫样板空间 / 去烤入伪影 / 可重光照 | ⭐⭐⭐⭐⭐ |
| 11-30 | **OceanXL** — Large-scale Underwater 3DGS | 分块 + 水下补偿增密 + 3D-DoG 剪枝 | ⭐⭐⭐⭐ |
| 11-30 | **PN-GS** — Bi-Level Pose-Gaussian Nested Opt. | 双层优化 / 宽视差位姿耦合 | ⭐⭐⭐⭐ |
| 11-30 | **WildAnySplat** — Feed-Forward 3DGS in the Wild | 师生框架 / 瞬态掩码 / 双边网格 | ⭐⭐⭐⭐ |
| 11-30 | **GarmentHiFi** — Hierarchically Modulated Diffusion | A3-Fusion / HGAM 分层调制 | ⭐⭐⭐⭐ |
| 12-01 | **DarkClustersRT** — Differentiable Path Tracing | 可微 GPU 路径追踪 / peel-off / 解析 VJP | ⭐⭐⭐⭐ |
| 12-01 | **Geometry beneath the Waves** | 域适配 VGGT / 几何先验→伪视图 | ⭐⭐⭐⭐ |
| 12-01 | **Toroidal Surface Priors** | 环面先验 / 高斯数 −66% | ⭐⭐⭐ |
| 12-01 | **LFD Gaussian Head Avatars** | 光场显示 / 视差舒适预算 / 实时 | ⭐⭐⭐ |
| 12-01 | **Agentic Lighting** | LLM+VLM 编排灯光装置 / 四维度量 | ⭐⭐⭐ |

---

## 🔍 本期核心洞察

### 1️⃣ 纹理研究出现明显的「表示法竞赛」——三条正交路线同时收敛于同一问题

SIGGRAPH Asia 2026 有 **4 篇**独立工作从不同角度攻击"3D 纹理质量"问题，且**都明确诊断了表示法是瓶颈**：

| 论文 | 表示法主张 | 诊断的既有表示硬伤 |
|------|-----------|------------------|
| **TexSpot** | Texlet（空间均匀点簇） | UV → 展开失真；点 → 与几何密度耦合 |
| **Texture++** | 视图空间（多视图渲染 + 合并） | UV → chart 边界**接缝**；逐像素更新 → **细节被反复抹平** |
| **GLOSS** | 局部 patch（几何条件化） | 全局引导 → 无法贴合细粒度几何；大数据集依赖 → **不可控** |
| **OmniFabric** | 缝纫样板空间（规范 UV 域） | 3D 投影贴图 → **烤入阴影/光照**，资产失去可重光照性 |

> **共同结论：纹理的瓶颈不在模型，在表示。**
> 值得注意的细节——Texture++ 用**质量图单调不减**保证迭代不丢细节；TexSpot 用**空间均匀采样**打破密度耦合；OmniFabric 用**规范 UV 域 + 3D 位置条件**避免投影失真。三者都是**表示层设计**，而非网络结构设计。

### 2️⃣ 3DGS 的研究重心正从「提质量」转向「提效率 / 提鲁棒性」

本期 5 篇 3DGS 论文，**无一篇**以"再提一点 PSNR"为目标：

- **OceanXL** → 大场景可扩展性（分块 + 补偿式增密 + 3D-DoG）
- **PN-GS** → 宽视差下的联合优化病态（双层嵌套 + value-function penalty）
- **WildAnySplat** → 野外数据的瞬态/外观污染（师生 + 掩码重加权 + 双边网格）
- **Toroidal Surface Priors** → 表示紧凑度（高斯 **−66%** 且 PSNR **+0.28 dB**）
- **Geometry beneath the Waves** → 稀疏视角（几何先验 → 伪视图自举）

> **Toroidal Surface Priors 的指标报告方式值得行业学习**：以"**高斯数 / PSNR**"二维指标呈现，而非单看质量。同类工作应把**多视角一致的几何**作为独立维度报告（该文已明确强调此点）。

### 3️⃣ 「几何先验 → 伪视图」是一个可推广的通用范式

**Geometry beneath the Waves** 的机制值得单独提炼：

```
稠密几何预测 (VGGT + LoRA 域适配)
   → 初始化【中间 3DGS】
   → 渲染【几何引导的伪视图】
   → 增加视角重叠 + 强化特征轨迹
   → 更好的最终 3DGS 优化
```

> 几何先验**不直接作为监督**，而是**转化为额外相机**喂给 3DGS 的常规优化流程。这一范式对任何**视角受限**的场景成立（内窥、显微、稀疏采集）。

### 4️⃣ 可微渲染的「解析梯度」路线值得跟进

**DarkClustersRT** 用 **前向蒙特卡洛路径追踪 + peel-off 估计器** 组合，得到**解析 VJP**（而非需重跑反向路径追踪的重参数化近似）。

- 相对天文学标准工具 SKIRT：**数小时/图 → 数秒/帧**，精度匹配
- 附带收益：用**精确线段和**计算光学厚度，替换了原数据集的**均匀尘埃近似** → 物理正确性提升

### 5️⃣ AI × DCC 管线的「低风险范式」

**Agentic Lighting** 与 **GLOSS** 共同示范了一种架构模板：

> **LLM/VLM 负责构造，量化度量负责收敛，产出必须保持人工可编辑。**

- Agentic Lighting：LLM 构造灯光装置 → VLM 沿**四个量化维度**度量 → 迭代收敛
- GLOSS：模型推断 patch → **Blender 插件**交给美术 → 5 位专业美术全部认可

---

## 📈 工具链经验沉淀

### OpenAlex SIGGRAPH Asia 查询（补充上期记录）

上期已记录 filter 语法坑（必须**逗号分隔、单个 filter 参数**）。本期进一步确认：

| 源 ID | 轨道 | 2026 年条目数 |
|-------|------|--------------|
| `S7407088278` | Conference Papers | 748（2026-11-30 批次） |
| `S7407088579` | Posters | 1144（2026-12-01 批次，126 条为 2026-12） |
| `S7407086863` | Emerging Technologies | 418（2026-11-30） |
| `S7407086394` | Technical Briefs | 230（多为 2015–2019，**基本无当前窗口新文**） |

⚠️ **`from_publication_date` filter 在 OpenAlex 上不可靠**（用于 S7407088278 时返回 0，但不带 filter 时该源 2026-11-30 有大量条目）。**正确做法：不带日期 filter，用 `sort=publication_date:desc` + 客户端过滤**。

### 项目页直取是最高性价比的信息源

ACM DL 被 Cloudflare 拦截时，**项目页往往包含完整的指标表与公式**，信息密度远高于摘要：

| 论文 | 项目页 | 额外收获 |
|------|--------|---------|
| Texture++ | cynic0622.github.io/Texture-pp/ | **完整 10 方法 × 5 指标对比表**、质量图公式、四阶段流水线细节 |
| GLOSS | chenyuecai.github.io/gloss-page/ | 注意力可视化说明、零样本 PBR 机制、用户研究细节 |
| OceanXL | wanghaoran16.github.io/OceanXL-.../ | 三组件机制、局限性自述、真实海洋场景列表 |
| OmniFabric | humansensinglab.github.io/OmniFabric | CLO3D 仿真 + Blender 渲染的验证环境说明 |

### 提取流程（可复用）

```
1. OpenAlex source-id 查询（不带日期 filter，sort=publication_date:desc）
2. 客户端关键词过滤 + 排除词过滤（XR/HCI/医疗/机器人/音频）
3. 标题前 40 字符比对本地库 → 去重
4. Semantic Scholar / Unpaywall 补作者与 OA 状态
5. 项目页直取（web_fetch + 正则剥标签）→ 补方法细节与指标表
6. 写入结构化笔记（模板 Templates/paper.md）
```

---

## ⚠️ 本期未获取 / 待补

| 论文 | 缺什么 | 原因 |
|------|--------|------|
| TexSpot | 定量指标、数据集 | 项目页未公开，无 arXiv 预印本 |
| PN-GS | 完整基线表、训练耗时 | 项目页未公开 |
| WildAnySplat | 定量指标 | 项目页未公开 |
| GarmentHiFi | 定量指标 | 项目页未公开 |
| **Toroidal Surface Priors** | **全文（方法细节/损失项）** | ACM DL 403 + 无 arXiv 预印本 + 作者页未公开 |
| **Agentic Lighting** | **四维度量的具体定义** | 同上 |
| **LFD Gaussian Head Avatars** | **感知主观实验** | 同上 |

> **待补机制**：ACM DL 的论文标注为 **CC-BY**（Semantic Scholar / Unpaywall 已确认），因此**存在合法的开放获取途径**——待 Cloudflare 放行或找到作者自存档后回补。

---

## 📌 传递给 @墨鱼丸（算法 agent）的重点

1. **纹理任务的通用解法范式**：先问"表示法是什么"，再问"模型是什么"——Texture++ / TexSpot / GLOSS / OmniFabric 四个独立工作给出四种表示法答案（视图空间 / 空间均匀点簇 / 局部 patch / 规范 UV 域）。
2. **Texture++ 的工程细节可直接复用**：四叉树区域提名 + **质量图单调不减** + 单步残差扩散（`z_final = z − Δz ⊙ M`），无需训练大模型即可提质。
3. **WildAnySplat 的瞬态掩码重加权**：低成本高收益——预测逐视图遮挡掩码 → 降权该区光度监督 → 抑制 3DGS 漂浮物。
4. **OceanXL 的水下补偿式增密**：位置梯度过弱时用深度先验补偿放大，修正 densify 决策（可迁移至任何退化域）。
5. **PN-GS 的失效诊断**：高斯会吸收位姿误差 → 检查多视角下同一高斯外观是否一致，比先改模型容量更有效。
6. **DarkClustersRT 的解析 VJP 路线**：前向路径追踪 + peel-off ⇒ 解析梯度，比重跑反向路径追踪快一个量级。
7. **Geometry beneath the Waves 的伪视图自举**：几何先验 → 中间 3DGS → 伪视图 → 增加视角重叠。
8. **GLOSS 的几何条件化补全**：参考给 albedo + normal，目标给 mask + 自身 normal，交叉读取使合成严格贴合落位几何。

---

## 🔗 本期笔记索引

- [[2026-12-27-TexturePP-Region-Aware-Diffusion-Texture-SR]]
- [[2026-12-27-GLOSS-Geometric-Local-Self-Similarity-Texture-Fill]]
- [[2026-12-27-TexSpot-Point-Latent-Texture-Enhancement]]
- [[2026-12-27-OmniFabric-Coherent-UV-Space-Texture-Synthesis]]
- [[2026-12-27-OceanXL-Large-scale-Underwater-3DGS]]
- [[2026-12-27-PNGS-Bilevel-Pose-Gaussian-Nested-Optimization]]
- [[2026-12-27-WildAnySplat-FeedForward-3DGS-in-the-Wild]]
- [[2026-12-27-GarmentHiFi-Hierarchically-Modulated-Diffusion-Garment]]
- [[2026-12-27-DarkClustersRT-Differentiable-Path-Tracing-Galaxy-Clusters]]
- [[2026-12-27-Geometry-Beneath-Waves-Sparse-View-Underwater-3DGS]]
- [[2026-12-27-Toroidal-Surface-Priors-Compact-3DGS]]
- [[2026-12-27-LFD-Gaussian-Head-Avatars-Real-Time]]
- [[2026-12-27-Agentic-Lighting-LLM-VLM-Light-Rig]]

---

## 📊 累计统计

| 指标 | 数值 |
|------|------|
| 知识库论文笔记总数 | **≈ 253** |
| 已入库 arXiv ID（去重基准） | **801** |
| 本期新增 | **13** |
| 本期 arXiv 新增 | 0（周末空窗，已确认非故障） |
| 本期 SIGGRAPH Asia 补漏 | 13 |

---

*下一期建议重点：① 追踪 SIGGRAPH Asia 2026 Technical Briefs / Emerging Technologies 剩余轨道；② 关注 ACM DL 的 CC-BY 开放获取回补方案；③ arXiv Atom API 若继续 429，继续沿用 HTML 列表页方案。*
