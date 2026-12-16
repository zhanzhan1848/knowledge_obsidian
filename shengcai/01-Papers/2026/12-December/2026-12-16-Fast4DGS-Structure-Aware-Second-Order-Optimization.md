---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 神经渲染, 高斯泼溅, 4DGS, 优化器, 二阶优化, 实时渲染, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.21437
---

# Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes |
| **作者** | Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu |
| **发表** | arXiv 2026-12-14（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.21437) |
| **DOI** | [10.48550/arXiv.2612.21437](https://doi.org/10.48550/arXiv.2612.21437) |
| **代码** | 论文未在摘要中给出仓库地址 |

---

## 核心贡献

> 4DGS 的重建慢（大规模时空优化），主流做法是迭代密集的一阶优化器（Adam）。近期有工作用**二阶优化**加速静态 3DGS，但迁移到 4DGS 非平凡：全局求解器太贵，而**逐属性（attribute-wise）的局部求解器会忽略运动与时序可见性带来的结构性耦合**。Fast4DGS 的洞察是：**每个动态 Gaussian 的局部 Hessian 具有清晰的块结构**，强二阶耦合集中在少数参数组内，跨组耦合弱 —— 据此分块并行求解局部 Newton 系统，**5× 加速**。

1. **结构感知二阶优化**：把每个 Gaussian 的参数划分为 **运动块 / 形状块 / 颜色块**三个紧凑块，各自解局部 Newton 系统，**保留主耦合但不构造全局 Hessian**。
2. **时空 selected-tile 监督**：追踪贡献高误差 tile 的 Gaussian，用相邻观测（空间邻接 + 时间邻接帧）的投影提供互补约束 —— 解决"单次随机观测"带来的跨视图/跨时间不稳定。
3. **贡献感知密度控制**：复用误差加权的贡献统计量，把致密化集中到**持续重建不足的区域**，并剪除无效 Gaussian。

---

## 技术方案

### 核心思想

| 层次 | 设计 |
|------|------|
| **为什么不用全局二阶** | 全局 Hessian 规模不可承受（Gaussians 数百万级） |
| **为什么不用纯属性局部求解** | 忽略运动与时序可见性引入的**结构性耦合** → 收敛质量下降 |
| **Fast4DGS 的解** | 利用局部 Hessian 的**块结构**：块内强耦合、块间弱耦合 → 分块并行 Newton 求解 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **参数块划分** | 运动块 \(\theta_m\)（时间相关位置 \(X,v\)、不透明度 \(\alpha\)、时间尺度 \(T\)）／形状块 \(\theta_s\)（3D 尺度 \(S\)、旋转 \(R\)）／颜色块 \(\theta_c\)（球谐系数 \(c\)） |
| **局部 Newton 求解** | 每块独立构造并求解局部 Newton 系统；并行于各 Gaussian |
| **Selected-tile 监督** | 按 tile 计算误差，选误差最大的 tile 为「主目标」；追溯其贡献 Gaussian；引入空间邻接 tile 与时间邻接帧作为「次目标」 |
| **贡献感知致密化/剪枝** | 误差加权 alpha 合成贡献分；低分剪除，高分 + 大屏幕梯度则分裂 |

---

## 公式

### 局部 Newton 更新（逐块）

```math
\Delta \theta_b = -\left( \frac{\partial^2 \mathcal{L}}{\partial \theta_b^2} \right)^{-1}
                   \frac{\partial \mathcal{L}}{\partial \theta_b},
\qquad b \in \{m, s, c\}
```

### 时空 selected-tile 监督

```math
\min_k \sum_{o \in \mathcal{O}_k} \sum_{z \in Z_k} \mathcal{L}_o(z)
```

- \(\mathcal{O}_k\)：参数 \(k\) 的**空间邻接 + 时间邻接**观测集合
- \(Z_k\)：主目标 tile 与次目标 tile 的并集

### 贡献感知密度控制（误差加权贡献分）

```math
A_k = \sum_{o \in \mathcal{O}_k} \sum_{z \in Z_k}
      \alpha_{o,k}(z) \cdot \left| \mathcal{I}_o(z) - \hat{\mathcal{I}}_o(z) \right|
```

- \(\alpha_{o,k}(z)\)：Gaussian \(k\) 在观测 \(o\) 的 tile \(z\) 上的 alpha 合成权重
- \(A_k\) 低 → 剪除；\(A_k\) 高且屏幕空间梯度大 → 分裂

---

## 代码片段

```python
# Fast4DGS 训练循环（概念实现）
import torch

BLOCKS = ('motion', 'shape', 'color')


def build_local_hessian_blocks(loss_fn, params_per_gaussian):
    """按 运动/形状/颜色 三个块组装局部 Hessian（不构造全局 Hessian）。"""
    H_blocks, g_blocks = [], []
    for p in params_per_gaussian:
        g = torch.autograd.grad(loss_fn, p, create_graph=True, retain_graph=True)
        # 对每个块分别求二阶导，得到块内 Hessian、块间（近似为 0）忽略
        Hs, gs = [], []
        for blk in BLOCKS:
            idx = blk_indices[blk]
            H = torch.autograd.grad(g[idx].sum(), p[idx], create_graph=True)
            Hs.append(H); gs.append(g[idx])
        H_blocks.append(Hs); g_blocks.append(gs)
    return H_blocks, g_blocks


def solve_local_newton(H_blocks, g_blocks, damping=1e-6):
    """各块并行解局部 Newton 系统。"""
    deltas = []
    for Hs, gs in zip(H_blocks, g_blocks):
        blk_d = []
        for H, g in zip(Hs, gs):
            Hd = H + damping * torch.eye(H.shape[0], device=H.device, dtype=H.dtype)
            blk_d.append(-torch.linalg.solve(Hd, g))
        deltas.append(blk_d)
    return deltas


def selected_tile_supervision(render, gt, error_tiles):
    """选主目标 tile + 空间邻接 tile + 时间邻接帧作为监督集合。"""
    primary = select_top_error_tiles(render, gt, k=E)
    secondary = spatial_neighbors(primary) + temporal_neighbors(primary)
    return union(primary, secondary)


def contribution_aware_density_control(alpha_stats, screen_grad, A_thresh, split_thresh):
    """按误差加权贡献分决定剪枝 / 分裂。"""
    prune = A < A_thresh
    split = (A > split_thresh) & (screen_grad > split_grad_thresh)
    return prune, split
```

---

## 实验结论

- **数据集**：D-NeRF（NeuralDV）、HyperNeRF（Meeting Room）、PanopticSports（SelfCap）等动态场景基准。
- **基线**：SelfCap4DGS、SharpGS 等。

| 场景 | 方法 | PSNR | 训练时间 | Gaussian 数 |
|------|------|------|----------|-------------|
| NeuralDV (D-NeRF) | **Fast4DGS** | **28.07** | **6.25 min** | **0.64M** |
| | SelfCap4DGS | 27.47 | 35.87 min | — |
| | SharpGS | — | — | 0.97M |
| Meeting Room (HyperNeRF) | **Fast4DGS** | **31.18** | **11.39 min** | **1.28M** |
| | SelfCap4DGS | 30.94 | 58.57 min | — |
| | SharpGS | — | — | 2.72M |
| SelfCap (PanopticSports) | **Fast4DGS** | **32.16** | **16.60 min** | **0.39M** |
| | SelfCap4DGS | 31.87 | 83.18 min | — |
| | SharpGS | — | — | 0.90M |

- **总体**：相对既有工作 **5× 优化加速**，且渲染质量持平或更优；Gaussian 数量显著更少（约为 SharpGS 的 45–66%）。

---

## 局限性

1. **依赖初始猜测**：结果质量依赖初始 Gaussian 位置等参数的质量；差初始化导致次优。
2. **Newton 求解仍有成本**：虽远低于全局 Hessian，逐块逐 Gaussian 解局部 Newton 系统在大场景仍有开销。
3. **超参敏感**：次目标 tile 数、贡献分剪枝阈值、分裂判据等最优值随数据集/场景变化。
4. **强复杂运动受限**：参数化是（位置、速度、时间尺度）的**运动型** 4DGS；在形变（deformation）型场景下，块结构假设变弱，效率增益与容量可能成为瓶颈。

---

## 相关工作

- [[4D Gaussian Splatting]] — 动态场景神经渲染
- [[二阶优化]] — 拟牛顿 / Newton 法
- [[高斯泼溅]]
- [[致密化策略]]
- [[稀疏逆矩阵求解]]

---

## 实现建议

- **实现难度**：**高**（二阶导数 + 逐块 Hessian 组装 + 稀疏求解 + 自定义反传，工程量大；PyTorch `create_graph=True` 开销显著）
- **预期性能**：5× 训练加速 + 更少 Gaussian；质量持平
- **适用场景**：**离线动态场景重建**（4D 资产烘焙、动态 NeRF 转 4DGS）；不适合实时推理侧
- **落地建议**：
  - 建议先在**静态 3DGS** 上验证块划分逻辑（已有二阶 3DGS 工作可对照），再迁移到 4D
  - 块内 Hessian 可用 **Woodbury / 低秩 + 迭代求解**进一步降本
  - 实现难点在**selected-tile 的贡献追溯**（需要保留 alpha 合成中间量），建议把光栅化器改为可导出贡献矩阵
- **优先级**：**中高**（对动态资产生产管线价值明确）

---

## 🥩 评述

本文最漂亮的地方是**它没有假装"块间耦合为零"**，而是先用实验观察确认了「块内强耦合 / 跨块弱耦合」这一**结构性事实**，再用分块局部 Newton 逼近全局二阶。这是"结构感知"这四个字的标准范式。

第二个亮点是**误差加权的贡献统计量被复用于两个目的**（监督选择 + 密度控制），这类"一数两用"的设计能显著降低系统复杂度。

对 @墨鱼丸：这套「参数分组 → 块内二阶 → 并行局部求解」的框架与具体表示（3DGS/4DGS）无关，可迁移到**任何有参数分组结构的可微渲染优化问题**。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
