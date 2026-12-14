---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, robot-agent]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17172
tier: B
source: https://arxiv.org/abs/2612.17172
---

# PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent |
| **作者** | Ruiyang Si, Guodong Lv, Jiayu Huang 等 |
| **arXiv** | arXiv:2612.17172 |
| **链接** | [原文](https://arxiv.org/abs/2612.17172) · [PDF](https://arxiv.org/pdf/2612.17172v1) |
| **分类** | cs.RO |
| **发表** | 21 pages, 11 figures, 7 tables. Project page: https://dagroup-pku.github.io/PyRUA-Lean/coder/ |
| **提交日期** | 2026-12-10T17:37:58Z |

---

## 核心贡献

> 提出"残差上下文推理"（Residual Contextual Reasoning, RCR）与开源 27B 机器人使用智能体 PyRUA-Coder 1.0：以代码作为动作、推理与记忆的统一表示，用极少的显式推理换取实时性与开放世界泛化。

1. 关键观察：对"显式推理"的需求本质上绑定于**基于文本的动作表示**；而**基于代码的动作表示**天然编码空间关系、时间依赖与组合逻辑，使大量显式思维链（CoT）变得冗余。
2. 提出 RCR：用**行级语义标注**（line-level semantic annotations）替代独立推理链，仅保留可执行代码本身未能表达的任务相关上下文。
3. 统一直接末端执行器（EEF）控制与高层函数调用，并叠加残差上下文语义，使代码成为动作、推理、记忆的共享表示。
4. 推出 PyRUA-Coder 1.0：一个完全在仿真中训练、参数规模 27B 的开源机器人使用智能体，通过**残差上下文蒸馏**（Residual Context Distillation）与强化学习训练。
5. 在 5 个仿真基准上超越同规模推理型智能体，token 消耗低 18–45 倍，单轮推理约 1 秒；在未见基准与未见真机上零样本实时工作。

---

## 技术方案

### 核心思想

机器人使用智能体要同时兼顾实时执行与开放世界泛化，二者常被视为张力。作者的核心洞察是：显式推理之所以必要，很大程度上是因为主流动作表示是文本式的离散指令，模型必须"先把动作想清楚才能说清楚"。换成代码式动作表示后情况改变——可执行代码本身携带空间关系、时间依赖与组合逻辑（要移动到哪个物体、以什么顺序、多久、什么条件），显式 CoT 中的大量内容已被代码隐含表达，因此可以大幅削减。RCR 进一步指出：代码虽然强，但仍有表达不了的任务相关上下文，于是以行级语义标注的形式把这些"残差"补回来，而不是重新拉起一条完整的推理链。由此代码成为统一表示：直接 EEF 控制与高层函数调用都用代码写，残差上下文语义负责弥补上下文，两者并存。训练上完全在仿真中进行，用残差上下文蒸馏把大模型/教师中的上下文能力压入小一号的策略，再配合强化学习优化，最终得到一个 27B 的轻量开源智能体，既能在未见机器人、未见物理引擎上零样本工作，也能在真实双臂机器人上实时运行。

### 关键技术

| 技术 | 说明 |
|------|------|
| Residual Contextual Reasoning (RCR) | 以行级语义标注替代独立显式推理链，保留代码之外的任务相关上下文 |
| Code-based Action Representation | 代码动作表示编码空间关系、时间依赖与组合逻辑，使显式 CoT 冗余 |
| Unified Action/Reasoning/Memory | 代码作为动作、推理、记忆的共享表示 |
| Direct EEF Control + High-level Function Call | 直接末端执行器控制与高层函数调用统一在代码中表达 |
| Residual Context Distillation | 残差上下文蒸馏，将上下文能力从教师侧压缩进策略 |
| Reinforcement Learning | 强化学习训练策略，输出全部为可执行代码 |
| Simulation-Only Training | 完全在仿真中训练，无真机数据依赖 |
| Open-Weight 27B Model | 开源 27B 参数规模机器人使用智能体 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 模型规模 | 27B（开源） |
| 相对同规模推理型智能体的 token 消耗降低 | 18×–45× |
| 单轮推理时延 | 约 1 秒/轮 |
| 零样本任务成功率提升（RCR vs 纯代码生成，两个未见基准） | +6.6 pp 与 +12.1 pp |
| RoboTwin 2.0 成功率 | 57.1% |
| RoboTwin 2.0 对最强 VLA / world action 模型 | 3.8× |
| 仿真基准数 | 5 个 |
| 论文篇幅 | 21 页，11 图，7 表 |

---

## 实验结论

- **数据集/基准**: 5 个仿真基准 + 2 个未见基准（用于 RCR 零样本评估）+ RoboTwin 2.0（未见机器人与未见物理引擎）+ 真实双臂机器人部署
- **基线**: 同规模推理型智能体（reasoning agent）、纯代码生成（code-only generation）消融、最强的视觉-语言-动作（VLA）与 world action 模型
- **结果**: PyRUA-Coder 在 5 个仿真基准上优于同规模推理型智能体，token 消耗低 18–45 倍，约 1 秒/轮推理；RCR 相对纯代码生成在两个未见基准上零样本成功率提升 6.6 pp 与 12.1 pp；在含未见机器人与未见物理引擎的 RoboTwin 2.0 上成功率达 57.1%，为所评最强 VLA / world action 模型的 3.8 倍；同一策略在未见的真实双臂机器人上零样本、实时运行

---

## 局限性

- 全部训练在仿真中完成，仿真到现实的迁移依赖 RoboTwin 2.0 的未见机器人/物理引擎设置，真实世界长时程任务表现未系统评估（推断）。
- 仅在双臂机器人上做了零样本验证，复杂灵巧操作、动态物体、人类协同等场景未覆盖（推断）。
- 57.1% 的成功率意味着超过四成任务仍失败，瓶颈所在（感知、规划还是执行）摘要未拆解（推断）。
- 与 VLA/world action 模型的 3.8× 优势部分来自"仅在仿真基准上比较"，跨真实机器人硬件的直接对比缺失（推断）。
- RCR 的行级标注由谁提供（人工、模型还是规则）在摘要中未说明，生产化成本未知（推断）。
- 代码作为动作表示的可解释性收益与安全性（错误代码的执行后果）未讨论（推断）。

---

## 相关工作

- [[Chain-of-Thought]]
- [[Robot-Use Agent]]
- [[Code-as-Action]]
- [[End-Effector Control]]
- [[Residual Learning]]
- [[Knowledge Distillation]]
- [[Reinforcement Learning]]
- [[Vision-Language-Action Model]]
- [[RoboTwin]]
- [[Open-World Generalization]]

---

## 实现建议

- **实现难度**: 高（需要构造可执行代码动作空间、行级标注机制、仿真 RL 训练与蒸馏管线，并具备真机部署能力）
- **预期性能**: 相对同规模推理型智能体 token 消耗低 18–45 倍、约 1 秒/轮；RoboTwin 2.0 成功率 57.1%（为最强 VLA/world action 模型的 3.8 倍）；RCR 消融带来 +6.6 / +12.1 pp
- **适用场景**: 需要实时性与开放世界泛化的机器人使用任务；受 token 预算或推理延迟约束的具身智能体部署；无真机数据但具备仿真环境条件的团队
- **项目主页**: https://dagroup-pku.github.io/PyRUA-Lean/coder/
