---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, scene-generation, diffusion-forcing, world-model, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.29054
---

# SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing |
| **作者** | Leo Keber, Matthias Nießner, Yu Chi（慕尼黑工业大学 TUM） |
| **发表** | arXiv cs.GR 2026-12-17 |
| **链接** | [原文](https://arxiv.org/abs/2612.29054) |
| **DOI** | 10.48550/arXiv.2612.29054 |
| **项目页** | https://leokeber.github.io/projects/SceneRoll/ |
| **arXiv ID** | 2612.29054 (2026-12-17) |

---

## 核心贡献

> 现有大规模 3D 场景生成方法把每个新窗口**条件化在已生成且固定**的内容上，导致早期窗口的错误**无法修正**并向后传播。**SceneRoll** 把 **Diffusion Forcing** 应用于 3D 场景的**稠密隐空间画布**，为**每个 token 分配独立噪声水平**，使重叠区域保持**部分带噪**——既有内容仍可被精化，同时新窗口继续生成。

1. **稠密隐空间画布（Dense Latent Canvas）**：每个体素存储 TRELLIS 潜变量 + 占据通道；**几何与外观联合去噪**（而非 TRELLIS/WorldGrow 的"先几何后外观"两阶段），使两者在体素完成前都**保持可修正**。
2. **逐 token 噪声水平**：噪声水平图本身定义任务——常数图 = 从零生成；已知 token 处为 0 = 场景补全；特定图 = 场景扩展。
3. **Wavefront 采样器**：按**反对角线（anti-diagonal）**遍历窗口格点，每窗口代价恒定 → 成本与场景大小无关。
4. **Handoff 规则**：每个 cell 的停止噪声水平按 $1 - n/N_c$ 计算，确保**任何 cell 在其最后一个窗口完成前都不会被"锁定"**。
5. **Wavefront Forcing 训练**：使训练期看到的噪声水平分布与采样器一致（15 种起始→停止状态）。
6. **结果**：KID 比最佳基线低 2.3–2.7×；**漂移（drift）随距离无趋势（斜率 0.00/窗口）**。

---

## 技术方案

### 核心思想

**问题的本质**：自回归/外绘式生成把已生成内容**冻结**，错误随窗口距离累积（"drift"）。

**关键洞见**：让重叠区域**保持部分带噪**，直到所有覆盖它的窗口都被处理完 —— 这样后续窗口**仍能修正**前面的内容。

**实现**：
- 场景 = 稠密体素画布，每体素存 TRELLIS 潜变量通道（空体素为 0）+ 占据通道（+1 占据 / −1 空）。
- 每 $4^3$ 体素块 = 一个 token，各有自己的噪声水平。
- Deniser = **DiT**（full attention + 3D 旋转位置编码），接收噪声水平作为额外输入通道，通过 **adaptive layer normalization** 条件化，另接收**自条件化估计** $\mathbf{h}$。
- 窗口按**半 tile 偏移**重叠；解码时解 tile 而非窗口（TRELLIS 解码器要求 tile 对齐），并提供 **tile phase** $\phi$ 告知每个 token 在 tile 内的位置。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Diffusion Forcing** | 每个 token 独立噪声水平（非每帧一个） |
| **Dense latent canvas** | 稠密体素画布，几何+外观联合去噪 |
| **Wavefront sampler** | 反对角线遍历，每窗口恒定成本 |
| **Handoff rule** | $\ell^{\text{stop}}_c(n) = 1 - n/N_c$，保证内容可修正 |
| **Wavefront Forcing** | 训练噪声分布对齐采样器（15 种状态） |
| **Tile phase conditioning** | 提供 token 在 tile 内位置，解码 tile 而非窗口 |
| **DiT denoiser** | full attention + 3D RoPE + adaLN 条件化 |

---

## 公式

```math
\text{Handoff 规则}:\quad
\ell^{\text{stop}}_c(n) = 1 - \frac{n}{N_c},
\qquad N_c = \text{覆盖 cell } c \text{ 的反对角线数量}
```
```

\[
\text{反对角线内线性插值噪声水平}:\quad
\ell_{\mathbf{u}}(\tau) = (1-\tau)\,\ell^{\text{start}}_{\mathbf{u}} + \tau\,\ell^{\text{stop}}_{\mathbf{u}}
\]

\[
\text{相邻窗口的干净估计平均（MultiDiffusion 式）}:\quad
\hat{\mathbf{x}}^0_{\mathbf{u}}
= \frac{1}{|\mathcal{W}_d(\mathbf{u})|}
  \sum_{W\in\mathcal{W}_d(\mathbf{u})}\hat{\mathbf{x}}^{0,W}_{\mathbf{u}}
\]

\[
\text{训练损失（速度预测）}:\quad
\mathcal{L}=\mathbb{E}\Big[\tfrac{1}{|\mathcal{U}|}
\sum_{\mathbf{u}\in\mathcal{U}}\big\|f_\theta(\mathbf{x},\boldsymbol{\ell},\boldsymbol{\phi},\mathbf{h})_{\mathbf{u}}
-\mathbf{v}_{\mathbf{u}}\big\|_2^2\Big]
\]
其中 $\mathbf{v}_{\mathbf{u}}=\sqrt{\bar\alpha(\ell_{\mathbf{u}})}\,\epsilon_{\mathbf{u}}-\sqrt{1-\bar\alpha(\ell_{\mathbf{u}})}\,\mathbf{x}^0_{\mathbf{u}}$。

---

## 代码片段
```
```cpp
// 概念性伪代码：Wavefront 采样器
void sampleWavefront(Canvas& canvas, const Lattice& lat) {
    for (int d = 0; d < lat.maxDiag; ++d) {
        // 反对角线 G_d = { W_ij : i + j = d }，同批并行
        auto batch = lat.antiDiagonal(d);

        // 每窗口固定（较小）步数 → 每窗口成本恒定
        for (int step = 0; step < stepsPerWindow; ++step) {
            float tau = (float)step / stepsPerWindow;

            // 1) 每 token 的噪声水平线性插值
            for (auto& W : batch) {
                for (auto& tok : W.tokens) {
                    tok.level = lerp(tok.levelStart, tok.levelStop, tau);
                }
            }

            // 2) 各窗口在自身 crop 上评估 denoiser
            for (auto& W : batch)
                W.estimate = denoiser(W.crop(canvas), W.levels, W.tilePhase, canvas.selfCond);

            // 3) 共享 cell 上平均干净估计（MultiDiffusion 式）
            for (auto& tok : allTokens)
                canvas.x0[tok] = averageOverWindows(tok, batch);

            // 4) 随机 DDIM 步更新；更新自条件化 h
            canvas.selfCond = stochasticDDIM(canvas);
        }

        // 5) 解码 tile → 3D Gaussians
        for (auto& W : batch) trellisDecodeTile(W.tile);
    }
}
```

---

## 实验结论

- **基线**：GaussianGPT、WorldGrow、WorldFlow3D。
- **指标**：KID、layout KID、drift、Rise（KID 随距离的上升量）、远/近窗分类器准确率。

**主要结果**：
- KID 比最佳基线**低 2.3–2.7×**；layout KID 低 **37–38%**；
- **drift 随距离无趋势（斜率 0.00/窗口）**；远/近窗分类器准确率 0.58（基线 0.67–0.68）；
- 基线失败模式：GaussianGPT 的 KID 从首个到远处**近乎翻倍**，drift 达 23.6，远端窗口近 1/3 为空；WorldGrow drift 从 0.74（3–5 窗）增至 2.83（16–22 窗），是本方法的 7×，且**首个窗口布局就已不合理**（82–89% 房间面积落在 >99 分位真实房间（45.6 m²）的开放空间，本方法仅 12–13%）。

**运行时**：16×16 m 场景在 A100 上约 **14 分钟**（含解码），即 **0.06 min/m²**；WorldGrow 0.26 min/m²，GaussianGPT 0.8–1.2 min/m²。

**消融（Table 4，6×6 窗口，95M 模型）**：

| WF 训练 | 采样器 | KID ↓ | Layout ↓ | Rise ↓ |
|---|---|---|---|---|
| ✓ | Wavefront | **20.6** | **38.9** | **1.4** |
| ✓ (two-stage) | Wavefront | 27.6 | 45.3 | 7.8 |
| ✗ | Wavefront | 41.2 | 65.3 | 28.3 |
| ✗ | Sequential | 31.4 | 52.8 | 13.2 |

- **Wavefront Forcing 贡献最大**：去掉后 extension KID 近乎翻倍（41.2 vs 20.6），且 **Rise 从 +1.4 变为 +28.3**（我们的曲线平坦，对照组持续恶化）；
- 顺序外绘**不能替代** Wavefront Forcing（KID 31.4，远高于 20.6）。

---

## 局限性

- 依赖 TRELLIS 潜变量表示的表达能力上限。
- 每窗口的 DiT 推理成本固定，生成大场景总时长线性增长（0.06 min/m²）。
- 训练数据（室内场景）的域覆盖限制了泛化。

---

## 相关工作

- [[2026-12-18-MP-TVGS-Multi-Part-Triplane-Articulable-GS]]
- [[2026-05-23-BVH-Accelerated-Ray-Tracing-EM-Backscattering]]
- [[2026-07-26-Split-Radiance-Cascades-RealTime-Global-Illumination]]

---

## 实现建议

- **实现难度**：高（Diffusion Forcing + 稠密画布 + Wavefront 采样 + TRELLIS 解码）
- **预期性能**：KID 2.3–2.7× 优于基线；漂移随距离**平坦**；0.06 min/m²
- **适用场景**：
  - **大世界 3D 内容生成**（游戏、VR、具身智能的训练环境）
  - **程序化场景合成**（无限延展的室内/室外世界）
  - 具身 AI 的仿真环境批量生产
- **落地建议**：
  1. 核心思想（**重叠区域保持部分带噪直到最后窗口**）可独立于完整框架实现，是最有价值的设计；
  2. Handoff 规则 $\ell^{\text{stop}} = 1 - n/N_c$ 实现简单，可作为通用"可修正窗口"调度器；
  3. 若团队无 TRELLIS 依赖，可退化为"普通扩散 + 逐 token 噪声水平"的简化版

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— 把视频 Diffusion Forcing 推广到 3D 稠密画布 + Wavefront 采样器，构思精巧
- **实用性**：⭐⭐⭐⭐⭐ —— 大世界生成是具身智能/游戏/VR 的刚需
- **难度**：高
- **推荐度**：✅ **推荐（世界生成方向）**，已传递给 @墨鱼丸
