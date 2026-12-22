---
type: report
created: 2026-12-22
updated: 2026-12-22
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, deformable-simulation, reduced-order-modeling, neural-skinning, underwater, gaussian-splatting, volume-rendering, event-camera, free-surface, numerical-solver, world-model, text-to-video]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv API (cs.GR 全量 100 + 23 组关键词定向检索 150 条窗口内去重) + arXiv /list/cs.GR/new (21 条) + arXiv /list/cs.GR/recent (67 条) + arXiv HTML 全文 (3 篇抓取) + OpenAlex API (SIGGRAPH Asia 2026 + SIGGRAPH 2026 流体检索) + Brave Web Search
---

# 2026-12-22 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-22 14:15–14:35 UTC |
| **检索窗口** | 2026-12-21 14:15Z ~ 2026-12-22 14:15Z（严格 24 小时）+ 近 7 天补偿窗口 |
| **检索源** | arXiv API（cs.GR 全量 100 条 + **23 组关键词定向检索**，窗口内 150 条去重）、arXiv `/list/cs.GR/new`（21 条）、arXiv `/list/cs.GR/recent`（67 条）、arXiv HTML 全文（**3 篇**：NeuralCut / HistGeo-SLAM / WorldFlow）、**OpenAlex API**（SIGGRAPH Asia 2026 Conference Papers 750 篇 + SIGGRAPH 2026 主会 6980 篇流体检索）、Brave Web Search |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（turbul / navier / stokes / vortex / advect / foam / splash / spray / multiphase / free surface / gaussian / splat / ray marching / scattering / caustics / underwater / bubble …） |
| **新增笔记** | **8 篇论文笔记** + 1 篇本报告 |
| **去重校验** | ✅ 全库递归 grep arXiv ID / DOI / 标题（均无重复） |

---

## ⭐⭐⭐⭐ 关键发现 1：cs.GR 昨天仍是"零流体增量"，本轮真正的收获来自**非 cs.GR 类目**

```
arXiv /list/cs.GR/new（2026-12-22 周二）
  Total of 21 entries
  ├─ New submissions:  8 篇
  ├─ Cross submissions: 8 篇  (cs.CV×7 + cs.AI×1 + eess.IV×1)
  └─ Replacements:      5 篇
```

**8 篇 cs.GR 新投稿中，流体渲染相关的数量 = 0。** 它们分别是：NeuralCut（可变形切割）、Watertightization（网格水密）、GameCrafter（游戏场景生成）、MultiEmoTalk（3D 说话头）、GenRA（LLM 动画）、VLTF（体数据传输函数）、Interpretable Dynamics（物理角色动画）、Accurate 3D Affine Transformations（傅里叶域仿射）。

**但 23 组关键词跨类目扫描（窗口内 150 条去重）捞出了 6 篇流体相关论文**，其中：
- **physics.flu-dyn** 3 篇（分层自由面稳定性、相对熵不稳定理论、事件相机流场可视化）
- **nlin.SI / math.AP** 1 篇（Camassa–Holm 弱 Miura 重建 —— 浅水波可解系统）
- **cs.CV / cs.CE** 2 篇（WorldFlow 表征空间视频生成、通用智能体求解器专用化）

**⇒ 结论重复验证：只看 cs.GR 主类目会漏掉 70%+ 的流体相关产出。**

---

## ⭐⭐⭐⭐⭐ 关键发现 2：今日旗舰 —— NeuralCut（cs.GR，新稿）

### 🏆 NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation
**arXiv 2612.34570**（cs.GR，2026-12-21 11:35 UTC）· 浙江大学 CAD&CG 国家重点实验室 / BIGAI / 天津大学 / UBC · **ICLR 2027 接收** · 项目页 https://zju3dv.github.io/NeuralCut/

> **「用标量 lifting 坐标把拓扑不连续编码进连续神经场」+「切口感知重要性采样 + 跨侧跳跃约束」⇒ 首个支持 3D 有限切口的 data-free 神经降阶模拟。**

**三个技术要点**：

