---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, gaussian-splatting, 4d, spherical-harmonics, real-time-rendering, ICLR2027, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.30011
---

# Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering |
| **作者** | Guoxi Huang 等 |
| **发表** | **ICLR 2027**（已接收）/ arXiv 2026 |
| **链接** | [原文](https://arxiv.org/abs/2612.30011) |
| **DOI** | 10.48550/arXiv.2612.30011 |
| **代码** | https://github.com/BinCVER/Flash4DGS （代码与预训练权重已开源） |
| **arXiv ID** | 2612.30011 (2026-12-18) |

---

## 核心贡献

> 用「先探针、验收益、再激活」的贪心门控策略，把 4D 球谐（4DSH）系数从"均匀全开"变成"按需稀疏激活"，在 Neural 3D Video 上 PSNR 提升 0.86 dB 的同时模型体积缩小 4.8×，渲染 1841 FPS。

1. **按需容量激活**：不从零拟合 4DSH，而是先置零候选高阶带（探针），保持当前渲染结果不变。
2. **跨观测梯度一致性**：用不同观测集上的梯度一致性产生**有界**系数更新量。
3. **双留出集验证**：更新只有在**两组互不相交、且未参与梯度构造**的采样观测上**联合**降低渲染损失时才被接受——即"具体联合更新确实改善了渲染"才激活。
4. **可复用性**：支持增量式、可验证的外观容量扩展，而非一次性全量分配。

---

## 技术方案

### 核心思想

动态场景 GS 给每个 Gaussian 分配完整的角度-时间基（4D SH）非常昂贵，而**不同 Gaussian 对渲染图像的贡献并不均等**，其方向性与时间变化需求也不同。均匀分配把存储与算力浪费在贡献小的容量上。困难在于：运动与残差幅值只是**间接线索**，且对不同 Gaussian 的更新会相互影响。

Flash4DGS 的做法是把「是否需要更高阶 4DSH 系数」变成一个**可被证伪的假设**：

```
for 每个候选 4DSH 带 b:
    1. 置零该带系数（探针，保持渲染不变）
    2. 用观测集 A 计算梯度 → 得到有界更新 Δ_b
    3. 在留出集 B ∪ C 上评估：
       若 L(B, b+Δ_b) + L(C, b+Δ_b) < L(B, b) + L(C, b)
       则接受 Δ_b（激活该带）；否则回滚
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **探针式探边** | 候选 4DSH 带初始系数为 0，保证探测阶段渲染结果不变，避免破坏已有拟合 |
| **梯度一致性门控** | 在**跨观测**梯度一致性约束下产生有界更新，防止单视角过拟合 |
| **双留出集接受准则** | 接受判据依赖未参与梯度构造的两组离散观测，保证泛化性而非训练集拟合 |
| **稀疏行激活** | 只有少数非 DC 系数行被激活，直接对应存储与计算节省 |

### 关键数值

| 指标 | 结果 |
|------|------|
| PSNR 增益（vs Uniform 4DSH，同 7k 迭代同 backbone） | **+0.86 dB** |
| 非 DC 系数行激活率 | **6.4%** |
| 模型体积 | **4.8× 更小** |
| 渲染速度 | **1841 FPS** |

---

## 公式

```math
\text{Accept}(b) \iff
\mathcal{L}\big(\mathcal{B},\, b + \Delta_b\big) + \mathcal{L}\big(\mathcal{C},\, b + \Delta_b\big)
<
\mathcal{L}\big(\mathcal{B},\, b\big) + \mathcal{L}\big(\mathcal{C},\, b\big)
```

其中 $\mathcal{B}, \mathcal{C}$ 为两组互不相交的留出观测集，且不参与 $\Delta_b$ 的梯度构造。

---

## 实验结论

- **数据集**: Neural 3D Video, MeetRoom, Technicolor light-field, VRU Basketball
- **基线**: Uniform 4DSH（均匀分配全部角度-时间基）
- **结果**: 上述 +0.86 dB / 6.4% 激活 / 4.8× 压缩 / 1841 FPS

---

## 局限性

- 依赖"探针-验证"多轮迭代，训练期额外开销未在摘要中量化。
- 双留出集分割策略对场景中样本数的分布有一定敏感性。

---

## 相关工作

- [[2026-12-21-Splat2View-Viewpoint-Utility-Field-3DGS]]
- [[2026-12-21-Clustered-PCA-SH-Compression-3DGS]]
- [[2026-12-21-Byte-Compressible-Feature-Grids-Neural-Texture-Compression]]

---

## 实现建议

- **实现难度**: 中（需要重构外观参数的优化循环，把"分配"变成"门控"）
- **预期性能**: 存储与带宽显著下降，渲染速度提升，PSNR 不降反升
- **适用场景**: 动态场景 4D GS 的存储/传输受限场景（移动端、流媒体、云渲染）
- **给墨鱼丸的建议**: 该"稀疏容量激活 + 泛化性验证"范式可迁移到其它可稀疏化的外观参数（SH 更高带、变形网格自由度），建议作为通用剪枝/稀疏化框架实现。
