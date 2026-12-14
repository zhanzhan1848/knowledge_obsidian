---
type: report
created: 2026-12-14
updated: 2026-12-14
tags: [daily-report, fluid-rendering, siggraph-asia-2026, awards, best-paper, open-boundary-poisson, dirichlet-splatting, zibragds, co-data, particle-tracing, gpu, arxiv, cs.GR]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-14

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-14 14:43 UTC（**周一**） |
| **检索窗口** | 严格 24 小时：**2026-12-13 14:43 → 2026-12-14 14:37 UTC**（含放宽回溯至 12-05） |
| **检索源** | arXiv API（`cs.GR` 全量 200 条 + 流体关键词组 6 组 + `physics.flu-dyn`/`cs.CV`/`cs.DC`/`cs.RO`/`physics.ao-ph` 跨类目）、arXiv HTML 全文、arXiv `/list/cs.GR/new` 与 `/recent` 列表页、SIGGRAPH Asia 2026 官方站、Physics-Based Animation（Batty 维护）、CGinterest 获奖总结、Caltech 几何组 / HAL / starryuniv 论文 PDF |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（fluid / water / smoke / fire / flame / ocean / liquid / particle / volumetric / turbulence / navier-stokes / foam / spray / bubble / cloud / vortex / wave / splash / droplet / mist / plume / ray marching / shader / SPH / voxel / emitter / open-boundary / poisson / splatting / GPU particle tracing） |
| **新增笔记** | **4 篇专属笔记 + 1 篇获奖总结 + 本报告**，并**更新 1 篇既有笔记** |
| **窗口内 arXiv cs.GR 新论文** | **0 篇**（周一批次结构性空窗，见下） |

---

## ⚠️ 检索方法与可复现性

### 本轮执行的检索路径（9 条，独立交叉验证）

1. **arXiv API 按 `submittedDate` 降序（`cat:cs.GR`）**：`max_results=200` → 200 条，逐条正则筛选。
2. **arXiv `/list/cs.GR/new`**（2026-12-14 周一批次）：共 9 条（2 新投 + 3 交叉 + 4 替换）。
3. **arXiv `/list/cs.GR/recent`**：确认 Dec 8–14 的批次边界（Mon 14 / Fri 11 / Thu 10 / Wed 9 / Tue 8）。
4. **跨类目扫描**：`physics.flu-dyn`（30 条）、`cs.CV`、`cs.DC`、`cs.RO`、`physics.ao-ph`。
5. **流体关键词 API 组合查询**：`all:"fluid rendering"` / `all:"smoke rendering"` / `all:"volume rendering"` / `all:"ocean rendering"` / `all:"particle system" AND cat:cs.GR` / `all:"ray marching" AND cat:cs.GR`。
6. **词边界正则重筛**（沿用 2026-12-12 报告固化的经验）：`\bwater\b`、`\bsmoke\b`、`\bfire\b`、`\bflame\b` 等。
7. **SIGGRAPH Asia 2026 官方站**：`/2026/submissions/technical-papers/` + `/2026/for-the-press/press-releases/sa26-pr3/`。
8. **CGinterest 获奖总结**（**2026-12-14 发布，严格落在 24h 窗口内**）：完整获奖名单 + 论文 PDF / DOI / 项目页链接。
9. **原始论文抓取**：Caltech 几何组 PDF（OpenPoisson）、dirichlet.xingyuchen.me（Dirichlet Splatting）、alexey.stomakhin.com（Unifluids）、arxiv.org/html/2612.18765v1（Co-DATA）、CGinterest ZibraGDS 1.0 发布说明。

### 🔴 关键发现 1：arXiv cs.GR 严格 24h 窗口内零产出（周一批次的时区效应）

```
2026-12-14 (周一) cs.GR new listing:  2 新投 + 3 交叉 + 4 替换 = 9 条
最新提交时间戳: 均为 2026-12-11（周五截稿）
```

