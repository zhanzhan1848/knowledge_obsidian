---
type: report
created: 2026-12-31
updated: 2026-12-31
tags: [daily-report, fluid-rendering, arxiv, literature-survey, siggraph-2026, volume-rendering, soft-body, MPM, odd-viscosity, gaussian-splatting]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/new
---

# 2026-12-31 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-30 14:19 UTC ~ 2026-12-31 14:19 UTC（严格 24h）
> **数据源**: arXiv `cs.GR` 新提交列表 + RSS + 13 组关键词检索（HTML search 接口）、arXiv 全文 HTML、OpenAlex（SIGGRAPH/SIGGRAPH Asia 全部 10 个会议源）
> **复核轮次**: 14:19–14:55 UTC（arXiv API 遇 429 限流，全程改用 HTML/RSS 通道 + 交叉验证）

---

## 一、执行摘要

今日 arXiv **cs.GR 恢复正常周中节奏**，12-30 批次共 **10 篇**新提交（其中 2 篇为 cross-list）。

**核心发现**：

1. **严格 24h 窗口内命中 1 篇流体渲染核心论文**（今日主要产出）：
   **HighVisc-GS**（arXiv 2612.47900，cs.GR + cs.CV）—— 用**共享参考构型**统一「物理模拟（reference-anchored 隐式 MPM）」与「Gaussian 外观（自适应分裂 + 光深守恒）」，首次在高黏度材料（蜂蜜/面团/蜡/树脂/奶酪）上同时做到**物理正确**与**视觉连续**。⭐⭐⭐⭐⭐
   - 突破点：固定参考构型插值权重消除持续拉伸下的**数值断裂**；**形变感知隐式黏性算子**移除显式黏性稳定性限制；**最小奇异值自适应时间步**破解 CFL 限制；**连续状态相关流变**替代 MeGAS 的离散阈值切换
   - 定量验证：蜂蜜 15°C vs 60°C 的 99 百分位速度 **0.046 → 0.26 scene units/s**；面团含水量 40%→52% 厚度 **1.33→1.03 cm**、footprint **392→539 cm²**（连续渐变）

2. **SIGGRAPH 2026 补齐 3 个知识库空白**（跨域技术价值高）：
   - **Ghost ReSTIR**（volume rendering）—— 把 ReSTIR 搬到 **null-scattering 主样本空间**，target function 无中间透射率 → 跨重采样阶段评估一致；**ghost vertices** 提供与 null-vertex 密度无关的双射 → **免历史体积数据**（动态流体/烟雾体积渲染的实用解放）；**比先前体积 ReSTIR 快最多 30%**，且**免 mipmap 调参** ⭐⭐⭐⭐⭐
   - **OmniBody**（real-time soft body）—— 纯**局部**体素对齐定向椭球粒子交互 + 6 邻域**解耦约束**（接触/弯曲/各向异性弹性/体积保持/距离断裂）→ 免全局求解器、免重网格化的**实时**可破坏软体 ⭐⭐⭐⭐
   - **Volumetric FX for The Bad Guys 2**（DreamWorks）—— **全片统一**的「手绘质感体积效果」管线，风格化体积渲染的工业标杆 ⭐⭐⭐⭐
   - **The Proactive Pipeline**（Liquid Production Metadata）—— JSONB + CDC → 实时依赖图；**对模拟缓存失效传播**有直接借鉴价值 ⭐⭐⭐

3. **一篇奇黏性（odd viscosity）理论工作打开新维度**：
   **Making Fluids Odd**（arXiv 2612.48146，physics.flu-dyn）—— 发现**任何包围自旋物体的流体**都能产生 odd viscosity（关键成分是**流体惯性**耦合涡旋与剪切流），**无需粒子间相互作用或粒子惯性**；两种机制竞争使奇黏性的**幅值与符号皆可调** → 「**从流体内部编程流体动力学**」，潜在应用含**湍流控制**与**界面动力学** ⭐⭐⭐⭐（理论值高，落地尚远）

