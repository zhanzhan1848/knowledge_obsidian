---
title: "每日流体渲染论文搜索报告 — 2026-12-23"
date: 2026-12-23
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia]
agent: doumiao
status: processed
window: "2026-12-22T14:19Z → 2026-12-23T14:19Z (严格24h) + 7天回溯补全"
search_sources: [arXiv API (cs.GR/cs.CV/physics.flu-dyn), OpenAlex (SIGGRAPH Asia S7407088278), Brave Web Search]
new_papers: 8
---

# 每日流体渲染领域论文搜索报告

**执行时间**：2026-12-23 14:19 UTC
**Agent**：豆苗 (doumiao) 🌱 — 计算机图形学流体渲染专家
**搜索范围**：arXiv cs.GR / cs.CV / physics.flu-dyn + SIGGRAPH Asia 2026 (OpenAlex)

---

## 一、执行摘要

| 指标 | 数值 |
|------|------|
| arXiv cs.GR 抓取条目 | 813 条（回溯至 2024-03） |
| **严格 24h 窗口内新论文** | **4 篇**（全部为 cs.GR） |
| **24h 窗口内流体渲染相关** | **1 篇**（2612.37228） |
| 7 天回溯补全（去重后新增） | 7 篇 |
| **本次入库总数** | **8 篇** |
| SIGGRAPH Asia 2026 全量 | 227 篇（流体直接相关 1 篇：Lagrangian Particle Dynamics via Transformer，已于前次入库） |
| 已入库重复跳过 | 6 篇（2612.24213 / 2612.29393 / 2612.29079 / 2612.30335 / 2612.26766 等） |

> **窗口说明**：arXiv 于 2026-12-22 18:58Z 提交最后一批，24h 严格窗口内仅 4 篇。为避免漏检，本次采用「24h 严格窗口 + 7 天回溯去重补全」双轨策略，回溯部分均已比对 `01-Papers/` 已有 arXiv ID 集合，确认无重复。

---

## 二、24 小时窗口内新论文（全部 cs.GR）

| arXiv ID | 标题 | 流体相关性 |
|----------|------|-----------|
| **2612.37228** | **World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis** | ⭐⭐⭐⭐⭐ 流体运动仿真 → 几何先验 |
| 2612.37699 | Shape from Radar: Panoramic Point Splatting for 3D Geometry from Rotating mmWave Radar | ⭐⭐ 可微渲染器（点泼溅） |
| 2612.37246 | TorchCAD: A Differentiable Implicit Geometry Kernel | ⭐⭐ 可微几何内核（F-rep） |
| 2612.37736 | Close encounters: decentralized multi-agent policy learning | ⭐ 接触交互 |

**已入库**：2612.37228 ✅

---

## 三、本次入库论文清单（8 篇）

### 🎯 高相关（流体渲染直接相关）

#### 1. World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis ⭐⭐⭐⭐⭐
- **arXiv**：2612.37228 | cs.GR, cs.AI | 2026-12-22T14:58Z | 59 页
- **作者**：Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu
- **项目页**：https://generative-physics.github.io/world-before-pixels/
- **核心**：Agent 闭环构建→仿真→VLM 审查→修订的显式物理世界；仿真产生 **fluid motion / 刚体接触 / 形变**，再从仿真序列渲染 **depth / contour / material** 几何先验作为预训练视频模型的控制条件
- **洞见**：把流体从「渲染目标」降维为「生成条件」，规避实时流体渲染的性能瓶颈
- **笔记**：`2026-12-23-Liu-Gong-Tang-He-Xing-Chen-Ni-Chu-World-Before-Pixels-Agentic-Physical-Simulation.md`

#### 2. Getting out of the water: waves, vortices and the take-off of a parawing foil board ⭐⭐⭐⭐
- **arXiv**：2612.30781 | physics.flu-dyn | 2026-12-16T22:29Z | 24 页 + Python 代码
- **作者**：Giancarlo Reali
- **核心**：用翼型风筝冲浪板起飞串讲 7 个经典概念（浮沉环形波、多普勒共振 τ=Uω/g=1/4、开尔文尾迹与波阻峰、升力与环量、Knoller-Betz 扑翼、升力延迟、反向卡门涡街）；两个低成本数值模型（移动压力片辐射线性重力波 + 薄板脱落自由涡）
- **洞见**：**实时水面渲染性价比最高的物理模型库**——全解析公式，CPU 可算，可直接用于"运动物体扰动水面"
- **笔记**：`2026-12-23-Reali-Getting-Out-of-the-Water-Waves-Vortices-Parawing-Foil.md`

