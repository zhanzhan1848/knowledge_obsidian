---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 3D高斯泼溅, 水下场景, 分块优化, 自适应剪枝, 大规模重建, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842316
---

# OceanXL: Large-scale Underwater 3D Gaussian Splatting via Block Partitioning and Adaptive Pruning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | OceanXL: Large-scale Underwater 3D Gaussian Splatting via Block Partitioning and Adaptive Pruning |
| **作者** | Haoran Wang, Shaoyu Cai, Adrian Azzarelli, Zhuodong Jiang, Guoxi Huang, Eng Tat Khoo, Brett Seymour, Fan Zhang, David R. Bull, Nantheera Anantrasirichai（**University of Bristol** · **NUS** · **US National Park Service**） |
| **发表** | SIGGRAPH Asia 2026 **Conference Papers**（2026-11-30） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842316) · [项目页](https://wanghaoran16.github.io/OceanXL-Large-scale-Underwater-3D-Gaussian-Splatting/) · [代码](https://github.com/WangHaoran16/OceanXL-Large-scale-Underwater-3D-Gaussian-Splatting-via-Block-Partitioning-and-Adaptive-Pruning) |
| **DOI** | 10.1145/3829340.3842316 |
| **数据** | Abyssal Dataset + OceanXplore Dataset |

---

## 核心贡献

> **3DGS 在水下场景遇到两个原生障碍：光衰减/散射让几何退化，导致"densify 在错误的地方"，而大场景让优化变成内存地狱。OceanXL 用"分块 + 水下补偿式增密 + 3D-DoG 剪枝"三件套解决。**

1. **分而治之的大场景 3DGS**——把场景切成**空间连贯的块（blocks）**，在保持全局几何一致性的前提下实现高效优化。
2. **平衡式场景划分（Balanced Scene Partitioning）**——依据 **SfM 点密度**与**相机覆盖度**的平衡来自适应调整分割边界，比"几何中心划分"产生**更均匀的块与相机分布**。
3. **水下补偿式增密（Underwater-Compensated Densification）**——用**深度感知补偿**强化**弱位置梯度**，在退化区域改善高斯分配。
4. **Wise Adaptive Pruning + 3D-DoG**——自适应剪枝移除冗余高斯，同时用**紧致的 3D Difference-of-Gaussians 组件**保留高频细节。
5. **大规模水下数据集**——覆盖多样海洋环境（ISRO、KWAJ、Komodo、Amirantes1/2 等）。

---

## 技术方案

### 三大组件

| 组件 | 机制 | 解决什么 |
|------|------|---------|
| **① Balanced Scene Partitioning** | 平衡 SfM 点密度与相机覆盖度，自适应调整 split 边界，生成空间连贯的 chunk | 大场景优化慢、内存高 |
| **② Underwater-Compensated Densification** | 深度感知补偿，**强化弱位置梯度**，改善退化区域的高斯分配 | 水下退化导致 densify 位置错误 |
| **③ Wise Adaptive Pruning + 3D-DoG** | 移除冗余高斯 + 紧凑的 3D 差分高斯组件 | 表示冗余、内存占用高 |

### 3D-DoG 的作用

> "3D-DoG components help recover **high-frequency structure** while maintaining a compact representation."

3D Difference-of-Gaussians（3D 差分高斯）是一种**成对的高斯组合**，用"差分"表达高频响应。相比单个高斯，**3D-DoG 在保持紧凑的同时恢复了高频结构**——这是 3DGS 平滑化问题的经典解法（与 Mip-Splatting / 2D-DoG 同源思路）。

### 视觉化验证

论文提供**激活图可视化**，高亮显示 3D-DoG 组件被使用的区域——直接说明哪些高频区域由 3D-DoG 承担。

---

## 代码片段

```python
# 平衡式分块的划分逻辑（依据项目页描述重构）
def balanced_split(points, cameras, target_ratio):
    # 以 SfM 点密度 + 相机覆盖度的加权和自适应调整 split 边界
    weight = point_density(points) * camera_coverage(cameras)
    # 递归切分至各块权重接近 target_ratio
    ...

# 水下补偿式增密：强化弱位置梯度
def underwater_compensated_densify(gaussians, depth_prior):
    grad = positional_gradient(gaussians)
    grad_eff = grad * compensate(grad, depth_prior)  # 深度感知补偿
    return densify_by_grad(gaussians, grad_eff)
```

---

## 实验结论

### 数据集

- **大规模水下数据集**（作者发布）：**ISRO**、**KWAJ**、**Komodo**、**Amirantes1**、**Amirantes2**
- 对比场景：Eiffel Tower 2016、Tabuhan P1
- 小规模对照：**SeaThru-NeRF** 数据集

### 结果

- **5 个大规模场景**上：可扩展性、紧凑性、效率—质量权衡**全面优于**大场景基线
- **SeaThru-NeRF** 上：与**水下专用方法**（SeaThru-NeRF、WaterSplatting 等）相比，重建质量**有竞争力**，而**模型体积极小**
- 提供**几何与水下外观**的点云与外观对比，展示结构保留与**自然的水下色彩还原**

### 局限性（作者自述）

- **邻近视图重叠有限**时，OceanXL 会产生**更模糊的局部渲染**（在 **KWAJ** 上观察到）
- 未来方向：**不确定性感知合并**（uncertainty-aware merging）、**物理信息驱动的分块**、**时序重建**

---

## 相关工作

- [[2026-12-27-Geometry-Beneath-Waves-Sparse-View-Underwater-3DGS]] — 同团队（Wang, Huang, Cai, Anantrasirichai）的稀疏视角姊妹篇
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 同库已有的自适应原语论文
- [[SplatAdam-Zero-Drift-Sparse-Optimization]]
- [[FastWild-GS-Minutes-Scale-In-the-Wild-GS]]

---

## 实现建议

- **实现难度**: 中（3DGS 现有框架上叠加三个模块，代码开源）
- **预期性能**: 大场景训练效率与内存显著改善；小场景质量持平而体积极小
- **适用场景**: **大尺度水下三维重建**（海洋探测、生态监测、海底设施巡检）；方法论上"分块 + 补偿式增密"也可迁移到其他退化域（雾、浑浊水、逆光）
- **落地价值**: 高（开源代码 + 公开数据集 + 真实海洋场景数据）

---

📌 **传递给 @墨鱼丸**：OceanXL 的"**Underwater-Compensated Densification**"是一个通用技巧——**当位置梯度在某些区域过弱时，用深度先验做补偿性放大**，能修正 3DGS 的 densify 决策。这不限于水下，任何"几何信号退化"的域（浑浊介质、弱纹理表面）都适用。
