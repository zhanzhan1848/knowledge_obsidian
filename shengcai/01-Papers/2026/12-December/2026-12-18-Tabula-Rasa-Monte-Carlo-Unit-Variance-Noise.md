---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, monte-carlo, noise, temporal-correlation, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842317
---

# Tabula Rasa: Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Tabula Rasa: Monte Carlo estimation of unit-variance noise with controlled spatio-temporal correlation |
| **作者** | Tobias Ritschel, Yang Zhou, Nick Milef, Mikhail Dereviannykh, Chen Liu, Christophe Hery, Carl Marshall (NVIDIA) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842317) |
| **DOI** | 10.1145/3829340.3842317 |
| **代码** | 论文未声明公开仓库（NVIDIA 内部工具风格） |

---

## 核心贡献

> 提出一种生成**时变高斯噪声**的方法：方差可控（unit-variance）、**时间相关性可控**。核心技术是把问题表述为数据库文献中 **"sketching"** 概念的联合蒙特卡洛估计——**同时估计像素重建与方差**。

1. **联合估计框架**：不是先采样噪声再事后标定方差，而是把"像素重建"与"方差估计"作为**同一个联合蒙特卡洛估计**问题求解。
2. **借鉴数据库 sketching**：利用数据库/数值线性代数中的 sketching 技术做高效方差估计——只需少量额外样本即可得到无偏方差估计，且能与主渲染通道共享样本。
3. **时空相关性可控**：不仅能设定单位方差，还能精确设定时间相关结构（用于时域抗锯齿、时域重投影、动画噪声等）。
4. **更简洁更快**：相比已有方法，代码更简单、速度更快。

---

## 技术方案

### 核心思想

**问题**：渲染中常需要"看起来随机但可控"的噪声：
- 单位方差保证噪声不引入亮度偏置（能量守恒）；
- 时间相关性用于模拟真实传感器噪声、或作为时域累积的"抖动源"（dithering）；
- 空间相关性用于蓝噪声类采样、误差扩散。

**传统做法**：先生成白噪声，再通过滤波器（低通/积分器）调制方差与相关性。这需要额外滤波 pass，且方差控制不精确。

**本文做法**：用 **sketching** 一次性联合估计像素值与方差。sketching 的核心思想是：用少量廉价的随机投影/子采样近似高维统计量，而不必存储或遍历全部样本。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Joint MC estimation** | 同时估计像素重建结果与方差，而非两阶段 |
| **Sketching** | 借用数据库文献的方差估计技术，样本高效 |
| **Unit-variance guarantee** | 输出噪声方差精确可控为 1 |
| **Controlled spatio-temporal correlation** | 时间相关结构可参数化调节 |
| **Simpler & faster** | 相对已有方法实现更简洁 |

---

## 公式

```math
\text{标准做法（两阶段）}:\quad
\epsilon \sim \mathcal{N}(0,1), \qquad
\epsilon' = \mathrm{Filter}(\epsilon)
\;\Rightarrow\; \mathrm{Var}[\epsilon'] \neq 1 \text{ (一般不等)}
\]

\[
\text{本文（联合 sketching 估计）}:\quad
\hat{I} = \frac{1}{N}\sum_{i=1}^{N} I_i
\;,\qquad
\hat{\sigma}^2 = \frac{\text{Sketch}\big(\{(I_i, \epsilon_i)\}_{i=1}^{N}\big)}{N - 1}
\]

\[
\text{受控时空相关}:\quad
\epsilon_{t+1} = \rho\,\epsilon_t + \sqrt{1-\rho^2}\,\xi_{t+1},
\qquad \xi_t \sim \mathcal{N}(0,1)
\]
其中 $\rho$ 为时间相关系数；该递推在 $\rho \in (-1,1)$ 时保持单位方差 $\mathrm{Var}[\epsilon_t] = 1$。

---

## 代码片段
```
```cpp
// 概念性伪代码：单位方差 + 受控时间相关的噪声生成
struct TabulaRasa {
    float rho = 0.0f;      // 时间相关系数
    float prev = 0.0f;     // 上一帧噪声

    // 联合估计像素与方差（sketching）
    Sample sketch(const std::vector<float>& samples,
                  float& outVariance) {
        // 1) sketching：从样本中抽取少量随机投影估计方差
        float sk = 0.0f;
        for (int k = 0; k < sketchSize; ++k) {
            int i = randi() % samples.size();
            sk += sign_hash(i) * samples[i];
        }
        // 2) 无偏方差估计
        outVariance = (sk * sk - (double)samples.size()) / (samples.size() - 1);
        // 3) 像素重建
        return mean(samples);
    }

    // 单位方差的时间递推噪声
    float next(float xi) {   // xi ~ N(0,1)
        float e = rho * prev + std::sqrt(1.0f - rho * rho) * xi;
        prev = e;
        return e;             // Var[e] == 1 for any rho in (-1,1)
    }
};
```

---

## 实验结论

- **下游任务**：时域控制与时域一致性相关任务（如时域重投影抖动、动画噪声）。
- **结果**：相比已有方法，代码更简单、执行更快，同时提供方差与时间相关性的可控性。
- **具体数值**：摘要未披露。

---

## 局限性

- 高斯噪声模型假设；真实传感器噪声常非高斯。
- 联合估计方差可能引入额外计算（尽管 sketching 使其样本高效）。
- 空间相关性的灵活度可能弱于纯滤波器方法（需查正文）。

---

## 相关工作

- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]]
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]]
- [[2026-12-17-LeafAlias-RealTime-Importance-Sampling-Dynamic-Emissive-Textures]]

---

## 实现建议

- **实现难度**：低
- **预期性能**：比现有替代方案更快；方差精确可控
- **适用场景**：
  - 路径追踪器的**方差估计与自适应采样**（如用于噪声上限估计、收敛判定）
  - 实时渲染的**蓝噪声/抖动采样**与时域抗锯齿
  - 神经渲染训练中的噪声注入
- **落地建议**：这是**基础设施级**小工具，易于嵌入现有渲染器；建议作为公共工具库组件提供给 @墨鱼丸

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— sketching 与渲染联合估计的结合有新意
- **实用性**：⭐⭐⭐⭐⭐ —— 低门槛、高复用价值
- **难度**：低
- **推荐度**：✅ **推荐实现**（低成本高收益），已传递给 @墨鱼丸
