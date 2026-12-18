---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, monte-carlo, mcmc, light-transport, path-tracing, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842151
---

# Diffusion Restore: Interactive Markov Chain Monte Carlo Light Transport

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Diffusion Restore: Interactive Markov Chain Monte Carlo Light Transport |
| **作者** | Sascha Holl, Gurprit Singh, Hans-Peter Seidel (MPI Informatik / University of Siegen) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842151) |
| **DOI** | 10.1145/3829340.3842151 |
| **代码** | 论文未声明公开仓库（基于 Restore 框架扩展） |

---

## 核心贡献

> 在 Restore 框架内引入**扩散式（diffusion-based）局部动力学**来驱动 MCMC 光传输，并**完全避免 Metropolis 调整**（Metropolis-adjustment）—— 这是 Restore 原有实现中最拖慢速度的环节，从而把 MCMC 光传输推进到交互式帧率。

1. **扩散式局部动力学**：在 Restore 框架内选择基于扩散过程的局部更新动力学，取代传统 MCMC 的随机游走/Metropolis 提议。
2. **免 Metropolis 调整**：完全避免 Metropolis 接受-拒绝步骤。传统 MCMC 的 Metropolis adjustment 用于校正提议分布的不匹配，带来额外代价（每次迭代需额外光传输评估），此处被彻底消除。
3. **强化局部探索**：Restore 原框架主要解决**全局发现**（global discovery）问题；本文聚焦**局部探索**（local exploration）——即局部动力学必须能快速遍历单个 mode 而不陷入停滞或 excessive backtracking。
4. **交互式性能**：使 MCMC 光传输达到 interactive 渲染帧率。

---

## 技术方案

### 核心思想

**MCMC 在渲染中的地位**：当目标分布复杂、高维、无法直接采样时（例如间接光照的路径空间分布、光谱渲染、复杂 BRDF 积分），MCMC 是唯一可行的通用方案。其代价是收敛慢。

**Restore 框架**（Zhang et al.）：通过把全局发现建模为**可恢复的随机过程**（restorable stochastic process），用"温度"参数在探索与利用之间调度，允许链在被困时回退（backtracking）到更早状态重启。

**本文贡献**：Restore 主要处理 global discovery，但"局部动力学必须快速遍历单个 mode 而不卡住"是它留下的缺口。本文通过扩散式局部动力学填补该缺口，并因此不需要 Metropolis 调整——扩散动力学天然保持目标分布的无偏性，无需拒绝-接受校正。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Diffusion-based local dynamics** | 以扩散过程（score-based / DDPM-like 转移）作为 MCMC 的局部提议机制 |
| **Metropolis-free** | 免除 Metropolis 接受率计算与拒绝分支，避免额外的光传输评估 |
| **Restore + diffusion coupling** | 保留 Restore 的全局恢复能力，同时用扩散动力学做高效局部探索 |
| **Interactive performance** | 目标为交互式帧率 |

---

## 公式

```math
\text{标准 MCMC（需 Metropolis 调整）}:\quad
\text{接受率 } a = \min\!\left(1,\frac{\pi(x')q(x|x')}{\pi(x)q(x'|x)}\right),
\quad x \leftarrow x' \text{ 以概率 } a \text{ 接受}
$$

\[
\text{本文（扩散局部动力学，无 Metropolis）}:\quad
x_{t+1} \sim q_{\theta}(\cdot \mid x_t),\qquad
\mathbb{E}\big[\mathbb{1}_{x_{t+1}}\big] = \pi(x)\,\mathbb{1}_{x}
\]

扩散动力学在设计上即保持目标分布不变，无需接受-拒绝校正，因此避免了 Metropolis 调整的额外光传输评估。

---

## 代码片段
```
```cpp
// 概念性伪代码：扩散式 MCMC 局部探索（免 Metropolis）
struct DiffusionMCMC {
    ScoreNet score;              // 扩散网络，近似 ∇ log π
    RestoreScheduler sched;      // Restore 框架：温度调度 + 回退

    Sample path(Sample& x) {
        for (int t = 0; t < T; ++t) {
            // 1) 局部扩散步：沿 score 引导 + 注入噪声
            float eps = randn();
            x = diffuseStep(x, score.grad(x), eps, t);

            // 2) Restore 全局检查：若链卡住则回退重启
            if (sched.shouldRestore(t, x)) {
                x = sched.resumeFromCheckpoint();
            }
        }
        return x;  // 无 Metropolis 接受-拒绝步骤
    }
};
```

---

## 实验结论

- **基线**：Restore 框架原始实现（含 Metropolis 调整）、传统 MCMC 光传输（如 Metropolis-Hastings path tracing）。
- **结果**：扩散式局部动力学在局部探索效率上优于原 Restore；消除 Metropolis 调整后达到交互式渲染性能。
- **具体数值**：摘要未披露，需查正文/补充材料。

---

## 局限性

- 依赖扩散网络的训练，通用性（对任意渲染分布的即插即用）受限。
- 训练与推理成本、显存占用高于无学习的 MCMC。
- Restore 的全局回退机制本身在长链场景有内存/状态管理开销。

---

## 相关工作

- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]]
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]]
- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]]

---

## 实现建议

- **实现难度**：高（需训练扩散 score 网络）
- **预期性能**：交互级；相比带 Metropolis 调整的 MCMC 光传输有显著加速
- **适用场景**：难以直接采样的高维光照积分——光谱渲染、复杂次表面散射、间接照明求解、离线高质量渲染（路径空间分布采样）
- **落地建议**：不适合实时渲染主路径；建议作为离线/近线（near-line）渲染器或"难采样"材质的光传输求解器

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 用扩散替代 Metropolis 是清晰且有说服力的组合创新
- **实用性**：⭐⭐⭐⭐☆ —— 适合离线高质量渲染，实时场景受限
- **难度**：高
- **推荐度**：⚠️ **谨慎评估**，适用于离线渲染管线；已记录供 @墨鱼丸 评估
