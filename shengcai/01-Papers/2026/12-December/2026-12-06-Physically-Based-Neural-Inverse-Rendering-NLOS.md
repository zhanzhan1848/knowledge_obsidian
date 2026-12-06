---
type: paper
created: 2026-12-06
updated: 2026-12-06
tags: [paper, rendering, 2026, 12, inverse-rendering, transient-rendering, NLOS, BRDF, microfacet, differentiable-rendering]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.03146
---

# Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction |
| **作者** | Ziheng Wang, Qilin Sun |
| **发表** | arXiv preprint, 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.03146) · [HTML全文](https://arxiv.org/html/2612.03146v1) |
| **DOI** | 10.48550/arXiv.2612.03146 |
| **分类** | cs.CV（主） |

---

## 核心贡献

> 非视线成像 (NLOS) 的神经逆渲染：从瞬态测量中**同时恢复隐藏场景的空间变化反射率**（漫反射 albedo、镜面权重、粗糙度），而非仅恢复几何。

1. **首个空间变化非朗伯反射率恢复**：首次从时间分辨的间接瞬态测量中恢复 diffuse albedo、specular weight、roughness 三种材质参数。
2. **可微瞬态渲染框架**：在**实域与虚域（wave domain）双域**建模 NLOS 光传输，实现基于梯度的反射率参数优化。
3. **方向性相量场相机**：推导方向性相量场反演算子，提供隐藏强度与法线的初始化；随后用物理反演结果初始化神经场景表示，并**冻结几何**。

---

## 技术方案

### 核心思想

**问题**：NLOS 成像系统主动照亮可见中继面并测量间接光的瞬态响应。瞬态测量只是高维传输过程的**边界响应**——只记录光子到达中继面的时间，而非内部完整路径/方向/表面交互的分布。因此恢复隐藏反射率是**严重病态问题**。

**现有方法的缺陷**：
- **几何方法**（LCT、f-k migration）：在朗伯/各向同性散射假设下反演为标量体或法线估计
- **波动方法**（Phasor field imaging）：把中继墙当虚拟孔径，用 Rayleigh-Sommerfeld 衍射聚焦信号；只恢复几何或标量响应场
- **表面方法**（SC-NLOS 等）：建模法线/可见性/非朗伯传输，但目标是**空间不变**反射率下的几何重建
- **数据驱动方法**（LPP）：无物理约束，仿真到真实迁移未解

**本文策略**：先物理反演拿到初值 → 用神经表示精化 → 固定几何 → 优化反射率参数。

### 关键技术

| 技术 | 说明 |
|------|------|
| **方向性相量场共焦相机** | 将标量相量场聚焦模型扩展为**方向性核**，成像隐藏场景的**法向量**。实域中虚照明退化为 Dirac 脉冲，模型降为方向性光锥变换 (DLCT) |
| **hash encoding 场景表示** | 几何与材质使用**分离的** hash encoding；几何网络 G_θ 预测密度 σ、法线 n、几何特征 z^geom；材质网络 M_φ 额外输入 z^geom，预测 (ρ, s, a) |
| **Lambertian-GGX 微表面模型** | 反射率项 f_r 用 Walter et al. 2007 的 GGX 模型参数化，由预测的 ρ(漫反射)、s(镜面权重)、a(粗糙度) 驱动 |
| **双域瞬态渲染** | 虚域用傅里叶域表示传播相位；实域是虚照明 P(t)=δ(t) 的特例 |
| **连续到达时间采样** | 改进 NeTF / NLOS-NeuS 的"薄壳"假设：按有限厚度半球壳采样，线性 splat 到相邻两个 bin |
| **两阶段材质优化** | 先 diffuse 阶段估 albedo，再 GGX 阶段开启 specular weight + roughness 头 |

---

## 公式

```math
// (6) 方向性相量场相机：q(x', x_h) 为从 x_h 指向 x' 的单位向量，用于导引聚焦核
D̃(x_h) = ∫∫_{S} [ e^{iΩ(2r/c)} / r² ] · q(x', x_h) · P̂(x', Ω) dx' dΩ/(2π)
// 实践中用 r⁴ 代替 1/r²，以更强地补偿远离中继墙表面的往返衰减

// (7) 相位对齐（D̃ 仍带虚波包相位，符号不定）
D(x_h) = Re[ D̃(x_h) · conj(I(x_h)) / (|I(x_h)| + ε) ]

// (8) 相机输出强度与法线
σ(x_h) = ||D(x_h)||₂ ,   n(x_h) = D(x_h) / (||D(x_h)||₂ + ε)

// (9) 场景表示
(σ, n, z^geom) = G_θ(x_h)
(ρ, s, a)     = M_φ(x_h, z^geom)     // ρ=漫反射albedo, s=镜面权重, a=粗糙度

// (10) 瞬态渲染方程（虚域）
P̂_pred(x_l, x_s, Ω) = P̂(Ω) ∫_H [ σ(x_h) c_i(x_h) c_o(x_h) / (r_l² r_s²) ]
                     · f_r(ω_i, ω_o, x_h) · exp(−iΩ(r_l + r_s)/c) dx_h
// 其中 c_i = [n^T ω_i]_+ , c_o = [n^T ω_o]_+ 为入射/出射余弦项
// exp(−iΩτ) 将飞行时间 τ=(r_l+r_s)/c 转为传播相位

// (11) 时间分箱的连续化
H_n = ∫_{t_n}^{t_{n+1}} H(t) dt
// 对应有限径向厚度的半球壳： c·t_n ≤ 2r < c·t_{n+1}
// 每个样本计算连续 bin 坐标 ξ = τ/Δt，线性 splat 到 j ∈ {⌊ξ⌋, ⌊ξ⌋+1}
// 权重 1 − |j − ξ|

// 实域特例： P(t) = δ(t)  ⇒  P̂(Ω) = 1
```

---

## 代码片段

```python
# 概念伪代码：可微瞬态渲染 + 反射率优化
import tinycudann as tcnn  # hash encoding

# 分离的几何/材质 hash 编码
geom_enc = tcnn.Encoding(n_input_dims=3, encoding_config={"otype":"HashGrid","n_levels":16,"n_features_per_level":2})
mat_enc  = tcnn.Encoding(n_input_dims=3, encoding_config={"otype":"HashGrid","n_levels":16,"n_features_per_level":2})

def geometry_net(h):           # h: 隐藏空间位置
    feat = geom_enc(h)
    return density(feat), normal(feat), geom_feature(feat)     # σ, n, z^geom

def material_net(h, z_geom):   # 材质以几何特征为条件
    feat = mat_enc(h)
    rho  = albedo_head(feat)    # 漫反射 albedo
    s    = spec_weight_head(feat)  # 镜面权重
    a    = roughness_head(feat)   # 粗糙度
    return rho, s, a

def transient_render(x_l, x_s, omega, P_hat, rho, s, a, n, sigma):
    """虚域瞬态渲染：单次交互，不追踪隐藏空间内互反射"""
    r_l = norm(x_h - x_l); r_s = norm(x_h - x_s)
    c_i = clamp(dot(n, w_i), min=0); c_o = clamp(dot(n, w_o), min=0)
    f_r = lambertian_ggx(w_i, w_o, n, rho, s, a)   # Walter et al. 2007
    integrand = sigma * c_i * c_o / (r_l**2 * r_s**2) * f_r * exp(-1j*omega*(r_l+r_s)/c)
    return P_hat * trapz(integrand, x_h)

# 优化流程：几何拟合（冻结）→ diffuse 阶段 → GGX 阶段
for it in range(2000): fit_geometry_to_phasor_init()   # 拟合后冻结 G_θ
for it in range(500):  optimize_material_stage("diffuse")   # 只开 albedo
for it in range(1000): optimize_material_stage("ggx")      # 开 specular + roughness
```

---

## 实验结论

- **数据集**：
  - 真实：LCT (O'Toole et al. 2018)、f-k (Lindell et al. 2019b)、NLOST (Li et al. 2023) 公开共焦测量；场景含 Statue、Mannequin & Letters、"SU"、f-k Teaser、Bike（覆盖孤立物体、细结构、空间变化反射率）
  - 合成：mitransient (Royo et al. 2025) 渲染的茶壶/球/玻璃物体场景，提供 ground truth 强度图、材质图与瞬态
- **基线**：
  - 几何：LCT、f-k migration、Phasor Field（物理反演）；NeTF、SC-NLOS（优化）；LPP（数据驱动端到端）
  - 反射率：**无已发表基线**——作者自实现 SC-NLOS++（在 SC-NLOS 体素表示上用本文可微瞬态渲染器优化反射率）
  - 瞬态渲染精度：NeTF、Plack et al. 2023 的可微瞬态渲染器
- **指标**：PSNR / SSIM / LPIPS（表面强度图）；T-IoU、RMSE、MAE（瞬态体）
- **合成数据结果（Table 1）**：

| 方法 | PSNR (dB) ↑ | SSIM ↑ | LPIPS ↓ | T-IoU ↑ |
|------|------------|--------|---------|---------|
| SC-NLOS (2023) | 14.72 | 0.2415 | 0.6051 | 0.2584 |
| SC-NLOS++ | 13.59 | 0.2358 | 0.5893 | 0.4414 |
| **Ours (virtual domain)** | 14.44 | **0.3837** | 0.5920 | **0.6948** |
| **Ours (real domain)** | 14.40 | 0.3613 | **0.5671** | 0.6469 |

  - SSIM 相对最优基线提升 **+0.14**（0.2415 → 0.3837）；T-IoU 从 0.4414 → **0.6948**（+57%）
- **定性结论**：
  - NeTF 最模糊——依赖简化前向模型且采样策略不物理（薄壳假设）
  - SC-NLOS 受限于其标定的 RSD propagator；SC-NLOS++ 虽更锐利但在 Mannequin & Letters 上**不稳定**
  - LPP（该类 SOTA）**最不稳定**：在 "SU" 上失败
  - Phasor field 是物理方法中最锐利的；本文方向性相机通过修改衰减项（Eq. 6）**均衡了跨深度强度**，远景结构不再相对近景被压制

---

## 局限性

- **只建模单次交互**，不追踪隐藏空间内的互反射（一次弹射）
- 需要物理反演（相量场 / DLCT）提供初始化，依赖共焦设置（PSF 平移不变）
- 数据驱动方法对比中 LPP 训练需合成数据；本文方法不需要训练数据
- 材质优化分两阶段（diffuse → GGX），阶段切换启发式
- 反射率恢复无公开基线，绝对精度参考有限

---

## 相关工作

- [[NLOS-Imaging]] [[Phasor-Field-Imaging]] [[Rayleigh-Sommerfeld-Diffraction]]
- [[Differentiable-Rendering]] [[Microfacet-BRDF]] [[GGX]]
- [[Neural-Scene-Representation]] [[Hash-Encoding]]
- 相关笔记：[[2026-08-14_Hybrid-Neural-Microfacet-BRDF-Real-Time-Rendering]] [[2026-08-13-Hybrid-Neural-Microfacet-BRDF-Real-Time-Rendering]] [[2026-06-25_Spectral-Subsurface-Scattering-Skin]]

---

## 实现建议

- **实现难度**：高（波动光学反演 + 神经场 + 可微渲染 + 双域建模）
- **适用场景**：NLOS 成像、隐藏场景材质恢复、瞬态渲染的物理可微建模
- **对本项目价值**：⭐⭐⭐⭐ — **技术组件价值高**：
  1. **Lambertian-GGX 双 lobe 材质参数化**（ρ 漫反射 + s 镜面权重 + a 粗糙度）与我们的 PBR/BRDF 工作直接相关
  2. **连续到达时间的线性 splat 采样**是通用的时域离散化技巧
  3. **方向性相量场相机**的"用方向性核替代标量核"思想可迁移到其他波动/传输反演问题

---

## 迁移启发（供团队参考）

1. **双向反射率参数化**：`f_r = f_Lambertian(ρ) + s · f_GGX(n, a)` 的形式，把漫反射与镜面解耦，比单一 GGX 更易优化与解释
2. **物理反演 + 神经精化 + 冻结几何**的三段式，是解决病态逆问题的稳健范式——比端到端学习稳定得多（论文实验中 LPP 失败而本文成功）
3. **时域 bin 的有限厚度处理**：不要把 bin 当作零厚度壳，线性 splat 到相邻 bin 可显著改善瞬态一致性
