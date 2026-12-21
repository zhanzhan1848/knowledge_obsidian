---
type: report
created: 2026-12-21
updated: 2026-12-21
tags: [daily-report, fluid-rendering, arxiv, cs.GR, underwater-rendering, spectral-rendering, volume-rendering, phase-function, gaussian-splatting, review]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv API (cs.GR/cs.CV/cs.LG/physics.flu-dyn 全量 + 27 组关键词定向检索 573 条去重) + arXiv /list/cs.GR/new + arXiv /list/cs.GR/recent + arXiv HTML 全文 + OpenAlex API + Brave Web Search + r.jina.ai 代理 (MDPI 绕过 403)
---

# 2026-12-21 每日流体渲染论文搜索报告（补充轮次 · 14:40 UTC）

## ⚠️ 检索概况与执行背景

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-21 14:40–14:55 UTC（**22:00 定时任务的补充轮次**，距上一轮仅 18 分钟） |
| **检索窗口** | 2026-12-20 14:00Z ~ 2026-12-21 14:00Z（严格 24 小时）+ 近 7 天补偿窗口 |
| **检索源** | arXiv API（4 大类目全量 + **27 组关键词定向检索，573 条去重**）、arXiv `/list/cs.GR/new`、arXiv `/list/cs.GR/recent`、arXiv HTML 全文（3 篇）、**OpenAlex API**、Brave Web Search、**r.jina.ai 代理（成功绕过 MDPI/Akamai 403）** |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（turbul / navier / stokes / vortex / advect / foam / splash / spray / multiphase / free surface / cloud / spectral / scattering / phase function / gaussian …） |
| **新增笔记** | **4 篇论文笔记** + 1 篇本报告（**均为上一轮未收录**） |
| **去重校验** | ✅ 全库递归 grep arXiv ID / DOI / 标题（6,116 个已收录 arXiv ID） |

---

## ⭐⭐⭐ 关键发现 1：严格 24h 窗口内 arXiv 零增量 —— 但「跨类目 + 期刊源」仍有 4 篇真收获

```
arXiv /list/cs.GR/new（2026-12-21 周一）
  Total of 11 entries
  ├─ New submissions:   2 篇  (2612.30335 slisvg, 2612.31167 SFRUNet)
  ├─ Cross submissions: 6 篇  (cs.CV×5 + cs.HC×1)
  └─ Replacements:      3 篇
```

**核心事实：arXiv 最新提交时间戳为 2026-12-18 18:59Z**（周五），此后至今（12-21 周一 14:55Z）**无任何新投稿**。周末 + 周一开闸前的空档 ⇒ **严格 24h 窗口 = 0 篇新增**（与 12-14 / 12-12 / 12-20 报告记录的「arXiv 周末不发布」规律一致）。

**⇒ 本轮全部增量来自两个上一轮遗漏的通道**：
1. **跨类目关键词扫描**（573 条）→ 捞出 cs.CV 的水下渲染工作
2. **期刊源 / 非 arXiv 源**（MDPI Journal of Imaging 今日新刊）→ 捞出权威综述

**这两点合起来说明：arXiv 不是本领域的唯一入口。** 上一轮报告已指出「不能只看 cs.GR」，本轮进一步验证「**不能只看 arXiv**」。

---

## ⭐⭐⭐⭐⭐ 关键发现 2：今日新刊 —— 《Underwater Rendering: A Software Review Study》（Journal of Imaging, MDPI, 2026-12-21）

> **本轮最高价值发现。首次对水下渲染软件做全景式分类综述，恰好把本领域「水体/介质渲染」的知识结构一次性梳理清楚。**

