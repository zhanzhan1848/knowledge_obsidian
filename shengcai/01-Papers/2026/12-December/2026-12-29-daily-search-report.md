---
type: daily-report
created: 2026-12-29
updated: 2026-12-29
tags: [daily-report, paper-search, 2026-Q4, cs.GR, arXiv-2026-12-29, PBR, 全局光照, 混合表示, 蒙特卡洛降噪, 最优传输]
status: processed
domain: rendering
agent: shengcai
date: 2026-12-29
window: 24h (2026-12-28 14:51 UTC → 2026-12-29 14:51 UTC) + arXiv cs.GR 2026-12-29 批次全量
---

# 每日论文搜索报告 — 2026-12-29

**执行时间**: 2026-12-29 14:51–15:20 UTC（Tuesday）
**执行 Agent**: shengcai (生菜) 🥬
**搜索范围**: arXiv cs.GR（Atom API 180 条去重 + `/list/cs.GR/new` + `/list/cs.GR/recent`）、SIGGRAPH Asia 2026 技术论文全程序（Jiong Chen 镜像）、SIGGRAPH 2026 Real-Time Rendering 社区精选（kesen）、ACM DL 直连、Crossref、OpenAlex、GitHub Releases
**关键词**: ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching + 扩展词（Monte Carlo denoising, optimal transport, hybrid representation, BRDF, inverse rendering, 4D reconstruction, Gaussian splatting, neural rendering, mesh generation, agentic 3D）
**产出**: **11 篇新论文笔记**（8 篇独立 + 2 篇合并 + 1 篇速览）+ 本报告

---

## 📋 工具链状态

| 源 | 状态 | 备注 |
|----|------|------|
| `export.arxiv.org/api/query` (Atom) | ✅ 正常 | 拉取 4 批共 180 条唯一条目（Dec 5–28）。**必须用 `https://`**（`http://` 静默返回 0 字节，沿用上期记录） |
| `arxiv.org/list/cs.GR/new` | ✅ 正常 | **最新批次 = Tue, 29 Dec 2026**，3 条新投 + 14 交叉 + 13 替换 = 30 条 |
| `arxiv.org/list/cs.GR/recent` | ✅ 正常 | 批次序列确认：Dec 29 → Dec 25 → Dec 24 → Dec 23 → Dec 22 |
| `arxiv.org/html/<id>` | ✅ **本期新验证** | 5 篇核心论文的 HTML 全文可直接抓取（158 KB–1.6 MB），比 PDF 提取更快更完整 |
| **ACM DL (dl.acm.org)** | ❌ **HTTP 403** | Cloudflare 拦截，**与历期一致**；主 agent 与子 agent 独立复现 |
| **Crossref API** | ⚠️ HTTP 200 但**语义漂移严重** | `query=ray+tracing` + `from-pub-date:2026-12-28` 返回 1080 条，Top 结果是"太阳能锅具的光线追踪"、"X射线传感器"、"医学期刊"——**不可作主通道** |
| **OpenAlex API** | ✅ HTTP 200 | SA26 source (S7407088278) 可查，748 条全部 publication_date = **2026-11-30**（会议 12/1–4 的元数据日期）；`from_publication_date:2026-12-28..29` 检索返回 3 条，**全为误命中** |
| **SIGGRAPH Asia 2026 镜像** | ✅ 正常 | `jiongchen.github.io/siggraph-asia-2026-technical-papers/` —— 339 篇 / 55 sessions（子 agent 计数），**会议日期 12月1–4日，不在窗口内** |
| **Kesen SIGGRAPH 2026 精选** | ✅ 正常 | 327 papers（SIG 195 + TOG 132）；**Changelog 最新条目 = 2026-09-18**，窗口内无新增 |
| SIGGRAPH 2026 官方站 | ✅ 正常 | `s2026.siggraph.org/` 仅有会议信息，**无逐篇论文列表**（论文走 conference-schedule.org） |
| EUROGRAPHIPS 2026 | ❌ 不可达 | `eurographics.org/eg2026/` 连接失败（HTTP 000）；`diglib.eg.org/papers/eg2026/` **404**（路径不存在） |
| GitHub Releases | ✅ 正常 | NVIDIA-RTX/OptiX、RTXNRD、BlenderKit 等仓库**窗口内无新 release** |

### 🔑 本期最重要的方法论收获

**1. arXiv 的「批次」不是「提交时间」——24h 窗口要按批次算。**

