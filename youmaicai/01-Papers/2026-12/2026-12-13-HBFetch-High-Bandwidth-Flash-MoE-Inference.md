---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, systems]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17137
tier: B
source: https://arxiv.org/abs/2612.17137
---

# Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU |
| **作者** | Hakam Atassi, Noa Zilberman, Amro Awad |
| **arXiv** | arXiv:2612.17137 |
| **链接** | [原文](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137v1) |
| **分类** | cs.AR |
| **发表** | 13 pages, 12 figures, 5 tables |
| **提交日期** | 2026-12-10T17:15:23Z |

---

## 核心贡献

> 提出 HBFetch：一种异构内存架构，把 MoE 模型的专家权重放在高带宽闪存（HBF）中，在每层执行前把将要激活的专家迁移到 HBM，使 GPU 核心只从 HBM 读取，从而在单 GPU 上获得 HBF 的容量与 HBM 的带宽/延迟。

1. 指出 MoE 模型所需显存最高可达当前顶级 GPU 的 **5.8 倍**，而 HBF 密度是 HBM 的 **16 倍**，但读延迟高 **100–1000 倍**、带宽更低。
2. 指出既有工作用预取（prefetching）掩盖延迟的缺陷：GPU 核心仍然暴露在 HBF 面前，因而被其降低的带宽所限制。
3. 提出 HBFetch 异构内存架构：MoE 专家存于 HBF，写密集数据（如 KV cache）保留在 HBM，并在使用前 shortly before their use 将该层选中的专家迁移到 HBM。
4. 关键机制一——**copy lists**：允许数据依赖的迁移由 GPU 自行触发（不经主机介入），同时保持 HBF 的完整带宽。
5. 关键机制二——**干扰感知内存调度**（interference-aware memory scheduling）：最小化迁移写入与 GPU 核心内存请求之间的干扰。
6. 利用的核心洞见：MoE decoder 层在执行当前层时会留下足够的 HBM 空闲带宽，用于迁移下一层的专家。

---

## 技术方案

### 核心思想

大模型的规模已经超过了服务它们的 GPU 显存容量：近期 Mixture-of-Experts 模型需要最高达顶级 GPU 5.8 倍的显存。High-Bandwidth Flash（HBF）以 16 倍于 HBM 的密度补上了这个缺口，代价是读延迟高 100–1000 倍、带宽更低。已有工作用预取来掩盖延迟，但问题在于 GPU 核心始终暴露在 HBF 面前，其执行速度仍被 HBF 的低带宽所绑定。HBFetch 的思路是把"存储位置"与"访问位置"解耦：MoE 的专家权重长期存放在高容量的 HBF 中，而写密集的数据（尤其是 key-value cache）留在 HBM；每当某一层需要访问时，硬件在"即将使用前"把该层被选中的专家迁移进 HBM。由于迁移目标在 HBM，GPU 核心只从 HBM 读取，于是同时获得 HBF 的容量和 HBM 的带宽与延迟。之所以可行，是因为 MoE decoder 层执行当前层时，HBM 中存在足够的空闲带宽可被"偷"来搬运下一层的专家。为把这份空闲带宽真正榨出来，需要两个机制：copy lists 允许 GPU 在无需主机参与的情况下发起数据依赖的迁移，并保持 HBF 的完整带宽；干扰感知内存调度则通过安排迁移写入的时序，降低其与核心内存请求之间的竞争。

### 关键技术

| 技术 | 说明 |
|------|------|
| Heterogeneous Memory Architecture (HBFetch) | HBF 存专家 + HBM 存写密集数据（KV cache）的异构内存架构 |
| Expert Prefetch-to-HBM Migration | 每层执行前将该层选中的专家迁移到 HBM，使核心只读 HBM |
| Copy Lists | 数据依赖迁移由 GPU 触发（不经主机），并维持 HBF 完整带宽 |
| Interference-Aware Memory Scheduling | 最小化迁移写入与核心内存请求的干扰 |
| Idle-Bandwidth Exploitation | 利用 MoE decoder 层执行期间 HBM 的空闲带宽搬运下一层专家 |
| Latency-Tolerant Integration | 以容量换延迟、保持 HBM 级带宽与延迟的整体设计哲学 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| MoE 模型显存需求倍数 | 最高达顶级 GPU 的 5.8× |
| HBF 相对 HBM 的密度 | 16× |
| HBF 相对 HBM 的读延迟 | 高 100–1000× |
| 单 GPU 可服务的模型规模 | 最高 5.8× 更大 |
| 解码吞吐 | 15–52 tokens/s |
| 相对后端预取（back-end prefetching）的解码吞吐提升 | 几何平均 1.21× |
| 相对朴素 copy engine 的解码吞吐提升 | 几何平均 1.17× |
| 相对经 PCIe 的专家卸载（expert offloading over PCIe）的解码吞吐提升 | 几何平均 7.96× |
| 论文篇幅 | 13 页，12 图，5 表 |

---

## 实验结论

- **数据集/基准**: 摘要未列出具体模型与数据集名称；评测对象为 MoE 模型的单 GPU 推理吞吐（decode throughput）
- **基线**: 后端预取（back-end prefetching）、朴素 copy engine、经 PCIe 的专家卸载（expert offloading over PCIe）
- **结果**: HBFetch 使单 GPU 可服务至多 5.8× 更大的模型，吞吐 15–52 tokens/s；解码吞吐几何平均分别提升 1.21×（vs 后端预取）、1.17×（vs 朴素 copy engine）、7.96×（vs PCIe 专家卸载）

---

## 局限性

- 摘要未披露具体评测的 MoE 模型、参数规模与序列长度，也未给出端到端延迟与训练/预热开销（推断）。
- 收益依赖"每层选中的专家"数量可被提前确定；专家路由高度动态时迁移量可能激增（推断）。
- 需要硬件支持 copy lists 与干扰感知调度，属于架构级改动，通用性与现有 GPU 的兼容度未讨论（推断）。
- HBF 写延迟/擦写寿命、以及迁移过程中的数据一致性（崩溃恢复）问题未涉及（推断）。
- 性能区间 15–52 tokens/s 仍远低于 HBM-only 部署，说明容量-延迟权衡并未消除（推断）。
- 对多 GPU/多机场景的扩展性未评估（推断）。

---

## 相关工作

- [[Mixture-of-Experts]]
- [[LLM Inference]]
- [[High-Bandwidth Memory]]
- [[High-Bandwidth Flash]]
- [[Key-Value Cache]]
- [[Memory Offloading]]
- [[GPU Architecture]]
- [[Decode Throughput]]
- [[Prefetching]]

---

## 实现建议

- **实现难度**: 高（需硬件层面的 copy list 机制、迁移调度器与 HBF/HBM 混合内存管理，且依赖具体 GPU 架构支持）
- **预期性能**: 单 GPU 承载最高 5.8× 大模型，解码吞吐 15–52 tokens/s；相对后端预取 1.21×、相对朴素 copy engine 1.17×、相对 PCIe 专家卸载 7.96×（几何平均）
- **适用场景**: 单卡部署超大 MoE 模型（显存不够但容量受限）、推理服务成本压缩、边缘/工作站级本地大模型部署
