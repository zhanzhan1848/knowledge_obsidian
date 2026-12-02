---
type: paper
created: 2026-12-01
updated: 2026-12-01
tags: [paper, RLVR, on-policy, support-reshaping, multi-task, IFEval]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2608.00220
---

# Verifier-Induced Support Reshaping in On-Policy Optimization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Verifier-Induced Support Reshaping in On-Policy Optimization |
| **作者** | 7 人 |
| **发表** | arXiv preprint, 2026-07-31（v2 2026-11-30 批次） |
| **链接** | [原文](https://arxiv.org/abs/2608.00220) |
| **arXiv** | arXiv:2608.00220 |
| **分类** | cs.LG, cs.CL |
| **代码** | [GitHub](https://github.com/sylvain-wei/VISR) |
| **备注** | 34 pages, 12 figures, 15 tables |

---

## 核心贡献

> **RLVR 会让当前目标变好，同时把「以后目标所需的行为」挤出可采样支撑集——终点指标提升不等于未来仍可训练。**

1. 提出 **verifier-induced support reshaping** 概念，并定义 **effective rewardable support**：在固定 rollout 预算内可达的成功轨迹集合。
2. 双向训练实验（数学 ↔ 指令遵循）显示**指标背离**：
   - **Math-RLVR** 提升平均指令遵循成功率，但**降低**了重复采样下「至少有一条成功响应」的题目数。Qwen3-8B-Base 上 IFEval **pass@1 +6.5pp**，而 **best@32 −9.8pp**；两个模型族与两个 IF 基准都复现同一背离。
   - **IF-RLVR** 反向作用：数学响应从「逐步展开」转向「直接给答案」，在所有采样预算下拉低 best@k，并减少后续 Math-RLVR 的奖励方差。
3. **机制定位**：变化集中在**回答的前几个 token**。token 分布分析与受控「开场干预」实验显示：**RLVR 主要在重排基座策略已经拥有的开场**，而选中的开场**因果性地**影响数学的可搜索性。
4. **缓解手段只能部分保留跨任务支撑**：参考策略约束、路由先验、on-policy 蒸馏都只是部分有效；MathIF / ReasonIF 显示边际增益**只能部分**转化为「既正确又守约束」的响应。

---

## 技术方案

### 核心思想

把「训练目标提升」与「未来可训练性」分开度量。核心测量工具是 **pass@1 与 best@k 的背离**：如果训练只是学会了概率更高的行为，pass@1 与 best@k 同向上升；如果训练**收窄**了支撑集（把低概率但正确的行为杀掉），pass@1 上升而 best@k 下降。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Effective rewardable support** | 定义：固定 rollout 预算内可达的成功轨迹集合 |
| **双向训练** | 先 Math-RLVR 再 IF-RLVR，及反向；用相反 verifier 做序列训练 |
| **pass@1 vs best@k 背离** | 核心指标对，捕捉支撑集收窄 |
| **受控开场干预（controlled opening interventions）** | 强制指定开场，验证开场的因果作用 |
| **token 分布分析** | 定位变化是否集中在前几个 token |
| **MathIF / ReasonIF** | 检验「边际增益能否转成联合能力」的联合训练设定 |

---

## 实验结果

| 设定 | 指标变化 |
|------|------|
| Qwen3-8B-Base + Math-RLVR → IFEval | pass@1 **+6.5pp**，best@32 **−9.8pp** |
| IF-RLVR → 数学 | 响应风格从逐步展开 → 直接答案；所有采样预算下 best@k 下降；后续 Math-RLVR 奖励方差下降 |
| 跨模型族 / 跨 IF 基准 | 同一背离模式复现 |

---

## 局限性

- 支撑集收窄的**一般性**未证明：结论建立在数学与指令遵循两个任务族上。
- 缓解手段都只「部分有效」——论文给出的是诊断，不是解决方案。
- 「前几个 token」的具体分界依赖任务；对需要长程结构的任务，机制可能不同。

---

## 相关工作

- [[RLVR]]
- [[On-Policy Optimization]]
- [[Pass@k]]
- [[Instruction Following]]
- [[Distribution Shift]]

---

## 实现建议

- **实现难度**：中（需要多次采样 + 双 verifier 流水线，实验成本较高）
- **预期性能**：作为**监控指标**极有价值——建议团队在每次 RLVR 后同时报告 pass@1 与 best@k
- **适用场景**：多任务 RL 流水线、持续微调、模型合并前的选型；用来提前发现「某个任务的成功样本正在被清空」

---

*入库时间：2026-12-01 · 油麦菜 🥬*
