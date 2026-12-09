---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, interpretability, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2611.30353
arxiv_id: 2611.30353
published: Submitted on 23 Nov 2026 ( v1 ), last revised 5 Dec 2026 (this version, v2)
---

# PseuDRAGON: Knowledge-Guided Local LLMs for Financial-Data Pseudonymization in Closed Networks

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PseuDRAGON: Knowledge-Guided Local LLMs for Financial-Data Pseudonymization in Closed Networks |
| **作者** | Gwangui Hong, Seonho An, Seonkyu Lim, KyungTae Lim, Min-Soo Kim |
| **发表** | arXiv:2611.30353 (Submitted on 23 Nov 2026 ( v1 ), last revised 5 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2611.30353) |
| **PDF** | [2611.30353.pdf](https://arxiv.org/pdf/2611.30353) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) ; Cryptography and Security (cs.CR) |
| **备注** | 8 pages, 3 figures. Accepted as a full paper in the AI for Intelligent Financial Technologies (AIFT) track of the 42nd ACM/SIGAPP Symposium on Applied |

---

## 核心贡献

> Staff pseudonymizing financial data in closed networks must interpret abbreviated column names, identify personal information, and choose processing methods.

1. Sharing financial data for analysis requires protecting personal information.
2. At the institution we study, staff pseudonymize ledger data inside a network isolated from the Internet.
3. Korea’s SaaS network-separation exemption excludes unique identification information and personal credit information ( Financial Services Commission, 2026 ) .
4. Financial authorities elsewhere address risk-based network segmentation ( National Financial Regulatory Administration, 2024 ; Monetary Authority of Singapore, 2021 ; Federal Financial Institutions Examination Council, 2021 ; Saudi Arabian Monetary Authority, 2017 ; European Commission, 2024 ) .

---

## 技术方案

### 核心思想

Staff pseudonymizing financial data in closed networks must interpret abbreviated column names, identify personal information, and choose processing methods. Local language models can assist, but may give different labels for the same input. PseuDRAGON keeps confirmed judgments and corrections outside a fixed model and reuses them through exact-name lookup and learned rules. For expert review, the workflow searches institutional policy, national privacy law, then international sources. Across 92 columns from one institution, rules increase reuse under the same approval checks from 75 to 83 labels without reuse errors when all training judgments are available. With 25% of the training judgments, withholding non-PII rules for unseen names eliminated the extra PII misses in replay at the cost of lower reuse. Revising or withdrawing approvals rebuilds derived rules, and tests on synthetic records verify that selected methods produce the specified outputs. In three paired runs, the history-first baseline cut automated identification time by 83.0% on average versus no reuse.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Staff pseudonymizing financial data in closed networks must interpret abbreviated column names, identify personal information, and choose processing methods. |
| 方法要点 2 | Local language models can assist, but may give different labels for the same input. |
| 方法要点 3 | PseuDRAGON keeps confirmed judgments and corrections outside a fixed model and reuses them through exact-name lookup and learned rules. |
| 方法要点 4 | For expert review, the workflow searches institutional policy, national privacy law, then international sources. |
| 方法要点 5 | Across 92 columns from one institution, rules increase reuse under the same approval checks from 75 to 83 labels without reuse errors when all training judgments are available. |
| 方法要点 6 | With 25% of the training judgments, withholding non-PII rules for unseen names eliminated the extra PII misses in replay at the cost of lower reuse. |

---

## 公式

```math
y(c)\in\{PII,non-PII\}
y(c)=casesM\bigl(c,E(c)\bigr)&if same-name approvals in A disagree,\\ y(a)&else if some a\inA has \nu(a)=\nu(c),\\ y(r)&else if r is the first rule in R matching \nu(c),\\ M\bigl(c,E(c)\bigr)&otherwise.cases
P_{k}(c)
k\in\{1,2,3\}
E(c)=P_{k^{*}}(c)
k^{*}=\min\{k:P_{k}(c)\neq\emptyset\}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 6 evaluates the approval checks before history lookup and during learning.
  - Each of 92 columns appears in four training stores: 368 injection positions.
  - Flipping one label at each position across three fixed prediction sets yields 1,104 cases.
  - Approval checks reduce added errors in both rule routes to 4 errors in 2 cases per set, without changing clean coverage.
  - Each failure has one wrong approval and no stored conflict to reveal it.
  - The name cache, the history-first baseline with the approval check, and cache + rules agree on held-out labels, including fallbacks, across stages and prediction sets.

---

## 局限性

- We evaluate one institution’s reconstructed schemas and synthetic records.
- Staff-checked business data support the reference, without external adjudication or a dated original label copy.
- Same-item replay tests retention; family replay tests reference-based rule transfer with fixed predictions.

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
- **适用场景**: RAG
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
