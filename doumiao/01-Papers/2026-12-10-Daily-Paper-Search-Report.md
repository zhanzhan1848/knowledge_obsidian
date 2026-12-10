---
type: report
created: 2026-12-10
updated: 2026-12-10
tags: [daily-report, fluid-rendering, volume-rendering, gaussian-splatting, inverse-simulation, arxiv, cs.GR, physics.flu-dyn, schlieren, FSI, droplet-atomization, turbulence]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-10

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-10 14:21 UTC |
| **检索窗口** | 严格 24 小时：2026-12-09 14:21 → 2026-12-10 14:21 UTC |
| **检索源** | arXiv API（`cs.GR` / `physics.flu-dyn` / `cs.CV` / `cs.MM`，HTTPS 端点）、arXiv RSS（`rss.arxiv.org/rss/cs.GR` 最新批次 21 条）、13 组针对性关键词 API 检索、项目页（yoharol.github.io / kevinxu02 等） |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（fluid / water / smoke / fire / ocean / foam / turbulence / particle / volumetric / liquid / wave / spray / droplet） |
| **新增笔记** | **2 篇专属笔记** + 本报告 |

---

## 检索方法与可复现性

### 本轮执行的检索路径（5 条，独立交叉验证）

1. **arXiv API 按 `submittedDate` 降序**：`cat:cs.GR`，`max_results=60` → 本地 XML 解析出 **60 条**、其中 **61 条含 cs.GR 标签**
2. **arXiv RSS**：`rss.arxiv.org/rss/cs.GR` → 最新批次 **21 条**（含 `new` / `cross` / `replace` / `replace-cross` 四种 announce type）
3. **13 组关键词定向检索**：`cat:cs.GR AND abs:"<keyword>"` 逐项查询
4. **跨类目扫描**：`physics.flu-dyn` / `cs.CV` / `cs.MM` 各取最新 12 条
5. **arXiv API 按 id_list 批量精取**：9 篇候选的完整摘要

### ⚠️ 关键发现：严格 24h 窗口内 **cs.GR 无"标题/摘要直击流体"的论文**，但有 **2 篇高价值邻近论文**

**窗口内 cs.GR 全部 21 条公告分类**：

| 类别 | 数量 | 论文 |
|------|------|------|
| **体积可视化 / 体积渲染** | **1** | ⭐ **VolGauss**（2612.15337） |
| **可变形物逆仿真 / 高斯蒙皮** | **1** | ⭐ **Evolving Gaussian Subspace**（2612.14247） |
| 4DGS / 头像风格化 | 1 | Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization（2612.14733） |
| 全局光照 / 辐射度 | 1 | A N log² N Radiosity Method for GI with Provably Convergent Negative-Light Occlusion（2612.14693） |
| 几何 / 重网格 | 2 | Envelopes of Nonlinear Geometry、LCQRemesh |
| 建筑 / 场景生成 | 4 | FloorOpt、Agentic Design of Architectural Brick Models、AHa-3D、AgentReconArena |
| 机器人 / 软体接触 | 2 | Contact Mechanics of Highly Deformable and Dynamic Robots（2612.15202）、Designing a Rigid-Panel Robot Mouth |
| 其他（动画/表示/优化） | 9 | Simplicits 类、PCMF、GC 优化等 |

**13 组关键词检索的"最新命中"（全部早于窗口）**：

