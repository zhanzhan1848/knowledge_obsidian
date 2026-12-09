---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [VLM, agent, arxiv, evaluation, language-model, memory, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10434
arxiv_id: 2612.10434
published: Submitted on 7 Dec 2026
---

# End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions |
| **作者** | Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu, Pratyoy Das, Hangyeol Jung, Kapil Agrawal, Hamidreza Alikhani, Wenjun Huang, Tamoghno Das, Yuqiao Li, Walaa Amer, Yerin Cho et al. |
| **发表** | arXiv:2612.10434 (Submitted on 7 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.10434) |
| **PDF** | [2612.10434.pdf](https://arxiv.org/pdf/2612.10434) |
| **代码** | 未公开 |
| **学科** | Distributed, Parallel, and Cluster Computing (cs.DC) ; Machine Learning (cs.LG); Multiagent Systems (cs.MA); Networking and Internet Architecture (cs. |
| **备注** | 45 pages, 5 figures, 8 tables |

---

## 核心贡献

> The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum.

1. The deployment of large language models (LLMs) , vision-language models (VLMs) , and vision-language-action models (VLAs) is changing the computational requirements of mobile and embedded systems .
2. Whereas conventional intelligent systems primarily execute task-specific perception and prediction workloads, foundation model-based applications increasingly combine perception, reasoning, memory, and decision-making.
3. Agentic AI further extends these capabilities through iterative reasoning, tool invocation, and interaction with digital and physical environments.
4. The resulting workloads exhibit heterogeneous computational characteristics and often execute under strict memory, energy, communication, and response-time constraints .

---

## 技术方案

### 核心思想

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. This survey provides a systems perspective on the transition from distributed model inference toward adaptive hierarchical intelligence.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. |
| 方法要点 2 | While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. |
| 方法要点 3 | This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. |
| 方法要点 4 | In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. |
| 方法要点 5 | We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. |
| 方法要点 6 | Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. |

---

## 公式

```math
G_{t}=(V_{t},E_{t})
\pi_{t}:V_{t}\rightarrow\{end,edge,cloud\}
\sum_{v\in P}(q_{v}+c_{v})+\sum_{e\in P_{cross}}\left(\sigma_{e}+\frac{S_{e}}{B_{e}}+d_{e}\right)
+T_{coord}+T_{switch},
P_{cross}
\sigma_{e}
```

---

## 实验结论

- **数据集**: MAVBench, EmbodiedIntentBench, EC2-Bench
- **基线**: 见原文
- **结果**:
  - Earlier embedded robotics benchmarking, exemplified by MAVBench , motivates accounting for the interaction of computing, power, and physical operation.
  - Hardware measurements, network emulation, simulation, and trace replay expose complementary aspects of this interaction.
  - We distinguish four evaluation levels: model-level quality, system-level computational and communication costs, workflow-level execution and recovery, and application-level requirement fulfillment.
  - The latter encompasses interactive response objectives, task completion, and physical mission outcomes, depending on the workload.
  - Reported improvements must be interpreted with respect to the evaluation level, measurement boundary, baseline, and deployment assumptions.
  - EmbodiedIntentBench illustrates the coupling between computation and observation opportunities through resource-accounted replay of simulated UAV missions.

---

## 局限性

- End–edge–cloud split computing is expanding from partitioning neural network computation to coordinating the execution of perception, reasoning, memory, tools, and action.
- This survey examined the architectural and runtime mechanisms underlying LLM, VLM, VLA, and agentic systems through a common taxonomy of decomposition, deployment and interfaces, and orchestration.
- The analysis identifies recurring cross-layer dependencies among computation, information representation, persistent state, communication, and execution timing, while distinguishing the workload-specific requirements of autoregressive generation, multimodal perception, dynamic agent trajectories, and physical execution.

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
- **适用场景**: VLM, agent
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
