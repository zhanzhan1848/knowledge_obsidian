---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, siggraph-asia-2026, force-control, video-generation, autoregressive, knowledge-distillation, wind-effects, fluid-adjacent, streaming, real-time]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3829340.3842318
---

# Streaming Video Generation with Streaming Force Control (StreamForce)

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Streaming Video Generation with Streaming Force Control |
| **作者** | Hanhui Wang, Yiming Xie, Haiwen Feng, Zhaoyang Lv, Shenlong Wang, H. W. Jiang（**Neu-Vi**） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（2026-11-30） |
| **DOI** | [10.1145/3829340.3842318](https://doi.org/10.1145/3829340.3842318) |
| **项目页** | https://neu-vi.github.io/StreamForce/ |
| **关键词** | force control, wind effects, knowledge distillation, autoregressive video generation, real-time video generation |

---

## 核心贡献

> **把"力"（接触力 + 体风力）统一成一个**流式控制信号**，用**知识蒸馏**把双向（离线、慢）力条件生成器压成**因果自回归**（实时、快）模型 —— 单 GPU **16.6 FPS**，而基线延迟高 1–2 个数量级。**

1. **统一力表示（unified force representation）** —— 此前工作为不同力类型**分别训练模型**、或假设**固定力**、或依赖**非因果**处理；本文把**面内接触力**与**体风力（bulk wind）**统一为同一个控制信号通道。
2. **因果 + 统一** —— 模型对**局部与全局、时变**的力都能连贯响应。
3. **蒸馏管线** —— 从双向力条件视频生成模型蒸馏出可流式、力可控的版本，兼得自回归效率与力响应性。
4. **实时性** —— 单 GPU **最高 16.6 FPS**，在光度与动态写实性上保持稳定。

---

## 技术方案

### 核心思想

**问题**：力驱动的视频生成（用于特效、交互控制）存在三重矛盾：
- **多力类型**：接触力（局部）与风力（全局）通常需要**不同模型**
- **时变力**：真实交互中力是连续变化的，预训练时**假设固定力**的模型无法处理
- **延迟**：双向（non-causal）扩散模型需要完整序列 ⇒ 无法用于实时交互

**解法**：
```
① 统一力表示 → 单一控制信号通道（接触力 + 体风力同构化）
② 知识蒸馏 → 从双向 teacher 蒸馏因果自回归 student
③ 自回归 + 因果 → 每帧只依赖历史帧 + 当前力信号 ⇒ 可流式输出
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **统一力表示** | 把面内接触力与体风力编码成同一种控制信号，避免多模型切换 |
| **因果自回归骨干** | 每步只消费已生成的帧 + 当前控制信号 ⇒ 支持流式/实时 |
| **知识蒸馏管线** | teacher：双向（离线）力条件生成器；student：因果自回归；蒸馏后保留力响应性 |
| **时变力响应** | 逐时刻注入当前力 ⇒ 无需预知未来力 |
| **实时推理** | 单 GPU 达 16.6 FPS |

---

## 实验结论

- **对比对象**：此前的双向力条件方法（离线，延迟高 1–2 个数量级）
- **结果**：StreamForce 在质量上**优于或持平**这些离线基线，同时延迟低 1–2 个数量级
- **硬件**：单 GPU

---

## 局限性

- 摘要层面信息有限，**具体数据集、PSNR/SSIM/FID、力类型枚举、蒸馏损失形式均未在本笔记覆盖范围内核实**（SIGGRAPH Asia 正式版有完整 PDF，本笔记基于 OpenAlex 摘要）
- **16.6 FPS** 对严格实时（60 fps）仍有距离
- 生成质量仍受限于视频扩散模型的本质（长时序一致性、细几何）

---

## 与流体渲染的关系（豆苗评注）

**这不是一篇流体论文，但它是"流体特效的实时交互生成"这条路线上的一篇代表作，值得单独记录。**

关键点在于**"bulk wind"（体风力）**——这是**流体对可变形/轻质物体的作用**。传统的做法要么用**物理引擎 + 渲染**（离线、慢），要么用**视频扩散模型**（快但无交互性）。StreamForce 走的是第三条路：**把物理量（力）作为控制信号**，让生成模型**因果地**响应它。

与本领域主流的几条路线对比：

| 路线 | 代表 | 交互性 | 物理正确性 | 实时性 |
|------|------|--------|-----------|--------|
| 物理引擎 + 渲染 | MantaFlow / Blender | ✅ 高 | ✅ 高 | ❌ 需烘焙 |
| 视频扩散生成 | [[FluidGen]], [[SketchFluid]] | ❌ 低 | ⚠️ 弱约束 | ❌ 慢（非因果） |
| **力信号 + 蒸馏自回归** | **StreamForce** | **✅ 中高** | ⚠️ 蒸馏继承 | **✅ 16.6 FPS** |

**可迁移的技术点**：
1. **"物理量作为控制信号"** —— 把力/速度/温度作为扩散模型的**条件通道**，而不是作为"物理引擎输出"。这是绕开"物理引擎太慢"的实用路径，与[[Physics Foundation Models - Fluid Control]]、[[2026-12-17-Jin-Chang-Wang-Hu-Xie-SketchFluid-Controllable-Fluid-Motion-Video-Diffusion]]同属一条线。
2. **蒸馏保真 vs 因果性** —— 用**双向 teacher → 因果 student**的蒸馏换实时性，这是"物理正确的离线结果 → 实时交互"的**通用配方**，值得在流体的交互式预览（如可交互水景、VR 中的流体）中直接复用。
3. **统一多力类型** —— 对流体而言，"接触力 + 体风力"的统一思路对应**边界驱动 + 体积驱动**的统一：例如 SPH 粒子系统的"外界碰撞力"与"风场体积力"，若能用同一信号通道表达，可显著简化交互式流体编辑器的接口设计。

---

## 相关工作

- [[FluidGen: Physics-Aware Fluid Video Generation]]
- [[SketchFluid: Controllable Fluid Motion via Video Diffusion]]
- [[OuroWorld: Looping Cinemagraphs]]
- [[Physics Foundation Models for Fluid Control]]
- [[StreamForce]]（本文）

---

## 实现建议

- **实现难度**：**高**（需自建双向力条件 teacher、双阶段蒸馏训练、流式推理管线）
- **预期性能**：单 GPU 16.6 FPS
- **适用场景**：
  - ✅ 实时**可交互**的力驱动视觉特效（布料被风/手推动）
  - ✅ VR / 游戏中的**用户施加力 ⇒ 即时视觉反馈**
  - ✅ 作为离线物理渲染结果的**实时替代/预览层**
- **推荐度**：⚠️ —— 本身不是流体方法，但"**物理量作控制信号 + 蒸馏换实时性**"这条路径值得跟进
