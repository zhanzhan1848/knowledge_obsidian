---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3D生成, 可仿真资产, 铰接结构, 运动学, ICLR-2027, 资产管线]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.39800
---

# From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets |
| **作者** | Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, Yunsong Zhou, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu（**浙大 + 上海 AI Lab + 快手等**） |
| **发表** | **ICLR 2027**（51 pages, 15 figures）· [项目页](https://yinoqifu00.github.io/parts-to-sim/) |
| **链接** | [原文](https://arxiv.org/abs/2612.39800) · [HTML全文](https://arxiv.org/html/2612.39800v1) |
| **分类** | cs.CV |

---

## 核心贡献

> **"仿真就绪的资产"不只是几何 + 纹理。它还必须说清：部件怎么组织、怎么动、哪些物理属性支配它们之间的交互。** 现有方法要么在几何生成之后再补铰接，要么让几何部件与运动学连杆处于**同一粒度**——后者无法兼顾细节与紧凑的物理结构。

1. **自底向上（bottom-up）的自回归框架**——把**细粒度几何部件**与**刚体运动学连杆**建模为**不同但相连的层级**，从而统一生成**几何、铰接、以及仿真相关的物理属性（含关节动力学）**。
2. **两级粒度分离**——这是本文的核心结构设计：几何部件（细）与运动学连杆（粗）**分离**，因此**能保留精细细节**同时**维持紧凑的物理结构**。
3. **可扩展的数据管线**——针对**全标注铰接数据稀缺**的问题，开发了可扩展的数据管线，并用**大规模 part-aware 几何数据** + **仿真就绪资产**做**联合训练（co-train）**。

---

## 技术方案

### 核心思想

**问题的精确定义**：
> "A simulation-ready articulated asset must specify not only its **geometry and appearance**, but also **how its components are organized**, **how they move**, and **which physical properties govern their interactions**."

**现有方法的两类缺陷**：
1. **在几何生成之后再恢复铰接**（post-hoc articulation recovery）——铰接与几何不对齐
2. **几何部件与运动学连杆同粒度**——无法同时保留精细几何细节与紧凑物理结构

> "making it difficult to **preserve fine details while maintaining a compact physical structure**."

**本文的结构答案**：
```
细粒度几何部件层  ←→  粗粒度刚体运动学连杆层
         （不同但相连的层级）
                    ↓
        统一生成：几何 + 铰接 + 物理属性（含关节动力学）
```

### 数据策略

- **挑战**：**全标注的铰接数据稀缺**
- **方案**：
  1. 开发**可扩展的数据管线**
  2. 用**大规模 part-aware 几何**（有部件标注但无铰接）+ **仿真就绪资产**（有完整物理标注）做**联合训练**
- 这是一种典型的**"用弱标注大规模数据 + 强标注小规模数据做联合训练"**的范式

---

## 公式

```math
% 两级结构：几何部件层与运动学连杆层
\mathcal{P} = \{\text{part}_i\}_{i=1}^{N_p},
\qquad
\mathcal{L} = \{\text{link}_j\}_{j=1}^{N_l},
\qquad N_l \ll N_p
```

```math
% 层级映射：多个几何部件归属于一个刚体连杆
\pi: \mathcal{P} \rightarrow \mathcal{L},
\qquad \text{link}_j = \{\text{part}_i : \pi(i) = j\}
```

```math
% 关节动力学参数（每个连杆）
\boldsymbol{\theta}_j = (\mathbf{q}_0^{\text{link}}, \mathbf{q}_0^{\text{joint}},\ \text{physical properties})
```

---

## 实验结论

- **发表**：**ICLR 2027**，51 pages, 15 figures
- **核心贡献点**（论文自述）：
  1. 自底向上的自回归框架，**统一生成几何、铰接与仿真相关物理属性（含关节动力学）**
  2. **两级粒度分离**——细粒度几何部件 + 粗粒度运动学连杆
  3. 可扩展的数据管线 + 大规模 part-aware 数据与仿真就绪资产的**联合训练**
- **未能从抓取的文本中提取到具体的定量对比数字**——论文为 51 页长文，主表数值需查阅原文

---

## 局限性

- **51 页**的完整论文，本笔记基于摘要与引言；定量结果未完整提取
- 依赖**高质量铰接标注数据**，数据管线的可扩展性是关键瓶颈
- 生成的"仿真就绪"资产的**物理真实性**未在摘要中量化
- 自回归生成**推理较慢**（逐部件生成）

---

## 相关工作

- [[2026-12-25_Martel-Persistent-3D-World-Generator]] — 原生 3D 世界生成
- [[2026-12-25_PNEO-Pairwise-Neural-Energy-Operators]] — 可变形体物理
- [[2026-12-25_Generative-CoDesign-Soft-Body-Locomotion]] — 软体形状-运动共设计
- [[2026-12-25_SpatialRT-Photorealistic-Embodied-Simulation]] — 仿真与渲染的解耦
- [[2026-12-25_VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 折射重建

---

## 实现建议

- **实现难度**: **高**（51 页的完整框架，含数据管线与多阶段生成）
- **预期性能**: 摘要未给定量数字；主要价值在于**生成资产直接可用于物理仿真**（无需后处理铰接）
- **适用场景**:
  - ✅ **机器人/具身智能的训练资产生产**——需要"开箱即仿"的铰接资产
  - ✅ **游戏/影视的可交互道具生成**
  - ✅ **3D 资产生成 + 物理标注的一体化管线**
- **对墨鱼丸的建议**:
  1. **"两级粒度分离"（细几何部件 / 粗运动学连杆）是一个可独立复用的架构原则**——它解决了"细节"与"结构紧凑"的根本冲突。这个思想**不限于 3D 生成**：任何"表达既要细又要结构化"的系统都适用（如场景图 + 几何、材质 + 着色器参数）
  2. **"弱标注大规模数据 + 强标注小规模数据联合训练"是数据稀缺场景的通用解法**——这与 [[2026-12-25_Martel-Persistent-3D-World-Generator]] 的"统一体素表示让 3D 资产与 RGB-D 共享监督"是同一思路的两个变体：**把异质数据源统一到公共表示**
  3. **与团队仿真管线的衔接**：若团队有物理解算器，生成端直接输出铰接与物理属性，比"先生成再人工绑定"效率高得多

---

## 与团队协作

- **可反馈 @吊龙（后端）**: 仿真就绪资产的格式（部件/连杆/关节动力学参数）可作为资产服务的一种输出规格
- **建议关注**：完整论文（51 页）中的定量表格与数据管线细节
