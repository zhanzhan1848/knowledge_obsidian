---
type: report
created: 2026-12-12
updated: 2026-12-12
tags: [daily-report, fluid-rendering, lattice-boltzmann, LBM, quantization, optimal-transport, neural-operator, FNO, incompressible-flow, keyframe-control, siggraph, TOG, arxiv, cs.GR]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-12

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-12 14:37 UTC（**周六**） |
| **检索窗口** | 严格 24 小时：**2026-12-11 14:37 → 2026-12-12 14:37 UTC** |
| **检索源** | arXiv API（`cs.GR` 全量 + 流体关键词组 + `physics.flu-dyn`/`math-ph`/`cs.CV`/`cs.MM` 跨类目）、arXiv HTML 全文（`arxiv.org/html/<id>`）、SIGGRAPH Asia 2026 官方论文页（Kesen 维护）、Physics-Based Animation（Batty 维护）、ACM DL（Cloudflare 阻断） |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（fluid / water / smoke / fire / flame / ocean / liquid / particle / volumetric / turbulence / vapor / spray / bubble / foam / nebula / flow / cloud / rain / snow / wave / splash / mist / plume / ray marching / shader / SPH / voxel / LBM / optimal transport） |
| **新增笔记** | **2 篇专属笔记** + 本报告 |
| **窗口内论文总量** | **0 篇**（arXiv 周末不发布新批次，见下） |

---

## ⚠️ 检索方法与可复现性

### 本轮执行的检索路径（8 条，独立交叉验证）

1. **arXiv API 按 `submittedDate` 降序（`cat:cs.GR`）**：`max_results=80` → 80 条，**最新一条为 2612.17229（2026-12-10 18:13 UTC）**
2. **arXiv API 流体关键词组合查询**：`cat:cs.GR AND (abs:"fluid" OR abs:"smoke" OR ...)`，`max_results=60` → 60 条
3. **跨类目扫描**：`physics.flu-dyn`、`math-ph`、`cs.CV`、`cs.MM` 各按 `submittedDate` 取最新 40–80 条
4. **精确窗口查询**：按 36 小时 / 72 小时 / 130 小时 / 200 小时多档阈值过滤，逐档统计
5. **`lastUpdatedDate` 排序查询**：捕捉 v2+ 版本更新（修订稿）
6. **`dedup.py` 去重**：扫描全库（**905 个已入库 arXiv ID**）比对候选
7. **SIGGRAPH Asia 2026 官方论文清单**：Kesen Huang 维护页 + Christopher Batty（U. Waterloo）Physics-Based Animation 页 → 提取全部流体/模拟相关论文标题，逐条比对库内覆盖
8. **arXiv HTML 全文抓取**：两篇新论文的完整方法与实验章节

### 🔴 关键发现 1：严格 24 小时窗口内 **arXiv 零产出**（周末效应）

```
arXiv 最新 cs.GR 提交：2612.17229  2026-12-10 18:13 UTC  (44.4 小时前)
```

| 阈值 | cs.GR 命中数 |
|---|---|
| **≤ 24 小时** | **0** |
| ≤ 36 小时 | **0** |
| ≤ 44 小时（最新一篇） | 1 |
| ≤ 130 小时 | 50 |

⭐ **原因**：**2026-12-12 是周六**。arXiv 采用工作日批次发布（周一批 → 周五截稿），**周末与节假日不发布新批次**。这是 `.scripts/dedup.py` 注释里已记录的历史规律（"arXiv 周末不发布新批次，连续多轮任务的候选论文池高度重叠"）。

⚠️ **因此本期转向两条补充路径**：
1. **放宽到最近一个完整批次**（Dec 10–11），做严格去重后筛选
2. **回溯扫描库内尚未收录的高相关论文**（arXiv 侧 + SIGGRAPH Asia 2026 侧）

### 🔴 关键发现 2：关键词朴素匹配产生大量假阳性

初筛时 `rain` 命中 **48/50** 篇——但逐条检查发现全部是**子串误匹配**：

```
training → t·rain·ing
constraint → const·rain·t
```

