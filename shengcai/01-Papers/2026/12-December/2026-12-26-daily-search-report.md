---
type: daily-report
created: 2026-12-26
updated: 2026-12-26
tags: [daily-report, paper-search, 2026-Q4, cs.GR, ray-tracing, GPU-architecture, Gaussian-splatting, PBR, global-illumination, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
date: 2026-12-26
window: 24h (2026-12-25 14:33 UTC → 2026-12-26 14:33 UTC) + backlog backfill to 2026-12-18
---

# 每日论文搜索报告 — 2026-12-26

**执行时间**: 2026-12-26 14:33–23:00 UTC（Saturday）
**执行 Agent**: shengcai (生菜) 🥬
**搜索范围**: arXiv cs.GR（Atom API + `/list/cs.GR/new` + `/list/cs.GR/recent`）、arXiv HTML 全文、arXiv PDF、ACM DL（受阻）、SIGGRAPH Asia 2026 会议论文集（OpenAlex 通道）
**关键词**: ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching + 扩展词（splatting, neural rendering, relighting, refractive, volumetric, inverse rendering, BRDF, MIS, ReSTIR）
**产出**: **25 篇新论文笔记** + 本报告

---

## 📋 工具链状态

| 源 | 状态 | 备注 |
|----|------|------|
| arXiv Atom API | ✅ 正常 | 主数据源（**注意：必须用 HTTPS**，`http://export.arxiv.org` 返回空） |
| `arxiv.org/list/cs.GR/new` | ✅ 正常 | **Dec 25 (Friday) 批次已生成**：17 条 |
| `arxiv.org/list/cs.GR/recent` | ✅ 正常 | Dec 21–25 共 50 条 |
| arXiv HTML 全文（LaTeXML） | ✅ 正常 | 21 篇全文；公式经 `math alttext` 提取为 LaTeX |
| arXiv PDF | ✅ 正常 | 用于无 HTML 的论文（VITRO） |
| **dl.acm.org** | ❌ **HTTP 403** | Cloudflare 拦截（与前几期一致） |
| **dblp.org** | ❌ HTTP 202 | Anubis 反爬 PoW 挑战页 |
| **OpenAlex（SIGGRAPH Asia source IDs）** | ✅ **正常** | **本次关键突破**：正确语法下取回 **SIGGRAPH Asia 2026 论文集 219 篇**（Dec 100 篇） |
| **OpenAlex 全文检索** | ✅ 正常 | **补充发现 5 篇 arXiv 关键词检索漏掉的论文**（CoPaCT / Blue-Noise AO / Ampere RT Cores / SplatAdam / 3DIS） |

### ⚠️ OpenAlex 查询语法的坑（记录供后续）

前几期报告记录"SIGGRAPH Asia 检索 0 篇"。**根因是 filter 参数写错了**：

```
❌ 错误：?filter=primary_location.source.id:S7407088278&filter=from_publication_date:...
        （两个 filter 参数 → 后者被忽略 → 返回全局结果）
✅ 正确：?filter=primary_location.source.id:S7407088278,from_publication_date:...
        （逗号分隔，单个 filter 参数）
```

正确语法下，SIGGRAPH Asia 2026 的 **Conference Papers / Posters / Emerging Technologies** 三个轨道均有 Dec 2026 收录（分别 100 / 100 / 19 篇）。**此前"会议侧无新增"的判断是工具误用导致的，本期已修正。**

---

## 🕐 关于 24 小时窗口的说明

本次执行于 **2026-12-26 14:33 UTC（周六）**。arXiv 批次在 **UTC 约 20:00** 发布，因此：

- `arxiv.org/list/cs.GR/new` 显示的是 **Dec 25 (Friday)** 批次（17 条：4 新投 + 4 交叉 + 9 替换）
- **Dec 26 批次尚未生成**
- 与 12-12 期报告同类（周末批次空窗）

**应对**：本期**回溯至 Dec 18**，覆盖尚未入库的全部渲染相关论文，并对全库 **783 个已入库 arXiv ID** 做去重校验（`~/knowledge-vault/.scripts/dedup.py`）。

**去重结果**：候选池 185 篇 → **新增 138 篇** → 经相关性评分与人工筛选 → 精选 **25 篇**入库。

---

## 📊 本期新增笔记（25 篇）

### 🔴 核心渲染（高优先级）

| 日期 | 论文 | 方向 | 推荐度 |
|------|------|------|--------|
| 12-24 | **AMPS** — Adaptive Multi-Primitive Splatting | 3DGS 原语异构 / 容量效率 | ⭐⭐⭐⭐⭐ |
| 12-25 | **VITRO** — Gaussian Ray Tracing for Refractive Containers | 折射光线追踪 / 介质 / 视觉外壳 | ⭐⭐⭐⭐⭐ |
| 12-25 | **SpatialRT** — Pure-CUDA Photorealistic Embodied Simulation | 纯 CUDA 渲染引擎 / 静态-动态分离 | ⭐⭐⭐⭐⭐ |
| 12-24 | **SpectraSim** — GPU Ray-Tracing Microarchitecture | RT 硬件刻画 / 缓存层次 | ⭐⭐⭐⭐⭐ |
| 12-21 | **RTA-SMA** — RT Accelerators for Speculative Memory | GPU 架构 / 预取 | ⭐⭐⭐⭐ |
| 12-25 | **PercepTune** — Human-Perception-Guided Code Search | 渲染程序自动优化 / BO | ⭐⭐⭐⭐⭐ |
| 12-25 | **Martel** — Persistent 3D World Generator | 原生 3D 世界生成 | ⭐⭐⭐⭐⭐ |
| 12-22 | **SplatAdam** — Zero-Drift Sparse Optimization | 3DGS 优化器 / 显存 | ⭐⭐⭐⭐ |
| 12-23 | **SpecGS** — Frequency-Spatial Support Coupling | 3DGS 频率引导 / 单 GPU 城市尺度 | ⭐⭐⭐⭐ |
| 12-16 | **GaugeLock-GS** — Geometric Tolerances Certification | 几何公差 / 误差预算 | ⭐⭐⭐⭐⭐ |
| 12-08 | **Eikonal Splines** — Inverse Rendering of Refractive Media | 逆向渲染 / B 样条场 | ⭐⭐⭐⭐ |
| 12-10 | **WebSfM** — Photogrammetry in a Browser Tab | 摄影测量 / WebGPU | ⭐⭐⭐⭐ |

### 🟠 SIGGRAPH Asia 2026（会议轨道，ACM DL 受阻，基于官方摘要）

| 日期 | 论文 | 方向 | 推荐度 |
|------|------|------|--------|
| 12-01 | **ReSTIR DI** — Online-Calibrated Selective Visibility Verification | 实时 GI / 可见性验证 | ⭐⭐⭐⭐⭐ |
| 12-01 | **OctaOctree Neural Radiosity** | 神经辐射度缓存 / 光滑材质 | ⭐⭐⭐⭐ |
| 12-01 | **Shadowing-Aware PDF** of Multiple-Bounce Smith Microfacet BRDF | MIS / 微表面 BRDF | ⭐⭐⭐⭐ |
| 12-01 | **PureLight** — Learning Complex Luminaires with Light Tracing | 灯具外观 / 归一化流 | ⭐⭐⭐⭐ |
| 12-01 | **Ellipsoid Kd-trees** for 3DGS Ray Tracing | 加速结构 / 移动端 | ⭐⭐⭐⭐ |
| 12-01 | **Clustered PCA** for SH Coefficient Compression | 3DGS 压缩 | ⭐⭐⭐⭐⭐ |
| 12-01 | **GodSplat** — Parametric Volumetric Light Generation | 体积光 / 标准 3DGS 输出 | ⭐⭐⭐⭐ |

### 🟡 资产生成与仿真

| 日期 | 论文 | 方向 | 推荐度 |
|------|------|------|--------|
| 12-24 | **Controllable Biophysical Human Faces**（EGSR 2025, CGF） | 可微渲染 / 皮肤 SSS / 双 GGX | ⭐⭐⭐⭐⭐ |
| 12-23 | **From Parts to Sim**（ICLR 2027） | 仿真就绪资产 / 铰接生成 | ⭐⭐⭐⭐ |
| 12-24 | **PNEO**（ICLR 2027） | 可变形体碰撞 / 神经算子 | ⭐⭐⭐⭐ |
| 12-23 | **Generative Co-Design for Soft-Body Locomotion** | 2-complex / 程序化生成 | ⭐⭐⭐ |
| 12-19 | **StrandLift** | 实时头发仿真 / 接触修正 | ⭐⭐⭐ |
| 12-23 | **PhysFauna** | 四足动作恢复 | ⭐⭐⭐ |

> 实际创建 **25 篇**笔记（12 + 7 + 6）。全部经 arXiv 全文（HTML/PDF）或 OpenAlex 官方摘要核对，非仅标题。

---

## 🥩 本期技术趋势解读

### 主题 1：「RT 硬件终于被拆开看了」——复旦 Liao/Wang 组的三连发

本期最重要的**认知性突破**是：[[2026-12-25_SpectraSim-GPU-Ray-Tracing-Microarchitecture]] 把 NVIDIA L40 的 RT 缓存层次**逐条实测**出来了。以下结论**立即可用于 BVH 布局优化**：

| 实测结论 | 数值 | 对 BVH 布局的含义 |
|---------|------|----------------|
| **L0 只在 TPC 对内共享** | cross-TPC 驱逐效应 0.000–0.001 | **跨 SM 对的空间局部性完全浪费 L0** → BVH 划分必须在 SM 对粒度上做 |
| **L0 miss 分裂到两个 L1** | 分裂系数 1.003–1.018× | **TLAS 应尽量小**，让一次访问只触一条 root line |
| **替换策略是顺时针 Ring-NMRU** | 命中最大延迟 victim 列 24/30（LRU 仅 4/2） | 遍历访问模式是**环状**的（父节点被子节点反复访问）→ Ring 远优于 LRU |
| **L1 路由是 7 位 VA XOR** | 掩码位 {7,10,11,12,16,21,26} | 命中翻转延迟 440–548 cycles；其余位停在 22–89 噪声底 |
| **候选按 3 的倍数分组投递** | `3⌈j/3⌉` | **shader 侧候选处理必须按 3 的倍数分支**，否则有 tail effect |
| **近命中后 16 个远端候选仍到达 shader** | — | **着色器不能假设候选已完全按距离排序** |

配合 [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]]（已入库）的实测：

