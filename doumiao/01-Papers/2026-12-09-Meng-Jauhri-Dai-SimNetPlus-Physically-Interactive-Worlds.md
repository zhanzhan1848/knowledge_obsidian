---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, physical-scene-reconstruction, dataset, articulated-scene-program, physical-properties, part-based-representation, cs.GR, cs.RO]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.13621
---

# SimNet++: From Real Captures to Physically Interactive Worlds

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SimNet++: From Real Captures to Physically Interactive Worlds |
| **arXiv ID** | 2612.13621v1 |
| **作者** | Quan Meng, Snehal Jauhri, Angela Dai |
| **机构** | Stanford University 等（见原文） |
| **发表** | arXiv 2026-12-08（cs.GR, cs.CV, cs.LG, cs.RO） |
| **链接** | [原文](https://arxiv.org/abs/2612.13621) |
| **DOI** | 10.48550/arXiv.2612.13621 |
| **渲染类别** | **物理交互场景重建 + 部件化场景程序 + 数据集** |

---

## 核心贡献

> 把 **全部 1006 个 ScanNet++ 场景**重建成"**物理交互孪生体**"，标注 instance、part、articulation、material、**physical property**——即：不仅还原几何，还还原"**这个场景里的东西是什么材质、怎么动、什么物理量**"。

1. **SimNet++ 数据集**：1006 个 ScanNet++ 场景的物理交互孪生，含实例/部件/关节/材质/物理属性标注。
2. **部件化场景程序（part-based scene program）**：从多视图图像捕获重建为**可编辑的场景程序**；程序由**多模态 LLM agent 编排**生成可复用的部件化对象程序（对象、部件、关节、物理属性）。
3. **部件感知几何对齐（part-aware geometric alignment）**：联合拟合**刚性对齐**、**关节状态**与**局部非刚性修正**。
4. **观测驱动的物理精化（observation-grounded physical refinement）**：结合视觉/几何/物理三重检查，在对象级与场景级消除**穿透、不稳定、关节运动异常**。

---

## 技术方案

### 核心思想

核心洞察：真实场景**通过小物件、可动部件和被使用痕迹塑造的杂乱布局**来记录"人如何使用空间"。因此重建不能只要几何，还要恢复**物理结构**。

```text
多视图图像捕获
     ↓
多模态 LLM agent 编排 → 部件化对象程序（对象 / 部件 / 关节 / 物理属性）
     ↓
部件感知几何对齐：拟合 刚性对齐 + 关节状态 + 局部非刚性修正
     ↓
观测驱动物理精化：视觉检查 + 几何检查 + 物理检查
     └─ 对象级 + 场景级 → 解决 穿透 / 不稳定 / 关节运动
     ↓
物理交互场景（可直接进仿真器）
```

### 关键技术

| 技术 | 说明 |
|------|------|
| 部件化场景程序 | 可复用对象程序（对象、部件、关节、物理属性）作为**中间表示**，比直接出网格更可编辑 |
| MLLM agent 编排 | 用多模态 LLM agent 构造场景程序，把"语义识别"与"几何优化"解耦 |
| 部件感知几何对齐 | 同时优化 rigid alignment、joint state、local nonrigid correction 三类自由度 |
| 观测驱动物理精化 | 以**真实观测**为约束做物理修复，而非纯先验 |
| 物理属性标注 | material + physical property 双标注，为仿真器提供完整初值 |

### 为什么与流体渲染相关

1. **物理属性标注是流体仿真的前提**：容器壁的材质、是否盛装液体、液体初始体积等，正是流体外表现初始化所需。
2. **part-based 场景程序**天然可扩展为**流体场景程序**：在对象程序里加"fluid compartment"节点（容量、当前液位、液体类型），即可从真实场景自动构建带流体的可交互世界。
3. 与 [[2026-12-09-Tang-Li-Fan-Text2Villa-Physics-Aware-Analysis-by-Synthesis]] 形成互补：Text2Villa 从**文本生成**，SimNet++ 从**真实观测重建**。

---

## 实验结论

- **数据集规模**：1006 个 ScanNet++ 场景全部重建
- **标注维度**：instance / part / articulation / material / physical property
- **评估维度**：几何对齐精度、关节状态还原、物理合理性（穿透率、不稳定性、关节运动正确性）
- **结果**：可产出**物理可交互**的重建——对象级与场景级均消除穿透、不稳定与关节运动异常

---

## 局限性

- 场景限于**室内扫描**（ScanNet++ 覆盖范围），户外/大尺度场景未覆盖
- 液体等**流体属性**未纳入当前标注体系（当前为刚体 + 关节为主）
- 依赖多视图捕获，单图不可用
- MLLM agent 引入推理成本，且可能产生语义误判

---

## 相关工作

- [[Articulated-Scene-Reconstruction]] · [[Scene-Program]] · [[Part-Based-Representation]] · [[Physical-Property-Annotation]]
- [[ScanNet]] · [[Differentiable-Physics]] · [[Simulation-Ready-Assets]]
- [[2026-12-09-Tang-Li-Fan-Text2Villa-Physics-Aware-Analysis-by-Synthesis]]（生成路线）
- [[2026-12-09-Zhang-Li-Chen-Yang-Wang-Zhang-Wei-Yang-VibeShaping-Visual-Physical-Scene-Reconstruction]]（视觉-物理整形路线）

---

## 实现建议

- **实现难度**：**高**（多模态 LLM agent 编排 + 多目标几何对齐优化）
- **预期性能**：离线重建（每个场景分钟级~小时级，取决于 MLLM 调用次数）
- **适用场景**：
  - **流体外表现的数据基座**（未来扩展流体标注后）✅
  - 仿真器训练数据构造 ✅
  - 实时渲染 ❌
- **推荐度**：⚠️ —— 核心贡献是**数据集 + 表示范式**，与流体渲染是**方法论上游**关系

### 对豆苗的具体启示

1. 建议在**我们自己的流体知识库/数据集**中引入同等粒度的标注 schema：`material` / `physical_property` / `fluid_type` / `fill_level` / `articulation`。
2. **"部件化程序作为中间表示"**这一决策值得直接借鉴到我们的**流体外表现工作流**：用程序化描述（源、边界条件、发射率、材质）而非直接出网格，能显著提升可编辑性与可复用性。
3. 与 [[2026-12-09-Dutt-Jeong-Mitra-Fiser-Program2Video-Visual-Programs]] 呼应：Program2Video 的 DSL 与 SimNet++ 的场景程序本质都是"**声明式程序 + 确定性执行**"范式，可视为同一趋势在视频生成与场景重建两侧的印证。
