---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, systems, host-offloading, training, memory]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.28181
---

# Graft: Scaling Gaussian Splatting Training through Gradient Factorization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Graft: Scaling Gaussian Splatting Training through Gradient Factorization |
| **作者** | Sungju Kim, Seongtae Bang, Minho Kim, Jeasuk Woo, Daehoon Kim |
| **发表** | arXiv 2026-12-17 (cs.LG, cs.OS) |
| **链接** | [原文](https://arxiv.org/abs/2612.28181) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.28181 |

---

## 核心贡献

> 面向**超大规模 3DGS 训练**的 host offloading 系统 **Graft**：把梯度表示与调度对齐到**稀疏 3DGS 训练的 per-primitive 依赖结构**上，把每视图外观梯度从 **48 个 FP32 降到 6 个**，并把梯度重建与 host 优化器更新融合，在**不改变优化器语义**的前提下取得 **3.27×**（vs GS-Scale）/**1.87×**（vs CLM）吞吐提升。

1. **问题量化**：外观参数占全部高斯参数的 **81%**；GS-Scale（bs=1）与 CLM（bs=8）在 28.2M 高斯场景下，GPU 在一个训练步内**空转 79.8% / 48.8%** 的时间。
2. **梯度因子化（gradient factorization）**：per-view 外观梯度从 48 → **6 个 FP32 值**——用稀疏的 per-primitive 依赖结构替代全梯度传输。
3. **梯度重建与 host 优化器更新融合**：减少 host 内存流量（关键瓶颈）。
4. **三重重叠**：host 更新与**反向计算**重叠；首次使用的外观参数**恢复**与后续**前向传播**重叠。
5. **语义保持**：无 stale update，不改变优化器语义（Adam 等的数学语义不变）。

---

## 技术方案

### 核心思想

大场景 3DGS 训练超出显存容量，主流方案（GS-Scale、CLM）把外观参数 + 优化器状态卸载到 host 内存。但朴素实现是"**全梯度传输 + 粗粒度同步**"——GPU 大部分时间在等 host。

Graft 的洞察：3DGS 训练是**稀疏**的，每个视图只触及少数高斯。与其传输全梯度，不如**按 per-primitive 依赖结构因子化梯度表示**，只传必要信息，在 host 侧重建梯度再更新。

### 关键技术

| 技术 | 说明 |
|------|------|
| 梯度因子化 | per-view 外观梯度 48 → 6 FP32；只传与本视图相关的稀疏依赖 |
| 梯度重建 ⊗ host 更新融合 | 不落盘完整梯度，直接重建并累加到优化器状态，省 host 内存带宽 |
| host 更新 ∥ 反向计算 | 重叠计算与通信，填掉 GPU 空转 |
| 外观恢复 ∥ 前向传播 | 首次访问某高斯时从 host 取回参数，与前向重叠 |
| 优化器语义不变 | 无 stale update，Adam 等语义完全保持 |
| 匹配批大小评测 | 在相同 batch size 下对比，隔离出系统收益 |

---

## 公式

```math
全梯度传输（基线）成本：
$$
T_{\text{baseline}} \approx \underbrace{T_{\text{fwd}} + T_{\text{bwd}}}_{\text{GPU compute}}
+ \underbrace{T_{\text{transfer}}}_{\text{全梯度}} + \underbrace{T_{\text{host-opt}}}_{\text{串行}}
$$

梯度因子化后的传输量：
$$
\underbrace{48\ \text{FP32}}_{\text{per-view 外观梯度}} \;\longrightarrow\; \underbrace{6\ \text{FP32}}_{\text{因子化后}}
\quad\Rightarrow\quad
T_{\text{transfer}}' \approx \frac{1}{8} T_{\text{transfer}}
$$

GPU 空转时间占比（基线实测，28.2M Gaussians）：
$$
\text{idle}_{\text{GS-Scale}} = 79.8\%\ (bs{=}1), \qquad \text{idle}_{\text{CLM}} = 48.8\%\ (bs{=}8)
$$

重叠后的时间线：
$$
\max\big(T_{\text{bwd}}, T_{\text{host-opt}}\big) + \max\big(T_{\text{fwd}}, T_{\text{restore}}\big)
\quad \text{（替代三项相加）}
$$
```

---

## 代码片段

```cpp
// 因子化的 per-view 外观梯度：48 → 6 FP32
struct FactorizedAppearanceGrad {
    float4 delta_dc;      // DC 颜色项
    float2 delta_opacity;// opacity + 缩放
    // 合计 6 个 FP32 值（而非 48）
    uint32 primIdx[2];   // 隐式索引（通过 aux 索引表间接定位）
};

// GPU 侧：只发因子化梯度 + 稀疏索引
void sendFactorizedGrad(const FactorizedAppearanceGrad& g, cudaStream_t s);

// Host 侧：重建完整梯度并直接累加进优化器状态（融合，省内存流量）
void hostUpdateFused(const FactorizedAppearanceGrad& g, AdamState& state) {
    // 1) 重建该视图的 48 值梯度（利用 per-primitive 依赖）
    // 2) 立即累加/更新 Adam 的一阶/二阶矩
    // 3) 不写回完整梯度缓冲 → 避免 host 内存往返
}

// 流水线：host 更新 ∥ 反向计算
// thread A: backward compute -> enqueue factorized grad
// thread B: recv grad -> hostUpdateFused
// 前向前：firstUseRestore() 与 forward 重叠（异步取回参数）
```

---

## 实验结论

- **数据集**: 6 个场景，最多 **39.4M Gaussians**
- **基线**: **GS-Scale**、**CLM**（均为 host offloading 的 SOTA 方案）
- **结果**: 匹配 batch size 下，几何平均吞吐提升 **3.27×**（vs GS-Scale）、**1.87×**（vs CLM）；GPU 显存占用相当；渲染质量相当；**无 stale update，优化器语义不变**

---

## 局限性

- 依赖稀疏 3DGS 训练的 per-primitive 依赖结构 → **不适用于稠密/全连接场景**
- 需要重写优化器状态管理与梯度传输路径（非即插即用）
- Host 侧更新逻辑与 CUDA kernel 强耦合，跨版本维护成本高
- 摘要未给出对不同 PCIe/PCIe5 拓扑的敏感性分析

---

## 相关工作

- [[2026-05-18-Accelerating-3D-Gaussian-Splatting-Tensor-Cores]]
- [[2026-12-20-Omega-GS-Learned-Directional-Culling]]
- [[2026-12-20-GXSplat-GPU-Accelerated-Xray-3DGS]]
- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]

---

## 实现建议

- **实现难度**: 高（系统级，需要改写训练循环 + 优化器 + 通信层）
- **预期性能**: 吞吐 1.87–3.27×；GPU 空转率显著下降（79.8% → 大幅降低）
- **适用场景**: **超大场景 3DGS 训练**（>30M Gaussians，显存不够）；城市级/无人机级场景重建；单卡训练大模型；显存受限的集群环境
