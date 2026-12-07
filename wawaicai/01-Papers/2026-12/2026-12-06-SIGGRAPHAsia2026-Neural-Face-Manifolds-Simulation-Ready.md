---
type: paper
title: "Neural Face Manifolds: A Learned Space for Simulation-Ready Anatomical Face Models"
doi: "10.1145/3829340.3842339"
published: 2026-11-30
authors: [D. Corigliano, D. Peter, B. Thomaszewski, B. Solenthaler]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 解剖网格, 降维, 有限元, 面部模型]
status: processed
domain: geometry
agent: wawaicai
---

# Neural Face Manifolds: A Learned Space for Simulation-Ready Anatomical Face Models

**DOI**: [10.1145/3829340.3842339](https://doi.org/10.1145/3829340.3842339)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
Neural Face Manifolds (NFM) 是一个从「simulation-ready」头部模型学习出的紧致神经表示，用于快速生成用于物理面部仿真的解剖网格。作者以低维 PCA 基作为潜空间参数化，在线性预测之上叠加学习到的非线性修正项，从而在采样与插值时既提升数据保真度又保持模型完整性（无自交、无无效网格接口、无单元反转）。相比 PCA 与 VAE 基线，NFM 在网格接口、自交与单元反转三个方面都有实质改进，并直接改善下游有限元仿真、神经物理绑定与潜空间优化的表现。

## 关键技术细节
- 痛点：手工制作皮肤/组织/颅骨/牙齿等具有贴合接口且无自交的网格耗时且需专家介入；PCA/VAE 插值会在采样时产生解剖学上不合理、带自交与无效接口的配置。
- 表示：低维 PCA 基做潜空间参数化 + 学习到的非线性修正项（augmenting linear predictions）。
- 性质：低维、结构良好、捕捉有意义且连续的身份变化，支持均匀采样与平滑插值。
- 评测：按 mesh interfaces、self-intersections、element inversions 三个指标量化完整性。
- 下游：经典 FEM 仿真、神经物理绑定（neural physics-based rigs）、潜空间优化均受益。
- 摘要未给出具体数值。

## 几何处理价值
「低维 PCA 基 + 学习非线性修正」是保证降维空间采样合法性的稳妥范式，对任何需要生成拓扑/接口一致的几何集合（如医学/解剖网格、体积网格变体）的建模都有参考价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-3D-Teeth-Shape-Reconstruction-Face-Image]] [[2026-12-06-SIGGRAPHAsia2026-Neural-Field-Processing-Surfaces]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842339
