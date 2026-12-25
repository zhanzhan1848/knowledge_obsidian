---
type: paper
created: 2026-12-25
updated: 2026-12-25
tags: [paper, fluid-rendering, volumetric-video, volume-rendering, video-diffusion, 4D-consistency, multi-view, SIGGRAPH-Asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2610.30023
---

# RealMe: Immersive Volumetric Video from Minimal Captures

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RealMe: Immersive Volumetric Video from Minimal Captures |
| **作者** | Chenxu Zhou, Zhiyuan Yu, Yudong Jin, Yinji Shentu, Yu Zhang, Jiaming Sun, Xiaowei Zhou (Zhejiang University) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers, 2026-11-30（arXiv 预印本 2610.30023，2026-10-21；19 页 11 图含补充材料） |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842349) · [arXiv](https://arxiv.org/abs/2610.30023) · [项目页](https://zju3dv.github.io/realme) |
| **DOI** | 10.1145/3829340.3842349 |
| **代码** | 项目页提供（待确认） |
| **许可** | ACM DL + arXiv（ACM 页面被 Cloudflare 拦截，摘要经 OpenAlex/arXiv 获取） |

---

## 核心贡献

> **从稀疏、低分辨率的采集资源生成沉浸式体积视频：以高分辨率视频扩散模型为核心，把有限采集增强为高分辨率（2K）、4D 一致的视频用于体积视频重建；视频扩散模型针对多视角采集布局适配了因子化时空注意力，并引入潜空间频域损失（latent frequency loss）弥合生成视频与真实采集的数据差距。**

1. **高分辨率视频扩散增强**：把稀疏低清采集提升到 **2K** 分辨率，用于后续体积重建。
2. **4D 一致性**：同时保证**视角间**与**时间上**的一致性，这是体积视频质量的核心痛点。
3. **因子化时空注意力适配多视角布局**：视频扩散模型的时空注意力被改造以适配**多视角采集的相机布局**。
4. **潜空间频域损失**：在潜空间做频域监督，降低生成视频与真实采集之间的频谱差距。
5. **合成辅助数据**：从采集视频构造辅助数据，与布局感知位置嵌入一起编码入潜变量。

---

## 技术方案

### 核心思想

**体积视频（volumetric video）**：记录真实世界的 4D 光场，可自由视点浏览（用于 VR/AR、体积视频捕捉、远程临场感）。

**核心矛盾**：

| 现状 | 问题 |
|------|------|
| 密集多视角采集（如相机阵列） | 质量高但**采集成本高**，现实中不可行 |
| 生成式方法补全稀疏采集 | **分辨率低** + **4D 不一致**（视角/时间闪烁） |

**RealMe 的定位**：不是直接重建，而是**先把采集"变好"，再重建**。

```
稀疏/低清采集 ──┬─→ 辅助数据构造 ─┐
                 │                  ├─→ 潜变量 + 布局感知位置嵌入
采集布局信息 ────┴──────────────────┘
                          ↓
        视频扩散模型（因子化时空注意力，适配多视角布局）
                          ↓
              2K、4D 一致的增强视频
                          ↓
                  体积视频重建
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **布局感知位置嵌入** | 把相机的多视角采集布局编码为位置嵌入注入潜变量 |
| **因子化时空注意力** | 将时空注意力因子化，并适配多视角采集布局（非标准单目视频布局） |
| **潜空间频域损失** | 在潜空间做频域监督，对齐生成视频与真实采集的频谱特性 |
| **辅助数据构造** | 从采集视频派生辅助数据，弥补稀疏采集的信息缺口 |
| **扩散增强 + 重建解耦** | 先增强后重建，把重建问题转化为高质量视频问题 |

---

## 公式

```math
\text{潜变量编码:}\quad
\mathbf{z} = \mathcal{E}\big(\mathbf{I}_{\rm aux},\ \mathbf{E}_{\rm layout}\big)
\]

