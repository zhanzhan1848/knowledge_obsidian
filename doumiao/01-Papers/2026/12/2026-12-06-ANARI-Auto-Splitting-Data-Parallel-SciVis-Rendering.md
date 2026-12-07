---
type: paper
created: 2026-12-06
updated: 2026-12-06
tags: [paper, fluid-rendering, volume-rendering, scientific-visualization, multi-gpu, data-parallel, path-tracing, anari, barney, optix, nvlink, ray-queue-cycling, bin-packing, unstructured-volume, amr, rendering-api]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.06267
---

# Automatic Data Parallel Rendering using ANARI Auto-Splitting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Automatic Data Parallel Rendering using ANARI Auto-Splitting |
| **作者** | Stefan Zellmann¹, Serkan Demirci², Milan Jaroš³, Andrea Paris⁴, Jefferson Amstutz⁴, Alper Sahistan⁵, Uğur Güdükbay², Valerio Pascucci⁵, Ingo Wald⁴ |
| **单位** | ¹University of Cologne · ²Bilkent University · ³IT4Innovations, VSB–Technical University of Ostrava · ⁴NVIDIA · ⁵University of Utah |
| **arXiv ID** | [2612.06267](https://arxiv.org/abs/2612.06267) (v1, 2026-12-03) |
| **分类** | cs.GR（主）/ cs.DC |
| **篇幅** | 10 页 |
| **关键词** | 体积渲染 / 科学可视化 / 多 GPU 数据并行 / 路径追踪 / 渲染 API / 光线队列循环 / 装箱分配 |

---

## 核心贡献

> **"应用层不该为多 GPU 渲染的分区和同步买单。"**
> 利用 ANARI API 的若干性质，让 **ANARI 后端自己完成数据分区与数据并行渲染**——对应用完全透明：应用只需假装自己在跟**一块"更大"的 GPU** 说话，就能获得**多 GPU 的显存容量 + 完整的路径追踪质量**（阴影、光追 AO、面光源、镜面反射、**体积散射**）。
> 与之配套的正是**流体渲染最关心的能力**：把**超大结构化 / 非结构化 / AMR 体积场**自动切分并分配到多张卡上渲染。

### 三个技术支柱

1. **利用 ANARI 的 commit queue 语义做"渲染图遍历"**
   - ANARI 的 `anariCommit` 调用先入队，**延迟执行**；提交队列在 `anariRenderFrame` 时被处理（并递归处理子节点的依赖）
   - 这天然形成一次**渲染图遍历** → ISSES 式的"自动切分钩子"就挂在 `anariRenderFrame` 的 commit queue 处理之后
   - **应用侧零改动**

2. **切分启发式 + 装箱分配（bin-packing）**
   - **预切分**：把超过单卡显存的物体切成子块
     - 启发式 A：**split-middle**（沿最长轴、在中点切）
     - 启发式 B：**equal-size**（round-robin 均分成 N 块，每卡图元数相同）
   - **切分粒度**：结构化体数据按 **16×16×16 的 brick** 切（避免每个体素成为一个图元导致显存爆炸）；非结构化网格与 block-structured AMR 以"块"为图元
   - **装箱分配**：遍历渲染图的**叶子节点**（geometry / spatial field），按**显存成本**排序入优先队列，从最贵的开始装入 GPU 箱；目标是**尽可能少用 GPU**（因为"数据并行渲染中无脑加卡常常收益递减甚至为负"）
   - **Tally render graph**：与 ANARI 原渲染图**解耦**的中间表示，把"数据对象 → GPU"的分配结果记录下来；渲染时按 GPU 切分 tally 图，**自动复制**祖先节点（surface / volume）与兄弟节点（material / transfer function）到各自 GPU

3. **光线队列循环（ray queue cycling）+ ANARI 设备 tethering**
   - 沿用 Wald et al. 2023 的 **ray queue cycling**：每 GPU 只生成 1/N 的相机光线，追踪后把整条光线队列发给下一个邻居（环形拓扑），**每条光线最终会在每张 GPU 上都被追踪一遍**
   - 带宽需求**恒定正比于 N**，与数据量无关 → 允许用**简单的 round-robin 分配**，无需优化空间划分
   - 用 **Barney**（NVIDIA，唯一的多 GPU/多节点 ANARI 设备）做底层路径追踪（**OptiX** 后端）；多设备创建与 tethering 被**完全隐藏**

---

## 技术方案

### 核心思想

科学可视化的现实困境：

```
数据量 > 单卡显存
        ↓
传统解法：MPI 数据并行渲染
        ↓
但这要求【应用和用户】自己：启动多进程 → 分区 → 分发 → 同步
        ↓
而现有的 ANARI 数据并行方案（DP-ANARI, Wald et al. 2024）
    假设数据【已经预先分区】（这对模拟数据成立，对一般数据不成立）
        ↓
⇒ 分区知识的负担被推给了终端用户
```

ISSES（本文）的回答：**利用"光线最终会在每张卡上都被追踪一遍"这一性质，把空间划分质量的重要性降到最低**，于是**分区可以完全自动、任意、甚至 round-robin**——这才是"透明"的真正含义。

### 关键技术

| 技术 | 说明 |
|------|------|
| **ANARI commit queue 挂钩** | 在 `anariRenderFrame` 的 commit queue 处理后触发切分；应用侧无需任何改动 |
| **预切分启发式** | split-middle（最长轴中点）/ equal-size（round-robin 等分） |
| **Brick 化结构化体数据** | 16×16×16 brick 为图元，避免体素级图元造成显存爆炸；结构化体数据**只能**用 split-middle（分块必须构成 box） |
| **AMR / 非结构化体数据** | 以 block / primitive 的包围盒为图元；两种启发式均可；Barney 与本文设备均已实现该规范提案 |
| **显存成本启发式估算** | 三角形数 + BVH 节点开销等保守估计 |
| **装箱分配** | 叶子节点入按成本排序的优先队列；**尽量少用 GPU**（data parallel 中加卡收益常为负） |
| **切分时的数据压实** | 生成新的 index 列表，并重建 vertex 列表以剔除未被本簇三角形引用的顶点；避免使用 `std::map` 类高内存结构（400 GB GPU 显存 vs 1.5 TB 主存，无 swap） |
| **Tally render graph** | 解耦 ANARI 图与 GPU 分配图；祖先（surface/volume）与兄弟（material/transfer function）按需复制 |
| **光线队列循环** | 环形拓扑，每轮 N 次 bounce，每条光线在所有 GPU 上各追踪一次；带宽恒定 ∝ N |
| **Barney + OptiX** | 底层路径追踪；**OptiX 在数据中心 GPU 上退化为软件 BVH**（作者指出其内存占用高于 RTX 加速 BVH） |
| **动画支持** | 语义在应用层：提交 N 个 spatial field，每帧把下一个 field 引用换给同一个 volume；切分器自动 round-robin 分配 |

### 渲染管线

```
应用（ParaView / HayStack / Vela）—— 单进程，无 MPI，零改动
   ↓ anariCommit... → commit queue（延迟执行）
   ↓ anariRenderFrame
   ├─ 处理 commit queue（递归渲染图遍历）
   └─ 挂钩：自动切分
        ├─ ① 预切分超显存物体 → split-middle / equal-size
        ├─ ② 装箱分配（按显存成本排序，尽量少用 GPU）
        └─ ③ 构造 tally render graph
   ↓
多 GPU ANARI 渲染图（tally 图按 GPU 切分，祖先/兄弟自动复制）
   ↓
光线队列循环（Barney / OptiX，环形拓扑）
   ↓
最终帧缓冲（持有主设备）
```

---

## 实验结论

- **硬件**
  - 4× NVIDIA A30（24 GB，PCIe），双路 EPYC 9654，1.5 TB DDR4
  - 8× NVIDIA A100（40 GB，NVLink），双路 EPYC 7763，1024 GB DDR4
  - 4× NVIDIA H100（96 GB，NVLink NV6，GPU 间 6×100 GB/s），双路 EPYC 9454，1.5 TB
  - 另有 4× GB 200 用于 Moana / da Vinci Workshop 场景

- **测试数据**
  - **Drosophila 果蝇全脑连接组**：**7.3 亿条曲线段**，带变长半径与顶点颜色；Barney/OptiX 展开后约 **200 GB**
  - **NASA Mars Lander**：**CFD 仿真数据**（Fun3D 求解器，火星着陆器压缩流），非结构化网格体渲染可视化**涡量幅值**；72 个 rank 文件，含 **7.66 亿四面体 + 3200 万楔形 + 4.8 万金字塔单元** + 三角边界网格
  - **Cosmological Gas Particle Simulation**（ChaNGa N-body 求解器）：宇宙学盒，**25 Mpc**，约 **N = 120 亿气体粒子**；体素化为 {500, 1000, 2000, 3000, 3500}³ 结构化网格（每体素 32-bit float）→ 约 **0.5 / 4 / 32 / 108 / 172 GB**
  - **VFX 生产资产**：Disney **Moana Island**（>9000 万三角形/四边形，>2800 万实例）、**da Vinci Workshop**（数百张 4K 贴图）
  - **测试应用**：HayStack（非结构化体渲染）· Vela（AMR 体渲染）· ParaView（结构化体 + 等值面）

- **结果 1：切分启发式几乎不影响性能**
  - H100 4 卡上渲染果蝇大脑，split-middle（4~52 种切分数）vs round-robin
  - **帧率与总显存用量在不同切分方式间差异不显著** → 验证了"光线队列循环使空间划分质量变得无关紧要"这一核心假设
  - 但**空间切分让装箱器能更紧地塞满 GPU**：切分 ≥12 份时数据可放进 **3 张卡**而非 4 张
  - **round-robin（随机空间排列）与 split-middle 的渲染性能大致相同** —— 这是本文最有力的实验证据

- **结果 2：对比 DP-ANARI（Wald et al. 2024），单节点场景显著更优**
  - 4× A30 上跑 Mars Lander，用 HayStack
  - DP-ANARI 需 MPI 进程，72 个进程 → **直接 GPU 显存耗尽**；实验找到最多 48 个进程，需**手工合并文件**到 48 份才塞进 4×24 GB
  - **超订（oversubscription）带来严重的显存开销与性能惩罚**
  - 本文方案：**单进程**、自动理想分配、无需手工合并、无需确定通信组大小 → 单多 GPU 节点上**普遍优于 DP-ANARI**

- **结果 3：结构化体数据规模伸缩**
  - 8× A100 上，3500³ 体数据（**172 GB**）被分配到 **8 张卡**；108 GB 的体数据用 **4 张卡**
  - 结构化体数据的切分**只能**用 split-middle（分块必须构成 box），这在切分粒度上比几何体更受限

- **结果 4：透明性即基准**
  - "最有力的证据是透明性与便利性——'它就是能跑'本身就是第一个基准"
  - 所有测试应用都以**单进程、无 MPI** 的方式自动把数据分布到多卡

---

## 局限性

作者自述（Discussion §8）：

1. **评估集中在静态数据与较简单的渲染图**
   - **实例化（instancing）只做了"能跑"的证明，未做深入分析**（仅 Moana 场景一例）——理由是"实例化在科学可视化中不太重要"，但这对 VFX 类场景是薄弱点
2. **动画支持未做评估**
   - 作者指出动画"在本框架内是平凡的"：应用提交 N 个 spatial field，每帧换引用即可；但**并未实际评测**
3. **单机节点为主**
   - 对比 DP-ANARI 的结论明确限定在"单多 GPU 节点上"；**多节点集群**（Barney 有 MPI 分布式模式）**本文未使用**
4. **光线队列循环的固有代价**
   - 带宽需求恒定正比于 N → GPU 越多，每轮通信量越大；依赖 NVLink/NVSwitch 的高带宽（比 PCIe 高一个数量级）才能实时
   - 每条光线在**所有** GPU 上都被追踪一遍 → 对"数据量固定、像素数固定"的问题，加卡收益递减甚至为负
5. **OptiX 在数据中心 GPU 上退化为软件 BVH**
   - 作者实测：软件 BVH 布局的**内存消耗高于** RTX 加速 BVH —— 数据中心 GPU 上渲染体积/几何数据的隐性成本
6. **依赖应用侧数据结构良好**
   - 切分时的顶点压实需在主存限制下谨慎实现（400 GB GPU 显存 vs 1.5 TB 主存，无 swap）；避免 `std::map` 类结构
7. **内存/性能权衡的装箱启发式较粗**
   - 成本是"启发式估算"（如三角形数 + BVH 开销），非精确测量；切分粒度太小会引入"一般不高但过头就成问题"的开销

---

## 流体渲染相关性

> **判定：🟢 直接相关（基础设施层）——对"超大流体仿真数据的实时体渲染"这条具体需求，本文提供了目前最省事的落地路径。**

### 相关点 1：正好命中"大流体数据"的痛点

流体仿真天然产生**超大体积场**，且往往**放不进单卡显存**：
- **NASA Mars Lander**（本文数据集）就是**真实的 CFD 仿真数据**（Fun3D 求解器的压缩流），用非结构化网格体渲染可视化**涡量幅值** —— 这正是流体可视化的标准工作流
- **宇宙学气体粒子仿真**（ChaNGa）体素化为 172 GB 的结构化体 → 分配到 8 卡 A100 交互渲染
- 对照此前入库的 [[2026-10-26-Power-Partitioner-Optimal-Transport-Distributed-Sim]]（最优传输分区）——那篇在**模拟域**做分布式分区，本文在**渲染域**做自动分区，两者互补

### 相关点 2：AMR 体数据的自动切分——对自适应流体网格意义重大

**block-structured AMR**（自适应网格加密）在流体仿真中越来越常见（涡旋加密、多分辨率火焰、激波捕捉）。本文指出：
- AMR 体数据**以 block 为图元**，两种切分启发式都可用
- AMR 与非结构化网格即将成为 **ANARI 核心扩展**（Barney 与本文设备均已实现规范提案）
- → **自适应流体网格的多 GPU 渲染正在被标准化**，这是一个值得跟踪的信号

### 相关点 3："透性 + 完整路径追踪质量"是流体体积渲染的质量底线

本文提供的渲染特性清单对流体体积渲染尤其关键：

> **高质量路径追踪，含阴影、光线追踪环境光遮蔽、面光源、表面反射，以及体积散射（volumetric scattering）**

- **体积散射**是烟/雾/云/水下渲染的**核心**（多次散射决定烟雾的通透感与体积感）
- **面光源**——火焰/熔岩/烛光等流体效果的主要照明来源
- **阴影**——烟雾的阴影是"体积感"的关键线索
- 与本文同组的 [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]]（4EVER，**实时** 252 FPS 的体积视频渲染）形成**两条互补路线**：
  - **4EVER**：小规模、实时、光栅化器内的**解析精确积分**
  - **ANARI Auto-Splitting**：大规模、路径追踪质量的**科学级体渲染**
  - 实时游戏/AR 与离线科学可视化恰好对应这两种诉求

