---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, code-generation, compression, language-model, paper, prompt-engineering, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2605.05773
arxiv_id: 2605.05773
published: Submitted on 7 May 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# CircuitFormer: A Circuit Language Model for Analog Topology Design from Natural Language Prompt

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CircuitFormer: A Circuit Language Model for Analog Topology Design from Natural Language Prompt |
| **作者** | Md Touhidul Islam, Sujan Kumar Saha, Farimah Farahmandi |
| **发表** | arXiv:2605.05773 (Submitted on 7 May 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2605.05773) |
| **PDF** | [2605.05773.pdf](https://arxiv.org/pdf/2605.05773) |
| **代码** | [GitHub](['Differential amplifier with current mirror biasing\n.model NMOS NMOS\n.model PMOS PMOS\nVdd 1 0 1.8\nIref 1 2 100u\n* NMOS bias circuit\nM0 2 2 0 0 NMOS W=10u L=1u\nMB1 3 2 0 0 NMOS W=20u L=1u\nMB2 4 2 0 0 NMOS W=50u L=1u\n* PMOS bias circuit\nMrefP 3 3 1 1 PMOS W=10u L=1u\n* Differential amplifier stage\nM1 5 7 4 0 NMOS W=20u L=1u\nM2 6 8 4 0 NMOS W=20u L=1u\n* Load and bias current sources\nM3 5 5 1 1 PMOS W=10u L=1u\nM5 5 3 1 1 PMOS W=10u L=1u\nM4 6 6 1 1 PMOS W=10u L=1u\nM6 6 3 1 1 PMOS W=10u L=1u\n* Inputs\nVin1 7 0 0.9\nVin2 8 0 0.9\n* Node mapping: VDD=1, X=2, bias_P=3, P=4,\n* Vout_L=5, Vout_R=6, Vin1=7, Vin2=8']) |
| **学科** | Artificial Intelligence (cs.AI) |
| **备注** | Accepted at AAAI-27 (main track). Extended version with appendix. 17 pages |

---

## 核心贡献

> Automating analog circuit design remains a longstanding challenge in Electronic Design Automation (EDA).

1. We introduce CircuitFormer , a 511M-parameter encoder–decoder Transformer designed for translating natural language specifications directly into analog circuit topologies.
2. Our contributions are threefold: 1.
3. We release the largest publicly available annotated analog circuit dataset, consisting of 31,341 verified SPICE netlists across all major analog circuit classes.
4. We propose CKT, a domain-specific tokenizer for circuit graphs that exploits graph permutation invariance, reduces sequence length by 57% compared to general-purpose tokenizers, and achieves \mathcal{O}(1) vocabulary scaling.

---

## 技术方案

### 核心思想

Automating analog circuit design remains a longstanding challenge in Electronic Design Automation (EDA). While Transformer-based Large Language Models (LLMs) have revolutionized software code generation, their application to analog hardware design is hindered by two critical limitations: (i) the scarcity of analog design datasets containing natural language description of a design and its corresponding netlist, and (ii) the inefficiency of general-purpose tokenizers (e.g., Byte Pair Encoding (BPE)) in capturing the inherent graph structure of circuits. To bridge this gap, first, we curate the largest annotated dataset of analog circuit netlists to date, comprising 31,341 netlist-natural language description pairs across all major circuit classes. Furthermore, we propose Circuit Tokenizer (CKT), a novel circuit graph tokenizer designed to encode netlist connectivity by explicitly mining frequent subcircuits. In terms of scalability, CKT overcomes the bottleneck of prior circuit graph serialization methods where vocabulary size scales linearly with maximum number of components in the dataset, n_max, (O(n_max)); instead, CKT decouples vocabulary growth from circuit complexity, achieving a constant O(1) complexity. Empirically, CKT outperforms standard BPE on circuit topology representation, reducing sequence length by 57% and achieving a 2.3x superior compression ratio using a compact, fixed vocabulary of size 512. Leveraging this optimized tokenization, we train a circuit-specific language model, CircuitFormer, a 511M parameter encoder-decoder transformer. Our model achieves 100% syntactic correctness and an 83% functional success rate across all major analog circuit categories, outperforming state-of-the-art open-source LLMs by 10% and 14%, respectively, while requiring 

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | CircuitFormer is a hybrid encoder-decoder Transformer architecture ( Vaswani et al., 2017 ) designed to translate natural language specifications into valid circuit topologies. |
| 方法要点 2 | The architecture integrates a semantic-rich encoder with a syntax-aware decoder, bridged by cross-attention mechanisms. |

---

## 公式

```math
O(n_{max})
2.3\times
240\times
\langle R\rangle
\langle V\rangle
G_{train}=\bigsqcup_{c\inD}G_{c}
```

---

## 代码片段

```python
Differential amplifier with current mirror biasing
.model NMOS NMOS
.model PMOS PMOS
Vdd 1 0 1.8
Iref 1 2 100u
* NMOS bias circuit
M0 2 2 0 0 NMOS W=10u L=1u
MB1 3 2 0 0 NMOS W=20u L=1u
MB2 4 2 0 0 NMOS W=50u L=1u
* PMOS bias circuit
MrefP 3 3 1 1 PMOS W=10u L=1u
* Differential amplifier stage
M1 5 7 4 0 NMOS W=20u L=1u
M2 6 8 4 0 NMOS W=20u L=1u
* Load and bias current sources
M3 5 5 1 1 PMOS W=10u L=1u
M5 5 3 1 1 PMOS W=10u L=1u
M4 6 6 1 1 PMOS W=10u L=1u
M6 6 3 1 1 PMOS W=10u L=1u
* Inputs
Vin1 7 0 0.9
Vin2 8 0 0.9
* Node mapping: VDD=1, X=2, bias_P=3, P=4,
* Vout_L=5, Vout_R=6, Vin1=7, Vin2=8
```

---

## 实验结论

- **数据集**: CircuitBench
- **基线**: GPT-2-based, GPT-OSS, Llama, Mistral, DeepSeek-V3.2, DeepSeek-AI
- **结果**:
  - The “CircuitBench-100” Test Set: Due to the absence of standardized benchmarks for text-to-netlist generation, we curated CircuitBench-100 , a novel test set consisting of 100 natural language prompts.
  - The set spans diverse topologies including single and multi-stage amplifiers, active/passive filters, oscillators, and power management ICs (PMICs).
  - Each entry includes a high-level design prompt and a ground-truth netlist for reference.
  - Detailed statistics on the topological diversity of this benchmark are provided in Appendix D .
  - Dataset and Preprocessing: From the curated corpus of 31,341 netlists, we filtered the training set to exclude netlists with subcircuit (‘X’) calls.
  - This ensures that the model learns fundamental device physics rather than hierarchical abstractions.

---

## 局限性

- We introduced CircuitFormer and the Circuit Tokenizer (CKT), establishing the first framework capable of generating valid analog topologies directly from natural language by resolving the fundamental text-graph mismatch.
- Beyond analog design, CKT’s ability to decouple topology from serialization offers a scalable, permutation-invariant solution for other graph-structured domains, such as molecular discovery and network analysis.
- Furthermore, this methodology holds significant promise for automating direct transistor-level digital synthesis, paving the way for a unified, end-to-end generative design flow across the entire hardware spectrum.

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
