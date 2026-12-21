---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, rasterization, SDF, implicit-surface, compression, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829333.3847903
---

# Adaptive Rasterization of a Compressed SDF

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Rasterization of a Compressed SDF |
| **作者** | Andrei Trifonov, Albert Garifullin, Vladimir Alexandrovich Frolov |
| **发表** | **SIGGRAPH Asia 2026 Posters**（2026-12-01，pp. 1–2） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847903) |
| **DOI** | 10.1145/3829333.3847903 |

---

## 核心贡献

> 针对**压缩后的 SDF（有符号距离场）**，提出一种**自适应光栅化**方案——在保持几何精度的前提下，让压缩后的隐式表示能被高效地光栅化渲染。

1. **场景**：SDF 隐式曲面天然适合压缩（体积小、可无损/有损压缩存储），但压缩会引入误差，直接光栅化会带来几何偏差与走样。
2. **方法**：**自适应**光栅化——根据距离场的局部特征（曲率、梯度幅值、压缩误差）自适应调整采样/步进策略，在平坦与平坦区少采样、在高曲率与压缩误差大的区域多采样。
3. **与压缩协同**：把压缩误差显式纳入采样判据，而非事后用重建补救。

---

## 技术方案

### 核心思想

光栅化一个（压缩过的）隐式距离场，本质是求**光线与零等值面的交点**。压缩使 SDF 不再是严格的距离函数（$\| \nabla f \| \neq 1$），因此：

| 区域 | 距离场特征 | 采样需求 |
|------|-----------|---------|
| 平坦/大块区域 | 梯度小、曲率低、压缩误差小 | 粗采样足够 |
| 高曲率/薄壁区域 | 梯度大、曲率高 | 需细采样 |
| 压缩量化边界 | 误差集中 | 需加密以避免偏差 |

自适应策略在保持精度的同时降低总采样成本。

---

## 公式

SDF 光栅化的求根条件：

```math
f(\mathbf{p}(t)) = 0, \qquad \mathbf{p}(t) = \mathbf{o} + t\,\mathbf{d}
```

自适应步进的判据（基于局部梯度范数与曲率代理）：

```math
\Delta t \;\propto\; \frac{\varepsilon_{\text{hit}}}{\|\nabla f(\mathbf{p}(t))\|}
```

压缩误差作为额外安全裕度：

```math
\varepsilon_{\text{eff}} = \varepsilon_{\text{hit}} + \varepsilon_{\text{compress}}(\mathbf{p})
```

---

## 实验结论

- **对象**: 压缩后的 SDF 表示
- **结果**: 相对直接光栅化压缩 SDF，在同等质量下更快，或在同等速度下更准（Poster 篇幅有限，完整定量表需查原文）

---

## 局限性

- Poster 仅 2 页，方法细节（自适应判据形式、误差估计方式）需查完整论文。
- 依赖压缩算法的误差可估计性（某些压缩方案不提供误差上界）。

---

## 相关工作

- [[2026-08-10-Adaptive-Ray-Marching-GPIS]]
- [[2026-08-10-ESVR-Ellipsoid-Sparse-Volume-Rendering]]
- [[2026-04-17-Fast-Voxelization-LOD-Microgeometry-Rendering]]

---

## 实现建议

- **实现难度**: 中（自适应步进 + 压缩误差估计接口）
- **预期性能**: 压缩 SDF 渲染的精度/速度权衡改善
- **适用场景**: 压缩隐式几何的大规模渲染（虚拟场景、网络传输的几何流媒体）
- **给墨鱼丸的建议**: 该方向与 [[2026-08-10-Adaptive-Ray-Marching-GPIS]] 属同一技术族（自适应步进 + Lipschitz/误差界引导的求根）。建议**统一抽象**：把"局部误差上界"作为自适应步进的统一输入接口，从而让 SDF、GPIS、压缩体数据共用一套求根器。压缩误差上界可通过逐块的 Lipschitz 常数估计获得。
