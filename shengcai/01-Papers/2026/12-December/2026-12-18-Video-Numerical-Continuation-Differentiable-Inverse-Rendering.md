---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, inverse-rendering, differentiable-rendering, optimization, video-diffusion, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842219
---

# Video Numerical Continuation for Differentiable Inverse Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Video Numerical Continuation for Differentiable Inverse Rendering |
| **作者** | Haolin Lu, Ishit Mehta, Haodong Li, Yu Fu, Tzu-Mao Li, Ravi Ramamoorthi（University of Southern California / Adobe Research / Google Research） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842219) |
| **DOI** | 10.1145/3829340.3842219 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 可微渲染虽支持基于梯度的场景参数恢复，但常被**高度非凸性**与**糟糕的局部极小**所困。本文提出一种实用方法：利用**基础视频模型（foundation video models）**的先验，绕开这些困难。给定初始图与目标图，**合成一条平滑的视频轨迹**，并沿其帧**序贯优化**场景参数。

1. **数值延拓（Numerical Continuation）思想**：把困难的目标函数**逐步变形**成一系列容易的问题，参数沿着**可解的路径**被引导，从而逃离卡住标准方法的局部极小。
2. **视频扩散模型作为先验**：从初始图到目标图的**平滑插值视频**提供"参数应该如何变化"的强先验。
3. **序贯优化**：沿视频帧逐帧优化场景参数，形成**渐进演化的目标**。
4. **广泛适用**：6D 位姿估计、光照与 **PBR 材质恢复**、几何优化、骨骼优化——均能从糟糕初始化收敛到全局最优。

---

## 技术方案

### 核心思想

**问题**：可微渲染的损失函数高度非凸，标准梯度下降从随机/糟糕初始化出发会陷入局部极小。

**经典解法——同伦（homotopy）/数值延拓**：构造一族目标函数 $F_t$，$t\in[0,1]$，从易解的 $F_0$ 连续变形到目标 $F_1$，逐级求解，参数路径自然被引导。

**本文的创新**：用**视频扩散模型生成 $F_t$ 的"解轨迹"**，而非手工设计 $F_t$：

$$
\text{初始图 } I_{\text{init}} \xrightarrow{\text{视频扩散插值}} I_t \quad (t=0..T)
$$

\[
\text{序贯优化}:\quad
\theta^{(t)} = \arg\min_\theta\; \mathcal{L}\big(\mathcal{R}(\theta), I_t\big),
\qquad \theta^{(t)} \text{ 作为 } \theta^{(t+1)} \text{ 的初始化}
$$

因为每一帧的目标都**接近上一帧的解**，优化问题在每一步都是"轻微"的，从而避开拓扑障碍。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Numerical continuation** | 渐进变形目标函数，引导参数走可解路径 |
| **Video diffusion interpolation** | 视频扩散模型生成参数变化轨迹 |
| **Sequential per-frame optimization** | 沿视频帧逐帧优化 |
| **Task-agnostic** | 适用于位姿/光照/PBR 材质/几何/骨骼优化 |
| **Poor-initialization robustness** | 从糟糕初始化也能收敛到全局最优 |

---

## 公式

```math
\text{标准（困难）}:\quad
\theta^\star = \arg\min_\theta \mathcal{L}\big(\mathcal{R}(\theta), I_{\text{tgt}}\big)
\quad\text{（非凸，易陷局部极小）}
```
```

\[
\text{数值延拓（本文）}:\quad
I_0 = I_{\text{init}},\; I_T = I_{\text{tgt}},\;
\theta^{(0)} = \arg\min_\theta \mathcal{L}(\mathcal{R}(\theta), I_0)
\]

\[
\theta^{(t+1)} = \arg\min_\theta \mathcal{L}\big(\mathcal{R}(\theta), I_{t+1}\big)
\ \text{以 } \theta^{(t)} \text{ 初始化},\qquad t = 0..T-1
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：视频数值延拓逆渲染
void videoNumericalContinuation(const Image& Iinit,
                                const Image& Itgt,
                                SceneParams& params) {
    // 1) 用视频扩散模型合成初始图 -> 目标图的平滑插值轨迹
    VideoTrack track = videoDiffusionInterpolate(Iinit, Itgt, T);

    // 2) 沿轨迹逐帧序贯优化；每帧以上一帧结果为初值
    for (int t = 0; t < T; ++t) {
        Image It = track[t];
        // 目标从"困难"变为"容易"：每步只做微小修正
        optimize(params, [&](const SceneParams& p) {
            Image rendered = differentiableRender(p, camera);
            return perceptualLoss(rendered, It) + regularization(p);
        }, /*init=*/ (t == 0 ? SceneParams{} : params));
    }
    // 3) params 即为最终恢复的场景参数
}
```

---

## 实验结论

- **任务**：6D 位姿估计、光照估计、PBR 材质恢复、几何优化、骨骼优化。
- **基线**：标准可微渲染优化（梯度下降 / Adam）从相同或类似初始化出发。
- **结果**：在**标准方法失败的糟糕初始化**下，本文方法成功收敛到**全局最优**；在多个逆渲染任务上一致有效。
- **具体数值**：摘要未披露。

---

## 局限性

- 依赖视频扩散模型的生成质量与一致性；生成轨迹若不"物理正确"，可能误导优化。
- 推理成本高（T 帧 × 每帧优化）。
- 需要目标图与初始图语义可比。

---

## 相关工作

- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-04-15-NDGI_Neural_Dynamic_Global_Illumination]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：从糟糕初始化恢复全局最优——对自动化管线价值高
- **适用场景**：
  - **自动化逆渲染管线**（批量处理真实采集数据，初始化质量不可控）
  - 光照/材质估计、姿态估计的鲁棒化
  - 需要"稳态失败率低"的工业流程
- **落地建议**：
  1. 核心思想非常通用，可作为**任何非凸可微渲染优化的包装器**；
  2. 可先用简单插值（如拉普拉斯金字塔插值 / 线性 morphing）替代视频扩散做低成本验证，再升级；
  3. 建议 @墨鱼丸 评估把该方法作为现有逆渲染流程的 fallback 策略

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 用视频模型做数值延拓，跨界但合理
- **实用性**：⭐⭐⭐⭐⭐ —— 直接解决"优化不收敛"这一工程痛点
- **难度**：中
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