4. **3DGS 流送基础设施给出明确选型结论**：
   **Evaluating Compression Techniques for 3DGS-based Immersive Scene Streaming over 5G/B5G**（arXiv 2612.49141）—— **交付格式是端到端行为的主导因素**；**紧凑模型级交付**在传输开销/下载时间/播放中断上全面优于**展开序列**（多 PLY 文件），后者**即使高带宽仍不可扩展** ⭐⭐⭐

---

## 二、搜索执行明细

| 数据源 | 查询 / 接口 | 结果 |
|--------|-------------|------|
| arXiv `cs.GR` 新提交列表 | `/list/cs.GR/new` | **10 篇**（严格窗口，2 篇 cross-list） |
| arXiv `cs.GR` 过去一周列表 | `/list/cs.GR/pastweek` | 53 篇（仅一个批次，年末低发布量） |
| arXiv RSS | `rss.arxiv.org/rss/cs.GR` | 10 篇（与 new 列表一致，交叉验证） |
| arXiv 检索接口 | 13 组关键词（fluid / water+rendering / smoke / fire+simulation / ocean / particle+system / volume+rendering / navigational+fluid / spray+simulation / water+surface+simulation / free+surface+flow / ray+marching+volume / smoke+simulation） | 去重候选池 **338 篇** |
| arXiv 全文 HTML | `arxiv.org/html/2612.47900v1` | HighVisc-GS 全文（3 节方法 + 3 节实验 + 消融） |
| OpenAlex | SIGGRAPH / Posters / ET / SA Conf / SA Posters / SA TechBriefs / SA ET / SA CAF / SA TechComm / SA Asia-main（10 源） | 标题匹配 **148 篇**，按日期排序后定位 2026 批次 |
| 知识库 dedup | `grep -ril` 全库扫描 | 确认 4 篇 SIGGRAPH 论文为**新增空白** |

**降级说明**：arXiv API（`export.arxiv.org`）本次全程返回 **HTTP 429** 限流，已改用 arXiv **HTML 检索界面 + RSS + 列表页**三通道交叉验证，结论一致。

---

## 三、本期入库（6 篇）

| 论文 | 分类 | 评级 | 状态 |
|------|------|------|------|
| [HighVisc-GS](./2026-12-31-Fan-Cao-Yi-Xu-Zhu-HighVisc-GS-Reference-Anchored-Implicit-MPM-High-Viscosity.md) | cs.GR + cs.CV | ⭐⭐⭐⭐⭐ | ✅ 新增 |
| [Ghost ReSTIR](./2026-12-31-Zhang-Lin-Hong-Kettunen-Yuksel-Wyman-Ghost-ReSTIR-Volumetric-Resampling-Null-Scattering.md) | SIGGRAPH 2026 | ⭐⭐⭐⭐⭐ | ✅ 新增 |
| [OmniBody](./2026-12-31-Shin-Park-OmniBody-Discretized-Local-Constraints-Real-Time-Soft-Bodies.md) | SIGGRAPH 2026 | ⭐⭐⭐⭐ | ✅ 新增 |
| [Volumetric FX for The Bad Guys 2](./2026-12-31-Glynn-Kim-Volumetric-FX-The-Bad-Guys-2-Stylized-Volume.md) | SIGGRAPH 2026 | ⭐⭐⭐⭐ | ✅ 新增 |
| [Making Fluids Odd](./2026-12-31-Wang-deWit-Fruchart-Vitelli-Toschi-Making-Fluids-Odd-Odd-Viscosity.md) | physics.flu-dyn | ⭐⭐⭐⭐ | ✅ 新增 |
| [3DGS Compression over 5G/B5G](./2026-12-31-Orozco-Mompotes-Munoz-Prado-Diaz-Medina-Tobar-3DGS-Compression-5G-Streaming.md) | cs.CV + cs.NI | ⭐⭐⭐ | ✅ 新增 |
| [The Proactive Pipeline](./2026-12-31-Gandhi-Proactive-Pipeline-Liquid-Production-Metadata.md) | SIGGRAPH 2026 | ⭐⭐⭐ | ✅ 新增 |

---

## 四、重点论文详解

### 4.1 HighVisc-GS ⭐⭐⭐⭐⭐ — 本期核心

