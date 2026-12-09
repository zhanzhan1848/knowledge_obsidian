---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, language-model, paper, prompt-engineering]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2411.19554
arxiv_id: 2411.19554
published: Submitted on 29 Nov 2024 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# Unimib Assistant: designing a student-friendly RAG-based chatbot for all their needs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Unimib Assistant: designing a student-friendly RAG-based chatbot for all their needs |
| **作者** | Chiara Antico, Stefano Giordano, Cansu Koyuturk, Dimitri Ognibene |
| **发表** | arXiv:2411.19554 (Submitted on 29 Nov 2024 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2411.19554) |
| **PDF** | [2411.19554.pdf](https://arxiv.org/pdf/2411.19554) |
| **代码** | 未公开 |
| **学科** | Human-Computer Interaction (cs.HC) ; Artificial Intelligence (cs.AI); Computers and Society (cs.CY) |
| **备注** | Antico, C., Giordano, S., Koyuturk, C., & Ognibene, D. (2024). Unimib Assistant: Designing a student-friendly RAG-based chatbot for all their needs. I |

---

## 核心贡献

> Natural language processing skills of Large Language Models (LLMs) are unprecedented, having wide diffusion and application in different tasks.


---

## 技术方案

### 核心思想

Natural language processing skills of Large Language Models (LLMs) are unprecedented, having wide diffusion and application in different tasks. This pilot study focuses on specializing ChatGPT behavior through a Retrieval-Augmented Generation (RAG) system using the OpenAI custom GPTs feature. The purpose of our chatbot, called Unimib Assistant, is to provide information and solutions to the specific needs of University of Milano-Bicocca (Unimib) students through a question-answering approach. We provided the system with a prompt highlighting its specific purpose and behavior, as well as university-related documents and links obtained from an initial need-finding phase, interviewing six students. After a preliminary customization phase, a qualitative usability test was conducted with six other students to identify the strengths and weaknesses of the chatbot, with the goal of improving it in a subsequent redesign phase. While the chatbot was appreciated for its user-friendly experience, perceived general reliability, well-structured responses, and conversational tone, several significant technical and functional limitations emerged. In particular, the satisfaction and overall experience of the users was impaired by the system's inability to always provide fully accurate information. Moreover, it would often neglect to report relevant information even if present in the materials uploaded and prompt given. Furthermore, it sometimes generated unclickable links, undermining its trustworthiness, since providing the source of information was an important aspect for our users. Further in-depth studies and feedback from other users as well as implementation iterations are planned to refine our Unimib Assistant.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Natural language processing skills of Large Language Models (LLMs) are unprecedented, having wide diffusion and application in different tasks. |
| 方法要点 2 | This pilot study focuses on specializing ChatGPT behavior through a Retrieval-Augmented Generation (RAG) system using the OpenAI custom GPTs feature. |
| 方法要点 3 | The purpose of our chatbot, called Unimib Assistant, is to provide information and solutions to the specific needs of University of Milano-Bicocca (Unimib) students through a question-answering approach. |
| 方法要点 4 | We provided the system with a prompt highlighting its specific purpose and behavior, as well as university-related documents and links obtained from an initial need-finding phase, interviewing six students. |
| 方法要点 5 | After a preliminary customization phase, a qualitative usability test was conducted with six other students to identify the strengths and weaknesses of the chatbot, with the goal of improving it in a subsequent redesign phase. |
| 方法要点 6 | While the chatbot was appreciated for its user-friendly experience, perceived general reliability, well-structured responses, and conversational tone, several significant technical and functional limitations emerged. |

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Natural language processing skills of Large Language Models (LLMs) are unprecedented, having wide diffusion and application in different tasks.
  - This pilot study focuses on specializing ChatGPT behavior through a Retrieval-Augmented Generation (RAG) system using the OpenAI custom GPTs feature.
  - The purpose of our chatbot, called Unimib Assistant, is to provide information and solutions to the specific needs of University of Milano-Bicocca (Unimib) students through a question-answering approach.
  - We provided the system with a prompt highlighting its specific purpose and behavior, as well as university-related documents and links obtained from an initial need-finding phase, interviewing six students.
  - After a preliminary customization phase, a qualitative usability test was conducted with six other students to identify the strengths and weaknesses of the chatbot, with the goal of improving it in a subsequent redesign phase.

---

## 局限性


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
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
