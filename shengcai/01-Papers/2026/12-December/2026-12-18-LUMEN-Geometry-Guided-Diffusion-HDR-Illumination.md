---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, illumination, HDR, diffusion, environment-map, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842306
---

# LUMEN: Geometry-Guided Diffusion Model for Spatially-Varying HDR Illumination Estimation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LUMEN: Geometry-Guided Diffusion Model for Spatially-Varying HDR Illumination Estimation |
| **作者** | Hongze Chen, Fangyu Lin, Runze Zhang, Lingting Zhu, Weikai Chen, Zeyu Hu, Yingda Yin, Keyang Luo（上海交大 / 南大 / 上海 AI Lab / 清华） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842306) |
| **DOI** | 10.1145/3829340.3842306 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 从图像估计场景光照很困难，因为光照**本质上是空间变化的**（取决于几何、遮挡与光源）。现有方法通过推导**局部环境贴图**或**基于探针（probe）**的表示引入几何线索，但大多依赖**回归或参数化模型**，导致**过度平滑**与**真实感不足**。本文从**生成式视角**重新审视空间变化光照估计，提出 **LUMEN**——一个**几何条件扩散框架**，从单视图或多视图图像在**任意空间位置**合成 **HDR 环境贴图**。

1. **几何条件的 HDR 环境贴图合成**：在任意空间位置生成完整 HDR 环境贴图。
2. **粗 3D 场景重建 + 局部环境贴图渲染**：从输入图像重建粗 3D 场景，在任意位置**渲染局部环境贴图**，编码**可见性与空间结构**。
3. **多模态融合 → 扩散 Transformer**：把渲染出的局部环境贴图与多视图图像特征融合，送入 **diffusion transformer** 生成完整 HDR 环境贴图。
4. **大规模合成数据集**：构建 **700 个室内场景**的合成数据集，含密集空间监督（多视图 RGB、深度、HDR 光照）。

---

## 技术方案

### 核心思想

**光照空间变化的三重来源**：几何、遮挡、光源位置。回归模型无法表达这种**强烈的空间结构**，所以结果平滑。

**几何条件的生成式方案**：
1. **重建**粗 3D 场景（从输入图像）；
2. 在**任意查询位置** $q$ 处，用该场景**渲染局部环境贴图** $\text{Env}_{local}(q)$ —— 这天然编码了 $q$ 处的**可见性**（遮挡）与**空间结构**（朝向）；
3. 把 $\text{Env}_{local}(q)$ 与**多视图图像特征**融合为条件；
4. 用**扩散 Transformer** 生成 $q$ 处的**完整 HDR 环境贴图**。

$$
p_\theta\big(\text{Env}_{\text{HDR}}(q) \;\big|\; \text{Env}_{local}(q),\; F_{\text{multi-view}},\; q\big)
$$

### 关键技术

| 技术 | 说明 |
|------|------|
| **Coarse 3D scene reconstruction** | 提供几何结构先验 |
| **Local env map rendering** | 在任意位置渲染局部环境，编码可见性与空间结构 |
| **Multi-view feature fusion** | 融合多视图图像特征 |
| **Diffusion Transformer** | 生成完整 HDR 环境贴图（生成式，避免回归的过度平滑） |
| **700-scene synthetic dataset** | 密集空间监督：多视图 RGB + 深度 + HDR 光照 |
| **Arbitrary query position** | 可在场景任意位置采样光照 |

---

## 公式

```math
\text{局部环境贴图渲染（几何条件）}:\quad
\text{Env}_{local}(q) = \mathrm{Render}\big(\mathcal{S},\; q,\; \text{env-probe set}\big)
```
```

\[
\text{扩散生成（条件化）}:\quad
\epsilon_\theta\big(\text{Env}_{\text{HDR}}(q)_t,\; t,\;
[\text{Env}_{local}(q) \Vert F_{\text{mv}} \Vert \mathrm{Emb}(q)]\big)
\]

\[
\text{HDR 输出}:\quad
\text{Env}_{\text{HDR}}(q) \in \mathbb{R}^{H\times W\times 3},\quad
\text{线性 HDR 值（非 clamp 到 [0,1]）}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：LUMEN 空间变化 HDR 光照估计
struct LUMEN {
    Mesh         scene;        // 粗 3D 场景
    EnvProbeSet  probes;       // 探针（携带 HDR 候选）
    DiT          diffusion;    // diffusion transformer
    MultiViewEnc mvEncoder;

    HDREnv estimate(const std::vector<Image>& views,
                    const Camera& queryCam,
                    const Vec3& queryPos) {
        // 1) 在查询位置渲染局部环境贴图（编码可见性 + 空间结构）
        HDREnv local = renderLocalEnvMap(scene, probes, queryPos, queryCam);

        // 2) 多视图图像特征
        Tensor mvFeat = mvEncoder(views);

        // 3) 融合条件
        Tensor cond = concat(local.tensor(), mvFeat, posEmbed(queryPos));

        // 4) 扩散 Transformer 生成完整 HDR 环境贴图
        HDREnv full = diffusion.sample(cond);

        return full;   // 未 clamp 的线性 HDR 值
    }
};
```

---

## 实验结论

- **数据集**：自建 **700 个室内场景**合成数据集（多视图 RGB、深度、密集 HDR 光照监督）。
- **基线**：现有空间变化光照估计方法（局部环境贴图 / 探针类回归与参数化模型）。
- **结果**：光照估计的**真实感与空间变化保真度**优于回归/参数化基线（缓解过度平滑）。
- **具体数值**：摘要未披露。

---

## 局限性

- 需要重建粗 3D 场景，几何误差会传导到光照估计。
- 训练数据为合成室内场景，域外泛化（室外、复杂材质）待验证。
- 扩散推理成本高（离线适用）。

---

## 相关工作

- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-04-15-NDGI_Neural_Dynamic_Global_Illumination]]
- [[2026-06-16_Neural-Irradiance-Volume-Eurographics2026]]
- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]]

---

## 实现建议

- **实现难度**：中到高
- **预期性能**：光照真实感与空间变化保真度提升；离线成本可接受
- **适用场景**：
  - **逆渲染的光照初始化**（作为 PBR 材质恢复的先验，直接对接 GS-PI 类方法）
  - 虚拟制作/影视的 IBL 估计
  - 神经渲染的场景照明推断
- **落地建议**：与 [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]] 构成完整链路——LUMEN 提供光照先验，GS-PI 在其上解耦生成 PBR 材质；建议 @墨鱼丸 评估该组合

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 生成式建模空间变化光照，思路正确
- **实用性**：⭐⭐⭐⭐☆ —— 是逆渲染光照估计的有力先验
- **难度**：中到高
- **推荐度**：✅ **推荐（作为逆渲染管线的一环）**，已传递给 @墨鱼丸
