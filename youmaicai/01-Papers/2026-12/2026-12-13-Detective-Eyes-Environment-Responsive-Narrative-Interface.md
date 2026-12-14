---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, vlm]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17120
tier: B
source: https://arxiv.org/abs/2612.17120
---

# Detective Eyes: Environment-Responsive Narrative Interfaces that Turn Looking into Storytelling

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Detective Eyes: Environment-Responsive Narrative Interfaces that Turn Looking into Storytelling |
| **作者** | Qing Zhang, Thad Starner, Yuta Itoh 等 |
| **arXiv** | arXiv:2612.17120 |
| **链接** | [原文](https://arxiv.org/abs/2612.17120) · [PDF](https://arxiv.org/pdf/2612.17120v1) |
| **分类** | cs.HC |
| **发表** | arXiv preprint |
| **提交日期** | 2026-12-10T17:08:58Z |

---

## 核心贡献

> 提出 Detective Eyes：一个由移动端摄像头姿态驱动、无需显式提示词即可持续推进侦探叙事的人机界面，把"观看行为"（朝向、停留、移动）直接变成叙事的控制信号。

1. 把"看"本身作为隐式控制通道：摄像机的方向（camera direction）、停留时长（dwell）与移动（movement）共同驱动一个持续的侦探叙事，无需用户下达显式指令。
2. 提出 **BOI（Beyond-of-Interest）线索搜寻**机制，用于在实时探索速度下挖掘周边视野中的线索。
3. 设计**延迟感知的快—慢混合 VLM 管线**（latency-aware fast-slow hybrid VLM pipeline）：轻量 VLM 做逐帧扫描与战术性移动路由，大模型负责散文式叙事合成，并配合**可修订的六字段记忆**（revisable six-field memory）。
4. 引入**校准化有限虚构约束**（calibrated limited-fiction constraint）以控制叙事边界。
5. 通过两项研究同时验证"校准化日常虚构"与"结构化编排"两个维度的价值。

---

## 技术方案

### 核心思想

推理小说家擅长把任何日常场景都看成非平凡，从被习惯性知觉过滤掉的细微痕迹中提取叙事张力。而把 VLM 直接用于连续第一人称视频时，典型失败模式是：要么反复描述画面中占主导地位的 ROI（前景区域），要么产生脱离画面的剧情漂移。Detective Eyes 的做法是把交互界面本身当作叙事引擎。系统以手机摄像头为条件，摄像机的朝向、停留与移动不再是"被动采集的信号"，而是"主动表达的意图"：用户看向哪里、停留多久、如何移动，都会即时改变正在展开的侦探故事。为了在实时探索速度下捕捉到周边线索，系统采用 BOI 线索搜寻，让轻量 VLM 快速扫帧并给出战术性的移动路由建议；再由更大的模型完成最终散文叙事，并维护一份可被修订的六字段记忆，使故事保持连贯同时允许随新线索重写。整体叙事被限制在"校准化的有限虚构"内——既保留虚构的趣味，又维持与真实场景的可连接性。

### 关键技术

| 技术 | 说明 |
|------|------|
| Camera-Conditioned Interface | 摄像头方向/停留/移动作为隐式叙事控制信号，无需显式提示 |
| BOI (Beyond-of-Interest) Clue Foraging | 超越显著兴趣区，搜寻周边线索 |
| Latency-Aware Fast-Slow Hybrid VLM Pipeline | 快慢分离：轻量 VLM 帧扫描 + 战术移动路由；大模型做叙事合成 |
| Revisable Six-Field Memory | 可修订的六字段记忆结构，支撑多轮连贯与重写 |
| Calibrated Limited-Fiction Constraint | 校准化的有限虚构约束，界定叙事自由度边界 |
| Narrative Drift Mitigation | 缓解无依据的剧情漂移（推断，基于问题设定） |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 被试内对比研究 | N=48，4 段 80 秒片段 |
| 对照条件数 | 3（结构化叙述者、匹配的单体 limited-fiction 叙述者、事实型叙述者） |
| 偏好结果（80 秒片段） | 20 偏好结构化、19 偏好单体、9 无偏好；p=.760 |
| 现场移动部署研究 | N=20，每人约 2 分钟会话 |
| 现场结果 | 20/20 认为叙述让周围环境更有趣；19/20 认为相机方向影响了故事 |
| 感知重复性 | 两个 limited-fiction 叙述者均显著降低相对事实叙述的感知重复性，同时保持可比的自然场景关联 |

---

## 实验结论

- **数据集/基准**: 两项用户研究——(1) 平衡顺序的被试内对比研究（N=48，4 段 80 秒片段，三条件对比）；(2) 现场移动端部署研究（N=20，~2 分钟/次）
- **基线**: 匹配的单体 limited-fiction 叙述者（monolithic narrator）与事实型叙述者（factual narrator）
- **结果**: 两种 limited-fiction 叙述者相对事实叙述显著降低感知重复性，同时维持可比的自然场景关联；在预设偏好终点上，结构化编排与单体叙述者打平（20 vs 19，9 无偏好，p=.760）；现场部署中全部 20 名参与者认同叙述提升了环境趣味性，19/20 认同相机方向影响故事；但多轮连贯性与"是否注意到被忽略细节"在用户间差异明显

---

## 局限性

- 结构化编排与单体叙述者在偏好终点上无显著差异（p=.760），说明"结构化编排"这一复杂机制的增量价值尚未被实验证实（作者自身结论）。
- 现场研究样本量小（N=20，每会话仅约 2 分钟），多轮连贯性与细节察觉能力因人而异，个体差异未建模（推断）。
- 研究以 80 秒片段为主要评估单元，长时程使用中的叙事漂移、记忆膨胀与安全性未评估（推断）。
- 需要额外硬件（手机端摄像头 + 端上/云端双模型），部署成本与算力约束未讨论（推断）。
- 实验面向第一人称日常场景，向游戏化叙事、AR 助手等方向的迁移性未验证（推断）。
- 有限虚构约束可能限制叙事多样性，摘要未报告用户对虚构边界的具体感受（推断）。

---

## 相关工作

- [[Vision-Language Model]]
- [[Egocentric Video]]
- [[Human-Computer Interaction]]
- [[Interactive Narrative]]
- [[Region of Interest]]
- [[Fast-Slow Inference]]
- [[Augmented Reality]]
- [[Curiosity-Driven Exploration]]
- [[Limited Fiction]]

---

## 实现建议

- **实现难度**: 中—高（需双层 VLM 调度、延迟感知管线、六字段可修订记忆与 BOI 线索搜寻逻辑）
- **预期性能**: 感知重复性显著低于事实叙述；80 秒片段上用户偏好与单体叙述者持平（p=.760）；现场 20/20 认为环境更有趣、19/20 认为相机方向影响故事
- **适用场景**: 移动端"看即故事"的日常环境叙事体验、AR 探索陪伴、步行/旅行中的情境化叙事交互
