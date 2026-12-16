---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 神经渲染, 高斯泼溅, 前馈几何, 几何精度, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.23577
---

# PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views |
| **作者** | arXiv 提交人（见原文作者列表） |
| **发表** | arXiv 2026-12-15（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.23577) |
| **DOI** | [10.48550/arXiv.2612.23577](https://doi.org/10.48550/arXiv.2612.23577) |
| **代码** | 论文未在摘要中给出仓库地址 |

---

## 核心贡献

> 密集视图下的前馈 Gaussian Splatting 会产生**冗余重叠的 3D Gaussian** → 模糊 + 几何不准。PivotSplat 提出 **pivot-based token merging**：把 patch token 反投影到 3D 后，把冗余 token **合并到被选中的 pivot token**，形成**冻结的 3D 区域**。解码器要适配的 Gaussian 数量因此减少，**得以把表达能力集中在几何准确度上**。

1. **Pivot token 合并策略**：选出代表性 pivot token；每个非 pivot token 按"位置 + 外观"相似度合并到最相似的 pivot，合并后的 token 构成**冻结的 3D 区域**。
2. **几何/外观双解码器**：几何解码器从合并后的 token 预测 Gaussian 的中心 \(p_g\)、尺度 \(s_g\)、旋转 \(q_g\)；外观解码器预测颜色。
3. **显式几何监督**：RGB 损失之外，引入**深度 L1 损失**与**法线一致性损失**（相邻视角间渲染法线的角度一致性）。
4. **随机体渲染 (stochastic volume rendering)**：沿光线采样有限点、查询邻域 Gaussian 贡献，兼顾效率与可微性。

---

## 技术方案

### 核心思想

| 问题 | 解法 |
|------|------|
| 密集视图 → 冗余重叠 Gaussian → 模糊 + 几何不准 | pivot 合并冗余 token → 冻结 3D 区域 → 解码器负担下降 |
| 只靠 RGB 损失 → 几何不准 | 显式加深度 L1 + 跨视角法线一致性 |
| 全量 Gaussian 渲染开销大 | 随机体渲染（沿光线有限采样） |

### 关键技术

| 技术 | 说明 |
|------|------|
| **Pivot 选择与合并** | 合并比 \(\rho\) 控制；相似度含距离衰减系数 \(\sigma\) |
| **冻结 3D 区域** | 合并后的 token 固定，作为几何解码器的输入 |
| **深度监督** | \(\mathcal{L}_{\text{depth}} = \lambda_{\text{depth}} \cdot L_1(\text{depth}_{\text{rendered}}, \text{depth}_{\text{gt}})\) |
| **法线一致性** | \(\mathcal{L}_{\text{normal}} = \lambda_{\text{normal}} \cdot (1 - \cos\theta)\)，\(\theta\) 为相邻视角渲染法线夹角 |
| **随机体渲染 + 深度提取** | 沿光线累积颜色/不透明度；深度由不透明度阈值或期望深度得到 |

---

## 公式

### 总损失

```math
\mathcal{L} = \mathcal{L}_{\text{rgb}} + \lambda_{\text{depth}} \mathcal{L}_{\text{depth}}
            + \lambda_{\text{normal}} \mathcal{L}_{\text{normal}}
```

RGB 部分（L1 + Charbonnier 组合）：

```math
\mathcal{L}_{\text{rgb}}
  = \lambda_{L1}\, L_1\!\left(I_{\text{rendered}}, I_{\text{gt}}\right)
  + \lambda_{\text{charb}}\, \text{Charbonnier}\!\left(I_{\text{rendered}}, I_{\text{gt}}\right)
```

实际权重（论文 Eq.11）：Replica / TUM 用 \(\lambda_{\text{depth}}=0.02,\ \lambda_{\text{normal}}=2.5\)；DLIDV 用 \(\lambda_{\text{depth}}=0.02\)。

### 深度与法线项

```math
\mathcal{L}_{\text{depth}} = \lambda_{\text{depth}}\,
  L_1\!\left(\text{depth}_{\text{rendered}},\; \text{depth}_{\text{gt}}\right)
```

```math
\mathcal{L}_{\text{normal}} = \lambda_{\text{normal}} \cdot
  \bigl(1 - \cos \theta\bigr),
\qquad
\theta = \angle\!\left(n^{v}_p,\; n^{v+1}_p\right)
```

### 随机体渲染与深度提取

```math
C(x) = \sum_{i} T(x)\, \alpha_i(x)\, c_i,
\qquad
T(x) = \prod_{i}\left(1 - \alpha_i(x)\right)
```

```math
\text{depth}(x) = \int x \, T(x)\, \alpha(x)\, dx
```

（阈值法：累积不透明度首次超过 0.5 的采样点。）

### Pivot 合并相似度（含距离衰减）

```math
s(i, j) = \text{appearanceSim}(i, j) \cdot
          \exp\!\left( - \sigma \, \lVert p_i - p_j \rVert \right)
```

---

## 代码片段

```python
# PivotSplat 核心（概念实现）
import torch


def pivot_token_merge(tokens3d, appearance_feats, rho=0.5, sigma=0.3):
    """选出 pivot token，把非 pivot token 合并到最相似的 pivot。"""
    n = tokens3d.shape[0]
    n_pivot = max(1, int(n * (1 - rho)))
    pivot_idx = select_representative_pivots(tokens3d, appearance_feats, n_pivot)

    merged = tokens3d.clone()
    for i in range(n):
        if i in pivot_idx:
            continue
        # 位置 + 外观相似度
        sim = appearance_feats @ appearance_feats[pivot_idx].T
        dist = torch.exp(-sigma * torch.norm(
            tokens3d[i][None] - tokens3d[pivot_idx], dim=-1))
        j = pivot_idx[torch.argmax(sim * dist)]
        merged[i] = merged[j]                     # 合并到 pivot → 冻结 3D 区域
    return merged, pivot_idx


def geometry_decoder(merged_tokens):
    """从合并后的（冻结）token 预测 Gaussian 几何。"""
    p_g = self.head_center(merged_tokens)
    s_g = torch.nn.functional.softplus(self.head_scale(merged_tokens))
    q_g = torch.nn.functional.normalize(self.head_quat(merged_tokens), dim=-1)
    return p_g, s_g, q_g


def stochastic_volume_render(gaussians, ray, n_samples=32, radius=None):
    """沿光线有限采样 + 邻域 Gaussian 贡献查询。"""
    ts = ray.sample(n_samples)
    C = torch.zeros_like(ray.dirs[..., 0])
    T = torch.ones_like(C)
    depth = torch.zeros_like(C)
    for t in ts:
        # 查询 t 邻域内的 Gaussian（空间哈希 / KNN）
        idx = query_neighbors(gaussians, ray.o + ray.d * t, radius)
        a, c = gather_alpha_color(gaussians, idx)
        a = a * step_weight(ts)
        C = C + T * a * c
        depth = depth + T * a * t
        T = T * (1 - a)
    return C, depth


def total_loss(render_out, gt, depth_out, gt_depth, normals, n_adjacent):
    L_rgb = w_l1 * l1(render_out['rgb'], gt['rgb']) + \
            w_charb * charbonnier(render_out['rgb'], gt['rgb'])
    L_depth = 0.02 * l1(depth_out, gt_depth)
    L_normal = 2.5 * (1 - cos_angle(normals, n_adjacent)).mean()
    return L_rgb + L_depth + L_normal
```

---

## 实验结论

- **数据集**：Replica、TUM、DLIDV（200 视图稠密设置）。
- **基线**：AnySplat、DA3、QuerySplat。

### RGB 合成

| 数据集 | 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|--------|------|--------|--------|---------|
| Replica | **PivotSplat (Full)** | **28.82** | **0.868** | 0.237 |
| | AnySplat | 27.08 | — | — |
| | DA3 | 27.82 | — | — |
| | QuerySplat | 27.48 | — | — |
| TUM | **PivotSplat (Full)** | **19.97** | **0.730** | 0.438 |
| | AnySplat | 18.74 | — | — |
| | DA3 | 19.08 | — | — |
| DLIDV | **PivotSplat (Full)** | **20.45** | **0.607** | 0.438 |
| | AnySplat | 17.08 | — | — |
| | DA3 | 17.27 | — | — |

### 深度精度

| 数据集 | 方法 | RMSE ↓ | AbsRel ↓ | δ₁.₂₅ ↑ |
|--------|------|---------|----------|----------|
| Replica | **PivotSplat (Full)** | **12.59** | **88.84%** | **95.21%** |
| | AnySplat | 20.92 | 67.43% | 85.77% |
| | DA3 | 20.29 | 67.59% | 85.89% |
| TUM | **PivotSplat (Full)** | **2.94** | **89.96%** | **95.09%** |
| | AnySplat | 3.91 | 82.20% | 87.35% |
| DLIDV | **PivotSplat (Full)** | **2.94** | **89.19%** | **94.96%** |
| | AnySplat | 3.91 | 82.05% | 87.35% |

- 关键结论：**深度精度大幅领先**（RMSE 降约 40%），同时 RGB 质量也领先。

---

## 局限性

1. **冻结骨干**：大幅缩短训练时间，但**重建能力被绑定到 VFM 的能力上限**，且**无法联合优化**骨干与 Gaussian 解码器 → 无法扩展到大场景与流式输入。
2. **解码迭代数 \(L\)**：\(L>4\) 或 \(6\) 后收益递减，但训练时间线性增长。
3. **合并比 \(\rho\) 敏感**：过高（如同 TUM 上 \(\rho=0.9\)）会掉点。
4. **距离衰减系数 \(\sigma\)** 敏感（最优区间约 0.1–1.0）。
5. **依赖预训练 VFM**：性能受骨干限制；联合训练代价高，本文未探索。

---

## 相关工作

- [[3D Gaussian Splatting]]
- [[前馈几何估计]]
- [[DA3]]
- [[AnySplat]]
- [[深度估计]]
- [[MapSplat]] — 同期的 feed-forward 几何精度工作

---

## 实现建议

- **实现难度**：**中**（pivot 合并 + 双解码器 + 深度/法线监督，组件清晰；难点在邻域查询的高效实现）
- **预期性能**：深度 RMSE 降约 40%，RGB PSNR 领先 1–3 dB；训练时间因冻结骨干而短
- **适用场景**：
  - **稠密视图的快速几何重建**（扫描、AR 快速建模）
  - 需要**几何准确**的下游任务（网格化、测量、仿真）
- **落地建议**：
  - 与 [[MapSplat]] 对比选择：**MapSplat 强在遮挡区域（2.6D），PivotSplat 强在几何精度与稠密视图**。二者可串联：MapSplat 提供初始几何 → PivotSplat 式深度/法线监督精修
  - 深度 + 法线一致性两项监督是**成本最低、收益最直接**的部分，可脱离 pivot 合并单独引入现有前馈管线
  - 相似度中的距离衰减 \(\sigma\) 是主要调参点，建议做一次网格搜索
- **优先级**：**中高**

---

## 🥩 评述

"**减少解码器的负担 → 换来更强的几何表达力**"是一个反直觉但正确的设计直觉。冻结骨干看似"放弃"了联合优化的上限，实则换来了训练速度 + 几何精度 —— 因为在稠密视图下，冗余 token 才是模糊的真正来源。

值得注意的是它与 [[MapSplat]] 形成了**同日双篇**的对照：两篇都用前馈 Gaussian 解决几何问题，一个攻「遮挡区域覆盖」，一个攻「几何精度」。这两条线恰好是我们离线几何管线的两个正交痛点。

对 @墨鱼丸：**深度 L1 + 跨视角法线一致性**这两项是通用可插拔的监督项，任何基于高斯泼溅的重建管线都可以直接加装。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
