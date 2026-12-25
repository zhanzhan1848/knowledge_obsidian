---
title: "Realistic Composite Fabrics"
date: 2026-12-25
tags: [paper, fluid-rendering, cloth-simulation, material-point-method, implicit-solver, admm, contact, plasticity, compaction, two-way-coupling]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.25751
arxiv_id: 2612.25751
published: 2026-12-16
venue: arXiv (cs.GR / cs.CV / cs.RO)
---

# Realistic Composite Fabrics

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Realistic Composite Fabrics |
| **作者** | Zixuan Lu, Zhiyong He, Dewen Guo, Xiang Feng, Chun Yuan, Yanjia Huang, Huamin Wang, Chenfanfu Jiang, Yin Yang |
| **arXiv ID** | [2612.25751](https://arxiv.org/abs/2612.25751) (v1, 2026-12-16) |
| **分类** | cs.GR（主）/ cs.CV / cs.RO |
| **篇幅** | 27 页，29 图，5 表 |
| **关键词** | 布料模拟 / MPM / 隐式求解器 / 接触 / 塑性 / 压实 |

---

## 核心贡献

> **"复合织物的外观来自两种材料同时作用——而这两种材料恰好属于两种完全不同的模拟 regime。"**
> 被子、枕头、羽绒服是**复合织物**：缝成腔室的织物外壳，里面装着**松散且高度可压缩**的填充物。**只给压力**外壳会像气球一样瘫软；**只给填充物**会散成絮状。两者必须同时求解。

### 核心矛盾：两个 regime，两套解法

| 组成部分 | 物理 regime | 需要的解法 |
|---------|------------|-----------|
| **薄织物外壳** | 薄、需稳健接触 | **隐式壳求解器 + 增广拉格朗日接触** |
| **松散填充物** | 大塑性变形的体积材料 | **隐式 MPM（Material Point Method）** |

### 核心机制：Consensus ADMM

> **"每一帧内，整个填充物都作用在织物上，而界面交换的动量由构造保证守恒。"**

具体流程：

1. 靠近织物的每个填充物粒子获得其**步末位置的一份副本**
2. 壳求解器把这个副本当作**厚接触点**处理
3. **MPM Lite** 步把粒子拉向该目标（**二次型目标函数**）
4. ⭐ **两个求解器都保持隐式**
5. ⭐ **界面动量守恒由构造保证**（conserved by construction）

### 附加贡献：无初始状态问题的解法

复合织物**没有明显的初始状态**（没法从"自然状态"起步）：

- **无下垂初始化（sag-free initialization）**：从**平铺缝纫版型** + **目标压力**出发
- **前向问题**：只给外壳充气到目标形状
- **逆问题**：求解填充物的**静止态（rest state）**，使该形状成为耦合系统的**静力平衡**
- ⭐ 结果：**缝纫版型 → 立即可模拟的资产**

### 纤维填充物模型

- **van Wyk 压实（compaction）** —— 纤维网络的经典压实律
- **Cap plasticity**（上限塑性）
- **慢回弹（slow re-loft）** —— 纤维网络的缓慢恢复

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| Implicit shell solver | 薄织物外壳，全程隐式 |
| Augmented Lagrangian contact | 稳健处理薄壳接触 |
| Implicit MPM（MPM Lite） | 填充物的体积材料模拟 |
| Consensus ADMM | ⭐ 核心耦合机制，把两个隐式求解器协调起来 |
| Quadratic contact target | MPM 步的拉近目标 |
| Momentum-conserving interface | 界面动量交换守恒 |
| Sag-free initialization | 从缝纫版型无下垂起步 |
| Forward–inverse rest-state solve | 逆问题求填充物静止态 |
| van Wyk compaction | 纤维压实律 |
| Cap plasticity | 上限塑性（不可无限压缩） |
| Slow re-loft | 纤维网络慢恢复 |

---

## 实验结论

- **展示对象**：被子（quilts）、枕头（pillows）、羽绒服（down coats）、铺好的床（dressed bed）
- 27 页 / 29 图 / 5 表，说明有充分的定量与定性评测
- 摘要未给出具体数值指标

---

## 局限性

1. **不含流体**——但**填充物的压实/塑性模型与流体的可压缩性有类比价值**
2. 两次求解（壳 + MPM）耦合 ⇒ 计算成本较高（27 页暗示有性能表）
3. 需要手工/自动准备缝纫版型几何
4. 摘要未给出与现有布料模拟器的定量对比数字

---

## 相关工作

- [[2026-12-25-Liang-Chen-Yang-Jiang-GPU-Multigrid-Preconditioning-Mixed-Variational-FEM-Frictional-Contact]] — 同组（Yin Yang / Chenfanfu Jiang）的 GPU 预条件子路线
- [[2026-12-23-Zhao-Yu-Righetti-Khadiv-EnJade-Coupled-Multi-Joint-Deformable-Contact]] — 可变形接触
- [[2026-12-23-Nagano-Koshikawa-Du-Fukami-Evolutional-ML-Global-Field-Reconstruction-Transient-Flows]] — 瞬态流场重建
- [[2026-12-10-Epic-Neural-Cloth-Self-Intersection-Early-Prevention]]（若已入库）— 布料自交处理

---

## 实现建议

- **实现难度**：高（两个隐式求解器 + ADMM 协调 + 纤维本构）
- **预期性能**：摘要未给数值；隐式 + ADMM ⇒ 成本不低
- **适用场景**：
  - ✅ 高保真布料（被子/枕头/羽绒服）
  - ✅ **可压缩填充物的本构建模**（对流体中气泡群、泡沫、多孔介质有类比）
  - ⭐ **对流体渲染的迁移点**：
    - **纤维压实律（van Wyk）** 可以迁移到 **泡沫/气泡填充层** 的密度演化建模
    - 「**从无明显初始状态的资产出发**」的思路，对**流体模拟的初始化**（尤其多相流、泡沫）有启发
    - **MPM Lite** 作为体积材料的轻量隐式版本，对**可压缩流体（气体、泡沫）**可能比标准 MPM 更可用
  - ⚠️ 不是流体渲染论文，直接相关性低
- **优先级建议**：**低**。作为材料模拟方法论收录；仅在涉及可压缩介质/泡沫建模时值得回看。
