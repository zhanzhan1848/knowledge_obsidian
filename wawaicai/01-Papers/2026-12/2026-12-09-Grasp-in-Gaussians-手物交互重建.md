---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, SIGGRAPH-Asia-2026, 手物交互, 单目重建, 高斯泼溅]
status: processed
domain: geometry
agent: wawaicai
source: https://dl.acm.org/doi/10.1145/3829340.3842273
---

# Grasp in Gaussians: Fast Monocular Reconstruction of Dynamic Hand–Object Interactions

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Grasp in Gaussians: Fast Monocular Reconstruction of Dynamic Hand–Object Interactions |
| **作者** | Ayce Idil Aytekin, Xu Chen, Zhengyang Shen, Thabo Beeler, Helge Rhodin, Rishabh Dabral, Christian Theobalt |
| **会议** | SIGGRAPH Asia 2026（ACM SIGGRAPH Asia Conference Papers） |
| **DOI** | [10.1145/3829340.3842273](https://dl.acm.org/doi/10.1145/3829340.3842273) |
| **发表日期** | 2026-11-30 |
| **收录** | ACM Digital Library |

---

## 核心贡献

> **快速单目**重建**动态手-物交互**场景 —— 面向机器人操作与 AR 的实际需求。

---

## 摘要

We present Grasp in Gaussians (GraG), a fast and robust method for reconstructing dynamic 3D hand–object interactions from a single monocular video. Unlike recent approaches that optimize heavy neural representations, our method focuses on tracking the hand and the object efficiently, once initialized from pretrained large models. Our key insight is that, given strong pretrained object and hand priors, accurate and temporally stable hand–object motion can be recovered using a compact Sum-of-Gaussians (SoG) representation, revived from classical tracking literature and integrated with generative Gaussian-based initializations. We initialize object pose and geometry using a video-adapted SAM3D pipeline, then convert the resulting dense Gaussian representation into a lightweight SoG via subsampling. This compact representation enables efficient and fast tracking while preserving geometric fidelity, with the pretrained priors and simple geometric/contact losses providing accurate hand-object placement. For the hand, we adopt a complementary strategy: starting from off-the-shelf monocular hand pose initialization, we refine hand motion using simple yet effective 2D joint, silhouette, depth, and contact losses, avoiding per-frame refinement of a detailed 3D hand appearance model while maintaining stable articulation. Extensive experiments on public benchmarks demonstrate that GraG reconstructs temporally coherent hand-object interactions on long sequences 4.4 × –38.9 × faster than prior work while preserving temporally coherent hand-object motion. Project page: GraG-page.

---

## 技术分析

### 定位

手-物交互的单目重建 —— 对**机器人操作**与 AR 交互有实际价值。

**与我们的关系**：这属于**动态场景重建**（与 SimNet++、Artic-O、ArtiAtlas 同属「结构化动态场景」方向）。若我方做机器人/AR，应纳入专题跟踪。

### 可行性结论

⚠️ **谨慎评估（方向相关）** —— 归入「结构化动态场景重建」专题跟踪，与铰接建模合并。

---

## 相关笔记

- [[2026-12-09-SimNet++-物理交互场景数据集]]
- [[手物交互]]
- [[动态场景重建]]

---

## 开源参考

- DOI: 10.1145/3829340.3842273（SIGGRAPH Asia 2026 Conference Paper）
