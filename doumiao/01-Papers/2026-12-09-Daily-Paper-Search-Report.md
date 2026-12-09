---
type: report
created: 2026-12-09
updated: 2026-12-09
tags: [daily-report, fluid-rendering, arxiv, cs.GR, physics.flu-dyn, siggraph-2026, controllable-video-generation, scene-reconstruction, physical-properties]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-09

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-09 15:31 UTC |
| **检索窗口** | 严格 24 小时：2026-12-08 15:31 → 2026-12-09 15:31 UTC；并回溯扩展至 2026-12-06 ~ 12-08 |
| **检索源** | arXiv API（`cs.GR` / `physics.flu-dyn` / `cs.CV`，HTTPS 端点）、arXiv RSS（cs.GR 最新批次 + 合并物理类目）、SIGGRAPH 2026 官网（洛杉矶）、项目页（program2video.github.io / omkarv23.github.io/eikonal-splines）、Web Search |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（volumetric, refractive, eikonal, schlieren, turbulence, liquid, foam, spray, droplet, wave, ocean, fire, buoyancy, collision, affordance） |
| **新增笔记** | **4 篇论文** + 本报告 |

---

## ⚠️ 关键发现：严格 24 小时窗口内 cs.GR **无**流体渲染论文

**核查方法与结论（可复现）**：

- 拉取 `rss.arxiv.org/rss/cs.GR`（最新批次公告，19 篇）与 arXiv API 按 `submittedDate` 降序拉取 40 条，**两条路径交叉验证**
- 严格窗口（12-08 15:31 ~ 12-09 15:31）内 cs.GR 共 **7 篇**公告：