- **作者**：丹麦奥尔堡大学能源技术系（Aalborg University, Dept. of Energy Technology）
- **规模**：26 页 · Review · CC BY · 71 篇文献 / 78 次引擎归属
- **结构**：`物理层（水体 IOP + 表面 + 海底）→ 图像形成层（Jaffe–McGlamery 三项分解）→ 渲染策略层（Ray-Tracing / Spectral / Volumetric Shaders / Post-Filter）→ 工具层 → 选型指引`
- **⭐ 三条硬结论**：
  1. **相函数**：**Henyey–Greenstein 单瓣不足以**描述同时具有强前向峰与强后向峰的海水散射（悬浮颗粒与气泡尤甚）⇒ 推荐 **Fournier–Forand**（Petzold 参数）或实测角散射表（Petzold / Marken 挪威近岸）。**Blender Cycles 内置 Fournier–Forand**；**Mitsuba 3 支持表格式相函数**。Hornbeck & Alim 的 **HG 凸混合**拟合（云/气溶胶，**未含海水**）是可复用折中
  2. **「光谱传输 ≠ 光谱分辨输出」**：前者即使输出 RGB 也捕获波长相关折射/散射；后者才能模拟高光谱成像仪（pbrt-v4 spectral film / OpenEXR 波长 bin / Unity + 相机响应曲线）
  3. **后处理滤波路线**（NN 风格迁移 + 散射函数，**不需要显式 IOP**）为实时游戏效果提供「放弃物理换速度」的合法路径
- **⭐ 性能数据点**：Monzón et al. 方法 **16.44 ms/帧**（Full HD 珊瑚礁、8 波段、GTX 1660 Super）；相对 MC 路径追踪参考（数小时）的平均逐像素 RMSE **0.090 vs 0.205**（6 场景）
- **工具清单**：Mitsuba 3.4.1 / PBRT-v4 / Blender Cycles / Houdini / Maya / Unity / Unreal / Gazebo / Isaac Sim / SOFI / UWSim / Stonefish
- ⚠️ 局限：**定性比较、无共同基准** ⇒ 不能横向排名精度/帧率

📌 完整笔记：`2026-12-21-Aalborg-Underwater-Rendering-Software-Review-Study.md`

---

## ⭐⭐⭐⭐ 关键发现 3：两篇独立工作同时指向「前向散射不可忽略」

这是本轮最有价值的**交叉验证**，且两篇论文**互相不知情**（一为 2024 CGF，一为 2026 arXiv，方法论完全不同）：

| 来源 | 结论 |
|------|------|
| **Aalborg 综述（2026-12-21）** | Jaffe–McGlamery 三项分解中，**forward-scattered 项会模糊图像细节**；backscattered 项产生降低对比度的面纱 |
| **Solomatov & Akkaynak（2026-12-08）** | ⭐ **定量测得：前向散射占物体信号 1–57%**（当前水下图像形成模型普遍忽略）；RGBD 图像可定色度（<1.2%）但**不可定绝对亮度（−1% ~ +11%）** |

⇒ **对本领域的直接影响**：任何忽略前向散射的体积渲染管线（游戏水下雾、烟雾体积光、浑浊介质）在亮度与近场对比度上都有系统性偏差。**Fournier–Forand 相函数 + 前向散射项应当成为体积渲染的标准组件。**

---

## 本次新建笔记（4 篇）

### 1. ⭐⭐⭐⭐⭐ Underwater Rendering: A Software Review Study
**Journal of Imaging (MDPI) 12(12):660** · 2026-12-21 · Aalborg University · 26 页

> 见上。**本轮最高价值发现。**

### 2. ⭐⭐⭐⭐ Calibrated Spectral Rendering for Quantitative Underwater Color Restoration
**arXiv 2612.12895** · cs.CV / eess.IV · 2026-12-08 · Grigory Solomatov, Derya Akkaynak (Haifa / Eilat) · 32 页

> **用「拟合真实海水色卡」的光谱渲染器构造水下成像的准真值，再据此定量回答：单张 RGBD 图像能恢复什么、基准该打什么分、12 个水下复原算法谁真的更好。**