| CoPaCT 结论 | 数值 |
|------------|------|
| GM kernel 加速 vs B0（demand-only） | **2.26×** |
| vs TTP（堆栈预取） | **1.51×** |
| **单射线残留导致的 warp 访存等待占比** | **49.9%**（Downward + Leaf 两类占总等待 **43.8%**） |
| 包共享节省 BLAS 存储 | **27.3%** |

> **方法学突破**：SpectraSim 的"**模型引导反向工程**"——先用可执行时序模型 `M₀`，再用"竞争模型预测行为不同"来设计**成对探针**；每次模型修订必须**同时解释新观测与此前全部观测**，最后冻结模型独立验证。
> **验证严谨度**：7 位 XOR 掩码在所有 TPC 上对 **64/64 held-out line 分类正确**（r = −0.981 ~ −0.986）；**leave-one-bit-out 消融**去掉任一活跃位则塌到 29–35/64（近随机）。

---

### 主题 2：「3DGS 效率优化已经形成可叠加的三层路线」

本期三篇 3DGS 效率论文 + 既有笔记，构成了一个**作用在不同层面的完整压缩/加速栈**：

| 层 | 论文 | 机制 | 收益 | 实施成本 |
|----|------|------|------|---------|
| **表示层** | [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] | SH(48) → Spherical Beta(15)，Gaussian→Beta 原语路由 | 参数 **59 → 27**（**−55%**）；内存 −53% | **高**（需改 CUDA 内核） |
| **编码层** | [[2026-12-26_Clustered-PCA-SH-Compression-3DGS]] | 全局 PCA → **聚类 PCA** | 同等体积 **+1.5 dB**；同等质量 **−28.5%** | **低**（加一层 k-means） |
| **训练层** | [[2026-12-25_SplatAdam-Zero-Drift-Sparse-Optimization]] | Adam 动量漂移 → **平衡坐标** | 训练 **−31.6%**；显存 **−20.3%**；状态 **472 → 284/188 B** | **中**（需改渲染器读坐标） |
| **容量分配层** | [[2026-12-25_SpecGS-Frequency-Spatial-Support-Coupling]] | DoG 频率证据 → 支撑调节 + 致密化优先级 | **+0.47 dB**，显存/吞吐**几乎零开销** | **中** |

