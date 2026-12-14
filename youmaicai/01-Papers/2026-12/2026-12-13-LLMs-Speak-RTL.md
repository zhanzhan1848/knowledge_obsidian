---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, rtl-synthesis]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17157
tier: A
source: https://arxiv.org/abs/2612.17157
---

# Do LLMs 'Speak' RTL? A Report on RTL Interpretation and Logic Synthesis Reasoning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Do LLMs 'Speak' RTL? A Report on RTL Interpretation and Logic Synthesis Reasoning |
| **作者** | Samuel Pagliarini, Mayler Martins 等 |
| **arXiv** | arXiv:2612.17157 |
| **链接** | [原文](https://arxiv.org/abs/2612.17157) · [PDF](https://arxiv.org/pdf/2612.17157v1) |
| **分类** | cs.AR |
| **发表** | arXiv preprint（9 pages, one appendix） |
| **提交日期** | 2026-12-10T17:29:08Z |

---

## 核心贡献

> 系统评测四个前沿 LLM 是否真正理解 RTL 语义的综合后果：能写出 RTL ≠ 理解 RTL 在逻辑综合后变成什么。

1. 提出"写 RTL 与理解 RTL 是两件事"的区分，指出当前 LLM 已被广泛用作芯片设计助手（从 RTL/testbench 生成到 DRC cleanup），但缺乏对 RTL 结构在**逻辑综合后语义**的理解能力评估。
2. 构造针对四类综合相关属性（触发器推断、时钟门控、翻转传播、复位风格）的**定向反例（counterexample）** 探针集，共 10 个反例，覆盖常见 RTL 惯用法。
3. 在 **8 个精选密码学内核** 上，用 **Cadence Genus** 的综合结果作为 ground truth，与四个不同能力水平的前沿模型的回答逐一比对。
4. 得出中心结论："LLM 并不原生说 RTL"——在直白代码上模型与 Genus 高度一致；一旦代码含义依赖综合语义，多数模型即失准。所有 prompt、反例、精选设计与结果均已开源。

---

## 技术方案

### 核心思想

论文针对 LLM 在芯片设计流程中的角色提出一个被忽视的问题：LLM 固然能产出看起来正确的 RTL，但 RTL 的行为并不由源码字面决定，而由综合器在约束下推导出的网表决定——例如触发器是否真的被推断出来、时钟门控是否生效、信号是否在综合中被翻转、复位是同步还是异步。因此评估 LLM 在芯片设计中的真实能力，必须问它能否对"这段 RTL 综合之后会变成什么"给出正确判断，而不是"这段 RTL 看起来对不对"。作者据此设计了一个两层的评测协议：其一是 10 个针对性反例，每个反例针对四类综合相关属性中的某一类，刻意构造出"源码看起来如此、综合结果并非如此"的落差；其二是 8 个精选的密码学内核（crypto cores），作为规模更大、更贴近真实工程的场景。评价基准不是人工判断，而是商业工具 **Cadence Genus** 的综合输出（ground truth），从而把问题从主观代码质量评价转为客观的语义等价判定。四个能力不同的前沿模型被逐一询问这些属性，并与 Genus 结果严格对齐比较。

### 关键技术

| 技术 | 说明 |
|------|------|
| 触发器推断（flip-flop inference） | 评估模型能否判断某段代码在综合后实际会综合出多少触发器 |
| 时钟门控（clock gating） | 评估模型对综合器自动插入/优化时钟门控后果的判断 |
| 翻转传播（toggle propagation） | 评估模型对信号翻转活动在综合后如何变化的推理能力 |
| 复位风格（reset style） | 评估模型对同步/异步复位在综合后表现差异的识别 |
| 定向反例探针集 | 10 个针对上述属性的反例，刻意制造字面语义与综合语义的分歧 |
| 密码学内核精选集 | 8 个精选 crypto cores，构造真实规模的综合任务（如 2048-bit RSA core） |
| Cadence Genus 作为 ground truth | 用商用综合工具的真实输出作为语义判定基准，替代人工评分 |
| 开源评测物料 | 所有 prompts、counterexamples、curated designs 与结果全部开源 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 评测的前沿模型数量 | 4 |
| 综合相关属性类别数 | 4 |
| 定向反例数量 | 10 |
| 精选密码学内核数量 | 8 |
| GPT-5.6 Sol 与 Genus 完全一致的反例数 | 6/10 |
| 其余三个模型与 Genus 完全一致的结论 | 仅达到 baseline |
| 2048-bit RSA core 上高估触发器数量超过 11 倍的模型数 | 4 个模型中的 3 个 |

---

## 实验结论

- **数据集/基准**: 10 个定向反例（针对触发器推断、时钟门控、翻转传播、复位风格）+ 8 个精选密码学内核；ground truth 为 Cadence Genus 综合结果。
- **基线**: Cadence Genus 综合输出作为唯一真值来源；四个能力不同的前沿模型在相同 prompt 下作答并与 Genus 逐条对齐。
- **结果**: 中心发现是"LLM 并不原生说 RTL"（LLMs do not speak RTL natively）。在直白代码上，模型答案与 Genus 高度一致；但当代码含义取决于综合语义时，多数模型不再匹配。在 10 个反例中，GPT-5.6 Sol 与 Genus 完全匹配 6 个，另外三个模型只达到 baseline（即与简单基线无异）。在 2048-bit RSA core 这一真实规模内核上，四个模型中有三个把触发器数量高估了超过 11 倍，表明模型对大规模网表级结构缺乏可靠估计能力。全部评测物料（prompt、反例、设计、结果）已开源，便于复现与扩展。

---

## 局限性

（推断）论文明确自述为 "report"，性质是诊断性评测而非方法改进——摘要中没有提出任何让 LLM 更懂综合语义的技术手段。评测依赖单个商业工具 Cadence Genus 作为 ground truth，摘要未说明是否用其他综合器（如 Synopsys DC / Design Compiler、Yosys）交叉验证，因此结论对工具选择的敏感性未知；不同综合器的推断与优化策略不同，可能改变反例的"正确性"判定。此外模型只覆盖 4 个前沿模型、10 个反例和 8 个内核，样本量偏小，且未系统覆盖不同综合约束（面积/时序/功耗约束）下的行为差异。密码学内核是否代表其他 RTL 领域（如 SoC 外设接口、流水线加速器）亦未论证。2048-bit RSA 的 11 倍高估说明大���模规模下的失败模式严重，但摘要未给出误差是否随位宽/规模单调恶化的曲线。

---

## 相关工作

- [[RTL 综合与网表语义]]
- [[LLM for EDA / 芯片设计助手]]
- [[Cadence Genus 逻辑综合]]
- [[密码学硬件内核]]
- [[LLM 推理能力评测方法论]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 在直白 RTL 上模型与 Genus 高度一致（可放心用于代码生成辅助）；在综合语义相关的判断上不可靠——10 个反例中仅最强模型完全匹配 6 个，其余模型仅达 baseline；2048-bit RSA core 上多数模型触发器数量高估 >11x。
- **适用场景**: 为芯片设计团队提供"LLM 不该被信任的环节清单"；把 LLM 定位在 RTL 生成与风格检查环节，而非资源/综合估计环节；把 Cadence Genus 的真实输出接入 LLM 评测回路作为强监督信号。所有 prompts、反例、crypto cores 与结果均开源，可直接复用为内部回归测试集。