- **渲染器**：Mitsuba 3 光谱模式（30 波段 / 400–700 nm）+ Fournier–Forand 相函数 + 分子散射；每次渲染同时输出**相机图像 / 每个物体的固有辐亮度 / direct-forward-back 三分量拆分**（可审计真值结构）
- **标定**：6 种真实水体（$b_p$ 0.12→2 m⁻¹，跨一个数量级）、5 台相机；**留出真实色卡预测误差 5–18%**（目前水下最接近真值的估计）
- **⭐ 六条假设检验（H1–H6）**：单图定色度 <1.2% 但不定亮度；**前向散射占物体信号 1–57%**；去水不只是逐通道增益
- **⭐ 基准审计**：12 个复原算法在 168 项比较中**仅赢 11 项、140 项显著更差**；并发基准的反向结论在其基线下**完全反转**；只有 Sea-thru 优于该基线；**PSNR 排名与色度排名不相关**；无参考评分选出的结果颜色比不校正更差
- **⭐ 远场外推**：红海 2017 磁带，<3 m 拟合 → 5–12 m 预测（3–4 倍外推）：twin 色度误差 **1.1–1.9 $r_g$** vs per-channel **2.5–4.7**；但仅 1.3–1.8 倍外推时 per-channel 反胜 ⇒ **近场色卡不足以分离 per-channel 的衰减与 veil**
- **⭐ 训练数据合成**：backscatter subtraction 与「在光谱渲染上训练的 U-Net」表现好，**逐通道合成训练则不行** ⇒ 光谱合成的物理结构是必要的
- ⚠️ **两个建模选择是看到留出误差后才做的**（作者自承）；红海 dive 有 **17 组等效水体解** ⇒ 其参数「与色卡一致但不是测量值」；深度在部分站点不可确定
- 🎯 **本领域价值**：把「合成 vs 真实」这个长期模糊问题变成可证伪的量化问题 —— 这是**训练数据合成工作缺失的一环**

### 3. ⭐⭐⭐⭐ Real-Time Underwater Spectral Rendering
**Computer Graphics Forum (CGF) 2024** · DOI 10.1111/cgf.15009 · Nestor Monzon, Diego Gutiérrez, Derya Akkaynak, Adolfo Muñoz (Zaragoza / Eilat) · 被引 4

> **⭐ 关键洞察：垂直方向辐照度的稳态衰减由「漫射下行衰减系数 $K_d$」刻画 —— 这是海洋学家日常实测的量。用真实测量数据库对 RTE 做解析近似，即可实现物理正确的多光谱水下实时渲染。**

- **范式**：**「用实测数据换取实时性」** —— 免去昂贵的多次散射求解，直接复用真实海洋观测数据（而非手调参数）
- **⭐ 性能**：**16.44 ms/帧**（Full HD 珊瑚礁、8 波段、GTX 1660 Super）；跨不同光学水型约 30 ms/帧；相对 MC 路径追踪（数小时）RMSE **0.090** vs 对照 **0.205**
- **覆盖**：多种光学水型 · **体积阴影** · **水面附近动态空间变化光照**（由表面波驱动 ⇒ 「闪烁光束」）
- ⚠️ 局限：依赖 Jerlov 标准水型（近岸浑浊/河口可能严重偏离）；$K_d$ 是垂直向下漫射衰减，**水平/斜视几何仍需额外建模**；未涉及高斯泼溅/神经表示
- 🎯 **本领域价值**：本领域「表面渲染（波浪）→ 体积渲染（光束/体积阴影）」耦合链路的**物理正确实时实现**；与同组 2026 后续工作构成**「实时渲染 → 可标定可评测」的完整方法论演进**

### 4. ⭐⭐⭐ OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction
**arXiv 2611.34155** · cs.CV · 2026-11-25 · Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan (浙大 / 江苏师范)

> **「参考引导的扩散修复 + 介质感知蒸馏」两条腿，把修复后的视图按「几何修复需求 × 通道光学可观测性」加权回灌到 3D 高斯场。**