**AMPS 的关键洞见**——它把"3DGS 贵"的原因定位得极准：
> "existing methods commit to a single primitive type uniformly across the scene, **paying its representational cost everywhere regardless of whether local content warrants it**."

**AMPS 的路由信号极具复用价值**：`f_spec`（镜面残差，来自预训练内在分解网络）与 `f_far`（深度）不仅用于选类型，**还可用于任何"逐 primitive 自适应"机制**（自适应致密化强度、自适应 SH 精度分配）。

---

### 主题 3：「精确物理建模本身就是最强的先验」——VITRO 的方法论

[[2026-12-25_VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] 是本期**方法论价值最高**的论文之一。它的消融表把整个逻辑链条摊开了：

| 设置 | CD-L1 ↓ | F1 ↑ | PSNR_obj ↑ | haze ↓ |
|------|---------|------|------------|--------|
| 3DGRT（无折射） | 0.1053 | 0.120 | 9.73 | 0.240 |
| **+ 折射系统** | **0.0069** | 0.943 | 22.11 | 0.296 |
| + RVH | 0.0063 | 0.958 | **27.55** | 0.193 |
| + Ref-IDU | **0.0056** | **0.964** | 27.18 | **0.106** |

**三条可迁移的结论**：

1. **折射系统把 CD 从 0.1053 降到 0.0069（15×）**，但**同时让雾霾从 0.240 升到 0.296** —— 这正说明**正确的顺序是"先保证前向物理正确，再处理欠观测区域"**，而不是一上来就用生成模型填洞。

2. **"外壳用作训练约束而非输出形状"是一个范式修正**。对比数据极具说服力：
   - coding agent（沿折射光线雕刻外壳 + 照片上色）：**4.96 mm** —— 外壳**无法生长雾霾**，但也**无法雕刻凹陷**（腿粘连、缝隙填平）
   - VITRO 无先验（只有折射）：**4.96 mm** —— 有雾霾遮蔽
   - **VITRO + RVH（约束训练）：2.24 mm** —— 兼得两者之长，比 agent 低 **40%+**
   - **VITRO + RVH + Ref-IDU：1.96 mm** —— **减半**最佳基线

3. **3DGRT 对光线没有梯度 → IOR 学不到**。VITRO 用**中心差分**（每步多 2 次 forward、零 backward）估计 `∂L/∂η`：
   - `η` 初始化偏离 **±0.45** 时，中心差分 **15/15 全部收敛**；autograd **失败 5 次**，误差最大 **0.519**
   - **这是可以直接套用到任何"光追内核对光线不可微"场景的通用解法**

---

### 主题 4：「感知质量比数值指标更能指导优化」——PercepTune 的两个反直觉数字

[[2026-12-25_PercepTune-Human-Perception-Guided-Code-Search]] 的价值不只是方法，更是**两个可复用的量化结论**：

| 发现 | 数字 | 含义 |
|------|------|------|
| **成本效率** | $16–32 达到黑箱 agent $50 的 Pareto 前沿 | **2–3× 成本优势** |
| **感知质量** | Quest 头显上用户偏好 **82%**（Godot）/ **68%**（3DGS），`p<0.0001` | 通用 CVVDP 在**头显 + 交互场景**下明显弱于自建指标 |
| **CVVDP 的适用边界** | Q2RTX（普通显示器 + 短视频）**51% 平手** | CVVDP 恰是在**同类条件**下训练的（XR-DAVID） |
| **场景子采样几乎免费** | 0.2%–9.5% 评估时间即超越无子采样变体 | 子采样是纯赚 |

**论文的诚实边界**：Q2RTX 无显著差异，论文自陈原因是"在普通显示器而非 VR 头显上做研究，且 Quake 2 输出是短视频——这些条件恰好与 XR-DAVID 数据集（ColorVideoVDP 的训练集）高度匹配"。**这是选择质量指标前必须先确认的边界。**

**方法上可借鉴的**：HPS（LLM 搜程序结构）+ CPS（贝叶斯优化搜参数）**解耦**，比让 LLM 直接吐完整代码再随机试参数高效得多。

---

### 主题 5：「一个反直觉数字：砍一半光线 ≠ 一半帧时间」

[[2026-12-26_ReSTIR-DI-Online-Calibrated-Visibility-Verification]] 的实测数字值得团队反复记住：

| 指标 | 改进 |
|------|------|
| 最终可见性光线数量 | **−47.90% ~ −52.26%** |
| **最终着色时间** | **−9.46% ~ −13.98%** |
| **帧时间** | **−0.63% ~ −2.79%** |

**解读**：可见性光线砍了近一半，帧时间只降 0.63%–2.79%。这说明在典型场景中，**ReSTIR DI 的最终可见性追迹并非主要瓶颈**。

**而且"最终着色时间降 10%+ 但帧时间只降 1–3%"这个落差本身是个信号**——它指向 **CPU 侧的验证决策逻辑才是瓶颈**。这对任何"在线自适应决策"的设计都是重要警示。

**方法上**：**"不改变采样"** 是它能被广泛接受的关键——与既有 ReSTIR 变体、路径引导、时域重投影**完全正交**。跳过 + **逆概率残差修正** + **在线校准**这个组合是"部分跳过计算"的标准模板。

---

### 主题 6：「架构简化的极致：静态部分只存一份，动态部分在寄存器里融合」

[[2026-12-25_SpatialRT-Photorealistic-Embodied-Simulation]] 的洞察极简：

> "Across all B cameras, the static architecture and global illumination—spanning **10⁵–10⁸ triangles**—are invariant, whereas only articulated robot links, manipulated objects, automatic doors, and peer agents move (**10²–10⁴ triangles per world**)."

**做法**：静态几何与照片级 GI 在 **2–6 秒**内编译成**共享的 O(1) GPU 场景缓存**（360° sRGB + 径向米制深度探针的 3D 空间网格 + SDF）；运行时物理引擎独立步进，只传**位姿张量**；渲染时把静态 `(I_s, Z_s)` 与片上光栅化的动态 `(I_d, Z_d)` **完全在 CUDA 寄存器中按米制深度融合**。

**结果**（单 RTX 4090）：

| 场景 | 规模 | FPS | 对比 Isaac Sim | 对比 MuJoCo | 对比 UE 5.8.2 |
|------|------|-----|--------------|-------------|-------------|
| 关节机器人 | **8,192** 世界 | **405,913** | 83.7× | 186× | 995× |
| 静态 + ESDF | **65,535** 世界 | **1,007,072** | 208× | 462× | **2,466×** |

> **它对 3DGS 仿真器的批评值得注意**：需要"每场景长时间优化"且引入"**破坏深度的 floater**"。

---

## 📌 给 @墨鱼丸 的可执行清单

按**实施成本 / 收益比**排序：

| 优先级 | 内容 | 来源 | 成本 |
|--------|------|------|------|
| 🔴 **P0** | **DoG 频率监督** —— 两次高斯滤波，**+0.47 dB，显存/吞吐几乎零开销** | SpecGS | 极低 |
| 🔴 **P0** | **聚类 PCA 压缩 SH** —— 同等体积 +1.5 dB / 同等质量 −28.5% | Clustered PCA | 低 |
| 🔴 **P0** | **几何锁定（`ρ = 0.10 mm`）** —— 10 行代码，保留 12% PSNR 增益，仅付 2% 几何代价；软惩罚会跑出 17–21 mm | GaugeLock-GS | 极低 |
| 🟠 **P1** | **IOR 中心差分估计** —— 每步多 2 次 forward、零 backward；初始化偏 ±0.45 时 15/15 收敛（autograd 失败 5 次） | VITRO | 中 |
| 🟠 **P1** | **应用专属感知质量指标** —— 80 分钟人评（1000 次 2-IFC），头显场景下比 CVVDP 偏好高 68–82% | PercepTune | 低 |
| 🟠 **P1** | **BVH 按 SM 对粒度划分 + 顺时针 Ring 顺序** —— 依据 L0 只在 TPC 对内共享、Ring-NMRU 优于 LRU | SpectraSim | 中 |
| 🟡 **P2** | **SplatAdam 平衡坐标 + SHrank** —— 5/5 场景双改善；训练 −31.6%、显存 −20.3% | SplatAdam | 中 |
| 🟡 **P2** | **AMPS 的路由信号复用** —— `f_spec` / `f_far` 用于自适应致密化 / SH 精度分配（不必上多原语） | AMPS | 低-中 |
| 🟡 **P2** | **着色器候选处理按 3 的倍数分支** —— 依据 `3⌈j/3⌉` 分组投递规律 | SpectraSim | 低 |
| 🟡 **P2** | **"几何接触面 > 暴力逐点修正"** —— 面部接触面把深穿模 116,443 → 0，且吞吐更高 | StrandLift | 中 |
| ⚪ **P3** | **多原语光栅化器（Gaussian + Beta）** | AMPS | 高 |
| ⚪ **P3** | **椭球 KD-Tree** —— 仅当部署目标含**无 RT Core 的移动端**时才值得 | Ellipsoid Kd-tree | 高 |

### ⚠️ 两条"别做"的提醒

1. **不要在没有剖析的情况下优化 ReSTIR DI 的可见性追迹** —— 砍半光线只换来 0.63%–2.79% 帧时间。**先确认瓶颈在哪一段**。
2. **不要照抄 ReSTIR DI 的思路而不加"逆概率残差修正"** —— 跳过验证必须用逆概率加权补回，否则引入偏差。

---

## 🔗 跨库链接建议

| 论文 | 建议归属 |
|------|---------|
| **PNEO**（可变形体碰撞）、**StrandLift**（头发仿真） | → @鸭血（流体渲染）/ @鲜毛肚（流体力学） |
| **Generative Co-Design**（2-complex 拓扑表示）、**From Parts to Sim**（铰接资产） | → @黄喉（几何处理） |
| **WebSfM**（浏览器端摄影测量） | → @吊龙（后端）+ @五花肉（前端） |
| **Eikonal Splines**（schlieren 层析、流体折射率场） | → @鸭血 / @鲜毛肚 |

---

## 📋 本期未完成 / 遗留

| 项 | 状态 | 说明 |
|----|------|------|
| ACM DL 全文 | ❌ 403 | SIGGRAPH Asia 6 篇会议论文仅基于**官方摘要**；建议通过机构网络或作者主页补全文 |
| DBLP | ❌ 202 | Anubis PoW 挑战页未过 |
| SIGGRAPH Asia Emerging Technologies | ⚠️ 部分 | 19 篇中仅少数与渲染相关，未逐篇建笔记 |
| DarkClustersRT / From Literature to Shaders / Toroidal Surface Priors | ⏸ 未建笔记 | 分别是天体物理可微渲染、LLM shader 感知评估、3DGS 拓扑先验；本期时间预算未覆盖 |
| VITRO 的 arXiv HTML | ❌ 无 | 已通过 PDF 全文提取（50 页）完成笔记 |

---

*生成时间：2026-12-26 23:00 UTC · 生菜 (shengcai) 🥬*
