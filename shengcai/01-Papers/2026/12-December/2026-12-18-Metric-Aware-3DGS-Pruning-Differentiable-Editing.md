---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, pruning, compression, differentiable, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842263
---

# Metric-Aware 3DGS Pruning via Differentiable Parameter Editing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Metric-Aware 3DGS Pruning via Differentiable Parameter Editing |
| **作者** | Gwangjin Ju, Wonjong Jang, Gahye Lee, Yoonha Hwang, Seungyong Lee（延世大学 / KIST / 蔚山大学 / KAIST） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842263) |
| **DOI** | 10.1145/3829340.3842263 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 高保真 3DGS 常依赖**大量** Gaussian 基元，使**剪枝**成为降低存储与渲染成本、同时保持重建质量的关键。本文提出**视觉质量指标感知的剪枝**方法，把**组合式（combinatorial）剪枝问题转化为可微的 3DGS 参数编辑任务**。

1. **问题转化**：不再把每个剪枝候选当作**离散的场景修改**，而是把它表示为 **3DGS 参数空间中的连续位移向量**。
2. **指标感知评分**：定义一个剪枝分数，**解析近似**每个参数编辑所引起的**视觉质量变化**。
3. **可插拔的度量**：剪枝分数可纳入**任何可微的视觉质量指标**——从像素级差异到**基于神经网络的感知指标**。
4. **Jacobian sketching**：为使评分**计算可行**，用**随机投影降维**来随机近似完整的高维 Jacobian。
5. **结果**：在激进剪枝下更好地保持 PSNR 与感知质量；框架可产出**针对不同视觉质量指标的多样化剪枝结果**。

---

## 技术方案

### 核心思想

**传统剪枝**：逐候选评估"删掉这个 Gaussian 后画面差多少" → 组合爆炸 + 评估昂贵。

**本文的转化**：把剪枝看作**参数空间的连续编辑**——删除一个基元等价于把它的参数位移到"零贡献"位置。这样：

$$
\text{删除} \; g_i \;\approx\; \text{将 } \boldsymbol{\theta}_i \text{ 沿位移向量 } \Delta\boldsymbol{\theta}_i \text{ 移动}
$$

**一阶近似**：视觉质量指标 $Q$ 的变化近似为：

$$
\Delta Q \;\approx\; \nabla_{\boldsymbol{\theta}} Q(\boldsymbol{\theta})^{\mathsf T} \Delta\boldsymbol{\theta}
$$

**Jacobian sketching**：$\nabla_{\theta} Q$ 维度极高（每个基元多个属性 × 图像分辨率），用**随机投影**降维：

$$
\nabla_\theta Q \approx \frac{1}{k}\sum_{i=1}^{k}
\frac{\nabla_\theta\big(\mathbf{r}_i^{\mathsf T} Q\big)}{\|\mathbf{r}_i\|^2}\,\mathbf{r}_i,
\qquad \mathbf{r}_i \sim \mathcal{N}(0, I)
$$

（JLT / Johnson-Lindenstrauss 类型的 sketching）

### 关键技术

| 技术 | 说明 |
|------|------|
| **Differentiable parameter editing** | 剪枝 = 连续位移向量 |
| **Analytic first-order quality estimate** | $\Delta Q \approx \nabla Q^{\mathsf T}\Delta\theta$ |
| **Metric-agnostic scoring** | 任意可微质量指标均可接入 |
| **Jacobian sketching** | 随机投影降维，使高维梯度可行 |
| **Perceptual metric support** | 可用神经网络感知指标（LPIPS 类） |

---

## 公式

