---
type: paper
created: 2026-12-23
updated: 2026-12-23
tags: [paper, 渲染, 3DGS, 实时渲染, 重打光, 光照估计, VPL, 虚拟点光源, PBR, 2026-12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.34372
---

# 3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes |
| **作者** | Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao（东南大学）; Cunjian Chen, Tien-Tsin Wong（Monash University）|
| **发表** | arXiv cs.CV, 2026-12-21 |
| **链接** | [原文](https://arxiv.org/abs/2612.34372) · [HTML](https://arxiv.org/html/2612.34372v1) |
| **DOI** | — |
| **代码** | [github.com/YouJ-SEU/3DIS](https://github.com/YouJ-SEU/3DIS) |
| **关键词** | 3D Gaussian Splatting, relighting, virtual point lights, HDR probes, PBR shading, object insertion |

---

## 核心贡献

> 3DGS 的外观表示是"烘焙式"的，无法直接支持物体级交互——本文从多探针 HDR 观测中重建**共享空间光照场**（VPL 集合），实现 3DGS 场景中网格物体的光照一致插入与**实时**重打光。

1. **多探针 HDR 光照观测**：在 3DGS 场景内放置参考探针 + 辅助探针，各自渲染六面 equirectangular RGB-D 全景，经 PanoLight 估计 HDR 辐照度。
2. **语义引导的空间光照重建**：用 DEVA 跨视图传播识别**窗口（直接光源）**与**灯具（局部源）**，配合三种互补采样策略初始化 VPL，并分阶段优化能量与颜色。
3. **实时混合渲染**：VPL 光照场 + 深度 cubemap 阴影可见性 + 材质感知 BRDF，物体移动时**无需重复 HDR 估计或 VPL 优化**。

---

## 技术方案

### 核心思想

3DGS 场景中插入网格物体的难点：
- 3DGS 外观是为**已观测视角**优化的，不显式描述场景光照
- 单张环境贴图无法捕捉空间光照变化
- 独立估计的 HDR map 之间亮度/颜色不一致

**解法**：把多个 HDR 探针的观测压缩成一个**共享的 VPL 集合**，作为统一的"空间光照场"。

### 关键技术

| 技术 | 说明 |
|------|------|
| **多探针观测** | 每探针渲染 6 个透视视角 → 拼成 equirectangular RGB-D 全景 $\mathcal{O}_k=(I_k,D_k,M_k)$ |
| **PanoLight HDR 估计** | $H_k = \mathcal{R}_{\mathrm{HDR}}(I_k, M_k)$，深度全景仅用于几何关联 |
| **语义源定位** | DEVA 跨视图传播掩码；深度 + 相机位姿抬升到世界坐标；窗口→平面区域，灯具→局部源区域 |
| **统一 VPL 初始化** | ① 空间覆盖采样 ② HDR 重要性采样（按亮度+立体角优先）③ 语义采样（源区域内补充）|
| **分阶段优化** | 先拟合非负能量 → 在固定亮度下精修色度（鼓励局部颜色一致性）→ 能量再优化 → 有界调整灯具簇 |
| **代表性光源阴影** | 理论需为每个 VPL 建 shadow map；实际选一个代表性光源，渲染六面深度 cubemap，PCF 3×3 加权过滤 |
| **混合合成** | 着色后的网格物体 + 其阴影，合成进 Gaussian 场景 |

---

## 公式

### 多探针观测

```math
\mathcal{O}_k = (I_k, D_k, M_k), \qquad
H_k = \mathcal{R}_{\mathrm{HDR}}(I_k, M_k)
```

```math
\mathbf{p}_k(\boldsymbol{\omega}) = \mathbf{q}_k + D_k(\boldsymbol{\omega})\,\boldsymbol{\omega}
```

### VPL 表示

```math
\mathcal{V} = \{(\mathbf{p}_i, \mathbf{e}_i, s_i)\}_{i=1}^{N}
```

其中 $\mathbf{p}_i$ 为位置，$\mathbf{e}_i \in \mathbb{R}_+^3$ 为线性 RGB 强度，$s_i$ 为语义源关联。

### 观测辐照度与 VPL 近似

```math
E_k(\mathbf{n}) = \sum_{\boldsymbol{\omega}} H_k(\boldsymbol{\omega})[\mathbf{n}^{\top}\boldsymbol{\omega}]_+\,\Delta\Omega(\boldsymbol{\omega})
```

```math
\widehat{E}_k(\mathbf{n}) = \sum_{i=1}^{N}\frac{\mathbf{e}_i[\mathbf{n}^{\top}\boldsymbol{\omega}_{ki}]_+}{\|\mathbf{p}_i - \mathbf{q}_k\|_2^2 + r_i^2}
```

### 实时混合渲染（VPL + BRDF）

```math
L_o(\mathbf{x}, \boldsymbol{\omega}_o) = \sum_{i=1}^{N}
V_i(\mathbf{x})\, f_r(\mathbf{x}, \boldsymbol{\omega}_i, \boldsymbol{\omega}_o)\,
\frac{\mathbf{e}_i[\mathbf{n}^{\top}\boldsymbol{\omega}_i]_+}{d_i^2 + r_i^2}
```

```math
d_i = \|\mathbf{p}_i - \mathbf{x}\|_2, \qquad
\boldsymbol{\omega}_i = (\mathbf{p}_i - \mathbf{x})/d_i
```

> $f_r$ 为 BRDF，使用网格的 base color / roughness / metallic 属性；$V_i(\mathbf{x})$ 为可见性函数；$r_i$ 正则化近场贡献。

---

## 代码片段

```cpp
// 运行时：对插入网格求 VPL 贡献（材质感知 PBR）
vec3 shade_with_vpl(const MeshHit& x, vec3 n, vec3 omega_o,
                    const Material& mat, const std::vector<VPL>& V) {
    vec3 Lo = vec3(0.0);
    for (const VPL& light : V) {
        vec3  d     = light.pos - x.pos;
        float dist2 = dot(d, d);
        vec3  wi    = d * inversesqrt(dist2);
        float ndl   = max(dot(n, wi), 0.0f);
        if (ndl <= 0.0f) continue;

        // 阴影：仅代表性光源渲染深度 cubemap + 3x3 PCF
        float V_i = 1.0f;
        if (light.isRepresentative) {
            vec3  lc   = light.pos - x.pos;
            float bias = 0.005f * dist2;
            float ref  = sample_depth_cubemap(light.cubemap, lc);
            V_i = pcF3x3(lc, ref, bias);
        }

        vec3 fr = eval_brdf(mat, n, wi, omega_o);   // 漫反射 + 镜面
        Lo += V_i * fr * light.energy_rgb * ndl / (dist2 + light.r2);
    }
    return Lo;
}
```

```python
# 离线：分阶段 VPL 优化（论文表述的流程）
# 1) 初始化：空间覆盖 + HDR 重要性 + 语义采样 三者合并
vpls = init_spatial(vpls, scene_geometry)
vpls = init_hdr_importance(vpls, panoramas)     # 按 luminance × solid angle 优先
vpls = init_semantic(vpls, window_masks, lamp_masks)

# 2) 非负能量拟合（参考探针锚定尺度与方向性，辅助探针约束空间变化）
energies = fit_nonnegative_energy(vpls, irradiance_measurements)

# 3) 固定亮度下精修色度，鼓励局部颜色一致性
colors = refine_chromaticity(vpls, energies, spatial_consistency_weight)

# 4) 能量再优化 + 灯具簇有界调整
energies = refine_energy(vpls, colors)
vpls = adjust_lamp_clusters(vpls, bounded=True)
```

---

## 实验结论

- **数据集**：ComGS 基准 + 自建 Blender 渲染网格插入基准（5 个自定义场景 + 16 个 ComGS 场景-物体组合）
- **基线**：Original Insert、DiffusionLight、LiMo-Video、GaSLight、GS-IR、ComGS

### ComGS 基准质量

| 方法 | 全图 PSNR↑ | SSIM↑ | LPIPS↓ | ROI PSNR↑ | ROI SSIM↑ | ROI LPIPS↓ |
|------|----------|--------|---------|----------|-----------|-----------|
| Original Insert | 22.42 | 0.8612 | 0.1565 | 11.32 | 0.6156 | 0.2926 |
| DiffusionLight | 22.05 | 0.8607 | 0.1559 | 11.35 | 0.6340 | 0.2630 |
| LiMo-Video | 22.27 | 0.8621 | 0.1550 | 10.85 | 0.6411 | 0.2603 |
| GaSLight | 21.46 | 0.8588 | 0.1571 | 8.64 | 0.5860 | 0.2912 |
| GS-IR | 23.05 | 0.8617 | 0.1557 | 13.10 | 0.6502 | 0.2497 |
| ComGS | 24.62 | 0.8653 | 0.1520 | 16.22 | 0.7326 | 0.1972 |
| **Ours (3DIS)** | **25.34** | **0.8670** | **0.1498** | **16.35** | **0.7333** | **0.1966** |

### 自定义基准质量

| 方法 | 全图 PSNR↑ | SSIM↑ | LPIPS↓ | ROI PSNR↑ | ROI SSIM↑ | ROI LPIPS↓ |
|------|----------|--------|---------|----------|-----------|-----------|
| Original Insert | 26.40 | 0.8881 | 0.1914 | 13.92 | 0.5841 | 0.2552 |
| LiMo | 26.89 | **0.8891** | 0.1907 | 15.46 | 0.6175 | 0.2236 |
| GaSLight | 26.76 | 0.8882 | 0.1914 | 15.17 | 0.6026 | 0.2344 |
| GS-IR | 26.04 | 0.8873 | 0.1920 | 13.17 | 0.5458 | 0.2729 |
| ComGS | 26.65 | 0.8879 | 0.1914 | 14.69 | 0.5723 | 0.2447 |
| **Ours (3DIS)** | **27.09** | 0.8886 | **0.1912** | **17.06** | **0.6397** | **0.1933** |

### 效率与总体质量

| 方法 | PSNR↑ | SSIM↑ | LPIPS↓ | 静态 FPS | 移动 FPS |
|------|-------|--------|---------|---------|---------|
| Original Insert | 24.41 | 0.8746 | 0.1740 | 67.98 | ✗ |
| DiffusionLight | 24.42 | 0.8744 | 0.1737 | 52.78 | ✗ |
| LiMo | 24.58 | 0.8756 | 0.1729 | 52.70 | ✗ |
| GaSLight | 24.11 | 0.8735 | 0.1742 | 46.75 | 18.39 |
| GS-IR | 24.55 | 0.8745 | 0.1738 | 37.18 | 37.07 |
| ComGS | 25.64 | 0.8766 | 0.1717 | 51.31 | ✗ |
| **Ours (3DIS)** | **26.21** | **0.8778** | **0.1705** | 40.33 | **40.28** |

> **关键**：移动时 40.28 FPS ≈ 静态 40.33 FPS → 运动更新开销极小；是所有支持光照+阴影更新的管线中移动 FPS 最高。

### 消融（全图指标，5 自定义场景 + 16 ComGS 组合平均）

- 去掉**语义引导**：PSNR 26.21 → 25.22 dB
- 去掉**混合采样**：PSNR 26.21 → 25.25 dB
- 去掉**能量拟合**：LPIPS 显著上升
- 完整方法在三项指标上均最优

---

## 局限性

1. **阴影近似**：仅对代表性光源做深度 cubemap，非代表性 VPL 的可见性被忽略 → 阴影细节不完全准确。
2. **依赖 PanoLight** 等外部 HDR 估计器（离线阶段）。
3. **依赖 3DGS 场景已有几何**：无法脱离 3DGS 重建的 3DGS 场景使用。
4. **细反射与阴影细节仍不完美**（论文自述）。
5. 单个代表性光源选择启发式可能对多光源场景不够。

---

## 相关工作

- [[2026-06-25-Lighting-Consistent-Object-Transfer-Radiance-Fields]]
- [[2026-09-03_LightBridge_Feed-Forward-Generative-Relighting-3DGS]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-12-20-Mesh-PBR-to-Relightable-Triplane-3DGS]]
- [[2026-08-07_AI-Generated-Scene-Assets]] — 参见同目录
- [[2026-12-21-AutoLight-Differentiable-Scene-Lighting-Recovery]]
- [[2026-06-25_Controllable-Texture-Tiling-Diffusion]]

---

## 实现建议

- **实现难度**：中
  - 离线阶段（探针渲染 → HDR 估计 → 语义分割 → VPL 优化）：**中高**，依赖 PanoLight / DEVA / 3DGS 渲染管线
  - 在线阶段（VPL 着色 + cubemap 阴影 + 混合合成）：**低到中**，纯前向渲染
- **预期性能**：40 FPS 级别（移动时几乎无降级），质量全面超越 GS-IR / ComGS / GaSLight
- **适用场景**：
  - 3DGS 场景中的**虚拟物体插入**（虚拟制片、游戏、AR）
  - 虚拟制片实时预览 / 灯光调整
  - 已有 3DGS 资产的编辑器工具
- **落地建议**：
  1. 先实现**在线阶段**：用少量手工放置的点光源 + cubemap 阴影验证渲染管线与混合合成
  2. 再补离线 HDR 探针采集（可直接复用 3DGS 渲染器渲染六面全景）
  3. 语义引导（DEVA）是效果最大的消融项之一，但也是工程最重的一环——可先用固定手工标注窗口/灯具验证收益
  4. 若已有 3DGS 场景的 HDR 探针，可直接跳过 PanoLight
- **推荐度**：✅ 推荐实现（代码已开源；工程落地路径清晰）
