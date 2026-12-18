---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, holography, speckle, perceptual-loss, CGH, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842313
---

# HoOPOE: A Holography-Optimized Perceptual ObjectivE function

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | HoOPOE: A Holography-Optimized Perceptual ObjectivE function |
| **作者** | Ethan Chen, Xi Peng, Alexandre Chapiro, Dario Seyb, Michael Grundmann, Carl Marshall, Sushant Kondguli, Praneeth Chakravarthula (NVIDIA / UNC) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842313) |
| **DOI** | 10.1145/3829340.3842313 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 全息设备必须用有限数量的 SLM 像素重建**整个光场**，且只能用相干光照下的**标量波衍射**。因此 CGH 常出现**散斑（speckling）伪影**。本文提出 **HoOPOE（Holography-Optimized Perceptual ObjectivE function）**——一个 CGH 专用、**感知感知（perceptually-aware）**的损失函数，把散斑**从人眼中隐藏**掉。

1. **感知感知损失**：考虑人类视觉系统对**时空频率**与**颜色**的敏感性，参数经过调优以最大化其作为 CGH 损失函数的表现。
2. **散斑隐藏**：通过感知加权，把散斑推到人眼不敏感的区域，而非试图消除它们。
3. **焦栈应用**：用 HoOPOE 为**网格导出的焦栈（mesh-derived focal stacks）**生成全息图。
4. **用户研究验证**：HoOPOE 生成的全息图在**68%** 的对比中优于次优目标函数（用户偏好投票）。

---

## 技术方案

### 核心思想

**全息的根本约束**：
- 有限 SLM 像素 vs. 重建整个光场 → 欠定；
- 只有**相干光照 + 标量波衍射** → 无自由度控制；
- 结果 → 必然出现**散斑**（speckle），是光的干涉本质，无法根除。

**思路转换**：不要试图消除散斑，而是**设计一个人眼看不见散斑的优化目标**。

**HoOPOE 的构成**：
1. **感知加权**：对不同**时空频率**与**颜色通道**赋予不同权重（源自人类视觉系统的对比敏感度）；
2. **CGH 专用调优**：参数（频率权重、颜色权重等）针对 CGH 优化场景专门调优，而非直接沿用通用感知度量。

$$
\mathcal{L}_{\text{HoOPOE}} = \sum_{c \in \{R,G,B\}} w_c \sum_{\omega}
w(\omega)\,\big\| \mathcal{F}^{-1}\big[\hat{I}_c(\omega) - I_c(\omega)\big]\big\|^2
$$

其中 $w(\omega)$ 是频率权重（低频更重），$w_c$ 是颜色通道权重。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Perceptual weighting** | 按时空频率与颜色的视觉敏感度加权 |
| **CGH-specific tuning** | 参数为最大化"作为 CGH 损失"的表现而调优 |
| **Speckle suppression by masking** | 把散斑能量导向人眼不敏感处 |
| **Focal stack generation** | 面向 mesh-derived focal stacks 的全息生成 |
| **User study** | 68% 偏好率 vs 次优目标函数 |

---

## 公式

```math
\text{HoOPOE 感知加权损失}:\quad
\mathcal{L}_{\text{HoOPOE}} =
\sum_{c\in\{R,G,B\}} w_c \,
\sum_{\omega_x,\omega_y} w(\omega_x,\omega_y)\,
\big\| \hat{I}_c(\omega) - I_c(\omega) \big\|_2^2
```
```

\[
\text{频率权重（HVS 对比敏感度）}:\quad
w(\omega) \propto \frac{1}{\text{CSF}(\omega)},
\qquad \text{CSF} = \text{对比敏感度函数}
\]

\[
\text{散斑能量重定向}:\quad
\min_{\phi}\ \mathcal{L}_{\text{HoOPOE}}
\quad\Longrightarrow\quad
\text{散斑能量集中在高空间频率 + 低敏感颜色通道}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：HoOPOE 感知加权损失
struct HoOPOE {
    // HVS 对比敏感度函数（可调参数）
    float csfWeight(float fx, float fy) const {
        float f = std::sqrt(fx*fx + fy*fy);       // 空间频率
        return 1.0f / (contrastSensitivity(f));   // 低频更重
    }
    // 颜色通道权重（针对 CGH 调优）
    std::array<float,3> channelWeight{ 1.0f, 1.0f, 1.0f };

    float operator()(const Image& pred, const Image& target) {
        // 1) 转到频域
        Spectrum P = fft(pred), T = fft(target);
        float loss = 0.f;
        // 2) 逐通道、逐频率加权
        for (int c = 0; c < 3; ++c)
            for (int y = 0; y < P.h; ++y)
                for (int x = 0; x < P.w; ++x) {
                    Complex d = P[c][y][x] - T[c][y][x];
                    float w = csfWeight(x/(float)P.w, y/(float)P.h);
                    loss += channelWeight[c] * w * std::norm(d);
                }
        return loss;
    }
};
```

---

## 实验结论

- **应用**：mesh-derived focal stacks 的全息生成。
- **基线**：现有 CGH 损失函数（SSIM、LPIPS 等通用度量，以及既有 CGH 专用损失）。
- **结果**：用户研究中，HoOPOE **平均 68%** 的时间优于次优目标函数，视觉效果最悦目。
- **验证**：光学实验重建 + 用户研究。

---

## 局限性

- 感知权重依赖人眼模型（CSF），不同观看条件（亮度、显示设备）下最优参数可能不同。
- 只做定性用户研究，缺少客观指标的定量对比细节。
- "隐藏散斑"而非"消除散斑"——在强散光或低亮度观看下效果可能退化。

---

## 相关工作

- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]]
- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]]
- [[2026-12-17-Inferred-Shading-GPU-Guided-Neural-Rendering]]

---

## 实现建议

- **实现难度**：中（主要是损失函数 + 参数调优）
- **预期性能**：主观质量显著提升（68% 用户偏好）
- **适用场景**：
  - **全息显示 / CGH 生成**的任何优化管线
  - **神经渲染的感知损失**设计参考（频率加权的思路可迁移到普通渲染）
- **落地建议**：低成本高收益——若团队有任何全息或相干成像方向，**强烈建议**采用；其频率加权的思路也可用于改进现有渲染的抗锯齿/降噪损失

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— "感知遮蔽散斑"的思路新颖
- **实用性**：⭐⭐⭐⭐☆ —— 直接可用；且思想可迁移
- **难度**：中
- **推荐度**：✅ **推荐（低成本，思路可迁移）**