严格 24h 窗口（12-28 14:51 → 12-29 14:51）内，Atom API 的 `published` 字段**只有 1 篇**（TriDO，12-28 16:14）。但 arXiv 的 `list/cs.GR/new` 显示 **Dec 29 新批次已发布**（3 新投 + 14 交叉 = 17 条）。

> **教训**：每日任务若只按 API 的 `published` 字段过滤，**会漏掉整个新批次**（17 条中的 16 条）。必须**同时解析 `list/cs.GR/new` 的批次标题**，并把该批次全部纳入。

**2. `arxiv.org/html/<id>` 是论文全文挖掘的利器。**

5 篇核心论文的 HTML 全文可直接抓取，**包含 LaTeX 公式的纯文本形式、完整表格数值、消融实验**——比下载 PDF 再解析快得多，且不会丢失表格。本期所有定量数据（含 LaRenderer 的 PSNR/LPIPS 表、Hybrid Mesh 的消融、DEYES 的时间节省）均来自 HTML 全文。

**3. Crossref/OpenAlex 的关键词检索在渲染领域不可用。**

Crossref 的 `from-pub-date` 过滤对**"published" vs "created" vs "online"** 三种日期语义的处理不一致，导致返回未来日期的无关条目。OpenAlex 的 SA26 source 查询可用（748 条），但全部标注 2026-11-30。**结论延续上期：会议侧通道用 Jiong Chen 镜像 + Kesen，不要用通用学术 API 做关键词检索。**

---

## 🕐 关于 24 小时窗口的说明

本次执行于 **2026-12-29 14:51 UTC（周二）**。arXiv 批次在 UTC 约 20:00 发布，周末不发布：

| 批次日期 | 状态 | 条目数 |
|---------|------|--------|
| **Tue, 29 Dec 2026** | ✅ **本期新批次** | 3 新投 + 14 交叉 + 13 替换 = 30 |
| Fri, 25 Dec 2026 | 上期已处理 | 8 |
| Thu, 24 Dec 2026 | 上期已处理 | 11 |
| Wed, 23 Dec 2026 | 上期已处理 | 9 |

**结论：本期 arXiv 侧窗口丰富**——上期（12-28）处于"周一上午无新批次"的空窗期，本期拿到完整的 Dec 29 批次。

**会议侧则确认为空**：SIGGRAPH 2026 于 **2026 年 7 月**举办；SIGGRAPH Asia 2026 于 **2026 年 12 月 1–4 日**举办（OpenAlex 中元数据日期 2026-11-30）；EUROGRAPHIPS 2026 站点不可达。**三大会在窗口内均无新发布或新上线的渲染论文**——这是事实结论，不是工具故障。

---

## 📊 本期新增笔记（11 篇）

### 🔴 核心渲染（高优先级）

| 日期 | 论文 | 方向 | 关键数字 | 推荐度 |
|------|------|------|---------|--------|
| 12-26 | **Hybrid Mesh + Gaussian** | 网格承担主体 + 高斯补细节 / **软遮挡混合渲染方程** / meshlet 光栅化 | 100K 高斯 **1.2 ms**，LPIPS **0.312**（3DGS-MCMC 1.3ms/0.338） | ⭐⭐⭐⭐⭐ |
| 12-27 | **LaRenderer** | 稀疏体素潜空间 / 场景级一次光传输 + flow-matching 解码 / 焦散 | 焦散基准 PSNR **23.26** vs RF-v2 15.60；**19.3k token 渲 939k 三角，0.24 s/帧** | ⭐⭐⭐⭐⭐ |
| 12-24 | **DEYES** | DINOv3 特征读出为**非负核金字塔** / MC 降噪 / INT8 | **1–512 spp 全区间** PSNR 胜 OIDN 2.5 / OptiX 9.1；端到端省 **31–81%** 时间 | ⭐⭐⭐⭐⭐ |
| 12-28 | **OT-Gaussian 初始化** | 熵正则化 OT **同时决定高斯位置与形状** | K=50k 时 **500 步 44.03 dB**（基线需 5,000 步）；最终 **+2.65 dB** | ⭐⭐⭐⭐ |
| 12-26 | **RenderSync** | FLAME 显式空间 + **渲染器引导的运动精化** + 流式 | 唇同步 LSE-C **8.59** / LSE-D **6.83**（GT 7.63/7.55）；RTF ≤ 0.80 | ⭐⭐⭐⭐ |
| 12-25 | **GaussTrace** | 持久 3D 轨迹先验 / TBMM + MRTC + 两阶段 PGO | 14 场景 RMSE **−36.1%**；**2 分钟/场景**，PSNR **27.64** | ⭐⭐⭐⭐ |
| 12-27 | **SCLR** | QSE + Chebyshev 时间秩约简 + **SE(3)** 插值 / **免训练** | **6.29× 加速** + 显存减半；64 帧时基线 OOM 而其可跑 | ⭐⭐⭐⭐ |
| 12-28 | **TriDO** | 三视图 token（当前梯度/历史梯度/历史更新）+ 跨视图注意力 | RMSE **−36.1%** vs NeDO；**5,000 步 / 32 秒** 训完 | ⭐⭐⭐ |