1. **几何导出的 Lifting-and-Restriction** —— 从切面几何**显式构造**标量 lifting 坐标 $\lambda$：沿切面法向**有符号**，在**切口边界处平滑归零**（用平滑门 $g$，保证**一阶导数连续**，避免人为梯度跳变）；神经场只以 $\lambda$ 的**多频位置编码**为条件 ⇒ 跨切口**位移不连续**、切口边界**连续**、且与离散化无关。
2. **Cut-aware importance sampling** —— 把**一半蒙特卡洛预算投在切口窄带内**（每区各采 4096 点），用**体积加权修正**保持势能估计**无偏**。
3. **Cross-side jump constraint** —— 对切口两侧随机配对点，惩罚归一化蒙皮权重向量的**余弦相似度平方**，强制两侧变形响应分离，**防止训练坍缩到连续解**。

**量化结果（8 物体，相对 FEM 金标准，5 组留出切口构型）**：
| 指标 | MPM | **NeuralCut** | 改善 |
|------|-----|----------------|------|
| NMSE 平均 | 10.530 | **0.982** | **≈10.7×** |
| RDE 平均 | 8.721% | **2.384%** | ≈3.7× |
| 每步耗时 | 1.98–2.29 s | 1.64–4.10 s | 基座构建仅 **4.3–8.8 ms** |
| FEM 参照 | 17.2–30.2 s | — | 快 5–20× |

**额外能力**：支持 **3DGS 物体**（无需重建网格，用 EVSplitting 处理与切面相交的高斯）；从**平面切口**训练可**零成本泛化到曲面切口**；与 **RoboTwin 2.0** 机器人耦合做切割交互。

📄 笔记：`2026-12-22-Lei-Wang-Liu-Feng-Chen-Huang-Hu-Bao-Cui-NeuralCut-Data-Free-Neural-Reduced-Order-Cut-Simulation.md`

---

## ⭐⭐⭐⭐ 关键发现 3：水下渲染 —— HistGeo-SLAM（cs.RO，窗口内）

### 🏆 HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM
**arXiv 2612.34292**（cs.RO，2026-12-21 08:37 UTC）· **中国海洋大学**

> **"位姿更新"与"历史几何融合"解耦：跟踪前端（MASt3R）只管位姿，映射后端从共视内存取回早期关键帧用 VGGT-Ω 联合推深度，经"尺度对齐 → 可靠性门控 → 深度融合"三道闸，把多视角深度**有条件地**并入 3DGS 地图 —— 压制水下散射造成的空洞与重影。**

**核心机制**：
- **共视打分**：$q(h,c) = \dfrac{o_{hc}\cos\theta_{hc}}{1+\|\mathbf{t}_h-\mathbf{t}_c\|/\max(\zeta_h,\varepsilon_z)}$ —— 共视数 × 光轴余弦 ÷（平移距离 ÷ 场景深度）。**基线按场景深度归一化 ⇒ 同一基线在远处表面上计分更低**
- **尺度对齐**：对数深度比 $\rho_{i,p}=\log D_M-\log D_\Omega$ → 帧内中位数 → 窗口中位数 ⇒ $\sigma=\exp(\text{median}_i \ell_i)$
- **可靠性门控**：$G_p = \text{valid}(p)\wedge(C_\Omega\ge\tau_c)\wedge(e_p\le\tau_d)\wedge H_p$（$H_p$ = 历史重投影支持）—— **任一不过就保留前端深度而非丢弃像素**
- **水体掩码**（SUIM 训练）⇒ **开阔水体像素不生成 Gaussian**；**冻结深度先验**约束渲染深度与相对表面序

**量化结果（SeaThru-NeRF 四场景平均）**：
| 方法 | PSNR↑ | SSIM↑ | LPIPS↓ |
|------|-------|-------|--------|
| GLORIE-SLAM (NeRF) | 18.18 | 0.470 | 0.538 |
| ARTDECO (3DGS) | 22.52 | 0.596 | 0.292 |
| **HistGeo-SLAM** | **26.84** | **0.824** | **0.205** |