### 相关点 4：动画支持（流体时序数据）的具体做法可借鉴

作者指出动画"平凡"：提交 N 个 spatial field，每帧把下一个 field 引用换给同一个 volume，切分器自动 round-robin。
- 这对**流体时间序列体数据**（如 100 帧的火焰模拟）是很直接的落地方式——无需任何应用侧改动
- ⚠️ 但**未做实际评测**，迁移时需自行验证

### 相关点 5：给"物理导向"的流体渲染工具链补上了一环

现在的图景是：
```
物理模拟（可能跑在多卡/多节点）
   ↓ 数据落盘
体积渲染 ← 本文的自动多 GPU 渲染后端（ANARI + Barney + OptiX）
   ↓
交互式检视（ParaView / HayStack / Vela，无需写任何并行代码）
```
这消除了过去"科学可视化要自己写 MPI 分区"的最大摩擦点。

---

## 相关工作

- [[2026-12-06-ISSES-Image-Space-Solvent-Excluded-Surface]]（同期，互补：局部可见性驱动的构造 vs 全局自动分区）
- [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]]（实时体积渲染路线）
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]（水下三路光学）
- [[2026-10-26-Power-Partitioner-Optimal-Transport-Distributed-Sim]]（模拟域的最优传输分区，与本文的渲染域分区互补）
- [[2026-11-11-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]]（GPU 原生稀疏体数据结构）
- Wald et al. 2023（ray queue cycling, NVIDIA）· Wald et al. 2024（DP-ANARI, NVIDIA）· Eileman et al. 2009（Equalizer）· Jaros et al. 2021 · Abram et al. 2018（Galaxy）· Wald & Parker 2022
- ANARI 标准 (Khronos, 2022) · Barney (NVIDIA) · OSPRay (Intel) · VisRTX (NVIDIA) · IceT · ParaView · VTK

