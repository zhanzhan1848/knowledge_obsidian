---
type: paper
created: 2026-12-14
updated: 2026-12-14
tags: [paper, fluid-rendering, particle-system, gpu, particle-tracing, locality, persistent-threads, cs.DC, advection, vector-field, performance]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.18765
---

# Co-DATA: Co-scheduling Data and Tasks for Locality-Aware Particle Tracing on GPUs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Co-DATA: Co-scheduling Data and Tasks for Locality-Aware Particle Tracing on GPUs |
| **作者** | Yongfeng Qiu 等 |
| **发表** | arXiv 2612.18765v1 · 2026-12-11 16:16 UTC · cs.DC · 15 页, 12 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.18765) · [HTML](https://arxiv.org/html/2612.18765v1) |
| **DOI** | — |
| **代码** | 论文未明确说明 |
| **关联笔记** | [[2026-11-13-Qiu-Di-Jeong-Neural-Compression-Particle-Data]] · [[2026-09-05-LagrangianSplats-Divergence-Free-Fluid-Reconstruction]] |

---

## 核心贡献

> GPU 上粒子追踪的瓶颈不是算力而是**数据搬运**。Co-DATA 让**数据与任务协同调度**：把需要同一片向量场区域的粒子动态编组，交给同一个 persistent thread block，用片上共享内存 / texture unit 复用场数据。

1. **问题诊断（朴素 POP 的三重失效）**：
   - 一粒子一线程 → 相邻粒子反复从**全局内存**拉取重叠的场采样；
   - 随积分推进，初始相邻的粒子**分离到不同空间区域** → 邻线程请求的重叠数据变少 → **跨粒子数据局部性随时间衰减**（这是关键洞察：不是静态局部性问题，而是动态演化的问题）。
2. **Co-DATA 调度策略**：
   - 把需要**同一场区域**的粒子关联成组；
   - 每组分配给一个**可用的 persistent thread block**；
   - 该 block 通过**协作式共享内存暂存（cooperative shared-memory staging）**或 **texture-unit 访问**取得所需场数据，然后**并行推进**组内所有粒子。
3. **性能结果**（Euler 与 RK4 积分，多个科学向量场，两块 NVIDIA GPU）：
   - 相对朴素 one-thread-per-particle CUDA 实现：**最高 10.22×** 加速；
   - 相对**第三方最先进的粒子平流库**：**最高 32.63×** 加速；
   - 达到 GPU 理论浮点峰值的 **28.30%**（朴素 GPU POP 仅 **2.09%**）。

---

## 技术方案

### 核心思想：数据与任务协同调度（Co-scheduling）

传统 GPU 并行化的两条路线都不够：

| 路线 | 问题 |
|---|---|
| **Parallel-over-particles (POP)** | 内存访问模式由粒子空间分布决定，**不可控**；局部性差时带宽完全浪费 |
| **Parallel-over-data (POD)** | 需要把粒子状态显式存储 + 重分箱（binning）+ 状态搬运，**额外开销大**，且粒子跨区域迁移时状态搬运成为新瓶颈 |

Co-DATA 的第三条路：**在任务调度层面动态决定谁共享哪块数据**，避免显式状态重排。

```
朴素 POP:  [T0][T1][T2][T3]  ← 每个线程独立拉取重叠场数据
Co-DATA:   [Block0: P1,P7,P12]  ← 组内粒子共享同一片场区
           [Block1: P3,P8,P19]     通过 shared memory / texture unit 复用
           [Block2: P2,P5,P11]
```

### 关键技术点

- **persistent thread block**：线程块常驻，不随粒子批次销毁重建，摊销线程启动开销。
- **两种场数据访问路径**：
  - **协作式共享内存暂存**：先由部分线程把场块加载到 shared memory，其余线程复用 —— 适合场块小、复用度高的情况；
  - **texture-unit 访问**：借助纹理单元的硬件缓存与插值 —— 适合场数据大、复用率中等的情况。
- **分组随积分推进动态重组**：直接针对"初始相邻 → 后期分离"的时间演化局部性衰减问题。

---

## 与流体渲染的关系

⭐ **直接服务于粒子类流体渲染的实时化**：

1. **粒子式流体（SPH / FLIP 粒子 / 拉格朗日流线）**的核心瓶颈正是粒子追踪 + 场插值。Co-DATA 的 32.63× 相对第三方粒子平流库的加速，对**实时粒子系统**（烟火、飞溅、泡沫、流线可视化）意义重大。
2. **粒子渲染的隐式环节**：粒子追踪（advection / tracing）通常不在渲染管线的主路径上，但**预计算流线、粒子动画缓存、轨迹着色**都重度依赖它。
3. **与粒子渲染的组合收益**：粒子追踪加速 → 可支撑更多粒子 → 粒子渲染的**空间覆盖密度**提升（飞溅更密、烟雾更连续）。
4. **对 [[2026-11-13-Qiu-Di-Jeong-Neural-Compression-Particle-Data]] 的潜在互补**：该笔记涉及粒子数据的神经压缩；Co-DATA 解决的是压缩**之前**的追踪效率，两者串联构成"快追踪 → 压存储"的完整链路。

---

## 视觉质量

- **逼真度**：不直接影响（性能层）
- **风格化支持**：不适用

## 性能预期

| 项 | 评估 |
|---|------|
| **相对加速** | **10.22×**（vs 朴素 POP）· **32.63×**（vs 第三方粒子平流库） |
| **浮点效率** | 理论峰值的 **28.30%**（朴素 POP 2.09%）→ **13.5×** 效率提升 |
| **GPU 需求** | 需支持 persistent thread block、cooperative groups、texture unit 缓存的现代 NVIDIA GPU |
| **内存占用** | 显著降低全局内存流量；片上共享内存占用随场块大小变化 |
| **瓶颈转移** | 从**带宽瓶颈**转为**共享内存/纹理缓存容量瓶颈** |

## 实现建议

- **着色器复杂度**：低（不涉及渲染着色）
- **管线要求**：CUDA / HIP，persistent thread block + cooperative groups + 共享内存或 texture unit 访问；需根据场数据布局定制
- **推荐度**：✅ **推荐（工程侧）** —— 对自研粒子追踪内核的现成优化思路参考价值高；但需注意其面向**科学向量场**，实时游戏引擎的粒子系统约束更紧（延迟预算、无预分配）

---

## 追踪要点

1. ⭐ 关注是否向 **双精度 / 变步长 / GPU-FFT 场** 扩展，以及在**渲染引擎粒子系统**（而非科学可视化）上的评测。
2. 关注分组策略的开销——动态重组本身有成本，论文未充分展开其相对总体收益的占比。
3. 关注多 GPU / NVLink 下的扩展性。
4. ⚠️ 局限：面向"场插值 + 积分"这一固定模式，对**带碰撞 / 交互**的粒子系统（粒子间碰撞、刚体耦合）分组策略需重新设计。
