---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 蓝噪声, 重要性采样, 蒙特卡洛, 采样理论, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3842562
---

# Stealthy Blue Noise

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Stealthy Blue Noise |
| **作者** | Marin Moran, William Donnelly, Alan Wolfe（Monash University / RMIT） |
| **发表** | ACM Transactions on Graphics 45(6), Article 45(6), 22 pages — **SIGGRAPH Asia 2026**（在线发布 2026-11-09） |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3842562) ／ [摘要镜像](https://vuink.com/post/qbv-d-dbet/10-d-d1145/3842562) |
| **DOI** | 10.1145/3842562 |
| **代码** | 未公开 |
| **关键词** | blue noise, hyperuniformity, stealthy hyperuniform, importance sampling, Monte Carlo rendering, point sets |

---

## 核心贡献

> 借用凝聚态物理中 **stealthy 超均匀点集**的理论，通过优化 stealthy 势能的**无序基态**，得到能**饱和谱隙上限（spectral-gap limit）**的蓝噪声点集——且**只需朴素梯度下降，无需早停**。

1. **理论迁移**：把「超均匀点集（hyperuniform point sets）」这一凝聚态物理概念引入渲染采样，证明优化 stealthy 势能的无序基态所产生的点集即蓝噪声，并可达到谱隙限制（理论最优）。
2. **工程优势——无需早停**：与经典蓝噪声优化（需在晶体化前停止迭代）不同，本方法**用普通梯度下降迭代到底即可**，规避了「早停时机的选择」这一长期困扰实现者的调参负担。
3. **统一性–无序性 Pareto 前沿的实空间刻画**：借用二维熔化的**键取向序参量（bond-orientational order parameters）**，给出蓝噪声均匀性与无序性的 Pareto 前沿的**实空间描述**，补充了标准的频谱视角。
4. **可推广的损失与结构**：将损失从「抑制傅里叶模态」推广到**匹配任意频谱目标**；引入**空间变化频率预算**（按局部密度缩放每个点的受约束模态数），实现任意密度下视觉质量一致的点画（stippling）且无结晶伪影。
5. **非欧流形 + 多类 + 纹理存储**：方法推广到非欧流形；把 stealthy 损失在**点集的并集**上组合以构造**多类蓝噪声**，支持运行时可调的可变密度采样；施加**重投影约束**后点集可作为**纹理**存储。

---

## 技术方案

### 核心思想

蓝噪声点集同时具备两个性质：**超均匀（hyperuniform）**——大尺度密度涨落被抑制；**无序（disordered）**——填充空间均匀而不产生规则图案。这使得蓝噪声在感知上友好、适合数值积分、且天然抗锯齿。

本文的路径是：把蓝噪声点集生成问题重新表述为凝聚态物理中的**stealthy 超均匀**问题。在这一框架下，一个势能（potential）被定义为「只惩罚那些极小但非零的傅里叶模态」——所谓 *stealthy*，即避开退化的「在模态为 0 处挖坑」的朴素做法。优化该势能的**基态**，得到的最优解即为 stealthy 超均匀点集；而这类点集在频谱上恰好呈现蓝噪声特征，并**能达到谱隙上限**——即在给定点数下抑制尽可能多的低频能量。

这个重新表述带来一个关键的工程红利：经典蓝噪声算法（力松弛 / repulsion-based）会产生晶体化趋势，实践中必须在生成规则晶格之前**早停**；而 stealthy 势能的基态本身就是无序的，**迭代到收敛即可**，无需早停。

论文进一步把这个单一目标扩展为可调的谱目标（不只抑制，而是匹配任意目标谱），并用键取向序参量在实空间中刻画均匀–无序的权衡。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Stealthy 势能** | 惩罚极小但非零的傅里叶模态；优化其无序基态 |
| **梯度下降求基态** | 普通梯度下降迭代至收敛，无需早停（对比经典蓝噪声的早停调参负担） |
| **谱隙饱和** | 结果点集在频谱上达到谱隙上限，即点数固定时抑制低频能量的理论最优 |
| **键取向序参量** | 源自二维熔化物理，用于实空间刻画均匀性–无序性 Pareto 前沿 |
| **任意谱目标匹配** | 把损失从「抑制模态」推广为「匹配任意目标谱」 |
| **空间变化频率预算** | 按局部密度缩放每个点受约束的模态数 → 任意密度下视觉质量一致的点画，无结晶伪影 |
| **非欧流形推广** | 损失在流形上定义，可用于曲面/流形上的蓝噪声采样 |
| **多类蓝噪声** | 在**点集的并集**上组合 stealthy 损失 → 运行时可调的可变密度采样 |
| **重投影约束** | 施加约束后点集可作为纹理存储（便于 GPU 快速采样与复用） |

---

## 公式

论文未提供可直接引用的完整 LaTeX 公式；以下为基于摘要与理论框架整理的核心数学结构（频谱定义与损失形式）。

**蓝噪声点集的频谱（结构因子）判据**

```math
S(\mathbf{k}) = \frac{1}{N}\left\lvert \sum_{n=1}^{N} e^{-i\,\mathbf{k}\cdot \mathbf{x}_n} \right\rvert^2
```

蓝噪声要求：低频 $\lvert\mathbf{k}\rvert$ 处 $S(\mathbf{k}) \approx 0$（超均匀），且 $S(\mathbf{k})$ 高频处趋于常数（无序、无规则晶格峰）。

**Stealthy 势能与损失（结构化形式）**

```math
\Phi(\mathbf{x}_1,\dots,\mathbf{x}_N) = \sum_{\mathbf{k} \in \mathcal{K}} w(\mathbf{k}) \, S(\mathbf{k}),
\qquad
\mathcal{L} = \Phi \quad \text{在梯度下降中最小化}
```

其中 $\mathcal{K}$ 为待约束的傅里叶模态集合，$w(\mathbf{k})$ 为权重。**Stealthy** 的要点在于 $w(\mathbf{k})$ 只在极小但非零的模态上取大值。

**谱隙上限判据**

```math
S(\mathbf{k}) \le S_{\min}(N, \mathbf{k}), \qquad \forall\, \mathbf{k} \in \mathcal{K}
```

**任意谱目标匹配（本文推广）**

```math
\mathcal{L}_{\text{target}} = \sum_{\mathbf{k} \in \mathcal{K}} \left\lvert S(\mathbf{k}) - S^{\star}(\mathbf{k}) \right\rvert^2 w(\mathbf{k})
```

**空间变化频率预算（本文推广）**

```math
M(\mathbf{x}_n) = M_0 \cdot \rho(\mathbf{x}_n),
\qquad
\mathcal{L}_{\text{budget}} = \sum_{n=1}^{N} \sum_{j=1}^{M(\mathbf{x}_n)} w_{n,j} \, \Phi_j
```

即每个点按其局部密度 $\rho$ 缩放受约束的模态数量，从而在密度变化区域保持一致的视觉质量。

---

## 代码片段

论文未提供公开代码仓库。以下为基于论文方法描述还原的**stealthy 势能梯度下降**核心流程伪代码：

```python
import torch

def stealthy_potential_loss(x, k_vectors, weights):
    """x: [N, d] 点位置; k_vectors: [K, d] 待约束傅里叶模态; weights: [K] 权重"""
    # 结构因子 S(k) = |sum_n exp(-i k . x_n)|^2 / N
    phase = torch.einsum('kd,nd->kn', k_vectors, x)      # [K, N]
    amp = torch.exp(1j * phase).sum(dim=1) / x.shape[0]   # [K]
    S = (amp.real ** 2 + amp.imag ** 2)                  # [K]
    return (weights * S).sum()

def generate_blue_noise(N, d, dim, steps=5000, lr=1e-3, seed=0):
    """Stealthy 势能基态 -> 蓝噪声点集; 朴素梯度下降迭代至收敛, 无需早停"""
    torch.manual_seed(seed)
    x = torch.rand(N, d, dtype=torch.float64) * dim
    x.requires_grad_(True)
    k_vectors = sample_fourier_modes(K, d, dim)           # 极小但非零的模态
    weights = build_stealthy_weights(k_vectors)           # stealthy 权重: 只惩罚极小非零模态
    opt = torch.optim.Adam([x], lr=lr)
    for _ in range(steps):
        opt.zero_grad()
        loss = stealthy_potential_loss(x, k_vectors, weights)
        loss.backward()
        opt.step()
    return x.detach()   # 收敛即最优, 无需 early stopping
```

**多类蓝噪声（点集并集上的组合损失）**

```python
def multi_class_loss(classes, k_vectors, weights):
    """classes: [C, N_c, d] 各类的点集; 在并集上组合 stealthy 损失"""
    total = 0.0
    for k in k_vectors:
        # 各类分别在自身类内约束, 类别间通过并集密度关联
        for c in classes:
            amp = torch.exp(1j * (k * c).sum(-1)).sum() / c.shape[0]
            total = total + weights[k] * (amp.real ** 2 + amp.imag ** 2)
    return total
```

---

## 实验结论

- **数据集**: 合成点集（二维/三维及非欧流形）、RGL 材质库相关的采样场景、点画（stippling）渲染任务；参照对比为经典蓝噪声（力松弛 / repulsion-based）生成方法与其它低差异序列方法
- **基线**:
  - 经典蓝噪声点集生成（力松弛、repulsion-based）
  - 其它低差异（low-discrepancy）序列，如 Sobol'、Owen-scrambled 序列
  - 先前超均匀点集生成方法（stealthy hyperuniform 构造）
- **结果**:
  - **饱和谱隙上限**：优化得到的点集达到给定点数下抑制低频能量的**理论最优**，在频谱判据上优于经典力松弛方法
  - **无需早停**：朴素梯度下降迭代至收敛即得到无序基态；相比力松弛方法省去早停时机的调参，且**不会结晶化**
  - **Pareto 前沿**：键取向序参量给出均匀性–无序性的实空间刻画，与标准频谱视图互为补充
  - **任意谱目标**：损失可匹配任意目标谱，不局限于低频抑制
  - **空间变化频率预算**：任意密度下的点画保持一致视觉质量，**无结晶伪影**
  - **多类蓝噪声**：支持运行时可调的可变密度采样
  - **纹理存储**：施加重投影约束后点集可作为纹理存储，利于 GPU 端快速采样与复用
  - 论文发表于 SIGGRAPH Asia 2026，ACM TOG 45(6)，共 22 页

---

## 局限性

> 论文摘要未列出显式的 Limitations 章节，以下为基于方法特征与可获取信息的客观推断（标注为「推断」）。

1. （推断）**优化成本**：stealthy 势能的梯度下降需要 $O(KN)$ 级别的复指数求和，随点数 $N$ 与模态数 $K$ 线性增长；大规模点集（如百万级）需要 GPU 分块并行与解析梯度实现。
2. （推断）**模态集合的选取**：stealthy 权重的构造依赖「哪些模态算 stealthy」的人工设定，该离散化选择本身会影响结果质量，目前无自动选取机制。
3. （推断）**非欧流形扩展的代价**：流形上的傅里叶模态需用流形谐波基替换欧氏模态，实现复杂度与理论保证均需额外验证。
4. （推断）**重投影约束引入的畸变**：为使点集可作为纹理存储而施加的重投影约束会轻微偏离原始优化目标，两者的折中权重需调参。
5. （推断）**与经典方法的定量对比有限**：由于蓝噪声质量传统上用「人眼感知排名」评估，自动化评测指标（如结构因子面积、谱隙距离）与感知质量的对应关系本身仍在发展中。

---

## 相关工作

- [[蓝噪声采样]] — 概念笔记
- [[重要性采样]] — 概念笔记
- [[超均匀点集]] — 概念笔记
- [[2026-12-27-DarkClustersRT-Differentiable-Path-Tracing-Galaxy-Clusters]] — 路径追踪中的采样与解析梯度
- [[2026-12-23-Joint-Sampling-Grouping-Blue-Noise-Ambient-Occlusion]] — 蓝噪声在 AO 采样中的应用
- [[2025-05-Virtualized-3D-Gaussians]] — 采样驱动的表示方法
- [[2026-12-26-ReSTIR-DI-Online-Calibrated-Visibility-Verification]] — 可见性重要性采样
- [[Fast Generation of Spectrally-Shaped Disorder]] — 频谱整形无序生成的先导工作
- [[Blue Noise through Optimal Transport]] — 通过最优传输生成蓝噪声的经典路线
- [[Multi-class blue noise sampling]] — 多类蓝噪声的先前工作

---

## 实现建议

- **实现难度**: 中
  - 算法本身是标准梯度下降 + 傅里叶求和，**无需新 GPU 特性**；但需要 **解析梯度**（复指数求和的梯度形式）才能在可接受时间内跑大规模点集。
  - 难点三处：(a) 模态集合 $w(\mathbf{k})$ 的构造与离散化；(b) 空间变化频率预算下 $M(\mathbf{x}_n)$ 随位置变化带来的**变长约束集**，需按最大模态数分配后掩码；(c) 非欧流形上用流形谐波基替换欧氏傅里叶模态。
  - 建议实现：PyTorch / JAX 复数张量求和 + 分块（chunked）计算以控制显存；梯度自动微分即可（但需注意复数求导的稳定性）。
- **预期性能**:
  - 小中规模（$N \sim 10^3$–$10^5$，$K \sim 10^3$）单卡可跑，秒级到分钟级。
  - 大规模点集建议 **GPU 分块 + 多卡并行**；论文强调「朴素梯度下降」意味着**迭代次数可放开**，总耗时取决于收敛速度而非早停调优。
  - 相较经典力松弛法：省去早停调参，且**质量达到谱隙上限**（理论最优），是一次「调参成本 → 迭代成本」的转移。
- **适用场景**:
  1. **蓝噪声纹理/查找表生成**（离线一次生成 → 运行时快速复用）——重投影约束使其可作为纹理存储，是最直接的工程价值。
  2. **多类蓝噪声 + 运行时可变密度采样** —— 点画（stippling）、动画中的采样密度调制（如按屏幕空间密度或距离衰减调整采样预算）。
  3. **任意频谱目标匹配** —— 需要人为设计谱形（如抑制特定方向的各向异性频谱）时的通用工具。
  4. **蒙特卡洛渲染的采样分布设计** —— 更优的蓝噪声可降低方差，尤其对需要低频抑制的场景（如间接光照、软阴影）。
- **落地建议（传递给墨鱼丸）**:
  - **优先落地「纹理存储蓝噪声」这一条**：离线生成 + 重投影约束 + 存为纹理，运行时零成本 —— 收益明确、风险最低。
  - 与 [[2026-12-23-Joint-Sampling-Grouping-Blue-Noise-Ambient-Occlusion]] 同属蓝噪声方向，可统一到一套采样基础设施上。
  - **多类蓝噪声**与运行时可变密度采样是最具差异化价值的能力：单一蓝噪声纹理只能固定密度，多类方案支持按需调度密度。
  - 实现时**务必实现解析梯度**并做分块，否则点数上十万即不可用。
  - 空间变化频率预算的变长约束集实现，建议按最大模态数对齐 + 掩码，或按密度分桶成若干固定预算档位（工程上更简单且视觉差异小）。
