---
type: paper
created: 2026-12-25
updated: 2026-12-25
tags: [paper, volume-rendering, holographic-display, ray-tracing, volumetrics, CUDA-kernel, visibility, SIGGRAPH-Asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3829340.3842287
---

# Wave Casting for Hybrid-Scene Interactive Holography

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Wave Casting for Hybrid-Scene Interactive Holography |
| **作者** | Yujie Wang, Xi Peng, Praneeth Chakravarthula (受托作者) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers, 2026-11-30 |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842287) |
| **DOI** | 10.1145/3829340.3842287 |
| **代码** | 摘要未提供（待补充） |
| **许可** | ACM DL（Cloudflare 拦截，摘要经 OpenAlex 获取） |

---

## 核心贡献

> **提出 WaveCast：一个统一的 ray–wave 框架用于全息图生成，可在体积与表面基元（3D 高斯、三角网格）构成的混合场景上做「wave casting」——基于光线的过程遍历混合几何，同时累积与可见性、透过率、反射、折射相关的传输感知波贡献；再把这些光-场景交互转换为局部子全息图贡献，相干累积到 SLM 上；配套自研 CUDA kernel 实现 tiled gather 式子全息图累积，达到交互性能。**

1. **统一 ray–wave 框架**：同时支持**体积基元与表面基元**（3D Gaussians + triangle meshes）的混合场景。
2. **Wave casting**：光线遍历混合几何，累积**传输感知（transport-aware）**的波贡献——含可见性、透过率、反射、折射。
3. **子全息图相干累积**：光-场景交互转换为**局部化子全息图贡献**，相干累积到 SLM。
4. **定制 CUDA kernel**：tiled gather 式子全息图累积，实现交互式性能。
5. **首个支持混合实-虚场景 + 路径相关光学效应的全息渲染管线**（作者称）。

---

## 技术方案

### 核心思想

**计算全息（CGH）**：在 SLM 上合成复杂波前，经自由空间传播重建目标 3D 场景。

**传统 CGH 的局限**：
- 与特定场景表示**紧耦合**（绑定到 mesh 或绑定到点云）；
- 对**几何感知的光传输效应**（尤其是**路径相关**的光学现象，如折射、反射路径）支持不足。

**WaveCast 的关键抽象**：

$$
\underbrace{\text{ray traversal}}_{\text{几何}} \quad + \quad \underbrace{\text{wave accumulation}}_{\text{波动}} \quad \Longrightarrow \quad \underbrace{\text{transport-aware contributions}}_{\text{物理}}
$$

即：沿光线遍历**异构**场景基元，每一步按该基元的**光学属性**（高斯的各向异性 SH 分布 / 网格的反射与折射 BSDF）累积**波贡献**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **混合基元遍历** | 同一光线同时与 3D 高斯（体积/表面）和三角网格（表面）交互 |
| **传输感知累积** | 每步累积包含可见性、透过率、反射、折射的波贡献 |
| **子全息图贡献** | 将光-场景交互转换为局部子全息图，而非全局累加 |
| **相干累积到 SLM** | 各子贡献在 SLM 上相干叠加，形成最终波前 |
| **tiled gather CUDA kernel** | 定制 kernel 加速子全息图累积，达到交互性能 |
| **ray–wave 统一** | 同一框架支持 volumetric 与 surface-based 场景表示 |

---

## 公式

```math
\text{波前合成（SLM 上的全息图）:}\quad
H(\mathbf{u}) = \sum_{j} H_j(\mathbf{u}),\qquad
H_j(\mathbf{u}) = \mathcal{P}\Big[\,W_j(\mathbf{x}_j)\,\mathcal{K}(\mathbf{u},\mathbf{x}_j)\,\Big]
```

```math
\text{光线遍历的传输感知累积:}\quad
W = \sum_{i\in\text{path}}
\underbrace{V(\mathbf{x})\,\bar{T}(\mathbf{x})}_{\text{可见性与透过率}}
\cdot
\underbrace{\big[f_r(\mathbf{x},\omega_i)+f_t(\mathbf{x},\omega_i)\big]}_{\text{反射 + 折射响应}}
\cdot
\underbrace{\mathrm{SH}(\omega_i)}_{\text{3D 高斯球谐响应}}
```