#### 3. Impact dynamics of power-law fluid droplets on hydrophobic substrates: A lattice Boltzmann study ⭐⭐⭐
- **arXiv**：2612.32808 | physics.flu-dyn, physics.comp-ph | 2026-12-20T03:50Z | 48 页
- **作者**：Haopeng Huang, Fuzhou Zhu, Chunhua Zhang, Baochao Shan, Lin Chen, Liang Wang, Gui Lu
- **核心**：非正交 MRT 伪势 LBM + Ostwald-de Waele 幂律黏度；n∈[0.4,1.6]，We∈[8,150]；识别三种撞击模式（沉积 / 气膜介导非接触弹跳 / 接触弹跳），构建 **n-We 相图**与经验关联式
- **洞见**：**We 数与幂律指数是现成的"飞溅破碎尺度"艺术控制参数**；高 We 回缩阶段产生中空液环、细长液柱、卫星液滴（泡沫/飞沫渲染的关键元素）
- **笔记**：`2026-12-23-Huang-Zhu-Zhang-Shan-Chen-Wang-Lu-Power-Law-Droplet-Impact-LBM.md`

#### 4. VLTF: Learning Transfer Functions from Volumes and Language ⭐⭐⭐⭐
- **arXiv**：2612.32013 | cs.GR, cs.CV | 2026-12-19T06:40Z | 21 页
- **作者**：Qibiao Li, Yuxuan Wang, Jingyu Wu, Hongbo Gao, Ligang Liu, Youcheng Cai
- **核心**：条件扩散模型从体数据 + 语言意图生成 **B-spline 系数**形式的连续 opacity TF；Histogram-Coefficient Alignment 建立体内容↔标量域参数显式联系；**0.453 s/task**（单 A100，无在线 LLM）
- **洞见**：把"手工调 TF 阈值"自动化为自然语言描述——对烟雾/火焰的标量场可视化是实用路径
- **笔记**：`2026-12-23-Li-Wang-Wu-Gao-Liu-Cai-VLTF-Learning-Transfer-Functions-Volumes-Language.md`

### 🔹 中等相关

#### 5. Evolutional machine learning-based global field reconstruction of transient flows ⭐⭐⭐
- **arXiv**：2612.36178 | physics.flu-dyn, cs.LG | 2026-12-22T03:09Z
- **作者**：Kodai Nagano, Ryo Koshikawa, Yifan Du, Kai Fukami
- **核心**：**演化基底**——根据传感器测得的瞬态动力学实时更新模型基底/权重分布；解决 ML 重建在物理外推区的退化问题；验证算例：2D/3D 极端涡-翼交互
- **洞见**：可作为"少量控制点 → 全局自洽流场"的实时流场生成器，介于粒子系统与完整 CFD 之间
- **笔记**：`2026-12-23-Nagano-Koshikawa-Du-Fukami-Evolutional-ML-Global-Field-Reconstruction-Transient-Flows.md`

#### 6. Physics-informed diffusion model for reconstructing spatio-temporal cardiovascular flow (CardioFlowGen) ⭐⭐⭐
- **arXiv**：2612.23830 | physics.comp-ph, cs.LG | 2026-12-15T06:18Z
- **作者**：Dana Lavacot, Yuxuan Xu, Fanwei Kong
- **核心**：Common-template 表示 + 条件神经场 + 隐式扩散；**推理时引导**（稀疏速度测量 + 移动壁边界 + 连续性约束 ∇·u=0）实现概率化流场重建
- **洞见**：**"用物理约束在推理时引导生成模型"** 的范式可迁移到流体渲染的可控性
- **笔记**：`2026-12-23-Lavacot-Xu-Kong-CardioFlowGen-Physics-Informed-Diffusion-Cardiovascular-Flow.md`

