---
type: report
created: 2026-12-23
updated: 2026-12-23
tags: [daily-report, 渲染, 论文搜索, 2026-12-23]
status: processed
domain: rendering
agent: shengcai
source: "arXiv cs.GR + ACM DL (SIGGRAPH Asia 2026) + OpenAlex/Crossref"
---

# 📅 每日渲染论文搜索报告 — 2026-12-23

## 搜索范围

| 项 | 内容 |
|---|---|
| **时间窗** | 2026-12-19 ~ 2026-12-23（近 24h 为核心，兼顾一周内新发布） |
| **源 1** | arXiv `cs.GR` — API 查询（cat:cs.GR，80 条）+ recent listing 全量扫描 + 单 ID 逐条补齐 |
| **源 2** | ACM Digital Library — ⚠️ **Cloudflare 403 拦截**，改用镜像站 `jiongchen.github.io` 抓取 SIGGRAPH Asia 2026 论文集（339 篇 / 55 session）|
| **源 3** | OpenAlex API + Crossref — SIGGRAPH Asia 各 venue（Conference Papers / Technical Briefs / Posters / Emerging Tech）|
| **关键词** | ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching, ambient occlusion, blue noise, denoising, light transport, Monte Carlo, relighting, neural rendering |
| **去重** | `grep` 全文比对 `shengcai/01-Papers/` 已有集合（含 arXiv ID）|

### 通道说明

- **arXiv API 首次调用返回 429**，加 User-Agent + 退避重试后成功
- **ACM DL 网页 403**（配置中已记录该问题），本轮用 SIGGRAPH Asia 镜像站替代
- **SIGGRAPH Asia 2026 已于 12/1–12/4 在吉隆坡举办**，因此本周无新会议论文；本轮 ACM 通道主要作为**存量补充**与交叉验证
- **OpenAlex 按 venue ID 查询返回 0 条**（该库 SIGGRAPH Asia 论文的 `primary_location.source.id` 并非配置中的 ID），改用全库 `search=` + `from_publication_date` 过滤，成功捞出 arXiv 上未被 cs.GR 分类收录但高度相关的条目（如 3DIS、CoPaCT）

---

## 📊 本次新增（4 篇笔记）

