---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, rendering, shaders, GLSL, VLM, reinforcement-learning, procedural-generation, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.47350
---

# ShaderArt: Image-Conditioned Shader Code Generation with Vision-Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ShaderArt: Image-Conditioned Shader Code Generation with Vision-Language Models |
| **作者** | Leeyam Gabay, Michael Werman |
| **发表** | arXiv cs.CV 2026-12-29（投稿至 CGF / EUROGRAPHICS，Vol 46 Issue 2, 2027） |
| **链接** | [原文](https://arxiv.org/abs/2612.47350) |
| **DOI** | 10.48550/arXiv.2612.47350 |
| **机构** | School of Computer Science, The Hebrew University of Jerusalem, Israel |
| **arXiv ID** | 2612.47350 (2026-12-29) |
| **数据集** | ShadeSet — 180,000 GLSL shader + 渲染图配对 |

---

## 核心贡献

> **现有 VLM（含 GPT、Gemini）生成的 shader 代码「能编译但完全不像」目标图像**——根因是训练中**从未让模型见过代码渲染出来的样子**。ShaderArt 用 **LoRA SFT + GRPO 强化学习（render-and-compare CLIP 奖励）** 补上这块监督，并提出**只保留组内最高/最低分的 edge-selection GRPO**。

1. **ShaderArt VLM**：Qwen2.5-VL-7B + LoRA SFT → GRPO 强化学习（CLIP 渲染奖励）。
2. **Edge-selection GRPO**：组内仅最高/最低分样本产生策略梯度，中间样本奖励置为保留集均值 → 优势值恰为 0，但仍参与 KL 项。
3. **ShadeSet 数据集**：首个面向「图像条件 shader 生成」的数据集，**180,000** 对 GLSL + 渲染输出（9 万静态 + 9 万动态）。
4. **静态→动态先验级联**：静态模型对首帧的预测作为动态模型的条件。

---

## 技术方案

### 核心思想

**问题**：shaders 是运行在 GPU 上、逐像素计算颜色的小程序。VLM 已能完成 UI 截图→HTML、图像→SVG，唯独 shader 不行。原因有三：

- **shapes 只以 SDF/距离场隐式存在**，遮挡由混合操作的**顺序**决定（与 SVG 的声明式逐元素对应截然不同）
- **动画 shader 的运动编码为时间函数**，必须仅从渲染帧反推
- **视觉相似度无法在 token 级评估**——代码→图像的管线涉及离散采样与 shader 编译，**不可微**，标准交叉熵无法表达该目标

### 关键技术

| 技术 | 说明 |
|------|------|
| **ShadeSet 生成引擎** | 模板化字符串替换（非 AST）；固定 `main()` 骨架 + 程序化 shader 体；每个 shape 为解析 SDF/mask，多 shape 用 alpha `mix()` 混合 |
| **11 种图元** | circle, square, rectangle, ellipse, rounded rectangle, rhombus, line, ring, triangle, star, wave |
| **静态子集** | 9 万例，1–3 个 shape，256×256 canvas，位置 [10..246]，边缘平滑度 [1..15] px，纯色或 2/4 色渐变，50 色固定调色板 |
| **动态子集** | 9 万例，平移/自转/绕任意点旋转/缩放，每个 shader 配 8 帧 |
| **LoRA SFT** | 同时微调视觉编码器与语言模型 |
| **GRPO + CLIP 奖励** | 渲染 → CLIP 余弦相似度 → 组内 softmax → 优势值 → 策略梯度 |
| **Edge selection** | 仅 $n$ 个最高 + $n$ 个最低奖励的 completion 参与梯度；其余奖励替换为保留集均值 |
| **静态→动态级联** | 静态模型首帧预测条件化动态模型 |

### 关键公式

**静态 CLIP 奖励**：

```math
c_{g}=\begin{cases}
\max\big(\cos(\mathrm{CLIP}(I_{g}),\mathrm{CLIP}(I_{\text{target}})),\,0\big) & \text{if rendering succeeds},\\[4.0pt]
0 & \text{if rendering fails.}
\end{cases}
```

**动态 CLIP 奖励**（8 帧均值——奖励「跨动画一致匹配」而非单帧）：

```math
c_{g}=\begin{cases}
\dfrac{1}{8}\displaystyle\sum_{k=1}^{8}\max\big(\cos(\mathrm{CLIP}(I_{g}^{(k)}),\mathrm{CLIP}(I_{\text{target}}^{(k)})),\,0\big) & \text{if rendering succeeds},\\[8.0pt]
0 & \text{if rendering fails.}
\end{cases}
```

**组内温度缩放 softmax 奖励**：

```math
r_{g}=\frac{\exp\!\big((c_{g}-\max_{j}c_{j})/T\big)}{\sum_{j=1}^{G}\exp\!\big((c_{j}-\max_{j}c_{j})/T\big)}
```

**Edge-selection 奖励掩码**：

```math
\tilde{r}_{g}=\begin{cases}
r_{g} & \text{if } g\in\mathrm{KeepSet},\\[4.0pt]
\dfrac{1}{2n}\displaystyle\sum_{i\in\mathrm{KeepSet}}r_{i} & \text{otherwise.}
\end{cases}
```

**GRPO 优势**（均值中心化，不做方差归一化）：

```math
A_{g}=\tilde{r}_{g}-\frac{1}{G}\sum_{j=1}^{G}\tilde{r}_{j}
```

> 由于被掩码样本的奖励恰为保留集均值，且掩码后组均值仍等于该值，**每个被掩码 completion 恰好得到 $A_g=0$**——仍留在 batch 中贡献 KL 项，但**无策略梯度信号**。

---

## 实验结论

- **数据集**：ShadeSet 静态/动态各 9 万例（各 81k 训练 / 9k 测试），测试集分层抽样子集 900 例
- **基线**：Base Qwen2.5-VL、GPT-5.5、Gemini 3.1 Pro

**静态结果（900 例分层子集）**：

| 模型 | CLIP Dist ↓ | L1 Dist ↓ | Compiled (%) ↑ |
|------|------------|-----------|----------------|
| Base Qwen2.5-VL | 0.1858 | 0.3984 | 27.4 |
| GPT-5.5 | 0.0406 | 0.0789 | 99.2 |
| Gemini 3.1 Pro | 0.0454 | 0.0903 | 88.7 |
| SFT-only ShaderArt | 0.0172 | 0.0564 | 89.4 |
| GRPO w/o edge selection | 0.0171 | 0.0546 | 89.3 |
| **ShaderArt (full)** | **0.0158** | 0.0547 | **93.1** |

**动态结果（900 例分层子集）**：

| 模型 | CLIP Dist ↓ | L1 Dist ↓ | Compiled (%) ↑ |
|------|------------|-----------|----------------|
| Base Qwen2.5-VL | 0.1618 | 0.4147 | 64.8 |
| GPT-5.5 | 0.0355 | 0.0984 | **99.3** |
| Gemini 3.1 Pro | 0.0875 | 0.2319 | 85.9 |
| SFT-only ShaderArt | 0.0126 | 0.0546 | 90.0 |
| GRPO w/o edge selection | 0.0126 | 0.0545 | 92.6 |
| **ShaderArt (full)** | **0.0120** | **0.0521** | 98.4 |

- **相对 GPT-5.5（最强零样本商业基线）**：静态 CLIP 距离 **−61.1%**、L1 **−30.7%**；动态 CLIP **−66.2%**、L1 **−47.1%**
- **Edge selection 消融（900 子集）**：静态 CLIP 距离比「无 edge selection」再降 **7.6%**（L1 基本不变 0.0547 vs 0.0546）；动态再降 **4.8%** / **4.4%**
- **完整 9000 例测试集上（$T=0.005$, $n_{\text{edges}}=3$）**：
  - 静态：CLIP 距离比无 edge selection 再降 **23.8%**，L1 再降 **10.8%**——**增益大于 GRPO 本身相对 SFT-only 的增益**
  - 动态：仅再降 **1.5%**（CLIP）/ **1.8%**（L1）
  - **可靠性提升**：渲染失败比例静态 **10.8% → 7.5%（−31%）**，动态 **8.0% → 4.2%（−48%）**
  - 超参 $T$ 与 $n_{\text{edges}}$ 在 900 子集上选，**表中 90% 的样本未参与选择**
- **基线失败模式**：Base Qwen2.5-VL 完全无法产生可识别构图；GPT/Gemini 常能近似颜色与粗略构图，但形状/细节偏离；**生成代码语法有效且能执行，却与目标图像几乎无视觉相似性**
- **CLIP 相似度范围压缩**（作者论据）：即便明显不同的图像也常在 0.8 附近 → 中间排名 completion 的差距小且不可靠 → 只用极值

---

## 局限性

- **ShadeSet 范围有限**：合成程序化生成，**刻意排除 3D 几何、复杂光照、基于噪声的纹理**；是否延伸到 **raymarched 3D 场景、分形、噪声程序纹理仍是开放问题**
- **性能随 shape 数量增加而下降**（三 shape 时仍保持较高）
- **无真实世界/艺术家撰写的 shader** → 是否泛化到实践中更多样的 shader 未验证
- **CLIP 作为奖励与评测指标的效度存疑**：CLIP 与人类判断的相关性主要在自然图像上验证过，**未在程序化非摄影图像上专门验证**；且 CLIP 相似度与像素级精确重建并不总一致（因此另报 L1）
- **渲染失败**：GPT-5.5 的编译率仍高于 ShaderArt（99.2% vs 93.1% 静态；99.3% vs 98.4% 动态）

---

## 相关工作

- [[2026-12-28-PercepTune-Human-Perception-Guided-Code-Search]]
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]]
- [[2026-12-29-BlenderWorks-MoMoBench-Agentic-3D-Deliverable-Benchmarks]]
- [[2026-12-31-MR-GS-Multi-Light-Relightable-GS-Phong-Reflectance]]