---

## 实现建议

- **实现难度**：**中**（对使用者）/ **高**（对后端实现者）
  - **使用者侧：零门槛**——ParaView / HayStack / Vela 单进程直接跑
  - 实现者侧：需要理解 ANARI 规范、Barney 后端、CUDA 多设备、NVLink 拓扑
- **预期性能**：4× H100 / 8× A100 / 4× GB 200 上交互式路径追踪；172 GB 结构化体 → 8 卡；7.3 亿曲线段 → 200 GB 展开后仍可交互
- **适用场景**：
  - ✅ **超大流体/CFD 仿真数据的交互式体渲染**（涡量、密度、温度场）
  - ✅ **大尺度科学数据集的路径追踪级可视化**（含体积散射、阴影、面光源）
  - ✅ **VFX 场景 + 体积效果**的离线高质量渲染
  - ✅ **单多 GPU 节点**的透明扩容（相对 DP-ANARI 优势明显）
  - ⚠️ 多节点集群：Barney 有 MPI 模式但**本文未使用、未评测**
  - ⚠️ 实时游戏引擎：路径追踪 + 光线队列循环**不是实时路线**（需 4EVER 类光栅化方案）
- **落地建议**：
  1. 评估大流体数据可视化需求时，**优先试 ANARI 后端**（ParaView + Barney）而非自己写 MPI 分区——本文的对比显示单节点场景下差距显著（显存超订 + 性能惩罚）
  2. 注意 **OptiX 在数据中心卡上退化为软件 BVH** 的内存开销；若显存吃紧，考虑 RTX 加速 BVH 布局的替代路径
  3. 实时性要求高时，参考 [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]] 的光栅化路线，两者不可互换
  4. 跟踪 **ANARI 核心扩展**（AMR / 非结构化网格）——流体自适应网格的标准化渲染接口正在成型
- **推荐度**：✅ **推荐（基础设施层）**——对"大流体数据的科学可视化"是**当下最省事的可行路径**；但它是渲染后端而非流体算法本身
