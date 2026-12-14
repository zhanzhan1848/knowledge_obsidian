---
type: report
created: 2026-12-14
updated: 2026-12-14
tags: [report, daily-report, fluid-rendering, siggraph-asia-2026, awards, best-paper, open-boundary-poisson, dirichlet-splatting, zibragds, co-data, particle-tracing, gpu]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://cginterest.com/2026/12/14/siggraph-asia-2026-awards/
---

# SIGGRAPH Asia 2026 获奖总结（流体渲染视角）

> 📅 官方获奖名单于 **2026-12-08**（当地时间）公布；本报告于 **2026-12-14** 收录整理。
> 📍 会议：2026-12-01~04，马来西亚吉隆坡 KLCC，主题「Weaving the Future」，56 个国家和地区 5,908 人到场。
> 📊 技术论文投稿 **1,300+**（同比 +18%，SIGGRAPH Asia 历史最多）。

---

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-14 14:43 UTC（**周一**） |
| **检索窗口** | 2026-12-13 14:43 → 2026-12-14 14:43 UTC（含放宽回溯） |
| **检索源** | arXiv API（cs.GR 全量 200 条 + 流体关键词组 + physics.flu-dyn / cs.CV / cs.DC / cs.RO 跨类目）、arXiv HTML 全文、arXiv `/list/cs.GR/new` 与 `/recent` 列表页、SIGGRAPH Asia 2026 官方站、Physics-Based Animation（Batty 维护）、CGinterest 获奖总结、Caltech / HAL / starryuniv 论文 PDF |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（fluid / water / smoke / fire / flame / ocean / liquid / particle / volumetric / turbulent / navier-stokes / foam / spray / bubble / cloud / vortex / wave / splash / droplet / ray marching / emitter / open-boundary / poisson / splatting / GPU particle tracing） |
| **新增笔记** | **4 篇专属笔记** + 1 篇获奖总结 + 1 篇本报告，**并更新 1 篇既有笔记**（Unifluids 补记 Best Paper） |
| **窗口内 arXiv 新论文** | cs.GR 严格 24h 内 **0 篇**（见下）；相关跨类目新增 3 篇 |

---

## ⚠️ 检索方法与可复现性

### 执行的检索路径（9 条，独立交叉验证）

1. **arXiv API `cat:cs.GR` 按 `submittedDate` 降序**：`max_results=200` → 200 条，逐条正则筛选。
2. **arXiv `/list/cs.GR/new`**（2026-12-14 周一批次）：共 9 条（2 新投 + 3 交叉 + 4 替换）。
3. **arXiv `/list/cs.GR/recent`**：确认 Dec 8–14 的批次边界。
4. **跨类目扫描**：`physics.flu-dyn`（30 条）、`cs.CV`、`cs.DC`、`cs.RO`、`physics.ao-ph`。
5. **流体关键词 API 组合查询**：`all:"fluid rendering"` / `all:"smoke rendering"` / `all:"volume rendering"` / `all:"ocean rendering"` / `all:"particle system" AND cat:cs.GR` / `all:"ray marching" AND cat:cs.GR`。
6. **词边界正则重筛**（沿用 12-12 报告固化的经验）：`\bwater\b`、`\bsmoke\b`、`\bfire\b` 等，避免 `training`→`t·rain·ing` 类假阳性。
7. **SIGGRAPH Asia 2026 官方站**：`/2026/submissions/technical-papers/`（仅列 Paper ID，非标题）+ `/2026/for-the-press/press-releases/`。
8. **CGinterest 获奖总结**（2026-12-14 发布，**严格落在 24h 窗口内**）：完整获奖名单 + 论文 PDF / DOI / 项目页链接。
9. **原始论文抓取**：Caltech 几何组 PDF（OpenPoisson）、dirichlet.xingyuchen.me（Dirichlet Splatting）、alexey.stomakhin.com（Unifluids）、arxiv.org/html/2612.18765v1（Co-DATA）、CGinterest ZibraGDS 1.0 发布说明。

