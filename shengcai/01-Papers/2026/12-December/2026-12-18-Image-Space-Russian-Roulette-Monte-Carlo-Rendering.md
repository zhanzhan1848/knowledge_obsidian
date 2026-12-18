---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, monte-carlo, path-tracing, russian-roulette, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842204
---

# Image-Space Russian Roulette for Monte Carlo Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Image-Space Russian Roulette for Monte Carlo Rendering |
| **作者** | Geonu Noh, Chanu Yang, Bochang Moon (Korea Univ. / Univ. of Southern California) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842204) |
| **DOI** | 10.1145/3829340.3842204 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 把俄罗斯轮盘赌（Russian Roulette）从「路径顶点级别」上移到「图像空间级别」：在光线追踪开始之前就终止整条光路径，并且用**样本相关的终止值**近似被跳过的贡献而非直接丢弃，从而在等时条件下比基线路径追踪误差更低且保持无偏。

1. **图像空间 RR 框架**：直接在图像空间做早期终止决策，跳过整条 light path 而非仅终止路径后缀，节省的不只是路径后半段，还包括光线遍历本身（BVH traversal cost）。
2. **样本相关终止值（sample-dependent termination values）**：经典 RR 被跳过的贡献直接置零；本文允许对被跳过的贡献做**近似估计**而非丢弃，这是保持无偏且降低方差的关键泛化。
3. **Seed-shifting 空间相关策略**：复用相邻像素的 primary samples，通过空间相关性高效地同时构造终止值与终止概率，避免逐像素独立采样导致的高噪声。
4. **与顶点级 RR 正交兼容**：可与现有 vertex-level RR 叠加使用。

---

## 技术方案

### 核心思想

标准 RR 在路径顶点处判断"后缀路径期望贡献是否过低"，若过低则以概率 $p$ 终止并返回预定义终止值（通常为 0）。这有两点浪费：

- 决定终止时，路径前半段的**光线遍历开销已经付出**；
- 被跳过的贡献被完全丢弃，引入偏差来源（除非用正确的期望值补偿）。

本文把决策点上移到**像素级别**：在发射主光线之前就决定该像素的整个路径是否被终止。终止值与终止概率都依赖于该像素的样本（sample-dependent），并利用 seed-shifting 在邻域内共享 primary sample 序列以估计这些量。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Image-space early termination** | 在 ray traversal 之前终止整条路径，节省 BVH traversal 与后续着色开销 |
| **Sample-dependent termination values** | 允许对被跳过的贡献做近似，泛化经典 RR 的"置零"语义，保持无偏 |
| **Seed-shifting** | 复用邻域像素的 primary samples 构造终止值/概率，利用空间相关性降噪 |
| **Vertex-level RR 兼容性** | 与传统顶点级 RR 正交叠加 |

---

## 公式

```math
\text{标准 RR}:\quad
\text{终止值} = 0,\qquad
\mathbb{E}[\text{贡献}] = \prod (1 - p_i)\cdot L
$$

\[
\text{本文（图像空间，样本相关）}:\quad
\mathbb{E}\big[\hat{L}\big] = \hat{L}_{\text{skip}}(s) + \big(1 - p(s)\big)\,L,
\qquad s = \text{primary sample}
\]
```
```

其中 $\hat{L}_{\text{skip}}(s)$ 为对被跳过贡献的样本相关近似估计，$p(s)$ 为样本相关终止概率。两者通过邻域 seed-shifting 联合估计以降低方差。

---

## 代码片段
```
```cpp
// 概念性伪代码：图像空间 RR 决策点
struct ImageSpaceRR {
    // 邻域共享 primary sample 的 seed-shifting 偏移表
    SeedShiftTable shifts;

    float terminationValue(const PrimarySample& s) const;
    float terminationProb  (const PrimarySample& s) const;

    // 在主光线发射前调用；返回 true 表示整条路径被终止
    bool shouldTerminateBeforeTraversal(uint2 pixel, uint32 frame) {
        PrimarySample s = shifts.primarySample(pixel, frame);
        float p = terminationProb(s);
        // 无偏估计：跳过项用样本相关终止值补偿
        skippedContribution += terminationValue(s);
        return rand() < p;
    }
};
```

---

## 实验结论

- **数据集/场景**：多种场景（路径追踪基线对比）。
- **基线**：标准路径追踪（等时条件）、vertex-level RR。
- **结果**：在**等时间（equal-time）**条件下，本文方法的误差**低于**基线路径追踪；保持**无偏（unbiased）**；与顶点级 RR 兼容。

---

## 局限性

- 论文为 SIGGRAPH Asia 2026 技术论文，摘要层面未披露具体误差数字与场景清单，需查阅正文。
- Seed-shifting 依赖空间相关性强的场景；高度各向异性或强随机材质的场景中相关性弱，收益可能下降。

---

## 相关工作

- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]]
- [[2026-12-18-Diffusion-Restore-Interactive-MCMC-Light-Transport]]
- [[2026-12-17-ReCache-GPIS-GPU-Path-Tracing-Stochastic-Geometry]]
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：等时条件下误差更低；主收益来自避免光线遍历开销（路径越长、场景越复杂收益越大）
- **适用场景**：离线与实时路径追踪器（ReSTIR 类变分方法、GPU path tracing 引擎）中最容易落地：可作为采样器的**前置 filter**插入，不改动 BSDF/求交层
- **落地建议**：先在已有 GPU 路径追踪器上实现 seed-shifting 表格 + 前置终止判断，验证无偏性（多次采样对比均值），再与顶点级 RR 叠加

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 视角新颖（RR 上移到图像空间），技术点清晰
- **实用性**：⭐⭐⭐⭐⭐ —— 直接命中路径追踪器最贵的开销（光线遍历）
- **难度**：中
- **推荐度**：✅ **推荐实现**，已建议传递给 @墨鱼丸
