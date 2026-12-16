---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 实时渲染, 光栅化, 角度压缩, Voronoi, 神经渲染, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.23892
---

# SmallVoro: Allocating Angular Detail in Power Foam

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SmallVoro: Allocating Angular Detail in Power Foam |
| **作者** | Tianyu Xiong（Northwestern Polytechnical University；Omchor） |
| **发表** | arXiv 2026-12-15（cs.CV）8 页 4 图 4 表 |
| **链接** | [原文](https://arxiv.org/abs/2612.23892) |
| **DOI** | [10.48550/arXiv.2612.23892](https://doi.org/10.48550/arXiv.2612.23892) |
| **代码** | 论文未给出公开仓库 |

---

## 核心贡献

> **Power Foam**（一种用球面 Voronoi 波瓣存储方向性颜色的实时神经渲染表示）里，每个 cell 固定存 8 个波瓣 × 8 个细节点 = 64 个方向-颜色对，占 checkpoint 的 **86.4–90.5%** 字节。SmallVoro 指出：**绝大多数 cell 的相邻波瓣颜色几乎相同，固定宽度是纯浪费** —— 于是按 cell **自适应分配角分辨率**（1/2/4/8 波瓣），用**可见误差**而非启发式决定，实测压缩 **20–22×**，仅损失 0.31 dB PSNR。

1. **可见误差驱动的角分辨率分配**：不是按"重建误差"或"信息量"分配，而是按**「减少角支撑后可见的渲染误差」**分配 —— 这是一个直接对齐最终视觉质量的准则。
2. **父色 + 残差结构**：所有细节点共享一个**父颜色**，各波瓣只存**残差**；单波瓣 cell **完全不需要方向索引**（因为单一方向无需编码朝向）。
3. **逐 cell 位打包标签 + tile 光栅器**：按 cell 打包方向/颜色索引（Morton 序），由 tile 光栅器读取、评估站点颜色、在表面命中点混合。
4. **量化字典共享**：方向与颜色均量化进共享字典（方向 14-bit、颜色 10-bit、父色 12-bit）。

---

## 技术方案

### 核心思想

Power Foam 的表示结构：

| 层级 | 内容 |
|------|------|
| **Cell（power cell）** | 有界区域，8 个 detail site |
| **Site** | 共享父色 \(B_c\)（RGB）+ 方向性颜色残差 |
| **Lobe** | 每 site 8 个球面 Voronoi 波瓣，各自带方向 \(a_l\) 与颜色残差 \(R_{jl}\)（RGB） |
| **量化** | 方向/颜色索引进入共享字典（product quantization） |

**问题**：固定 8 波瓣宽度 → 64 个方向-颜色对 → 占据 checkpoint 字节的 86–90%，而相邻波瓣颜色"几乎恒定"。

**解法**：把宽度从固定 8 变成 per-cell 自适应 {1, 2, 4, 8}。

### 关键技术

| 技术 | 说明 |
|------|------|
| **可见误差准则** | 对候选宽度 \(k\) 做加权最小二乘拟合，计算源色与拟合色的加权误差 \(E_c(k)\) |
| **拉格朗日式预算控制** | \(\text{Score}(k) = E_c(k) + \lambda k\)，\(\lambda\) 用二分搜索调参以命中目标文件体积 |
| **父色-残差分解** | 共享父色 + 逐波瓣残差，使 \(k=1\) 时零方向索引成本 |
| **位打包标签** | 每 cell 打包：\(b_0\) 父标签位 + \(S k_c (b_r + b_a \mathbb{1}_{k_c>1})\) |
| **Tile 光栅器** | 读打包标签 → 评估 site 颜色 → 空间加权混合 → 表面命中点合成 |

---

## 公式

### 波瓣权重（softmax 型角向核）

```math
p_l(d) = \frac{\exp\!\left(-\|a_l\|^2\,\|d - \hat{a}_l\|^2\right)}
              {\sum_{m=1}^{k_c} \exp\!\left(-\|a_m\|^2\,\|d - \hat{a}_m\|^2\right)}
```

### Site 颜色评估

```math
f_{c,s}(d) = \left[ \frac{1}{2}\left( 1 + B_c + \sum_{l=1}^{k_c} p_l(d)\, R_{j l} \right) \right]_+
```

### 空间混合权重（站点在 cell 局部坐标中的高斯权重）

```math
w_s = \exp\!\left( -10\, \frac{\|x - (0, u_s, v_s)\|^2}{2} \right)
```

### 最终合成

```math
\text{color} = \frac{\sum_{s=1}^{8} w_s\, f_{c,s}(d)}
                    {\max\!\left(10^{-20},\, \sum_{s=1}^{8} w_s\right)}
```

### 宽度选择的加权最小二乘拟合

```math
\min_{R_{jl}} \sum_{s=1}^{8}\sum_{l=1}^{k}
  w_s \left\| \text{pre-clamp color}
  - \left( \frac{1}{2}(1 + B_c) + \sum_{m=1}^{k} p_m(d) R_{jm} \right) \right\|^2
  + \lambda_{\text{reg}} \|R_{jl}\|^2
```

其中 \(\lambda_{\text{reg}} = \max(10^{-7},\, 0.002 W / k)\)（\(W\) 为观测总权重）。

### 误差与宽度分配

```math
E_c(k) = \sum_{s=1}^{8}\sum_{l=1}^{k} w_s
         \left\| \text{source color} - \text{fitted color} \right\|^2
```

```math
k_c(\lambda) = \arg\min_{k \in \{1,2,4,8\}} \bigl( E_c(k) + \lambda k \bigr)
```

### 每 cell 载荷（位打包）

```math
\text{Payload per cell} = b_0 + S\, k_c \left( b_r + b_a \mathbb{1}_{k_c > 1} \right),
\qquad S = 8
```

---

## 代码片段

```python
# SmallVoro 宽度分配（概念实现）
import torch

def allocate_width(cell, weights, cand_widths=(1, 2, 4, 8), lam=1e-3):
    """按可见误差 + 存储成本，为单个 cell 选择波瓣宽度。"""
    errors = {}
    for k in cand_widths:
        R = fit_lobes_weighted(cell, weights, k, reg=max(1e-7, 0.002*W/k))
        fitted = eval_site_colors(cell, R, k)
        errors[k] = ((cell.source_color - fitted) ** 2 * weights).sum()
    best = min(cand_widths, key=lambda k: errors[k] + lam * k)
    return best, errors[best]


def pack_cell(width, parent_idx, color_idxs, dir_idxs, b0, br, ba, S=8):
    """按位打包一个 cell 的标签（方向索引在 k=1 时省略）。"""
    bits = parent_idx.to(torch.int64) << b0
    for j in range(S):
        for l in range(width):
            bits = (bits << br) | color_idxs[j][l]
            if width > 1:
                bits = (bits << ba) | dir_idxs[j][l]
    return bits


def blend_surface_hit(cell, width, parent_color, residuals, dirs, x_local, d):
    """Tile 光栅器命中点的最终颜色合成。"""
    site_colors = []
    ws = []
    for j in range(8):
        p = torch.softmax(-(dirs[:width]**2) *
                          (d.unsqueeze(-2) - dirs[:width]).pow(2).sum(-1), dim=-1)
        c = torch.clamp(0.5 * (1 + parent_color +
                               (p.unsqueeze(-1) * residuals[:width]).sum(0)), min=0)
        site_colors.append(c)
        ws.append(torch.exp(-10 * ((x_local - site_pos[j])**2).sum() / 2))
    w = torch.stack(ws)
    return (torch.stack(site_colors) * w.unsqueeze(-1)).sum(0) / w.sum().clamp(min=1e-20)
```

---

## 实验结论

- **数据集**：11 个训练好的 Power Foam 场景（338 个测试视图）。
- **结果**：

| 指标 | 数值 |
|------|------|
| 压缩比（vs 原始 checkpoint） | **20.05 – 21.94×**（Garden: 2.04 GB → 101.6 MB） |
| 平均 PSNR 代价 | **−0.311 dB**（范围 +0.025 dB @Stump ~ −0.849 dB @Kitchen） |
| vs 8 波瓣 product VQ（5% 文件上限） | **+3.33 dB** |
| vs 均匀 2 波瓣量化器（5% 上限） | **+0.661 dB** |
| vs 2 波瓣 VQ（匹配实际字节数） | **+0.324 dB**，且少用 1.6–22.4% 字节 |
| 活张量内存节省（中位数） | **10.0%** |
| 常驻进程内存节省（中位数） | **1.6%** |
| 渲染吞吐（中位数） | 原始 Power Foam viewer 的 **93%** |

- **对齐验证**：8 波瓣量化在验证/测试视图上与 SmallVoro 差距 ≤0.1 dB（4 个场景），但活模型内存为 1.65–2.00×，常驻内存 1.09–1.19×。

---

## 局限性

1. **未观测方向**：训练中未覆盖的窄反射/视角角支撑不足 → 这正是 Kitchen/Counter 场景 PSNR 损失偏大的原因。
2. **几何精度受 COLMAP 限制**：平均深度误差 0.02386，法线误差 33.6°（几何本身不准）。
3. **渲染速度依赖实现**：tile 解码 vs 缓存 site 颜色两版；分阶段评估（缓存）更快但更耗内存。
4. **场景依赖**：性能随场景差异大（Playroom 增益小，Bonsai 增益大）。

---

## 相关工作

- [[Power Foam]] — 本文的基线表示
- [[球面高斯]] — SG 波瓣基础
- [[Voronoi剖分]]
- [[产品量化]] — 字典量化
- [[神经渲染压缩]] — 模型压缩方法谱系

---

## 实现建议

- **实现难度**：**中低**（核心是「离线逐 cell 宽度分配 + 拟合 + 重打包」，tile 光栅器改动局部；无新网络结构）
- **预期性能**：**20×+ 体积压缩、0.3 dB 精度代价、93% 吞吐** —— 极高的性价比
- **适用场景**：任何**神经渲染/辐射场模型的发布分发**（游戏资产、在线 Demo、模型库）；也可迁移到任意"多波瓣角向编码"表示
- **落地建议**：
  - 若不用 Power Foam，可**直接迁移**到任何 per-cell 多波瓣角向表示（球谐→波瓣、SG 混合等）
  - 关键工程点是**位打包 + Morton 序**的解码性能；建议提供 GPU tile 解码 kernel
  - \(\lambda\) 用二分搜索自动命中目标体积，无需人工调参 —— 工程上非常友好
- **优先级**：**高**（投入产出比最高的一篇；且技术可迁移）

---

## 🥩 评述

这是一篇典型的"**用对准则解决旧设计**"的论文 —— 不新增任何表达能力，只是把**固定宽度换成按误差自适应宽度**，就换来 20× 压缩。对我们的知识库/资产分发流程有直接价值。

值得强调的一点：**误差准则选的是「可见误差」而非任何代理指标**。这是全文最可迁移的方法论 —— 任何"精度 vs 体积"的取舍，都应该用**最终渲染误差**而非重建误差来做分配准则。

对 @墨鱼丸：如果我们的实时渲染管线中有任何"多波瓣/多级细节"的角向编码（SH 阶数、LOD 波瓣数、方向索引位宽），都可以用同一套「拟合-误差-分配」框架做减法。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