### 🔴 关键发现 1：arXiv cs.GR 严格 24h 窗口内零产出（周一批次的时区效应）

```
2026-12-14 (周一) cs.GR new listing:  2 新投 + 3 交叉 + 4 替换 = 9 条
最新提交: 2612.18661 / 2612.18467 / 2612.18012  → 均为 2026-12-11 提交
```

⭐ **原因**：12-12（周六）报告已记录的 **arXiv 周末不发布新批次**规律 —— 12-13（周日）零发布，**12-14（周一）的批次其实是周五（12-11）截稿的内容**。因此「周一早上」的窗口天然为空，这是结构性的，而非检索遗漏。

⭐ 本轮因此把重心转向**同一 24h 窗口内新发布 SIGGRAPH Asia 2026 官方获奖名单**（12-08 公布名单 → 12-14 日文媒体完成整理发布），这恰好落在窗口内，且含**本领域最高价值的信息**。

### 🔴 关键发现 2：SIGGRAPH Asia 2026 有 **2 篇 Best Paper 直接命中流体渲染**

这是本期最大的信息增量：

| Best Paper | 与流体渲染的关系 |
|---|---|
| **A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows** | ⭐⭐⭐ 直接命中 —— 两相流模拟 |
| **Efficient Open-Boundary Poisson Solves** | ⭐⭐ 间接命中 —— 流体压力投影的边界条件基础设施 |
| Dynamic GPU Voxel Grids (NanoVDB) | ⭐⭐ 间接命中 —— 体积数据结构的 GPU 拓扑可变（已有笔记） |
| Dirichlet Splatting | ⭐ 方法论命中 —— 物理推导 splatting 基函数 |
| SODF-Hair | ⭐ 弱相关 —— 毛发 3D 重建 |

### 🔴 关键发现 3：库内去重后发现 **4 处真实缺口**

| 项目 | 库内状态 | 处理 |
|---|---|---|
| Unifluids | 有专属笔记（11-02），但**缺获奖信息** | ✅ **更新既有笔记**，补 Best Paper + DOI |
| OpenPoisson | 仅在 11-02 汇总表里出现一行，**无专属笔记** | ✅ 新建专属笔记 |
| Dirichlet Splatting | **完全缺失** | ✅ 新建专属笔记 |
| ZibraGDS | **完全缺失** | ✅ 新建专属笔记 |
| Co-DATA (2612.18765) | **完全缺失** | ✅ 新建专属笔记 |

⭐ 说明：库内已有 600+ 文件含流体关键词、165 篇含 SIGGRAPH Asia 标注，覆盖率已经很高，本轮的增量主要来自**「同一批论文的获奖状态更新」**与**「会议工具链侧的新发布」**——这两类信息是每日 arXiv 检索天然抓不到的。

---

## 📄 新增笔记索引

### 1. [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]]
**Efficient Open-Boundary Poisson Solves** · SIGGRAPH Asia 2026 **Best Paper**