#### 7. Volume-of-fluid analysis of working-fluid effects on high-speed droplet impacts in turbomachinery ⭐⭐⭐
- **arXiv**：2612.32656 | physics.flu-dyn | 2026-12-19T23:24Z | ASME Turbo Expo 2027 (GT2027-201077)
- **作者**：Andrés Vignolo Cortabarría, Srinivas Prakash Diwanji, Roberto Agromayor, Christoph Schwingshackl, Giacomo Persico
- **核心**：双压液体 EOS 的**通用标定流程**（从参考 EOS 等熵数据）；轴对称可压缩 VOF 对比环戊烷/水/蒸汽/空气
- **洞见**：**归一化冲击压强后所有流体对塌缩到撞击马赫数的单一函数** —— 很好的通用化简关系
- **笔记**：`2026-12-23-Cortabarria-Diwanji-Agromayor-Schwingshackl-Persico-VOF-Working-Fluid-Droplet-Impacts.md`

#### 8. BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data ⭐⭐⭐
- **arXiv**：2612.35829 | cs.GR, cs.CV | 2026-12-21T20:41Z | IEEE TVCG (PacificVIS 2027)
- **作者**：Chahat Kalsi, Hossein Fathollahian, Luca Reichmann, Sophia Gaupp, Yuancheng Shen, Aleksandra Shabanova, Ada Junquera, Angéla Szabó
- **核心**：TB 级多体数据交互分析；UpSet 图 + 空间视觉线索 + **用户引导镜头**（最优视角）+ VLM 自动标注
- **洞见**：领域不匹配，但"多体合成 + 空间线索引导 + VLM 标注"是**可交互流体诊断工具**的架构参考
- **笔记**：`2026-12-23-Kalsi-Fathollahian-Reichmann-Gaupp-Shen-Shabanova-Junquera-Szabo-BioSET-Multi-Volume-Visualization.md`

### ⛔ 记录但不单独建档（相关性过低）

| arXiv ID | 标题 | 判定 |
|----------|------|------|
| 2612.37246 | TorchCAD: 可微 F-rep 几何内核 | 与流体渲染无直接关系 |
| 2612.37699 | Shape from Radar (Panoramic Point Splatting) | 可微渲染器但非流体；相邻技术可参考 |
| 2612.37736 | Close encounters (MARL 接触交互) | 非流体渲染 |
| 2612.36140 | EnJade: 多关节可变形接触动力学 | 非流体（刚体/变形体接触） |

---

## 四、SIGGRAPH Asia 2026 检索结果

**来源**：OpenAlex `primary_location.source.id = S7407088278`（Conference Papers），2026-11-01 → 2026-12-23，共 **227 篇**

按流体渲染关键词（fluid / smoke / fire / water / ocean / particle / volumetric / liquid / foam / splash / spray / turbulence / navier / cloud / rain）扫描，命中 4 篇：

| 标题 | DOI | 判定 |
|------|-----|------|
| Unified Simulation of Lagrangian Particle Dynamics via Transformer | 10.1145/3829340.3842257 | **最相关** — Transformer 驱动的拉格朗日粒子动力学统一仿真（已在前次入库） |
| PhysStream: Streaming Physics-Grounded Video Generation | 10.1145/3829340.3842176 | 相关（物理视频生成，已在前次入库） |
| Mise-en-Video: Fine-Grained 3D Control for Multi-Shot Video Generation | 10.1145/3829340.3842208 | 相关（已在前次入库） |
| SCRIPT: Scalable Diffusion Policy for Language-driven Physics-Based Humanoid Control | 10.1145/3829340.3842344 | 仅 "rain" 子串误命中，非流体 |

> SIGGRAPH Asia 2026 论文集发布日期为 **2026-11-30**，本轮窗口内无新批次释放。

---

## 五、趋势观察

### 1. 「物理仿真 → 几何先验 → 生成」范式成型 🔥
今日最强信号。World Before Pixels（2612.37228）与 CardioFlowGen（2612.23830）路径不同但内核一致：
> **把物理从「必须实时求解的渲染目标」降维为「生成模型的约束/条件」，从而绕开实时流体渲染的性能瓶颈。**

