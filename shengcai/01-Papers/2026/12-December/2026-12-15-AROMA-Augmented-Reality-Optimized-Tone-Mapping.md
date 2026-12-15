---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, 渲染, 色调映射, HDR, AR显示, 感知对比度, 2026, 12, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3842539
---

# AROMA: Augmented Reality Optimized Tone Mapping

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | AROMA : Augmented Reality Optimized Tone Mapping |
| **作者** | Alexandre Chapiro, Krzysztof Wolski, Edgar Velázquez-Armendáriz, Jon McElvain, Ajit Ninan (Meta) · Rafał K. Mantiuk (Univ. of Cambridge) |
| **发表** | ACM Transactions on Graphics (SIGGRAPH Asia 2026) 2026 — **Honourable Mention** |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3842539) · [作者 PDF](https://www.cl.cam.ac.uk/~rkm38/pdfs/chapiro2026_AROMA.pdf) |
| **DOI** | [10.1145/3842539](https://doi.org/10.1145/3842539) |
| **代码** | [github.com/gfxdisp/aroma](https://github.com/gfxdisp/aroma) |
| **篇幅** | 14 页 |

---

## 核心贡献

> AROMA 是一个为**光学透视 (OST-AR) 增强现实设备**设计的色调映射算子：在显示有效动态范围远低于内容动态范围、且受环境光严重干扰的条件下，**保持源图像的感知颜色、亮度与对比度等效**，而不是去"增强/美化"外观。

1. **全局 tone curve 优化**：把色调曲线建模为**带约束的优化问题**，在保持**感知对比度**（而非物理对比度）的前提下贴近源亮度。
2. **感知对比度建模**：用 **Peli et al. 1991** 超阈值对比度模型 + **castleCSF** 求阈值对比度 \(c_T(Y)\)，把低亮度处的物理对比度"提亮"到与高亮度处感知等价。
3. **对比度保持的局部细节增强**：用 MIP-map 第 5 级（32× 下采样）实现 base/detail 分离，并按对比度损失比例施加自适应增益 \(g(m)\)，恢复被环境光与全局压缩抹掉的高频细节。
4. **色度饱和度校正 + 环境光补偿**：在 log 域扩展 Mantiuk et al. 2009 的色彩校正公式到复杂色调曲线，最后做环境光补偿。
5. **极轻量、硬件友好**：在 **Meta Ray-Ban Display** 上跑 **250 FPS**；主观实验等效于 **45–59% 的显示亮度提升**（即省电 45–59%）。

---

## 技术方案

### 核心思想

传统色调映射面向**自发光显示**（cinema / monitor）设计：目标是"好看"或"保留对比"。AR 显示是**加性混合**的——显示光与自然光叠加，导致：

- 有效对比度极低（AR HMD 约 **10:1**，常低于 **6:1**；高端 LCD 可达 1,000,000:1）
- 环境光不可控，随时间/地点变化
- 电致变色/光致变色调光元件会进一步改变到达眼睛的有效环境亮度
- HMD 功耗约束严格 → 映射算法必须轻量

AROMA 的目标是**感知等效复现**：让 AR 上看到的图像尽量等同于源图像在常规显示上的样子，而不是把它做得更亮/更艳。

### 处理管线

```
输入 I_BT709 (绝对线性 RGB)
   │
   ├─ 4.2 转换到原生色彩空间 (3×3 矩阵, 来自显示器实测原色/白点)
   ├─ 4.3 对数编码 l_c = log2(...)
   ├─ 4.4 提取 tone 值 m(x,y)      [max/pseudo-luminance 混合]
   │
   ├─ 5.1 全局 tone curve t(·)      [受约束优化, 感知对比度]
   ├─ 5.4 时间滤波                  [抑制闪烁]
   ├─ 6  局部细节增强 d(·)          [对比度保持]
   ├─ 7  色彩校正 s(·)               [饱和度补偿]
   └─ 4.6 环境光补偿 → 输出绝对线性 RGB
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **对数编码** | \(l_c = \log_2\!\big(\frac{(1-Y_{smin})\,I_{native,c}}{Y_{smax}} + Y_{smin}\big)\)，感知均匀、便于曲线优化 |
| **Tone 值提取** | 混合 max-RGB 与 pseudo-luminance，避免纯 max 导致灰色"发光"，同时规避亮度分量造成的裁剪 |
| **感知对比度** | \(\pi(c,Y) = c/c_T(Y)\)，\(c_T(Y)\) 由 castleCSF 峰值灵敏度反推 |
| **受限优化 tone curve** | 分段线性、x 轴均匀节点；约束单调递增与端点固定 |
| **Tone 重要性** | 直方图 → 局部对比度加权直方图（避免大面积平坦区域获得过高权重） |
| **MIP-map 细节增强** | 复用 MIP-map 第 5 级（32×）做 base/detail 分离，避免昂贵 edge-stopping 滤波 |
| **时间滤波** | 四种滤波器对比（Box / Leaky Integrator / FIR n=60 / IIR n=3），截止频率 0.5 Hz，兼顾低频与高频闪烁抑制 |
| **色彩校正** | log 域扩展 Mantiuk 2009 公式 |
| **环境光补偿** | 减法补偿 + 限幅，恢复到 [0, Y_dmax] 输出域 |

---

## 公式

### 对数编码与反编码

```math
l_c(x,y) = \log_2\!\left(
  \frac{(1-Y_{smin})\,I^{native}_c(x,y)}{Y_{smax}} + Y_{smin}
\right),
\qquad c\in\{R,G,B\}
```

```math
Y_{smin} = \frac{1}{2^{N-1}}
```

```math
I'_c(x,y) = \frac{2^{\,l'_c(x,y)} - Y_{smin}}{1 - Y_{smin}}
```

### Tone 值提取（max + pseudo-luminance 自适应混合）

```math
m(x,y) = \alpha\max\{l_R,l_G,l_B\} + (1-\alpha)
         \big(w_R l_R + w_G l_G + w_B l_B\big),
\qquad (w_R,w_G,w_B) = (0.213,\,0.715,\,0.072)
```

```math
\alpha = \min\!\left(
  \frac{\max\{l_R,l_G,l_B\}}{N+1},\; 1
\right)
```

（\(N\) 为输入动态范围，以 stops 计；+1 保证 \(\alpha\in[0,1]\)。）

### 全局 tone curve：受限优化

基础形式（物理对比度）：

```math
\mathbf{y}^* = \arg\min_{\mathbf{y}}\;
  \sum_{k=1}^{N-1} p_k
  \underbrace{\left(1 - \frac{y_{k+1}-y_k}{\delta}\,c_R(Y)\right)^2}_{\text{保持对比度}}
  + \lambda \frac{1}{N}\sum_{k=1}^{N} p_k
  \underbrace{(y_k - x_k)^2}_{\text{保持亮度}}
```

```math
\text{s.t.}\quad y_{k+1} \ge y_k,\;\; y_1 = y_{min},\;\; y_N = y_{max}
```

```math
c_R(Y) = \frac{Y}{Y + Y_{amb} - Y_{comp}}
```

### 感知对比度版本（论文 Eq. 17 / 21）

```math
\mathbf{y}^* = \arg\min_{\mathbf{y}}\;
  \sum_{k=1}^{N-1} p_k
  \left(
    \frac{\pi(1,Y_{src,k}) - \pi\!\left(\frac{y_{k+1}-y_k}{\delta}c_R(Y_{disp,k}),\,Y_{disp,k}\right)}{w_k}
  \right)^{\!2}
  + \lambda\frac{1}{N}\sum_{k=1}^{N} p_k (y_k-x_k)^2
```

```math
\pi(c,Y) = \frac{c}{c_T(Y)},
\qquad
Y_{src,k} = Y_{smax}\,2^{x_k},
\qquad
Y_{disp,k} = Y_{dmax}\,2^{y_k}
```

归一化权重（几何平均）：

```math
w_k = \sqrt{
  \frac{1}{c_T(Y_{src,k})\,c_T(Y_{disp,k})\,c_R(Y_{disp,k})}
}
```

展开后（Eq. 21，最终实现形式）：

```math
\mathbf{y}^* = \arg\min_{\mathbf{y}}\;
  \sum_{k=1}^{N-1} p_k
  \left(
    \frac{1}{w_k c_T(Y_{src,k})}
    - \frac{(y_{k+1}-y_k)c_R(Y_{disp,k})\, w_k}{\delta\, c_T(Y_{disp,k})}
  \right)^{\!2}
  + \lambda\frac{1}{N}\sum_{k=1}^{N} p_k (y_k-x_k)^2
```

### 色彩校正（log 域）

```math
l'_c(x,y) = \big(l_c(x,y) - m(x,y)\big)\cdot s\big(m(x,y)\big) + m'(x,y)
```

```math
m'(x,y) = d\big(t(m(x,y))\big)
```

### 对比度保持的细节增强

```math
m_{base}(x,y) = M^{(n)}_t(x,y),
\qquad
m_{detail}(x,y) = t(m(x,y)) - m_{base}(x,y),
\qquad n = 5 \;\; (\text{32× 下采样})
```

对比度损失与增益：

```math
C = \frac{\Delta Y}{Y},
\qquad
C_{gtmo} = \frac{\partial t}{\partial m}(m)\cdot\frac{\Delta Y}{Y + Y_a}
```

```math
g_u(m) = \frac{C}{C_{gtmo}}
       = \frac{Y + Y_a}{Y}\cdot\frac{1}{\partial t/\partial m(m)},
\qquad
Y = Y_{dmax}\,2^{\,t(m)},\quad Y_a = Y_{amb} - Y_{comp}
```

```math
g(m) = \min\big(g_u(m),\, g_{max}\big), \qquad g_{max} \approx 1.3
```

```math
m'(x,y) = m_{base}(x,y) + g(m(x,y))\,m_{detail}(x,y)
```

### 环境光补偿

```math
I''_c(x,y) =
  \frac{(Y_{dmax}+Y_{comp})\,i'_c(x,y) - Y_{comp}}
       {Y_{dmax}} \cdot
  \frac{Y_{dmax}-Y_{min}}{Y_{dmax}+Y_{amb}}
```

```math
I'''_c(x,y) =
  \frac{Y_{dmax}\,I''_c(x,y) - Y_{amb} - Y_{min}}{Y_{dmax}-Y_{min}}
```

---

## 代码片段

```python
# 概念实现：全局 tone curve 的受限优化（感知对比度）
import numpy as np

def solve_tone_curve(x_k, p_k, y_min, y_max, delta,
                     cT_src, cT_disp, cR, lam=0.01, iters=50):
    """
    x_k:       输入 tone 值（log2 域），N 个节点
    p_k:       tone 重要性
    y_min/max: 显示端点
    cT_src/cT_disp: 源/显示侧阈值对比度 c_T(Y)
    cR:        环境光修正项 c_R(Y)
    """
    N = len(x_k)
    w = np.sqrt(1.0 / (cT_src * cT_disp * cR))     # Eq. 20
    y = np.linspace(y_min, y_max, N)

    # 投影 + 迭代（真实实现用 QP solver / Eilertsen et al. 2015 的解法）
    for _ in range(iters):
        d = np.diff(y)                              # 每段斜率
        # Eq. 21 的对比度项残差
        r = 1.0/(w*cT_src) - (d * cR * w)/(delta * cT_disp)
        grad = np.zeros(N)
        for k in range(N-1):
            grad[k]   += 2*p_k*r[k]*(-cR*w/(delta*cT_disp))
            grad[k+1] += 2*p_k*r[k]*( cR*w/(delta*cT_disp))
        # 亮度项
        grad += 2*lam/N * p_k * (y - x_k)
        y -= 0.01 * grad
        y = np.maximum.accumulate(y)                # 单调约束
        y[0], y[-1] = y_min, y_max
    return y


def detail_gain(m, tm, dydm, Y_dmax, Y_a, g_max=1.3):
    """对比度保持的细节增益 g(m)（Eq. 32/34）"""
    Y = Y_dmax * 2.0**tm
    g_u = (Y + Y_a) / Y / dydm
    return np.minimum(g_u, g_max)
```

---

## 实验结论

- **数据源**：Meta 真实 OST-AR 设备（Ray-Ban Display）+ 仿真对比环境；内容涵盖 HDR/SDR 流、passthrough 相机画面、游戏/办公等本地渲染内容。
- **基线**：无映射、仅全局 tone curve、传统 tone mapping 方案、局部对比度感知模型（Kim et al. 2025）。
- **结果**：
  - **主观实验**：AROMA 的感知质量显著优于基线，**等效于 45–59% 的显示亮度提升** → 对应 **45–59% 的显示功耗节省**；
  - **250 FPS** @ Meta Ray-Ban Display（满足 HMD 实时预算）；
  - 对比度曲线随环境光上升（\(Y_{amb}\in\{0.1,1,10,20\}\) cd/m²）在低 tone 处变陡，自动补偿环境光；
  - 局部细节增强在恢复压缩细节的同时不产生可见噪声放大/光晕（\(g_{max}=1.3\)）。
- **消融**：去色彩校正 → 颜色失真；去细节增强 → 高频丢失明显（见 Fig. 2 对比行）。

---

## 局限性

- 只建模**环境光的亮度分量**（遵循 Chapiro et al. 2024 的简化建议），不处理环境光的**空间频率与颜色**结构 → 背景繁杂区域的细节遮蔽问题未解。
- 需要**环境光传感器（ALS）**输入；AR 设备通常有 ALS，但空间不均匀性与遮挡会影响估计精度。
- 依赖 **castleCSF** 的无阈值对比度模型与 Peli 模型——这些是**人类视觉的经验拟合**，对极端低亮度或色觉差异人群可能不准确。
- 未处理**色域映射（gamut mapping）**的完整方案（仅做饱和度校正）。
- 校验依赖主观实验（无客观指标），复现性较弱。

---

## 相关工作

- [[HDR 色调映射]]
- [[感知对比度模型]]
- [[castleCSF]]
- [[AR 显示技术]]

---

## 实现建议

- **实现难度**：**中**（数学部分清晰，但需要 (a) castleCSF 数据、(b) 感知对比度模型的实现、(c) 实时环境光估计与时间滤波的稳定性调参）
- **预期性能**：250 FPS 级轻量，可嵌入现有显示管线；等效亮度提升 45–59%（省电）
- **适用场景**：**OST-AR HMD**（Quest/Ray-Ban Display 类）；也可迁移到**车载 HUD**、抬头显示等低对比度加性显示场景
- **落地建议**：
  1. 先实现**纯物理对比度版**（Eq. 14）作为基线，验证管线；
  2. 再引入 castleCSF 与 Peli 权重（Eq. 21），对比主观/客观收益；
  3. 细节增强可**先关闭**（\(g_{max}=1\)），仅在确认有对比度损失后再开启，避免噪声放大
- **优先级**：**中**（若团队有 AR/XR 落地需求则升为高）

---

## 🥩 评述

这篇是**色彩科学 + 渲染管线交叉**的高质量工作，亮点在于把"感知对比度等效"这个物理上难以达成的目标，写成了可求解的**分段线性曲线优化问题**——工程上非常干净（分段线性 + 单调约束 → 可用成熟 QP 求解器）。对墨鱼丸：Eq. 21 的优化问题形式可直接复用到我方任何"感知驱动"的色调映射变体；其 MIP-map base/detail 分离技巧（用 MIP 第 5 级代替 edge-stopping 滤波）是**立刻可用**的工程优化。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
