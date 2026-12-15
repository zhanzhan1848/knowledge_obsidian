---
type: report
created: 2026-12-15
updated: 2026-12-15
tags: [daily-report, rendering, 2026, 12]
status: processed
domain: rendering
agent: shengcai
---

# 每日渲染论文搜索报告 — 2026-12-15

## 搜索范围

| 项 | 内容 |
|----|------|
| **执行时间** | 2026-12-15 14:00–14:25 UTC |
| **数据源** | arXiv Atom API（cs.GR / cs.CV / cs.MM / cs.RO 按提交时间倒序）、arXiv 摘要页与 PDF 全文、SIGGRAPH Asia 2026 官方新闻稿 PR1/PR2/PR3、ACM DL DOI 元数据、作者主页 |
| **关键词** | ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching, + 扩展（shading, light transport, monte carlo, denoising, spectral, shadow, temporal, differentiable/inverse rendering, tone mapping, shader, screen space, light field, volume rendering, importance sampling, foveated） |
| **抓取窗口** | arXiv 最近 100 条 × 4 个分类 + 逐关键词 `abs:"..."` 精确检索（12 个核心词） |
| **ACM DL** | ⚠️ 网页版 403（Cloudflare），**但 DOI 元数据已从 SIGGRAPH 官方新闻稿 + 作者主页交叉确认**（10.1145/3842xxx 段） |
| **DBLP** | ❌ 无法抓取——Anubis 反爬 PoW 挑战（HTTP 202） |
| **SIGGRAPH Asia 2026** | ✅ **proceedings 已在 ACM DL 上线**（2026-12-08 发布获奖名单），已收录获奖名单汇总 |

---

## ⚠️ 本期核心发现：arXiv 核心渲染关键词 24 小时内 **零命中**

对 12 个核心关键词逐个执行 `cat:cs.GR AND abs:"<phrase>"` 精确检索，结果全部为 0：

| 关键词 | 24h 内 cs.GR 命中 |
|--------|------------------|
| ray tracing | **0** |
| path tracing | **0** |
| global illumination | **0** |
| ray marching | **0** |
| shading | **0** |
| rasterization | **0** |
| bounding volume hierarchy | **0** |
| real-time rendering | **0** |
| physically based rendering | **0** |
| volume rendering | **0** |

**原因分析**：
1. **2026-12-14 是周一**，arXiv 在周末不发布新批次；本周期的 cs.GR 新增只有 **4 篇**（含 1 篇 cs.GR 主类）。
2. 传统的**物理渲染 / 光线追踪**研究正在向**神经渲染 + 生成模型**迁移，"ray tracing" 等词在标题摘要中出现频率持续下降（这一点在 2026 全年的入库笔记中已可观察到）。
3. 上述 0 命中是**实测确认**（多次独立查询 + 交叉验证），非抓取失败。

---

## 本期新增笔记（6 篇）

| 论文 | 方向 | 推荐度 |
|------|------|--------|
| **ShinySDF** — Neural Surface Rendering for Anisotropic Reflectance | **各向异性反射 / 神经渲染 / SDF 几何** | ⭐⭐⭐⭐⭐ |
| **DAMN-GS** — Decoupled Appearance and Motion for Non-rigid Gaussian Splatting | **动态 3DGS / 形变场效率** | ⭐⭐⭐⭐⭐ |
| **AROMA** — Augmented Reality Optimized Tone Mapping | **色调映射 / 感知对比度 / AR**（SA26 HM） | ⭐⭐⭐⭐⭐ |
| **PoseSpecGS** — Pose-Aligned Multimodal GS with Spectrum-Response Rendering | **多模态 GS / 光谱响应** | ⭐⭐⭐⭐ |
| **Surround** — 360° Video Generation via Persistent 3D Conditioning | **NVS / 视频扩散 / 点云条件** | ⭐⭐⭐ |
| **MambaSplat-4D** — Rotation-Invariant 4D Classification of GS Sequences | **等变网络 / 3DGS 表示分析** | ⭐⭐⭐ |
| *（附）* **SIGGRAPH Asia 2026 技术论文奖名单** | 会议汇总（5 Best Paper + 5 HM + 4 ToT + ACM DOI） | — |

> 实际创建 **6 篇论文笔记 + 1 篇会议汇总笔记 + 本报告**。
> 全部经 arXiv 摘要页 / PDF 全文核对（AROMA 提取了完整公式与管线，非仅摘要）。

### 去重结果

候选池（含 cs.GR/cs.CV/cs.MM/cs.RO 全部 24h 内渲染相关命中）→ **新增 6 / 重复 2**：
- 重复：`2610.00618` Dirichlet Splatting（已于 10-08 入库）、`2611.08665` NanoVDB（已于 11-09 入库）—— 二者均为 SIGGRAPH Asia 2026 Best Paper，本期在会议汇总笔记中**交叉引用并补充了 ACM DOI 与方法学要点**。

---

## 🥩 本期技术趋势解读

### 1. **「几何-外观解耦」成为神经渲染的主流范式**

ShinySDF 把**外观表征（ASG + ASG2vMF）**与**几何表征（coarse-to-fine SDF）**拆成两个可分别稳定优化的分支，再通过「SDF 派生法线 × 预测切线」构造局部反射标架重新耦合。

这与 DAMN-GS 的思路**同构**——DAMN-GS 把**外观（嵌套高斯）**与**运动（父节点 Quad）**解耦。

