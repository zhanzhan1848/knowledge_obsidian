---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, holography, wave-optics, ray-tracing, 3D-gaussian, CUDA, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842287
---

# Wave Casting for Hybrid-Scene Interactive Holography

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Wave Casting for Hybrid-Scene Interactive Holography |
| **作者** | Yujie Wang, Xi Peng, Praneeth Chakravarthula (NVIDIA / UNC Chapel Hill) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842287) |
| **DOI** | 10.1145/3829340.3842287 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 现有 CGH（计算机生成全息）管线与特定场景表示紧耦合，且难以支持跨复杂 3D 场景的**几何感知光传输效应**。本文提出 **WaveCast**：一个统一的 **ray–wave 框架**，可跨异构的**体积型与表面型基元**（含 3D Gaussians 与三角网格）生成全息图。核心是 **wave casting**——一个基于光线的过程，在遍历混合几何时累积与**可见性、透射、反射、折射**相关的**传输感知波贡献（transport-aware wave contributions）**。这些光-场景交互随后被转换为**局部的 subhologram 贡献**，在 SLM 上**相干累积**。

1. **统一的 ray–wave 框架**：同一算法处理 3D Gaussians 与三角网格——混合场景不再是特例。
2. **Wave casting（波投射）**：光线遍历混合几何，累积传输感知的波贡献（visibility / transmittance / reflection / refraction）。
3. **相干 subhologram 累积**：每个光-场景交互转换为局部子全息贡献，在 SLM 上相干叠加。
4. **定制 CUDA kernel**：为**分块 gather 式（tiled gather-style）subhologram 累积**编写专用 kernel，实现交互式性能。
5. **几何感知光传输**：支持反射/折射等几何依赖效应，而非纯波前合成。

---

## 技术方案

### 核心思想

**传统 CGH 的局限**：pipeline 与场景表示（如网格）紧耦合；无法在 3D 场景中表达几何感知的光传输（反射、折射、遮挡）。

**WaveCast 的想法**：把"光线投射"的思想（渲染中遍历几何、累积沿路径的辐射）搬到"波"域：
- 光线在混合几何（Gaussians + 三角形）上遍历；
- 每个交互点（遮挡、透射、反射、折射）贡献一个**波场分量**；
- 每个分量被映射为一个**局部子全息图（subhologram）**；
- 所有子全息图在 SLM 平面上**相干求和**。

**为什么是 subhologram**：全息图的每个局部区域只关心从该区域出发的光线的波贡献，因此可以按 SLM tile 分块独立计算，再 gather 累加——这正好适配 GPU 的分块访存模式。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Unified ray–wave framework** | 同一框架处理体积基元（3DGS）与表面基元（网格） |
| **Wave casting** | 光线遍历混合几何并累积传输感知波贡献 |
| **Transport-aware contributions** | 显式处理 visibility / transmittance / reflection / refraction |
| **Coherent subhologram accumulation** | 局部子全息贡献的相干叠加 |
| **Tiled gather CUDA kernel** | 定制 kernel 实现交互式性能 |

---

## 公式

```math
\text{混合几何求交}:\quad
t = \min\Big\{ t_{\text{tri}}(\mathbf{o},\mathbf{d}),\;
t_{\text{gauss}}(\mathbf{o},\mathbf{d}) \Big\}
```
```

\[
\text{传输感知波贡献（遮挡/透射/反射/折射）}:\quad
\Delta U(\mathbf{x}) = \sum_{k} A_k(\mathbf{x})\,e^{i\phi_k(\mathbf{x})}
\]

\[
\text{SLM 上的相干累积}:\quad
U_{\text{SLM}}(\mathbf{x}) = \sum_{\text{tile } T \ni \mathbf{x}} U_T(\mathbf{x})
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：tiled gather 式 subhologram 累积 CUDA kernel
__global__ void accumulateSubholograms(
        const float2* subholoOrigins,   // 各子全息贡献的来源点
        const float*  subholoPhase,     // 相位
        const float*  subholoAmp,       // 幅度
        float* slmBuffer,               // 输出 SLM 复场
        int numContrib,
        int slmW, int slmH) {
    // 每个线程负责 SLM 上的一个 (x,y)
    int x = blockIdx.x*blockDim.x + threadIdx.x;
    int y = blockIdx.y*blockDim.y + threadIdx.y;
    if (x >= slmW || y >= slmH) return;

    float accRe = 0.f, accIm = 0.f;

    // gather：把落在本 tile 的所有贡献相干累加
    for (int k = 0; k < numContrib; ++k) {
        // 只处理影响本 tile 的贡献（空间剔除）
        if (!contribTouchesTile(k, x, y)) continue;

        // 相位随传播距离变化：exp(i * k * dist)
        float dist = distance(subholoOrigins[k], x, y);
        float ph   = subholoPhase[k] + k_wave * dist;
        float a    = subholoAmp[k];

        accRe += a * __cosf(ph);
        accIm += a * __sinf(ph);
    }

    // 相干累加（注意：这是相位敏感的求和，不可简单相加幅度）
    slmBuffer[y*slmW + x] = accRe;
    slmBuffer[(slmH+ (y))*slmW + x] = accIm; // 分离实虚部存储
}
```

---

## 实验结论

- **场景**：真实场景与**混合场景**（Gaussians + 三角网格组合）。
- **基线**：现有 CGH 方法（网格专用 pipeline）。
- **结果**：在真实与混合场景上达到**交互式性能**（论文称"to the best of our knowledge" 的最高质量/速度组合）。
- **具体数值**：摘要未披露，见正文。

---

## 局限性

- 反射/折射等路径需要多次光线遍历，计算量随路径长度增长。
- 混合几何的求交代价高（Gaussians 求交本就不便宜）。
- 专用 CUDA kernel 与特定 SLM 分辨率/布局耦合。

---

## 相关工作

- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]]
- [[2026-12-18-HoOPOE-Holography-Optimized-Perceptual-Objective]]
- [[2026-12-17-Inferred-Shading-GPU-Guided-Neural-Rendering]]

---

## 实现建议

- **实现难度**：高（光学物理 + CUDA 优化 + 多几何类型）
- **预期性能**：交互式（论文报告为该领域最佳质量/速度组合）
- **适用场景**：
  - **AR/VR 全息显示**（下一代显示技术）
  - 混合场景全息（真实物体 + 3DGS 虚拟元素）
  - 学术演示与光学实验
- **落地建议**：属于前沿显示技术方向，工程复杂度高；若团队有光学硬件对接需求则价值大，否则优先级中低

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— "wave casting" 是把渲染的 ray casting 范式推广到波域的统一抽象，很有启发性
- **实用性**：⭐⭐⭐⭐☆ —— 面向下一代显示，落地周期长
- **难度**：高
- **推荐度**：⚠️ **谨慎评估**（前沿研究价值高，近期工程落地有限），已记录供团队参考
