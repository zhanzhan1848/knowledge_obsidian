---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, multimodal-agent]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.16979
tier: B
source: https://arxiv.org/abs/2612.16979
---

# FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation |
| **作者** | Siyu Yan, Yifan Chang, Jie Zhang 等 |
| **arXiv** | arXiv:2612.16979 |
| **链接** | [原文](https://arxiv.org/abs/2612.16979) · [PDF](https://arxiv.org/pdf/2612.16979v1) |
| **分类** | cs.CV |
| **发表** | 36 pages, including appendix. Project page: https://sgysy.github.io/figarchitect/ |
| **提交日期** | 2026-12-10T15:54:43Z |

---

## 核心贡献

> 提出 FigArchitect：一个多模态智能体"工作台"，让通用多模态模型围绕一个持久化的图形场景（graphical scene）不断构建与修改，从而直接产出原生可编辑的科学插图，绕开"先整图生成、再栅格转矢量"的重建式流程。

1. 引入 FigArchitect harness：通用多模态模型围绕一个持久化图形场景进行构建与修订，而非一次性生成整张图。
2. 用**分层契约**（hierarchical contract）把科学需求映射到区域（region）、组件（component）与关系（relationship）。
3. 模型依据当前场景、渲染预览（rendered preview）与运行时诊断（runtime diagnostics），自主在**原生绘制（native drawing）**、**Python 图表**与**可选素材工具**之间选择，并决定是**局部修补对象**还是**重建组件**。
4. 场景直接产出原生可编辑图，不经过整图图像生成，也不做栅格到矢量的重建。
5. 在基准分数之外补充**出版形态评估与可读性评估**，用以识别该方法在实际论文使用中的障碍。
6. 实验表明基于状态的工具使用与渲染反馈，可让低成本多模态模型构建高质量、可编辑的科学插图。

---

## 技术方案

### 核心思想

科学插图需要准确传达概念、公式、数据及其相互关系，既要让读者看懂，又要让作者能继续修改。传统"先生成后重建"管线先用文本到图像模型产出整图栅格草稿，再逆向恢复可编辑对象，这种方式难以同时保住科学细节与跨阶段一致性。FigArchitect 的做法是把"图"当成一个持续存在的场景状态而非一次性产物：一个通用多模态模型读写这个持久化场景，边看渲染预览、边读运行时诊断，边决定下一步动作。结构上用分层契约把论文的科学需求自上而下拆解为区域—组件—关系三层，使模型明确"哪个需求对应画面的哪一块、哪几个组件、它们之间是什么关系"。动作空间则分成三大类：直接调用原生绘图接口、生成 Python 图表代码、以及按需调用素材工具；修复策略上区分"局部 patch 已有对象"和"整体重建组件"，前者保护已正确的部分，后者避免小改牵动全局。因为场景本身就是图形对象树，最终输出天然可编辑，无需任何"图像→矢量"步骤。评测上除了常规基准分，还引入出版适用性与可读性的人工评估，以暴露真实投稿场景中的短板。

### 关键技术

| 技术 | 说明 |
|------|------|
| Persistent Graphical Scene | 持久化图形场景，模型读写状态而非生成整图 |
| Hierarchical Contract | 分层契约：科学需求 → 区域 → 组件 → 关系 |
| Rendered Preview Feedback | 渲染预览作为闭环反馈，供模型自检效果 |
| Runtime Diagnostics | 运行时诊断信息，帮助模型定位失败原因 |
| Native Drawing / Python Charts / Asset Tools | 三类可选执行后端，由模型按状态选择 |
| Patch vs Rebuild 决策 | 局部修补对象 vs 重建组件的策略选择 |
| Publication-Form & Readability Assessment | 出版形态与可读性人工评估，补充基准分数 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| CraftBench Overall 提升（vs 直接 SVG 生成，Qwen3.8 Flash） | +11.7% |
| FigureBench Overall 提升（vs 直接 SVG 生成，Qwen3.8 Flash） | +14.1% |
| 估算 API 成本（每图） | $1.852 → $0.121（约降低 93%） |
| 盲评任务数 | 120 个任务，3 位评审，6 个系统参与排名 |
| 盲评结果 | FigArchitect 获得最佳平均排名 |
| 论文篇幅 | 36 页（含附录） |

---

## 实验结论

- **数据集/基准**: CraftBench、FigureBench（科学插图生成基准）；120 任务盲评研究（6 个系统、3 位评审）
- **基线**: 直接 SVG 生成（direct SVG generation）、旗舰级 Codex–Astra 智能体；DeepSeek 亦与直接生成对比
- **结果**: 搭载 Qwen3.8 Flash 时，CraftBench 上 Overall 较直接 SVG 生成提升 11.7%，FigureBench 上提升 14.1%；同时优于旗舰 Codex–Astra 智能体，并在两个基准上都胜出，而每图估算 API 成本约降低 93%（$1.852→$0.121）；DeepSeek 同样优于直接生成；盲评中 FigArchitect 在 6 个系统里获得最佳平均排名

---

## 局限性

- 仅在两个基准（CraftBench、FigureBench）与 Qwen3.8 Flash / DeepSeek 等模型上验证，跨模型与跨基准的普适性未充分展示（推断）。
- 盲评样本为 120 个任务、3 位评审，平均排名虽为最佳但差距幅度未在摘要中给出（推断）。
- "出版形态与可读性评估"揭示的实用障碍未在摘要中具体列出，方法在复杂版式（如多子图、公式排版）上的表现不明（推断）。
- 依赖渲染预览与运行时诊断形成闭环，若目标输出格式不支持渲染（如某些矢量工具链），流程受限（推断）。
- 采用 Python 图表后端时，最终成图与论文排版（如字号、CMYK 色彩）之间的印刷级适配未讨论（推断）。
- 成本估算为"估算"值，未包含本地渲染/沙箱执行开销（推断）。

---

## 相关工作

- [[Multimodal Agent]]
- [[Editable Figure Generation]]
- [[Scientific Diagram Generation]]
- [[SVG Generation]]
- [[Text-to-Image]]
- [[Hierarchical Planning]]
- [[Code-as-Action]]
- [[CraftBench]]
- [[FigureBench]]
- [[Agentic Tool Use]]

---

## 实现建议

- **实现难度**: 高（需要实现持久化场景数据结构、分层契约、渲染闭环与多后端动作空间）
- **预期性能**: CraftBench Overall +11.7%、FigureBench Overall +14.1%（Qwen3.8 Flash）；每图估算成本从 $1.852 降至 $0.121
- **适用场景**: 论文投稿场景中自动生成可继续编辑的科学插图；低成本模型替代昂贵旗舰智能体的图形工作流
- **项目主页**: https://sgysy.github.io/figarchitect/