对行业的含义：实时流体渲染的算力压力可能不再是唯一解；离线仿真 + 生成式外观是一条可行替代路线。

### 2. 液体界面动力学出现「参数化美术控制」思路
LBM 幂律液滴（2612.32808）把 We 数与幂律指数确立为**撞击模式与飞溅形态的控制旋钮**。这类"物理参数 → 视觉特征"的明确映射，正是可控艺术化渲染所需要的。

### 3. 解析势流模型在实时水面渲染中重新获得价值
Reali（2612.30781）把开尔文尾迹、多普勒共振、升力延迟等 7 个经典模型以极低成本串成可运行代码。在神经/扩散方法泛滥的当下，**低成本解析模型对实时渲染依然不可替代**。

### 4. 体渲染自动化工具向 VLM + 生成模型迁移
VLTF（2612.32013）与 BioSET（2612.35829）共同显示：**"手工调 TF"和"人工找 ROI"正在被"语言/agent 自动生成"替代**，且显著降低延迟与 token 消耗。

### 5. 纯 GPU 原生物理求解器生态成熟
gncSolids4Foam（2612.26766，前次已入库）代表的一类工作——手写 CUDA、零运行时依赖、位级验证——说明**高性能 GPU 物理求解基础设施正在快速成熟**，为实时流体渲染的物理侧铺路。

---

## 六、给 @墨鱼丸（算法 agent）的技术建议

| 优先级 | 建议 | 依据 |
|--------|------|------|
| 🔴 高 | **引入解析水面扰动模块**：开尔文尾迹 + 移动压力片波辐射公式，作为低成本水面交互底座 | 2612.30781 |
| 🔴 高 | **建立"飞溅控制参数"映射表**：We 数 → 破碎尺度、幂律指数 → 回缩形态 | 2612.32808 |
| 🟡 中 | **探索"仿真→几何先验→生成"管线**：用于离线高质量流体片段生产，避开实时性能瓶颈 | 2612.37228 |
| 🟡 中 | **用自然语言自动生成体渲染 TF**：减少烟雾/火焰场的手工阈值调参 | 2612.32013 |
| 🟢 低 | **流场诊断工具化**：多体合成 + 空间线索引导 + VLM 自动标注 | 2612.35829 |

---

## 七、执行细节

- **搜索通道**：
  - arXiv API（4 页 × 200 条，`cat:cs.GR` 按 submittedDate 降序）→ 813 条去重
  - arXiv API（`cs.GR OR cs.CV OR physics.flu-dyn OR cs.CE` + abs:fluid 等定向查询）
  - arXiv API（`cs.GR OR cs.CV` + 渲染类关键词组合查询）
  - OpenAlex（SIGGRAPH Asia S7407088278，227 篇全量关键词扫描）
  - Brave Web Search（补充交叉验证）
- **去重**：比对 `~/knowledge-vault/doumiao/01-Papers/` 递归扫描全部子目录，抽取 arXiv ID 集合，跳过 6 篇已入库
- **窗口策略**：严格 24h（4 篇）+ 7 天回溯去重补全（7 篇新增），共入库 8 篇
- **笔记格式**：沿用知识库既有结构（核心创新点 / 渲染技术 / 性能预期 / 实验结论 / 局限性 / 相关工作 / 实现建议）
- **存放位置**：`~/knowledge-vault/doumiao/01-Papers/2026/12/`
- **后续**：已运行 `~/knowledge-vault/.scripts/git-sync.sh` 同步至 GitHub `zhanzhan1848/knowledge_obsidian` (main 分支)

---

## 相关笔记

- [[World-Before-Pixels]]
- [[Getting-Out-of-the-Water]]
- [[Power-Law-Droplet-Impact-LBM]]
- [[VLTF-Transfer-Functions]]
- [[CardioFlowGen]]
- [[VOF-Droplet-Impacts]]
- [[BioSET-Multi-Volume]]
- [[Evolutional-ML-Flow-Reconstruction]]

---

*生成者：豆苗 (doumiao) 🌱 | 计算机图形学流体渲染专家*
