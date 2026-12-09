---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, benchmark, interpretability, language-model, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10481
arxiv_id: 2612.10481
published: Submitted on 7 Dec 2026
---

# MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering |
| **作者** | Qian Guo, Yajing Wu, Yongqiang Tang, Wensheng Zhang |
| **发表** | arXiv:2612.10481 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.10481) |
| **PDF** | [2612.10481.pdf](https://arxiv.org/pdf/2612.10481) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning.

1. To this end, we propose Mu \mathrm{R}^{2} ( Mu tually guided R etrieval and R easoning) for KGQA, which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition, as illustrated in Fig.
2. Our main contributions are summarized as follows: • We propose Mu \mathrm{R}^{2} , a framework for KGQA that coordinates GNN retrieval and LLM reasoning through mutual guidance.

---

## 技术方案

### 核心思想

Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. To this end, we propose MuR2 (Mutually Guided Retrieval and Reasoning), which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition. Specifically, to provide feature-level semantic supervision beyond answer-entity labels, MuR2 aligns projected final states of reachable correct-answer entities with frozen semantic features during training. Further, we combine entity scores with maximum accumulated path relevance in both the intermediate ranking loss and final candidate ranking. In turn, MuR2 constructs reference questions from retrieved path facts and selects them by question relevance and candidate rank, helping the LLM formulate subquestions that correspond to the available graph evidence. Extensive experiments on KGQA benchmarks demonstrate the effectiveness of MuR2, achieving state-of-the-art performance in both H@1 and F1 among the compared GraphRAG methods under identical settings.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. |
| 方法要点 2 | However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. |
| 方法要点 3 | To this end, we propose MuR2 (Mutually Guided Retrieval and Reasoning), which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition. |
| 方法要点 4 | Specifically, to provide feature-level semantic supervision beyond answer-entity labels, MuR2 aligns projected final states of reachable correct-answer entities with frozen semantic features during training. |
| 方法要点 5 | Further, we combine entity scores with maximum accumulated path relevance in both the intermediate ranking loss and final candidate ranking. |
| 方法要点 6 | In turn, MuR2 constructs reference questions from retrieved path facts and selects them by question relevance and candidate rank, helping the LLM formulate subquestions that correspond to the available graph evidence. |

---

## 公式

```math
G=\{(e_{s},r,e_{o})\mid e_{s},e_{o}\inV,\ r\inR\}
(e_{s},r,e_{o})
h_{q},h_{r}
s_{q|o}^{\ell}
p_{q|o}^{L}
Evid_{q}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Llama
- **结果**:
  - We conduct component-wise ablations to examine how each proposed mechanism contributes to the mutual guidance between graph retrieval and language reasoning.
  - On the retrieval side, w/o alignment removes the answer-conditioned alignment between GNN entity states and LLM semantic representations.
  - The retriever therefore learns candidate representations only from the original entity-ranking supervision, without direct guidance from the language semantics of the corresponding question–answer pairs. w/o path-aware ranking disables the use of accumulated path relevance in candidate ranking, such that candidates are selected solely according to their learned entity states.
  - On the reasoning side, w/o RG decomposition removes retrieval-guided question decomposition and sequential subquestion answering, such that the LLM answers the original question q directly from the retrieved evidence \mathsf{Evid}_{q} .
  - These variants respectively evaluate the contributions of semantic representation guidance, path-aware evidence selection, and retrieval-guided language reasoning.
  - Table IV evaluates the three proposed mechanisms with the unadapted 13B and fine-tuned 7B Llama 2-Chat reasoners on WebQSP and CWQ.

---

## 局限性

- Future work will focus on three directions: (1) improving inference routing to better account for relation and temporal constraints in questions; (2) reducing reliance on relation-specific templates for reference question generation; and (3) evaluating the framework on knowledge graphs from different domains.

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
- **适用场景**: RAG, benchmark, reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