```math
\text{透过率（沿路径累乘）:}\quad
\bar{T}(\mathbf{x}) = \prod_{j<i} T_j
\]

```math
\text{全息图到三维的传播核:}\quad
\mathcal{K}(\mathbf{u},\mathbf{x}) = e^{i\,k\,|\mathbf{u}-\mathbf{x}|}\,
\frac{e^{i k \frac{|\mathbf{u}-\mathbf{x}|^2}{2z}}}{i\lambda z}
```

---

## 代码片段

```cpp
// 概念伪代码：tiled gather 式子全息图累积 CUDA kernel
__global__ void accumulateSubholograms(
    const Contribution* contribs,   // 子全息图贡献 [numContribs]
    complex<float>*   holo,        // 输出 SLM 全息图 [width x height]
    int width, int height, int numContribs)
{
    int u = blockIdx.x * blockDim.x + threadIdx.x;
    int v = blockIdx.y * blockDim.y + threadIdx.y;
    if (u >= width || v >= height) return;

    complex<float> acc(0.f, 0.f);
    // tiled gather：只遍历落在本 tile 内的贡献
    for (int c = blockIdx.z; c < numContribs; ++c) {
        const Contribution& k = contribs[c];
        if (!in_tile(k, u, v)) continue;
        acc += k.value * propagation_kernel(u, v, k.position);
    }
    holo[v * width + u] = acc;     // 相干累积
}
```

```python
# 概念伪代码：wave casting 主流程
def wavecast(scene_3dgs, scene_mesh, slm_params):
    contributions = []
    for ray in slm_rays(slm_params):
        pos, T = ray.origin, 1.0
        for hit in traverse_hybrid(scene_3dgs, scene_mesh, ray):
            # 传输感知：可见性 × 透过率 × (反射+折射) × SH
            vis = visibility(hit.position, ray)
            wave = vis * T * (reflectance(hit) + transmittance(hit)) \
                   * sh_response(hit, ray.direction)
            contributions.append(to_subhologram(wave, hit.position, slm_params))
            T *= hit.transmittance
    return coherent_accumulate(contributions, slm_params)
```

---

## 实验结论

- **场景**: 真实场景与**混合场景**（真实 + 虚拟基元组合）
- **基线**: 既有 CGH 管线（与场景表示紧耦合的实现）
- **结果**:
  - 作者称**首个**支持混合实-虚场景与**路径相关光学效应**的全息渲染管线
  - 定制 CUDA kernel 使子全息图累积达到**交互式性能**
- **意义**: 为「几何感知 + 体积/表面统一的波动光学渲染」建立了框架

---

## 局限性

- 依赖**光场/全息显示硬件**（SLM），通用性受限
- 单色全息（未涉及波长/色散/偏振），彩色与全息视频是后续工作
- 未处理多次散射与全局光照，光学保真度未与真实全息测量做定量对照（摘要未提）
- CUDA kernel 为特定平台定制
- 摘要未报告具体重建误差指标与硬件配置

---

## 相关工作

- [[GodSplat: Parametric Volumetric Light Generation for 3DGS]]
- [[RealMe: Immersive Volumetric Video from Minimal Captures]]
- [[体积渲染：Ray Marching]]
- [[计算全息（CGH）]]
- [[波动光学（Wave Optics）]]

---

## 实现建议

- **实现难度**: 高（波动光学 + 混合基元遍历 + CUDA kernel + SLM 硬件）
- **预期性能**: 交互级（kernel 优化后），受限于 SLM 刷新率与场景规模
- **适用场景**: 全息显示设备的内容生成；VR/AR 近眼光学；**光学散射介质的物理精确渲染**（如真实体积介质的光传输）
- **与流体渲染的交集**: 「传输感知的光线遍历 + 波贡献累积」与**参与介质中的单次散射积分**在数学形式上一致——该 ray–wave 抽象可直接迁移到**烟雾/雾中光束**的物理精确渲染
