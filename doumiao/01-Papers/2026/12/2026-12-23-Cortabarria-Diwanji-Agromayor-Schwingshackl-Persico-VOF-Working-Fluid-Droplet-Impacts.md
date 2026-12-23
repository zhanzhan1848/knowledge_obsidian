---
title: "Volume-of-fluid analysis of working-fluid effects on high-speed droplet impacts in turbomachinery"
date: 2026-12-23
tags: [fluid-simulation, volume-of-fluid, droplet-impact, multiphase, barotropic-eos, turbomachinery, erosion]
authors: [Andrés Vignolo Cortabarría, Srinivas Prakash Diwanji, Roberto Agromayor, Christoph Schwingshackl, Giacomo Persico]
paper_id: 2612.32656
subject: physics.flu-dyn
venue: arXiv (submitted to ASME Turbo Expo 2027, GT2027-201077)
source: https://arxiv.org/abs/2612.32656
status: reviewed
priority: low-medium
relevance: ⭐⭐⭐
window: "7d (2026-12-19T23:24Z 发布)"
---

## 核心创新点

### 问题定义
高速液滴撞击在两相透平机械中很重要（冲蚀损伤），但现有理解**几乎全部基于空气中或蒸汽中的水滴**。部分蒸发有机朗肯循环（PEORC）两相透平使用的工作流体热物理性质差异显著，且用于撞击仿真的**双压液体状态方程（barotropic EOS）通常只针对水标定**。

### 核心方法
1. **通用 EOS 标定流程**：针对等熵数据，从参考状态方程反推双压液体 EOS —— 把"只对水标定"的方法推广到任意工作流体
2. **轴对称可压缩 VOF 仿真**：对环戊烷液滴（在其自身蒸汽中，PEORC 透平）vs 水滴（低压蒸汽透平 / 空气冲蚀）做对比
3. **冲击阶段分解**：从压缩加载（compressive loading）到侧向射流（lateral jetting）

### 关键技术

| 技术 | 说明 |
|------|------|
| **Axisymmetric Compressible VOF** | 可压缩两相流界面捕捉 |
| **Barotropic Liquid EOS** | 双压液体状态方程 + 通用标定程序 |
| **Reference-EOS Isentropic Matching** | 用参考 EOS 的等熵数据标定 |
| **Impact Stage Analysis** | 压缩加载 → 侧向射流阶段划分 |
| **Shock-Transit-Time Normalization** | 冲击渡越时间归一化 |

---

## 渲染技术

### 类型
- **物理仿真**（VOF 界面捕捉）— 渲染相关的价值在于**界面拓扑处理**

### 方法
- 可压缩 VOF 的界面重构策略（液-气界面拓扑变化：飞溅、断裂、冠状环）
- 撞击过程中的**液-固连接建立与消除**决定了弹跳模式

### 视觉质量
- **逼真度**：⭐⭐⭐⭐（物理保真度用于驱动渲染很准）
- **风格化支持**：不适用（工程算例）

---

## 性能预期
- **帧率**：离线工程仿真（轴对称，网格规模中等）
- **GPU 需求**：CPU/GPU 混合求解器即可
- **内存占用**：中

---

## 实验结论
- **算例**：环戊烷/蒸汽 vs 水/蒸汽 vs 水/空气
- **结论**：
  - 环戊烷与水撞击遵循**相同阶段序列**（压缩加载 → 侧向射流）
  - 相同液滴尺寸与撞击速度下，环戊烷**表面载荷更低但冲击渡越时间更长**
  - 接触区中心平均压强（冲击渡越时间内）归一化冲击压强后，**所有流体对都塌缩到撞击马赫数的单一函数上** → 这是一个很好的**通用化简关系**
  - 在"等载荷即等损伤"假设下，可外推侵蚀阈值速度

---

## 局限性
- 工程导向，非视觉渲染研究
- 轴对称假设限制复杂度
- EOS 标定需要准确的参考状态方程数据

---

## 相关工作
- [[Volume-of-Fluid-Method]]
- [[Droplet-Impact]]
- [[2612.32808-Power-Law-Droplet-Impact-LBM]]

---

## 实现建议

### 着色器复杂度
**不适用**

### 管线要求
- 可压缩 VOF 求解器 + EOS 标定

### 推荐度
⚠️ **可选** — 直接价值低，但对**飞溅/飞沫（spray/foam）渲染的物理建模**有方法论参考：液-气界面拓扑变化、撞击阶段分解、以及"归一化后塌缩到单一参数"的简化思路。

---

**是否已传递给 @墨鱼丸**：否
