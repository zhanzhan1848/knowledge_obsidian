---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, fluid-rendering, particle-system, physics-simulation, video-generation, controllable-generation, dsl, motion-graphics, smoke-rendering, physics-iq, cs.GR, cs.CV]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.13678
---

# Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation |
| **arXiv ID** | 2612.13678v1 |
| **作者** | Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser |
| **机构** | Research / University College London（部分工作在 Adobe Research 实习期间完成） |
| **发表** | arXiv 2026-12-08（cs.GR, cs.CV, cs.AI） |
| **链接** | [原文](https://arxiv.org/abs/2612.13678) |
| **项目页** | https://program2video.github.io/ |
| **DOI** | 10.48550/arXiv.2612.13678 |
| **渲染类别** | **可控视频生成 + 物理驱动动画 + 粒子/流体外表现控制** |

---

## 核心贡献

> 用一套**领域特定语言（DSL）**描述"实体 + 时间 + 物理事件"，编译成可预览的控制视频，再以此监督视频扩散模型——把**流体外表现（液体流动、烟雾升腾、容器液位变化）**从"文本提示的玄学"变成**可确定性编写、可编译验证的显式控制**。

1. **Visual Program DSL**：统一编码 identity、location、motion、timing、stacking order、camera movement、**physical events**（shatter、drain、smoke…）到同一个控制空间。
2. **编译器 + 光栅化控制视频**：程序被**确定性执行**，编译结果先**光栅化成控制视频**供预览与编辑，再调用视频模型。
3. **生成前的一致性检查**：编译器在生成任何像素之前就报告 screen overlaps、depth swaps、**physical contacts**——把"物理错误"提前到预览阶段暴露。
4. **仅用 motion-graphics 模板训练**：用增强的专业动效模板的确定性执行获得每个实体的**精确几何与时间**，用 LoRA 微调预训练视频扩散 transformer。
5. **Physics-IQ Verified** 上把基座模型 Wan 2.2 提升 **+12 分**。

---

## 技术方案

### 核心思想

问题诊断：文本/图像提示对 layout、motion、timing **欠定**，换 seed 就得到不同结果；而点轨迹、3D proxy 等密集控制**难以编写和多对象协同编辑**。

Program2Video 主张控制表示应满足两个条件：

1. 在**统一控制空间**里编码多重因素（identity、location、motion、timing、stacking、camera）
2. 易于用户和 LLM agent **可预测地**编写与修改

```text
作者 / LLM agent
     │  编写 DSL program（实体、段、时间、物理属性）
     ▼
  Compiler（确定性执行）
     ├── 物理事件求解（碰撞组、材质、接触）
     ├── 一致性报告：screen overlap / depth swap / physical contact
     └── 光栅化 → control video（可预览、可编辑）
     ▼
  Video Diffusion Transformer（LoRA 微调，Wan 2.2 等）
     ▼
  生成视频
```

### 关键技术

| 技术 | 说明 |
|------|------|
| Visual Program DSL | 声明式 JSON-like 程序：`entities` / `segments` / `time` / `camera` / `physics` |
| 程序编译器 | 把作者意图（初速度、材质、碰撞组、相机运动、time warp）解算成逐帧后果 |
| 控制视频光栅化 | 编译结果渲染成 control video，先预览再生成，**可迭代** |
| 统一控制词汇 | layout、physics、camera motion、bullet time、VFX、lighting、lens focus、horizon 共用一套 DSL |
| 物理推理基准 | **Physics-IQ**（含固体力学、流体、热力学三类） |
| LoRA 微调 | 在 motion-graphics 模板上微调预训练视频扩散 transformer |
| 真实视频程序化编辑 | 从真实视频抽取程序 → 直接改 DSL → 重新生成 |

### DSL 示例（项目页）

```json
{
  "camera": { "moves": [{ "type": "orbit", "t": [1.2, 2.6], "degrees": 70 }] },
  "time":   { "keys": [[0,0],[1.2,1.2],[2.6,1.2],[5,0]] },
  "entities": [
    { "entity": "e1", "space": "world",
      "segments": [{ "t": [0.4,5],
        "physics": { "velocity": [0.6,0,-0.2], "material": "ceramic" } }] },
    { "entity": "e2" }  // pedestal
  ]
}
```

### 与流体相关的物理案例（项目页 "Physical Reasoning"）

> "Across solid mechanics, **fluids**, and thermodynamics, our visual programs capture physical conservation and cause-and-effect, such as a **dispenser draining as a glass fills**, **burning paper shrinking as smoke rises**, or a **sinking potato raising the water level**."

| 现象 | 流体相关类别 | 描述 |
|------|------|------|
| 分配器排空、玻璃杯注满 | 液体守恒 / 液位 | 源-汇体积守恒的可编译表达 |
| 纸张燃烧收缩、烟雾上升 | 烟雾 + 热浮力 | 燃烧消耗 + 产物流体（羽流） |
| 马铃薯下沉、水位上升 | 浮力 / 排水体积 | 阿基米德原理式的体积置换 |

---

## 实验结论

- **训练数据**：仅用增强的专业 motion-graphics 模板（确定性执行提供精确几何与时间）
- **基座**：Wan 2.2 等预训练视频扩散 transformer + LoRA
- **结果**：
  - 在 realistic 与 motion-graphics 基准上，几何与时间精度**优于**多个基线与常用输入表示
  - 用户研究 + VLM judge 均确认
  - **Physics-IQ Verified：基座 Wan 2.2 +12 分**
  - 消融实验：固定其他输入、只改单个程序参数，确认生成器确实遵循**编译后的控制**而非文本提示（因果隔离验证）
- **代码/基准**：论文接收后释出；项目页提供**浏览器端编译器交互实现**

---

## 局限性

- 训练信号完全来自 **motion-graphics 模板**，真实流体（湍流、破碎浪、涡旋）的**几何多样性**未验证
- DSL 的"物理"是**符号化的守恒关系**，不是连续场求解；流体细节仍由视频模型"补"
- 论文尚未给出流体类别的定量指标细分（Physics-IQ 分数为总体）
- 依赖强基座（Wan 2.2）的能力上限
- 编译期物理检查只覆盖 contact/overlap，不含连续场稳定性

---

## 相关工作

- [[Physics-IQ]] · [[Controllable-Video-Generation]] · [[Visual-Program-Synthesis]] · [[LoRA]]
- [[Fluid-Rendering]] · [[Smoke-Rendering]] · [[Particle-System]]
- 对比：[[FluidGen]]（物理感知流体视频生成）、[[Fluid-Gen-Zero]]（免训练接地物理）、[[2026-12-07-Tong-Xu-Mazzino-KSA-Diff-Physics-Informed-Noise-Turbulence]]（物理信息噪声湍流）
- 对比：[[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]]（可重打光的高斯烟雾）

---

## 实现建议

- **实现难度**：**中**（DSL + 编译器是工程量最大的部分；模型侧仅需 LoRA）
- **预期性能**：单模型多控制；生成延迟取决于基座视频模型（数十秒级/clip）；编译器本身毫秒级
- **适用场景**：
  - **特效向的流体外表现控制**（排水、注满、升腾烟、浮沉置换）✅
  - 需要"可编辑、可复现、可验证"的流体动画流水线 ✅
  - 追求**物理精确**的流体模拟 ❌（这是控制/生成，不是求解）
- **推荐度**：✅ —— 对**可控流体外表现**是当天最相关的一篇；其"编译期物理检查"思路可直接借鉴到自研特效管线

### 对豆苗（流体渲染）研究的具体启示

1. **"确定性执行 → 精确几何/时间"** 是它训练成功的关键。流体渲染若要走向数据驱动生成，同样需要**能给出精确真值的流体模拟器**（MantaFlow/Houdini），这与 [[2026-12-07-Tong-Xu-Mazzino-KSA-Diff-Physics-Informed-Noise-Turbulence]] 的思路一致：**物理信息约束 + 可微噪声**。
2. **编译期一致性检查**（contact/overlap/depth swap）可以迁移为**流体渲染的自动化质检**：渲染前检测自相交、翻转法线、体积重叠、粒子聚团；渲染后检测能量/质量不守恒。
3. 与 [[2026-12-09-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] 互补：一个控制**生成的运动**，一个反演**介质的真实光学属性**。