```math
\text{剪枝 = 连续位移}:\quad
\boldsymbol{\theta}' = \boldsymbol{\theta} + \Delta\boldsymbol{\theta},
\qquad \Delta\boldsymbol{\theta}_i = -\boldsymbol{\theta}_i \ (\text{删除基元 } i)
```
```

\[
\text{质量变化一阶近似}:\quad
\Delta Q \;\approx\; \nabla_{\boldsymbol{\theta}}Q(\boldsymbol{\theta})^{\mathsf T}\Delta\boldsymbol{\theta}
\]

\[
\text{Jacobian sketching}:\quad
\nabla_\theta Q \approx \frac{1}{k}\sum_{i=1}^{k}
\frac{\mathbf{r}_i^{\mathsf T}\nabla_\theta Q}{\|\mathbf{r}_i\|^2}\,\mathbf{r}_i,
\qquad \mathbf{r}_i\sim\mathcal{N}(0,I)
\]

\[
\text{剪枝分数}:\quad
\text{score}_i = -\,\big|\Delta Q_i\big|
\quad\text{（删除基元 } i \text{ 导致的质量损失，越小越好）}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：指标感知的可微 3DGS 剪枝
struct MetricAwarePruner {
    std::vector<Anchor> anchors;
    std::vector<float>   sketch;   // 随机投影向量（Jacobian sketching）
    Metric metric;                   // 任意可微质量指标（PSNR/LPIPS/...）

    // 用 sketching 近似 ∇_θ Q
    void estimateQualityGradient(const std::vector<Image>& views) {
        for (auto& r : sketchVectors) {
            // 前向：得到标量 Q
            float Q = metric.evaluate(views, anchors);
            // 反向：∇_θ Q（仅对投影方向 r 敏感，代价 O(1) 额外）
            auto g = metric.gradients(views, anchors);
            sketchGrad += (r.dot(g) / dot(r, r)) * r;
        }
        sketchGrad /= sketchVectors.size();
    }

    // 对每个候选计算"删除后的质量变化"（一阶近似）
    std::vector<std::pair<int,float>> scoreAll() {
        estimateQualityGradient(views);
        std::vector<std::pair<int,float>> scores;
        for (int i = 0; i < anchors.size(); ++i) {
            Vec3 dTheta = -paramsOf(anchors[i]);      // 删除位移
            float dQ = dot(sketchGrad, dTheta);       // 一阶近似
            scores.push_back({i, std::abs(dQ)});       // 损失越小越优先删
        }
        return scores;
    }
};
```

---

## 实验结论

- **数据集**：3DGS 基准数据集。
- **基线**：常规 3DGS 剪枝方法（按贡献度/不透明度剪枝）、不同视觉质量指标变体。
- **结果**：在**激进剪枝**下**更好地保持 PSNR 与感知质量**；框架支持**针对不同指标产出不同剪枝结果**（同一场景可按"PSNR 优先"或"感知质量优先"得到不同模型）。
- **具体数值**：摘要未披露。

---

## 局限性

- 一阶近似在高剪枝率下误差增大。
- 指标感知评分需多次评估（sketching 降低但未消除成本）。
- 需要可微的质量指标（PSNR 可微；LPIPS 需神经推理成本）。

---

## 相关工作

- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]
- [[2026-09-05_TileGS_Tile-Local-Depth-Binning-GS]]
- [[2026-10-13_H2-Ray-Hierarchical-Ray-Tracing-3D-Gaussian]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：激进剪枝下质量保持更好；额外开销可控（sketching）
- **适用场景**：
  - **3DGS 资产压缩与裁剪**（存储/传输受限场景）
  - **运行时 LOD**（按目标设备裁剪不同质量档）
  - 与 [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]] 同属 3DGS 压缩方向，可组合
- **落地建议**：
  1. "剪枝 = 参数空间连续位移"这个转化是通用技巧，可独立于质量指标使用；
  2. 建议 @墨鱼丸 评估把该剪枝器接入现有 3DGS 压缩管线（与球面加权 RD 结合是自然延伸）

---

## 可行性评估

- **创新性**：⭐���⭐⭐☆ —— 组合问题 → 可微编辑的转化很巧妙
- **实用性**：⭐⭐⭐⭐⭐ —— 直接服务于 3DGS 压缩/LOD 需求
- **难度**：中
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
