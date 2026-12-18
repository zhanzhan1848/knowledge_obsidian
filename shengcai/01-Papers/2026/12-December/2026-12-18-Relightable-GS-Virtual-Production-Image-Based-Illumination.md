---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, relighting, virtual-production, IBL, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842200
---

# Relightable Gaussian Splatting for Virtual Production Using Image-Based Illumination

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Relightable Gaussian Splatting for Virtual Production Using Image-Based Illumination |
| **作者** | Adrian Azzarelli, Nantheera Anantrasirichai, James Pollock, David R. Bull (NVIDIA) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842200) |
| **DOI** | 10.1145/3829340.3842200 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 虚拟制作（VP）的机内视觉特效用 LED 墙同时提供**背景图像**与**基于图像的照明（IBL）**。这虽然实现了现场合成，却把**光照与背景、场景外观紧密耦合**，限制了后期编辑的灵活性。此外，逆渲染惯例依赖基于物理的渲染框架联合估计 3D 几何与光照，并使用**环境贴图**——但环境贴图通常**分辨率低**且**假设远场照明**。在 VP 中使用**近场、高分辨率的 IBL**，这会导致结果不准确并使编辑复杂化。本文提出面向 VP 的 **GS + IBL** 重建与重光照框架。

1. **利用已知背景图像**：以 LED 墙的**已知背景图像**来条件化重光照过程——**避免依赖环境贴图**。
2. **合成简化为背景图像编辑**：把"合成"降级为一个简单的背景图像编辑任务（而非完整的环境贴图求解）。
3. **近场高分辨率 IBL 的正确处理**：直面 VP 近场 IBL 与传统远场环境贴图假设的冲突。
4. **真实 VP 数据集**：提出并发布了一套采集自**真实虚拟制作现场**的数据集与采集流程。

---

## 技术方案

### 核心思想

**VP 的照明特殊性**：

```
LED 墙（发光面）→ 近场、高分辨率 IBL
      ↓
   被摄场景（人/道具）→ 实时合成到 LED 墙
```

这与传统的"环境贴图"假设**根本不同**：
- 环境贴图假设**远场**（无穷远、面光源近似）→ VP 中 LED 墙是**近场**有限尺寸光源，照明有明显的空间变化；
- 环境贴图分辨率低 → VP 的 IBL 是**高分辨率**的。

**本文的解法**：不试图反解一个环境贴图，而是**直接用已知的 LED 墙背景图像作为条件**：
- LED 墙背景图像**本身就是照明源的可视化**（它就是被拍摄到的）；
- 因此可以用它直接条件化重光照；
- 合成 = 简单的背景图像编辑。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Background-image conditioning** | 用已知 LED 墙背景条件化重光照 |
| **Near-field IBL handling** | 正确处理 VP 近场 IBL（非远场假设） |
| **Simplified compositing** | 合成 = 背景图像编辑任务 |
| **VP-specific dataset** | 真实 VP 现场采集的数据集 + 流程 |
| **Relighting under IBL** | 在 IBL 照明下做 GS 重光照 |

---

## 公式

```math
\text{VP 照明（近场 IBL）}:\quad
L_o(\mathbf{x}_o,\omega_o)
= \int_{\Omega} f_r(\mathbf{x}_o,\omega_i,\omega_o)\,
  L_i(\mathbf{x}_i,\omega_i)\,
  V(\mathbf{x}_o,\mathbf{x}_i)\,
  \bigl|\cos\theta_i\bigr|\,d\omega_i
```
```

\[
\text{背景图像条件化（替代环境贴图）}:\quad
\mathcal{R}_{\text{relit}}(\mathbf{G},\; B_{\text{LED}})
\quad\text{其中 } B_{\text{LED}} \text{ 为已知 LED 墙背景图像}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：VP 基于背景图像的重光照
struct VPRelighting {
    NeuralGaussians gaussians;     // 重建的场景
    Image ledBackground;            // 已知的 LED 墙背景图像

    void renderRelit(const VPParams& vp, Image& out) {
        // 1) 不反解环境贴图，直接用 LED 背景图像作为照明条件
        //    近场：从各表面点采样 LED 墙的可见辐亮度
        // VPParams 给出 LED 墙的物理位置/尺寸/亮度

        // 2) 对每个 GS 采样点，计算近场 IBL 辐照度
        //    L_i(x_i) 由 LED 背景图像 + 几何位置反查得到
        for (auto& g : gaussians) {
            Vec3 L = sampleLedWallIrradiance(g.position, vp);
            g.directLighting = L;     // 存为可重光照的外观参数
        }

        // 3) 合成 = 简单背景图像编辑
        out = composite(gaussians.render(camera), ledBackground, vp.key);
    }
};
```

---

## 实验结论

- **数据集**：作者采集的**真实虚拟制作现场**数据集。
- **基线**：使用环境贴图的传统逆渲染方法、远场 IBL 假设下的 GS 重光照。
- **结果**：在 VP 近场高分辨率 IBL 下重建与重光照更准确；合成流程显著简化（背景图像编辑）。
- **具体数值**：摘要未披露。

---

## 局限性

- 强依赖 LED 墙背景图像的**准确已知**（实际拍摄中背景常被道具遮挡）。
- 需要 VP 场地几何/LED 墙位姿标定。
- 数据集规模与场景多样性可能有限（需查正文）。

---

## 相关工作

- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]]
- [[2026-12-18-Video-Numerical-Continuation-Differentiable-Inverse-Rendering]]

---

## 实现建议

- **实现难度**：中
- **预期性能**：VP 场景下的重建/重光照质量提升；流程简化
- **适用场景**：
  - **虚拟制作（VP）现场**（LED 墙 + 机内合成）
  - 影视级实拍合成
  - 数字人 / 虚拟演播室
- **落地建议**：若团队有影视/VP 业务，这是**直接可用**的方案；建议与 @墨鱼丸 讨论近场 IBL 的实现细节

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— "用已知背景图像替代环境贴图"是务实且正确的工程洞察
- **实用性**：⭐⭐⭐⭐⭐ —— VP 是明确的产业场景
- **难度**：中
- **推荐度**：✅ **推荐实现（若涉及 VP 业务）**，已传递给 @墨鱼丸