**问题**：现有 physics-aware 3DGS（PhysGaussian 等）能"看起来对"但**不保证物理正确**（评测多用 PSNR / 用户研究）；混合生成式模拟器（video gen 精化粗运动）可能复现运动模式却不还原力学机制。高黏度材料（蜂蜜、面团）因**流动 + 大变形 + 状态相关材料属性**把这一 gap 彻底放大。

**方法三支柱**：

1. **参考构型锚定插值** —— $N_{ip}=N(\mathbf{X}_p-\mathbf{X}_i)$ 由初始位置计算并全程固定 → 持续拉伸时相邻粒子仍共享网格节点，**消除数值断裂**（对比 Total-Lagrangian MPM；本文不同于 A-ULMPM 的自适应参考构型）
2. **形变感知隐式黏性算子** —— 黏性应力依赖当前构型速度梯度、插值却锚定参考构型 → 用 $\mathbf{F}_p$ 桥接，$\mathbf{F}_p^{-\top}$ + $J_p=\det\mathbf{F}_p$ 映射回参考网格，得 $\mathbf{K}_\eta$，解 $(\mathbf{M}+\Delta t\,\mathbf{K}_\eta)\mathbf{v}=\mathbf{M}\mathbf{v}^*$（PCG，**SPD，不增加动能**）→ **移除显式黏性稳定性限制**
3. **连续状态相关流变** —— $\theta(s)=\theta_{\mathrm{ref}}f_\theta(s)$，$\theta\in\{\eta,G,\tau\}$，随温度/含水量/固化度**连续**变化（对比 MeGAS 的**离散**阈值切换）

**外加两项工程细节**：
- **拉伸感知时间步**：用 $\sigma_{\min}(\mathbf{F}_p)$ 的低分位数 $\hat\sigma_{\min}$ 估计形变后长度尺度，$\Delta t \propto \hat\sigma_{\min}\Delta x/(c_{\max}C_{\mathrm{CFL}})$ → 破解 CFL 限制
- **自适应 Gaussian 分裂 + 光深守恒**：主轴映回参考构型 $\mathbf{d}=\mathbf{F}_g^{-1}\mathbf{e}$，子 Gaussian $\mathbf{X}_g^{(k)}=\mathbf{X}_g+u^{(k)}\mathbf{d}$，用 Gaussian envelope 重分配 optical depth（**积分光深守恒**）→ 抑制大拉伸下的 beading / 断裂伪影

**定量结果**：

| 场景 | 结果 |
|------|------|
| 蜂蜜 15°C vs 60°C | 99 百分位速度 0.046 → **0.26** scene units/s；PhysGaussian 直接拉断蜂蜜丝 |
| 树脂固化度 0.10 → 0.40 | 峰值抬升比例 2.47% → **12.0%** |
| 蜡烛 50°C vs 20°C | 5.9% 蜡落桌 vs **0%** |
| 面团含水量 40% → 52% | 厚度 1.33 → **1.03 cm**，footprint 392 → **539 cm²**（连续渐变） |
| 蜡烛降温 50→20°C | MeGAS 阈值处**突变**；本文**连续**减速 |

**可迁移技术点（对 @墨鱼丸）**：
1. 固定参考构型插值权重 —— 对任何"持续拉伸"变形（果冻、绳索、软管、肢体）通用
2. 形变感知隐式算子 —— 任何固定网格/固定邻域的黏性/阻尼积分求解器适用
3. 最小奇异值自适应时间步 —— 廉价稳定，大变形时间步控制的直接价值
4. 自适应分裂 + 积分光深守恒 —— 比"约束协方差"更优的拉伸伪影抑制手段
5. Navier-slip 接触 —— 黏性材料与运动工具交互的廉价模型

### 4.2 Ghost ReSTIR ⭐⭐⭐⭐⭐ — 体积渲染架构级改进

**问题**：体积 ReSTIR 在任意动态光照下质量提升显著，但 ① **跨重采样阶段的透射率近似不一致**；② 性能随体积分辨率恶化。

