---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, video-editing, agent, point-tracks]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17336
tier: B
source: https://arxiv.org/abs/2612.17336
---

# Agentic Video Motion Editing with Point Tracks

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Agentic Video Motion Editing with Point Tracks |
| **作者** | Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu |
| **arXiv** | arXiv:2612.17336 |
| **链接** | [原文](https://arxiv.org/abs/2612.17336) · [PDF](https://arxiv.org/pdf/2612.17336v1) |
| **分类** | cs.CV, cs.AI |
| **发表** | Project page: https://agentic-video-motion-editing.github.io/ |
| **提交日期** | 2026-12-10T18:59:33Z |

---

## 核心贡献

> 提出一个 agentic 框架做文本驱动的视频运动编辑：编码 agent 用视觉工具测出源视频的点轨迹并编写代码把源轨迹转换为目标轨迹，再由 track-conditioned 的 video-to-video 模型生成编辑后视频。

1. 明确指出许多视频编辑改变的是「发生什么」而非「看起来如何」——例如一记传球应到达另一名球员，或一颗球应击倒全部十个球瓶；这类运动编辑必须改变动作及其引发的物理事件，同时保持视频其余部分不变。
2. 提出文本驱动的视频运动编辑 **agentic 框架**：一个 **coding agent** 使用视觉工具把源视频的运动测量为**点轨迹**（point tracks），并编写代码把这些源轨迹转换为符合 prompt 的目标轨迹。
3. 使用 **track-conditioned video-to-video 模型**生成编辑后的视频：目标轨迹指定每个被跟踪点移动到哪里，因此模型是「跟随」编辑而不是从文本中「推断」编辑；未改动的轨迹则保持场景其余部分不变。
4. 最后由 agent 的一个**全新 session** 复查结果，若用户认可则修订轨迹（iterate）。
5. 在动作、交互、物理事件三类编辑任务上，相比开源视频编辑器与商业视频生成模型，编辑准确率与场景保持（preservation）均有提升。

---

## 技术方案

### 核心思想

现存的基于指令的编辑器与视频生成模型在「运动类编辑」上表现不佳，因为这类编辑要求同时满足两个约束：被编辑的运动必须真的改变，并保持场景其余部分完好。传统文本生成模型要同时推断「改什么」与「怎么动」，而自然语言既难精确描述运动学目标，又容易引发整帧重绘导致场景漂移。本文的做法是把运动编辑问题从「文本条件生成」改写为「几何轨迹编辑」：首先由一个 coding agent 调用视觉工具在源视频上测量运动，得到逐点轨迹；随后 agent 编写代码，把这些源轨迹按 prompt 转化为目标轨迹——例如让球的轨迹延伸到另一名球员的位置；接着由 track-conditioned 的 video-to-video 模型执行渲染，模型依据显式轨迹执行编辑，未被修改的轨迹自然保证场景其余部分保持不变；最后开启一个新的 agent session 复查成片，若用户认可则进一步修订轨迹。核心分离是：**轨迹决定「运动」，扩散模型负责「外观」**。

### 关键技术

| 技术 | 说明 |
|------|------|
| Coding Agent + Vision Tools | 用视觉工具测量源视频运动，输出点轨迹 |
| 源轨迹→目标轨迹的程序化转换 | agent 写代码把源轨迹映射为符合 prompt 的目标轨迹 |
| Track-Conditioned Video-to-Video | 以目标轨迹为条件的视频到视频生成模型执行编辑 |
| 未改动轨迹保持 | 保持未编辑轨迹原样，从而保留场景其余内容 |
| 新 session 复查迭代 | 开启全新 agent session 复查结果，用户认可后修订轨迹 |
| Agentic 闭环 | 测量→编程→生成→复查→修订的完整闭环 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 编辑任务类别 | 动作（actions）、交互（interactions）、物理事件（physical events） |
| 对比对象 | 开源视频编辑器、商业视频生成模型 |
| 评价维度 | edit accuracy、preservation（保持度） |
| 项目页 | https://agentic-video-motion-editing.github.io/ |

---

## 实验结论

- **数据集/基准**: 覆盖三类编辑任务的评测集——动作编辑、交互编辑与物理事件编辑（摘要未给出具体数据集名称）
- **基线**: 开源视频编辑器（open video editors）与商业视频生成模型
- **结果**: 在 edit accuracy 与 preservation 两项指标上均优于上述基线；项目页：https://agentic-video-motion-editing.github.io/

---

## 局限性

- 摘要**未给出任何量化数值**（无具体百分比、分数或用户研究规模），仅作定性描述「有提升」，因此提升幅度无法判断（推断）。
- 未说明所用 track-conditioned video-to-video 模型是自研还是复用已有模型，也未披露点轨迹工具的具体实现（推断）。
- 依赖 agent 编写代码正确完成「源轨迹→目标轨迹」的映射，对复杂运动学语义（如「击倒全部十个球瓶」）的泛化能力未评估（推断）。
- 「用户认可后再修订轨迹」意味着存在人工交互环节，自动化程度与交互轮次成本未量化（推断）。
- 轨迹驱动的编辑天然适合有明确运动轨迹的物体，对全局形变、非刚体、场景级重绘的表达能力有限（推断）。
- 未报告失败案例分析与编辑成功的判定标准（推断）。

---

## 相关工作

- [[Video Editing]]
- [[Video-to-Video Generation]]
- [[Point Tracks]]
- [[Agentic Coding]]
- [[Text-Driven Motion Editing]]
- [[Video Diffusion Models]]
- [[Scene Preservation in Editing]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 在动作/交互/物理事件三类编辑任务上，edit accuracy 与 preservation 均优于开源视频编辑器与商业视频生成模型；摘要未提供量化数值与可复现配置（无代码链接，仅有项目页）
- **适用场景**: 体育赛事与影视特效中的运动类编辑、需要「只改动作不改场景」的精确视频编辑；项目页：https://agentic-video-motion-editing.github.io/
