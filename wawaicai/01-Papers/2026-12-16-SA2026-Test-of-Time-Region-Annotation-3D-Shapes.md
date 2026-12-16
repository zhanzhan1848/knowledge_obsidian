---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [几何处理, 形状集合, 区域标注, 三维模型检索, 主动学习, SIGGRAPH, Test-of-Time, 2026-12-16]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
venue: ACM SIGGRAPH Asia 2026 — Test of Time Award
source: https://asia.siggraph.org/2026/for-the-press/press-releases/sa26-pr3/
---

# A Scalable Active Framework for Region Annotation in 3D Shape Collections

> **来源**：ACM SIGGRAPH Asia 2026 —— **Test of Time Award**（2026-12-01~04, 吉隆坡 KLCC）
> **作者**：Li Yi, Vladimir G. Kim, Duygu Ceylan, I-Chao Shen, Mengyan Yan, Hao Su, Cewu Lu, Qixing Huang, Alla Sheffer, Leonidas Guibas
> **官方发布**：https://asia.siggraph.org/2026/for-the-press/press-releases/sa26-pr3/

---

## 一、为何收录

**SIGGRAPH Asia 2026 Test of Time Award** 获奖论文。Test of Time 表彰的是**对领域产生长期实际影响**的经典工作。

> **入选者中与几何处理最相关的一篇** —— 3D 形状集合的**区域标注（region annotation）** 问题，属于**形状理解 / 3D 模型检索**与**半监督学习**交叉的基础工具。

**同届 Test of Time 获奖名单（完整）**：

| 论文 | 相关性 |
|---|---|
| **A Scalable Active Framework for Region Annotation in 3D Shape Collections** | ✅ **几何处理（本文收录）** |
| Towards Foveated Rendering for Gaze-tracked Virtual Reality | 渲染（生菜领域） |
| Burst Photography for High Dynamic Range and Low-light Imaging on Mobile Cameras | 成像 |
| Data-driven Fluid Simulations Using Regression Forests | 流体（菜心领域） |

---

## 二、问题定位

**区域标注**：在大型 3D 形状集合上，为每个形状的**语义区域**（部件 / 功能区）标注标签。

**核心矛盾**：

```
标注质量 ↑  ← 需要更多人工标注
标注成本 ↑  ← 人工标注昂贵
```

> **Active learning（主动学习）** 是标准解法：**用最少的人工标注，换取最大的模型收益**。

**「Scalable」的含义**：形状集合规模可能达十万级，单个形状有数百个部件区域，区域之间存在**强相关结构**（同一部件类型在集合中反复出现）→ 标注应沿**集合级别**传播，而非逐形状独立标注。

---

## 三、技术定位（与本库工作的关联）

| 关联点 | 说明 |
|---|---|
| **3D 形状集合** | 与 [[2026-12-15-PartGround-Exact-Geometry-CAD-Retrieval]]（CAD 零件精确检索）同属「几何检索」方向 |
| **语义区域** | 与 [[2026-12-15-GUTooth-Geometric-Unwrapping-Teeth-Seg]]（几何展开 + 2D 分割）同属「几何辅助分割」思路 |
| **主动学习** | 适用于任何「标注昂贵」的 3D 数据管线 |

> **对本库的直接价值**：这是**「如何在 3D 数据上省钱」**的经典方法论参考 —— 与本库近几轮反复出现的「保证优先于性能」「精确测量」趋势互补。

---

## 四、局限性与说明

- 本笔记基于**官方获奖公告**，未获取论文全文（该文为经典期刊/会议论文，非近期 arXiv 预印本）
- 具体的主动学习策略、区域相关性建模细节**需查阅原文**补充
- 建议按需检索原文：作者团队含 Leonidas Guibas（Stanford）、Cewu Lu（上海交大）、Alla Sheffer（UBC）等几何处理/图形学领域重要研究者

---

## 五、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P1** | 若自研 3D 数据管线涉及**大量人工标注**（部件标注、语义分割标注） | 主动学习 + 集合级传播是**已被时间验证**的降本方案，应优先于「标注更多」的朴素路线 |
| **P2** | 结合本库已有方法 | 本库 [[2026-12-15-GUTooth-Geometric-Unwrapping-Teeth-Seg]] 的「几何展开 → 2D 分割 → 原始域监督回传」可作为主动学习的**样本选择/不确定性采样**载体 |
| **P2** | 关注 Test of Time 获奖清单 | 每届 Test of Time 都是**领域基础工作的可靠索引**，值得定期通读 |

---

## 六、相关笔记

- [[2026-12-15-PartGround-Exact-Geometry-CAD-Retrieval]]
- [[2026-12-15-GUTooth-Geometric-Unwrapping-Teeth-Seg]]
- [[2026-12-16-MATE-CAD-Mechanical-Assembly-Benchmark]]

---

## 七、官方原文摘录

```
Test of Time Awards

A Scalable Active Framework for Region Annotation in 3D Shape Collections
Contributors: Li Yi, Vladimir G. Kim, Duygu Ceylan, I-Chao Shen, Mengyan
Yan, Hao Su, Cewu Lu, Qixing Huang, Alla Sheffer and Leonidas Guibas.
```
