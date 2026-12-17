---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, fluid-rendering, character-control, reinforcement-learning, water, surfing, balance, sigma-graph-2026, poster, sim-to-real]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.20106
---

# Learning Surfing-like Balance without Water Simulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Learning Surfing-like Balance without Water Simulation |
| **作者** | Hauk Nam, Changho Lee, Yoonsang Lee (Hanyang University) |
| **发表** | arXiv 2612.20106v1 · 2026-12-12 16:41 UTC · cs.GR · **SIGGRAPH 2026 Posters** |
| **链接** | [原文](https://arxiv.org/abs/2612.20106) · [项目页](https://cgrhyu.github.io/publications/2026-learning-surfing-like.html) |
| **DOI** | — |
| **代码** | 论文未明确说明 |
| **关联笔记** | [[2026-12-17-Daily-Paper-Search-Report]] · [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] |

---

## 核心贡献

> **不需要水模拟，也能学会在移动的支撑面上保持平衡。** 冲浪控制的难点不是「算水」，而是「在持续运动的支撑物上维持动态平衡」——本文证明通过**合适的控制结构与训练策略**，可以绕开流体建模。

1. **问题拆解**：
   - 在流体环境（water）中控制角色依然困难 —— 动力学复杂 + **模拟成本高**；
   - 冲浪尤其难：必须在**持续移动的支撑面**上维持平衡，缺少精确物理建模时控制很难稳定。
2. **方法：分层控制框架 + 阶段性训练**：
   - **低层策略 (low-level policy)**：从**部分关节目标**生成全身运动（partial joint targets → full-body motion）；
   - **高层策略 (high-level policy)**：根据**环境条件**调整这些关节目标（adapts targets based on environmental conditions）；
   - **Stage-based training scheme**：**逐步引入动态的冲浪板行为**（progressively introduces dynamic board behavior），而不是一开始就丢进全动态环境。
3. **关键结论：完全在非流体环境中训练**：
   - 训练全程**不包含流体模拟**；
   - 运行时（runtime）在**波浪条件下**的移动板上仍能维持稳定平衡。

### 为什么这篇值得收录（对渲染/技术美术的价值）

这是一篇**「反直觉省成本」**的工作，对实时制作管线意义明确：

| 若走物理路线 | 本文路线 |
|---|---|
| 角色 × 水面双向耦合模拟（SPH/level set + 角色控制器） | 角色策略在无水环境训练 |
| 每帧模拟开销随水域分辨率线性增长 | 角色控制开销与水无关 |
| 水面动一动，角色平衡就得重调 | 抗扰动（抗波浪噪声） |

**适用判断**：对于「角色站在/骑在水面物体上」的场景（冲浪、划船、浮筏、水上摩托、漂流的浮冰），**可以完全解耦水面模拟与角色平衡控制**，把复杂度从 O(模拟分辨率 × 角色) 降到 O(角色)。

---

## 技术方案

### 核心思想

把「平衡」当作**控制问题**而非「流体耦合问题」：环境的动态性通过**高层策略对目标关节的调整**来吸收，而不是通过真实的流体作用力传递。

```
环境观测 (波浪/板运动状态)
        ↓
   高层策略 (high-level policy)
   → 调整关节目标 (joint targets)
        ↓
   低层策略 (low-level policy)
   → 全身运动 (full-body motion)
        ↓
   角色在移动板上维持平衡

训练环境：非流体（stage-based 逐步加入动态板行为）
运行：真实波浪条件下稳定
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Hierarchical control** | 高层管目标、低层管全身，两级解耦 |
| **Partial joint targets** | 低层只接收部分关节目标 → 降低策略输出维度、提升稳定性 |
| **Environment-conditioned high-level policy** | 高层根据环境状态（浪高、板速）实时调整目标 → 吸收环境动态性 |
| **Stage-based training** | 课程式：先静态板 → 再低速 → 再动态波浪，避免早期崩溃 |
| **Fluid-free training** | 训练环境不含流体模拟 → 训练成本极低 |

---

## 公式

```math
% 分层策略结构（概念性表达）
\pi = (\pi_{\text{high}}, \pi_{\text{low}})

% 高层：环境状态 -> 关节目标调整
\tilde{q}^{\text{target}} = \pi_{\text{high}}\big(s_{\text{env}}, q_{\text{current}}\big)
\quad\text{（s}_\text{env}\text{ 包含波浪/板运动特征）}

% 低层：部分关节目标 -> 全身动作
a = \pi_{\text{low}}\big(s_{\text{body}}, \tilde{q}^{\text{target}}\big)

% 阶段性训练：课程调度
\mathcal{D}_{\text{stage}}(k) \;\text{中}\; \text{板动态强度} \; \uparrow \text{ 随训练进度递增}
```

> 注：以上为基于摘要的**概念性表达**，非原文逐字公式。

---

## 代码片段

```python
# 概念伪代码：分层 + 阶段性训练
import torch
import torch.nn as nn

class SurfBalancer(nn.Module):
    def __init__(self, n_joints):
        super().__init__()
        # 高层：环境状态 -> 部分关节目标
        self.high = nn.Sequential(
            nn.Linear(env_state_dim, 128), nn.ReLU(),
            nn.Linear(128, n_partial_joints),
        )
        # 低层：部分关节目标 + 身体状态 -> 全身动作
        self.low = nn.Sequential(
            nn.Linear(n_partial_joints + body_state_dim, 256), nn.ReLU(),
            nn.Linear(256, n_joints),
        )

    def forward(self, env_state, body_state):
        target = self.high(env_state)          # 高层：根据环境调整目标
        return self.low(torch.cat([target, body_state], -1))  # 低层：全身动作

# 阶段性训练：板的动态强度按 stage 递增
STAGE_BOARD_DYNAMICS = [0.0, 0.3, 0.6, 1.0]   # 静态 -> 动态波浪
for stage, dyn in enumerate(STAGE_BOARD_DYNAMICS):
    train_stage(model, board_dynamics=dyn, steps=per_stage_steps)
```

---

## 实验结论

- **数据集**: 训练在**非流体环境**中完成；评测在**波浪条件下的移动冲浪板**上
- **基线**: 需要水模拟的物理耦合控制方法（定性对比）
- **结果**:
  - 在**完全不训练流体模拟**的情况下，学到的策略在运行时于波浪条件下的移动板上**维持稳定平衡**；
  - 结论：冲浪式平衡**可以不显式建模流体动力学**而实现，前提是采用合适的控制结构与训练策略。

---

## 局限性

- 论文为 **SIGGRAPH 2026 Poster**（篇幅受限），缺少详细基准表与消融实验数据；
- **未与强基线做定量对比**（摘要只给定性结论）；
- 训练环境与真实波浪的**差距（sim-to-real gap）**未量化；
- 只针对**冲浪板**这一种支撑面泛化，其他漂浮物（船、浮冰、浮标）需重新训练；
- 论文未涉及**视觉表现**（角色与水的材质、泡沫、飞溅），对渲染侧仅是「控制架构」参考。

---

## 相关工作

- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — 对照：完整的物理多尺度两相流
- 概念：[[分层强化学习控制]] · [[冲浪平衡控制]] · [[课程学习]]

---

## 实现建议

- **实现难度**: **中** — 两层策略网络 + 课程式训练，RL 训练流程有工程量但无 graphics 特殊需求
- **预期性能**: 角色平衡策略推理开销小（两个 MLP 前向）；**省掉了角色×水的耦合模拟**，这是主要收益
- **适用场景**:
  - ✅ 冲浪、漂流、划船、浮冰、水上平台角色动画
  - ✅ 实时管线降本（角色动画不再依赖流体解算精度）
  - ⚠️ 需要真实水作用力反馈（角色改变水流、产生尾迹）—— 不适用
  - ❌ 角色需要精细水花交互（打湿、遮挡、水花遮挡镜头）—— 需另配粒子/泡沫系统