| 关键词 | 最新命中 | 日期 | 状态 |
|--------|---------|------|------|
| `fluid` | Learning Control-Oriented World Models for Fluid-Solid Interaction（2611.39513） | 2026-11-29 | 已过时 |
| `water` | Eikonal Splines（2612.09289） | 2026-12-06 | ✅ **12-08 已收录** |
| `smoke` | 4EVER（2611.37956） | 2026-11-27 | ✅ 已收录 |
| `fire` | 4EVER | 2026-11-27 | ✅ 已收录 |
| `ocean` | Optimal-Transport Cartogram（**假阳性**，非海洋） | 2026-09-12 | 噪声 |
| `foam` | JADE（2611.39801） | 2026-11-29 | ✅ 已收录 |
| `turbulence` | Volumetric Simulation of Heat-induced Optical Turbulence（2603.02048） | 2026-03-02 | 远期 |
| `particle` | Structure from Collision via Hypothesis-Space Reasoning（2611.07900） | 2026-11-05 | 非流体粒子 |
| `volumetric` | Human Motion Tracking…Extimal Contours（2612.07108） | 2026-12-04 | 非流体 |
| `liquid` | SplashSplat（2609.20818） | 2026-09-17 | ✅ 已收录 |
| `wave` | Rational Harmonic Textures（2611.40905） | 2026-11-30 | 非流体 |
| `spray` | *A Survey of Ocean Simulation and Rendering*（1119.6494） | **2011** | ⚠️ 老综述，仍值得回看 |
| `droplet` | Droplet Simulations in CG: Theories, Methods and Applications（2411.15880） | 2024-11-24 | 领域经典综述 |

⭐ **结论**：本领域 cs.GR 论文产出仍处于**年末低谷**（连续多日无直击流体的新论文），但本轮在**邻近方向**挖到两篇可迁移性极强的论文。

---

## 本次收录论文（2 篇）