- 作者：Xingyu Ni (Inria), Jiong Chen (Caltech), Siyuan Chen, Caoliwen Wang, Mathieu Desbrun (Inria), Taku Komura (HKU)
- TOG 45(6) Art. 180 · DOI [10.1145/3842558](https://doi.org/10.1145/3842558) · 代码 [GitLab geomerix/OpenPoisson](https://gitlab.inria.fr/geomerix/public/OpenPoisson)
- **核心**：有限体积内域 + 边界要素外域分区耦合，在有限域上**精确**满足无穷远渐近条件；Johnson–Nédélec 耦合 + 界面松弛的阻尼不动点迭代
- **流体相关性**：替代 FLIP/PIC 压力投影中的简单 Dirichlet 边界 → 开放域流体（瀑布、烟羽、河道）物理正确性提升
- ⭐ **与 Unifluids 同为 Best Paper，两者的组合（强耦合投影 + 开放边界）值得主动跟踪**

### 2. [[2026-12-14-Chen-Zhao-Zhang-Li-Dirichlet-Splatting-Wave-Inverse-Problems]]
**Dirichlet Splatting** · SIGGRAPH Asia 2026 **Best Paper**

- 作者：Xingyu Chen, Wuqiong Zhao, Xinyu Zhang, Tzu-Mao Li (UCSD)
- DOI [10.1145/3842559](https://doi.org/10.1145/3842559) · arXiv [2610.00618](https://arxiv.org/abs/2610.00618) · 代码 [Asixa/Dirichlet-Splatting](https://github.com/Asixa/Dirichlet-Splatting)
- **核心**：相干传感下点目标的 PSF 是 **Dirichlet 核**而非 Gaussian；复数相干合成（无深度排序、无 opacity）；**Dirichlet Sliding Frank–Wolfe** 优化（变量投影 + 残差证书 + 硬替换）
- **数字**：每基元自由度 **58 → 13**；THz 断层成像参数少一个数量级、收敛更快更准；3 primitive 达 −120 dB vs 96 Gaussian 达 −30.1 dB
- **方法论价值**：「splatting 基函数应从图像形成物理推导」可迁移到流体粒子渲染（多次散射 PSF、速度→相位）

### 3. [[2026-12-14-Zibra-AI-ZibraGDS-1.0-Real-Time-Fluid-Geometry-Compression]]
**ZibraGDS 1.0** · SIGGRAPH Asia 2026 **Real-Time Live! Best in Show**

- 团队：Zibra AI（Oleksandr Petrenko, Dmytro Bulatov）· 2026-12-04 发布 1.0 LTS
- **核心**：Alembic 流体/破坏/布料几何缓存 → GPU 实时展开播放；自有格式 `.gdsm` 摆脱 UE 依赖
- **数字**：数据量 **−80~93%**、渲染（含展开）**快 5–10×**、压缩最高 5×、展开 3×
- **演示规模**：360 万三角形/帧（FLIP 海面含泡沫飞溅 + MPM 熔岩 + 布料）+ 8500 万体素（ZibraVDB 体积）@ RTX 4090 Laptop GPU
- ⭐ **把「离线流体模拟 → 实时渲染」这条生产链路打通了**；与 [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]] 形成几何 + 体积双轨

### 4. [[2026-12-14-Qiu-Co-DATA-Locality-Aware-Particle-Tracing-GPU]]
**Co-DATA** · arXiv 2612.18765 (cs.DC, 2026-12-11)

- **核心**：GPU 粒子追踪的**数据与任务协同调度** —— 需要同一向量场区域的粒子动态编组，分配给 persistent thread block，经共享内存 / texture unit 复用场数据
- **数字**：**10.22×**（vs 朴素 POP）· **32.63×**（vs 第三方粒子平流库）· 达理论浮点峰值 **28.30%**（朴素仅 2.09%）
- ⭐ 关键洞察：**跨粒子数据局部性随积分推进而衰减**（初始相邻的粒子会分离），因此需要动态重组分组

---

## 🔬 其他候选论文（已评估，判定为低相关 / 不收录）

| 论文 | 来源 | 判定 |
|---|---|---|
| **MyoFLAME** (2612.18467) | cs.GR, 2026-12-11, SIGGRAPH Asia 2026 | ❌ 人脸肌肉激活，与流体无关（`\bflame\b` 假阳性） |
| **A Unified Multi-Scale...** | Best Paper | ⚠️ 已有笔记 → **更新**（补获奖） |
| **NanoVDB Dynamic GPU Voxel Grids** (2611.08665) | Best Paper | ⚠️ 已有笔记（11-09） |
| **FGM modeling of ammonia-hydrogen flames** (2612.18690) | physics.flu-dyn, 12-11 | ⚠️ 纯燃烧动力学，无渲染成分 → 由 @菜心 领域覆盖 |
| **Capillary wave kinetics in turbulence** (2612.18493) | physics.flu-dyn, 12-11 | ⚠️ 纯物理（弱湍动理学），无渲染 |
| **Lagrangian energy fluctuations** (2612.14566) | physics.flu-dyn, 12-09 | ⚠️ 纯湍流统计力学 |
| **AeroMELD aerosol** (2612.10370) | physics.ao-ph, 12-07 | ⚠️ 大气气溶胶粒子系综生成，偏大气科学 |
| **Green Reciprocity for Normal Orientation** (2612.17375) | cs.GR | ❌ 几何处理，无流体关系 |
| **VolGauss** (2612.15337) | cs.GR, 12-09 | ⚠️ 体积可视化（已有 12-10 笔记） |
| **3D Coding** (2612.17181) | cs.GR, 12-10 | ❌ 综述性质，无流体新内容 |

---

## 🔭 关键技术观察

### 1. 「物理驱动的可微渲染」已成一条清晰的方法论主线

本期 Best Paper 中的 Dirichlet Splatting，与库内 [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]]、[[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] 指向同一趋势：

> **不再把 splatting 的基函数当作自由参数，而是从图像形成的物理（波动方程 / 折射 / 频域响应）推导出来。**

⭐ 对流体渲染的迁移方向：
- 烟雾/火焰粒子的 PSF 应体现**湍流介质中的多次散射**（各向异性 + 随距离展宽），而非各向同性 Gaussian；
- 水面飞溅粒子的扩散同样具有**速度相关的相干相位**特性。

### 2. 开放边界 / 变系数是流体数值层的长期痛点

OpenPoisson 解决的是「有限域上精确处理无穷远」，这对**开放域流体**（水流入、烟排出、大气平流）意义重大。传统 FLIP 求解器普遍用 $p=0$ 之类的简单边界，系统性误差在工程中常被忽略。

⭐ **可执行的验证计划**：把 OpenPoisson 的外域处理与现有 MantaFlow / Mantaflow 的压力投影做一次对比实验，量化开放边界对大尺度水域/烟羽的影响。

### 3. 「流体实时化」的瓶颈已从模拟转向**数据搬运与压缩**

ZibraGDS 的 80–93% 压缩率 + 5–10× 加速，配合 NanoVDB 的 GPU 可变拓扑体素（[[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]），说明**"模拟 → 传输 → 实时播放"这条链路的技术组件已经基本齐备**。

⭐ 剩下的问题：**谁来统一这两条轨道（几何 + 体积）**，以及是否会有开源替代（VAT / meshopt / GPU mesh compression）。

### 4. 粒子系统的性能瓶颈定位在**带宽而非算力**

Co-DATA 揭示：朴素 GPU 粒子追踪只达到理论浮点峰值的 **2.09%**，Co-DATA 提升到 **28.30%**。这说明粒子渲染系统的性能工程长期被忽视——**重排序 / 分组策略**的收益远大于 shader 优化。

⭐ 提醒：库内已有 [[2026-11-13-Qiu-Di-Jeong-Neural-Compression-Particle-Data]] 涉及粒子数据压缩；Co-DATA 解决的是压缩**之前**的追踪效率，两者可串联。

---

## 📌 行动项

| 优先级 | 事项 |
|---|---|
| 🔴 高 | 评估 OpenPoisson 对现有开放域流体（河道/烟羽）压力投影的改进量级 |
| 🔴 高 | 试用 ZibraGDS for Houdini，测量 FLIP 海面（含泡沫飞沫）缓存的实际压缩率与展开耗时 |
| 🟡 中 | 跟踪 Unifluids × OpenPoisson 的组合案例（两篇 Best Paper 的交汇点） |
| 🟡 中 | 跟踪 Dirichlet Splatting 的「物理 PSF」思路能否迁移到流体粒子/体积渲染 |
| 🟢 低 | 跟踪 Co-DATA 在实时引擎粒子系统（带碰撞、延迟预算）下的适用性 |

---

## 关联

- [[2026-11-02-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]（本轮更新）
- [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]]
- [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]
- [[2026-12-12-Daily-Paper-Search-Report]]（上一期报告）
