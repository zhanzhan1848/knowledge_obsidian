---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, real-time-rendering, hair-rendering, g-buffer, anti-aliasing, neural-rendering, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829340.3842162
---

# Real-Time Neural Hair G-Buffer Anti-Aliasing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Real-Time Neural Hair G-Buffer Anti-Aliasing |
| **作者** | Chenghao Wu, Yuefan Shen, Tao Huang, Kai Yan, Zahra Montazeri, Kui Wu |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（2026-11-30，pp. 1–10） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842162) |
| **DOI** | 10.1145/3829340.3842162 |

---

## 核心贡献

> 从**严重欠采样**的光栅化输入实时重建出基于发丝（strand）的 hair G-Buffer，产出的 G-Buffer 质量优于 DLSS / FSR 等通用工业神经重建方案，并可接入**物理基础的延迟着色（deferred hair shading）**。

1. **欠采样输入下的重建**：输入是 severely undersampled 的 rasterized 结果，输出完整 hair G-Buffer。
2. **覆盖率（coverage）恢复**：恢复像素内的**分数发丝可见性** $coverage \in [0,1]$ 与切线方向 tangent。
3. **切线引导的位置补全**：用 tangent 引导恢复 position，随后用于**物理基础延迟着色**。
4. **神经空间重建 + 时间累积**：空间重建与时间累积结合，兼顾质量与实时性。
5. **优于通用工业方案**：在多种发型（直发、卷发、 afro、 马尾）上静态与动态场景均优于 DLSS / FSR。

---

## 技术方案

### 核心思想

传统 hair G-Buffer 生成依赖深度/覆盖的多次采样（Karis 等），在**欠采样**下会丢失发丝细节和亚像素覆盖率。本文的管线：

```
严重欠采样的光栅化输入 (低分辨率 / 低采样数)
   ↓
① 神经空间重建 + 时间累积
   ↓
恢复 hair coverage (分数可见性) 与 tangent
   ↓
② 切线引导的重建 (tangent-guided completion)
   ↓
恢复 position (深度)
   ↓
③ 物理基础延迟 hair shading (PBR)
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **覆盖率恢复** | 像素内发丝的**分数可见性**，是 hair shading 的关键输入（决定 opacity/darkening） |
| **切线引导补全位置** | 发丝是细长结构，切线方向为位置恢复提供了强先验，比直接从深度补全更稳 |
| **时间累积** | 帧间累积降低神经重建的方差，弥补单帧欠采样 |
| **物理基础延迟着色** | 重建出的 G-Buffer 接入标准 PBR hair 模型（Marschner 类），保持物理正确性 |
| **对比 DLSS/FSR** | 通用神经超分/重建不针对发丝几何结构，故在 hair 场景下专门化方法更优 |

---

## 公式

发丝覆盖率的延迟着色模型（Marschner 风格，论文采用）：

```math
L_{\text{out}} = f_{\text{hair}}\big(\theta_o,\theta_t,\phi,\; \text{coverage},\; \text{tangent},\; \text{position}\big)
```

其中 $\text{coverage} \in [0,1]$ 控制亚像素发丝密度对透射/反射项的调制：

```math
A_{\text{shadow}} = 1 - e^{-\text{density} \cdot \sigma_a \cdot \text{coverage}}
```

---

## 实验结论

- **数据集**: 多样化发型库（直发、卷发、afro、马尾）× 静态 + 动态序列
- **基线**: DLSS、FSR（通用工业神经重建方案）
- **结果**: hair 重建质量**优于** DLSS 与 FSR；满足实时性（单卡 GPU）

---

## 局限性

- 针对发丝（strand-based）头发，不适用于卡片式（card-based）头发表示。
- 需要时间累积，多帧延迟；对快速运动/剪切边缘区域可能产生拖影。
- 依赖神经网络的训练与推理，风格泛化（不同发质的物理参数）需验证。

---

## 相关工作

- [[2026-07-13-Hair-Rendering-Software-Rasterization]]
- [[2026-12-21-GS-Filter-Neural-Screen-Space-AA-3DGS]]

---

## 实现建议

- **实现难度**: 高（需神经网络训练 + G-Buffer 管线重构 + PBR hair 着色接入）
- **预期性能**: 实时（单 GPU），质量优于通用神经重建
- **适用场景**: 游戏角色（VR/PC）、虚拟试发/试妆、影视实时预览
- **给墨鱼丸的建议**: 本篇与 GS-Filter 属同一技术族（**"欠采样输入 → 神经重建 → 物理基础着色"**），建议抽出统一的框架层：
  1. 欠采样渲染（低 spp / 低分辨率）
  2. 神经重建（时间累积 + 空间先验）
  3. 恢复物理 G-Buffer（而非直接出像素）
  4. 交给标准 PBR 延迟着色
  这样 hair、GS 抗锯齿、乃至体积渲染都能共用同一架构。建议先在 hair 上落地（质量提升最明确），再迁移。
