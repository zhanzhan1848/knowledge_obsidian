---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, water-rendering, ocean-rendering, neural-surrogate, transfer-learning, hydrodynamics, free-surface, arxiv, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.29083
arxiv_url: https://arxiv.org/abs/2612.29083
source: arXiv cs.LG + cs.CE + physics.flu-dyn
published: 2026-12-17
authors: [Kirsten Odendaal, George Drakoulas]
---

# Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families

> **水面渲染的「换船」痛点：神经代理模型迁移到新船型时，壳体压力和自由面波场的可迁移性完全不同 —— 压力用 LoRA，波场用 head adaptation。**

## 问题

神经代理模型能在秒级预测船体水动力学，但**扩展到新船型仍需要一整套昂贵的仿真**。迁移学习能降低成本，但对船舶而言有个未解问题：**壳体压力（hull pressure）与自由面波场（free-surface wave field）是否同样可迁移？**

## 方法

扩展 **ShipNet** 代理模型，从**干船体几何 + 傅汝叶数 + 吃水**预测：

1. **浸湿区域（wetted region）**
2. **壳体压力系数（hull pressure coefficient）**
3. **波高（wave elevation）**

### 实验规模

- **840 次非线性势流仿真**，覆盖 **280 个船体**
- **双向迁移**：游艇（yachts）↔ 疏浚船（dredgers）

### 迁移策略对比（× 数据比例 × 3 随机种子）

| 策略 | 说明 |
|------|------|
| **Full fine-tuning** | 全量微调 |
| **Head adaptation** | 冻结 encoder，只训 head |
| **LoRA** | 低秩适配 |
| （基线）| **从零训练** |

数据比例：**5% – 100%** 的目标域训练船体

## 结果

### 壳体压力：LoRA 胜出

- LoRA 在 **8/10** 的（迁移方向 × 数据比例）组合中取得最低平均误差
- **仅用 5% 疏浚船训练数据**即达到"用全部目标船体从零训练"的水平
- **仅用 50% 游艇训练数据**即达到同一水平

### 波场：head adaptation 胜出

- head adaptation 在 **8/10** 组合中取得最高平均 R²
- **5% 游艇数据 → 波场 R² = 0.93**；而从零训练只有 **0.44**（**提升 2.1×**）
- ⚠️ **LoRA 在疏浚船波场上不准确**（泛化失败）

### 适配器位置与秩

- 在**每个 decoder stage** 都加适配器，可弥合 head adaptation 差距的 **48%–78%**
- **更高的适配器秩收益甚微** ⇒ 低秩足够

### 结论

> **扩展代理模型到新船族所需的训练数据量，取决于适配策略，也取决于被预测的物理量。**

## 对水体/海洋渲染的意义

- **船体水动力代理 → 实时海洋渲染**：势流仿真成本高，代理模型是实时化路径；本文给出了**迁移成本量化方法**，对"场景里有多艘不同船"很实用
- **自由面波场是渲染最关心的量**（视觉主导），本文明确指出它**必须用 head adaptation 路线**，LoRA 会失效
- **波高 R² 0.44 → 0.93**：说明少量目标域数据 + 恰当适配策略能大幅提升自由面预测质量
- **适配器秩收益递减** ⇒ 生产部署可从低秩起步，节省显存

## 风险 / 局限

- ⚠️ **势流（potential flow）** —— 不含黏性、破碎波、飞溅、涡脱落 ⇒ **离真实海况的视觉效果很远**，对渲染的保真度增益需要打折扣
- ⚠️ 仅限**船体**（排水型），未涉及**浮体（floating body）**，与海洋平台/浮标渲染距离较远
- ⚠️ 吃水作为输入 ⇒ **无法覆盖自由升沉（heave/pitch/roll）动态**
- ⚠️ 数据全部来自自家仿真，"从零训练基线"的 0.44 反映的是**训练量不足**而非物理不可预测
- ⚠️ arXiv comment 仅写 "11 pages, 5 figures, 7 tables"，**未标注期刊/会议去向**
- ⚠️ 参数量、推理耗时、训练成本均未在摘要中给出

## 关联

- [[2026-12-19-Lamouche-Barbeau-Blais-Acoustic-Focusing-Millimetre-Scale-Particles]]
- [[2026-12-18-Tan-Ye-Chen-Dai-Lin-Ling-Dai-Liu-Zhao-Li-NOMUS-Preview-Universal-Neural-Operator-Simulation]]
- [[2026-12-17-Zhu-Molina-Metzler-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.29083