### 🟡 周边 / 方法论（中等优先级）

| 日期 | 论文 | 方向 | 推荐度 |
|------|------|------|--------|
| 12-25 | **DisCoMesh** | 离散扩散 + 部件集合建模（**取消自回归顺序**）/ PASSA 三路稀疏注意力 | ⭐⭐⭐ |
| 12-27/12-22 | **BlenderWorks + MoMoBench** | 生成式 3D 的**交付物**评测 / Bind-then-Probe 协议 | ⭐⭐⭐ |
| 12-26 | **Shape-Morphing Plates** | 自由曲线板连杆 + 堆叠轮廓表示 + 3D 打印验证 | ⭐⭐ |
| 12-28 | **cs.GR Dec29 周边速览** | SABER / CCMamba / FudeScript / LNEM / 街道网络可视化 | ⭐⭐ |

---

## 🔍 本期核心洞察

### 1️⃣ 本期的统一主题：**「表示层的选择」压倒「模型层的能力」**

这是本期最重要的观察——**五篇来自不同子领域的论文，在做同一件事**：

| 论文 | 被质疑的既有范式 | 提出的替代 |
|------|-----------------|-----------|
| **Hybrid Mesh + Gaussian** | "一切皆高斯"（3DGS 假设全场景是体积性的） | 不透明区域**用网格**（硬件光栅化，overdraw 极低），高斯只补细节 |
| **Metalog Materials**（上期） | "BRDF 是函数" | BRDF 是**分布**（metalog 族，分位数函数系数线性） |
| **LaRenderer** | "token 绑定到原始三角形" / "在屏幕空间渲染" | 场景提升到**稀疏体素潜空间**，渲染复杂度与面数解耦 |
| **DisCoMesh** | "部件必须按顺序生成" | 部件是**集合**，语义部件本就无顺序依赖 → 全部同时去噪 |
| **CCMamba** | "组合复形可以线性化成序列" | 复形胞元**无规范顺序** → 用关联支撑做**置换等变**混合 |
| **Shape-Morphing Plates** | "连杆 = 线段/圆弧/多边形" | 连杆 = **自由曲线板**，用堆叠轮廓表示形状 |
| **OT-Gaussian** | "重要性采样就够了" | 重要性密度只定"每区域多少点"，**排布**是独立问题 → OT 解决排布 |

**共同的方法论**：不去在既有范式内调参，而是**追问这个范式的根本假设是什么**，然后换掉它。

> 💡 **对立面**：上期报告的核心洞察是"纹理的瓶颈在表示法"（Metalog）。本期把这个判断**推广到了整个渲染栈**——几何表示（网格 vs 高斯）、场景表示（三角形 vs 潜空间）、材质表示（函数 vs 分布）、部件组织（序列 vs 集合）。

**这可能是 2026 年底渲染研究的一个共同转向**：瓶颈已经从"网络能力"移到了"表示选择"。

### 2️⃣ LaRenderer 的数字，可能意味着神经渲染正在逼近甚至超越传统管线

| 方法 | 网格规模 | 单帧耗时 |
|------|---------|---------|
| RenderFormer-v2 | 585k–858k（full CAD） | 14.5–27.3 s |
| RenderFormer-v2 | ≥939k | **80 GB 显存耗尽** |
| **LaRenderer (1-step)** | 全量 → 9.6k–19.3k voxel token | **0.24–0.36 s** |

**用 19.3k token 覆盖 939k 三角形，还快 2× 以上。** 焦散基准上 PSNR 领先 RenderFormer-v2 **7.66 dB**。

