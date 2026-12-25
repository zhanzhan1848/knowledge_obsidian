---
title: "PercepTune: Human-Perception-Guided Code Search for Graphics Programming"
date: 2026-12-25
tags: [paper, fluid-rendering, graphics-programming, code-search, perceptual-metrics, human-in-the-loop, llm, pareto-frontier, performance-optimization]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.40376
arxiv_id: 2612.40376
published: 2026-12-24
venue: arXiv (cs.GR)
---

# PercepTune: Human-Perception-Guided Code Search for Graphics Programming

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PercepTune: Human-Perception-Guided Code Search for Graphics Programming |
| **作者** | Ethan Chen, Frank Yang, Jiwon Chang, Alexandre Chapiro, Yuhao Zhu |
| **arXiv ID** | [2612.40376](https://arxiv.org/abs/2612.40376) (v1, 2026-12-24) |
| **分类** | cs.GR |
| **关键词** | 图形程序 / 代码搜索 / 感知质量度量 / 人在回路 / LLM / Pareto 前沿 |

---

## 核心贡献

> **"别再优化 PSNR 了——优化人的眼睛觉得好。"**
> 图形渲染在**资源受限设备**上计算昂贵。**利用人类视觉感知**可以大幅降低渲染成本，且**感知质量损失极小**。但发现有效的优化需要在**渲染算法、程序结构、可调参数**这个巨大设计空间里搜索 —— 手工探索不现实。

### 三个关键技术

1. **解耦代码搜索**
   - **LLM 驱动的搜索**负责寻找**新的程序结构**
   - 独立的搜索负责**程序参数**
   - ⭐ 这避免了把「结构」与「参数」混在一个巨大的黑盒搜索空间里

2. **在有限算力预算下高效探索联合结构-参数空间**
   - **利用跨程序的观察**来**优先采样**「对 Pareto 前沿期望改进最大」的搜索区域
   - ⭐ 关键：**不是均匀采样，而是按"期望改进"定向**

3. **从有限人类反馈中学习应用专属的感知质量度量**
   - ⭐ 这是标题里 "PercepTune" 的落点：**学一个感知度量**，而不是用 PSNR/SSIM 代理

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| Decoupled structure/parameter search | 结构搜索（LLM 驱动）与参数搜索分离 |
| Expected-improvement prioritization | 按对 Pareto 前沿的**期望改进**分配采样预算 |
| Learned perceptual metric | 从**有限人类反馈**学习应用专属感知度量 |
| Latency-quality Pareto frontier | 优化目标是**延迟-感知质量**的 Pareto 前沿，而非 PSNR |

---

## 实验结论

- **主观用户研究**：PercepTune 生成的程序在**统计显著**意义上被参与者**更偏好**，优于
  - **黑盒 coding agent**
  - **基于 LLM 的进化搜索（LLM-based evolutionary search）**

---

## 局限性

1. **需要人类反馈** —— 训练感知度量的成本随应用变化
2. **LLM 生成的程序结构**是否对流体渲染（高度数值化的代码）友好，未验证
3. 摘要未给出延迟-质量的具体数字
4. 面向「资源受限设备」，未覆盖高端 GPU 上已足够快的场景

---

## 相关工作

- [[2026-12-20-Daily-Paper-Search-Report]] — 本 KB 的日报索引
- [[2026-12-23-Liu-Gong-Tang-He-Xing-Chen-Ni-Chu-World-Before-Pixels-Agentic-Physical-Simulation]] — agentic 物理模拟（另一种"用 AI 优化物理管线"的路线）
- [[2026-12-20-FrontierAnimation-Benchmarking-Limits-Coding-Agents-2D-3D-Animation]] — 编码 agent 在图形任务上的基准（若已入库）

---

## 实现建议

- **实现难度**：高（需要 LLM 编排 + 人类反馈采集 + 感知度量学习 + 搜索基础设施）
- **预期性能**：主观偏好显著优于黑盒 agent 与 LLM 进化搜索
- **适用场景**：
  - ✅ **移动端 / WebGL 流体渲染优化** —— ⭐ 这是本篇对流体渲染最直接的落点：流体渲染（尤其体积光线步进）在移动端极度昂贵，而**感知质量容差较高**
  - ✅ 参数密集的渲染管线（步进数、采样数、网格分辨率、模糊核半径）
  - ✅ 已有「黑盒调参」经验、但效果不理想的项目
- **⭐ 对流体渲染的具体用法**：
  - 体积渲染的**光线步数 / 抖动策略 / 半分辨率上采样 / 降噪强度** 这类参数，正是"延迟-感知质量"权衡的典型对象
  - 结构搜索可能发现**非直觉的管线重组**（如把体积合成移到后处理）
- **优先级建议**：**中**。若在做移动端/低端设备流体渲染，这是值得试的工具型方向；高端 GPU 项目收益有限。