| 阈值 | cs.GR 命中数 |
|---|---|
| **≤ 24 小时** | **0** |
| ≤ 48 小时 | 3 |
| ≤ 72 小时 | 12 |
| ≤ 200 小时（回溯） | 66 |

⭐ **原因**：2026-12-12 报告已记录的 **arXiv 周末不发布新批次**规律 —— 12-13（周日）零发布，**12-14（周一）的批次内容实为周五（12-11）截稿**。因此「周一早间」的窗口天然为空，属结构性特征而非检索遗漏。

⭐ **应对**：本期把重心转向**同一 24h 窗口内新发布的 SIGGRAPH Asia 2026 官方获奖名单整理稿**（官方 12-08 公布 → 日文媒体 12-14 完成整理），恰好落在窗口内，且含**本领域最高价值信息**。

### 🔴 关键发现 2：SIGGRAPH Asia 2026 有 **2 篇 Best Paper 直接命中流体渲染**

| Best Paper | 与流体渲染的关系 |
|---|---|
| **A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows** | ⭐⭐⭐ 直接命中 —— 两相流模拟 |
| **Efficient Open-Boundary Poisson Solves** | ⭐⭐ 间接命中 —— 流体压力投影的边界条件基础设施 |
| Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB | ⭐⭐ 间接命中 —— 体积数据结构 GPU 拓扑可变 |
| Dirichlet Splatting: Differentiable Rendering for Wave-Based Inverse Problems | ⭐ 方法论命中 —— 物理推导 splatting 基函数 |
| High-fidelity Multi-view Hair Reconstruction via SODF | ⭐ 弱相关 |

会议数据：19 届首次在马来西亚举办；技术论文投稿 1,300+（+18%，历史最多）；CAF 作品 200+；56 国 5,908 人到场；**SIGGRAPH Asia 2027 在东京举办**（2027-11-30~12-03，Polygony Digital 工程总监 Takahito Tejima 任会议主席）。

### 🔴 关键发现 3：库内去重后发现 **4 处真实缺口**

| 项目 | 库内状态 | 处理 |
|---|---|---|
| Unifluids | 有专属笔记（11-02），**缺获奖信息** | ✅ **更新既有笔记**：补 Best Paper + DOI 10.1145/3842566 |
| OpenPoisson | 仅在 11-02 汇总表出现一行，**无专属笔记** | ✅ 新建 |
| Dirichlet Splatting | **完全缺失** | ✅ 新建 |
| ZibraGDS | **完全缺失** | ✅ 新建 |
| Co-DATA (2612.18765) | **完全缺失** | ✅ 新建 |

⭐ 库内已有 600+ 文件含流体关键词、165 篇含 SIGGRAPH Asia 标注，覆盖率高。本轮增量主要来自**「同一批论文的获奖状态更新」**与**「会议工具链侧的新发布」** —— 这两类信息是每日纯 arXiv 检索天然抓不到的。

### ⚠️ 已排除的假阳性

- `MyoFLAME`（2612.18467，SIGGRAPH Asia 2026）→ `\bflame\b` 命中但指**面部肌肉模型**，非火焰 → 排除
- `Green Reciprocity for Normal Orientation`（2612.17375）→ 几何处理，无流体关系 → 排除
- `From Diffusion to Real Time`（2612.18661）→ `rain` 子串假阳性（t·rain·ing）→ 排除
- `VGTT`（2612.18012）→ 6G 通信，`cloud` 指点云 → 排除
- `VeriReconFormer`（2612.16564）→ `volumetric` 指 B-Rep 体积表示 → 排除

---

## 📄 本期笔记清单

