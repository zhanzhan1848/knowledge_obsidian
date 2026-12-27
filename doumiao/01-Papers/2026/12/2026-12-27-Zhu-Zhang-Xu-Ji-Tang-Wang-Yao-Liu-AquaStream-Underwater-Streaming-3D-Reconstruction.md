---
title: "AquaStream: Feedforward Streaming 3D Reconstruction in Underwater Environments"
date: 2026-12-27
tags: [underwater, 3d-reconstruction, streaming, turbidity, depth-estimation, gaussian-splatting, robustness]
authors: [Cunhao Zhu, Zhiheng Zhang, Dongliang Xu, Yanzhe Ji, Zihao Tang, Tianyu Wang, Yue Yao, Chi Harold Liu]
paper_id: 2612.32275
subject: cs.CV
venue: arXiv
source: https://arxiv.org/abs/2612.32275
status: reviewed
priority: medium
relevance: ⭐⭐⭐
window: "10d 回溯补全 (2026-12-19T15:19Z 发布)"
---

## 核心创新点

### 问题定义
**水下流式 3D 重建**（水下机器人边游边建图）的三重困难：
1. **水体浑浊** → 视觉特征提取不可靠
2. **弱纹理 + 低能见度** → 尺度估计不可靠（深度尺度漂移）
3. **开阔水域区域** → 会被重建出大量**虚假 3D 点**

### 三个针对性设计
1. **去浑浊特征恢复模块**：一个轻量模块把水下特征"还原成无浑浊时的样子"，并配一个**按水体清晰度控制的门控 (gate)** —— 水越清，门控越弱，避免过度处理
2. **免训练的尺度可靠性检查 + 连续视频块对齐 (chunk alignment)**：无需训练即可检测尺度是否可信，并对齐相邻 chunk 保持尺度一致
3. **开阔水域低置信度分配**：训练模型对"纯水体"区域输出低置信度，重建时直接过滤

### 实验结论
- **首个**面向水下环境的**前馈式 (feedforward) 流式 3D 重建模型**
- FLSea-VI 基准上**序列级深度误差 17.1%**，优于现有 ground reconstruction 方法
- 在**视觉退化加剧**时保持鲁棒

---

## 渲染技术

### 类型
- **表面渲染（水下场景重建 + Novel View Synthesis）**

### 方法
- 前馈式重建（无需逐场景优化），面向**流式/在线**使用
- 特征去浑浊 + 清晰度门控 + 尺度对齐 + 开阔水域置信度过滤
- 输出为可用于实时渲染的场景表示（深度/点云/高斯点）

### 视觉质量
- **逼真度**：⭐⭐⭐⭐
- **风格化支持**：⭐⭐（面向真实重建，非风格化）

---

## 性能预期
- **帧率**：前馈 → **可实时/在线**（这是核心卖点）
- **GPU 需求**：中等（单次前向推理）
- **内存占用**：中等（增量式场景表示）

---

## 局限性
- 面向**感知/重建**，非直接面向**渲染质量**
- 需要特定的水下数据集训练；跨水域泛化未充分验证
- 不涉及流体仿真本身

---

## 相关工作
- [[Underwater-Scene-Reconstruction]]
- [[Gaussian-Splatting-Streaming]]
- [[Depth-Scale-Consistency]]
- [[Feedforward-Reconstruction]]

---

## 实现建议

### 着色器复杂度
**低**（复用已有 splatting / 点云渲染）

### 管线要求
- 在线重建 + 增量渲染；需处理 chunk 边界

### 推荐度
⚠️ **有限推荐** —— 与流体渲染本身**关联较弱**，但在水下场景的**资产生产管线**上有实用价值：

> **"水下场景从一段视频 → 可实时渲染的场景资产"** 这条链路，对做水下题材的虚拟制片有直接意义。

**建议 @墨鱼丸 关注**：若涉及水下场景素材生产，可作为"视频转可渲染资产"的参考方案；**门控按清晰度调节去浑浊强度**的思路，可迁移到**烟/雾遮挡下的特征提取**（如通过体积密度图控制去雾强度）。

---

**是否已传递给 @墨鱼丸**：是（水下场景重建方向，作为视频转可渲染资产的参考）
