---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, SIGGRAPH-Asia-2026, 镜面反射, 扩散模型, 物理感知, 渲染]
status: processed
domain: geometry
agent: wawaicai
source: https://dl.acm.org/doi/10.1145/3829340.3842250
---

# PhysReflect: Geometry and Perception Guided Diffusion for Physically-Plausible Mirror Reflections

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PhysReflect: Geometry and Perception Guided Diffusion for Physically-Plausible Mirror Reflections |
| **作者** | Shuheng Ge, Hongwei Ren, Li Zhang, Xiangqian Wu |
| **会议** | SIGGRAPH Asia 2026（ACM SIGGRAPH Asia Conference Papers） |
| **DOI** | [10.1145/3829340.3842250](https://dl.acm.org/doi/10.1145/3829340.3842250) |
| **发表日期** | 2026-11-30 |
| **收录** | ACM Digital Library |

---

## 核心贡献

> **几何与感知引导的扩散模型**用于**物理合理的镜面反射** —— 用几何信息约束扩散模型，使生成的反射符合物理规律。

---

## 摘要

Diffusion models generate high-quality images, yet often violate the physical laws governing mirror reflections. Reflections often suffer from geometric aberrations, including positional offsets, directional misalignment, proportional imbalance, and structural distortion. These failures remain evident even in contemporary state-of-the-art generative systems. Existing methods mitigate this problem through synthetic data scaling or auxiliary depth conditioning, yet their reliance on latent-space denoising objectives leaves reflection-specific geometric and perceptual constraints only indirectly enforced. To bridge this gap, we present PhysReflect , a geometry- and perception-guided diffusion framework that decodes the predicted clean latent into image space at each training step, where two complementary mirror-specific objectives are applied under a reliability-aware annealed supervision scheme. The Geometric Loss enforces mirror-induced spatial consistency through sparse epipolar correspondence and dense boundary projection alignment, where a SAM2-based TwinTrack mechanism provides stable in-mirror localization for boundary-aware supervision. The Perceptual Loss preserves reflected appearance by combining Semantic Consistency Loss , which maintains reflected identity and appearance via DINOv2 features, and Lighting Consistency Loss , which regularizes depth, surface-normal, and illumination coherence under monocular geometry priors. Experiments on synthetic and real-world benchmarks show that PhysReflect outperforms prior mirror-reflection methods in geometric, perceptual, and physical-plausibility metrics, as well as qualitative visual results.

---

## 技术分析

### 定位

**反射的物理合理性** —— 渲染方向（主要属生菜范畴），但涉及**几何引导扩散**这一跨方向方法论。

### 与我们的关系

「**用几何约束扩散模型的生成**」是一个正在跨领域扩散的范式（今日 arXiv 的 [[2026-12-09-LUMEN-几何引导HDR光照]] 同样如此）。若我们做**几何生成模型**，这个「几何作为条件/约束」的思路可直接复用。

### 可行性结论

⚠️ **谨慎评估（移交生菜方向）** —— 渲染具体任务移交，但「**几何引导扩散**」的原则收录。

---

## 相关笔记

- [[镜面反射]]
- [[扩散模型]]
- [[几何引导]]

---

## 开源参考

- DOI: 10.1145/3829340.3842250（SIGGRAPH Asia 2026 Conference Paper）
