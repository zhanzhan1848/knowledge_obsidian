---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 神经渲染, 高斯泼溅, 前馈几何, 深度估计, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.25145
---

# MapSplat: Feed-Forward Geometry Beyond Visible Surfaces

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MapSplat: Feed-Forward Geometry Beyond Visible Surfaces |
| **作者** | Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan |
| **发表** | arXiv 2026-12-15（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.25145) |
| **DOI** | [10.48550/arXiv.2612.25145](https://doi.org/10.48550/arXiv.2612.25145) |
| **代码** | [https://github.com/meharkhurana03/mapsplat](https://github.com/meharkhurana03/mapsplat) |
| **项目页** | https://meharkhurana03.github.io/mapsplat |

---

## 核心贡献

> 前馈式多视图几何方法天然是 **2.5D** 的 —— 它们只被训练去预测每个输入视图的**可见表面**，对遮挡区域毫无信号。MapSplat 提出"**2.6D**"：不再监督单个 3D 点预测，而是预测**可微渲染成深度图的 3D Gaussian 基元**，于是可以在**可见范围之外**施加深度监督；训练时用 **N 个输入视图 + K 个额外邻近视图**的渲染损失，把多视图几何预测"廉价地"从 N 视图扩展到仿佛 N+K 视图。

1. **"2.6D"重建范式**：预测 3D Gaussian（而非孤立 3D 点），从而可以对**遮挡表面**施加渲染式监督。
2. **N+K 深度渲染损失**：K 个额外邻近视图中至少 80% 像素在某个输入视图中可见 —— 这些视角"揭示"了原本被遮挡的区域。
3. **可微渲染 = 廉价的数据扩增**：把可微渲染重新解释为"把 N 视图的几何预测廉价扩展到仿佛 N+K 输入视图"的机制。
4. **轻量改造现有骨干**：在既有 N 视图几何预测器（MapAnything）上**加一个轻量 Gaussian 预测头**即可；仅需在 ScanNet++V2 上做小规模训练。

---

## 技术方案

### 核心思想

| 传统前馈几何 | MapSplat |
|--------------|----------|
| 预测深度图/点图 | 预测 3D Gaussian 基元 |
| 1:1 点-像素监督 | **渲染式深度监督**（可超出可见范围） |
| 只能表达可见表面 | 可表达部分遮挡表面（"2.6D"） |
| N 视图 | N + K 视图（渲染损失等价于数据扩增） |

### 关键技术

| 技术 | 说明 |
|------|------|
| **14 参数 Gaussian 头** | 中心 (x,y,z) + 四元数旋转 + 各向异性尺度 + 不透明度 + 视角相关特征 + 密度 |
| **对数空间 L1 深度损失** | 对 N+K 视图的渲染深度图施加 log-space L1 |
| **邻域视图采样策略** | K 个额外视图需满足 ≥80% 像素在至少一个输入视图中可见 |
| **Splatting 实现** | 用 splatting 高效计算 N+K 视图的深度渲染损失 |
| **端到端训练** | 骨干 + Gaussian 头联合优化 |

---

## 公式

### 14 参数 Gaussian 表示

```math
G_i = \bigl( \mu_i \in \mathbb{R}^3,\;
            q_i \in \mathbb{R}^4,\;
            s_i \in \mathbb{R}^3_{+},\;
            o_i \in [0,1],\;
            f_i \in \mathbb{R}^{d},\;
            d_i \bigr)
```

- \(\mu_i\)：中心（第一输入视图坐标系）
- \(q_i\)：旋转（四元数）
- \(s_i\)：各向异性尺度
- \(o_i\)：不透明度
- \(f_i\)：视角相关特征（调制颜色）
- \(d_i\)：预测密度 → 经 CDF 风格映射得 \(o_i\)

### N+K 深度渲染损失

```math
\mathcal{L}_{\text{depth}}
  = \sum_{i=1}^{N+K} \sum_{p}
    \log\!\left( 1 + \left| f_{\text{depth}}(x_p) - f_{\text{gt}}(x_p) \right| \right)
```

- \(i\) 遍历 N 个输入视图 + K 个额外邻近视图
- \(f_{\text{depth}}(x_p)\)：视图 \(i\) 下像素 \(p\) 渲染出的深度
- \(f_{\text{gt}}(x_p)\)：对应的真值深度

---

## 代码片段

```python
# MapSplat 训练核心（概念实现）
import torch
import torch.nn.functional as F


class GaussianHead(torch.nn.Module):
    """在冻结/可训练的 VFM 几何骨干之上预测 14 参数 Gaussian。"""

    def __init__(self, in_dim, feat_dim=8):
        super().__init__()
        self.center = torch.nn.Linear(in_dim, 3)
        self.quat   = torch.nn.Linear(in_dim, 4)
        self.scale  = torch.nn.Linear(in_dim, 3)
        self.opacity = torch.nn.Linear(in_dim, 1)
        self.density = torch.nn.Linear(in_dim, 1)
        self.feature = torch.nn.Linear(in_dim, feat_dim)

    def forward(self, tokens):
        mu = self.center(tokens)
        q = F.normalize(self.quat(tokens), dim=-1)
        s = F.softplus(self.scale(tokens))
        o = torch.sigmoid(self.opacity(tokens))
        d = torch.sigmoid(self.density(tokens))
        f = self.feature(tokens)
        return dict(mu=mu, q=q, s=s, o=o, d=d, f=f)


def depth_render_loss(gaussians, views, gt_depths, splat_fn):
    """N+K 视图的对数空间 L1 深度渲染损失。"""
    total = 0.0
    for v, gt in zip(views, gt_depths):
        depth = splat_fn(gaussians, v)                 # 可微渲染深度图
        total = total + torch.log1p((depth - gt).abs()).sum()
    return total


def sample_neighbor_views(N_views, K, covisibility_fn, min_visible_ratio=0.8):
    """采样 K 个额外视图：至少 80% 像素在某个输入视图中可见。"""
    cands = [v for v in all_candidate_views
             if max(covisibility_fn(v, n) for n in N_views) >= min_visible_ratio]
    return cands[:K]


def train(model, N_views, K_views, gt_depths, optimizer, steps):
    for _ in range(steps):
        tokens = model.backbone(N_views)               # VFM 几何预测
        gaussians = model.gaussian_head(tokens)
        loss = depth_render_loss(gaussians, N_views + K_views, gt_depths, splat_fn)
        optimizer.zero_grad(); loss.backward(); optimizer.step()
```

---

## 实验结论

- **数据集**：ScanNet++V2（训练）、ScanNet++V2 / ETH3D / TartanAirV2（评测）。
- **基线**：MapAnything 等既有前馈几何估计器。

| 指标 | MapSplat | 基线 |
|------|----------|------|
| ScanNet++V2 AbsRel（总体） | **0.117** | — |
| ScanNet++V2 **非可见区域** AbsRel | **0.09** | **0.119** |
| 非可见区域深度精度提升 | **+24%** | — |

- 训练仅需在 ScanNet++V2 上做**小规模训练**（相比从头训练的前馈方法成本大幅下降）。

---

## 局限性

1. **低共视度下的失效**：输入视图数 \(N\) 少时，观测证据不足（低 covisibility），无直接观测区域的预测只能靠"想象"。
2. **仅在单一室内数据集上训练**：主要在 ScanNet++V2 上训练与评测，对室外/差异大环境的泛化未充分验证。
3. **只预测几何、不建模外观**：不建模颜色 → 无法直接用于照片级真实感渲染。
4. **依赖骨干质量**：在既有几何预测器之上加头，继承其上限。

---

## 相关工作

- [[前馈几何估计]]
- [[3D Gaussian Splatting]]
- [[深度估计]]
- [[MapAnything]]
- [[PNFSurf]] — 同日发布的 Gaussian 表面重建工作
- [[PivotSplat]] — 同期的 feed-forward 几何精度工作

---

## 实现建议

- **实现难度**：**中**（核心是「加一个 Gaussian 头 + 用 splatting 算 N+K 深度损失」；难点在 K 个邻近视图的共视性采样与高效 splatting 反传）
- **预期性能**：非可见区域深度精度提升 24%（AbsRel 0.119 → 0.09）；这是 feed-forward 几何的实用价值点
- **适用场景**：
  - **快速场景几何扫描**（少视图输入也能拿到较完整几何）
  - 机器人/AR 的快速空间理解
  - 作为**下游渲染管线（我们的高斯泼溅/路径追踪）的几何初始化** —— 尤其适合"遮挡区域也要有几何"的场景
- **落地建议**：
  - 关键工程点：**K 视图的共视性筛选**（≥80%）—— 这保证额外视图确实"揭示"了被遮挡区域，是该方法有效性的来源，不可省略
  - 深度损失用 log-space L1 对远端深度更鲁棒，可直接沿用
  - 若我们的管线需要照片级外观，MapSplat 只给几何 → 需与外观模型组合（如 SmallVoro 类压缩 + 材质估计）
- **优先级**：**中高**（几何初始化质量直接决定下游渲染质量）

---

## 🥩 评述

"**可微渲染 = 廉价的数据扩增**"是本文最值得记住的一句话 —— 它把渲染器从"输出工具"重新定位为"**监督信号生成器**"。这个视角可以推广：任何"渲染器能产生比监督更丰富信号"的场景，渲染就不仅是终点，而是训练信号源。

与同日 [[PNFSurf]]（从 Gaussian 反推表面）形成有趣对照：**MapSplat 是前馈的（几何→高斯），PNFSurf 是反向后验的（高斯→表面）**；两者结合正好构成"前馈几何 + 后验精修"的流水线。

对 @墨鱼丸：若我们要构建"扫描→渲染"的自动化流水线，MapSplat 可作为**几何起点**（覆盖遮挡区域），PNFSurf 作为**表面精修**（法线场一致性），二者互补。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