| 笔记 | 类型 | 一句话 |
|---|---|---|
| [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] | 论文 | 🏆 Best Paper｜有限体积内域 + 边界要素外域，在有限域上精确满足无穷远条件 |
| [[2026-12-14-Chen-Zhao-Zhang-Li-Dirichlet-Splatting-Wave-Inverse-Problems]] | 论文 | 🏆 Best Paper｜PSF 应是 Dirichlet 核而非 Gaussian，每基元自由度 58→13 |
| [[2026-12-14-Zibra-AI-ZibraGDS-1.0-Real-Time-Fluid-Geometry-Compression]] | 论文/工具 | 🏆 Real-Time Live! Best in Show｜FLIP/MPM 几何缓存压缩 80–93%，实时播放快 5–10× |
| [[2026-12-14-Qiu-Co-DATA-Locality-Aware-Particle-Tracing-GPU]] | 论文 | GPU 粒子追踪数据与任务协同调度，**32.63×** 加速，浮点效率 2.09%→28.30% |
| [[2026-12-14-SIGGRAPH-Asia-2026-Awards-Fluid-Rendering-Review]] | 总结 | SIGGRAPH Asia 2026 获奖全景（流体渲染视角） |
| [[2026-11-02-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] | **更新** | 补记 Best Paper Award + ACM DOI |

---

## 🔭 关键技术观察

### 1. 「物理驱动的可微渲染」方法论主线确立

Dirichlet Splatting 与库内 [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]]、[[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] 同指一条趋势：

> **不再把 splatting 基函数当作自由参数，而是从图像形成的物理（波动方程 / 折射 / 频域响应）推导出来。**

⭐ 对流体渲染的迁移：烟雾/火焰粒子的 PSF 应体现**湍流介质中的多次散射**（各向异性 + 距离展宽）；水面飞溅粒子的扩散具有**速度相关的相干相位**。

### 2. 开放边界 / 变系数是流体数值层的长期痛点

OpenPoisson 让**有限域上精确处理无穷远**，对开放域流体（水流入、烟排出、河道、大气平流）意义重大。传统 FLIP 求解器普遍用 $p=0$ 之类简单边界，工程中常忽略其系统性误差。

⭐ **可执行验证**：把 OpenPoisson 的外域处理接入现有 MantaFlow / Mantaflow 压力投影，量化开放边界对大尺度水域/烟羽的影响。

### 3. 流体实时化的瓶颈已从**模拟**转向**数据搬运与压缩**

ZibraGDS（80–93% 压缩、5–10× 加速）+ NanoVDB 的 GPU 可变拓扑体素（[[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]）表明 **"模拟 → 传输 → 实时播放"链路的技术组件已基本齐备**。

⭐ 遗留问题：谁来统一几何 + 体积双轨；是否会出现开源替代（VAT / meshopt / GPU mesh compression）。

### 4. 粒子系统性能瓶颈在**带宽而非算力**

Co-DATA 揭示朴素 GPU 粒子追踪只达理论浮点峰值 **2.09%**，Co-DATA 提升到 **28.30%**。⭐ 关键洞察：**跨粒子数据局部性随积分推进而衰减**（初始相邻的粒子会分离），故需动态重组分组。

⭐ 与 [[2026-11-13-Qiu-Di-Jeong-Neural-Compression-Particle-Data]]（粒子数据神经压缩）串联，构成"快追踪 → 压存储"完整链路。

---

## 📌 行动项

| 优先级 | 事项 |
|---|---|
| 🔴 高 | 评估 OpenPoisson 对开放域流体压力投影的改进量级 |
| 🔴 高 | 试用 ZibraGDS for Houdini，测量 FLIP 海面（含泡沫飞沫）缓存实际压缩率与展开耗时 |
| 🟡 中 | 跟踪 Unifluids × OpenPoisson 组合案例（两篇 Best Paper 的交汇点） |
| 🟡 中 | 跟踪 Dirichlet Splatting 的「物理 PSF」思路迁移到流体粒子/体积渲染 |
| 🟢 低 | 跟踪 Co-DATA 在实时引擎粒子系统（带碰撞、延迟预算）下的适用性 |

---

## 关联

- [[2026-12-12-Daily-Paper-Search-Report]]（上一期）
- [[2026-11-02-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]（本轮更新）
- [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]]
- [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]
