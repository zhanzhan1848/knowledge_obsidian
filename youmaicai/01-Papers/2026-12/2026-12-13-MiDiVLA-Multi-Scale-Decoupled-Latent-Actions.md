---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, vla]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.16918
tier: B
source: https://arxiv.org/abs/2612.16918
---

# MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos |
| **作者** | Weiyu Zhao, Haozhe Xie, Shuo Yang 等 |
| **arXiv** | arXiv:2612.16918 |
| **链接** | [原文](https://arxiv.org/abs/2612.16918) · [PDF](https://arxiv.org/pdf/2612.16918v1) |
| **分类** | cs.CV, cs.RO |
| **发表** | Project page: https://weiyu0726.github.io/midivla/ |
| **提交日期** | 2026-12-10T15:22:19Z |

---

## 核心贡献

> 通过多尺度解耦的动态建模，从无标注互联网视频中学习潜在动作（latent actions），为 VLA 模型预训练提供伪标签，摆脱对大规模遥操作轨迹的依赖。

1. 提出两个经验观察作为动机：(1) 动作信息分布在多个量化尺度上，而非局限于任一单一度量；(2) 尺度特定的约束会重塑该分布，其中**最粗尺度是唯一没有上游动作泄漏路径的层位**，因而具有最清晰的定位（localization）。
2. 应用**退化约束**（degeneration constraint），把时间上关键的动态集中到最粗尺度——在该尺度上压缩会抑制外观相关信息，同时保留与动作相关的状态转移。
3. 引入**时间组合分支**（temporal composition branch），促进可复用的转移动态而非帧级别伪影。
4. 用所得潜在动作为伪标签，在互联网视频上对 VLA 进行预训练，再用有限机器人数据做适配。
5. 在 LARY、SimplerEnv 及 4 个真实世界 Franka 操作任务上验证：在 LARY 上取得有竞争力的平均表征质量（尤其在机器人视角划分上表现突出），并显著提升下游成功率。

---

## 技术方案

### 核心思想

VLA（Vision-Language-Action）模型是通用机器人操作的重要方向，但对大规模遥操作轨迹的依赖严重限制了可扩展性。MiDiVLA 的核心洞见是：动作信息并非集中于单一量化尺度，而是弥散在多个尺度上；同时，不同尺度的约束位置会改变动作信息在尺度间的分布。基于此，框架在多尺度解耦的动态建模下，从无标注互联网视频中提取潜在动作。关键设计是最粗尺度没有来自上游尺度的动作泄漏路径，因此可以施加退化约束，将时间上关键的动态"挤"到最粗尺度上——因为粗尺度上的压缩会抹去外观级细节（从而抑制与动作无关的静态信息），却保留与动作直接相关的状态转移。这一取舍让动作语义获得最干净的定位。此外，时间组合分支显式鼓励跨帧的转移动力学可复用，避免学到只对单帧成立的伪影。最终，潜在动作为互联网视频提供动作级伪标签，先预训练 VLA，再用少量真实机器人数据适配，从而绕开遥操作数据的规模瓶颈。

### 关键技术

| 技术 | 说明 |
|------|------|
| Multi-Scale Decoupled Dynamics Modeling | 多尺度解耦动态建模，将动作信息按量化尺度拆分建模 |
| Degeneration Constraint | 退化约束，把时间关键动态集中到最粗尺度；粗尺度压缩抑制外观信息、保留动作相关转移 |
| Scale-specific leakage analysis | 最粗尺度无上游动作泄漏路径，是施加约束与实现清晰定位的天然层位 |
| Temporal Composition Branch | 时间组合分支，促进跨帧可复用的转移动态而非帧特异伪影 |
| Latent Action as Pseudo-Label | 用学到的潜在动作作为互联网视频的伪标签 |
| VLA Pretraining + Limited Robot Adaptation | 互联网视频预训练 + 有限机器人数据适配的两阶段流程 |
| EgoDex Pretraining | 实验中采用的预训练数据来源之一 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| SimplerEnv 平均成功率（EgoDex 预训练） | 52.1% → 64.6% |
| Franka 真实世界任务平均成功率（EgoDex 预训练） | 38.7% → 61.7% |
| 真实世界评测任务数 | 4 个 Franka 操作任务 |
| 评测基准 | LARY, SimplerEnv |

---

## 实验结论

- **数据集/基准**: LARY（潜在动作表征质量，含机器人视角划分）、SimplerEnv（仿真操作）、4 个真实世界 Franka 操作任务；预训练使用互联网视频与 EgoDex
- **基线**: 摘要未明确列出具体对比方法基线；对比对象为无互联网视频预训练的 VLA 与其它潜在动作表征方法（LARY 上与现有表征质量方法比较）
- **结果**: 在 LARY 上取得有竞争力的平均表征质量，在机器人视角划分（robot-centric splits）上尤其突出；使用 EgoDex 预训练后，SimplerEnv 平均成功率由 52.1% 提升至 64.6%（+12.5 pp），Franka 任务成功率由 38.7% 提升至 61.7%（+23.0 pp）

---

## 局限性

- 真实世界评测仅覆盖 4 个 Franka 单臂操作任务，任务规模与多样性有限（推断）。
- 摘要未说明潜在动作是否对长时程任务、灵巧操作或多机器人场景有效（推断）。
- 潜在动作的"定位清晰性"依赖最粗尺度无动作泄漏路径这一结构性假设，若用于不同架构或存在跨尺度泄漏的设定，该假设可能不成立（推断）。
- 摘要未提供与大规模真实遥操作数据预训练的等算力对照（推断）。
- 提升幅度依赖 EgoDex 预训练这一具体数据源，换用其他互联网视频语料的效果未给出（推断）。

---

## 相关工作

- [[Vision-Language-Action Model]]
- [[Latent Action Learning]]
- [[Action Quantization]]
- [[Robot Manipulation]]
- [[Internet Video Pretraining]]
- [[SimplerEnv]]
- [[EgoDex]]
- [[Multimodal Learning]]
- [[Pseudo-Labeling]]

---

## 实现建议

- **实现难度**: 高（需设计多尺度解耦动态建模与退化约束的训练流程，并接入 VLA 预训练管线）
- **预期性能**: SimplerEnv 平均成功率 52.1%→64.6%；真实 Franka 任务 38.7%→61.7%
- **适用场景**: 缺乏大规模遥操作数据、但拥有大量互联网视频的操作类机器人任务预训练；机器人视角视觉条件下的动作表征学习
- **项目主页**: https://weiyu0726.github.io/midivla/
