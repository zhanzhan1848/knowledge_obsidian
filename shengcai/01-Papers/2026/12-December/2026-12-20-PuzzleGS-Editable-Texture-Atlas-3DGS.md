---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, texture, editing, texture-atlas, AAAI-2027]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.26152
---

# PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting |
| **作者** | Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou (The University of Hong Kong) |
| **发表** | AAAI 2027 (Main Track)；arXiv 2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.26152) |
| **DOI** | — |
| **代码** | [Project page](https://chengkunli96.github.io/PuzzleGS/) |
| **arXiv ID** | 2612.26152 |

---

## 核心贡献

> 把 3DGS 的非结构化逐图元外观属性，组织成**共享规范纹理图集（canonical texture atlas）**中的自适应"拼图块"，实现不重训即可换贴图/绘制的对象级纹理编辑。

1. **自适应拼图块（adaptive puzzle pieces）**：将表面对齐的 Gaussians 组织为图集中的拼图块，天然保留几何与外观的耦合关系。
2. **畸变感知双向映射**：在冻结的重建几何与图集域之间学习 mapping，解决 UV 展开畸变。
3. **定制光栅器**：在每个 surfel footprint 内做**逐像素图集查询**，用 **Jacobian 近似**计算纹理坐标——这是关键技术点。
4. **外观因子分解**：共享 albedo + per-surfel 着色 + 视角相关 SH 残差；局部 alpha 纹理控制 surfel 支撑；额外**残差 surfel 层**恢复单一图集难以表达的局部细节。
5. **编辑即换图集**：纹理替换/绘制只修改全局图集，几何与其余外观因子保持不变，**无需重训**。

---

## 技术方案

### 核心思想

3DGS 的外观存于逐图元的非结构化属性中，没有连贯纹理图 → 对象级纹理编辑困难。PuzzleGS 在**已训练好的 3DGS** 之上（几何冻结）加一层"图集分支"，把外观重参数化为可编辑的纹理图集 + 残差分解。

### 关键技术

| 技术 | 说明 |
|------|------|
| 自适应拼图块图集 | 图元按表面几何聚为拼图块，共用一张规范图集 |
| 畸变感知双向映射 | 冻结几何 ↔ 图集域，学习时处理 UV 畸变 |
| Jacobian 纹理坐标近似 | 由 surfel footprint 的局部 Jacobian 线性化，逐像素图集采样 |
| 定制 rasterizer | surfel 内部 per-pixel atlas query，替代标准图元级属性查表 |
| 外观因子分解 | albedo（全局）/ shading（per-surfel）/ SH 残差（视角相关） |
| 残差 surfel 层 | 恢复图集无法表达的局部高频细节 |

---

## 公式

```math
图集纹理坐标的 Jacobian 线性化（per-pixel 查询）：
$$
\mathbf{t}(p) = \mathbf{t}_0 + \frac{\partial \mathbf{t}}{\partial \mathbf{x}}\Big|_0 \cdot (\mathbf{x}(p) - \mathbf{x}_0)
\approx \mathbf{t}_0 + J(\mathbf{x}_0)\,(\mathbf{x}(p) - \mathbf{x}_0)
$$

外观分解：
$$
\mathbf{c}(p, \mathbf{v}) = \underbrace{C_{\text{albedo}}(\mathbf{t}(p))}_{\text{全局图集}}
+ \underbrace{C_{\text{shade}}(\text{surfel})}_{\text{per-surfel}}
+ \underbrace{\sum_{l} \mathbf{c}^{(l)}_{\text{SH}}(\text{surfel})\, Y_l(\mathbf{v})}_{\text{视角相关残差}}
$$

surfel 支撑（局部 alpha 纹理）：
$$
\alpha(p) = \max\big(\alpha_{\text{atlas}}(\mathbf{t}(p)),\ \alpha_{\text{local}}(p)\big)
$$
```

---

## 代码片段

```cpp
// 定制光栅器中的 per-pixel 图集查询（示意）
__device__ void sample_atlas_per_pixel(const Surfel& s, const float2& px,
                                       float3& rgb, float& alpha) {
    // 在 surfel footprint 内用 Jacobian 近似求纹理坐标
    float2 local = px - s.center;
    float2 uv = s.tex_origin + s.jacobian * local;   // J 为 2x2 局部线性化
    float4 c = tex2D<float4>(s.atlas, uv);          // 全局 albedo 图集

    rgb  = c.rgb * s.shade_rgb;                       // per-surfel 着色
    rgb += eval_sh_residual(s.sh_residual, s.view);   // 视角相关残差
    alpha = fmaxf(c.a, s.local_alpha);                // 局部 alpha 支撑
    // 残差 surfel 层叠加
    rgb = fmaxf(rgb, splat_residual_surfel(s, px, rgb));
}
```

---

## 实验结论

- **数据集**: 物体中心的 3DGS 重建场景
- **基线**: Texture-GS（可编辑纹理基线）、面向重建的高斯基线
- **结果**: 多视角编辑一致性显著优于 Texture-GS；纹理畸变更低；渲染保真度接近重建导向的高斯基线

---

## 局限性

- 需要已训练好的 object-centric 3DGS 作为起点（不适用于直接前馈场景）
- 图集分辨率固定，过高细节仍需残差层兜底，压缩率受限
- Jacobian 近似在强曲率/大 footprint 区域误差累积
- 仅处理 object-centric，未覆盖大场景

---

## 相关工作

- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]
- [[2026-12-20-ImageUnwrap-Single-View-Dense-UV-Parameterization]]
- [[2026-12-20-ShaderAgent-Self-Evolving-Procedural-Material]]

---

## 实现建议

- **实现难度**: 中高（需改写光栅器 + 学习映射网络）
- **预期性能**: 渲染开销约增加 20–35%（per-pixel atlas 查询 + 残差层）；编辑操作为秒级
- **适用场景**: 电商商品图材质编辑（换色/换纹理/局部绘制）；游戏资产快速换装；XR 场景对象级外观编辑
