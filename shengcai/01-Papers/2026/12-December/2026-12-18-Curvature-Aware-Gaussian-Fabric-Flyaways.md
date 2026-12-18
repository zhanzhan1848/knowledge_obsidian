---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, fabric, flyaways, gaussian-splatting, microgeometry, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842342
---

# Curvature-Aware Multi-Scale Gaussian Appearance Model for Fabric Flyaways

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Curvature-Aware Multi-Scale Gaussian Appearance Model for Fabric Flyaways |
| **作者** | Apoorv Khattar, Juan Raúl Padrón Griffe, Lingqi Yan, Zahra Montazeri（Adobe Research） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842342) |
| **DOI** | 10.1145/3829340.3842342 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 真实织物因纱线成形不规则、缝合工艺与日常磨损而产生瑕疵，导致细纤维从织物表面**伸出**，形成特征性的"绒毛"外观（**flyaways**）。SOTA 方法把 flyaways 建模为显式曲线或叠加在基底层上的体积介质，但**渲染代价高昂且难以实现**。本文提出一个**多尺度模型**，用存储在**可平铺 3D 纹理**中的 **Gaussian** 来表示 flyaways。

1. **Gaussian 化的 flyaways**：用 Gaussian 而非曲线表示飞毛，使**基于纹理足迹的高效聚合**成为可能——近景可分辨单根纤维，远景自然融合为柔和朦胧的剪影。
2. **可平铺 3D 纹理存储**：无缝与既有的**表面型或曲线型织物模型**（定义基础层）集成。
3. **避免数千显式曲线基元**：不生成成千上万的显式曲线，从而**避免复杂的 BVH** 与**高 spp 需求**。
4. **曲率感知**：利用织物表面曲率信息指导飞毛的分布与外观。

---

## 技术方案

### 核心思想

**flyaways 的渲染难题**：真实飞毛需要**数万根**细曲线。每根曲线都需要 BVH 遍历 → 复杂度高，且高 spp 才能覆盖。

**Gaussian 化的优势**：
- Gaussian 是**紧凑的光栅化基元**（无需光线求交）；
- 放在**可平铺 3D 纹理**中 → 天然的空间局部性，聚合高效；
- 多尺度行为**免费获得**：近景时单个 Gaussian 分辨得出，远处时多个自然融合。

**曲率感知的作用**：织物弯曲处（高曲率）的纤维更易伸出飞毛；平坦处少。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Gaussian-based flyaways** | 用 Gaussian 替代显式曲线 |
| **Tileable 3D texture storage** | 可平铺 3D 纹理存储 + 足迹聚合 |
| **Multi-scale LOD behavior** | 近景清晰 / 远景柔化，自动获得 |
| **Curvature-aware distribution** | 用表面曲率指导飞毛密度与外观 |
| **Seamless integration** | 与表面型/曲线型织物基础层集成 |

---

## 公式

```math
\text{飞毛分布（曲率感知）}:\quad
\rho_{\text{fly}}(\mathbf{x}) \;\propto\; \kappa(\mathbf{x})^\beta,
\qquad \kappa = \text{表面曲率}
```
```

\[
\text{3D 纹理足迹聚合}:\quad
\mathbf{c}(\mathbf{x}) = \sum_{j} \exp\Big(-\tfrac{\|\mathbf{x}-\boldsymbol{\mu}_j\|^2}{2\sigma_j^2}\Big)\,\mathbf{c}_j,
\qquad
\boldsymbol{\mu}_j \in \text{tileable 3D texture}
\]

\[
\text{多尺度自然过渡}:\quad
\sigma_{\text{screen}} = \sigma_j \cdot \frac{\|\mathbf{x}-\mathbf{c}\|}{Z}
\;\Rightarrow\;
\text{近景可分辨、远景融合}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：曲率感知的织物飞毛高斯渲染
struct FabricFlyaway {
    Texture3D  flyawayVolume;   // 可平铺 3D 纹理存 Gaussian
    std::vector<Curv> surfaceCurv; // 基底曲面曲率

    Vec3 shadeRay(const Ray& ray, const FabricSurface& fabric) {
        // 1) 基底层（表面型或曲线型织物模型）
        Vec3 base = fabric.shadeBase(ray);

        // 2) 飞毛层：沿光线在 3D 纹理中聚合 Gaussian
        //    足迹由屏幕空间投影决定 -> 自动多尺度
        Vec3 fly(0,0,0);
        float trans = 1.0f;
        for (float t = ray.tNear; t < ray.tFar; t += step) {
            Vec3 p = ray.at(t);
            // 3D 纹理查表（周期平铺）
            auto [g, alpha] = sampleFlyawayTexture(p);
            // 曲率调制飞毛密度
            float kappa = interpolateCurvature(p, fabric);
            float a = alpha * pow(kappa, beta);
            // 前向 alpha 合成
            fly   += trans * a * g.color;
            trans *= (1.0f - a);
        }
        return base * trans + fly;
    }
};
```

---

## 实验结论

- **基线**：显式曲线基元飞毛、体积介质飞毛模型、纯表面/曲线织物模型。
- **结果**：与既有的表面型/曲线型织物基础层**无缝集成**；避免复杂 BVH 与高 spp 需求；近景保留单根纤维、远景自然融合。
- **具体数值**：摘要未披露。

---

## 局限性

- Gaussian 化相比真实曲线在极端近景下仍有形状差异。
- 曲率驱动是启发式（真实飞毛还受纱线捻向、静电等影响）。
- 3D 纹理的存储与采样开销。

---

## 相关工作

- [[2026-04-17-Fast-Voxelization-LOD-Microgeometry-Rendering]]
- [[2026-06-22-Controllable-Texture-Tiling-Diffusion]]
- [[2026-12-18-Procedural-Neural-Shading-Mesoscale-Detail]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：显著降低飞毛渲染复杂度（无 BVH、低 spp）
- **适用场景**：
  - **影视级角色渲染**（布料、绒布、毛毡）
  - **实时角色渲染**（游戏中的毛发/绒毛边缘）
  - 高分辨率资产离线渲染
- **落地建议**：与团队角色/资产管线结合价值高；3D 纹理 + 足迹聚合的实现方式可迁移到其它微几何（毛发、绒毛）

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— Gaussian 化飞毛 + 曲率感知，多尺度特性免费获得，设计巧妙
- **实用性**：⭐⭐⭐⭐☆ —— 布料渲染的实际痛点
- **难度**：中
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