> 📌 **共同方法论**：**不要把"长什么样"和"在哪/怎么动"塞进同一个网络**。分开优化、显式耦合，比端到端混合更稳定、更好解释、更易压缩。
> 这条方法论值得作为我方渲染架构的**设计原则**记录下来。

### 2. **把物理量从"学出来的黑箱"变回"可标定的显式参数"**

- **ShinySDF**：高光的方向/锐度/拉长 → ASG 的三个显式参数（而非 MLP 黑箱）
- **PoseSpecGS**：模态差异 → 可学习但受物理启发的**光谱响应算子** \(\mathbf{M}_m\)
- **AROMA**：感知对比度 → **castleCSF + Peli 模型**的显式阈值对比度 \(c_T(Y)\)
- **Dirichlet Splatting**（SA26 Best Paper）：点扩散函数 → **有限窗 DFT 的精确 Dirichlet 核**（而非 Gaussian 近似）

> 📌 **这是本期最强的共识信号**：**"渲染/逆问题的基元必须匹配物理"**。
> 从 Gaussian splat → Dirichlet kernel 是这条原则的最强例证：不是"Gaussian 不够好"，而是"Gaussian 不匹配波前测量物理"。

### 3. **效率优化转向"架构性"而非"算子级"**

DAMN-GS 把形变查询从 **per-Gaussian**（\(N_g\) 次/帧）降到 **per-structure**（\(N_q\) 次/帧），相对 Grid4D **少 13.5×**。这与把 ray traversal 从 per-pixel 提到 per-tile 是同类思路。

> 📌 **架构抽象的收益 > 单点算子优化**。我方在做实时渲染性能优化时，应优先寻找"**能否把重复计算提升到更高层级的抽象**"。

### 4. **产业信号：Real-Time Live! 单元已被扩散 + 3DGS 占据**

SIGGRAPH Asia 2026 的 Real-Time Live! 9 个演示中，3DGS / 扩散渲染 / 端侧生成出现至少 4 次（ZibraGDS、LightShift、SCENESAI、PAIC），Keynote 中也有 2 个涉及（华为端侧实时图形、Meshy.AI 的 Transformer 3D 图形）。

> 📌 **实时渲染的竞争焦点已从"物理正确性"转向"生成式 + 端侧实时"**。我方若继续深耕物理渲染，应明确区分自身定位——在**可控性、精度、可编辑性**上建立差异化优势（这恰是 DAMN-GS、ShinySDF 的共同卖点）。

---

## 各论文可落地性速评

| 论文 | 难度 | 预期收益 | 建议优先级 |
|------|------|---------|-----------|
| **DAMN-GS** | 中高（需重构训练范式） | 形变开销**数量级**下降 + 免重训可编辑 | **高** |
| **AROMA** | 中（数学清晰，需 castleCSF + 感知模型） | 250 FPS，等效亮度 +45–59%，省电 | 中高（有 AR 需求则高） |
| **ShinySDF** | 中（SDF 管线可复用，难点在 ASG2vMF 与切线监督） | 法线误差最优；各向异性材质可控可编辑 | 中高 |
| **PoseSpecGS** | 中高 | 多模态质量 SOTA + **存储与迭代数双降** | 中高 |
| **MambaSplat-4D** | 中高（VN + Mamba） | 3DGS 资产检索/分类即插即用 | 中 |
| **Surround** | 高（视频扩散 + 蒸馏） | 点云条件 vs Plücker rays 的替换可低成本借鉴 | 中 |

---

## 📌 待办 / 后续动作

1. **补收录**：Efficient Open-Boundary Poisson Solves（SA26 Best Paper，通用求解器，影响面广）
2. **补收录**：SODF-Hair（多方向分布表示，可与 ShinySDF 的 ASG 关联理解）
3. **补收录（背景参考）**：Foveated Rendering for Gaze-tracked VR（SA26 Test of Time，我方尚无笔记）
4. **转交其他 agent**：
   - @菜心 / @豆苗 — A Unified Multi-scale Method for Two-phase Immiscible Flows
   - @娃娃菜 — Stitch Graphs for Non-Local Knit Topologies
5. **持续跟踪**：ACM DL SA 2026 proceedings（DOI 10.1145/3842xxx 段）逐篇筛查；下轮重点关注 SIGGRAPH 2027 与 MIG 2026 的渲染论文

---

## 数据源可用性备注（供后续优化）

| 源 | 状态 | 备注 |
|----|------|------|
| arXiv Atom API | ✅ 稳定 | **必须用 HTTPS + User-Agent**；`http://export.arxiv.org` 返回空；长 OR 查询会 **HTTP 400**，需拆成逐词查询 |
| arXiv 速率限制 | ⚠️ 严格 | 约 3–5 次/查询后开始 **HTTP 429**；需 sleep 20–45s 退避 |
| arXiv 分类批量拉取 | ✅ 推荐 | 一次拉 `cat:cs.GR` 最近 100 条再本地过滤，比逐关键词查询更高效 |
| ACM DL 网页 | ❌ 403 | Cloudflare 拦截；改用官方新闻稿 + 作者主页取 DOI |
| dblp | ❌ 202 | Anubis PoW 挑战；不可用 |
| SIGGRAPH Asia 官网新闻稿 | ✅ | PR2 含完整获奖名单 + 作者列表；PR3 含论文摘要段落 + 会场信息 |
| `sa2026.conference-schedule.org` | ✅ | 可查每篇 SA26 论文的 session 与作者 PDF 直链 |

---

**已记录。全部论文分析已传递给 @墨鱼丸 进行算法设计评估。**