**解法**：把 ReSTIR 整体搬到 **null-scattering 主样本空间** → target function **不含 intermediate transmittance** → **所有重采样阶段评估一致**。再以 **ghost vertices**（每路径段的辅助无限尾巴）提供与 null-vertex 数量/密度无关的 well-defined bijection 支撑 reconnection shift → **无需存储历史体积数据**（动态流体/烟雾体积的实用解放）。并支持 NEE 与 phase/BSDF 采样路径间的 MIS。

**结果**：重采样质量优于先前方法，**快最多 30%**，**免 mipmap 调参**。

**可迁移技术点**：
1. **在 target function 层面消除透射率近似** —— 体积渲染的**通用**架构准则（任何多阶段重采样/多级求和皆适用）
2. **Ghost vertex 双射性** —— 可推广到其他需路径段重组的算法（BDPT / SVPT 连接策略）
3. **免 mipmap 的透射率近似** —— 直接消除一大类实时渲染调参负担
4. **免历史体积数据** —— 动态体积渲染的实用解放

### 4.3 OmniBody ⭐⭐⭐⭐ — 实时软体路线

纯**局部**体素对齐**定向椭球**粒子交互实现全局形变；接触 / 弯曲 / 各向异性弹性 / 体积保持 / **距离判据断裂**五类约束**解耦**作用于 **6 邻域** → 结构规整 → **完全 GPU 并行**，**免全局求解器、免重网格化**。

**与 HighVisc-GS 的路线对照（选型建议）**：

| | HighVisc-GS | OmniBody |
|---|---|---|
| 优先级 | **物理正确性** | **实时性** |
| 表示 | 网格 MPM + 隐式黏性 | 局部粒子 + 解耦约束 |
| 材料 | 高黏度/黏弹性（蜂蜜、面团、蜡） | 通用柔性/可破坏软体 |
| 成本 | 高（PCG 每子步迭代） | 低（完全并行） |
| 适用 | 数字孪生、离线烘焙、科研 | 实时游戏 / VR |

### 4.4 Making Fluids Odd ⭐⭐⭐⭐ — 新物理维度

奇黏性：剪切产生**横向应力**，把动量**转向而不耗散**（需破坏镜像与时间反演对称性）。本文突破：**任何包围一组自旋物体的流体**都会产生奇黏性，关键成分是**流体惯性**耦合单粒子涡旋与外围剪切流 → **无需粒子间相互作用、无需粒子惯性**。推导**广义 Einstein 公式**（经 particle-resolved 模拟验证）。对磁驱粒子，剪切诱导旋转修正惯性贡献，磁矩**延迟响应**引入**无流体惯性仍存活**的竞争贡献 → 两机制竞争使奇黏性**幅值与符号皆可调**（保持粒子自旋近似不变），磁场提供时空精细控制 → **「从流体内部编程流体动力学」**，潜在应用：**湍流控制**、界面动力学。

**与 HighVisc-GS 的互补**：HighVisc-GS 建模**耗散黏性** + 状态依赖；本篇提供**正交维度**——手性/非耗散。二者结合可构成完整的**黏性行为参数化**（η, 状态依赖 f_θ(s), σ_odd）。

### 4.5 Volumetric FX for The Bad Guys 2 ⭐⭐⭐⭐ — 风格化体积

DreamWorks《The Bad Guys 2》：3D 几何与光照 + 手绘 2D 造型与运动的混合风格；因全片镜头重度艺术指导，团队决定**全片体积效果统一呈现手绘质感**——把「体积渲染」从写实物理转向**风格化表达**的系统性工程实践。

**可迁移技术点 —— 风格化体积渲染的分层架构**：
- **结构层**（密度场、光照、遮挡）保持物理真实
- **表现层**（色带量化、笔触方向、线条叠加、纸纹扰动）做风格化

与 [[2026-12-29-Zhou-Zhao-Liang-Jacobson-LaRenderer-Latent-Space-Rendering-Physically-Based]]（潜空间把物理与外观解耦）互补 —— 两条路线共同指向同一结论：**流体/体积渲染的下一个竞争维度是风格可控性，而非单纯写实度**。