---

## 实现建议

- **实现难度**：**中**（LoRA + GRPO 工具链成熟；渲染+CLIP 奖励回路需要 GPU 支撑，训练成本较高）
- **预期性能**：CLIP 距离 −61.1%（静态）/+ 动态 −66.2%，编译率 93.1% / 98.4%
- **适用场景**：
  - **程序化背景/UI 动效自动生成**——输出是紧凑、可读、参数显式（形状/颜色/运动可再编辑）的代码
  - Shadertoy 式创意编码的「反向」入口
  - **程序化材质/纹理的生成管线探索**
- **工程建议**：
  1. **「代码→渲染图」作为不可微奖励回路**的模式可直接迁移——任何「生成渲染代码」的 ML 任务都需要这条回路
  2. **Edge selection 是一个可复用的通用技巧**：当奖励信号（如 CLIP）动态范围被压缩时，只用组内极值做梯度、其余置零优势值，比全组平均更稳
  3. **动态任务用多帧奖励均值**而非单帧——强制模型学习「时间上的一致性」
  4. ShadeSet 的生成引擎是**模板化字符串替换**而非 AST——实现简单且便于人为控制复杂度分层，值得借鉴
- **优先级**：**中** — 方法论（render-feedback RL）可迁移性高于任务本身；但对 3D/raymarching 场景的扩展性未验证
