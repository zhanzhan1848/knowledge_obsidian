---
type: paper
created: 2026-12-01
updated: 2026-12-01
tags: [paper, quantization, KV-cache, linear-attention, hybrid-model, Gated-DeltaNet]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2611.38968
---

# Joint KV-Cache and Recurrent-State Quantization in Hybrid Linear-Attention LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Joint KV-Cache and Recurrent-State Quantization in Hybrid Linear-Attention LLMs |
| **作者** | 1 人 |
| **发表** | arXiv preprint, 2026-11-28 |
| **链接** | [原文](https://arxiv.org/abs/2611.38968) |
| **arXiv** | arXiv:2611.38968 |
| **分类** | cs.LG, cs.CL |
| **代码** | [GitHub](https://github.com/skytinstone/hybridquant) |
| **备注** | 18 pages, 14 figures |

---

## 核心贡献

> **混合模型有两份记忆，量化它们的代价完全不对称——KV cache 几乎免费，循环状态贵一个数量级——而且「哪个是瓶颈」取决于任务。**

1. **首个联合研究**：对 **Gated DeltaNet 混合模型**（Qwen3.5，0.8B–9B）的**两种记忆同时做后训练、无需校准的量化**；以 **Mamba-2 混合模型**（Falcon-H1）作对照。
2. **巨大的不对称性**：
   - **4-bit KV** 的代价**最多 0.03 nats**；
   - **4-bit 状态**的代价约 **1 个 nat**（约 30× 更贵）；
   - 在 **Mamba-2 混合**中，同样 4-bit 的状态**代价为零** → 指向 **delta rule**（差分规则）是误差来源。
3. **可近似独立分配**：两种误差**只有弱超可加性**，因此两个记忆的预算可以**几乎独立地**分配。
4. **数值细节**：
   - **noise-matched 对照**显示 **round-to-nearest 是幂等的**，这使状态误差远低于最坏情况界；
   - **逐层敏感性集中在第一层**，而非按衰减半衰期分布。
5. **瓶颈取决于任务**：
   - **检索**任务受 **KV cache** 限制；
   - **推理**任务受**状态**限制——**8-bit 状态把 GSM8K 准确率从 0.600 打到 0.345**，除非使用 **error feedback**。
6. **实用配方**（Qwen3.5-4B）：
   - 4-bit KV + **6-bit 状态** + error feedback → 用 bf16 cache 的 **32%**，代价 0.04 nats，GSM8K 0.555；
   - 4-bit KV + **8-bit 状态** + error feedback → **无损**，用 **40%**。

---

## 技术方案

### 核心思想

混合线性注意力模型同时维护两种推理记忆：
- **KV cache**：随上下文增长；
- **循环状态（recurrent state）**：固定大小。

后训练量化文献此前**各自孤立地**研究两者，但 serving 引擎只有**一个总预算**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Gated DeltaNet 混合骨干** | Qwen3.5（0.8B–9B）；Falcon-H1（Mamba-2 混合）作对照 |
| **联合无校准量化** | 同时量化 KV 与状态，无校准数据依赖 |
| **误差用 nats 统一度量** | 使两种记忆的代价可直接比较 |
| **noise-matched 对照** | 证明 round-to-nearest 幂等性 → 状态误差远低于最坏界 |
| **Error feedback** | 关键技巧：量化误差回灌下一层，救回 8-bit 状态的任务准确率 |
| **超可加性分析** | 两种误差弱超可加 → 预算可近似独立分配 |

---

## 实验结果

| 配置（Qwen3.5-4B） | KV | 状态 | 显存占比 | nats | GSM8K |
|---|---|---|---|---|---|
| bf16 基线 | 16-bit | 16-bit | 100% | 0 | 0.600 |
| 4-bit KV + 8-bit 状态 + error feedback | 4-bit | 8-bit | **40%** | — | **无损（0.600）** |
| 4-bit KV + 6-bit 状态 + error feedback | 4-bit | 6-bit | **32%** | 0.04 | 0.555 |
| 8-bit 状态（无 error feedback） | — | 8-bit | — | — | **0.345** ⚠️ |

- **4-bit KV** 代价 ≤ 0.03 nats；**4-bit 状态** ≈ 1 nat
- **Mamba-2 混合**：4-bit 状态代价 **0** → 归因于 delta rule

---

## 局限性

- 主实验在 Qwen3.5 / Falcon-H1 上，混合架构的快速演化可能使结论需重新验证。
- Error feedback 在**流式/在线**推理中的实现成本（需保留上一轮误差）未深入讨论。
- 任务覆盖以 GSM8K + 检索为主，其他推理形态（多步工具调用、长 CoT）的瓶颈归属未知。

---

## 相关工作

- [[Quantization]]
- [[KV Cache]]
- [[Linear Attention]]
- [[Mamba]]
- [[Delta Rule]]
- [[Hybrid Model]]

---

## 实现建议

- **实现难度**：中（有开源代码，但需理解 Gated DeltaNet 与 Mamba-2 的状态更新）
- **预期性能**：**32% 显存 + 近乎无损**是可直接落地的组合；**error feedback 是必选项**而非优化项
- **适用场景**：部署 Qwen3.5 类混合模型（本地/边缘/长上下文）；**关键检查**：先测你的任务里检索多还是推理多——检索为主可压 KV，推理为主必须保状态（≥8-bit + error feedback）

---

*入库时间：2026-12-01 · 油麦菜 🥬*
