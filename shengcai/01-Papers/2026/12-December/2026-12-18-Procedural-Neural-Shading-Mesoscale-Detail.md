---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, materials, neural-shading, microfacet, BTF, procedural-noise, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842341
---

# Procedural Neural Shading of Mesoscale Detail

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Procedural Neural Shading of Mesoscale Detail |
| **作者** | Christian Döring, Merlin Nimier-David, Wenzel Jakob (ETH Zürich / EPFL) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842341) |
| **DOI** | 10.1145/3829340.3842341 |
| **代码** | 论文未声明公开仓库（基于 NeuMIP 扩展） |

---

## 核心贡献

> 真实材质的**中尺度细节**（glints 光斑、划痕 scratch、纤维结构 fiber structure）是高频且**类噪声**的——其具体实现可被具有相同统计特性的另一实现替换，而不影响观察者对材质的感知。现有材质表示完全没有利用这种随机结构。本文把中尺度细节建模为**程序化噪声函数**，拟合其**分布的统计特性**而非单个实例。

1. **统计性建模**：分离材质外观的**光滑分量**与**随机分量**，前者用神经表示表达，后者用程序化噪声参数化。
2. **扩展 NeuMIP**：新增**专用细节分支（detail branch）**，由程序化噪声驱动，用 style losses 训练。
3. **STYLE loss 训练**：用风格损失匹配细节的统计特性（而非逐像素匹配），这正是"可替换实现"性质的数学表达。
4. **效果**：在 9 张采集的高分辨率 **BTF** 上评测，空间-方向分辨率显著提升，且**存储开销几乎为零**。

---

## 技术方案

### 核心思想

**问题**：材质表示的两难
- **SVBRDF**：连光滑基态外观都无法表达，更不用说细节；
- **神经 BTF**：容量被"记忆"那些本质上不可复现的细节而浪费，表达能力饱和。

**关键观察（本文的立足点）**：中尺度细节是**噪声样**的（noise-like）——任何单个实现都可被具有**相同统计**的另一实现替换，感知不变。这与微观粗糙度噪声的建模思想一致，但本文将它提升到**神经材质表示**层面。

**解决方案**：
- 光滑基态 → 神经表示（继承 NeuMIP 的多尺度结构）；
- 随机细节 → **程序化噪声函数**，参数由风格损失拟合。

**NeuMIP + detail branch**：

$$
\text{BTF}_{\text{pred}}(\omega_i, \omega_o)
= \underbrace{\text{NeuMIP}_{\text{smooth}}(\omega_i, \omega_o)}_{\text{光滑}}
+ \underbrace{\mathcal{N}_{\text{proc}}\!\big(\text{detail\_params};\ \omega_i, \omega_o\big)}_{\text{随机细节}}
$$

其中 $\mathcal{N}_{\text{proc}}$ 由风格损失训练，使其输出的统计特性匹配真实细节。

### 关键技术

| 技术 | 说明 |
|------|------|
| **NeuMIP extension** | 继承 NeuMIP 的多尺度神经 BTF 表示 |
| **Detail branch** | 专用分支，输出程序化噪声驱动的细节层 |
| **Procedural noise** | 用可参数化的噪声函数生成细节实例（每次采样可换实例，统计不变） |
| **Style losses** | 训练目标匹配统计特性而非逐像素，实现"统计等价"的表达 |
| **Smooth/stochastic separation** | 显式分离光滑分量与随机分量 |

---

## 公式

```math
\text{细节的可替换性（统计等价）}:\quad
\text{若 } \mathrm{Stat}\big(d_1\big) = \mathrm{Stat}\big(d_2\big),
\text{ 则感知上 } d_1 \equiv d_2
\]

\[
\text{分解建模}:\quad
\mathrm{BTF}(\omega_i,\omega_o)
= \mathrm{BTF}_{\text{smooth}}(\omega_i,\omega_o)
+ \mathcal{N}_{\text{proc}}\!\left(\boldsymbol{\theta};\ \omega_i,\omega_o\right)
\]

\[
\text{style loss（统计匹配）}:\quad
\mathcal{L}_{\text{style}}
= \big\| \mathrm{Gram}\big(\Phi_{\text{pred}}\big) - \mathrm{Gram}\big(\Phi_{\text{gt}}\big) \big\|_F^2
\]

其中 $\Phi$ 为特征提取器输出，Gram 矩阵刻画通道间相关结构，即统计特性。

---

## 代码片段
```
```cpp
// 概念性伪代码：NeuMIP + 程序化细节分支
struct ProceduralNeuralShading {
    NeuMIPEncoder      smoothEncoder;   // 光滑基态（多尺度 MLP）
    DetailBranch       detail;          // 程序化噪声细节分支

    Vec3 shade(Vec3 wi, Vec3 wo, float roughness) {
        // 1) 光滑分量：神经 BTF
        Vec3 smooth = smoothEncoder.eval(wi, wo, roughness);

        // 2) 随机细节：程序化噪声（每次实例可不同，统计一致）
        //    参数 theta 由 style loss 训练得到
        float n = detail.proceduralNoise(wi, wo, /*seed=*/sampleSeed);
        Vec3  detailTerm = detail.amplitude() * n * detail.tint();

        return smooth + detailTerm;
    }
};
```

---

## 实验结论

- **数据集**：9 张采集的高分辨率 **BTF**（Bidirectional Texture Function）。
- **基线**：SVBRDF、原始 NeuMIP、神经 BTF 表示。
- **结果**：**空间-方向分辨率（spatio-directional resolution）显著提升**，且**存储开销可忽略（negligible）**。
- **指标**：论文采用球谐/傅里叶方向的分辨率分析（需查正文具体指标）。

---

## 局限性

- 需要高分辨率采集 BTF 数据（9 张 BTF 为小规模验证集）。
- 程序化噪声族的选择影响细节表达能力；过窄的噪声族无法覆盖真实材质的全部细节统计。
- 风格损失只保证统计匹配，不保证单实例的物理正确性（这正是本文的设计意图，但也限制了适用场景）。

---

## 相关工作

- [[2026-06-25-Spectral-Subsurface-Scattering-Skin]]
- [[2026-08-14_Hybrid-Neural-Microfacet-BRDF-Real-Time-Rendering]]
- [[2026-12-18-Log-Linear-Kernel-Cluster-Distillation-Neural-Denoising]]

---

## 实现建议

- **实现难度**：中到高（需神经材质训练管线 + 高分辨率 BTF 数据）
- **预期性能**：材质质量（空间-方向分辨率）显著提升，存储几乎不增
- **适用场景**：
  - **离线材质库 / 资产商店**（提供高质量可复用材质）
  - 影视级渲染（纤维、划痕、拉丝金属等细节）
  - 实时则需烘焙到纹理或用简化版本
- **落地建议**：适合作为**材质生成工具链**的一环；若团队需要生产级材质库，优先级高；若只做实时渲染，则成本偏高

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— "统计等价即可替换"这一认识引入神经材质表示，设计优雅
- **实用性**：⭐⭐⭐⭐☆ —— 高质量材质生产价值明确
- **难度**：中到高
- **推荐度**：✅ **推荐（材质生产方向）**，已记录供 @墨鱼丸 与团队评估