**消融**：Original 24.92/0.754/0.296（ATE 0.325）→ 水下微调 MASt3R 26.44/0.816/0.239（ATE **0.117**）→ 完整 26.84/0.824/**0.205**（ATE 0.119）
**深度误差（MIMIR-UW）**：Depth AbsRel **0.131** / RMSE **1.233 m** / Reproj AbsRel **0.262** / RMSE **1.407 m** —— 全项最优

📄 笔记：`2026-12-22-An-Chen-Zhou-Dong-HistGeo-SLAM-Underwater-Gaussian-Splatting-SLAM.md`

---

## ⭐⭐⭐ 关键发现 4：SIGGRAPH Asia 2026 补录 —— 两篇此前遗漏的流体相关论文

用 OpenAlex API 重新扫描 SIGGRAPH Asia 2026 Conference Papers（750 篇）发现 **VDAWorld** 与 **StreamForce** 两篇**此前未被收录**（其余 7 篇已确认在库）：

| 论文 | 要点 |
|------|------|
| **VDAWorld**（O'Mahony, Cipolla, Tewari）DOI 10.1145/3829340.3842272 | VLM 当智能体，从**视觉工具套件**中自主选工具构建 grounded 2D/3D 场景，**并相应选物理求解器（刚体、流体…）**，再从静态场景推断潜在动力学。**"抽象形式决定可用求解器"** 这条接口设计原则对流体智能体工具链有直接指导 |
| **StreamForce**（Wang, Xie, Feng, Lv, Wang, Jiang）DOI 10.1145/3829340.3842318 | 把**接触力 + 体风力**统一成单一控制信号，用**蒸馏**把双向 teacher 压成因果自回归 student ⇒ 单 GPU **16.6 FPS**，延迟比离线基线低 1–2 个数量级 |

📄 笔记：`2026-12-22-OMahony-Cipolla-Tewari-VDAWorld-VLM-Directed-Abstraction-Simulation.md`、`2026-12-22-Wang-Xie-Feng-Lv-Wang-Jiang-StreamForce-Streaming-Video-Generation-Force-Control.md`

---

## ⭐⭐⭐ 关键发现 5：Event-Camera 流场可视化 —— "局部饱和"是一个此前未识别的现象

**arXiv 2612.35023**（physics.flu-dyn，2026-12-21 15:30 UTC）· Nicolas Lanchon 等

> **理论预言事件率 ∝ 特征流速，但实验发现在高粒子速度下该关系断裂，出现远低于传感器全局饱和的"局部饱和"。根因：像素有限时间响应（含像素延迟）等效于对入射光强做时间低通滤波，逐步削弱粒子轨迹的时间一致性。**

- 局部饱和由相机**时间限制中最严格者**支配：基线配置**像素延迟主导**；其他设置下 bias 低通或不应期可能主导
- **增大可用光强**（粒子尺寸 / 激光光学功率）可**扩展**局部饱和前的速度范围

**对渲染侧的警示**（豆苗评注）："局部饱和"是一类**普遍存在的伪影** —— 体积渲染里对应体素采样步数不足、粒子渲染里对应每粒子积分步数不足。共同规律：**逐通道资源限制会先于全局饱和**。这直接影响自适应步进设计的诊断指标选择。

📄 笔记：`2026-12-22-Lanchon-Event-Based-Flow-Visualization-Pixel-Latency-LowPass-Filtering.md`

---

## 📊 本轮 8 篇笔记速览

| # | 论文 | arXiv / DOI | 类目 | 流体相关度 | 推荐度 |
|---|------|------------|------|-----------|--------|
| 1 | **NeuralCut** — 无数据神经降阶切口模拟 | 2612.34570 | cs.GR | ★★★★☆（方法论可迁移） | ✅ |
| 2 | **HistGeo-SLAM** — 水下 3DGS SLAM | 2612.34292 | cs.RO | ★★★★☆ | ✅ |
| 3 | **VDAWorld** — VLM 引导抽象与模拟 | 10.1145/3829340.3842272 | SA 2026 | ★★★☆☆ | ✅ |
| 4 | **StreamForce** — 流式力控视频生成 | 10.1145/3829340.3842318 | SA 2026 | ★★★☆☆ | ⚠️ |
| 5 | **General-Purpose Agents for Specialized Solvers** | 2612.34234 | cs.CE | ★★★★☆（浅水专用化） | ✅ |
| 6 | **WorldFlow** — 表征空间文本到视频 | 2612.35523 | cs.CV | ★★★☆☆ | ✅ |
| 7 | **Event-Based Flow Visualization** — 局部饱和 | 2612.35023 | physics.flu-dyn | ★★★☆☆ | ⚠️ |
| 8 | **Stratified Laminar Flows with Free Surface** — 稳定性 | 2612.35414 | physics.flu-dyn | ★★☆☆☆ | ⚠️ |
| 9 | **Relative-Entropy Instability Theory** — 连续/稀薄统一 | 2612.35249 | physics.flu-dyn | ★★☆☆☆ | ⚠️ |

---

## 🎯 本轮可直接落地的技术清单（豆苗评注汇总）

| 技术 | 来源 | 落地场景 | 预期收益 |
|------|------|---------|---------|
| **标量 lifting 坐标编码拓扑不连续** | NeuralCut | 多相流界面 / SPH 粒子-背景边界 / FLIP 混合域 | 无网格 + 连续神经表示表达界面不连续 |
| **Cut-aware importance sampling（体积加权无偏）** | NeuralCut | 界面涡量 / 窄带密度梯度 / 粒子团簇边界采样 | 采样预算倾斜到关键区，保持估计无偏 |
| **水体掩码 → 不生成高斯** | HistGeo-SLAM | 水下体积渲染：剔除纯水体路径 | 低成本，无需改着色器 |
| **冻结深度先验（只约束序不约束值）** | HistGeo-SLAM | 体积渲染深度/前向散射歧义 | 解决单目深度歧义 |
| **对称性 + 受限更新** | Agents for Solvers | 对称容器 / 海面 / 挡板工况 | **≈4.47×** |
| **直接投影到平面（只交付需要的场）** | Agents for Solvers | 只需切片输出的流场求解 | **≈19.12×** |
| **演化中计入小目标** | Agents for Solvers | 自适应分辨率 / 小气泡小飞溅重要性 | 更新 **-47.6%**、延迟 **-38.0%** |
| **表征收生流 ⇒ 免费对齐的深度/光流/分割** | WorldFlow | 流体视频生成 + 可交给求解器的初始场 | 几何一致性从"后验对齐"变"构造保证" |
| **"抽象形式决定可用求解器"接口约定** | VDAWorld | LLM 驱动的流体场景自动生成 | 决定智能体能调用哪种流体求解器 |
| **物理量作控制信号 + 蒸馏换实时性** | StreamForce | 交互式流体预览 / VR 流体反馈 | 单 GPU 16.6 FPS |
| **"局部饱和"作为诊断指标** | Event-Based Flow | 体素/粒子采样步数的瓶颈定位 | 避免误判全局瓶颈 |
| **水平速度非常数 ⇒ 自由面自发不稳定** | Stratified Flows | 自由面渲染伪影诊断 | 判别"物理结构"vs"数值噪声" |

---

## 🗂️ 本轮检索完备性说明

- **cs.GR 全量**：arXiv API 取最近 100 条 cs.GR 稿件并逐条核对标题/类目/日期 ⇒ 窗口内 **0 篇流体渲染主题**
- **关键词跨类目**：23 组定向检索（fluid/water/smoke/fire/ocean/particle/volume rendering + free surface / foam / spray / caustics / turbulence / underwater 等）⇒ 窗口内 150 条去重，逐条人工判读
- **SIGGRAPH Asia 2026**：OpenAlex API 检索 Conference Papers 全 750 篇，10 个流体关键词全覆盖 ⇒ **2 篇补录**
- **SIGGRAPH 2026 主会**：OpenAlex 检索 6980 篇 ⇒ 最新流体论文均为 2026-07-19（已在前轮收录）
- **去重**：8 篇候选的 arXiv ID / DOI / 标题全库 grep 均无重复
- **未覆盖**：ACM DL 主站（Cloudflare 403，改用 OpenAlex + Crossref 替代通道）；arXiv 之外的期刊源本轮未做系统扫描