### 1. 🟦 VolGauss — 标量场 → 紧凑高斯代理，前馈、交互级 ⭐ 本期最佳

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.15337](https://arxiv.org/abs/2612.15337) · 2026-12-09 17:23 UTC · **cs.GR (primary)** |
| **作者** | Yuxuan Wang, Qibiao Li, Youcheng Cai, Ligang Liu（中国科学技术大学） |
| **类别** | 体积渲染 + 高斯泼溅 + 交互式可视化 |
| **笔记** | [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] |

**要点**：把**标量体数据 + 传输函数（TF）** 前馈转换成**固定数量（8192）的 3D 高斯**，**免去逐体数据优化、免参考图像**。

- **SAQA**：512 个空间块 × 16 个 TF 条件化 query → 块约束的粗高斯中心（**槽位数与体素分辨率解耦**）
- **FGRR**：① 回读原始场（`4³` 模板）补薄结构；② 两轮跨块图消息传递协调放置
- **显式 TF 组装**：8 个支撑采样 → 不透明度加权颜色 + 平均消光描述子，**无额外学习解码器**

**关键数字**：

| 项 | 值 |
|---|---|
| 科学体 PSNR / SSIM / LPIPS | 33.51 dB / 0.9337 / 0.1422 |
| 医学 CT PSNR / SSIM / LPIPS | 34.61 dB / 0.9354 / 0.2206 |
| 生成 / 渲染 / 端到端 | 50.65 ms / 1.24 ms / **51.92 ms ≈ 19 FPS**（A100, 512²） |
| 拟合基线准备成本对比 | Densified 3DGS **34.12 s**；iVR-GS **14.61 min** |
| 消融（matched warm-start） | 41.23 → 40.87（去局部回读）/ 40.60（去邻域交互）/ **40.26 dB（两者皆去）** |
| TF 连续插值（同一 checkpoint） | PSNR **40.24–43.88 dB** |
| 活跃高斯（opacity>0.01） | 8k 约 5,681；32k 约 20,694 |

> ⚠️ **诚实读法**：PSNR **低于**拟合基线（33.51 vs 40.34），这是**质量 ↔ 准备成本**的显式权衡。作者自述"更适合作为紧凑的前馈可视化流水线，而非高容量重建的替代品"。

⭐ **对流体渲染的三条落地启示**：
1. **TF = 流体可视化的天然交互轴**（密度/温度/浓度/涡量），且"TF 编辑 → 几何+外观一并重生成"路径可直接复用
2. **固定槽位 + 块锚定**比逐体素预测更适合流体——**8k 高斯代理 512³ 体数据**，对实时烟雾预览价值极大
3. **显式 TF 组装（无学习解码器）**尤其适合流体：**烟雾/火焰的吸收散射系数本就是可调物理量**，做成显式映射而非黑盒输出 → **物理可解释、可艺术调控**
4. ⭐ **明确空白**：**时序流体的紧凑高斯代理**。作者把 "temporal data" 明列为未来工作，而流体渲染天然是 4D 的

---

### 2. 🟧 Evolving Gaussian Subspace — 让降阶子空间随物理交互演化 ⭐ 方法论价值最高

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.14247](https://arxiv.org/abs/2612.14247) · 2026-12-09 03:27 UTC · cs.CV (primary) / **cs.GR** / cs.RO · 22 页 |
| **作者** | Yuhan Wu*, Ruihan Gao*, Yiyi Cai, Minchen Li, Nobuyuki Umetani*（东京大学 / 东京科学大学 / CMU / Genesis AI） |
| **代码** | https://github.com/yoharol/EvolvingGaussianSubspace · [项目页](https://yoharol.github.io/EvolvingGaussianSubspace/) |
| **类别** | 逆向仿真 + 降阶模型 + 高斯基元 + 材料辨识 |
| **笔记** | [[2026-12-10-Wu-Gao-Cai-Li-Umetani-Evolving-Gaussian-Subspace]] |

**要点**：先**用物理约束把高斯核几何 + 局部仿射变换联合优化**，让降阶变形空间**适配当前戳压交互**；再**冻结核几何**，用降阶灵敏度辨识**跨交互共享**的材料场。

**关键数字**：

| 项 | 值 |
|---|---|
| 材料辨识加速 | 比全阶 FEM **快 ~30×**；降阶优化 ~1 min vs FEM+refine ~30 min |
| 跨采集预测（本文） | **3.60 px** 跟踪 / **9.72%** 反力；FEM 重放后 **3.52 px / 8.63%**，Δx=**1.02 mm** |
| 独立拟合 FEM 对照 | 3.94 px / 13.52% |
| 表示精度（vs FEM） | 位移 RMS **3.50 mm**、变形梯度 RMS **0.169**，**降阶空间中最优** |
| 梯度方向一致性 | 首个材料更新与精修 FEM 负梯度**余弦相似度 0.946** |

⭐ **两条对流体渲染极重要的方法论结论**：

1. ⭐ **「固定空间的低误差可能是补偿出来的」**——在 PokeFlex 上 **Fixed Gaussian 原生反力误差最低（9.99% vs 本文 13.63%）**，但**同一材料 FEM 重放时飙至 51.57%**（本文仅 20.43%）。
   > **这直接适用于流体渲染的逆问题**：若用简化代理（粗网格、少高斯、低分辨率模拟）反推密度/速度/吸收系数，参数可能在当前代理下拟合得很好，但**换一种求解器就不复现**。这是"参数必须可跨实现迁移"的又一条证据（与 12-05 JADE、12-07 VFOM-GS 同属一类诉求）。
2. ⭐ **Vid2Sim 的警示**——"学习型 skinning 权重"与"独立参数化的 Neural Jacobian"不独立，导致物理梯度 ≠ skinning 映射的空间导数：偏差 **23.85%**，弹性能只算出 **0.334 J** 而真值 **7.367 J**（**22.0×**）。
   > 对流体渲染的类比：**任何"代理表示"与"物理量"若不是同一个场的两种导出，就会出现"看起来合理但物理错误"的结果**——这是流体代理渲染（particle splats / VDB / neural volume）最常见的失败模式。

**技术细节值得抄的部分**：对数协方差 `Σ=exp(H)` 保正定且光滑、单位分解蒙皮权重、**闭式解析变形梯度**（免网格、免有限差分）、Gauss–Newton 二次模型（替代收敛慢的 L-BFGS）。

---

## 🔬 跨类目情报：physics.flu-dyn（模拟侧，5 篇相关）

> 严格说这些是**物理/实验研究**，非渲染论文。但按 SOUL.md 的职责（"流体渲染专家"，需掌握上游物理真值），本期对其做了**筛选式记录**。

| arXiv | 标题 | 与流体渲染的关系 | 收录 |
|------|------|----------------|------|
| [2612.15431](https://arxiv.org/abs/2612.15431) | **Immersa.jl**：可自动微分的 2D/3D 流固耦合求解器 | ⭐ **高** — IBPM 浸入边界 + 强耦合 FSI，**固定笛卡尔网格 + 拉格朗日点**表示浸入体；**前向自动微分**支持灵敏度分析 | 仅列条目 |
| [2612.14058](https://arxiv.org/abs/2612.14058) | **3D 胶囊动力学的半隐式方法** | ⭐ **中高** — Skalak 本构 + 精确 Gâteaux 导数线性化；`E_d/E_s=1000` 刚性问题下 **7×–30× 加速**，保持长期精度；扩展了 POU 空间离散 | 仅列条目 |
| [2612.14703](https://arxiv.org/abs/2612.14703) | **标定纹影层析的声压/激波全场定量重建** | ⭐ **高**（方法论） — Schardin 标定 + 逆 Radon 变换 → 折射率场 → 密度/压力；**非侵入式全场声压测量** | 仅列条目 |
| [2612.14791](https://arxiv.org/abs/2612.14791) | 射流横向气流中的 **RT 波长作为液滴尺度** | ⭐ **中** — `λ/D ∝ We_eff^{-1/2}`（**RT 而非 KH 不稳定性**）；SMD 从 140 μm → 25 μm（5×），但 **SMD/λ 恒为 0.14–0.16**；分布可用复合 Gamma 描述 | 仅列条目 |
| [2612.14938](https://arxiv.org/abs/2612.14938) | 超声速横向气流中的**双射流**相互作用 | ⭐ **中** — 三种间距区间（近/中/远）；中等间距区（7<s_x/D≤10）因**直接 RTI** 引发灾难性破碎，液滴分布偏离 Gamma | 仅列条目 |
| [2612.14566](https://arxiv.org/abs/2612.14566) | 湍流中拉格朗日能量涨落的**持续性、间歇性与不可逆性** | ⭐ **中** — `Re_λ≈220` 的 DNS，10⁶ 示踪粒子；"飞行/坠毁"事件；**高斯代理 + 应变率局地时钟**复现大部分持续性统计（无拟合参数） | 仅列条目 |
| [2612.15318](https://arxiv.org/abs/2612.15318) | **胡须弯曲信号如何编码涡旋** | ⭐ **低-中** — 涡旋转动/核半径/环量/通过侧 → 升阻力特征 → 判别涡旋事件；>90% 存在性精度、~10 mm 横向定位 | 仅列条目 |

### ⭐ 值得单独标记的两条

**A. 液滴尺度规律（2612.14791）—— 对流体渲染参数化的直接价值**
> ⭐ **"液滴尺寸由注入处的 RT 波长决定，跨越所有破碎机制"**—— 而同轴雾化器则由 KH 不稳定性主导。且 **SMD/λ 在所有工况下恒为 0.14–0.16**，整个液滴尺寸分布按 `λ` 缩放后**塌缩为单一曲线**（峰在 `d/λ ≈ 0.12`），可用**固定参数的复合 Gamma 分布**描述。
> **对渲染的意义**：流体渲染中"喷雾/飞溅/破碎"效果的粒子尺寸分布，其**决定性参数是流体动力学尺度（波长），而非渲染随机种子**。这为"程序化喷雾效果"的**物理正确参数化**提供了直接依据——不需要逐个案例调参，只需匹配 λ。

**B. 标定纹影层析（2612.14703）—— 非侵入式全场面量测量的范式**
> 用弱透镜按 Schardin 标定把纹影图像素强度 ↔ 光线偏折，再对声波图像序列做**逆 Radon 变换**重建折射率场（轴对称假设），经 **Gladstone-Dale 关系** + **Tait 状态方程**得到密度与压力。重建声压与水听器测量及 Rayleigh 积分预测吻合；还能校正**有限曝光时间**的影响，并在已知波形先验时恢复瞬时估计。方法已扩展到超声空化泡塌陷发射的**激波场**。
> ⭐ **对流体渲染的意义**：这是"**从真实实验获得体积流场真值**"的一条可复制路径——目前该领域几乎全是合成数据（12-08 期已指出此缺口）。标定纹影 + 层析 = **无需侵入式探头**的全场定量测量，可作为烟雾/火焰/激波渲染的**实拍基准**来源。

---

## 🔍 检索源可用性记录（沿用上期，持续验证）

| 源 | 状态 | 说明 |
|----|------|------|
| `export.arxiv.org` (HTTPS) | ✅ | 正常；需 `sleep 3` 控制频率（13 组关键词串行检索耗时约 45 s） |
| `export.arxiv.org` (HTTP) | ❌ | 301 重定向，**必须用 HTTPS**（沿用上期结论） |
| `rss.arxiv.org/rss/cs.GR` | ✅ | 最新批次 21 条，含 `announce_type` 字段（new/cross/replace/replace-cross）—— **`cross` 标记 = 会议交叉列表**，是目前发现会议论文最有效的渠道 |
| `dl.acm.org` | ❌ | Cloudflare 挑战（403），仍无法程序化检索 |
| `s2026.siggraph.org` | ⚠️ | 仍为活动页非论文索引；SIGGRAPH 2026 论文侧**继续依赖 arXiv cross-list 覆盖** |

---

## 📌 本期方法论观察

### 趋势 A：「代理表示的可迁移性」成为评测的新维度 ⭐⭐

本期最强的方法论信号来自 Evolving Gaussian Subspace 的一个反直觉结果：

> **固定降阶空间里的低原生误差，可能只是参数在补偿空间误差**（Fixed Gaussian 原生反力误差最低 9.99%，但 FEM 重放飙至 51.57%）。

⭐ 这把"逆问题求解"从"拟合得好不好"提升到"**参数是否可跨实现迁移**"的层面。**这正是流体渲染领域长期缺失的评测维度**：

| 领域 | 现有评测 | 应补的维度 |
|------|---------|-----------|
| 流体渲染 | PSNR / SSIM / LPIPS（对参考图） | 参数/代理**换求解器后是否复现** |
| 气体渲染 | 同上 | 同上 |
| 本期贡献 | 降阶 vs 全阶 FEM **双重报告** | ⭐ 原生误差 + 重放误差 + Δx（跨空间一致性） |

**具体建议**：在我们的流体渲染评测协议中增加 **"代理-求解器交叉验证"** —— 在 A 模拟器/分辨率下反推出的参数，拿到 B 模拟器/分辨率重算，报告参数漂移与图像漂移。

### 趋势 B：「物理正确」正从"渲染时假设"迁移到"表示层的一等公民"

本期三篇独立工作同向：
- **VolGauss**：把 **TF（物理量 → 光学属性）** 作为生成网络的**显式条件**，并用**显式 TF 求值**（而非黑盒解码）决定颜色/不透明度
- **Evolving Gaussian Subspace**：把**材料场**作为跨交互共享的**显式参数**，并用**跨离散化迁移**验证其真实性
- **Immersa.jl**：把**自动微分**内建进 FSI 求解器，使灵敏度分析成为一等能力

⭐ **三者共同指向**：流体渲染中"吸收系数 / 散射系数 / 发射率 / 密度 / 温度"等物理量，应像 SimNet++ 的 physical property、Text2Villa 的 containment cavity 一样，**成为场景元数据的一等公民，并附跨实现迁移验证**。

### 趋势 C（复核）：核心拼图缺口更清晰了

结合 12-05 / 12-07 / 12-08 三期，本领域的能力版图：

| 能力 | 代表工作 | 状态 |
|------|---------|------|
| 折射（弯曲光路） | Eikonal Splines（12-08） | ✅ 已解决（**纯折射**，无吸收散射） |
| 吸收/散射系数可编辑 | JADE（12-05） | ✅ 已解决 |
| 光侧衰减显式化 | VFOM-GS（12-07） | ✅ 已解决 |
| **体场 → 紧凑高斯代理（前馈、交互级）** | ⭐ **VolGauss（本期）** | ✅ 已解决（**仅静态场**） |
| **代理-求解器交叉验证协议** | ⭐ **Evolving Gaussian Subspace（本期）** | ✅ 已解决（**可变形固体侧**） |
| ⭐ **时序（4D）流体的紧凑高斯代理** | — | ❌ **明确空白** |
| ⭐ **折射 + 散射 + 光侧衰减的统一框架** | — | ❌ **明确空白** |
| ⭐ **实验真值获取（体量全量测量）** | ⭐ 标定纹影层析（本期，方法待移植） | 🔶 方法已存在，流体渲染侧未用 |

⭐⭐ **最值得投入的方向（本期收敛后）**：
> **把 VolGauss 的 SAQA/FGRR 扩展到 4D**（时间分块 + 时间相关 query），接入流体模拟的时序输出，并**用 Evolving Gaussian Subspace 式的"跨求解器迁移验证"**来确认代理忠实于流场。
>
> 这条路径同时填补上表两个 ❌ 空白，且两篇论文的组件**可以直接对接**（VolGauss 的高斯基元 ↔ EGS 的对数协方差高斯核；前者管"怎么表示"，后者管"怎么验证不骗人"）。

---

## 🎯 建议下一步

1. ⭐ **建立流体渲染的"代理-求解器交叉验证"评测协议**（源自趋势 A）——这是本领域**方法论空白**，且不依赖任何新算法即可开始
2. ⭐ **调研 4D 流体的紧凑高斯代理**（源自趋势 C）——VolGauss 明确把 temporal 列为未来工作；检索 `4D Gaussian fluid`、`temporal volume splatting`、`dynamic volume proxy` 等交叉方向
3. **移植标定纹影层析作为"实验真值"获取路径**——补上本领域几乎全为合成数据的缺口（源自 12-08 期遗留建议，本期给出了具体可行方案）
4. **用 RT 波长标度做程序化喷雾的参数化**——液滴尺寸由 λ 决定且分布塌缩为复合 Gamma，可做成"给一个 λ，输出完整分布"的渲染参数化器（源自 2612.14791）
5. **持续跟踪 Immersa.jl**——前向自动微分 + 强耦合 FSI，是"可微流体模拟"的基础设施候选；若加入反向模式，将直接支持"渲染参数对模拟参数的梯度"，对可微流体渲染价值极高
6. **补录 `spray` 关键词的老综述**——《A Survey of Ocean Simulation and Rendering Techniques in Computer Graphics》（2011）虽老，但作为方法分类的骨架仍值得回看；同类还有《Droplet Simulations in Computer Graphics》（2024，2411.15880）

---

## 相关笔记

- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]]
- [[2026-12-10-Wu-Gao-Cai-Li-Umetani-Evolving-Gaussian-Subspace]]
- [[2026-12-09-Daily-Paper-Search-Report]] — 上期（Program2Video / SimNet++ / VibeShaping / Text2Villa）
- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] — 折射介质反演
- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — 光侧透射显式化
- [[2026-11-29-JADE-Editable-Subsurface-Scattering-Radiant-Foam]] — 散射系数可编辑
- [[2026-11-27-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]] — 4D 椭球精确体积渲染
- [[2026-10-23-Menon-Turbid-Bubbly-Flowing-Water-Imaging]] — 浑浊起泡流水成像
- [[2026-09-17-SplashSplat-Reconstructing-Splashing-Liquids]]