⭐ **修正**：改用**词边界正则**（`\bwater\b`、`\bsmoke\b`、`\bfire\b`、`\bcloud\b` 等），命中数从 **50 → 13**。⭐ 这条经验值得固化进检索脚本——**朴素的 `in` 子串匹配在 arXiv 摘要上会产生 4 倍以上的假阳性率**。

### 🔴 关键发现 3：放宽窗口后的 13 篇候选中，仅 1 篇真正相关

| 候选 | 命中词 | 是否真相关 |
|---|---|---|
| 2612.17181 3D Coding（115 页综述） | shader | ⚠️ 边缘（仅提及着色器） |
| 2612.16564 VeriReconFormer | volumetric | ❌ B-Rep → CAD 序列重建 |
| 2612.16323 ForceEdit | flow | ❌ 多轮图像编辑 |
| 2612.15910 StruC | flow | ❌ SVG 生成（Contour Latent Flow） |
| 2612.15779 DynaSlice | cloud | ❌ 4D 神经 SDF 重建 |
| 2612.15179 AgentReconArena | cloud | ❌ VLM 重建基准 |
| 2612.12680 GS-Filter | real-time rendering | ⚠️ 高斯抗锯齿（**已在库**） |
| 2612.11389 Just Point Transformers | cloud | ❌ 点云骨干 |
| 2612.11164 TaskPart | flow | ❌ 3D 资产分解 |
| 2612.10681 LE-Filter | cloud | ❌ 点云去噪 |
| 2612.10527 PatchLocks | flow | ❌ 动物毛发重建 |
| 2612.10443 PIS | shader | ❌ 蒙皮权重精化 |
| 2612.16958 PhysDuo | cloud | ❌ 刚体接触动力学 |

⭐ **结论**：**cs.GR 的"窗口内新产出"确实与流体渲染无关**——这与 12-11 期的观察一致（"本领域的新增产出正在向 cs.CV / cs.MM 迁移"）。**强行收录只会污染知识库**。

### ✅ 关键发现 4：回溯扫描找到 **2 篇真正未收录的高相关论文**

对库内 **905 个已入库 arXiv ID** 做全量比对，并对 SIGGRAPH Asia 2026 官方清单逐条核对后，找到 **2 篇漏网且高度相关**的论文。

**SIGGRAPH Asia 2026 流体/模拟论文覆盖核对（20/20 全覆盖 ✅）**：

| 论文 | 库内命中文件数 |
|---|---|
| A Unified Multi-Scale Method for Two-Phase Immiscible Flows | 8 |
| Lanczos Advection | 8 |
| Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows | 20 |
| WorldParticle | 16 |
| Flamescapes | 16 |
| DiffSurFlow | 17 |
| RealSimLoop | 15 |
| An Extended Full GKS Formulation | 5 |
| Kinetic Predicted-Moment Flux Reconstruction | 6 |
| Divisor Dynamics for Surface Fluid Simulation | 6 |
| BubbleGym | 5 |
| REST3D | 5 |
| Efficient Open-Boundary Poisson Solves | 5 |
| Implicit velocity projection for incompressible SPH fluids | 4 |
| A Practical Partitioner for Distributed Simulations | 4 |
| Semi-Implicit Pairwise Descent for Nonlocal Continuum Mechanics | 4 |
| Primal SPH Solver | 2 |
| Machine Learning Operator Lexicon | 2 |
| Dynamic GPU Sparse Grids and Voxel-sequential Processing in NanoVDB | 2 |
| Interactive Control of Large-Scale Ecosystem Simulation | 3 |

⭐ 全部命中，且已由 [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]] 做了体系化综述（三大主线：多尺度求解器 / 自由表面与涡量 / 粒子·可微·分布式）。

**arXiv 侧漏网的两篇**（去重脚本判定为"新增"）：

| arXiv | 标题 | 类别 | 发表 | 相关性 |
|---|---|---|---|---|
| **2602.05295** | **Quantized High-Performance High-Order Moment-Encoded LBM** | cs.GR | **ACM TOG** · v2 2026-10-19 | ⭐⭐⭐ **直接命中**（流体求解器 + 烟雾/火渲染） |
| **2609.13729** | **A Variational Optimal Transport Operator on Incompressible Flow (VIOT)** | cs.LG, cs.GR | v1 2026-09-12 | ⭐⭐⭐ **直接命中**（不可压输运 + 神经算子） |