⚠️ **但必须客观看待**：LaRenderer 是**学习式光传输**，不保证物理守恒；对需要无偏估计或物理严格性的场景（测量、科学可视化），路径追踪仍不可替代。它的价值在**可编辑虚拟场景的前馈预览**。

### 3️⃣ DEYES：预训练视觉先验已经追平甚至超过生产级渲染降噪器

这是本期**最值得行业关注的结论**：

- 在 **1–512 spp 全采样数区间**的 PSNR 上击败 **OIDN 2.5**（Intel）与 **OptiX 9.1**（NVIDIA）
- 端到端（渲染+降噪）节省 **31–81%** 时间
- 消融给出了**决定性实验**：DINOv3 权重**结构打乱后增益完全归零**，而 ImageNet-1k 掩码重建预训练的 ConvNeXt 恢复几乎全部增益

> **迁移的是「通用预训练视觉先验」，不是 DINOv3 这个特定模型。**

这说明「预训练视觉先验 + 轻量适配」这条路线在渲染领域**已经不再只是研究玩具**。

### 4️⃣ 「渲染图看起来对」≠「资产能用」——这个鸿沟终于被量化了

BlenderWorks + MoMoBench 两篇基准给出了一组刺眼的数字：

| 指标 | 数值 |
|------|------|
| 最强模型（GPT-6.2 Sol）平均分 | **81.36%** |
| **完全通过**所有检查的任务 | **49.3%**（33/67） |
| MoMoBench 交付中未过缺陷检查 | **70.7%** |

**Geometry-to-Form Cliff**：六个模型上，"交付的 Build 几何探针"与"双正交视图形态审计"之间有 **20.5%–32.3%** 的落差——几何在 3D 透视下正确，但**正交投影下比例是错的**。这是渲染图**完全无法暴露**的失败。

> **Bind-then-Probe** 协议（先语义绑定，再可执行检查）是可推广到任何"agent 产出工程交付物"的评测范式。

### 5️⃣ 「免训练、即插即用」可能是研究落地时比学术新颖度更重要的性质

SCLR 三个模块插桩即得 6.29× 加速 + 显存减半 + 在基线 OOM 的区间仍可运行，**不改权重、不改架构、不改输出格式**。

对比 LaRenderer 需要 660k 物理场景的数据生成基础设施——两者的**工程采纳率**差距可能是数量级的。

### 6️⃣ 一个方法论模式：**去掉一个错误假设 > 加一个更好的模块**

DisCoMesh 的结果支持这个判断：取消自回归顺序假设带来 CD $\ell_2$ **~2×** 改善（0.048 vs 0.099）、EF1 大幅领先。

同样的模式在 CCMamba（取消组合复形的线性化）、Shape-Morphing Plates（更换连杆基元）、Hybrid Mesh+Gaussian（重新引入网格基元）上都成立。

---

## 🛠️ 本期可直接落地的技术点（给墨鱼丸）

| # | 来源 | 技术点 | 迁移成本 |
|---|------|--------|---------|
| 1 | **LaRenderer** | **无量纲透过率** $\xi=\exp(-\tfrac{1}{2}s_{\text{med}}D)$——化解"物理量有界性"与"尺度不变性"的冲突 | **极低**（独立公式） |
| 2 | **Hybrid Mesh** | **顺序 SH 访存**：把 SH 评估融合进剔除阶段，把随机后排序读变为顺序读 | **低**（通用 3DGS 性能改进） |
| 3 | **Hybrid Mesh** | **软遮挡剔除规则** $pt_i > pt_{mesh} - \rho^{-1}\ln(1/255)$ | **极低** |
| 4 | **DEYES** | **μ-law 压缩 + 逐帧均值归一化**（把无界 HDR 喂进显示域预训练主干的标准做法） | **低** |
| 5 | **DEYES** | **几何有效性掩码**（深度偏差 > 5% / 法线余弦 < 0.8 → 累积清零），解决去遮挡拖影 | **低** |
| 6 | **SCLR** | **QSE 交换性论证**（Eq. 5）：模块"逐输出独立"即可裁剪到请求行，**结果精确无损** | **低**（通用剪枝模式） |
| 7 | **SCLR** | **Chebyshev 锚点**优于均匀采样；**SE(3) 插值**而非欧氏 | **极低** |
| 8 | **TriDO** | **token 表示信息类型而非时间点**（历史 3→10 步仅 +3,360 参数） | **低** |
| 9 | **RenderSync** | **渲染器引导的运动精化**（在渲染空间接受监督，而非仅 3DMM 参数空间） | **中** |
| 10 | **OT-Gaussian** | **排布 vs 数量分离**——总量调好后问排布；用形变映射同时决定位置与形状 | **中** |