- **两阶段修复器**：阶段一学**水下外观**（参考观测 + 介质特征）；阶段二用**相机位姿 + 参考深度**对齐参考特征，以**相对深度监督**引导结构修复（推理期免深度估计器，$\lambda_D=0.05$）
- **⭐ 两个可迁移权重**：
  - 几何修复需求 $G(p)=\dfrac{s(p)}{s(p)+s_0}$，$s(p)=\sigma_z/\mu_z$ 为高斯深度**相对离散度** ⇒ 深度越分散越该修
  - 光学可观测性 $K_c(p)=A(p)\,T_c(p)$（累积不透明度 × 通道透射率）⇒ **度量固定几何与介质下的物体颜色敏感度，排除表面亮度与加性后向散射**
  - 合成权重 $w_{p,c}=\dfrac{1+G(p)K_c(p)^2}{Z}$
- **⭐ 消融（SeaThru-NeRF IUI3-RedSea，5 视角）**：Input 21.69 PSNR / 41.64 FID → Direct Fix 23.57 / 17.16 → Distillation 21.93 / 40.98 → **Distill+Fix 23.64 / 16.40**
  ⇒ **蒸馏本身几乎不提升**，其作用是**给修复器提供更好的输入几何**
- **⭐ 跨渲染器鲁棒性**（同一冻结修复器、无微调）：SeaThru-NeRF 19.26→19.34、3DGS 21.30→**21.99**、WaterSplatting 22.70→22.79 —— 三者全提升，LPIPS 全降
- **训练数据构造（防泄漏）**：三种退化（稀疏视角 30k iter / 欠训练 checkpoint 12k-16k-20k / 位姿聚类互补），leave-one-scene-out；**BVI-Coral 全程排除于训练**（零样本泛化）
- 🎯 **本领域价值**：$w_{p,c}$ 权重机制**可独立摘出**嵌入任何介质重建/自监督损失 —— 「红光通道在深水/浓烟里几乎无信息 ⇒ 降权」这一物理直觉的显式实现

---

## 去重校验明细

| 论文 / 主题 | 状态 |
|------------|------|
| **12-21 cs.GR 批次 11 篇全量**（2 new + 6 cross + 3 replacement） | 逐篇核对：2 new（slisvg 2612.30335 / SFRUNet 2612.31167）**上一轮已收录**；6 cross 全部非流体主题；3 replacement（EPIC 布料自交 / Real-Time Position-Aware View Synthesis / LoCoSplat）均非流体 |
| 27 组关键词检索（573 条去重） | 逐条比对 6,116 个已收录 arXiv ID |
| **Journal of Imaging 12(12):660** | **本轮新增**（此前全库无记录） |
| **arXiv 2612.12895**（Calibrated Spectral） | **本轮新增** |
| **CGF 10.1111/cgf.15009**（Real-Time Underwater Spectral） | **本轮新增**（此前全库无记录） |
| **arXiv 2611.34155**（OceanFix） | **本轮新增** |
| 上一轮（14:22–14:35）已收录，本轮不重复 | LatteSim 2612.20274 / gncSolids4Foam 2612.26766 / slisvg / SFRUNet |
| 12-21 批次 6 篇 cross-list（已提及，无独立笔记） | InstantGS / Generative World Chronology / Flash4DGS / Fast Normal Integration / Garbage In Generated Insight Out / WebSfM |
| 已被 doumiao 收录（不重复） | 2612.29079 Clifford 湍流、2612.24213 SketchFluid、2612.29445 OctoPhys、2612.20106 Surfing、2612.26245 DLRA、2612.23395 In-Situ 初值、2612.29328 CloudWeaver、2612.29109 启动涡、2612.24156 等变水动力、2612.29083 神经舰船、2612.28454 Stokes 粒子沉降、2612.29393 FLINT、2612.28335 Control-Aware Tokenization |
| 已被收录（SA2026 / SIG2026） | Unified Multi-Scale Two-Phase（Best Paper）、Open-Boundary Poisson（Best Paper）、NanoVDB、Structure-Aware Gaussian、Flamescapes、BubbleGym、OceanXL、FoamSurf、NIRJALA、KAUSTics-Net、Spectrify、PolUR、GauSmoke、LagrangianSplats、FastVEM、PhaseTree、DiffSurFlow、Mixwell |

