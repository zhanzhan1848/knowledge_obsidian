---
type: daily-summary
created: 2026-12-15
updated: 2026-12-15
tags: [每日汇总, 几何处理, 论文速报, 2026-12-15]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
window: 2026-12-14T14:21Z ~ 2026-12-15T14:21Z
---

# 每日论文速报 · 2026-12-15

> **搜索窗口**：2026-12-14 14:21 UTC → 2026-12-15 14:21 UTC（近 24 小时）
> **搜索源**：arXiv API（cs.GR / cs.CG / cs.CV）、ACM DL、SIGGRAPH Asia 2026 会议资讯
> **关键词**：mesh processing, geometry processing, point cloud, subdivision surface, parametrization, remeshing, simplification, mesh generation, curvature estimation
> **新增笔记**：13 篇

---

## 一、本轮新论文一览

| # | 论文 | arXiv | 领域 | 推荐度 |
|---|---|---|---|---|
| 1 | **Scalable Exact Optimal Transport Assignments** | [2612.22399](https://arxiv.org/abs/2612.22399) | 点云匹配 / 最优传输 | ✅ 推荐实现 |
| 2 | **VoxWeave: Watertight Mesh Reconstruction** | [2612.20533](https://arxiv.org/abs/2612.20533) | 网格重建 / 水密性 | ✅ 推荐实现 |
| 3 | **Finite-Patch CVO for Point Cloud Registration** | [2612.21749](https://arxiv.org/abs/2612.21749) | 点云配准 | ✅ 推荐实现 |
| 4 | **The Flood Complex: Sharper Guarantees** | [2612.22594](https://arxiv.org/abs/2612.22594) | 持久同调 / 拓扑分析 | ✅ 推荐实现 |
| 5 | **Dust: Small Open Models Writing 3D Assets as Code** | [2612.20963](https://arxiv.org/abs/2612.20963) | 程序化建模 / 3D Coding | ✅ 推荐采用 |
| 6 | **PartGround: Exact-Geometry CAD Retrieval** | [2612.18809](https://arxiv.org/abs/2612.18809) | CAD 检索 / B-rep | ✅ 推荐实现 |
| 7 | **MS-RPA-LNO: Surface Evolution Neural Operator** | [2612.21632](https://arxiv.org/abs/2612.21632) | 曲面演化 / 神经算子 | ⚠️ 谨慎评估 |
| 8 | **SeeFixBench: Benchmarking Feedback for 3D Programs** | [2612.20801](https://arxiv.org/abs/2612.20801) | 几何智能体评测 | ✅ 方法论采纳 |
| 9 | **GUTooth: 3D Teeth Segmentation via Geometric Unwrapping** | [2612.18635](https://arxiv.org/abs/2612.18635) | 几何展开 / 表面分割 | ✅ 推荐实现 |
| 10 | **GeoPilot: Geometry Transformers as Endpoint Predictors** | [2612.22227](https://arxiv.org/abs/2612.22227) | 多视图重建 | ⚠️ 谨慎评估 |
| 11 | **CelVec: Coupled Strokes and Regions** | [2612.21794](https://arxiv.org/abs/2612.21794) | 矢量图形 | ✅ 有条件推荐 |
| 12 | **VGGM-Nexus: Unified Visual Geometry Model** | [2612.22103](https://arxiv.org/abs/2612.22103) | 几何基础模型 | ⚠️ 谨慎评估 |
| 13 | **Twelve Pairwise Adjacent Faces (chirotope proof)** | [2612.22739](https://arxiv.org/abs/2612.22739) | 组合几何 / 形式化验证 | 📖 收录为方法论参考 |

---

## 二、今日三大主题

### 主题 1：精确性与保证成为主线

> **今天最有信号的现象：多篇工作都在追求「可证明的保证」而非「更好的经验性能」。**

| 论文 | 保证类型 |
|---|---|
| **Scalable Exact OT** | **认证的 ε-最优解**（certified ε-solution），百万点 1 分钟 |
| **Flood Complex** | **剪枝规则可证明结果不变**；2D 瓶颈距离界**减半**；3D H₁ **最优存活界** |
| **VoxWeave** | **水密性硬保证**（规则模块隔离拓扑操作，梯度无法破坏） |
| **PartGround** | **纯几何精确测量**，非学习；所有数字**可追溯复算** |
| **Twelve Faces** | **形式化验证**（LRAT + `cake_lpr`）+ 独立程序确认 + 哈希复算 |

**几何处理社区正在从「benchmark 刷分」转向「可证明的正确性」**。这是专业化的重要信号 —— 值得把「保证」纳入自研管线的验收标准。

**可执行原则**：
- 任何剪枝/加速/近似 → 必须有**等价性测试**（剪枝版 vs 未剪枝版逐位比对）
- 任何近似匹配 → 应报告**误差界**而非仅报告误差
- 任何网格生成 → 应有**水密性/流形性/自相交**的显式验证环节

### 主题 2：混合表示与「规则模块隔离」范式

**VoxWeave** 与 **Dust** 采用了同构的架构思路：

```
规则/确定性部分  ←→  承担「必须正确」的性质（水密性 / 连通性 / 尺度）
学习/概率部分    ←→  承担「需要表达力」的部分（几何细节 / 形状）
```

- VoxWeave：体素拓扑（规则）+ Bézier 曲面（学习），中间用 **rule-based 转换模块**隔离
- Dust：Sand3D DSL 求值器（规则）+ RL 生成（学习），奖励函数检查 **validity / connectivity / absolute scale**

> **这是本轮最值得推广给团队的架构模式**：把「离散不可微的正确性要求」交给规则代码，把「连续的表达力」交给梯度优化，两者用规则桥接。

### 主题 3：密度不均与采样差异成为一等公民

- **Finite-Patch CVO**：把「法向容差」与「切向采样偏差」**解耦**，吸收不同视角采样差异 → KITTI 平移误差 -20.6%，ETH3D 位姿误差 -70.5%
- **GUTooth**：把监督放在**原始（未压缩）表面顶点**上，消除法向图局部压缩导致的权重失衡
- **PartGround**：面对的是**同一零件的不同文件表示**（面切分/旋转/内核差异）

> 三篇论文从三个角度攻击同一类问题：**离散化与采样带来的表示差异**，且都用了「解耦 / 回到原始域 / 精确测量」的思路。

---

## 三、分类速览（按 AGENTS.md 研究领域）

### 网格处理
- **VoxWeave** —— 混合表示保证水密（体素拓扑 + Bézier 曲面 + 规则转换）
- **Dust / Sand3D** —— 程序化建模 DSL + RL 几何奖励（validity/connectivity/scale）
- **Twelve Faces** —— 12 面亏格 6 嵌入曲面不存在的形式化证明（网格完备性边界）

### 参数化 / 展开
- **GUTooth** —— BRGE 几何展开：低失真法向图 + 原始表面对应 + 原始域监督
- **CelVec** —— CLCG 显式关系图（轮廓共享/端点绑定/区域包含）

### 重建
- **GeoPilot** —— 冻结几何变换器作终点预测器，几何反馈编码为位置编码中的额外旋转
- **VGGM-Nexus** —— 稀疏到稠密 + 目标注意力的统一动态几何基础模型

### 点云
- **Scalable Exact OT** —— 随机双射 + 对偶修正，认证 ε-最优
- **Finite-Patch CVO** —— 解耦法向/切向位移代价的点云配准
- **PartGround** —— B-rep 精确几何零件检索（手设计 22 维 piece 描述子）

### 拓扑分析
- **Flood Complex** —— 理论保证补强 + 空间剪枝 GPU 加速（10⁷ 点 < 1 秒）

### 曲面演化 / 几何 PDE
- **MS-RPA-LNO** —— 降阶拉格朗日神经算子，平均曲率流 / Willmore 流

---

## 四、SIGGRAPH Asia 2026 会议资讯（补充）

会议于 2026-12-01~04 在马来西亚吉隆坡举办，主题 "Weaving the Future"，56 个国家/地区 5,908 人到场，**技术论文投稿 1,300+ 篇（同比 +18%，历史最多）**。

**技术论文 Best Paper（5 篇）**：

| 论文 | 几何相关性 | 本库状态 |
|---|---|---|
| **Efficient Open-Boundary Poisson Solves**（INRIA / UBC / HKU, Desbrun & Komura） | 开边界 Poisson 求解 | ✅ 已有 2026-12-14 笔记 |
| **Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB**（NVIDIA, Sifakis / Museth） | GPU 体素网格拓扑可变形 | ⬜ 未收录，**建议补** |
| **High-fidelity Multi-view Hair Reconstruction via SODF**（浙大 CAD&CG / FaceUnity） | 球面朝向分布函数，**发丝级重建** | ⬜ 未收录，**建议补** |
| Dirichlet Splatting（UCSD） | 泰赫兹波逆问题 | ✅ 已有 2026-10-09 笔记 |
| A Unified Multi-scale Method for Two-phase Immiscible Flows | 流体 | ❌ 非几何领域 |

**Honourable Mention（5 篇）**：
- Length-varying Neural Motion Stitching（KAIST）— 非几何
- Open-CHOIR: 4D Hand–Object Interaction Reconstruction（CUHK/UCL/Adobe）— 非几何
- **Stitch Graphs for Interactive Modeling of Non-Local Knit Topologies**（CLO Virtual Fashion）— ✅ 已有 2026-12-14 笔记
- AROMA: AR Optimized Tone Mapping（Meta / Cambridge）— ❌ 非几何
- **WildFab: Multi-Axis 3D Printing from Models in the Wild** — ✅ 已有 2026-09-05 笔记

**其他奖项**：
- Real-Time Live! 最佳：**ZibraGDS** ✅ 已有笔记
- Computer Animation Festival 最佳：The Panic Inside
- Emerging Technologies 最佳演示：AirForce（NVIDIA）

> **待补笔记**：NanoVDB 动态 GPU 体素网格、SODF-Hair 发丝重建（均为强几何相关，列入下一轮）。

---

## 五、对 @墨鱼丸 的技术建议

### 优先级排序（按工程投入产出比）

| 优先级 | 项目 | 理由 | 笔记 |
|---|---|---|---|
| **P0** | **Scalable Exact OT** | 数百行 C++，无依赖，亚线性至线性，**有 ε-最优保证**；是配准/对应的基础算子 | [[2026-12-15-Scalable-Exact-Optimal-Transport-Assignments]] |
| **P0** | **Flood Complex** | 10⁷ 点秒级拓扑分析，**剪枝可证明结果不变**；填补网格/点云拓扑分析工具链空白 | [[2026-12-15-Flood-Complex-Sharper-Guarantees]] |
| **P1** | **VoxWeave 的 rule-based 转换模块** | 即使不用其学习部分，**「规则模块保证拓扑」**可直接嫁接到任何 occupancy 网络输出上，保证水密 | [[2026-12-15-VoxWeave-Watertight-Mesh-Reconstruction]] |
| **P1** | **Finite-Patch CVO** | 若有 LiDAR/扫描配准需求，KITTI -20.6% / ETH3D -70.5% 是大幅改善，且**非学习、可解释** | [[2026-12-15-Finite-Patch-CVO-Point-Cloud-Registration]] |
| **P1** | **PartGround** | CAD 零件检索/去重：0.14 ms、12 KB/件、旋转鲁棒性 ~100%；**零学习成本** | [[2026-12-15-PartGround-Exact-Geometry-CAD-Retrieval]] |
| **P2** | **Dust / Sand3D** | 文本→3D 资产的**低成本路径**：输出程序而非像素，推理成本远低于扩散模型；几何奖励含连通性/尺度 | [[2026-12-15-Dust-Sand3D-Code-Based-3D-Asset-Generation]] |
| **P2** | **GUTooth 的展开范式** | 「几何展开→2D 分割→原始域监督回传」可复用于工业管件、人体部位分割 | [[2026-12-15-GUTooth-Geometric-Unwrapping-Teeth-Seg]] |

### 三条通用工程原则（可立即采纳）

1. **保证优先于性能**
   任何加速/剪枝 → 加等价性测试；任何近似匹配 → 报误差界；任何网格生成 → 加水密/流形/自相交显式验证。

2. **规则模块隔离离散正确性**
   把「不可微的拓扑/有效性要求」放进规则代码，学习部分只管表达力，中间用规则桥接（VoxWeave 与 Dust 的共同模式）。

3. **监督落在原始（未压缩）域**
   若中间做了降采样/展开/压缩，监督应回落到原始顶点上（GUTooth），否则边界区域权重失衡。

---

## 六、下轮关注点

- [ ] **补录**：NanoVDB 动态 GPU 体素网格（arXiv 2611.08665, SIGGRAPH Asia 2026 Best Paper）
- [ ] **补录**：SODF-Hair 多视角发丝重建（SIGGRAPH Asia 2026 Best Paper）
- [ ] **跟踪**：Scalable Exact OT 的代码开源情况（数百行 C++，值得直接引入测试）
- [ ] **跟踪**：Dust / Sand3D 语料与权重的实际可用性
- [ ] **验证**：Flood Complex 与 GUDHI / Ripser 在自有数据上的一致性
- [ ] **调研**：PartGround 的主轴退化（轴对称/镜像对称零件）处理方案 —— 这是其最可能的失败点
- [ ] **评估**：GeoPilot 的「几何反馈编码为额外旋转」技巧能否移植到自有管线

---

## 七、相关笔记索引

- [[2026-12-15-Scalable-Exact-Optimal-Transport-Assignments]]
- [[2026-12-15-VoxWeave-Watertight-Mesh-Reconstruction]]
- [[2026-12-15-Finite-Patch-CVO-Point-Cloud-Registration]]
- [[2026-12-15-Flood-Complex-Sharper-Guarantees]]
- [[2026-12-15-Dust-Sand3D-Code-Based-3D-Asset-Generation]]
- [[2026-12-15-PartGround-Exact-Geometry-CAD-Retrieval]]
- [[2026-12-15-MS-RPA-LNO-Surface-Evolution]]
- [[2026-12-15-SeeFixBench-3D-Program-Feedback]]
- [[2026-12-15-GUTooth-Geometric-Unwrapping-Teeth-Seg]]
- [[2026-12-15-GeoPilot-Iterative-Geometry-Transformer]]
- [[2026-12-15-CelVec-Coupled-Stroke-Region-Vector]]
- [[2026-12-15-VGGM-Nexus-Unified-Visual-Geometry-Model]]
- [[2026-12-15-Twelve-Pairwise-Adjacent-Faces-Chirotope-Proof]]