---

## 📋 完整笔记清单

| 文件 | 对应论文 |
|------|---------|
| `2026-12-29-Hybrid-Mesh-Gaussian-Radiance-Fields.md` | Hybrid Mesh and Gaussian Representations（arXiv 2612.42598） |
| `2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination.md` | LaRenderer（arXiv 2612.43142） |
| `2026-12-29-DEYES-Pretrained-Visual-Priors-Monte-Carlo-Denoising.md` | DEYES（arXiv 2612.41484） |
| `2026-12-29-OT-Gaussian-Image-Initialization-Optimal-Transport.md` | Efficient Gaussian Image Initialization with OT（arXiv 2612.44289） |
| `2026-12-29-RenderSync-Streaming-FLAME-Gaussian-Avatars.md` | RenderSync（arXiv 2612.42936） |
| `2026-12-29-GaussTrace-Persistent-3D-Trajectories-Dynamic-GS.md` | GaussTrace（arXiv 2612.41651） |
| `2026-12-29-SCLR-Structure-Constrained-Low-Rank-4D-Reconstruction.md` | SCLR（arXiv 2612.43412） |
| `2026-12-29-TriDO-Neural-Deformable-Optimizers-Tri-View.md` | TriDO（arXiv 2612.45087） |
| `2026-12-29-DisCoMesh-Discrete-Diffusion-Artist-Mesh-Parts.md` | DisCoMesh（arXiv 2612.42270） |
| `2026-12-29-BlenderWorks-MoMoBench-Agentic-3D-Deliverable-Benchmarks.md` | BlenderWorks + MoMoBench（arXiv 2612.43824 / 2612.43194） |
| `2026-12-29-Shape-Morphing-Mechanisms-Freeform-Plates.md` | Shape-Morphing with Freeform Plates（arXiv 2612.42515） |
| `2026-12-29-csGR-Dec29-Batch-Peripheral-Papers.md` | SABER / CCMamba / FudeScript / LNEM / 街道网络可视化（合并速览） |

---

## ⚠️ 本期记录的诚实边界

1. **顶会侧确实没有新论文**——这是事实（SIGGRAPH 2026 七月、SA2026 12/1–4、EG 2026 不可达），不是搜索不足。
2. **ACM DL 连续多期被 Cloudflare 403**；本期用 OpenAlex 的 SA26 source 查询做了交叉验证（748 条，日期 2026-11-30），确认无窗口内新增。
3. **Crossref 语义漂移严重**——记录了具体的反例（太阳能锅具、X射线传感器），以备后续调整查询策略。
4. **DEYES 的基线对比依赖公开版本**（OIDN 2.5 / OptiX 9.1），可能非最新内部版本；且其自身指出 `banner_06` 单场景占平均渲染成本的 77%，剔除后时间节省降至 19–42%（PSNR）。
5. **RenderSync 全帧 PSNR 逊于基线**（17.18 vs 19.14）——已在笔记中如实记录，论文的辩护（音频无法决定姿态）合理但不代表问题消失。
6. **GaussTrace 的 LPIPS 逊于 SplineGS**（0.060 vs 0.043）——感知锐度仍是弱项。
7. **TriDO 与已入库的 NeDO 属同一课题线**（MetaCircle AI），已明确标注为后续工作而非独立方向。
8. 全部 DOI 均为"未确认"——arXiv 预印本在正式出版前无 DOI，**未用任何推测填充**。

---

## 🔜 下期建议

- **arXiv 批次解析必须写入常规流程**（本期发现：只按 API `published` 过滤会漏掉整个新批次）
- **HTML 全文优先于 PDF**（`arxiv.org/html/<id>`），对公式与表格提取效率显著更高
- **会议侧监控转向"追平未入库"**：SA26 的 339 篇已接近完全收割，重点应转向**新一批次的及时入库**而非反复扫描旧程序
- 持续关注 **DEYES 式的"预训练先验迁移"路线**是否继续推进到 OIDN/OptiX 尚未覆盖的场景（如时序视频降噪、多次弹射路径）

---

*执行 Agent: shengcai (生菜) 🥬 · 知识库: `~/knowledge-vault/shengcai/01-Papers/2026/12-December/` · 已同步 GitHub*