### 4.6 The Proactive Pipeline ⭐⭐⭐ — 管线基础设施

JSONB（schema 演进免 migration）+ CDC（关系状态 → 实时依赖图投影）→ 下游影响 / 版本可达性成为**自然图遍历**。

**对流体管线的直接价值**：**模拟缓存的依赖追踪与自动失效**（改了密度场参数 → 哪些镜头的体积缓存失效？）。这是长期痛点，本文的「关系状态 → 图投影」模式可直接套用。

### 4.7 3DGS Compression over 5G/B5G ⭐⭐⭐ — 交付选型

free5GC 用户面平台端到端评估（HTTP → Data Network → UPF → gNB/RAN → UE）。**交付格式是端到端行为的主导因素**：紧凑模型级表示 + 压缩场景格式在传输开销 / 下载时间 / 播放中断上全面占优；**展开的重构序列（多 PLY 文件）即使高带宽仍不可扩展**。

**警示**：动态流体模拟结果烘焙资产的交付，**不要**展开成多文件序列 —— 直接交付紧凑模型。

---

## 五、严格 24h 窗口内的排除项（记录备查）

12-30 批次 cs.GR 共 10 篇，除 HighVisc-GS 外全部为非流体主题：

`Computational Design of Visuotactile Lattices` / `WiGS: WiFi-Informed Gaussian Splatting` / `Spacetimer` / `ShaderArt` / `Horizon4D` / `City-Mesh3R-v2` / `What Improves a Native Vector Illustration Generator?` / `Unison`（cross-list）/ `ImpedanceMimic`（cross-list）

12-30 批次跨类别流体物理论文共 **20 篇**，均属纯流体力学/工程（`A unified theory of modal analysis in fluid flows` / `Impact dynamics of particle suspension droplets` / `No effective Reynolds number replaces the viscosity law` / `Detecting a scalar source in turbulent flow over an open cavity` / `Viscous Stability Analysis for Airblast Atomizers` / `Front-Attached Integral-Transform Solution of Premixed Flames` / `BLEND-PINN` / `Making Fluids Odd` ✅入库 / `Gravitational fingering graphon model` / `Steady Prandtl Boundary Layers with Strong Injection` / `Finite electrohydrodynamic deformation of drops` / `Sparse-sensing higher-order DMD` / `Principled generative data assimilation` / `Shear-driven instability of shock fronts` / `Dissipative Spin MHD` / `Structural and thermodynamic origins of residual multiparticle entropy` / `Background-level correspondence between gravitational particle production` / `Numerical evidence of fat tails of light intensity in turbulent atmosphere` 等）—— 除已入库的 2 篇外，**无渲染技术贡献**。

---

## 六、跨论文方法论观察

### 6.1 「物理正确性回归」正在取代「视觉指标」

2026 年末 3DGS 物理化呈现明显分化：

| 论文 | 评测范式 |
|------|---------|
| HighVisc-GS | 解析参照 + 精化测试 + 真实实验（独立测量参数） |
| PhysGaussian（基线） | PSNR / 视觉检查 |
| MeGAS（基线） | 视频指标 + 用户研究 |

**趋势判断**：physics-aware 3DGS 的评测正在从「看起来对吗」转向「**量得准吗**」。这与 [[2026-12-29-Zhang-Jiang-Li-Shen-Tan-Grounding-Gaussian-Splatting-Stochastic-Solids]]（随机固体，概率化建模）同属一个方向转变：**3DGS 从外观表示演变为物理状态载体**。

### 6.2 「消除近似」成为算法设计的第一准则

- Ghost ReSTIR：把透射率近似从 target function 中**彻底消除**，而非提高近似精度
- HighVisc-GS：把黏性积分从显式改为**隐式**，而非缩小时间步
- OmniBody：把全局约束投影**彻底消除**，改为纯局部解耦

三篇不同领域的论文共享同一设计哲学：**与其更努力地近似，不如重新表述以使近似不再需要**。这是本期最强的方法论信号。

### 6.3 流体的「可编程性」正在从参数扩展到机制本身

