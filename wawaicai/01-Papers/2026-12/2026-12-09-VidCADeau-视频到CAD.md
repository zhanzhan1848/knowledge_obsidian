---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, CAD生成, CadQuery, 可执行程序, 多模态, 装配约束]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10776
---

# VidCADeau: Operation-Grounded Video-to-CAD Generation with Human-Derived Camera Motion

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VidCADeau: Operation-Grounded Video-to-CAD Generation with Human-Derived Camera Motion |
| **作者** | Jubran, Husam, Schiffmann, Jürg Alexander |
| **发表** | arXiv:2612.10776v1 2026/12/07 |
| **分类** | Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Graphics (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.10776) · [PDF](https://arxiv.org/pdf/2612.10776) |
| **备注** | 22 pages, 8 figures, 17 tables, including appendices |

---

## 核心贡献

> **CADeau**：从自然语言 + 多视角 RGB 生成**可执行的 CadQuery 程序**（而非只生成几何），配套 136,132 机械件渲染数据集；**VidCADeau**：从移动相机视频生成可执行程序，并引入**操作接地的视觉检索**与**反事实监督**。

---

## 摘要

Recovering editable parametric CAD models from video requires inferring not only object geometry but also the modeling operations supported by different viewpoints. We introduce VidCADeau, an operation-grounded framework that generates executable CadQuery programs from moving-camera observations. Our approach combines a pose-conditioned multiview encoder with causal operation-conditioned visual retrieval, enabling an autoregressive code model to access visual evidence relevant to the evolving CAD program. To further ground this process, we introduce counterfactual supervision derived from validated edits of source CAD programs, providing spatial evidence targets and operation-view observability supervision during training. We additionally construct a dataset of 9,796 synthetic 100-frame CAD videos using camera trajectories reconstructed from real human handheld inspections. On 1,088 independently verified-valid reference objects, our complete model achieves $95.08 \pm 1.88$% strict scoring validity and a ground-truth-frame F-score@0.05 of $0.2045 \pm 0.0169$ (mean $\pm$ sample standard deviation across two independent training seeds), the highest mean values among the four principal VidCADeau configurations and four external baselines. By evaluating geometry in its original coordinate frame, we explicitly account for discrepancies in object scale and placement, complementing conventional shape-normalized evaluation.

---

## 技术分析

### 问题定义

CAD 模型提供**可编辑几何**用于检查、修改、制造与仿真，但从**设计意图**生成 CAD 模型仍耗时。

关键选择：**生成可执行程序（CadQuery）而非直接生成 B-Rep 网格** —— 程序是**参数化、可编辑、可验证**的，这是 CAD 的本质。

### CADeau

| 要素 | 内容 |
|------|------|
| **输入** | 文本 + 多视角 RGB 图像 |
| **输出** | 可执行 CadQuery 程序 |
| **数据集** | 136,132 机械件，含 RGB 视图、深度图、物体掩码、渲染元数据 |
| **训练技巧** | 推理只需文本 + RGB；**深度预测作为训练期辅助几何监督** |

**关键数字**：

| 指标 | CADeau | 最优外部结果 | 变化 |
|------|------|------|------|
| 中位 Chamfer Distance | — | — | **降低 8.8×** |
| 中位 F-score@0.05 | **0.8164** | 0.2026 | **4.0×** |
| 中位 DINO 相似度 | **0.9227** | 0.7763 | +0.146 |

人工评测中 CADeau 被选为最佳。

### VidCADeau

| 要素 | 内容 |
|------|------|
| **输入** | 移动相机观测的视频 |
| **创新 1** | **姿态条件多视角编码器** + **因果操作条件视觉检索** —— 让自回归代码模型访问「与当前 CAD 程序演化相关」的视觉证据 |
| **创新 2** | **反事实监督** —— 来自「对源 CAD 程序做已验证编辑」的反事实数据，提供**空间证据目标**与**操作-视角可观测性监督** |
| **数据集** | 9,796 段 100 帧合成 CAD 视频，相机轨迹**从真实人工手持检查重建** |
| **结果** | 1,088 个独立验证有效参考物体上，**严格评分有效性 95.08 ± 1.88%**，GT 帧 F-score@0.05 = 0.2045 ± 0.0169 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 自回归程序生成：$O(L \cdot \text{cost/token})$，$L$ 为程序长度；**推理慢**（尤其 VidCADeau 需逐操作检索视觉证据） |
| **空间复杂度** | 多视角特征 + 视频缓存，显存压力大 |
| **算法复杂度** | 🔴 **高** —— 自回归代码生成 + 视觉检索 + 多视角编码 + 反事实监督 |
| **数值稳定性** | 🟡 **中** —— **程序生成的语法/语义有效性是核心难点**：需要约束解码或后置修复，否则代码不可执行。**95% 严格有效性**说明这是尚未解决的痛点 |
| **依赖项** | CadQuery（Python CAD 脚本）、OpenCascade（几何求值）、PyTorch、多视角编码器 |

### 批判性评估

**优点**：
- 「**生成程序而非网格**」是方向正确的 —— 可编辑性是 CAD 的核心价值；
- **深度作为训练期辅助监督**是聪明的多模态训练技巧：推理不需要深度，但训练时深度提供几何信号；
- **反事实监督**（从已验证编辑构造）巧妙地把「操作-视角可观测性」变成可训练信号；
- 相机轨迹**从真实人工手持检查重建** —— 训练分布贴近真实使用场景。

**风险**：
- ⚠️ **95% 有效性 = 5% 直接失败**，对生产级 CAD 生成仍不够；
- ⚠️ 需要**高质量 CAD-图像配对数据**，自建成本高（本文 13.6 万件渲染数据，合成为主）；
- ⚠️ F-score@0.05 = 0.20（VidCADeau GT 帧）说明**视频场景几何精度远低于静态 CADeau**。

### 可行性结论

✅ **CADeau 推荐实现 / ⚠️ VidCADeau 谨慎评估**

- **CADeau**：静态、多模态输入、输出可执行程序 —— 我们的 CAD 生成产品线可直接对标。**关键是「程序输出 + 有效性约束」**（可用 CadQuery 的语法校验 + 几何求值做 verifier 过滤）。
- **VidCADeau**：需要视频管线 + 反事实数据构造 + 操作级视觉检索，**工程量与数据成本都很高**，建议作为长期跟踪。

参考：PrimAsm / ABRA-CAD / BRepFacetGen（已在库，见 [[2026-12-05-DAILY-SUMMARY]]）形成**CAD 方向的方法谱系**。

---

## 相关笔记

- [[CAD程序生成]]
- [[CadQuery]]
- [[2026-12-09-UniCon-装配约束集学习]]
- [[2026-12-09-Validity-Assured-参数化实体再生]]

---

## 开源参考

- CadQuery: `pip install cadquery`（Python 参数化 CAD 脚本）
- 几何求值：OpenCascade (`OCP`/`pythonocc-core`)
- 参考开源：Text2CAD、CAD-Recode、CADDreamer（同任务基线）
- 数据格式：本文数据集含 RGB 视图 + 深度图 + 掩码 + 渲染元数据
