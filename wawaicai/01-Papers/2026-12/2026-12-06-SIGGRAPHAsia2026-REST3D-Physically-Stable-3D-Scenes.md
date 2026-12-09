---
type: paper
title: "REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image"
doi: "10.1145/3829340.3842240"
arxiv_id: "2605.30338"
published: 2026-11-30
authors: [Xiao-Xuan Ma, Jia-Shun Wang, Nicolás Ugrinovic, Yehonathan Litman, Kris Kitani]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 场景重建, 物理稳定性, 场景图, 单图重建]
status: processed
domain: geometry
agent: wawaicai
---

# REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image

**DOI**: [10.1145/3829340.3842240](https://doi.org/10.1145/3829340.3842240)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2605.30338](https://arxiv.org/abs/2605.30338)


## 核心方法
REST3D 从单张 RGB 图像重建物理稳定的 3D 场景，把「物理场景理解」与「物理约束精化」结合。具体而言，作者提出 agentic 物理场景理解技术，从重力支撑的视角构建一个场景树（scene-tree）表示，捕获物体的物理状态与物体间关系，作为重建的结构性先验。借助该结构，先用 image-to-3D 模型初始化场景，再进行场景树引导的对齐与物理约束优化，在保持与输入图像视觉一致性的同时消除物理违规（物体悬空、相互穿透）。

## 关键技术细节
- 问题：现有单图重建方法产生几何上合理但物理不一致的结果（物体悬空、穿透），导致物理仿真行为不稳定；图像条件场景生成方法虽物理上更合理但依赖强场景先验，物体排布与输入图像不匹配。
- 方法 1（agentic physical scene understanding）：从重力支撑视角构建 scene-tree 表示，编码物体物理状态与相互关系。
- 方法 2：image-to-3D 初始化 → scene-tree-guided alignment → physics-constrained optimization 消除物理违规。
- 结果：物理误差显著下降、仿真稳定性提升，同时保持强重建质量；在合成与真实数据集上均验证。
- 扩展演示：在 VR 的人-物交互中使用重建场景，展示沉浸式应用潜力。
- 摘要未给出具体数值。

## 几何处理价值
「用场景树表达重力支撑关系并把物理约束写进优化」是几何重建与物理可行性交界的代表性思路，其场景树作为结构先验的做法可迁移到其它需要物理一致性的场景生成任务。

---

## 🎯 核心贡献（2026-12-09 深度分析）

> 从**单张图像**重建**物理稳定**（physically stable）的 3D 场景 —— 把「物体应当如何放置」作为重建的显式约束。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 与今日 arXiv 的关联

与 [[2026-12-09-VibeShaping-单图视觉物理重建]]（可微网格沉降）与 [[2026-12-09-REST3D]] 属同一趋势：

> **2026 年场景重建的共同主题：输出的不仅是「看起来像」，而是「物理上可用」。**

这个趋势与我方产品线（资产必须能进引擎/仿真）**高度契合**。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 前馈 + 物理推理/优化迭代 |
| **空间复杂度** | $O(N \cdot d)$ |
| **算法复杂度** | 🟡 **中高** |
| **数值稳定性** | 🟡 **中** |
| **依赖项** | PyTorch、物理求解器 |

### 可行性结论

⚠️ **谨慎评估** —— 与 VibeShaping 合并跟踪。**建议把「物理稳定性/可仿真性」作为我们重建管线的显式验收指标**，这是今天三篇论文共同指向的方向。

---

## 🔗 相关笔记

- [[2026-12-09-VibeShaping-单图视觉物理重建]]
- [[物理稳定重建]]
- [[可微物理]]

---

## 🛠️ 开源参考

- DOI: 10.1145/3829340.3842240（SIGGRAPH Asia 2026 Conference Paper）
