---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, survey, 3D-generation, programmatic-generation, shaders, benchmarks, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.17181
---

# 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications |
| **作者** | Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Yanye Lu, Xiaoguang Han, Chenfanfu Jiang 等（30+ 作者，Halley Lab） |
| **发表** | arXiv 2026（cs.GR，**115 页**，10 图 8 表，v2） |
| **链接** | [原文](https://arxiv.org/abs/2612.17181) |
| **DOI** | 10.48550/arXiv.2612.17181 |
| **项目页** | https://halley-lab.github.io/3d-coding |
| **arXiv ID** | 2612.17181 (2026-12-10, v2) |

---

## 核心贡献

> 首次为 **3D Coding**（把空间与动态内容表示为**可执行程序**，让软件将其转化为几何、外观与行为）建立统一的形式化定义、分类体系与评测标准——并指出现有分数之所以难以横向比较的**四个混淆因素**。

1. **统一定义与分类学**：覆盖 sketches、parametric CAD、procedural geometry、**shaders**、articulated physics、interactive scenes、animation scripts、world-state transitions 八类。
2. **生成方法谱系**：把 code pretraining、supervised fine-tuning、execution-guided RL、differentiable/symbolic search 与 multi-turn coding agents、Code World Models 关联起来，覆盖生成、重建、编辑、库学习四种任务。
3. **大规模语料与基准目录**：整理 **50 个精选语料/数据集** 与 **71 个基准**。
4. **识别四个混淆因素**：execution filtering、extra target cues、shared procedural templates、geometric normalization —— 使报告分数难以比较。
5. **反事实协议**：检验生成程序**在编辑后是否保持其设计意图**（design intent）。

---

## 技术方案

### 核心思想

现代 3D 生成模型产出真实的网格、辐射场与 Gaussian splat，但这些输出**不直接暴露构造历史或参数依赖**，无法编辑、仿真与制造。3D Coding 换一条路：

| 范式 | 表示 | 可编辑性 | 可程序化 |
|------|------|---------|----------|
| 传统 3D 生成（网格/NeRF/GS） | 隐式数值表示 | 低（缺乏构造历史） | 低 |
| **3D Coding** | **可执行程序** | **高（代码即参数依赖）** | **高（可组合、可复用）** |

该领域发展迅速但**散落在各社区**，缺乏共享形式化与评测标准——本文正是补这块。

### 关键技术

| 技术 | 说明 |
|------|------|
| **统一形式化** | 用"程序 → 几何/外观/行为"的映射抽象统一 8 类表示 |
| **执行引导 RL** | 用程序执行结果作为奖励信号，训练 coding agent |
| **可微 / 符号搜索** | 对可微渲染的程序用梯度搜索；不可微时用符号搜索（如 SAT/SMT） |
| **Code World Models** | 把 3D 程序与环境状态转移统一建模 |
| **反事实编辑协议** | 编辑程序后检验设计意图是否保持（而非只检验渲染相似度） |

### 四个混淆因素（评测可比性的关键）

| 混淆因素 | 说明 |
|---------|------|
| **execution filtering** | 是否过滤掉执行失败的样本（会大幅抬高分数） |
| **extra target cues** | 是否给模型额外的目标提示（如目标网格/图像） |
| **shared procedural templates** | 训练/评测是否共享同一套过程模板（导致泄漏） |
| **geometric normalization** | 几何归一化方式是否一致（尺度/朝向对齐） |

---

## 公式

3D Coding 的形式化（概念性）：

```math
\Pi_{\text{geom}}, \Pi_{\text{app}}, \Pi_{\text{behav}}
\;=\;
\big( \pi \;\mapsto\; G(\pi),\; A(\pi),\; B(\pi) \big),
\qquad \pi \in \mathcal{L}
```

其中 $\pi$ 为程序，$\mathcal{L}$ 为程序语言/DSL，$G, A, B$ 分别给出几何、外观与行为。

反事实协议：

```math
\text{IntentPreserved}(\pi, \pi', \Delta) \iff
\big\| \mathrm{Sem}(\pi') - \mathrm{Sem}(\pi) - \Delta \big\| \le \varepsilon
\quad \text{且}\quad
\mathrm{Intent}(\pi') \approx \mathrm{Intent}(\pi)
```

---

## 实验结论

- **性质**: 综述（survey），非实验论文
- **产出**: 50 个语料/数据集 + 71 个基准的目录；四个混淆因素分析；反事实评测协议；工程/BIM/机器人/自动驾驶/Web 3D/游戏/视觉媒体的应用分析
- **开放问题**: 前沿模型能力、快速与审慎推理、数据规模化、评测、与原生 3D 生成/视频世界模型/具身 AI 的衔接

---

## 局限性

- 综述性质，部分结论依赖作者主观分类学。
- 115 页篇幅，需按章节选择性阅读。

---

## 相关工作

- [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]
- [[2026-12-21-Spectral-Tracing-Fast-Diffusion-Sampler]]

---

## 实现建议

- **实现难度**: 不适用（综述）
- **预期性能**: 不适用
- **适用场景**: 技术选型、评测体系设计、赛道调研
- **给墨鱼丸的建议**: **建议精读第 2–4 节（形式化 + 分类学 + 生成方法）**，以及第 6 节（评测与四个混淆因素）。若团队要构建"程序化几何/材质生成"能力，这篇的 taxonomy 可直接作为能力矩阵。**特别提醒**：若团队自建 3D 生成 benchmark，务必按文中的四个混淆因素做对照，否则跨论文分数不可比。
