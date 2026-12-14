---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, image-generation, diffusion, coding-agent, editing]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17346
tier: B
source: https://arxiv.org/abs/2612.17346
---

# Code as Pixels: Language Model Programs for Better Image Diffusion

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Code as Pixels: Language Model Programs for Better Image Diffusion |
| **作者** | Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang |
| **arXiv** | arXiv:2612.17346 |
| **链接** | [原文](https://arxiv.org/abs/2612.17346) · [PDF](https://arxiv.org/pdf/2612.17346v1) |
| **分类** | cs.CV |
| **发表** | arXiv preprint |
| **提交日期** | 2026-12-10T18:59:58Z |

---

## 核心贡献

> 提出 training-free 的「Code as Pixels」框架：在扩散采样中间步解码出干净潜变量估计，交由 coding agent 在**显式像素空间**检查与编辑，再重新编码并只对被修改区域去噪，从而把精确控制交给确定性代码、把真实感交给扩散模型。

1. 论点是**精确控制应属于显式的像素空间**，而非纠缠的潜空间：已有工作通过反演（inversion）、速度编辑（velocity editing）或注意力操控在潜空间中引导生成，但纠缠的潜表示难以控制；自然语言提示也无法精确指定字形、数量或空间坐标。
2. 提出 **training-free** 框架 **Code as Pixels**：在某个中间步解码出**一步干净潜变量估计**（one-step clean latent estimate），交给 **coding agent** 检查并编辑像素，随后**重新编码**并**只对被修改区域去噪**。
3. 在**单轮文本到图像生成**上，于 **7 个基准中的 6 个**取得开源 SOTA，整体超越 **Qwen-Image** 与 **Nano-Banana-Pro**。
4. 在**三轮精修（refinement）**内，让**冻结的**文本到图像模型无需微调即可支持单轮编辑与**无漂移的多轮编辑**，超越 **Nano-Banana-2** 与 **GPT-Image-2**。
5. 进一步**扩展测试时计算（test-time compute）**，把冻结的 **MiniMax-H3-Image** 提升到超过专有的 **Nano-Banana-3**。整体而言，把确定性代码的精确控制与扩散的真实生成/编辑能力结合起来。

---

## 技术方案

### 核心思想

计算机图形学的传统做法把「构建场景的布局与几何」和「把它渲染成像素」分开，而扩散与流匹配模型主导了图像生成与编辑，却难以处理文字、布局与结构：自然语言提示无法精确指定字形（glyph）、数量或空间坐标。已有的潜空间干预手段（反演、速度编辑、注意力操控）之所以不理想，是因为潜表示高度纠缠，难以被程序化操作。Code as Pixels 的主张是把精确控制搬到显式的像素空间来：扩散采样过程中，在某个中间步骤把当前状态解码成一个「一步干净潜变量估计」（即一次预测得到的近似干净图），让一个 coding agent 直接看这张像素图、用代码去检查并修改（例如移动某个字形、改变对象数量、调整坐标），然后把修改后的像素重新编码回潜空间，并且**只对被修改的区域**继续去噪，未修改区域则由原生成结果保持。这一过程 training-free，因此可以挂载在任意冻结的文本到图像扩散模型之上；并且由于每轮编辑都基于当前实际渲染结果重新解码，模型不会像潜空间编辑那样产生语义漂移，从而支持多轮无漂移编辑。

### 关键技术

| 技术 | 说明 |
|------|------|
| Training-Free Framework | 无需训练，可直接作用于冻结的文本到图像扩散/流匹配模型 |
| One-Step Clean Latent Decode | 在中间步解码出干净潜变量估计，供 agent 检视像素 |
| Coding Agent Pixel Editing | coding agent 以程序化方式修改像素，实现精确的文字/布局/计数控制 |
| Re-encode + Region-Local Denoising | 修改后重新编码，并且只对被修改区域重新去噪 |
| Pixel-Space vs Latent-Space Control | 明确论证精确控制应放在显式像素空间 |
| Multi-Round Refinement | 三轮精修内支持单轮编辑与无漂移多轮编辑 |
| Test-Time Compute Scaling | 通过增加测试时计算量进一步提升冻结模型表现 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 单轮 T2I 开源 SOTA 覆盖 | 7 个基准中的 6 个 |
| 整体超越（单轮生成） | Qwen-Image、Nano-Banana-Pro |
| 多轮编辑超越（3 轮精修内） | Nano-Banana-2、GPT-Image-2 |
| 测试时计算扩展后超越 | MiniMax-H3-Image 提升至超过 Nano-Banana-3 |
| 精修轮数 | 3 轮（within three refinement rounds） |

---

## 实验结论

- **数据集/基准**: 7 个标准图像生成/编辑基准（摘要未逐一列出名称），涵盖单轮文本到图像生成与多轮编辑协议
- **基线**: 开源模型 Qwen-Image；商业/专有模型 Nano-Banana-Pro、Nano-Banana-2、Nano-Banana-3、GPT-Image-2；冻结模型 MiniMax-H3-Image
- **结果**: 单轮文本到图像生成在 7 个基准中的 6 个达到开源 SOTA，整体超过 Qwen-Image 与 Nano-Banana-Pro；在 3 轮精修内让冻结模型无需微调完成单轮编辑与无漂移多轮编辑，超过 Nano-Banana-2 与 GPT-Image-2；扩展测试时计算后，冻结的 MiniMax-H3-Image 超过 Nano-Banana-3。

---

## 局限性

- 摘要**未给出具体分数**，只给出「6/7 基准开源 SOTA」与相对排序结论，无法量化领先幅度（推断）。
- 未列明 7 个基准的名称、评测指标与统计显著性；「开源 SOTA」的比较范围（是否包含同期其他开源模型）也未界定（推断）。
- 高度依赖 coding agent 正确编写像素编辑程序；对开放式的创意性、语义性编辑需求，程序化修改可能力不从心（推断）。
- 需要在采样中途做解码→编辑→重编码→局部去噪，带来额外计算与多次前向开销，测试时计算扩展的边际成本未被量化（推断）。
- 局部重去噪可能在新旧区域边界产生接缝或风格不一致（推断）。
- 摘要未提及是否发布代码（comment 字段为空），复现成本可能较高（推断）。

---

## 相关工作

- [[Diffusion Models]]
- [[Flow Matching]]
- [[Latent Inversion]]
- [[Attention Manipulation in Diffusion]]
- [[Training-Free Editing]]
- [[Coding Agents]]
- [[Text-to-Image Generation]]
- [[Multi-Turn Image Editing]]
- [[Test-Time Compute Scaling]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 单轮生成 7 基准中 6 个开源 SOTA（超 Qwen-Image、Nano-Banana-Pro）；3 轮精修内多轮编辑超 Nano-Banana-2、GPT-Image-2；测试时计算扩展后 MiniMax-H3-Image 超 Nano-Banana-3；具体分数需查论文正文
- **适用场景**: 需要精确文字/布局/数量控制的图像生成与编辑、冻结模型的免训练能力增强、多轮无漂移编辑工作流、可用现成 T2I 扩散模型的团队
