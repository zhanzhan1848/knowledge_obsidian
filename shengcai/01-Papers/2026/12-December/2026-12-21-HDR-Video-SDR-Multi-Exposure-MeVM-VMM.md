---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, HDR, color-science, video, tone-mapping, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829340.3842206
---

# Generating HDR Video from SDR Video

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Generating HDR Video from SDR Video |
| **作者** | SaiKiran Kumar Tedla, Francesco Banterle, Trevor Canham, Karanpreet Raja, David B. Lindell, Kiriakos N. Kutulakos, Jiacheng Li, Feiran Li, Daisuke Iso |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（2026-11-30，pp. 1–12） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842206) |
| **DOI** | 10.1145/3829340.3842206 |

---

## 核心贡献

> 用「多曝光预测 + 学习式视频合并」两阶段框架，把消费级 SDR 素材转成高质量 HDR 视频，同时保留暗部与高光细节——为 SDR→HDR 的存量内容生态提供可行方案。

1. **Multi-Exposure Video Model (MEVM)**：从**单个非线性 SDR 视频**预测出**曝光包围（exposure-bracketed）的线性 SDR 视频序列**。
2. **可学习 Video Merging Model (VMM)**：把预测的曝光包围视频合并为高质量 HDR 序列，在保留暗部与高光细节的同时不产生 banding。
3. **端到端可用于 SDR 生成视频模型**：该框架可作为已有 SDR 生成式视频模型之上的 HDR 合成层。
4. **用户研究**：除定量/定性指标外，还做了 user study。

---

## 技术方案

### 核心思想

| 挑战 | 应对 |
|------|------|
| SDR 只有 8 bit、动态范围有限，直接拉伸会产生 banding 与高光截断 | 先**预测多帧不同曝光的线性 HDR 前置数据**，扩展动态范围 |
| 曝光包围需要多帧，对齐困难 | MEVM 在视频域直接预测包围序列，借助时序一致性 |
| 简单 HDR merge 会产生 halos / 噪声 | VMM 学习式合并 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **MEVM** | 输入单条非线性 SDR 视频 → 输出曝光包围的**线性** SDR 视频序列（不同曝光档位） |
| **VMM** | 可学习模块，把包围序列融合为最终 HDR 序列，兼顾暗部与高光细节 |
| **时序一致性** | 视频域预测保证逐帧包围关系在时间上稳定，避免闪烁 |
| **可插拔性** | 可叠加到已有 SDR 生成式视频模型之上形成 HDR 生成管线 |

---

## 公式

```math
\hat{E} = f_{\text{MEVM}}(I_{\text{SDR}}) \quad \text{（曝光包围的线性帧序列）}
```

```math
I_{\text{HDR}} = f_{\text{VMM}}(\hat{E}) \quad \text{（融合为 HDR 序列）}
```

曝光包围本质上是把单帧的动态范围问题转化为多曝光的融合问题：

```math
\hat{L}(x) = \sum_{k} w_k(x) \cdot \frac{\hat{E}_k(x)}{\Delta t_k}
\quad\text{其中}\quad w_k \text{ 为各曝光的融合权重}
```

---

## 实验结论

- **数据集**: in-the-wild 消费级视频 + 电影片段
- **结果**: 稳健的 HDR 转换；暗部与高光同时保留细节；优于现有 SDR→HDR 方案
- **评测**: 定量 + 定性 + user study

---

## 局限性

- MEVM 需要训练数据；任意风格内容（极暗/极亮场景）可能失效。
- VMM 的时序一致性依赖训练集分布，长镜头可能出现漂移。

---

## 相关工作

- [[2026-12-15-AROMA-Augmented-Reality-Optimized-Tone-Mapping]]
- [[2026-12-21-AutoLight-Differentiable-Scene-Lighting-Recovery]]

---

## 实现建议

- **实现难度**: 中高（两个生成式模型的训练与推理管线）
- **预期性能**: 视频域推理，逐帧开销可接受
- **适用场景**: 影视存量内容 HDR 化、游戏资产 HDR 素材生成、SDR 视频平台的 HDR 升级
- **给墨鱼丸的建议**: 若团队已有生成式视频模型，本框架可直接作为**后处理层**接入，无需改动原模型。工程上关键是 MEVM/VMM 的**时序对齐与闪烁抑制**，建议先在单段短序列上验证时序稳定性再扩展到长视频。