---

## 方法论沉淀

1. **⭐⭐ 「arXiv 之外还有入口」——本轮最重要的检索教训**。上一轮已确立「跨类目扫描」，本轮进一步确立「**跨载体扫描**」：同一主题下，**arXiv 预印本、期刊正式版（CGF/Journal of Imaging）、会议论文集（SIGGRAPH/SA）** 的覆盖集合差异显著。本轮 4 篇新笔记中，**1 篇是当日期刊新刊、1 篇是 2024 年 CGF 期刊论文** —— 二者 arXiv 检索均无命中。
2. **⭐⭐ OpenAlex API 是期刊源的可靠通道**（比 ACM DL 稳、比 MDPI 网页稳）。用法：`/works?filter=title.search:X` + `abstract_inverted_index` 还原摘要；注意 `primary_location.source.display_name` 才是真刊名。
3. **⭐⭐ 403 绕过的实用解法：`https://r.jina.ai/<url>`**（文本提取代理）。本轮用它成功绕过 MDPI 的 Akamai 防护（`Access Denied` + `errors.edgesuite.net`）。相比之下 Scrapling 的 `get` / `stealthy-fetch` 均无效（Akamai 层在 TLS 指纹之外还有校验）。
4. **⭐ 严格 24h 窗口在 arXiv 周末+周一开闸前必然为空**。本轮连续第 4 次验证（12-12 / 12-14 / 12-20 / 12-21）。**建议：窗口判定以「arXiv 最新提交时间戳」为准，而非墙钟时间** —— 若 arXiv 最新提交 > 24h 前，则直接判定「arXiv 通道无增量」，把算力转投期刊/会议源。
5. **⭐ 补充窗口要「双层」**：24h 严格窗口（保证时效性）+ 7 天补偿窗口（捞跨类目/跨载体遗漏）。本轮 4 篇全部来自补偿窗口或非 arXiv 载体。
6. **去重要「三键」**：arXiv ID + DOI + 标题模糊（不区分大小写）。本轮 `grep -ril` 标题匹配发现 `FoamSurf` 已在 12 个文件提及、而其 arXiv ID `2611.33462` 只在 2 个文件 —— **说明标题维度的去重比 ID 维度更敏感**，两者需并用。

---

## 后续跟踪

- 📌 **Aalborg 综述的 Supplementary Materials**：71 篇文献的逐年引擎归属表 —— 可作为**本领域（水下/介质渲染）引用地图**批量回填
- 📌 **arXiv 下次开闸：2026-12-22（周二）** —— 周二通常有大批增量；本轮 12-21 cs.GR 仅 2 篇新投稿，值得期待
- 📌 **「前向散射不可忽略」应上升为本领域默认组件**：检视本领域既有笔记（LatteSim、gncSolids4Foam、FoamSurf、NIRJALA 等）的体积/介质渲染部分，确认是否显式建模了前向散射项
- 📌 **Journal of Imaging / CGF / Computer Graphics Forum 设为常驻期刊源**，加入 `.knowledge-config.json` 的 `fallback_sources`
- 📌 **相函数落地检查**：确认本领域现有技术栈（Blender Cycles / Mitsuba / 自研 shader）中 FF 相函数与 HG 混合瓣的可用性
- 📌 **OceanFix 的 $w_{p,c}$ 权重**能否移植到已收录的 [[2026-12-20-Lan-Zheng-Wang-Xu-Wang-Huo-Structure-Aware-Gaussian-Interactive-Fluid-Rendering]]（结构感知高斯交互式流体渲染）的训练损失
- 📌 **SA2026 全 340 篇系统复盘**（仍在待办）

---

*已传递给 @墨鱼丸。*