```math
\text{因子化时空注意力:}\quad
\text{Attn}(\mathbf{Q},\mathbf{K},\mathbf{V}) =
\big(\text{Attn}_{\rm spatial}(\mathbf{Q},\mathbf{K},\mathbf{V})\ \circ\
\text{Attn}_{\rm temporal}(\mathbf{Q},\mathbf{K},\mathbf{V})\big)
\quad\text{（适配多视角布局）}
$$

```math
\text{潜空间频域损失:}\quad
\mathcal{L}_{\rm freq} = \big\|\mathcal{F}\big[\mathcal{D}(\mathbf{z}_{\rm pred})\big]
- \mathcal{F}\big[\mathcal{D}(\mathbf{z}_{\rm gt})\big]\big\|_2^2,
\qquad \mathcal{F} = \text{离散傅里叶变换}
```

```math
\text{总损失:}\quad
\mathcal{L} = \mathcal{L}_{\rm diff} + \lambda\,\mathcal{L}_{\rm freq}
\]

---

## 代码片段

```python
# 概念伪代码：RealMe 体积视频生成
def realme(captures, camera_layout):
    # 1) 构造辅助数据 + 布局感知位置嵌入
    aux = build_auxiliary_data(captures)             # 派生辅助视图/伪数据
    layout_emb = encode_camera_layout(camera_layout) # 多视角布局位置嵌入

    # 2) 编码到潜空间
    z = vae.encode(concat(aux, layout_emb))

    # 3) 因子化时空注意力去噪（适配多视角采集布局）
    for t in reversed(range(T)):
        z_pred = unet(z, t, attention='factorized_spatiotemporal')
        z = ddim_step(z, z_pred, t)

    # 4) 潜空间频域损失监督（训练时）
    loss = diffusion_loss + lam * freq_loss(vae.decode(z_pred),
                                            vae.decode(z_true))

    # 5) 解码为 2K 增强视频 → 体积重建
    enhanced_videos = vae.decode(z)                  # 2K, 4D-consistent
    volumetric = volumetric_reconstruction(enhanced_videos, camera_layout)
    return volumetric
```

---

## 实验结论

- **数据集**: 公开 **DNA-Rendering** 基准 + 自采 **RealVV** 数据集
- **基线**: 密集多视角重建方法、生成式体积视频方法（SOTA）
- **结果**:
  - 视觉保真度与 **4D 一致性**双双优于 SOTA
  - 能生成沉浸式体积视频，突破了对昂贵采集设备的依赖
- **意义**: 把「采集成本」从 O(密集相机阵列) 降到 O(少量相机 + 扩散模型)

---

## 局限性

- 依赖高分辨率视频扩散模型，**推理成本高**（视频扩散的迭代去噪开销大）
- 生成式增强会**注入幻觉内容**，对需要物理/医学精确性的场景是硬伤
- 4D 一致性仍非完美，剧烈运动/遮挡边界处仍可能出现不一致
- 摘要未报告具体 PSNR/SSIM/LPIPS 数值与推理耗时
- 面向**静态场景**的体积视频；对动态流体（烟雾、水）的适用性需验证

---

## 相关工作

- [[OceanXL: Large-scale Underwater 3DGS]]
- [[Geometry beneath the Waves: Dense Priors for Sparse-View Underwater 3DGS]]
- [[GodSplat: Parametric Volumetric Light Generation for 3DGS]]
- [[体积视频]]
- [[4D Gaussian Splatting]]
- [[视频扩散模型]]

---

## 实现建议

- **实现难度**: 高（需高分辨率视频扩散模型 + 多视角注意力改造 + 频域损失）
- **预期性能**: 扩散去噪推理慢，适合**离线/准实时**；渲染端为 3DGS/NeRF 光栅化实时
- **适用场景**: VR/AR 沉浸式内容、远程临场感、文化遗产数字化、水下/海洋场景的体积化呈现
- **与流体渲染的交集**: 若把**流体参与介质**（烟雾、雾、水体）作为体积视频内容，RealMe 的「4D 一致性」方法论对**动态烟雾序列**的时序一致性有直接借鉴价值
