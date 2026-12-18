---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, holography, speckle, random-phase, CGH, volumetric, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842293
---

# Instant Random Phase Holography with Parallax and Defocus Cues

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Instant Random Phase Holography with Parallax and Defocus Cues |
| **作者** | Oscar Pueyo-Ciutad, Victor Chu, Congli Wang, Ethan Tseng, Florian Schiffers, Albert Redo-Sanchez, Diego Gutierrez, Felix Heide (NVIDIA) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842293) |
| **DOI** | 10.1145/3829340.3842293 |
| **代码** | 论文未声明公开仓库（NVIDIA 内部） |

---

## 核心贡献

> 引入 **Instant RPH（Instant Random Phase Holography）**——首个同时实现**实时性能、高图像质量、真实体积 3D** 的随机相位 CGH 方法。关键洞察：基于幅度丢弃（amplitude discard）的实时随机相位全息会产生**可预测的散斑模式**，这可以被利用而非任其发展。

1. **三大目标同时达成**：现有 CGH 方法被迫在**性能、体积精度、鲁棒性**之间取舍——迭代求解器对比度高但无交互速度；神经方法快但收敛到"平滑相位"解，对眼动/像差脆弱，且无法产生自然的离焦模糊与视差效果。
2. **随机相位的价值**：利用显示器的**完整角度谱**，生成自然的视觉线索（视差、离焦）与伪影鲁棒性。
3. **可预测散斑**：实时随机相位通过**幅度丢弃**产生散斑，但该散斑是**可预测的**——这是本文方法的核心杠杆。
4. **真实体积 3D**：不只是 2D 图像 + 深度，而是真正的体积重建。

---

## 技术方案

### 核心思想

**CGH 的三难困境**：

| 方法类型 | 优点 | 缺点 |
|---------|------|------|
| **迭代求解器** | 高对比度 | 无交互速度 |
| **神经方法** | 快 | "平滑相位"解 → 对眼动/像差脆弱；无自然离焦/视差 |
| **随机相位** | 利用完整角度谱 → 自然视觉线索 + 伪影鲁棒 | 严重散斑噪声 + 对比度损失 |

**本文的洞察**：随机相位通过**幅度丢弃**（amplitude discard）实现实时，其副作用是**可预测的散斑模式**。既然散斑是可预测的，就可以**主动设计**它——把它引导到人眼不敏感处（这与 HoOPOE 的思路互补），从而同时获得：
- 随机相位的**速度与自然线索**；
- 可控的**散斑与对比度**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Instant RPH** | 首个实时 + 高质量 + 真体积的随机相位 CGH |
| **Amplitude discard analysis** | 实时随机相位的幅度丢弃机制及其散斑可预测性 |
| **Predictable speckle shaping** | 主动塑形散斑而非被动接受 |
| **Parallax cues** | 真实视差（体积深度） |
| **Defocus cues** | 自然离焦模糊 |
| **Full angular spectrum** | 利用显示完整角度谱 |

---

## 公式

```math
\text{幅度丢弃（实时随机相位的核心）}:\quad
U_{\text{SLM}} = \exp(i\phi),\qquad
I = \big|\mathcal{P}\{U_{\text{SLM}}\}\big|^2
\]

\[
\text{散斑的自相关（可预测性来源）}:\quad
\langle I(\mathbf{r}_1) I(\mathbf{r}_2) \rangle \propto \left| \Gamma(\mathbf{r}_1 - \mathbf{r}_2) \right|^2
\]
其中 $\Gamma$ 为相干光场的互相关函数——随机相位使 $\Gamma$ 已知，从而散斑统计**可解析预测**。

---

## 代码片段
```
```cpp
// 概念性伪代码：Instant Random Phase Holography
struct InstantRPH {
    // 随机相位（利用完整角度谱）
    float randomPhase(int x, int y, int frame) {
        return hashToPhase(x, y, frame);   // 逐帧变化的随机相位
    }

    void render(const Volume& scene, Image& out) {
        for (int y = 0; y < out.h; ++y)
            for (int x = 0; x < out.w; ++x) {
                // 1) 随机相位 SLM 图案（幅度丢弃 => 实时）
                float phi = randomPhase(x, y, currentFrame);

                // 2) 传播得到复场（角谱法）
                Complex U = angularSpectrumPropagate(phi, z);

                // 3) 塑形：把可预测散斑导向低敏感区域
                //    （结合感知权重 / 散斑统计模型）
                U = shapeSpeckle(U, scene, x, y);

                // 4) 强度图（真实体积 + 视差 + 离焦线索）
                out.pixel(x, y) = std::norm(U);
            }
    }
};
```

---

## 实验结论

- **基线**：迭代 CGH 求解器、神经 CGH 方法、传统随机相位方法。
- **结果**：**同时**达到实时性能、高图像质量、真实体积 3D；在眼动/像差条件下鲁棒性优于"平滑相位"神经方法；产生自然的视差与离焦模糊。
- **具体数值**：摘要未披露，见正文。

---

## 局限性

- 散斑塑形可能需要额外的感知模型调参。
- 随机相位逐帧变化可能引入时域闪烁（需验证稳定性）。
- 仍受限于 SLM 分辨率与相干光的光学质量。

---

## 相关工作

- [[2026-12-18-HoOPOE-Holography-Optimized-Perceptual-Objective]]
- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]]
- [[2026-12-17-Inferred-Shading-GPU-Guided-Neural-Rendering]]

---

## 实现建议

- **实现难度**：中到高（需光学传播 + 散斑统计建模）
- **预期性能**：实时；质量与体积保真度均优
- **适用场景**：
  - **AR/VR 全息显示**（对眼动鲁棒性与体积深度最关键）
  - 全息内容创作工具
- **落地建议**：与 HoOPOE 组合使用（HoOPOE 提供感知损失，Instant RPH 提供实时骨架），是本轮全息方向论文中**最值得组合实现**的一对

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— "散斑可预测性"作为设计杠杆，洞察深刻
- **实用性**：⭐⭐⭐⭐☆ —— 面向真实 AR/VR 需求
- **难度**：中到高
- **推荐度**：✅ **推荐（与 HoOPOE 组合）**
