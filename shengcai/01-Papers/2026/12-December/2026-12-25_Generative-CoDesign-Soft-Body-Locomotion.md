---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 软体机器人, 生成式设计, 2-complex, 流匹配, 程序化几何, 运动生成, cs.GR]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.38439
---

# Generative Co-Design for Soft-Body Locomotion

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Generative Co-Design for Soft-Body Locomotion |
| **作者** | Qiuan Yang, Changyu Hu, Yanke Qu, Kangbo Lyu, Tao Du（**清华大学** + **上海期智研究院 Shanghai Qi Zhi Institute**） |
| **发表** | 预印本，arXiv v1 2026-12-23 |
| **链接** | [原文](https://arxiv.org/abs/2612.38439) · [HTML全文](https://arxiv.org/html/2612.38439v1) |
| **分类** | cs.GR |

> **归属说明**：本文属**生成式形状与运动设计**，与团队"黄喉（几何处理）"更契合，但因涉及**程序化几何表示**与 cs.GR 主分类，保留在本库。

---

## 核心贡献

> **运动效果主要取决于大尺度几何与拓扑，而不是表面细节。** 那么就别在高分辨率网格上做生成——用**2-complex 骨架**表达形状，用**图元**表达光滑表面，推理快 34 倍。

1. **紧凑的 2-complex 形状表示**——由**孤立顶点、线段（不一定属于任何三角形）、三角面**组成，作为捕获大尺度几何的**结构骨架**；平滑外表面再由**几何图元**（球、圆柱、板）从骨架构造，从而**避免在精细表面细节上浪费自由度**。该骨架能**显式编码丰富的拓扑结构（如不同的 genus）**——这是体素或点云**只能隐式表示**的。
2. **两个互补的动作空间**——**displacement modes**（低维，用于**高效数据采集**）与**affine transformations**（与 2-complex 结构对齐，用于**稳健的运动表示与生成**）。
3. **大规模数据集 + 双生成模型**——构建 **90K shape–motion pairs**（覆盖直线与转向运动任务）；训练**性能条件自回归模型**生成结构化 2-complex 形状，训练**形状条件 flow-matching 模型**生成高维周期运动。
4. **交互式设计闭环**——用户编辑 2-complex 形状 → 自动重生成兼容运动 → **实时仿真**评估。

---

## 技术方案

### 核心思想

自然界表明**多样的身体形状**能在多样环境中实现有效运动。目标：**联合生成形状与运动**。

**现有 3D 形状生成的两条范式及其局限**：
- **数据驱动的生成方法**：通常**优先视觉保真度而非物理功能**
- **基于优化的方法**：**计算昂贵**，且往往**产生有限的多样性**

### 表示设计

| 层 | 内容 | 目的 |
|----|------|------|
| **2-complex 骨架** | 孤立顶点、线段、三角面 | 捕获大尺度几何 + 显式拓扑（genus） |
| **光滑表面** | 由骨架构造的球/圆柱/板等图元 | 避免在精细表面细节上浪费自由度 |

**2-complex 的独有价值**：
> "which can only be represented implicitly by voxels or point clouds"（指丰富的拓扑结构如变化的 genus）

### 两个互补动作空间

| 空间 | 性质 | 用途 |
|------|------|------|
| **displacement modes** | 低维 | **高效运动数据采集**（自由形状的大尺度运动数据收集需要高效优化，因为没有现成数据集） |
| **affine transformations** | 与 2-complex 结构对齐 | **稳健的运动表示与生成**（运动生成要求保持运动性能） |

### 生成建模

- **形状**：性能条件自回归模型 → 生成结构化 2-complex
- **运动**：形状条件 **flow-matching** 模型 → 生成高维周期运动
- **组合**：生成的运动原语可由**高层规划器**组合，用于更复杂的导航任务

---

## 公式

```math
% 2-complex 表示：顶点、边、面
\mathcal{S} = (\mathcal{V}, \mathcal{E}, \mathcal{F}),
\qquad \mathcal{E} \subseteq \mathcal{V}\times\mathcal{V}\ \text{（边可独立于三角面存在）}
```

```math
% 光滑表面由骨架上的图元构造
\partial\mathcal{S} = \bigcup_{g \in \text{prims}(\mathcal{S})} g,
\qquad \text{prims} \in \{\text{sphere},\ \text{cylinder},\ \text{slab}\}
```

```math
% flow matching：速度场回归（形状条件）
v_\theta(\mathbf{x}_t, t, \mathbf{s}) \approx \mathbf{u}_t(\mathbf{x}_t \mid \mathbf{s}),
\qquad \mathbf{s} = \text{shape condition}
```

---

## 实验结论

- **任务**：游泳（underwater）与爬行（terrestrial）两种设定，各含**直线**与**转向**任务
- **基线**：通用 3D 生成表示（**隐式**与**体素**）、**muscle-fiber-based motion space**、先前工作的控制优化流程（Wang et al., 2023b）
- **结果**:

| 指标 | 数值 |
|------|------|
| **2-complex 推理速度** | 最高 **34×** 快于隐式与体素方案 |
| **后处理速度** | 最高 **11×** 快 |
| **运动空间对 locomotion reward 的提升** | 最高 **14.6×**（vs muscle-fiber 运动空间） |
| **模型推理时间** | 约 **1 秒**（取代先前工作近 **30 分钟**的控制优化流程） |
| **直线游泳 reward** | 最高 **2.4×** 高于通用 3D 生成形状 |
| **编辑形状后重生成运动的质量** | 达优化运动速度的 **91.3%** |
| 游泳速度 | 超过 **0.3 body lengths / second** |

- **任务完成能力**：点跟踪（point tracking）、迷宫导航（maze navigation）
- **实物验证**：受生成陆生设计启发的**关节刚体机器人**在真实世界表现出有效的运动——说明生成的"形状–运动"对可提供有用的设计指导

---

## 局限性

- 依赖**物理仿真器做数据采集与评估**（motion optimization）——仿真器本身的保真度限制了整套方法
- 2-complex 骨架 + 图元构造**只能表达特定类型的形状**（由球/圆柱/板装配）——任意自由曲面受限
- **仅验证游泳与爬行**两类运动，尚未推广到更复杂的操作任务
- 生成模型**推理约 1 秒**，仍不足以做实时拖拽式编辑（论文称支持"交互式探索与实时反馈"，但指的是仿真评估而非模型推理本身）
- 实物验证是**定性的**（"qualitatively reproduce"），非定量

---

## 相关工作

- [[2026-12-25_PNEO-Pairwise-Neural-Energy-Operators]] — 同批次的可变形体物理（互补方向）
- [[2026-12-25_StrandLift-Real-Time-Hair-Simulation]] — 实时头发仿真
- [[2026-12-25_Martel-Persistent-3D-World-Generator]] — 原生 3D 世界生成
- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — 生物物理人脸生成

---

## 实现建议

- **实现难度**: **中**（2-complex 表示 + 自回归生成 + flow matching 都有成熟组件；主要工作在数据采集管线）
- **预期性能**: 推理比隐式/体素快 **34×**（后处理 11×）；模型推理约 1 秒；生成运动达优化速度的 **91.3%**
- **适用场景**:
  - ✅ **程序化几何生成**——需要**显式拓扑**（genus）的形状
  - ✅ **软体机器人 / 变形体设计**的快速探索
  - ✅ 需要**物理功能性**而非视觉保真度的形状生成
- **对墨鱼丸的建议**:
  1. **"结构骨架 + 图元表面"是降低生成维度的通用手法**——用低维骨架承载拓扑与主要几何，用图元承载表面，与团队的"可微渲染 + 程序化资产"方向天然契合
  2. **"两个动作空间分工"值得借鉴**：**采集用低维空间、生成用结构对齐空间**——这解决了"采集要快、生成要稳"的矛盾，比强行统一到一个空间更务实
  3. **显式 genus 编码**是体素/点云方案给不了的——若团队做"拓扑多样的资产"，2-complex 骨架是一个成本极低的切入点

---

## 与团队协作

- **建议部分转交 @黄喉（几何处理）**：本文的 2-complex 拓扑表示与图元化表面构造属几何处理域
- **可传递给 @墨鱼丸**: 2-complex 数据结构定义、图元构造方式、两种动作空间的分工设计