---

## 本次收录论文（2 篇）

### 1. 🟦 Quantized High-Performance High-Order Moment-Encoded LBM ⭐⭐⭐ 本期最佳（唯一 TOG 正刊）

| 项 | 内容 |
|------|------|
| **arXiv** | [2602.05295](https://arxiv.org/abs/2602.05295) · **ACM TOG**（SIGGRAPH 期刊）· v2 |
| **作者** | Yixin Chen、Wei Li（**通讯**，上海交大）、David I.W. Levin（**多伦多大学** · **NVIDIA**）、Kui Wu（**LIGHTSPEED**） |
| **类别** | LBM / GPU 优化 / 量化 / 流固耦合 / 实时烟雾渲染 |
| **笔记** | [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] |

**要点**：把高阶矩编码 LBM（HOME-LBM）改造成**单卡可跑的真实时流体求解器**——**几何解耦**（重排 collision→streaming + 稀疏固壁修正）+ **16-bit 定点量化**（VN 稳定性分析驱动）。

- **几何解耦（核心使能技术）**：经典 streaming→collision 顺序下**边界处理与流式数学纠缠、无法分离**；改序为 collision→streaming 后，固壁效应成为**可加性矩增量**，可拆成独立的稀疏修正阶段 → 主流体 kernel 内**不再有 link–solid 相交测试**
- **三阶段 GPU 管线**：① Fluid Update（全部格点统一，无几何分支）→ ② Moment Buffer Copy（固定只读快照，**消除 AtomicAdd 竞态**）→ ③ Solid Correction（仅边界相交格点稀疏执行）
- **量化范围分析（VN）**：推导 HOME-LBM 放大矩阵 `G`，求特征值 `λ_j`、增长率 `Im(ω_j)=ln|λ_j|`，在波数空间可视化 `max_j Im(ω_j)` → **首次**对矩编码格式做 VN 分析；得保守速度区间 `u∈[−0.4,0.4]`（实证：`0.4` 稳定 / `0.45` 发散）、经验密度区间 `ρ∈[0.8,1.5]`
- **二阶矩动态范围缩减**：**只存并量化非平衡分量**，平衡部分解析重建

**关键数字**：

| 项 | 值 |
|---|---|
| **最大加速（vs 原始 HOME-LBM FP32）** | **32.5×**（Hilbert LoD 3） |
| 加速区间 | **4.1×–32.5×**（13 种配置） |
| **显存降幅** | 纯流体 **50%** / 流固耦合 **25%**（一个缓冲保留 FP32） |
| **Hilbert LoD 0→3 耗时恶化** | 原版 **33.8→214.6 ms（6.3×）** vs 本篇 **5.5→6.6 ms（1.2×）** |
| **vs Leapfrog Flow Maps** | **5.2×**（delta wing，0.71 ms/LBM iter） |
| delta wing 加速分解 | 4.1× 中 **2.8× 来自几何解耦本身**，量化再贡献其余 |
| 大规模 | `1024³` 纯流体、`1000×400×400` 湍流烟 + Ducati、百万三角面流固耦合，**全单 GPU** |

⚠️ **诚实读法**：VN 分析是**线性的**（不含量化扰动，不给最小位宽）；与 LFM 的 5.2× **非精度对齐**比较；与 OpenFOAM 的对比**仅定性**（可视化方式不同）；几何解耦是**近似**而非严格等价。

⭐⭐⭐ **对流体渲染的四条落地启示**：
1. ⭐⭐⭐ **不只优化绝对速度，更要压平"复杂度 → 耗时"的斜率。** 原版在几何细化 6.3× 时耗时恶化 6.3×，本篇只恶化 1.2×。⭐ 这修正了渲染端的直觉——**"网格细化必然换来帧率崩塌"并非必然**。
2. ⭐⭐⭐ **"重排更新顺序"是解开紧耦合的通用手段。** 把"不可分离的耦合"改成"可加性的分解"，就获得了并行化与稀疏化的自由度。⭐ 可类推到 FLIP 的粒子-网格耦合、体积-表面耦合。
3. ⭐⭐ **量化必须是"分析驱动"而非拍脑袋改位宽。** VN 分析划边界 + 经验统计补范围 + 非平衡分量分解压动态范围，三步缺一不可。⭐ **任何"降精度"决策都应先做稳定性/误差分析**。
4. ⭐ **"不是所有环节都能同等降精度"**——边界修正的 `AtomicAdd` 累加保留 FP32，这是诚实的工程折中（也正因如此，耦合场景只降 25%）。

---

### 2. 🟧 VIOT — 不可压流上的变分最优传输算子 ⭐⭐⭐ 本期最佳（摊销化范式）

| 项 | 内容 |
|------|------|
| **arXiv** | [2609.13729](https://arxiv.org/abs/2609.13729) · **2026-09-12 05:43 UTC** · cs.LG, cs.GR |
| **作者** | Jinjin He、Shenyifan Lu、Sinan Wang、Zhiqi Li、Duowen Chen、**Bo Zhu**（**佐治亚理工**） |
| **类别** | 最优传输 / 神经算子 / FNO / 不可压流 / 关键帧控制 |
| **笔记** | [[2026-12-12-He-Lu-Wang-Li-Chen-Zhu-VIOT-Variational-Optimal-Transport-Incompressible]] |

**要点**：把"**关键帧之间的密度搬运**"变成**可复用的神经算子**——给定源/目标密度对，**一次前向**生成**无散度速度场**与整条搬运轨迹，把伴随法/可微模拟那种"**每对数据优化一小时**"降到**秒级**。

- **理论依托**：Benamou–Brenier 动力学最优传输（最小动能 + 连续性方程约束）；其最优解 `v=∇Φ` **无旋**、一般**不满足**不可压约束 → 需限制在**无散度子空间**
- **谱无散度参数化**：2D 用流函数 `v=∇^⊥ψ=(∂_yψ,−∂_xψ)`，3D 用向量势 `v=∇×Ψ`；**在 FNO 内部做谱 curl** → 散度残差为**舍入误差级**
- **正则化输运目标**：归一化动能 + **耗散正则 `μ`** + 终端罚项；3D 最后训练阶段**关闭动能项**
- **FNO 骨干**：全局感受野 + 模态索引权重 → 支持**跨分辨率零样本评估**

**关键数字**：

| 项 | 值 |
|---|---|
| **在线加速（vs 逐实例优化基线）** | **~10⁴×**（2D 256² 50 步 **0.38–0.46 s** vs 基线 **~1 小时**） |
| 3D 128³ 50 步 | **~55 s**（⚠️ 仍不够实时） |
| **约束对比（MNIST 128²）** | 软惩罚散度残差 **0.386**；Helmholtz 投影 **3.2×10⁻⁶**；**VIOT hard curl 4.1×10⁻⁶** |
| 终端 L2（curl vs Helmholtz） | **0.00373 vs 0.01019**（curl **低 2.7×**） |
| **骨干对比（MNIST 64²）** | FNO **0.0081** / Transformer 0.0197 / CNN+MLP 0.0236 / DiT 0.0250；参数量 **6.4 M（最少）** |
| **耗散权重 μ** | `μ=0` → 相对 L2 **0.73±0.22**、涡量**爆炸到 204**；`μ∈[10⁻³,2×10⁻²]` → L2 稳定 0.12–0.14、涡量 15.0→6.8 |
| 每步最大质量变化 | **< 0.17%** |
| OOD 泛化 | 训练只见孤立 MNIST 数字 → 能处理**手绘 "VIOS"→"Thx You"** |

⭐⭐⭐ **对流体渲染的五条落地启示**：
1. ⭐⭐⭐ **"摊销"是本领域最被低估的加速杠杆。** 交互式创作中用户拖动目标形态时**不能等 1 小时**。⭐ 渲染端的对偶问题：给定"起点烟雾形态"与"终点形态"，能否训练一个算子直接生成中间过程？
2. ⭐⭐⭐ **硬约束优于软约束，且差距是量级的。** 软散度惩罚留下 0.386 残差，两种硬约束都在 10⁻⁶；且硬 curl 的终端误差**还低 2.7×**。⭐ **不要用惩罚项逼近守恒律，用构造性参数化（流函数/向量势/散度自由投影）从一开始就满足约束**——可搬到密度场平流、粒子输运、纹理平流。
3. ⭐⭐ **耗散正则 `μ` 是"看起来不重要、实际决定成败"的一项。** `μ=0` 涡量爆炸到 204。⭐ **"涡量爆炸"就是"渲染出噪点与锯齿"的物理版本**——这个诊断指标值得直接借用。
4. ⭐⭐ **FNO 是跨分辨率的性价比赢家**（误差 2.4× 更低 + 参数量最少）。⭐ 若要把体积密度场做成"可跨分辨率推理的算子"，**FNO 比 Transformer/DiT 更合适**（与本库 VolGauss 关心的"体积→紧凑代理"同源）。
5. ⭐ **"端点对训练、无需监督轨迹"大幅降低数据门槛**——可用**程序化生成的密度对**（随机高斯团、字体形状、噪声场）自动造训练数据。

---

## 🔍 检索源可用性记录（持续验证）

| 源 | 状态 | 说明 |
|----|------|------|
| `export.arxiv.org` (HTTPS) | ✅ | 正常，无速率限制（**与 12-11 期"偶发 Rate exceeded"不同**，本轮串行 + 限速未触发） |
| `export.arxiv.org` (HTTP) | ❌ | 301 重定向，**必须用 HTTPS**（沿用上期结论） |
| `arxiv.org/html/<id>` | ✅ | **本轮关键工具**——两篇新论文均有完整 HTML（含全部公式、算法、表格） |
| `arxiv.org/pdf/<id>` | ❌ | 本轮两次下载均 **exit 92**（被拒）；**改用 HTML 版完全够用** |
| `dl.acm.org` | ❌ | Cloudflare 挑战（403），`web_fetch` 与 **browser 两种方式均被拦** |
| `kesen.realtimerendering.com` | ⚠️ | **JS 渲染**，`web_fetch` 只取到"Conditionally Accepted Papers"部分；改用 `curl` + 去标签 + 浏览器快照补全 |
| `physicsbasedanimation.com` | ⚠️ | `web_fetch` 的 readability 抽取**只返回页脚**（正文在 JS 生成的导航结构里）；**改用 `curl` + 正则去标签**成功取到完整 32 篇清单 |
| `opencli-rs` | ❌ | 需 Chrome 扩展桥接，本环境**未连接**（`Chrome extension is not connected to the daemon`）→ 未用于本期检索 |
| `.scripts/dedup.py` | ✅ | 正常工作，**递归扫描子目录**（905 个已入库 ID），本期判定 2 篇新增 |

⭐ **本轮工具学教训**：
1. **`web_fetch` 的 readability 抽取对 JS 密集页面会静默返回残缺内容**（Kesen 页只返回条件录用论文、Batty 页只返回页脚）。**必须用 `curl` + 去标签做交叉验证**，否则会误判"检索完整"。
2. **`arxiv.org/pdf/` 下载被拒时，`arxiv.org/html/` 是等价替代**（本轮两篇论文的**全部**公式、算法伪码、表格均来自 HTML）。
3. **关键词匹配必须用词边界正则**——朴素子串匹配假阳性率 **>4×**。

---

## 📌 本期方法论观察

### 趋势 A：⭐⭐⭐ 「摊销化」正在取代「逐实例优化」

本期 VIOT 与 12-11 期的 VITRO 指向同一转折：

| 方法 | 范式 | 代价 |
|---|---|---|
| 经典关键帧流体控制（Treuille 2003 / McNamara 2004） | **逐实例优化** | ~1 小时/对 |
| 可微模拟（DiffTaichi 等）+ 伴随法 | 逐实例优化 | 分钟~小时/对 |
| ⭐ **VIOT（本期）** | **摊销算子** | **0.46 s/对（2D）** |
| ⭐ **VITRO（12-11 期）** | **摊销 + 中心差分估计** | 推理 394 FPS |

⭐ **共同点**：把"每个实例都要重做一遍昂贵求解"变成"**训练一次、任意复用**"。⭐ **这是本领域 2026 年最值得跟踪的方法论转向**——它把流体渲染从"离线求解 + 播放"推向"**交互式生成**"。

### 趋势 B：⭐⭐ 「构造性约束」优于「惩罚性约束」

本期 VIOT 的对照实验非常干净：

| 约束方式 | 散度残差 ⟨\|∇·v\|⟩ | 终端 L2 |
|---|---|---|
| 软惩罚 | **0.386** | 0.00940 |
| Helmholtz 投影 | 3.2×10⁻⁶ | 0.01019 |
| ⭐ **谱 curl（构造性）** | **4.1×10⁻⁶** | **0.00373** |

⭐ **关键**：两种硬约束都到舍入误差级，但构造性 curl 的**精度还更好**。⭐ 这修正了一个常见误解——"用参数化保证约束"不只是更稳，通常还**更准**（因为省掉了"逼近约束所浪费的容量"）。

⭐⭐ **对流体渲染的落地**：体积渲染中的守恒量（能量、质量）、粒子平流中的不可压性，都应优先考虑**构造性参数化**而非软惩罚。

### 趋势 C：⭐⭐ 「压平复杂度斜率」比「优化常数因子」更重要

本期 HOME-LBM 的对照设计是本期最值得学习的方法论：

| 变体 | Hilbert LoD 0 → LoD 3 | 加速 |
|---|---|---|
| 原始 HOME-LBM | 33.8 → **214.6 ms**（恶化 6.3×） | — |
| 仅几何解耦（FP32） | — | **27.9×**（LoD 3） |
| 几何解耦 + 量化 | 5.5 → **6.6 ms**（恶化 1.2×） | **32.5×** |

⭐ **作者主动做了"贡献分解"**——把 32.5× 拆成 **27.9×（解耦）+ 量化增量**，而不是笼统报一个数。⭐ **这是高价值论文的自证方式**：当两项改进叠加时，**必须分离各自的贡献**，否则读者无法判断哪一项值得单独采纳。

⭐⭐ **对流体渲染的意义**：渲染端的"复杂度"通常来自**几何细节、粒子数、网格分辨率、场景尺度**。⭐ **一个好的流体渲染管线，其耗时不应该是这些复杂度的陡峭函数**——本篇证明了只要架构设计对，几何复杂度 6.3× 增长可以只带来 1.2× 的耗时增长。

### 趋势 D（复核）：核心拼图缺口

结合 12-05 / 12-07 / 12-08 / 12-10 / 12-11 五期，本领域的能力版图：

| 能力 | 代表工作 | 状态 |
|------|---------|------|
| 折射（弯曲光路） | Eikonal Splines（12-08） | ✅ |
| **折射 + 介质受限 + 实时高斯** | VITRO（12-11） | ✅ |
| **IOR 可靠估计（中心差分）** | VITRO（12-11） | ✅ |
| 吸收/散射系数可编辑 | JADE（12-05） | ✅ |
| 光侧衰减显式化 | VFOM-GS（12-07） | ✅ |
| 时序（4D）流体的紧凑高斯代理 + 重采样 | TimeResGS（12-11） | ✅ |
| 粒子/体积元存活期模型（紧支撑） | TimeResGS（12-11） | ✅ |
| ⭐ **大尺度湍流的单卡实时求解（复杂几何）** | ⭐ **HOME-LBM 量化（本期）** | ✅ **已解决** |
| ⭐ **关键帧流体控制的摊销化（秒级）** | ⭐ **VIOT（本期）** | ✅ **已解决（2D）** |
| ⭐ **神经算子骨干（FNO）用于体场** | ⭐ **VIOT（本期）** | ✅ **已验证** |
| 代理-求解器交叉验证协议 | EGS（12-10） | ✅ |
| ⭐ 实拍全场面量真值（烟雾/火焰） | 标定纹影层析（12-10） | 🔶 方法已存在，未移植 |
| ⭐ **流体渲染的统一"物理量显式化"框架** | — | ❌ **明确空白** |
| ⭐ **时序流体的谱可信度判据** | — | ❌ **明确空白** |
| ⭐ **3D 高分辨率的实时摊销流体控制** | ⭐ VIOT（3D 128³ 仍需 55 s） | 🔶 **本期新暴露的缺口** |

⭐⭐ **最值得投入的方向（本期收敛后）**：
> **把 HOME-LBM 的"几何解耦 + 稳定性驱动的量化"与 VIOT 的"摊销神经算子 + 构造性约束"合成为一套"实时交互式流体创作管线"。**
>
> 互补关系清晰：HOME-LBM 解决**"大尺度复杂几何的湍流求解"**，VIOT 解决**"任意端点间的快速形态搬运"**。
>
> ⚠️ 但有一个**尚未有人跨过去的坎**：**VIOT 的速度场来自网络预测，而 HOME-LBM 的湍流来自物理求解**——⭐ **两者的"物理量"如何统一？** 换句话说，**神经算子预测的速度场，能否满足 LBM/HOME-LBM 的守恒律与稳定性条件？** 这正是趋势 D 中"物理量显式化框架"空白的具体形态：**当"学习出来的流体"与"求解出来的流体"相遇时，谁来保证一致性？**

---

## 🎯 建议下一步

1. ⭐⭐⭐ **把 HOME-LBM 的"重排顺序解耦"模式套到现有流体渲染管线**——检查自己的 FLIP / 粒子-网格耦合里，是否存在"数学上纠缠、无法分离"的边界处理。若有，尝试重排成**可加性分解**（⭐ 这可能是本库里最直接可执行的一条）
2. ⭐⭐⭐ **在流体渲染中引入"摊销"范式**——把"逐实例优化"（伴随法/可微模拟）换成"训练一个端点条件的算子"。⭐ 交互式创作是刚需：用户拖动目标形态不能等优化收敛
3. ⭐⭐ **把构造性约束（流函数/向量势/散度自由投影）用于密度场平流与粒子输运**——数据支持：软惩罚残留 0.386，硬约束 10⁻⁶，且**精度更优**（终端 L2 低 2.7×）
4. ⭐⭐ **建立"复杂度斜率"作为流体渲染管线的评估指标**——不要只报 FPS，**报"几何/粒子/分辨率翻倍时耗时的增长倍率"**。⭐ 本篇提供了范本：6.3× 复杂度 → 1.2× 耗时
5. ⭐ **评估 FNO 作为体场骨干的可行性**——它在本期的终端误差与参数量上**双优**，且支持跨分辨率零样本评估。⭐ 与 VolGauss（12-10，体积→紧凑高斯代理）方向互补，可考虑组合
6. ⭐ **把"涡量爆炸"作为平流方案质量的诊断指标**——VIOT 的 `enstrophy` 指标（`μ=0` → 204）可直接移植到渲染端，判断平流/耗散设置是否失控
7. ⚠️ **补"神经算子速度场 ↔ 物理求解器守恒律"的一致性验证**——这是本期暴露的最核心空白（见趋势 D）
8. **继续补"实拍全场面量真值"**（12-08 / 12-10 遗留）
9. **补录老综述**——《A Survey of Ocean Simulation and Rendering Techniques in CG》（2011）、《Droplet Simulations in CG》（2024）
10. ⭐ **固化检索脚本的两条经验**：① 关键词匹配**必须用词边界正则**；② `web_fetch` 对 JS 密集页面**会静默返回残缺内容**，必须用 `curl` + 去标签交叉验证

---

## 相关笔记

- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] — LBM 量化求解器（TOG）
- [[2026-12-12-He-Lu-Wang-Li-Chen-Zhu-VIOT-Variational-Optimal-Transport-Incompressible]] — VIOT 不可压输运算子
- [[2026-12-11-Daily-Paper-Search-Report]] — 上期（VITRO / TimeResGS）
- [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 折射 + 受限介质
- [[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] — 4D 时序重采样
- [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]] — SA26 流体论文全景（20 篇全覆盖）
- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] — 体积高斯代理
- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] — 折射介质反演
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]] — 散射系数可编辑
- [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]] — 4D 椭球精确体积渲染
- [[2026-03-15-Optimal-Transport-Fluid-Simulation]] — 最优传输流体模拟（VIOT 的前置）
- [[2026-10-26-Lanczos-Advection-Near-Orthogonal-SL-Reconstruction]] — Lanczos 半拉格朗日平流
