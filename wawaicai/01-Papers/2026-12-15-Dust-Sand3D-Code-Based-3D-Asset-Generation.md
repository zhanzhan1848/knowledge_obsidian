---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [几何处理, 3D 代码生成, 程序化建模, 强化学习, 开放模型, Sand3D, arXiv, cs.CV, cs.GR, 2026-12-15]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.20963
venue: arXiv preprint (cs.CV, cs.GR, cs.LG)
source: https://arxiv.org/abs/2612.20963
authors: Thibault Neveu, et al.
---

# Dust: Small Open Models That Write 3D Assets as Code

> **来源**：arXiv [2612.20963](https://arxiv.org/abs/2612.20963)（v1, 2026-12-13 16:54 UTC）
> **作者**：**Thibault Neveu** 等（提交人 Thibault Neveu）
> **关键词**：3D coding, procedural modeling, Sand3D DSL, reinforcement learning, small open models, 3DCodeBench
> **篇幅**：58 页，17 图，56 表
> **数据集**：**Sand3D** —— 110,000+ 工业/硬表面/有机资产的 Python DSL 语料（开源发布）

---

## 一、问题定义

### 1.1 核心矛盾

> **前沿大模型会写构建 3D 资产的程序，小开源模型基本不会 —— 论文主张：差距不在模型规模，而在「结构化训练数据」。**

| 路线 | 现状 |
|---|---|
| **前沿闭源模型**（GPT / Claude 级） | 能写 3D 程序，质量高 |
| **小型开源模型** | 几乎不能产出有效 3D 程序 |
| **本文主张** | 缺的**不是参数**，而是**结构化训练数据 + 合适的 DSL** |

### 1.2 为什么已有开源模型不行

- 用 **Blender Python** 写 3D → 程序冗长、语义松散
- 缺少**几何原语级**的抽象（DSL）
- 缺少**有效性/连接性/绝对尺度**的强监督信号

---

## 二、核心方法

### 2.1 三段式配方

```
① Sand3D：紧凑的 Python 3D 建模语言（DSL）
     └── 用「一种结构」写出 110,000+ 工业/硬表面/有机资产（开源）
              ↓
② 在该语料上微调（fine-tune）基础模型
              ↓
③ 强化学习（RL），奖励函数检查：
     · validity（有效性）
     · connectivity（连通性）
     · absolute scale（绝对尺度）
     + appearance & geometry（外观与几何）
              ↓
     Dust 模型（2B ~ 9B 参数），单次尝试写出完整程序
```

### 2.2 Sand3D DSL 的关键设计

| 特性 | 说明 |
|---|---|
| **紧凑 Python DSL** | 不是 Blender API 的直接封装，而是重新设计的建模语言 |
| **几何原语抽象** | 显式表达几何构造（拉伸、旋转、布尔、阵列、轮廓） |
| **结构化** | 「一种结构」写出 11 万+ 资产 —— 统一 schema |
| **发布** | 开源语料 |

### 2.3 关键技术

| 技术 | 说明 |
|---|---|
| **Sand3D DSL** | 紧凑 Python 建模语言 |
| **多维奖励 RL** | 有效性 + 连通性 + 绝对尺度 + 外观 + 几何（**几何属性奖励**是关键差异点） |
| **单次尝试生成** | 模型直接输出完整程序，无需迭代修正 |
| **MoE 对比** | 9B 模型在 rigid F1 上超过参数量 2.8T 的 MoE |

---

## 三、复杂度分析

| 复杂度类型 | 估计 | 说明 |
|---|---|---|
| **语料规模** | **110,000+ 资产** | 训练数据主体 |
| **模型规模** | 2B / 9B | 刻意保持小 |
| **推理成本** | 单次前向生成完整程序 | **远低于 3D 扩散/高斯生成** |
| **程序长度对比** | Blender Python 程序中位数长度 = Sand3D 的 **2.8×** | **Sand3D 程序显著更短** |
| **训练成本** | 微调 + RL 两阶段 | RL 需要可执行验证环境（几何求值器） |

> **重要工程含义**：Sand3D 程序比 Blender Python **短 2.8 倍** —— 意味着**更少的 token、更快的解析、更可靠的求值**，这对工程落地意义重大。

---

## 四、实验结论

- **基准**：3 个 3D 生成基准 + **3DCodeBench**
- **结果**：
  - 9B 模型在 **rigid F1** 上**领先所有被评测的开放模型**（含 2.8T 参数 MoE）
  - 在 3DCodeBench 上，形状统计上与**两个前沿模型无显著差异**
  - 微调把基础模型从「几乎没有有效程序」提升到「**三分之二任务上有效**」
  - RL 之后**几乎所有程序都能构建成功**，且形状质量提升
  - 等资产数对照实验证明**语言本身很关键**（不是数据量的功劳）
  - **在带关节的资产上，用 Sand3D 训练几乎使其原生 SDK 的构建成功率翻倍**

> **最后一条最有意思**：用 Sand3D 训练，把 Blender SDK 自身的构建成功率提升到接近 2 倍 —— 说明学到的先验可**迁移回原 SDK**。

---

## 五、实现难度评估

| 维度 | 评估 |
|---|---|
| **算法复杂度** | **中高**。DSL 设计是核心难点（要紧凑、几何完备、泛化到工业/硬表面/有机三类）；RL 奖励设计需要大量试错 |
| **数值稳定性** | 中风险。几何求值器的数值鲁棒性（薄壳、退化布尔）直接影响奖励信号质量 |
| **依赖项** | PyTorch + vLLM/transformers；几何求值器（自研或 Blender/Manifold 绑定）；**语料生成管线**（最大工程量） |
| **数据可得性** | ✅ 语料已开源发布 |
| **模型训练** | 2B/9B 模型，**单卡/多卡可行**，比训练大模型友好得多 |
| **推理部署** | ✅ **优势明显**：程序生成 ≠ 像素生成，CPU 友好，延迟低 |

---

## 六、推荐结论

> ✅ **推荐采用** —— 对「参数化 3D 生成 / CAD 自动化」是极具性价比的路线

### 推荐理由

1. **推理成本极低**：生成的是**程序**不是像素/体素，部署门槛远低于扩散模型或 3DGS。
2. **输出天然可编辑、可参数化、可制造**：程序 = 设计意图的显式表达。
3. **开源 + 小模型**：2B/9B 完全可自研微调，数据也开源。
4. **几何质量有硬监督**：RL 奖励里的**连通性 / 绝对尺度**检查，正是几何处理最关心的性质 —— 比纯视觉损失靠谱得多。
5. **可迁移回既有工具链**：Sand3D 训练能提升 Blender SDK 的构建成功率，说明这套先验有独立价值。

### 落地建议

- **优先级**：**高**（若有「文本→3D 资产」「CAD 自动生成」「3D 编辑器 AI 助手」类需求）
- **集成点**：几何后端暴露**「程序化 3D 生成」服务**：
  ```
  generate_asset(prompt) -> {
    program: str,          # Sand3D 程序
    mesh: TriangleMesh,    # 求值结果
    metrics: {valid, connected, scale_ok}
  }
  ```
- **实现路线**：
  1. **先做求值器**：实现（或集成 `manifold` / `trimesh`）Sand3D 语义的几何求值 —— 这是所有后续工作的基础，**没有求值器就没有 RL 奖励**
  2. **微调小模型**：用开源语料在 2B 级模型上微调，先看「有效程序率」
  3. **再上 RL**：奖励里优先加「连通性」与「尺度」两项（几何关键），外观奖励后加
  4. **对接编辑器**：程序输出 → 可编辑参数 → 前端 3D 编辑器（五花肉方向）
- **风险提示**：
  - DSL 绑定到自研求值器，**求值器健壮性是天花板**
  - 若无 Blender，可考虑与 `manifold-3d`（Rust，即时模式布尔运算，Manifold 作者出品）绑定 —— 布尔是 3D 程序求值的高频操作且极易出错

### 开源参考

| 资源 | 位置 |
|---|---|
| **Sand3D 语料** | 论文开源发布（GitHub 链接见 arXiv 页面） |
| **3DCodeBench** | 论文使用的评测基准 |
| **Manifold** | `manifold-3d` —— 鲁棒布尔运算，适合作为 DSL 求值后端 |
| **trimesh** | Python 网格处理，可做求值后端（但布尔较慢） |
| **libigl** | 求值后的网格后处理（平滑、法向定向、简化） |
| **CGAL** | `CGAL::Polygon_mesh_procession::is_valid_polygon`（有效性检查）、`CGAL::Polygon_mesh_processing::connected_components`（连通性检查）、`CGAL::Polygon_mesh_processing::remove_duplicate_vertices` |

> **奖励函数与几何校验的对应**：
> | RL 奖励项 | 可用几何实现 |
> |---|---|
> | validity | `CGAL::Polygon_mesh_procession::is_valid_polygon` / `trimesh.is_watertight` |
> | connectivity | `CGAL::Polygon_mesh_processing::connected_components` |
> | absolute scale | 包围盒尺寸 / `trimesh.extents` |

---

## 七、局限性

- **DSL 覆盖面**：Sand3D 覆盖 11 万资产，但几何表达能力的上限由 DSL 设计决定 —— 超出 DSL 的形状无法生成。
- **奖励信号稀疏**：几何奖励需要真实求值，反馈昂贵；RL 成本高。
- **外观质量弱于专门生成模型**：论文聚焦几何（rigid F1），纹理/材质不在主打范围。
- **泛化到未见类别**：工业/硬表面/有机三类之外（如自然地形、角色）未验证。
- **安全/资源限制**：生成的程序在求值器中执行，需沙箱化 —— 这是工程必须解决的问题。
- **与 SeeFixBench 的呼应**：参见 [[2026-12-15-SeeFixBench-3D-Program-Feedback]] —— 「几何缺陷验证需要运动视角」和「反馈要可操作」对 3D 程序生成同样成立。

---

## 八、相关工作

- [[2026-12-15-SeeFixBench-3D-Program-Feedback]]
- [[2026-12-13-QuadLoom-Agentic-Quad-Mesh-Retopology]]
- [[2026-12-13-VeriReconFormer-BRep-to-CAD-Sequence]]
- [[2026-11-30-ICAD-Search-Based-CAD-Reconstruction]]

### 概念笔记

- 程序化建模（Procedural Modeling）
- 3D Coding / 程序化 3D 资产生成
- 领域特定语言（DSL）与几何求值器
- 几何有效性与连通性验证
- 强化学习与几何奖励设计