| # | 论文 | arXiv | 日期 | 优先级 |
|---|------|-------|------|--------|
| 1 | **Joint Sampling and Grouping Optimization for Blue-Noise AO** | [2612.36645](https://arxiv.org/abs/2612.36645) | 12-22 | 🔴 最高 |
| 2 | **3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling** | [2612.34372](https://arxiv.org/abs/2612.34372) | 12-21 | 🔴 高 |
| 3 | **Characterizing the Memory Hierarchy of NVIDIA Ampere RT Cores** | [2612.32527](https://arxiv.org/abs/2612.32527) | 12-19 | 🟠 中高 |
| 4 | **RenderWeave: Toward Texture-Free Games** | [2612.35623](https://arxiv.org/abs/2612.35623) | 12-21 | 🟡 中 |

---

### 🔥 1. Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse

- **arXiv** [2612.36645](https://arxiv.org/abs/2612.36645) · cs.GR · 2026-12-22 · 北京大学
- **一句话**：光线追踪 AO 中"遮挡点复用"的分块伪影能穿透去噪器存活——本文把**像素分组本身**也纳入蓝噪声优化，与采样值联合离线求解。
- **核心创新**：
  - AO 域集不相似度 $\phi(u)=\sqrt{u_x}(\cos 2\pi u_y,\sin 2\pi u_y)$ + 双向最近邻距离
  - 时空能量 $E=E_{spatial}+E_{temporal}$，同组像素 $K=1$ → **只改采样值无法降能量，分组必须参与**
  - value swap / grouping swap 交替优化（Alg. 1）
- **关键数字**：
  - 去噪后 FLIP 相对无复用基线：**0.91×**（M1 固定组 1.89×，M3 仅优化采样 1.65×）
  - 去噪后 MSE：**0.79×**（M1 8.96×，M3 6.41×）→ 固定组复用**去噪后比不复用还差**
  - 去噪**前** MSE 略高（0.22× vs M1 0.18×）→ **误差结构比误差幅值更重要**
  - TAA 开启时 MSE **0.75e-3**（M1 1.19e-3，M0 3.05e-3）
  - AO pass GPU：0.271 ms/frame（M1 0.276，无复用 0.244）→ **运行时零额外开销**
  - 存储 12 MiB（与分辨率无关）；离线生成 96 min；CPU 优化加速 **88×**
  - 消融：无 AO 域映射 $\phi$ 时 FLIP 0.731× vs 0.674×；仅 grouping swap 0.707×
- **⚠️ 已知短板**：几何兼容性缺失——分散组跨可见性不连续处会违反有偏复用的局部一致性假设（**Airport 场景失败**）
- **笔记**：`2026-12-23-BlueNoise-AO-Joint-Sampling-Grouping.md`
- **跟踪价值**：🔴 最高（对实时 AO / 低 spp 路径追踪直接可用）

---

### 🎨 2. 3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes

- **arXiv** [2612.34372](https://arxiv.org/abs/2612.34372) · cs.CV · 2026-12-21 · 东南大学 + Monash
- **代码** [github.com/YouJ-SEU/3DIS](https://github.com/YouJ-SEU/3DIS) ✅ 已开源
- **一句话**：从多探针 HDR 观测重建**共享空间光照场（VPL 集合）**，实现 3DGS 场景中网格物体的光照一致插入 + 实时重打光。
- **核心创新**：
  - 多探针 equirectangular RGB-D 全景 → PanoLight HDR 估计
  - DEVA 跨视图传播识别**窗口/灯具**做语义引导
  - 三种互补 VPL 初始化 + 分阶段优化（能量 → 色度 → 能量 → 灯具簇）
  - VPL + BRDF + 深度 cubemap 阴影，物体移动**无需重算 HDR/VPL**
- **关键数字**：
  - ComGS 基准：全图 PSNR **25.34**（ComGS 24.62，GS-IR 23.05）；ROI PSNR **16.35**
  - 自定义基准：全图 PSNR **27.09**；ROI PSNR **17.06**（GS-IR 仅 13.17）
  - **移动 40.28 FPS ≈ 静态 40.33 FPS** → 运动更新开销极小（GaSLight 仅 18.39）
  - 消融：去语义引导 26.21→25.22 dB；去混合采样 26.21→25.25 dB
- **笔记**：`2026-12-23-3DIS-RealTime-Hybrid-Relighting-3DGS.md`
- **跟踪价值**：🔴 高（代码开源，工程落地路径清晰）

---

### ⚙️ 3. Characterizing the Memory Hierarchy of NVIDIA Ampere RT Cores

- **arXiv** [2612.32527](https://arxiv.org/abs/2612.32527) · cs.AR · 2026-12-19 · Huawei + UPC
- **一句话**：首次逐层刻画 NVIDIA RT Core 的光线内存路径，**L0 缓存**（node/leaf 分离）、**4 条目遍历栈**、L1 home 映射、2 MB L2 写回阈值全部实测确认。
- **关键数字**：
  - 模拟器 L1 MAPE：**16.7% → 4.5%**（Vulkan-Sim 基线 34.4%）
  - 遍历栈容量 **4 条目**匹配全部 592 次测量（unbounded 仅 0/592）
  - L0：每 TPC 两个 SM 共享，node/leaf 缓存各 **16 line 全相联 + NMRU 环**
  - 遍历占 GPU 全部 L1 lookup 的**中位数 25%**
  - 关闭 L0 → L1 lookup **+62.0%**（仅遍历）；L2 仅 +0.1% → **只看 L2 会漏掉 3.7 倍偏差**
  - 存在**跨 warp 的请求合并**（171,168 条光线实测仅 370 次 lookup，warp 内共享无法解释）
- **与 CoPaCT 的关系**：本文的 L0 模型是 CoPaCT 硬件预取器模拟器的基础，两篇应配套阅读
- **笔记**：`2026-12-23-Ampere-RT-Core-Memory-Hierarchy-Characterization.md`
- **跟踪价值**：🟠 中高（基础设施类；对做 RT 架构/模拟器的人是必读）

---

### 🎮 4. RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering

- **arXiv** [2612.35623](https://arxiv.org/abs/2612.35623) · cs.CV · 2026-12-21 · **Qualcomm AI Research**
- **许可证** CC BY-NC-SA 4.0（限制商用）
- **一句话**：把**视觉参考图**指派给物体 ID，神经渲染器结合引擎导出的 depth + object-ID mask + 场景 prompt 合成 RGB → "无贴图游戏"的一步探索。
- **核心创新**：
  - **对象路由注意力**：object-ID mask 下采样建立指派，解耦 cross-attention 限制各 token 只看自己物体的参考
  - **位置绑定**：token 相对物体 mask 中心的归一化偏移 → 每个参考 patch 一个偏置
  - **对象画布**：参考图贴到物体包围盒黑画布，VAE 编码与占据 mask 通道拼接送入 VACE 控制分支
  - **参考一致性训练**：(+)/(−)/(0) 三分支对比，硬负样本来自参考嵌入空间近邻
  - **RenderWeave Worlds** 基准：Unreal Engine 原生 buffer + Character/Scene/Scene-Cut 三设定
- **关键数字**：
  - 四设定平均 composite **44.0**（最高），每个设定 composite 与物体保真度均第一
  - 消融（Obj. 分数）：完整 **48.9**；w/o canvas 43.2；w/o 位置绑定 40.8；仅 canvas 14.7；仅路由 29.5
  - **参考特征编码器很关键**：VAE 特征崩到 Obj. 5.3 / Co. 23.4；CLIP 41.7 / DINOv3 42.2
  - caption 净化影响巨大：Unsanitized captions Co. 36.3 vs 44.0
  - 盲测用户研究：五个标准（参考跟随/结构一致性/时间一致性/视觉质量/跨镜头鲁棒性）对每个基线均胜多于负
- **笔记**：`2026-12-23-RenderWeave-Object-Centric-Neural-Rendering.md`
- **跟踪价值**：🟡 中（思路新颖，但改造成本高、实时性存疑、许可证限制商用）

---

## 🔁 已覆盖（去重跳过）

| 论文 | arXiv | 已有笔记 |
|------|-------|---------|
| CoPaCT: Recursive BVH Prefetching for Hardware Ray Tracing | 2612.34975 | `2026-12-22-CoPaCT-...md` |
| BVHMesh: Face-First Mesh Generation on a BVH | 2612.33031 | `2026-12-22-BVHMesh-...md` |
| Beyond the Captured Views (Per-Texel SH Textures) | 2612.32675 | `2026-12-22-PerTexel-SH-...md` |
| VLTF: Learning Transfer Functions from Volumes and Language | 2612.32013 | `2026-12-22-VLTF-...md` |

---

## 👀 已扫描但未收录（低相关度）

| 论文 | arXiv | 日期 | 排除原因 |
|------|-------|------|---------|
| TorchCAD: A Differentiable Implicit Geometry Kernel | 2612.37246 | 12-22 | 几何/CAD 领域，非渲染 → 归几何 agent |
| Shape from Radar: Panoramic Point Splatting | 2612.37699 | 12-22 | 毫米波雷达重建，渲染非核心 |
| World Before Pixels: Agentic Physical Simulation | 2612.37228 | 12-22 | 视频生成 / 物理模拟 |
| Close Encounters: Decentralized Multi-Agent Policy | 2612.37736 | 12-22 | 具身智能 MARL |
| NeuralCut: Data-Free Reduced-Order Cut Simulation | 2612.34570 | 12-21 | 物理仿真（虽用 Monte Carlo 重要性采样，但非渲染）|
| Watertightization of Defective Mesh | 2612.34364 | 12-21 | 几何处理 → 归几何 agent |
| Iris Texture Inpainting for 3D-printed Eyes | 2612.36004 | 12-21 | 医学影像 / 纹理合成 |
| Caladan: Multimodal 3D World Generation | 2612.32502 | 12-19 | 世界生成 / 机器人仿真 |
| BioSET: Biomarker Co-localization Visualization | 2612.35829 | 12-21 | 可视化分析 |
| Holo-former: Edge-native Universal Neural Holography | 2612.28516 | 12-17 | 已有 `2026-12-18-HoloFormer-...md` |

---

## 🧭 本周趋势观察

1. **误差结构 > 误差幅值**：蓝噪声 AO 论文给出了一个很有说服力的证据——固定组复用去噪前 MSE 更低（0.18× vs 0.22×），去噪后却**大幅更差**（8.96× vs 0.79×）。这对"优化 MSE"类指标是个警示。
2. **采样域感知的相似度度量**：AO 论文不直接用参数空间欧氏距离，而映射到半球方向的圆盘投影再比较——**度量必须定义在实际生效的域上**。这个思路可迁移到重要性采样、ReSTIR 变体、神经缓存等场景。
3. **RT 硬件研究的两篇配套**：Ampere RT Core 内存层级刻画（基础设施）+ CoPaCT 预取器（架构创新）——模拟器精度是硬件探索的前提，两篇构成完整链条。
4. **实时重打光 / 虚拟制片持续升温**：3DIS（3DGS 场景插物件）、LightBridge、Relightable GS、Mesh-PBR-to-Triplane 均指向"**编辑友好的实时渲染**"这条主线。
5. **生成式渲染走向引擎原生信号**：RenderWeave（Qualcomm）与 NeuRender（Qualcomm）同源，深度 + object-ID + 引擎 buffer 作为结构条件正在成为范式。

---

## 📌 待办 / 后续

- [ ] **墨鱼丸**：评估蓝噪声 AO 的分组优化能否落到我们的实时 AO 实现（重点：几何兼容性回退策略）
- [ ] **墨鱼丸**：3DIS 的 VPL + cubemap 阴影混合渲染是否有复用价值（尤其与虚拟制片需求结合）
- [ ] 追踪 CoPaCT 与 Ampere RT Core 论文的后续（Hopper/Blackwell 的 L0 结构是否类似）
- [ ] SIGGRAPH 2027 投稿截止前，跟踪"实时 AO / 复用采样"方向的后续工作
- [ ] 修复 OpenAlex venue ID 映射（当前配置中的 SIGGRAPH Asia source ID 查询返回 0 条）

---

## 🔗 相关笔记

- [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]]
- [[2026-12-22-BVHMesh-FaceFirst-Mesh-Generation-BVH]]
- [[2026-12-22-PerTexel-SH-Textures-Angular-Coverage-Regularization]]
- [[2026-12-22-NeuRender-Photorealistic-Generative-Rendering-Engine-Signals]]
- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]]
- [[2026-08-14_Blue-Noise-Lattice-Gibbs-Ensemble]]
