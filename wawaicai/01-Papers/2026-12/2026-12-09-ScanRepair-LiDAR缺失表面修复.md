---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, LiDAR, 表面修复, 扫描补全, Agent评测, 建筑数字化]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10299
---

# ScanRepair: Benchmarking Agentic Recovery of Missing Surfaces in LiDAR Scans

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ScanRepair: Benchmarking Agentic Recovery of Missing Surfaces in LiDAR Scans |
| **作者** | Jiaxing, Chen, Guanying, Chen, Zhiyong, Xu, Yijing, Chen, Lingteng, Qiu, Yuqi, Zhang, Chuan, Huang, Shuguang, Cui |
| **发表** | arXiv:2612.10299v1 2026/12/07 |
| **分类** | Computer Vision and Pattern Recognition (cs.CV) |
| **链接** | [原文](https://arxiv.org/abs/2612.10299) · [PDF](https://arxiv.org/pdf/2612.10299) |
| **备注** | Project Page: this https URL |

---

## 核心贡献

> **评测基准**：8 个真实复杂场景，配备标定多视角 RGB + 彩色 LiDAR + 表面实例标注，配套测量/重建/验证的几何工具集；系统评估 **18 种 Agent 配置**对玻璃与镜面金属缺失表面的恢复能力。

---

## 摘要

LiDAR-based digitization of buildings and indoor spaces often leaves glass and reflective metal structures missing or distorted. Recovering these surfaces requires identifying their physical presence, metric location, and finite boundaries by combining evidence across views. Existing methods predict missing geometry from images or partial point clouds, or recover it through geometric pipelines tailored to specific structures. Coding agents offer a flexible way to combine visual evidence and geometric computation by inspecting observations, choosing reconstruction strategies for different structures, executing code, and revising results using visual feedback. To evaluate how reliably these agents recover missing surfaces from real scans, we introduce ScanRepair, a benchmark comprising eight complex real-world scenes, with calibrated multi-view RGB, colored LiDAR, and annotated surface instances. We also provide geometric tools for measurement, reconstruction, and verification. Experiments across 18 agent configurations and conventional reconstruction baselines show the promise of agentic surface recovery, while tool benefits vary across models. However, agents still miss surfaces and recover inaccurate boundaries, motivating agent frameworks with better observation planning and result verification.{Project~page: https://chjx395.github.io/ScanRepair/.}}

---

## 技术分析

### 问题定义

基于 LiDAR 的建筑与室内数字化经常**缺失或扭曲玻璃与反射金属结构**。恢复这些表面需要**跨视角综合证据**，同时确定三件事：

1. 物理存在性（是否真的存在该结构）；
2. 度量位置（metric location）；
3. 有限边界（finite boundaries）。

既有方法的不足：从图像或部分点云预测缺失几何（缺物理约束），或用针对特定结构的定制几何流水线（不通用）。

### 为什么用 Coding Agent

Agent 提供了**灵活组合视觉证据与几何计算**的能力：

- 检查观测；
- 为不同结构**选择重建策略**；
- 执行代码；
- 用视觉反馈**修订结果**。

这是「**把几何修复从单算法问题转成 Agent 编排问题**」的思路转变。

### 基准构成

| 要素 | 内容 |
|------|------|
| **场景数** | 8 个复杂真实场景 |
| **数据** | 标定多视角 RGB、彩色 LiDAR、标注的表面实例 |
| **工具** | 提供的几何工具：测量、重建、验证 |
| **评测规模** | 18 种 Agent 配置 + 传统重建基线 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 取决于 Agent 迭代次数，无固定界；每个 Agent 配置的运行成本需以论文为准 |
| **空间复杂度** | 场景数据量级（多视角 RGB + LiDAR） |
| **算法复杂度** | 🟡 **中** —— 基准本体（数据 + 工具 + 评测协议）可复用；Agent 框架本身需要搭建 |
| **数值稳定性** | 🟡 **中** —— 依赖所调用的具体重建算法（ICP / Poisson / 平面拟合等） |
| **依赖项** | open3d、PDAL、Open3D 工具集、Agent 框架（Claude Code / OpenClaw 等） |

### 为什么值得关注

1. **玻璃/镜面是行业痛点**：影视特效（已有 [[Production-Cleanup-LiDAR-Scan-Meshes]] 同源问题）、建筑测绘、机器人导航 —— LiDAR 打在玻璃上返回噪声或空洞；
2. **「Agent 能修几何吗」的严肃评测**：目前大量「Agent 做 3D」的宣称缺乏可复现基准；本文提供了**受控实验**；
3. **工具集即接口**：作者的「几何工具（测量/重建/验证）」本身就是**可复用的 Agent 几何工具 API 设计**。

### 可行性结论

✅ **推荐采纳（评测基准 + 工具接口）** —— 建议我们把自己的 LiDAR 修复管线**接入该基准评测**，同时借鉴其工具 API 设计（测量 / 重建 / 验证三段式）。作为算法实现参考则优先级中等。

---

## 相关笔记

- [[2026-12-03-Production-Cleanup-LiDAR-Scan-Meshes]]
- [[LiDAR扫描清洗]]
- [[玻璃与镜面反射缺失]]
- [[2026-12-09-Generative-Shape-Priors扫描补全]]

---

## 开源参考

- 论文注释：Project Page 已给出
- 依赖建议：open3d（点云处理）、PDAL（LiDAR I/O）、Open3D 的平面/RANSAC 与 Poisson 重建
- Agent 侧可复用 OpenClaw / Claude Code 的代码执行框架
