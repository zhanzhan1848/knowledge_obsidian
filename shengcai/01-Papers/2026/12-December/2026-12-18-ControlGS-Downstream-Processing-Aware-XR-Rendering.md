---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, XR, display-pipeline, optimization, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842281
---

# ControlGS: Conditioning Neural Gaussians for Downstream-Processing–Aware XR Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ControlGS: Conditioning Neural Gaussians for Downstream-Processing–Aware XR Rendering |
| **作者** | Weikai Lin, Junjie Zhao, Carl Marshall, Sushant Kondguli, Yuhao Zhu (NVIDIA) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842281) |
| **DOI** | 10.1145/3829340.3842281 |
| **代码** | 论文未声明公开仓库（NVIDIA 内部） |

---

## 核心贡献

> XR 用户**并不直接感知渲染引擎的输出**——渲染图像还要经过**后处理管线**和**物理显示光学路径**才到达眼睛。关键在于：后处理的确切行为在运行时**变化很大**（受相机位姿、显示功耗预算等影响）。传统 3DGS 方法要么隐式假设后处理管线保真，要么无法适应后处理的变化。**ControlGS** 把渲染输出到人眼之间的**整个下游处理**建模并纳入优化目标，并**以运行时后处理参数为条件动态生成 Gaussian 基元**。

1. **端到端优化视觉质量**：把从渲染输出到人眼的完整下游处理纳入优化目标，而非只优化渲染图像本身。
2. **下游处理建模与集成**：显式建模 + 集成后处理管线（含显示光学）。
3. **运行时条件化生成**：根据运行时下游处理参数**动态生成 Gaussian 基元**，实现自适应。
4. **跨后端通用**：在不同神经 Gaussian 骨干与数据集上均一致提升端到端 post-optics XR 质量，开销极小。

---

## 技术方案

### 核心思想

**传统假设的失效**：3DGS 的训练目标通常是"渲染图 vs GT 图"。但真实的 XR 链路是：

$$
\text{3DGS 渲染} \;\to\; \text{时域重投影/降噪} \;\to\; \text{Tonemap} \;\to\; \text{显示光学（畸变/色散）} \;\to\; \text{人眼}
$$

这条链路会**降质**（降噪会糊、Tonemap 会削高光、光学会畸变）。若训练时只看渲染图，得到的资产在**端到端**体验上并不最优。

**ControlGS 的做法**：
1. 把上述链路**整体**建成可微模型并纳入优化目标；
2. 训练时**以下游处理参数为条件**（条件化 Gaussian 生成），使同一场景能适配不同的显示条件（不同亮度预算、不同注视点、不同 Tonemap 曲线）；
3. 运行时按实际参数切换。

### 关键技术

| 技术 | 说明 |
|------|------|
| **End-to-end downstream modeling** | 渲染→后处理→光学→人眼 全链路建模 |
| **Conditioned Gaussian generation** | 以下游处理参数为条件动态生成 Gaussian 基元 |
| **Runtime adaptation** | 运行时按实际显示条件适配（功耗预算、位姿等） |
| **Post-optics quality metric** | 以"光学后"的视觉质量为目标 |
| **Backend-agnostic** | 跨不同神经 Gaussian 骨干通用 |

---

## 公式

```math
\text{端到端目标}:\quad
\min_\theta \;
\mathcal{L}\Big(
  \mathcal{F}_{\text{post}}\big(
    \mathcal{R}_\theta(\mathbf{c}, \mathbf{s}),\;
    \mathbf{s}_{\text{gt}}
  \big)
\Big),
\qquad \mathcal{F}_{\text{post}} = \mathcal{F}_{\text{optics}} \circ \mathcal{F}_{\text{tm}} \circ \mathcal{F}_{\text{denoise}}
$$

\[
\text{条件化 Gaussian 生成}:\quad
\mathcal{G} = \mathcal{G}_\theta\big(\mathbf{p},\,\mathbf{d},\,\mathbf{s}_{\text{post}}\big),
\qquad \mathbf{s}_{\text{post}} = \text{下游处理参数}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：ControlGS 端到端下游感知优化
struct ControlGS {
    NeuralGaussianBackbone backbone;

    // 可微的下游处理链（训练时启用）
    struct Downstream {
        TemporalReproject reproject;
        NeuralDenoise     denoise;
        ToneMapper        tonemap;
        DisplayOptics     optics;   // 畸变、色散、亮度衰减
    } downstream;

    void forward(const Camera& cam,
                 const PostParams& postParams,   // 运行时后处理参数
                 Image& out) {
        // 1) 以下游参数为条件生成 Gaussian 基元
        auto gaussians = backbone.generate(cam, postParams);

        // 2) 渲染
        Image raw = rasterize(gaussians, cam);

        // 3) 完整下游处理链（训练时）
        out = downstream.optics(
                 downstream.tonemap(
                   downstream.denoise(
                     downstream.reproject(raw, cam))));

        // 4) 损失直接作用于"光学后"的图像
    }

    float loss(const Image& out, const Image& gtPostOptics) {
        return perceptualL1(out, gtPostOptics);
    }
};
```

---

## 实验结论

- **基线**：传统 3DGS（仅优化渲染图）、其他神经 Gaussian 方法（不同骨干）。
- **结果**：在**不同神经 Gaussian 骨干与数据集**上，一致提升端到端 post-optics XR 质量；**开销极小**。
- **具体数值**：摘要未披露，见正文。

---

## 局限性

- 需要端到端可微的后处理与光学模型（部分模块需近似）。
- 下游处理参数的条件化增加了模型复杂度与训练成本。
- 对显示器的实际光学特性依赖准确建模。

---

## 相关工作

- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-08-03-NVIDIA-DLSS-5-Three-AI-Models-SIGGRAPH2026]]
- [[2026-07-21-nvidia-siggraph-2026-neural-rendering-dlss5]]
- [[2026-12-18-LieOptics-Ray-Free-Optical-Modeling]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：端到端 XR 视觉质量提升，开销小
- **适用场景**：
  - **XR / VR 头显渲染**（显示光学、功耗预算约束）
  - 移动端渲染（动态分辨率、动态 Tonemap）
  - 任何"渲染输出被下游处理二次加工"的场景
- **落地建议**：对团队 XR 相关工作有直接价值；建议 @墨鱼丸 评估把现有渲染管线接入"下游感知"的训练目标

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 把显示光学纳入训练目标，视角正确
- **实用性**：⭐⭐⭐⭐⭐ —— 直击 XR 端到端体验
- **难度**：中
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
