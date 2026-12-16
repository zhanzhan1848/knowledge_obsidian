---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [几何处理, 程序化建模, 逆向程序化, DSL, 建筑立面, 元素级参数化, 图像到三维, arXiv, 2026-12-16]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.25137
venue: arXiv preprint (cs.CV)
source: https://arxiv.org/abs/2612.25137
---

# SELFPro: Single Image to Editable Element-Level Facade Programs

> **来源**：arXiv [2612.25137](https://arxiv.org/abs/2612.25137)（v1, 2026-12-15）
> **作者**：Jiyeon Han, Hiroo Maruyama, Lang Sheng Yun (Glodon), Ali Mahdavi-Amiri, Hao Richard Zhang (Simon Fraser University)

---

## 一、问题定义

**逆向程序化建模（inverse procedural modeling）**的目标：从图像恢复**可编辑的程序**，而非仅恢复几何。

**已有方法的三重局限**：

| 局限 | 说明 |
|---|---|
| **仅 2D 语义分割** | 视觉侧方法输出语义图，**不可编辑** |
| **依赖预定义资产库 / 有限参数形式** | 程序化方法虽可编辑，但表达力受限（矩形细分、粗粒度几何属性） |
| **重复实例识别依赖人工** | 需要预分割 + 规则化的布局、用户引导的分组，或交互式选择 |

> **核心矛盾**：大小相近的元素可能内部结构不同；结构相同的元素可能因反射/遮挡/检测误差而看起来不同 → **重复检测本身是模糊的**。

---

## 二、核心贡献

1. **分层表示**：facade 级布局规格 + **元素级领域特定语言（DSL）**，支持窗、阳台、凸窗（oriel）的复杂几何
2. **类别特定推理管线**：每个元素 DSL 配一个适合其视觉线索的推理方案
3. **重复发现 + 参数程序共享**：结构相同实例共享同一参数程序 → 支持**细粒度一致编辑**与**全局结构修改**
4. **递归 pane-tree 预测器**：恢复窗扇层级结构

---

## 三、技术方案

### 3.1 分层表示

```
Facade 级规格
├── 楼层（floor）与开间（bay）组织
├── 元素放置
└── 对共享元素程序的引用
        ↓
元素级 DSL
├── 窗 DSL：支持曲线边界轮廓 + 内部组合式细分
├── 阳台 DSL：栏杆类型 / 平面形状 / 配置
└── 凸窗 DSL：跨楼层跨开间 / 平面形状 / 蒙皮类型
```

> **BIM 实践依据**：facade 元素按**组件类别**区分，因为它们的外观与重复模式不同。

### 3.2 推理流程

```
单张图像
  ↓
语义分割 + 深度估计
  ↓
facade 布局恢复（楼层/开间）+ 元素检测
  ↓
元素分组（结构相似性 + 外观 + 空间关系）
  ↓
元素专属 DSL 恢复
  ├── 窗：结构感知的重复发现 + 递归 pane-tree 预测器
  ├── 阳台：按外观分组 + 栏杆类型/平面形状/配置分类
  └── 凸窗：由深度预测占用的 楼层×开间 单元 + 开放词汇检测
  ↓
编译为可编辑的 3D facade 程序
```

### 3.3 窗的重复发现（关键难点）

- 按**几何证据**（图像线索）分组
- 用**预测的结构特征 + 对称性**精化分组
- **无需人工指定的组或类型对应**

### 3.4 凸窗的定位

凸窗可能**跨多个楼层与开间** → 用**单目深度**预测其占用的 楼层×开间 单元 + 开放词汇检测 oriel-like 结构。

---

## 四、算法复杂度与实现难度

| 项 | 评估 |
|---|---|
| **算法复杂度** | 推理阶段（图像 → 程序）由组件网络决定；**DSL 评估/编译阶段**为程序求值，复杂度取决于程序大小 |
| **实现难度** | **中–高**。需要：递归 pane-tree 结构预测、实例分组与对称性推理、开放词汇检测、三类 DSL 的设计与实现 |
| **数值稳定性** | DSL 求值通常涉及裁剪、放样、布尔 —— 布尔运算在窗框/阳台等薄壁结构处是脆弱点 |
| **依赖项** | 自研深度估计、开放词汇检测（OWL-ViT 类）、自研 DSL 解释器 |

---

## 五、实验结论

| 对比对象 | 结果 |
|---|---|
| **vs 前代参数化基线** | 表达力更强，结构恢复更好 |
| **vs GPT-6 Astra Light** | 元素**放置**相当；**窗扇结构恢复更准确**；程序**每次编辑所需修改量远少**；运行时间约为 **1/9** |

> **关键指标**：不是「生成得像不像」，而是「**编辑一次需要改多少**」—— 这正是程序化建模的核心价值主张。

---

## 六、局限性

- 仅处理**建筑立面**这一垂直场景，通用性有限
- 依赖多个专用组件网络（分割/深度/开放词汇检测/pane-tree），**工程复杂度高**
- 单图输入下，**被遮挡元素的内部结构不可恢复**
- 「重复实例共享程序」的假设在**有意设计差异**的建筑中会失败

---

## 七、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 采纳「**以『编辑成本』而非『生成相似度』作为程序化建模的核心指标**」 | 若自研程序化/3D Coding 系统，这个指标能真正反映生产价值（**编辑 1 次 vs 9 次**的差距极具说服力） |
| **P1** | 借鉴「**共享参数程序 + 重复发现**」范式 | 适合工业零件族、模块化家具、管件系列等**重复结构**场景 |
| **P1** | 借鉴「**元素级 DSL + 组件类别划分**」的分层设计 | 按组件类别分派专属推理方案，比单一通用模型更准 |
| **P2** | 借鉴「**递归 pane-tree**」的层级结构预测 | 层级化几何结构的恢复，可迁移到其他嵌套结构（如折叠机构、桁架） |

---

## 八、相关笔记

- [[2026-12-15-Dust-Sand3D-Code-Based-3D-Asset-Generation]]
- [[2026-12-11-arXiv-2612.17181-3D-Coding-三维编程综述]]
- [[2026-12-15-CelVec-Coupled-Stroke-Region-Vector]]
- [[2026-12-16-MATE-CAD-Mechanical-Assembly-Benchmark]]

---

## 九、原文摘录

```
By associating repeated instances with shared parametric programs, our method
enables fine-grained and consistent editing of facade elements alongside
global structural modifications.

Against the frontier model GPT-6 Astra Light, SELFPro places facade elements
comparably and recovers window pane structure more accurately, while producing
programs that need far fewer changes per edit, at about one-ninth the runtime.
```
