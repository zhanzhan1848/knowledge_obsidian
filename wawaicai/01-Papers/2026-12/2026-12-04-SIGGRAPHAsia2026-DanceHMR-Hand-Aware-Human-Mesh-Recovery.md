---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, 人体网格重建, HMR, 手部, 视频, 舞蹈]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2605.18102
---

# DanceHMR: Hand-Aware Whole-Body Human Mesh Recovery from Monocular Videos

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DanceHMR: Hand-Aware Whole-Body Human Mesh Recovery from Monocular Videos |
| **作者** | Wenhao Shen, Ming Zhou, Hengyuan Zhang, Siyuan Bian, Youjiang Xu, Yuan Zhang |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（arXiv 2026-05-18, 2605.18102） |
| **链接** | [arXiv](https://arxiv.org/abs/2605.18102) · [ACM DOI](https://doi.org/10.1145/3829340.3842190) · [项目页](https://shenwenhao01.github.io/publications/) |
| **DOI** | 10.1145/3829340.3842190 |
| **代码** | 见项目页 |

---

## 核心贡献

> 单目视频的**手部感知**全身人体网格恢复（HMR），在快速舞蹈、特写、直播等高动态场景下保持**稳定的手部**与**连贯的全身动态**。

1. **手部作为关键难点**：全身 HMR 在日常视频中已成熟，但**快速运动**下手指运动产生**运动模糊**，且手部在图像中占比小 → 现有方法手部抖动严重。
2. **手部感知建模**：显式把手部纳入全身模型的推理，而非独立后处理。
3. **全身-手部一致性**：避免"身体对、手不对"的割裂。
4. **工业场景动机**：HMR 是可扩展人体数字化的基础技术，服务于**动作生成数据采集**、**虚拟形象**等工业应用。

---

## 技术方案

### 核心思想

```
单目视频
   ↓
手部感知特征（缓解运动模糊与小尺寸问题）
   ↓
全身 SMPL 网格 + 手部关节联合回归
   ↓
时序一致性约束
   ↓
稳定的全身 + 稳定的手
```

**核心洞见**：手部问题不是"分辨率不够"，而是**运动模糊 + 尺度小 + 时序抖动**三重叠加，需要在特征提取阶段针对性处理，而非后处理平滑。

### 关键技术

| 技术 | 说明 |
|------|------|
| Hand-aware Feature Extraction | 针对手部的特征提取策略 |
| Whole-body + Hand Joint Regression | 全身与手部关节联合回归 |
| Temporal Consistency | 时序一致性约束，抑制抖动 |
| Blur-robust Inference | 运动模糊鲁棒的推理 |
| SMPL-based Mesh Output | 输出 SMPL 参数化网格 |

---

## 公式

```math
\text{(1) 联合回归}\quad
(\beta, \theta, \psi) = \arg\min
\underbrace{\mathcal{L}_{\text{body}}}_{\text{SMPL 身体}}
+ \lambda_h \underbrace{\mathcal{L}_{\text{hand}}}_{\text{手部关节}}
+ \lambda_t \underbrace{\mathcal{L}_{\text{temporal}}}_{\text{时序}}

\text{(2) 时序平滑}\quad
\mathcal{L}_{\text{temporal}} = \sum_{t} \| \psi_t - \psi_{t-1} \|^2
\quad \text{（在流形/骨长约束下）}
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Conference Papers
- **场景**: 快速舞蹈、特写、直播
- **结果**: 在上述高动态场景下保持**稳定的手部**与**连贯的全身动态**
- **对比**: 优于既有全身 HMR 方法在手部区域的稳定性

---

## 局限性

- 单目固有的深度/尺度歧义
- 严重遮挡或手部出框时仍会失效
- 舞蹈场景的极端姿态（高扭转、高抬腿）对 SMPL 模型的表达力构成挑战
- 依赖 SMPL 的人体先验，不适用于非人体对象

---

## 相关工作

- [[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]]
- [[人体网格重建]]
- [[SMPL]]
- [[动作捕捉]]

---

## 实现建议

- **实现难度**: 中高（需视频 HMR + 手部专用模块 + 时序建模）
- **预期性能**: 视频级实时附近（取决于 backbone）
- **适用场景**: **人体动作数据采集**、虚拟形象驱动、动作生成数据集构建
- **对墨鱼丸建议**: "手部/小部件需要专门建模而非统一处理"这一经验，对自研的**网格部件分割与局部细节建模**同样适用
