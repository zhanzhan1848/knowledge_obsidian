---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, agent, arxiv, language-model, memory, paper, planning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10557
arxiv_id: 2612.10557
published: Submitted on 7 Dec 2026
---

# Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents |
| **作者** | Tao Yu, Deliang Wen, Ke Sun, Yu Wang |
| **发表** | arXiv:2612.10557 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.10557) |
| **PDF** | [2612.10557.pdf](https://arxiv.org/pdf/2612.10557) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |
| **备注** | 13 pages, 4 figures |

---

## 核心贡献

> Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions.

1. We propose a representation comprising setting , topic , target , and goal .
2. Clarification is motivated by its contribution to subsequent conversation Zhang et al.

---

## 技术方案

### 核心思想

Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions. However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal changes. Preference retrieval therefore needs to account for both historical evidence and the conditions under which a preference should guide the current response. This study examines how explicitly representing these conditions can improve contextual preference selection. We introduce a framework for contextual preference applicability built around four dimensions: setting, topic, target, and goal. The framework connects historical context mapping, current-context identification, and preference-use planning through a shared representation. It specifies how preferences can be applied, restricted, omitted, or resolved through clarification, providing an explicit interface between memory retrieval and response generation. We evaluate contextual preference selection on 756 CUPID instances using an adapted protocol, comparing raw memory, evidence-based preference retrieval, scene-guided preference retrieval, and raw memory augmented with current-context identification. Scene-guided retrieval achieves the highest precision and F1 among the four configurations: 60.24% and 56.78%, respectively, improving over raw memory by 20.62 and 7.59 percentage points. It also achieves the lowest cross-context mismatch rate, 3.97%, in LLM-based diagnostics. Current-context identification alone improves preference inference, while scene-guided selection provides a stronger gain in precision and F1. These results demonstrate the value of scene-guided preference selection for contextually relevant retrieval. The accompanyi

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | We investigate how persistent preferences should inform responses when the current interaction context changes. |
| 方法要点 2 | The framework separates context identification, preference applicability assessment, response planning, and generation. |
| 方法要点 3 | This separation provides an explicit interface between memory and response decisions and supports stage-specific analysis. |
| 方法要点 4 | This section formalizes the framework and its controlled evaluation protocol. |
| 方法要点 5 | The empirical study in Section 4 evaluates preference retrieval; classifier training, representation ablations, contextual interventions, and response-generation tests define the subsequent validation program. |

---

## 公式

```math
M_{t}=R(q_{t},H_{t}).
m_{i}=(p_{i},b_{i},e_{i}),
(q_{t},H_{t},M_{t})
=f_{\phi}(q_{t},H_{t}),
=\pi_{\theta}(q_{t},C_{t},M_{t}),
=g_{\psi}(q_{t},H_{t},C_{t},M_{t},A_{t}).
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - A contextual contrast is represented as \xi_{j}=(p_{j},M_{j},x_{j}^{a},x_{j}^{b},\mathcal{A}_{j}^{a},\mathcal{A}_{j}^{b},\ell_{j}), (16) where x_{j}^{k}=(q_{j}^{k},H_{j}^{k}) is an interaction, \mathcal{A}_{j}^{k} contains acceptable reference decisions, and \ell_{j} specifies whether the contextual change warrants a different preference-use strategy.
  - The focal preference p_{j} remains valid in both interactions, and M_{j} is shared.
  - Consequential pairs require an appropriate strategy adjustment.
  - Non-consequential pairs require strategy stability while allowing ordinary differences in wording.
  - Acceptable decision sets allow multiple valid realizations rather than imposing a single reference response.
  - Algorithm 3 specifies a proposed test of both conditions.

---

## 局限性

- We introduced a framework for contextual preference applicability in LLM agents, using setting, topic, target, and goal to connect historical preference scopes with the current interaction.
- The framework formalizes applicability states, preference-use actions, and the interface between retrieval and response planning.
- In a 756-instance CUPID retrieval evaluation, scene-guided selection achieves the highest precision and F1 among four configurations: 60.24% and 56.78%, respectively, improving over raw memory by 20.62 and 7.59 percentage points.

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 低-中
- **适用场景**: RAG, agent
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