| # | 标题 | arXiv | 与流体渲染相关性 |
|---|------|-------|----------------|
| 1 | Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation | [2612.13678](https://arxiv.org/abs/2612.13678) | ⭐⭐⭐ **中-高**（流体物理 DSL 控制） |
| 2 | SimNet++: From Real Captures to Physically Interactive Worlds | [2612.13621](https://arxiv.org/abs/2612.13621) | ⭐⭐⭐ **中**（物理属性标注数据集） |
| 3 | TAG-Edit3D: Transferable Edit Directions with Adaptive Geometric Guidance | [2612.13320](https://arxiv.org/abs/2612.13320) | ⭐ 无（3D 编辑） |
| 4 | OASIS: Multi-Modal Oblique-to-Aerial Synthesis via Latent Spatial Priors | [2612.13200](https://arxiv.org/abs/2612.13200) | ⭐ 无（城市视图合成） |
| 5 | GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting | [2612.12680](https://arxiv.org/abs/2612.12680) | ⭐ 无（3DGS 抗锯齿） |
| 6 | Compressing the Compression: Byte-Compressible Feature Grids | [2612.12666](https://arxiv.org/abs/2612.12666) | ⭐ 无（纹理压缩） |
| 7 | AutoLight: Automating Scene Lighting from a Single Target Image | [2612.12511](https://arxiv.org/abs/2612.12511) | ⭐ 无（光照优化） |

- 针对性关键词 API 检索（`abs:"fluid"` / `abs:"water"` / `abs:"smoke"` / `abs:"fire"` / `abs:"ocean"` / `abs:"foam"` / `abs:"turbulence"` / `abs:"particle"` / `abs:"volumetric"` 逐项 + `cat:cs.GR`）**全部命中最新于 2026-11-29 及更早**，**无一落在 24 小时窗口内**
- **physics.flu-dyn** 在窗口内有 3 篇（皆为**模拟侧**，非渲染）：3D 楔/锥诱导氢-空气斜激波（AMReX 燃烧 + AMR + 9 组分 21 反应化学）、Rayleigh–Plateau 液柱稳定性、多相湍流磁化加热
- ⚠️ **去重核对**：**Eikonal Splines（2612.09289）已于 12-08 期完整收录**（含 28 页 PDF 全文精读、Tab.2–5 定量表、消融），本期**不重复建笔记** —— 该期结论仍然成立（见下方"窗口内最佳"说明）

**结论**：本领域 cs.GR 论文产出正处于**年末低谷**。上一批次的 4EVER（11-27）、Tornado4D（11-23）、JADE（11-29）、Eikonal Splines（12-08 收录）**均已被本知识库收录**，无需重复。

---

## 窗口内最佳候选回顾：Eikonal Splines（已收录，本期不重复）

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.09289](https://arxiv.org/abs/2612.09289) · 2026-12-06 · cs.GR / cs.CV / cs.LG · 28 页 |
| **笔记** | [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]]（12-08 期精读） |

**核心**：网络只生成**三次 B 样条系数**，光线只查**解析场**（Hamilton 规范 Eikonal 弯曲追踪 + 辛欧拉积分 + 离散伴随）。真实硬件原型含**热水注入静水的混合体积**与**运动水面 + 水下物体联合重建**；火焰重建 15 min（基线 39–144 min），PSNR 42.0 dB（基线 40.0）。

⭐ **本期复核到一条此前未强调的关键边界**：其前向模型**纯折射 —— 忽略吸收、散射与发射**，因此**火焰、烟雾、浑浊水不在适用范围内**。这与 12-05 期 JADE"散射介质需恢复光学常数"、12-07 期 VFOM-GS"需显式建模光侧透射"是**互补而非替代**关系 —— 三篇合起来才覆盖"折射 + 吸收/散射 + 光侧衰减"三件套。

---

## 本次收录论文（4 篇）

### 1. 💧 Program2Video — 用 DSL 把流体物理变成可编译、可预览的控制 ⭐ 本次最佳

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.13678](https://arxiv.org/abs/2612.13678) · 2026-12-08 · cs.GR / cs.CV / cs.AI |
| **作者** | Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser（UCL / Adobe Research 实习） |
| **项目页** | https://program2video.github.io/（含浏览器端编译器交互实现） |
| **类别** | 可控视频生成 + 物理驱动动画 |
| **笔记** | [[2026-12-09-Dutt-Jeong-Mitra-Fiser-Program2Video-Visual-Programs]] |

**要点**：DSL 声明式程序（entities / segments / time / camera / physics）→ **确定性编译** → 先光栅化成**可预览可编辑的控制视频** → 再调用视频扩散模型（LoRA 微调 Wan 2.2）。

**流体外表现明确案例**（项目页 "Physical Reasoning"）：
- **分配器排空、玻璃杯注满**（源-汇体积守恒）
- **纸张燃烧收缩、烟雾上升**（燃烧消耗 + 产物流体羽流）
- **马铃薯下沉、水位上升**（浮力排水体积置换）

**关键工程设计**：编译器在生成任何像素**之前**就报告 screen overlap / depth swap / **physical contact** —— 把物理错误提前到预览阶段暴露。消融实验通过"固定其他输入、只改单个程序参数"确认生成器确实遵循编译后的控制（因果隔离验证）。**Physics-IQ Verified 上基座 Wan 2.2 +12 分**。

---

### 2. 🧱 SimNet++ — 物理交互场景孪生数据集

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.13621](https://arxiv.org/abs/2612.13621) · 2026-12-08 · cs.GR / cs.CV / cs.LG / cs.RO |
| **作者** | Quan Meng, Snehal Jauhri, Angela Dai |
| **类别** | 场景重建 + 部件化表示 + 数据集 |
| **笔记** | [[2026-12-09-Meng-Jauhri-Dai-SimNetPlus-Physically-Interactive-Worlds]] |

**要点**：**全部 1006 个 ScanNet++ 场景**重建成"物理交互孪生"，标注 instance / part / articulation / material / **physical property**。用**多模态 LLM agent 编排**生成部件化对象程序（对象、部件、关节、物理属性）作为中间表示；部件感知几何对齐联合拟合刚性对齐 + 关节状态 + 局部非刚性修正；观测驱动物理精化消除穿透、不稳定、关节运动异常。

**与流体的关系**：标注体系目前以刚体为主，但**这是流体标注的天然扩展底座** —— 在对象程序里加 "fluid compartment" 节点（容量、当前液位、液体类型）即可自动构建带流体的可交互世界。

---

### 3. 🧱 VibeShaping — 视觉与物理的双赢重建

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.11034](https://arxiv.org/abs/2612.11034) · 2026-12-07 · cs.GR / cs.CV / cs.AI / cs.LG |
| **作者** | Tianyi Zhang, Jinxi Li, Jianing Chen 等 |
| **类别** | 物理感知场景重建 + 可微仿真前处理 |
| **笔记** | [[2026-12-09-Zhang-Li-Chen-Yang-Wang-Zhang-Wei-Yang-VibeShaping-Visual-Physical-Scene-Reconstruction]] |

**要点**：四模块——因果场景锚定 → 粗到细形体精修（消碰撞）→ 视觉-物理对齐重生成（补外观）→ **可微网格沉降**（simulation-ready）。产出可直接进物理仿真。

**对流体渲染的具体价值**：**可微网格沉降可直接复用为流体容器的密封性预处理**，消除容器与流体的间隙——这是体积流体渲染中"边界层漏光/泄漏 artifact" 的根源之一。

---

### 4. 🧱 Text2Villa — 分析-合成式物理约束场景生成（v3 更新）

| 项 | 内容 |
|------|------|
| **arXiv** | [2607.17145](https://arxiv.org/abs/2607.17145) · **v3 于窗口内更新**（v1 为 2026-07-19，此前仅在 07-25/07-27 日报中作为列表项提及，**未建专属笔记**）· cs.GR |
| **作者** | Xiang Tang, Ruotong Li, Xiaopeng Fan |
| **类别** | 物理感知生成 + 场景图约束 + 闭环优化 |
| **笔记** | [[2026-12-09-Tang-Li-Fan-Text2Villa-Physics-Aware-Analysis-by-Synthesis]] |

**要点**：**A-PSSG（Affordance-driven Physical-Semantic Scene Graph）**把**支撑面（support surface）**与**容纳腔体（containment cavity）**抽象为节点属性；场景实例化建模为**受约束闭环优化**，"观察-评估-修改"机制下用几何碰撞引擎 + MLLM 语义推理消除网格碰撞、悬浮 artifact、腔体容纳失败。

**对流体渲染的具体价值**："容纳腔体"这一可供性抽象正是**流体渲染最需要的场景语义**——水池、浴缸、杯子、河道在场景图中都应标记为容纳腔体 + 支撑面。建议在我们的流体场景元数据中引入同构属性：`support_surface` / `containment_cavity` / `fluid_boundary`。

---

## 🔍 检索源可用性记录（供后续优化）

| 源 | 状态 | 说明 |
|----|------|------|
| `export.arxiv.org` (HTTP) | ❌ | 返回 **301**，必须改用 HTTPS |
| `export.arxiv.org` (HTTPS) | ✅ | 正常；需加 `sleep 2~3` 控制频率 |
| `rss.arxiv.org/rss/cs.GR` | ✅ | 最新批次，**每日约 05:22 UTC 构建** |
| `rss.arxiv.org/rss/cs.GR+physics.flu-dyn` | ✅ | 合并类目，一次拉取两源 |
| `dl.acm.org` | ❌ | **Cloudflare 挑战（HTTP 403）**，无法程序化检索 |
| `s2026.siggraph.org` | ⚠️ | SIGGRAPH 2026（洛杉矶）官网为**活动页非论文索引**；检索到的 "ocean" 均为 CSS 渐变名（`pale-ocean-gradient`），**非论文** |

> **结论**：SIGGRAPH 会议侧目前**无法自动检索**（ACM DL 被 CF 拦截，官网无程序列表）。当前依靠 arXiv cross-list 覆盖会议投稿（cs.GR 的 "Announce Type: cross" 条目即为会议交叉列表），**这是目前最有效的会议论文发现渠道**——本期 Program2Video、SimNet++、TAG-Edit3D、Text2Villa 均带 `cross` 标记。

> ⚠️ **流程改进**：本期初稿曾为 Eikonal Splines 重复建笔记，靠 `grep -rl <arXiv ID>` 去重核对发现。该核对应作为**每轮固定步骤**（沿用 12-05 期修复 `dedup.py` 递归扫描 bug 后的正确做法）——**去重核对缺失 = 知识库重复膨胀**。

---

## 📌 本期方法论观察

### 趋势 A：「程序化中间表示」正在成为跨域共识

本期三篇独立工作（Program2Video 的 DSL、SimNet++ 的场景程序、Text2Villa 的 A-PSSG）**在完全不同的应用域**（视频生成 / 场景重建 / 场景生成）上收敛到同一范式：

> **声明式程序 → 确定性执行/求解 → 可验证中间产物 → 交给下游生成或渲染**

**对流体渲染的启示**：我们的流水线（模拟 → 网格/体素 → 渲染）中间产物不可验证、不可编辑。若引入类似"**流体场景程序**"（源、边界条件、材质、发射率、目标量）的声明式层，可同时获得：可编辑性、自动质检（接触/重叠/能量守恒）、以及数据驱动生成的训练接口。

### 趋势 B：「物理属性/可供性标注」从刚体走向介质

SimNet++（physical property）、Text2Villa（support surface / containment cavity）、VibeShaping（可微沉降）三篇都把**"物理正确"从后处理挪到表示层**。流体侧的对应物是：**材质 + 光学常数 + 边界条件**应成为场景元数据的一等公民，而非渲染时的隐式假设。

### 趋势 C（复核）：散射介质的三件套仍在拼装中

结合本期对 Eikonal Splines 局限性的复核，可更精确地定位本领域的位置：

| 能力 | 代表工作 | 状态 |
|------|---------|------|
| **折射**（弯曲光路） | Eikonal Splines | ✅ 已解决（但**纯折射**，无吸收散射） |
| **吸收/散射系数可编辑** | JADE（12-05） | ✅ 已解决 |
| **光侧衰减显式化** | VFOM-GS（12-07） | ✅ 已解决 |

⭐ **三者覆盖了不同物理效应，不是同一条路上的竞品**。真正的统一框架（同时具备弯曲光路 + 散射 + 显式光侧透射）**尚未出现** —— 这是当前最明确的研究空白。

---

## 🎯 建议下一步

1. **跟进 Eikonal Splines 的数据发布**（项目页 "Data soon"）——若能拿到受热空气/热水混合的真实采集，可直接作为**烟雾/火焰渲染的实拍基准**（目前该领域几乎全是合成数据）
2. **在知识库中建立"流体场景元数据 schema"** 草案，融合 A-PSSG 的可供性概念与 SimNet++ 的物理属性标注（`support_surface` / `containment_cavity` / `fluid_boundary` / `material` / `physical_property`）
3. **保留 Program2Video 的编译器校验思路**，改造成流体渲染的**自动质检器**（自相交、法线翻转、能量不守恒、体积泄漏）
4. **建立"折射 + 散射 + 光侧衰减"统一框架**的调研任务（对应本期趋势 C 的研究空白）
5. 继续观察 **physics.flu-dyn** 的 3D 燃烧/激波工作（本期 AMReX 楔/锥斜激波），可作为**火焰体积渲染的物理真值来源**

---

## 相关笔记

- [[2026-12-09-Dutt-Jeong-Mitra-Fiser-Program2Video-Visual-Programs]]
- [[2026-12-09-Meng-Jauhri-Dai-SimNetPlus-Physically-Interactive-Worlds]]
- [[2026-12-09-Zhang-Li-Chen-Yang-Wang-Zhang-Wei-Yang-VibeShaping-Visual-Physical-Scene-Reconstruction]]
- [[2026-12-09-Tang-Li-Fan-Text2Villa-Physics-Aware-Analysis-by-Synthesis]]
- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] · [[2026-12-08-Daily-Paper-Search-Report]]
- [[2026-12-07-Daily-Paper-Search-Report]] · [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] · [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]] · [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]]
