---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, variable-focus, zoom-rendering, defocus, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842186
---

# FocalGS: Adaptive Focal 3D Gaussian Splatting for Continuous Zoom Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FocalGS: Adaptive Focal 3D Gaussian Splatting for Continuous Zoom Rendering |
| **作者** | Zeyu Liu, Chao Wang, Jiahao Wu, Jie Liang, Ronggang Wang（深圳大学 / 腾讯） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842186) |
| **DOI** | 10.1145/3829340.3842186 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 不同焦距拍摄的图像存在**耦合变化**：视场角（FOV）、透视关系与**离焦模糊**同时改变，难以在观测间建立一致对应关系。这给支持**连续变焦（continuous zoom）**的统一场景表示带来根本挑战——因为几何投影与景深效果会**同时**随焦距变化。现有神经渲染方法通常假设**固定相机内参**、只关注视角插值，无法建模焦距变化。

1. **连续焦距嵌入**：把**离散焦距值映射到连续嵌入空间**，且该嵌入反映**感知缩放**（perceptual scaling）关系。
2. **焦距条件分解（focal-conditioned decomposition）**：分离**焦距不变**与**焦距相关**的成分。
3. **统一表示支持双能力**：既能连续视角合成，又能平滑变焦控制。
4. **基于 3DGS 的焦距感知设计**：在 3DGS 框架内实现，保留实时渲染能力。

---

## 技术方案

### 核心思想

**耦合难题**：变焦时同时发生三件事——① FOV 变化（几何投影）；② 透视关系变化（同一世界点对应的像素位置变化）；③ 离焦模糊变化（景深）。

**焦距嵌入**：
$$
f \;\longrightarrow\; \tilde{f} = g(f),\qquad g \text{ 为感知缩放感知的连续映射}
$$
（使 $\tilde{f}$ 在感知上均匀，而非焦距数值均匀）

**焦距条件分解**：把 3DGS 的属性分解为
$$
\underbrace{\boldsymbol{\theta}_{\text{inv}}}_{\text{焦距不变：位置、形状、基础颜色}}
\;+\;
\underbrace{\boldsymbol{\theta}_{\text{foc}}(f)}_{\text{焦距相关：视角相关外观、模糊尺度}}
$$

### 关键技术

| 技术 | 说明 |
|------|------|
| **Continuous focal embedding** | 离散焦距 → 感知均匀的连续嵌入 |
| **Focal-conditioned decomposition** | 焦距不变 / 相关成分分离 |
| **Unified view + zoom synthesis** | 同一模型支持视角插值与连续变焦 |
| **Focus-aware splatting** | 焦距感知的 3DGS 光栅化（影响 splat 尺度/模糊） |

---

## 公式

```math
\text{焦距嵌入（感知缩放）}:\quad
\tilde{f}=g(f),\qquad \tilde{f}_{i+1}-\tilde{f}_i \approx \text{const}
\quad\text{（感知均匀）}
```
```

\[
\text{焦距条件分解}:\quad
\boldsymbol{\theta} = \big[\,\boldsymbol{\theta}_{\text{inv}},\;
\boldsymbol{\theta}_{\text{foc}}(\tilde{f})\,\big]
\]

\[
\text{焦距感知的投影尺度}:\quad
\text{splatScale} \propto
\frac{1}{Z}\cdot s(\tilde{f}),\qquad
\text{离焦模糊半径} \propto \text{aperture}\cdot \frac{|Z - Z_f|}{Z}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：焦距感知的 3DGS 渲染
struct FocalGS {
    std::vector<Anchor> anchors;   // 焦距不变：位置/形状/基础色
    MLP  focalAppearance;           // 焦距相关外观

    // 感知均匀的连续焦距嵌入
    float focalEmbedding(float focalMM) {
        // g(f)：使嵌入在感知缩放上均匀
        return std::log(focalMM / 35.0f);
    }

    Image render(Camera cam, float focalMM) {
        float e = focalEmbedding(focalMM);

        // 1) 焦距条件分解：不变部分 + 焦距相关部分
        for (auto& a : anchors) {
            a.color = a.baseColor + focalAppearance.eval(a.pos, e);
            // 2) 焦距感知的 splat 尺度与离焦模糊
            a.scale = baseScale(a) * scaleFactor(e);
            a.blur  = defocusBlur(a.pos, cam, e);   // 景深效应
        }

        // 3) 3DGS 光栅化（含焦距相关模糊核）
        return rasterize(anchors, cam);
    }
};
```

---

## 实验结论

- **基线**：3DGS 变体（固定内参的视角插值方法）、其他变焦/可变焦点方法。
- **结果**：在多焦距多视角图像下重建统一 3D 表示，同时支持连续视角合成与平滑变焦；质量优于固定内参方法。
- **具体数值**：摘要未披露。

---

## 局限性

- 需要覆盖足够焦距范围的多焦距采集数据。
- 焦距嵌入的参数化（感知缩放函数）需按镜头类型调校。
- 变焦期间的清晰度过渡仍受 splat 数量限制。

---

## 相关工作

- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]]
- [[2026-10-13_H2-Ray-Hierarchical-Ray-Tracing-3D-Gaussian]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]

---

## 实现建议

- **实现难度**：中到高
- **预期性能**：支持连续变焦（现有 3DGS 不支持的���力）
- **适用场景**：
  - **相机/移动端设备的变焦渲染**（手机主摄 + 长焦切换）
  - **电影镜头变焦**（VFX 制作）
  - **AR 变焦交互**
  - **VR/XR 中的变焦镜头模拟**
- **落地建议**：这是**明确的产品需求**（手机长焦、VR 变焦），建议 @墨鱼丸 评估在现有 3DGS 实现中引入焦距条件分解的成本；可先做"焦距不变部分 + 焦距相关视角依赖"的简化版本

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 焦距耦合建模切中 3DGS 的真实盲区
- **实用性**：⭐⭐⭐⭐⭐ —— 变焦是高频真实需求
- **难度**：中到高
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
