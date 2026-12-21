---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, holographic-display, volumetric-display, calibration, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829333.3847946
---

# Holographic Grayscale Representation in Laser-Excited Volumetric Displays

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Holographic Grayscale Representation in Laser-Excited Volumetric Displays |
| **作者** | Shun Kasahara, Kota Kumagai, Yoshio Hayasaki |
| **发表** | **SIGGRAPH Asia 2026 Posters**（2026-12-01） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847946) |
| **DOI** | 10.1145/3829333.3847946 |

---

## 核心贡献

> 在激光激发体积显示中实现**灰度精确控制**：把体素响应分解为「介质相关的非线性响应」+「横向与轴向发射效率」，全部由**单体素测量**标定，再以**前馈方式**修正重建平面的目标强度。

1. **问题**：CGH 为同时生成的体素分配各自的发光强度，但精确灰度控制很难——
   - 发射对入射脉冲能量是**非线性响应**；
   - 递送到各体素的光学能量**随其位置变化**。
2. **解耦建模**：将体素响应分解为
   - **介质相关的非线性响应**（所有位置共有）
   - **横向发射效率**（lateral）
   - **轴向发射效率**（axial）
3. **标定方式**：三者均从**单体素测量**标定。
4. **前馈使用**：标定函数用于在 **CGH 优化之前**前馈修正重建平面的目标强度。
5. **无需迭代**：展示了灰度文本渲染——**单次标定**即可，无需逐图案重新标定，也不依赖基于实测图像的迭代更新。

---

## 技术方案

### 核心思想

目标强度 → 实际发射强度之间存在两层耦合：

$$
I_{\text{actual}}(\mathbf{p}) = \underbrace{g\big(E(\mathbf{p})\big)}_{\text{介质非线性响应 } g} \cdot \underbrace{\eta_{\text{lat}}(\mathbf{p}) \cdot \eta_{\text{ax}}(\mathbf{p})}_{\text{横向/轴向发射效率}}
$$

其中 $E(\mathbf{p})$ 是递送到体素 $\mathbf{p}$ 的入射脉冲能量，$g$ 是介质非线性。

**前馈反解**：给定期望的目标灰度 $I_{\text{target}}$，反求应写入 CGH 的驱动值：

$$
I_{\text{drive}}(\mathbf{p}) = g^{-1}\!\left( \frac{I_{\text{target}}(\mathbf{p})}{\eta_{\text{lat}}(\mathbf{p})\,\eta_{\text{ax}}(\mathbf{p})} \right)
$$

关键在于 $g^{-1}$（非线性响应的逆）也可从单体素测量标定，因此整个修正**无需迭代**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **响应解耦** | 介质非线性（位置无关）× 横向效率 × 轴向效率 |
| **单体素标定** | 用单体素激励-测量序列同时定出 $g$、$\eta_{\text{lat}}$、$\eta_{\text{ax}}$ |
| **前馈修正** | 在 CGH 优化**之前**修正重建平面目标强度，避免"优化→测量→再优化"循环 |
| **单次标定复用** | 标定结果不依赖具体图案，可跨图案复用 |

---

## 公式

```math
I_{\text{emit}}(\mathbf{p}) = g\!\left(E(\mathbf{p})\right)\cdot \eta_{\text{lat}}(\mathbf{p})\cdot \eta_{\text{ax}}(\mathbf{p})
```

```math
I_{\text{cmd}}(\mathbf{p}) = g^{-1}\!\left(
\frac{I_{\text{target}}(\mathbf{p})}{\eta_{\text{lat}}(\mathbf{p})\,\eta_{\text{ax}}(\mathbf{p})}
\right)
```

---

## 实验结论

- **结果**: 单次标定下实现灰度文本渲染，无需图案特定重标定，也无需基于实测图像的迭代更新
- **验证**: 灰度文本渲染演示

---

## 局限性

- 依赖介质非线性 $g$ 的**单调可逆**（强饱和区域逆解不稳定）。
- 标定假设体素间**不互相影响**（忽略散射与衍射耦合）。
- Poster 篇幅有限，标定流程细节需查全文。

---

## 相关工作

- [[2026-12-21-Holographic-Laser-Rendering-Scan-Path-Optimization]]
- [[2026-12-06-Direct-Hologram-Capture-Fresnel-Lensless-Camera]]

---

## 实现建议

- **实现难度**: 中（标定流程 + 前馈修正层）
- **预期性能**: 体积显示灰度精确度提升，标定成本低（单体素测量）
- **适用场景**: 激光激发体积显示、全息显示的亮度控制
- **给墨鱼丸的建议**: 硬件/光学向，与软件渲染关系较远。但"**把非线性响应与位置相关的效率因子解耦 → 使反解成为前馈**"这一建模套路是通用的：在任何"目标→实际"存在非线性+空间不均匀的系统（显示器 gamma、3D 打印能量、相机曝光）中都适用，值得记入方法论。