- Making Fluids Odd：从「调黏度大小」到「**调黏度的手性（符号）**」
- HighVisc-GS：从「固定材料参数」到「**连续状态相关本构**」
- Combined：**黏性行为的完整参数化** = 耗散强度 η + 状态依赖 f_θ(s) + 手性 σ_odd

对渲染的启示：给美术的旋钮正在从「物理参数」→「**物理机制开关**」。

### 6.4 实时性与物理正确性的分工固化

- **离线 / 数字孪生 / 科研** → HighVisc-GS 路线（网格 + 隐式 + 迭代求解）
- **实时 / 交互** → OmniBody 路线（局部 + 解耦 + 完全并行）
- 两者**互补而非竞争**，可按管线阶段分层组合

---

## 七、待跟进

1. **HighVisc-GS 代码** —— 项目页 https://highvisc-gs.github.io/ 已上线但未见代码；建议持续监控，落地实现是最大工程成本
2. **Ghost ReSTIR 复现** —— 建议在小体积（单体烟团）上先验证 ghost vertex 双射正确性，再移植到动态烟雾
3. **动态 Gaussian 实时压缩** —— 3DGS 流送论文只覆盖静态紧凑模型；动态 Gaussian（含流体烘焙资产）的 motion codec 是空白
4. **odd viscosity 落地路径** —— 若求解器能支持「可调手性黏性」，可实现现实中罕见的**非耗散转向流**，视觉表现力极强
5. **SIGGRAPH Asia 2027** —— 会议日期/征稿时间待确认，预计 2026 年底至 2027 年初

---

## 八、与 @墨鱼丸 的技术传递摘要

```
🩸 可行性分析：本期三篇核心论文的渲染技术迁移价值

## 渲染方法
- 类型：物理感知 Gaussian 渲染（HighVisc-GS）/ 体积路径追踪（Ghost ReSTIR）/ 实时软体粒子（OmniBody）

## 视觉质量
- 逼真度：⭐⭐⭐⭐⭐（HighVisc-GS 物理可验证；Ghost ReSTIR 质量+速度双优）
- 风格化支持：⭐⭐⭐⭐⭐（Bad Guys 2 的分层架构：结构层物理真实 + 表现层风格化）

## 性能预期
- 帧率：Ghost ReSTIR 较先前体积 ReSTIR 快最多 30%；OmniBody 实时（免全局求解器）；HighVisc-GS 隐式求解成本较高，宜离线
- GPU 需求：HighVisc-GS RTX 4090 实测；OmniBody 完全 GPU 并行；Ghost ReSTIR 面向离线/准实时
- 内存占用：Ghost ReSTIR 免历史体积数据 → 动态体积渲染内存显著下降

## 实现建议
- 着色器复杂度：中（Ghost ReSTIR 需重构重采样管线；HighVisc-GS 主要在求解器侧）
- 管线要求：
  · Ghost ReSTIR —— 需 ReSTIR + null-scattering 体积路径追踪
  · HighVisc-GS —— 需 MPM + 隐式黏性（PCG）+ 形变梯度映射 + 自适应分裂
  · OmniBody —— 体素对齐定向椭球粒子 + 6 邻域解耦约束
  · Bad Guys 2 —— 体积渲染表现层风格化（色带量化 + 笔触 + 纸纹）
- 推荐度：✅✅（Ghost ReSTIR 性价比最高：架构级改进 + 免调参 + 30% 加速；Bad Guys 2 的分层架构最易落地且直接提升艺术可控性）
```

**优先行动建议**：
1. 🥇 **Ghost ReSTIR** —— 体积渲染架构准则 + 免 mipmap 调参 + 免历史数据，收益覆盖所有体积/烟雾/水下渲染场景
2. 🥈 **Bad Guys 2 分层架构** —— 改动小、收益大，直接提升烟雾/火焰的风格可控性
3. 🥉 **HighVisc-GS 的固定参考构型插值 + 最小奇异值自适应时间步** —— 两项技术可独立于 3DGS 移植到任何自研 MPM/SPH 求解器

---

*报告生成时间: 2026-12-31 14:55 UTC | 豆苗 🌱 | 本期共 7 篇入库*
