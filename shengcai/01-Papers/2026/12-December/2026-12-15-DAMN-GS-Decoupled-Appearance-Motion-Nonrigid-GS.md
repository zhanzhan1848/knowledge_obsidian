---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, 渲染, 高斯泼溅, 动态场景, 形变场, 可编辑, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.22321
---

# DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting |
| **作者** | Mahtab Dahaghin 等（arXiv 提交人 Mahtab Dahaghin） |
| **发表** | arXiv 2026-12-14（cs.CV; cs.GR） |
| **链接** | [原文](https://arxiv.org/abs/2612.22321) |
| **DOI** | [10.48550/arXiv.2612.22321](https://doi.org/10.48550/arXiv.2612.22321) |
| **代码** | [Project Page](https://mahtaabdn.github.io/damn-gs-page/) |

---

## 核心贡献

> 把动态 3DGS 的**外观密度**与**形变计算**解耦：不再对每个高斯每帧查询一次形变场，而是用 **Quad**（一个可形变矩形父节点 + 嵌套高斯）组织场景——**每个父节点每帧只需一次形变场查询**，四角控制点解析地定义一个空间变化的局部 warp，所有嵌套高斯跟随该 warp。

1. **Quad 结构**：coarse 几何用父矩形（parent）重建，高斯在父的**局部坐标系**中初始化 → 外观细节不再绑定到形变采样率。
2. **一次查询 + 解析 warp**：父节点每帧一次形变场查询得到刚体运动，**四个学习到的角点控制**定义空间变化的局部 warp，高斯**解析地**跟随该 warp（无需额外网络推理）。
3. **免重训可编辑**：同一个 warp 机制让训练好的场景可直接编辑——重新摆姿势时周围 Quad 自动跟随；每个 Quad 通过形变角点吸收残余非刚体运动。
4. **B 样条压缩**：训练后可把形变场替换为拟合的**三次 B 样条** → 存储降为原来的 1/2.5，PSNR 仅降 0.36 dB。

---

## 技术方案

### 核心思想

传统动态 3DGS 的瓶颈：形变计算量 **随外观密度线性增长**（每高斯每帧一次形变场查询）。高斯越多越慢。

DAMN-GS 的解法是**层级化组织**：让很多细节图元（高斯）**共享一个紧凑的形变模型**——即"运动围绕场景结构组织，而不是围绕外观密度"。

```
Quad = { 可形变矩形父节点, 嵌套的高斯 }

每帧流程:
  1. 父节点查询形变场 → 得到刚体运动 (R, t)      [1 次查询 / 父]
  2. 四角控制点定义空间变化的局部 warp W(x)      [解析计算, 无网络]
  3. 高斯在父局部系中渲染 → 跟随 W(x) 变换
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Quad 层级结构** | 父矩形承载刚体运动 + 低秩局部 warp；高斯只在父局部坐标系内表达外观 |
| **角点控制 warp** | 4 个学习到的角点控制 → 空间变化的局部形变，高斯解析跟随；支持表面拉伸/弯曲 |
| **解析 warp 应用** | 无需逐高斯网络推理，是性能提升的关键 |
| **残余非刚体吸收** | 重新摆姿势时，Quad 通过形变自身角点吸收残余误差 |
| **B 样条压缩** | 训练后用三次 B 样条拟合全局轨迹，替换形变场网络 |
| **粗到细初始化** | 先用父节点重建 coarse 几何，再在局部帧内初始化高斯 |

### 形变场查询次数对比

| 方法 | 形变场查询 | 备注 |
|------|-----------|------|
| Grid4D | \(N_{\text{gauss}}\) 次/帧 | 每高斯一次查询 |
| **DAMN-GS** | \(N_{\text{quad}}\) 次/帧 | 每父节点一次，Quad 数 ≪ 高斯数 |

---

## 公式

### Quad 的形变组合

设父节点 Quad \(q\) 在第 \(t\) 帧由形变场给出刚体位姿，角点控制给出局部 warp 场 \(W_q(\cdot)\)：

```math
\mathbf{x}'_t
  = \underbrace{\mathbf{R}_{q,t}\big(\mathbf{W}_q(\tilde{\mathbf{x}}_q)\big)}_{\text{局部 warp 后再刚体变换}}
    + \mathbf{t}_{q,t},
\qquad
\tilde{\mathbf{x}}_q = \mathbf{R}_{q,t}^{\!\top}\big(\mathbf{x} - \mathbf{t}_{q,t}\big)
```

高斯 \(\mathcal{G}_q\) 的形变可写作：

```math
\boldsymbol{\Sigma}'_t = \mathbf{R}_{q,t}\,\mathbf{J}_W(\tilde{\mathbf{x}}_q)\,
  \boldsymbol{\Sigma}\,
  \mathbf{J}_W(\tilde{\mathbf{x}}_q)^{\!\top}\mathbf{R}_{q,t}^{\!\top},
\qquad
\boldsymbol{\mu}'_t = \mathbf{R}_{q,t}\mathbf{W}_q(\tilde{\mathbf{x}}_q) + \mathbf{t}_{q,t}
```

其中 \(\mathbf{J}_W\) 是局部 warp 的雅可比（解析可算），\(\mathbf{R},\mathbf{t}\) 来自父节点的单次形变场查询。

### 角点控制的空间变化 warp

四角控制点 \(\{\mathbf{c}_i\}_{i=1}^{4}\) 定义双线性 warp：

```math
\mathbf{W}_q(\mathbf{u}) =
  (1-u)(1-v)\,\mathbf{c}_1 + u(1-v)\,\mathbf{c}_2
  + u v\,\mathbf{c}_3 + (1-u)v\,\mathbf{c}_4
```

对局部坐标 \(\tilde{\mathbf{x}}_q\) 归一化到 \((\bar{u},\bar{v})\in[0,1]^2\) 后代入。

### B 样条压缩

训练后用三次 B 样条拟合全局轨迹（对时间轴）：

```math
\boldsymbol{\mu}_t = \sum_{k} \mathbf{B}_k(t)\,\mathbf{P}_k,
\qquad
\mathbf{B}_k(t) = \binom{3}{k}(1-t)^{3-k}t^k\,\mathbf{M}^{3-k}\mathbf{M}^k\mathbf{M}^k
```

（未展示的细节以论文为准。）

---

## 代码片段

```python
# 概念实现：Quad 的刚体 + 解析局部 warp
import torch

def quad_warp(u, v, corners):
    """双线性 warp：corners: (B,4,3) -> (B,3)"""
    b = corners.shape[0]
    c = corners
    out = ((1-u)*(1-v))*c[:,0] + (u*(1-v))*c[:,1] + (u*v)*c[:,2] + ((1-u)*v)*c[:,3]
    return out

def apply_quad(gauss_xyz, gauss_cov, quads, parent_pose):
    """
    gauss_xyz: (N,3) 高斯中心（父局部系内的偏移已在 quads 中给出）
    quads:     (Q,4,3) 每 Quad 的角点控制
    parent_pose: (Q,4) R(3x3)+t(3)
    """
    idx = quads.gauss_index            # (N,) 每个高斯所属 Quad
    R = parent_pose[idx][:,:3,:3]      # (N,3,3)
    t = parent_pose[idx][:,3,:]        # (N,3)
    c = quads.corners[idx]             # (N,4,3)
    u = quads.uv[idx][...,0]; v = quads.uv[idx][...,1]
    warped = quad_warp(u, v, c)
    xyz = torch.einsum('nij,nj->ni', R, warped) + t
    return xyz, gauss_cov  # 协方差需乘 R 的雅可比
```

---

## 实验结论

- **数据集**：D-NeRF（含 monocular / 多场景）；另有更多场景用于「同等高斯数下速度」对比。
- **基线**：Grid4D、4D-GS 族、可编辑动态 3DGS 方法（Deformable-GS 等）。
- **结果**：
  - **D-NeRF 上平均 PSNR 超越 SOTA**；
  - 形变场查询次数比 **Grid4D 少 13.5×**；
  - 在**相同高斯数**下，**每个场景渲染都更快**，且平均精度更高；
  - 可编辑性：比先前可编辑方法**伪影更少**；
  - B 样条压缩：全局轨迹存储为形变场的 **1/2.5**，D-NeRF 上 PSNR 仅降 **0.36 dB**。

---

## 局限性

- Quad 的**矩形父节点**是强结构假设：对高度非凸、拓扑复杂或薄结构的场景，父节点覆盖效率会下降。
- 角点控制 warp 是**低秩/低维**的（B 样条双线性），难以表达高频非刚体形变（论文靠"吸收残余运动"缓解但非消除）。
- B 样条压缩后**丧失可编辑性**（压缩是为紧凑部署，不是为编辑）。
- 依赖高质量的**粗几何重建**（父节点）作为前提。

---

## 相关工作

- [[Grid4D]]
- [[4D Gaussian Splatting]]
- [[动态场景重建]]
- [[可编辑高斯泼溅]]

---

## 实现建议

- **实现难度**：**中高**（Quad 层级 + 角点 warp 的实现不复杂，但**训练范式需要重构**——要能训出"父节点刚体 + 角点残差"的分解，收敛调度要重新设计）
- **预期性能**：形变开销从 O(N_gauss) 降到 O(N_quad)，这是**数量级级别的架构性收益**
- **适用场景**：**实时动态场景**（AR/VR avatar、实时视频重投影）；以及需要"训练后可编辑"的内容管线
- **落地建议**：先用**刚体-only Quad**（角点不形变）作为最简版本跑通，能拿到大部分查询次数收益，再逐步加入角点 warp
- **优先级**：**高**（实时渲染域，直接服务于"实时"目标）

---

## 🥩 评述

这是一篇**架构性**改进论文——把形变计算从"per-Gaussian"降到"per-structure"是正确且可迁移的思路（类似把 ray traversal 从 per-pixel 提到 per-tile）。对墨鱼丸：Quad 抽象可以作为独立模块加在现有动态 3DGS 实现上，不需要改动渲染核（splatting kernel 不用动，只改形变阶段的数据供给）。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
