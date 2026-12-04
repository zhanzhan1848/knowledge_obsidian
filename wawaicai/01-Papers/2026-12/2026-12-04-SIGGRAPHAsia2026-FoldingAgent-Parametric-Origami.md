---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, 参数化建模, 折纸, Agent, VLM, 程序合成]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2609.00377
---

# FoldingAgent: Inferring Parametric Origami Procedures from Demonstration Videos

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FoldingAgent: Inferring Parametric Origami Procedures from Demonstration Videos |
| **作者** | Maya Moriya, Sigal Raab, Yael Vinker, Tali Dekel |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（arXiv 2026-08-31, 2609.00377） |
| **链接** | [arXiv](https://arxiv.org/abs/2609.00377) · [ACM DOI](https://doi.org/10.1145/3829340.3842239) |
| **DOI** | 10.1145/3829340.3842239 |
| **代码** | 暂未公开（65 篇参考文献） |

---

## 核心贡献

> 提出 **FoldingAgent**：用预训练 VLM + 专用工具集，从**折纸演示视频**中直接推断出**显式的参数化折叠程序**，而非仅预测静态折痕图。

1. **Agentic 框架**：基于预训练视觉语言模型，配备一组**专用工具**，使 agent 能够：
   - **模拟几何变换**（simulate geometric transitions）
   - **验证物理合理性**（verify physical plausibility）
   - **检索与比对视觉内容**（retrieve and compare visual content）
   - **自我评估预测**（evaluate its own predictions）
2. **参数化空间定义**：定义了一个由**纸张几何** + **一组参数化折叠动作**构成的参数化空间。
3. **序列式而非静态**：不同于预测静态折痕图（crease pattern）的方法，agent **顺序执行**并具备**重新规划（re-plan）**能力，有效缓解多步折叠中固有的**误差累积**。
4. **弥合表征鸿沟**：目标是弥合"人类折纸知识主要通过非结构化视觉演示传播"与"计算方法通常依赖 crease pattern 或可执行参数化计划等结构化表征"之间的差距。

---

## 技术方案

### 核心思想

```
折纸演示视频
   ↓
VLM Agent（带工具）
   ├─ 工具: 几何变换模拟器（可执行折叠并渲染结果）
   ├─ 工具: 物理合理性验证器
   ├─ 工具: 视觉内容检索器
   └─ 工具: 自评估器
   ↓
参数化空间 = {纸张几何} ∪ {参数化折叠动作}
   ↓
顺序执行 + 重规划 → 折叠程序（可执行）
```

**核心洞见**：多步折叠是**序列决策**问题，每步的小误差会在后续步骤放大。静态预测（一次性出折痕图）无法自我纠错；agent 可以在观察到中间状态后**回退重规划**。

### 关键技术

| 技术 | 说明 |
|------|------|
| VLM Agent with Tools | VLM 负责推理，工具负责执行与验证 |
| Geometric Transition Simulator | 模拟折叠过程的几何变换 |
| Physical Plausibility Verifier | 验证折叠的物理可行性 |
| Visual Retrieval Tool | 检索比对视觉内容（从演示视频） |
| Self-evaluation | agent 评估自身预测 |
| Parametric Folding Action Space | 参数化折叠动作空间 |
| Sequential Re-planning | 顺序执行 + 重规划，抑制误差累积 |

---

## 公式

```math
\text{(1) 参数化折叠程序}\quad
\Pi = \big\langle\, G_0,\; (a_1, a_2, \dots, a_T) \,\big\rangle,
\qquad
a_t = (\text{crease\_line}_t,\ \text{mountain/valley}_t,\ \text{angle}_t)

\text{(2) 几何变换模拟}\quad
G_{t} = \mathcal{T}(G_{t-1}, a_t),\qquad
\mathcal{T} = \text{沿折痕的等距反射（isometric fold）}

\text{(3) Agent 决策（含重规划）}\quad
a_t = \pi\big(\text{VLM}(V_{1:T},\, \mathcal{H}_t), \;\text{tools}\big),
\quad
\mathcal{H}_t \ni \text{若 } \mathrm{Verify}(G_t) = \bot \text{ 则 } \mathrm{Replan}(a_{t-1})
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Conference Papers
- **场景**: 从演示视频推断参数化折叠程序
- **结果**: 能生成**可执行的参数化折叠程序**（而非静态 crease pattern）；顺序重规划缓解多步误差累积；向"人类折纸知识 ↔ 计算方法"的表征鸿沟迈进

---

## 局限性

- 依赖预训练 VLM 的推理能力，通用 VLM 对折纸几何的先验有限
- 折叠**动作空间**的完备性受限（未覆盖所有折纸技巧）
- 物理合理性验证器本身可能不准确
- 需要演示视频作为输入，依赖特定的拍摄条件

---

## 相关工作

- [[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]]
- [[参数化建模]]
- [[折纸]]
- [[程序合成]]
- [[VLM-Agent]]

---

## 实现建议

- **实现难度**: 高（agent 框架 + 几何模拟器 + 验证器工具链）
- **预期性能**: 离线推理，分钟级
- **适用场景**: **从视频反演参数化建模过程**——思路可迁移到其他"从演示推断参数化程序"的场景（折纸、装配、简单机械运动）
- **对墨鱼丸建议**: "静态预测 → 顺序执行 + 验证 + 重规划"这一范式，对任何**多步几何操作程序**（不只折叠）都是更稳健的架构，值得作为自研程序化建模代理的设计参考
