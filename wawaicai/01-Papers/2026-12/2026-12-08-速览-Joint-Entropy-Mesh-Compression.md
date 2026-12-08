---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, 网格压缩, 渐进式编码, 联合熵模型, 三角网格]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.09555
---

# Transformer-Based Joint Entropy Modeling — 速览卡片

> 完整笔记见 [[2026-12-08-Joint-Entropy-Progressive-Mesh-Compression]]

## 一句话

保留 Peng–Kuo 渐进八叉树编码器的比特级一致性，**只换概率模型**：两个 Transformer 预测器 + 联合熵模型，把渐进式无损三角网格压缩从 22.89 bits/vertex 压到 **9.36 bits/vertex**（比 Draco 省 43.9%，比 AOMedia PMC 省 28.9%）。

## 关键数字

| 指标 | 数值 |
|------|------|
| 自身码率 | 9.36 bits/vertex（无 side info）/ 9.98（含） |
| Peng–Kuo 原八叉树 | 22.89（无 side info）/ 17.26 Draco / 12.96 PMC |
| Bjøntegaard delta rate | 比 PMC 少 28.9%，比 Draco 少 43.9%（bit 6→12） |
| 联合编码 vs 最佳独立模式 | 总码量再省 **18.0%**（独立模型同步数微调仅省 <1%） |
| 训练规模 | 10,000 网格（ModelNet/ShapeNets + Thingi10K），8× RTX A5000，65 GB 预处理记录 |
| 定位 | **GPU-bound，适合归档与渐进流式，不适合实时** |

## 迁移到本项目时最容易踩的坑

训练**刻意不用** class weighting / focal loss / label smoothing —— 这些会改变校准，从而改变码长。这是本方法的核心工程约束，迁移时必须保留。
