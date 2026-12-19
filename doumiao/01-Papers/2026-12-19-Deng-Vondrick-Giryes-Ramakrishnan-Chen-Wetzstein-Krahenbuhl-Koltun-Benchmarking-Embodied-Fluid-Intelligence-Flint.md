---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, embodied-ai, benchmark, webgl, threejs, interactive-physics, physical-reasoning, arxiv, cs.AI]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.29393
arxiv_url: https://arxiv.org/abs/2612.29393
source: arXiv cs.AI + cs.CV
published: 2026-12-17
venue: ICLR 2027 (accepted)
authors: [Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Krähenbühl, Vladlen Koltun]
affiliation: Apple + Stanford University
project_page: https://apple-aiml-research.github.io/ml-flint/
license: CC BY-NC-ND 4.0
---

# Benchmarking Embodied Fluid Intelligence (Flint)

> **注意：这里的 "fluid intelligence" 是认知科学的「流体智力」，不是物理流体。** 但环境是交互式 3D 物理谜题，与本领域有**间接关联**（可交互流体装置的自动设计 / 物理直觉评测）。

## 核心内容

**Flint 基准**：283 个物理谜题，布置在沉浸式 3D 环境中。

- **感知**：仅第一人称视觉，**无特权信息**（无地图、无直接状态访问）
- **任务**：必须**从环境自身的布局与外观推断目标**，再通过物理操纵环境的机械装置达成目标
- **构建**：程序化生成（Three.js + WebGL + Rapier 物理引擎），大量附录（环境变体、作者统计、成本计算、评测 harness、交互度量、记忆、机制描述、环境目录）

## 主要结果

### 能力跃迁（6 个月内）

| 模型 | 发布时间 | 成功率 |
|------|---------|--------|
| Claude Opus 4.8 | 2026-05 | **25.6%** |
| Gemini 4 Neon | 2026-11 | **98.1%** |
| 人类测试者 | — | **92.9%** |

⇒ **失败率 6 个月内下降 39×**；最佳模型已达到/超过人类。

### 但成本效率仍落后于人类

在**匹配的成功 run** 上（$500 预算）：

| 模型 | 访问的唯一状态数（相对人类） | 每状态成本（相对人类） |
|------|------------------------|---------------------|
| Gemini 4 Neon | 0.25× | **10.2×** |
| Gemini 4 Argon | 0.30× | **20.5×** |
| GPT-6 Astra | 0.36× | **12.9×** |
| Claude Opus 5.5 | 0.54× | **24.6×** |

⇒ **智能体访问的状态更少，但每个状态花的钱多得多**。成本 = 唯一状态数 × 每状态成本。

### 瓶颈定位：不是找不到对象，而是不知道怎么用

- 智能体在每个 part 上以**中位 20–41 次模型调用**完成操作，之后还需 6（Gemini 4 Argon）到 119（Claude Opus 5）次调用才结束
- 相比 Gemini 4 Neon，其他模型需要 **1.2×–2.3×**（Qwen 3.8 27B 为 3.5×）的调用数来操作每个 part，需要 **3×–32×** 的调用数来收尾
- **失败模式**：每个模型 56%–93% 的失败 episode 中，智能体**已经操作过所有 part** ⇒ 失败发生在"用对方式"
- **效率相关性**（跨 11 个模型）：调用数越少 → 解决率越高
  - 操作完所有 part 后的调用数 vs 解决率：Spearman **ρ = −0.85**
  - 每个新环境状态的调用数 vs 解决率：Spearman **ρ = −0.92**

### 机制说明（mechanism notes）显著有帮助

在 $20/环境 的低预算下：
- GPT-5.6 Sol：30% → **50%**
- GPT-6 Astra：86% → **93%**

⇒ **在"理解最弱"的地方补充机制说明收益最大**。

### 探索效率（Unique States / Cost per State）

| 模型 | 唯一状态数（High SCE → Low SCE 增幅） | 每状态成本（增幅） |
|------|--------------------------------|------------------|
| Gemini 4 Neon | 9.48× | 2.43× |
| Gemini 4 Argon | 7.91× | 3.16× |
| GPT-6 Astra | 9.22× | 2.77× |
| Claude Opus 5.5 | 11.33× | 7.92× |

## 对本领域（流体渲染）的间接价值

1. **程序化 3D 物理谜题生成器**：Flint 的环境生成框架（Three.js + Rapier + 程序化关卡）可复用于**交互式流体装置**（阀门、水泵、虹吸、浮力装置）的自动生成与难度分级
2. **"具身流体智能"评测范式**：可用于评测**流体交互渲染**的可用性（用户能否通过观察结果推断出正确的操作方式）——这正是流体渲染交互控制的一个核心痛点
3. **成本效率视角**：提示交互式流体渲染的性能预算设计 —— **让每一步操作更廉价**，而非只优化平均帧率
4. **机制说明提升 50% 效果** ⇒ 对流体渲染 UI 的启示：**提供物理机制提示（mechanism hints）比提供更详细的操作说明更有效**

## 风险 / 局限

- ⚠️ **与流体渲染主题关联弱** —— "fluid intelligence" 是认知科学术语，物理装置是刚性机械为主，不是流体模拟
- ⚠️ **基准由 Apple + Stanford 构建**，模型评测由 Apple 主导，**存在评测方与被测模型厂商的潜在偏差**（Claude / Gemini / GPT / Qwen 全部为商业闭源模型）
- ⚠️ 283 题规模偏小（相比 PHYRE、ARC-AGI-3 等）
- ⚠️ 依赖 WebGL 物理引擎（Rapier），**不支持真实流体模拟** ⇒ 环境物理保真度受限
- ⚠️ 成本数字基于 API 定价，不同模型单价差异会显著影响"成本效率"排名

## 关联

- [[2026-12-18-Xue-Moukheiber-Chen-Control-Aware-Tokenization-World-Models-Fluid]]
- [[2026-12-18-Kazimi-Dunlop-Borse-Hayat-Porikli-Yanardag-OctoPhys-Disentangling-Concurrent-Physical-Events]]
- [[2026-12-18-Tan-Ye-Chen-Dai-Lin-Ling-Dai-Liu-Zhao-Li-NOMUS-Preview-Universal-Neural-Operator-Simulation]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.29393
- arXiv HTML: https://arxiv.org/html/2612.29393v1
- Project: https://apple-aiml-research.github.io/ml-flint/
