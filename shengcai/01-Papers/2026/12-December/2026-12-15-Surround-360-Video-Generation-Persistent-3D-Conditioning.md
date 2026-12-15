---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, 渲染, 360视频生成, 新视角合成, 视频扩散, 点云条件, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.22924
---

# Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning |
| **作者** | Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan (Meta Reality Labs / CMU) |
| **发表** | arXiv 2026-12-14（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.22924) |
| **DOI** | [10.48550/arXiv.2612.22924](https://doi.org/10.48550/arXiv.2612.22924) |
| **代码** | [Project Page](https://facebookresearch.github.io/surround/) |

---

## 核心贡献

> 用**点云渲染**（而非 Plücker rays）作为视频扩散模型的条件，从而从**任意数量、任意顺序**的透视图像生成**相机可控的 360° 视频**；关键是 360° 渲染在相机移出输入视场时**仍能保留重建点**，持续为生成提供引导。

1. **点云渲染条件**替代 Plücker rays → 更精确的相机控制、且**后训练量更少**。
2. **360° 渲染的"持久引导"性质**：透视渲染在相机离开输入视锥时会变空，而 360° 渲染倾向让重建点保持在视野内 → **持续引导**扩散生成。
3. **输入图像同时作为 context**（因为点云渲染稀疏且缺外观细节）。
4. **蒸馏为少步自回归生成器**，可流式生成长 360° 视频，**最高 6.8 fps**。
5. 生成的视频还能反哺出**更好的 3DGS 重建**（相对透视方法）。

---

## 技术方案

### 核心思想

**问题定位**：现有 NVS 方法把 3D 重建 + 视频扩散先验结合，但输出是**窄视场透视视频**；现有 360° 生成模型要么只做全景外扩（panoramic outpainting），要么**要求输入本身就是全景图**，因此无法利用多张无序透视照片。

**解法**：微调预训练视频扩散模型，改动极小；把条件从 Plücker rays 换成**点云渲染**。

| 技术 | 说明 |
|------|------|
| **Point-cloud render conditioning** | 相机位姿下渲染重建点云，得到条件帧；比 Plücker rays 表达更直接 |
| **360° 持久引导** | 相机绕到输入视场外时，点仍在 360° 渲染内 → 条件不中断 |
| **双条件输入** | 点云渲染（几何/位姿）+ 输入图像（外观/纹理） |
| **少步自回归蒸馏** | 把多步采样蒸馏成少步 AR 生成器 → 6.8 fps 流式长视频 |
| **整场景生成** | 一次生成整个场景而非逐视角 → 时间一致性更好 |

### 关键洞察

透视渲染的空视锥问题是 NVS + 扩散路线的根本痛点；**360° 渲染天然规避了这个问题**，因为重建点云在 360° 球面上几乎总有一半可见。这是一个"用输出域的选择来解决条件失效"的漂亮设计。

---

## 公式

点云渲染条件（概念式）：

```math
\mathcal{R}(\mathbf{v},\, P) = \big\{\, \pi_\mathbf{v}(p_i)\;:\; p_i \in P,\;
\Pr[z_i \le \pi_\mathbf{v}(p_i)] \,\big\},
\qquad z_i \sim \mathcal{N}(0,\sigma_i^2)
```

即把每个重建点投影到相机平面并 splat 成高斯斑块（这本身就是一个简化的点渲染过程）。

扩散条件（视频扩散模型的 inpainting/条件形式）：

```math
\epsilon_\theta\big(\,\mathbf{x}_t,\; t,\;
  \mathcal{C}_{\text{pcd}}(\mathbf{v}_t),\;
  \mathcal{C}_{\text{ctx}} \big)
```

其中 \(\mathcal{C}_{\text{pcd}}\) 为点云渲染序列，\(\mathcal{C}_{\text{ctx}}\) 为输入图像 context。

自回归滚动生成（长视频）：

```math
\mathbf{x}_{t+1: t+K}
  = \mathcal{G}\big(\mathbf{x}_{t-K:t},\,
      \mathcal{C}_{\text{pcd}}(\mathbf{v}_{t:t+K})\big),
\qquad
\mathcal{G} = \text{AR}(\text{DiT}_{\text{distilled}})
```

---

## 代码片段

```python
# 概念实现：点云渲染条件生成 + 360° 持久性检查
import torch

def render_pointcloud_condition(points, colors, K, R, T, H, W, sigma=0.01):
    """
    points: (P,3) 重建点（世界系）; colors: (P,3)
    K: (3,3) 内参; R: (3,3) 旋转; T: (3,) 平移
    返回 (H,W,3) 条件渲染帧
    """
    Pc = (R @ points.T + T[:, None]).T          # 相机系
    z = Pc[:, 2]
    valid = z > 1e-3
    uv = (K @ Pc[valid].T).T
    uv = uv[:, :2] / uv[:, 2:3]
    zv = z[valid]

    img = torch.zeros(H, W, 3, device=points.device)
    w = torch.exp(-0.5 * (1.0 / sigma) ** 2)     # splat 权重
    # 简单 z-buffer splatting
    for i in range(uv.shape[0]):
        xi, yi = int(uv[i,0].item()), int(uv[i,1].item())
        if 0 <= xi < W and 0 <= yi < H:
            if w > img[yi, xi, 0]:
                img[yi, xi] = colors[valid][i] * w
    return img


def pcd_persists_360(pcd, cam_R, fov_deg):
    """检查 360° 渲染下重建点是否仍在视野内（持久引导性质）。"""
    Pc = cam_R @ pcd.T
    z = Pc[2]
    ang = torch.arctan2(Pc[1], Pc[0])
    half = np.deg2rad(fov_deg / 2)
    # 360° 条件：只要点在朝向半球的任何位置即可（渲染到全景再裁剪）
    return (z > 0).sum() / max(1, len(pcd))
```

---

## 实验结论

- **数据**：多视图透视图像采集（真实场景）+ 生成基准。
- **基线**：透视 NVS 方法（CameraCtrl 类）、Surround 的透视版本、现有 360° 生成方法。
- **结果**：
  - **画质与相机控制**均超过现有 360° 生成方法；
  - 超过透视 NVS 方法及其自身透视版；
  - **时间一致性更好**（归因于"整场景一次性生成"）；
  - 蒸馏后**流式生成 360° 长视频，最高 6.8 fps**；
  - 其输出视频做 3DGS 重建的精度**优于透视方法生成的视频**（闭环收益）。

---

## 局限性

- 依赖**高质量点云重建**作为条件——重建质量直接决定生成上限。
- 视频扩散模型微调需要**大量多视图训练数据与算力**。
- 360° 视频的**几何一致性**（镜头移动时的视差正确性）仍可能失真（扩散模型本质）。
- 少步 AR 蒸馏后长视频可能**累积漂移**。

---

## 相关工作

- [[新视角合成]]
- [[视频扩散模型]]
- [[点云渲染]]
- [[360度视频生成]]

---

## 实现建议

- **实现难度**：**高**（需要视频扩散模型微调管线 + 少步自回归蒸馏 + 3D 重建）
- **预期性能**：6.8 fps 流式生成（已蒸馏）；未蒸馏版本慢得多
- **适用场景**：**沉浸式内容生成**（虚拟看房、360° 摄影替代方案）；AR/VR 场景漫游
- **落地建议**：若团队无大规模视频模型算力，可只借鉴其**条件设计**（点云渲染 vs Plücker rays）到现有 NVS 管线——这是一个低成本高收益的替换
- **优先级**：中（内容生成域，非渲染核心）

---

## 🥩 评述

严格说这篇偏"生成"而非"渲染"，但其中的**条件表示选择**（点云渲染优于 Plücker rays）与**360° 持久引导**的洞察对渲染管线有直接参考价值。另一个值得注意的闭环结论：生成视频 → 3DGS 重建精度更高，说明 360° 生成与显式 3D 表示之间存在正反馈，这对"用生成模型补全多视图数据"的工作流有借鉴意义。

**已记录。**
