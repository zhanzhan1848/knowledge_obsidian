---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, gaussian-splatting, rasterization, optimization, training-efficiency, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.29510
---

# InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training |
| **作者** | Jongyoon Kim 等 |
| **发表** | arXiv 2026（cs.CV; cs.GR） |
| **链接** | [原文](https://arxiv.org/abs/2612.29510) |
| **DOI** | 10.48550/arXiv.2612.29510 |
| **项目页** | https://jonggul2.github.io/instantgs/ |
| **arXiv ID** | 2612.29510 (2026-12-17, v1) |

---

## 核心贡献

> 不依赖任何预训练重建模型，通过**证据引导的密度控制 + GPU 执行层面的协同重设计**，把 3DGS 单场景训练从分钟级压到 **亚秒级**（0.31–0.60 秒，RTX 5090）。

1. **Evidence-guided density control**：用训练过程中累积的统计量选择性地创建/剪枝 Gaussian，**在不额外渲染**的前提下减少参与渲染和更新的 Gaussian 数量。
2. **系统级优化**：从同步、内存流量、冗余计算三个方向对训练流水线做协同优化。
3. **高效多视图光栅化**：支持更大 batch 与更少优化迭代。
4. **可扩展到动态场景**：支持在线静态场景重建与**实时流式 4D 重建**。

---

## 技术方案

### 核心思想

3DGS 的实时渲染质量已很成熟，但**逐场景训练**仍是交互式重建的瓶颈。InstantGS 不走"预训练大模型"路线，而是从**算法-系统协同设计**入手：

| 层面 | 常规做法 | InstantGS 做法 |
|------|---------|--------------|
| 密度控制 | 每 N 步渲染一次全图来统计梯度/不透明度 | 复用训练中已累积的统计量（evidence），零额外渲染成本 |
| 同步 | 每步大量 kernel launch + 全局同步 | 协同优化减少同步点 |
| 内存 | 稠密中间缓冲 | 降低内存流量 |
| 光栅化 | 标准 3DGS rasterizer | 高效多视图光栅化 → 更大 batch、更少迭代 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **Evidence-guided density control** | 关键点：不额外渲染。统计量在训练过程中顺带累积，因此密度剪枝/创建的"证据获取"是**免费的** |
| **多视图光栅化** | 面向训练场景重写，目标是吞吐而非单帧延迟 |
| **协同系统优化** | 同步减少 + 内存流量降低 + 冗余计算消除三管齐下 |
| **流式 4D 重建** | 训练速度足够快时，可在线增量拟合动态场景 |

### 关键数值

| 指标 | 结果 |
|------|------|
| 平均训练时间（3 个标准 benchmark，RTX 5090） | **0.31 – 0.60 秒** |
| 相对原始 3DGS 加速 | **960 – 2900×** |
| 相对 LiteGS 加速 | **49 – 66×**（同等渲染质量） |

---

## 公式

```math
T_{\text{train}} = T_{\text{raster}} + T_{\text{opt}} + T_{\text{densify}}
\;\approx\; \frac{1}{R}\sum_{i=1}^{R} T_i^{\text{frame}} + N_{\text{iter}} \cdot T_{\text{step}}
```

其中 evidence-guided density control 使 $T_{\text{densify}}$ 的**探测成本**不再包含额外渲染（$T_{\text{frame}}$ 项），从而 $R$（渲染帧数）大幅下降。

---

## 实验结论

- **数据集**: 3 个标准 3DGS 训练 benchmark
- **基线**: 原始 3DGS、LiteGS
- **结果**: 0.31–0.60 s/场景，960–2900× / 49–66× 加速，质量相当

---

## 局限性

- 结果基于单张 RTX 5090，消费级 GPU 上绝对时间会放大但加速比应保持。
- "亚秒训练"意味着超参需要高度依赖 evidence 统计量，调参空间可能与常规 3DGS 不同。

---

## 相关工作

- [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]
- [[2026-12-21-GS-Filter-Neural-Screen-Space-AA-3DGS]]
- [[2026-12-21-VolGauss-Compact-Gaussians-Volume-Visualization]]

---

## 实现建议

- **实现难度**: 中高（需要重写光栅化与训练循环的系统级协同）
- **预期性能**: 训练时间下降 2–3 个数量级，质量不变
- **适用场景**: 交互式扫描、单镜头即建模、在线动态场景流式重建
- **给墨鱼丸的建议**: "evidence-guided density control" 是本篇最可复用的算法点——用训练过程免费获得的统计量替代独立的 densification 评估渲染，建议优先在现有 3DGS 实现上做此单点改造并测量 densify 开销占比。
