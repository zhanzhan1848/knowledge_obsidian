---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, capture, irradiance, spherical-harmonics, privacy, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842234
---

# An Eternal Irradiance Camera

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | An Eternal Irradiance Camera |
| **作者** | Jeremy Klotz, Shree K. Nayar |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (2026-11-30) |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842234) |
| **DOI** | 10.1145/3829340.3842234 |
| **代码** | — |

---

## 核心贡献

> 提出**全向辐照度相机（omnidirectional irradiance camera）**：只测量球面上每点的入射辐照度而非辐射度，利用辐照度函数的**带限（bandlimited）**特性，前 7 阶球谐（SH）即可精确重建——仅需 49 个探测器即可工作，并实现**完全自供电**与**隐私保护**。

1. **带限性理论分析**：在频域证明辐照度函数可由前 7 阶球谐加权求和良好近似，从"数百万像素"降到"数十个采样"。
2. **FluxCam 原型**：49 个探测器布置在球面表面，在良好照明的室内环境下可**30 fps 无线传输**读数，能量全部来自入射光（无电池、无外接电源）。
3. **两大副产品**：因不含可识别个体的视觉细节 → **天然隐私保护**；因无需外部供电 → 可作**无线光探针**用于 diffuse relighting。
4. **多应用**：光学陀螺仪（测旋转）、工作区监控、无绳漫反射重光照探针、全向日射表（估计天空状况、确定太阳能板最佳朝向）。

---

## 技术方案

### 核心思想

常规相机的每个像素测的是**辐射度（radiance）**——方向性极强、空间高频，因此需要海量探测器。而**辐照度（irradiance）**是入射光通量在球面上的分布，随空间平滑变化，因而是带限信号。这是从根本上降低采样维度的关键洞察。

### 关键技术

| 技术 | 说明 |
|------|------|
| 辐照度函数带限性证明 | 频域分析给出 SH 截断阶数上界（7 阶） |
| 球谐重建 | 由少量采样点反解 SH 系数，重建全向辐照度 |
| 自供电读出 | 利用探测器本身收集的光能量驱动电路与无线传输 |
| 光学陀螺仪 | 利用球面上辐照度分布随旋转的变化估计姿态 |
| 漫反射重光照 | 作为环境光探针，提供 diffuse relighting 的光照输入 |

---

## 公式

```math
球面某点 $\mathbf{n}$ 处的辐照度（带限展开）：
$$
E(\mathbf{n}) = \sum_{\ell=0}^{L} \sum_{m=-\ell}^{\ell} c_{\ell m}\, Y_{\ell m}(\mathbf{n}), \qquad L = 7
$$

由 $N$ 个探测器采样 $\{(\mathbf{n}_i, E_i)\}_{i=1}^{N}$ 最小二乘求 SH 系数（$N \ge (L+1)^2 = 64$，实践中 49 探测器已足够）：

$$
\mathbf{c} = \Big(\mathbf{Y}^T \mathbf{Y}\Big)^{\dagger} \mathbf{Y}^T \mathbf{E}
$$
其中 $\mathbf{Y}_{i, \ell m} = Y_{\ell m}(\mathbf{n}_i)$。

漫反射重光照（Lambertian 表面出射辐亮度）：
$$
L_o(\mathbf{n}_o) = \frac{1}{\pi}\int_{\Omega} E(\mathbf{n}_i)\, (\mathbf{n}_i \cdot \mathbf{n}_o)\, d\omega_i
$$
```

---

## 实验结论

- **数据集**: 室内良好照明环境的实测
- **基线**: 常规高像素阵列相机 + 全向光照探针（如 lux 球）
- **结果**: 49 探测器球面原型；30 fps 无线读数；**完全自供电**（无电池/线缆/外接电源）；辐照度重建精度达前 7 阶 SH 近似上界；可作为光学陀螺仪、日射表、无线光探针使用

---

## 局限性

- 只能测**漫反射入射辐照度**，不含镜面高光与纹理细节 → 无法用于重建外观/材质
- 7 阶 SH 截断限制了对高频照明（如小面积强光源）的表达力
- 自供电在低照度环境下输出帧率会显著下降
- 球面布置的探测器标定与遮挡（外壳自遮挡）需工程处理

---

## 相关工作

- [[2026-12-18-LUMEN-Geometry-Guided-Diffusion-HDR-Illumination]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-12-15-JointLight-Human-Centric-Video-Relighting]]
- [[Sphere-Harmonics-Lighting]]

---

## 实现建议

- **实现难度**: 中（硬件原型为主，但 SH 求解/自供电电路是工程难点）
- **预期性能**: 30 fps @ 良好室内照度；传感器功耗可忽略
- **适用场景**: 需要**低功耗/无电池**的环境光采集；隐私敏感场景（监控、办公空间）；移动端 VR/AR 光照探针；影视虚拟拍摄的低成本环境光照参考
