---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, fluid-rendering, video-diffusion, diT, motion-sketch, control, fluid-motion-synthesis, journal-of-computational-visual-media, generative]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.24213
---

# SketchFluid: Controllable Fluid Motion Synthesis with Video Diffusion Model

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Controllable Fluid Motion Synthesis with Video Diffusion Model（SketchFluid） |
| **作者** | Hao Jin, Hengyuan Chang, Zhengyang Wang, Shaojun Hu, Haoran Xie |
| **发表** | arXiv 2612.24213v1 · 2026-12-15 10:50 UTC · cs.GR · 16 页, 11 图 · **已录用 Journal of Computational Visual Media** |
| **链接** | [原文](https://arxiv.org/abs/2612.24213) · [HTML](https://arxiv.org/html/2612.24213v1) |
| **DOI** | — |
| **代码** | 论文未明确说明 |
| **关联笔记** | [[2026-12-17-Daily-Paper-Search-Report]] · [[2026-10-07-Fluid-Gen-Zero-Physics-Grounded-Video-Generators]] · [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] |

---

## 核心贡献

> **用「运动草图 (motion sketch) + 文本」显式控制流体运动**，让视频扩散模型生成**自然流动**的流体动画 —— 关键在于**先合成运动场，再合成图像**，而不是让视频模型直接「幻觉」出流体运动。

1. **两阶段解耦框架**（核心设计）：
   - **阶段 1（运动合成）**：条件文本到图像扩散模型，从 sketch + text prompt 生成**初始运动场 (initial motion field)**；
   - **阶段 2（时序预测）**：**temporal motion prediction network** 预测流体动力学随时间的演化 —— 支持两种模式：
     - 从生成的初始运动场**向后推演**；
     - 在给定的**起止状态之间插值**（between given start and end states）；
   - 输出**连贯的时序运动序列**（coherent temporal motion sequence）。
2. **运动场作为条件引导视频扩散**：
   - 预测出的时序运动序列用于**引导 DiT (Diffusion Transformer) 图像到视频扩散模型**；
   - 产出**具有自然动力学且用户可控**的流体视频。
3. **可控性覆盖两种风格**：
   - 自然主义景观场景（naturalistic landscape）；
   - 风格化景观场景（stylized landscape）。

### 与传统流体渲染的关系（重要）

这是一篇**生成式**论文而非物理渲染论文，但它填补了知识库里的一个长期空白：

| 维度 | 物理流体渲染 | 本文（生成式） |
|---|---|---|
| 运动来源 | Navier-Stokes / level set 求解 | 视频扩散模型 + 时序运动预测网络 |
| 控制方式 | 调边界条件 / 涡量 / 风力 | **运动草图**（直觉化）+ 文本 |
| 物理保真 | 高 | 低（运动场是生成的，不是解出来的） |
| 用途 | 需要物理正确的特效 | 景观可视化、风格化动画、素材生成 |
| 成本 | 模拟 + 渲染双份开销 | 单次推理 |

**对渲染工程师的意义**：它是「不需要物理但需要好看的流体」的可用替代方案，尤其在**背景板式流体**（湖面倒影、烟囱炊烟、瀑布远景）场景里成本远低于真实模拟。

---

## 技术方案

### 核心思想

**运动与外观解耦**：把「流体怎么动」和「看起来是什么样」分成两个模型处理。

```
[sketch + text prompt]
        ↓
① 条件 text-to-image 扩散模型
        ↓
   初始运动场 φ₀(x,y)
        ↓
② temporal motion prediction network
   （自回归外推 或 起止状态间插值）
        ↓
   时序运动序列 {φ_t}
        ↓
③ DiT image-to-video 扩散模型（以 {φ_t} 引导）
        ↓
   流体视频
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **条件 text-to-image 扩散** | 首次阶段：sketch + text → 初始运动场（把运动当作一种「图像」来生成，降低建模难度） |
| **Temporal motion prediction network** | 阶段 2 的核心：显式建模流体动力学的时间演化，而非隐式交给视频模型 |
| **起止状态插值模式** | 支持用户给出 first/last frame 运动状态，模型补全中间过程 —— 类比「补间」 |
| **DiT 图像到视频扩散** | 阶段 3：用运动场作为控制信号引导视频生成 |
| **草图直观的控制接口** | 用 sketch 而非数值参数控制流向，降低创作门槛 |

---

## 公式

```math
% 阶段 1：条件扩散生成初始运动场
\phi_0 \sim p_\theta(\phi \mid \text{sketch},\; \text{text})

% 阶段 2：时序运动预测（自回归外推或起止插值）
\{\phi_t\}_{t=1}^{T} = f_{\text{temp}}\big(\phi_0 \big)
\quad\text{或}\quad
\{\phi_t\}_{t=1}^{T} = f_{\text{temp}}\big(\phi_0, \phi_T \big)

% 阶段 3：以运动场条件引导 DiT 视频扩散
\mathbf{v}^* \sim p_\psi\big(\mathbf{v} \mid \text{I}_0,\; \{\phi_t\}_{t=1}^{T},\; \text{text}\big)
```

> 注：以上为基于摘要的**概念性形式化**，非原文逐字公式。

---

## 代码片段

```python
# 概念伪代码：三阶段流水线
def sketch_fluid(sketch, text, start_state=None, end_state=None):
    # 阶段 1：sketch + text -> 初始运动场
    phi0 = diffusion_t2i(sketch_condition=sketch, text=text)

    # 阶段 2：时序运动预测
    if end_state is not None:
        # 起止状态插值模式
        motion_seq = temporal_predict(phi0, end_state=end_state)
    else:
        # 自回归外推模式
        motion_seq = temporal_predict(phi0)

    # 阶段 3：运动场引导 DiT 图像到视频扩散
    video = dit_i2v(
        image=render_motion_to_image(phi0),
        motion_condition=motion_seq,   # 时序运动序列作为控制信号
        text=text,
    )
    return video
```

---

## 实验结论

- **数据集**: 自建（论文提到在 naturalistic 与 stylized 两种 landscape 场景上验证，未公开大规模基准）
- **基线**: 直接用视频扩散模型无显式运动控制
- **结果**:
  - 能从**直觉化 sketch 输入**有效合成受控的流体运动；
  - 生成**高质量、可控**的流体运动视频；
  - 同时支持**自然主义**与**风格化**景观场景。

---

## 局限性

- **物理保真度未验证**：运动场是生成的而非求解的，无法保证满足 Navier-Stokes；论文摘要未提及物理一致性评估；
- 论文未公开代码，复现需要自行实现「运动场渲染为图像」这一中间表示（论文未详细说明 motion field 的具体编码方式，摘要只说 sketch 条件）；
- **Domain 限制**：面向 landscape（风景）场景，非通用流体特效；
- 时序运动预测网络的训练数据构成未在摘要中说明；
- 属于**离线/准实时**生成，不适合逐帧交互式实时渲染。

---

## 相关工作

- [[2026-10-07-Fluid-Gen-Zero-Physics-Grounded-Video-Generators]] — 无需训练即把视频生成器锚定到物理，本文是其「显式运动控制」思路的延伸
- [[2026-10-19-FluidGen-Physics-Aware-Fluid-Video-Generation]] — 物理感知的流体视频生成
- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — 对照：纯物理路线的最新进展
- 概念：[[视频扩散模型]] · [[扩散Transformer]] · [[运动场表示]]

---

## 实现建议

- **实现难度**: **中** — 三阶段流水线结构清晰，但依赖两个预训练扩散模型 + 一个时序预测网络，工程量大
- **预期性能**: 离线推理级（非实时）；摘要未给出具体耗时，需查全文表格
- **适用场景**:
  - ✅ 景观/背景板流体（湖面倒影、炊烟、远景瀑布、雾）
  - ✅ 风格化动画、需要精细可控性的内容创作
  - ✅ 替代高成本物理模拟的「够用」方案
  - ⚠️ 需要物理正确性的特效（流体与物体交互、浮力反馈）—— 不适用
  - ❌ 实时渲染管线 —— 时序推理成本不满足帧预算
