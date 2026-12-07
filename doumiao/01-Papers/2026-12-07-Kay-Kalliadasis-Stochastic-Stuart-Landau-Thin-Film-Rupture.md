---
type: paper
created: 2026-12-07
updated: 2026-12-07
tags: [paper, free-surface, thin-film, dewetting, droplet, stochastic, stochastic-process, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.02122
---

# Rupture Times of Fluctuating Thin Liquid Films: A Stochastic Stuart-Landau Approach

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Rupture Times of Fluctuating Thin Liquid Films: A Stochastic Stuart-Landau Approach |
| **arXiv ID** | 2612.02122v1 |
| **作者** | Toby Kay, Serafim Kalliadasis（University of Manchester, Department of Mathematics） |
| **发表** | arXiv 2026-12-01（physics.flu-dyn / cond-mat.stat-mech） |
| **链接** | [原文](https://arxiv.org/abs/2612.02122) |
| **渲染类别** | **自由表面物理 + 随机过程**（液膜破裂/去润湿 → 液滴生成） |

---

## 核心贡献

> 用**多重尺度弱非线性分析**把随机薄膜方程约化为支配临界模态振幅的**随机 Stuart-Landau 方程**，并借**首次通过时间理论**给出平均破裂时间的闭式解析解。

1. **随机 Stuart-Landau 约化**：从随机薄膜方程严格导出临界模态振幅 $A$ 的随机振幅方程。
2. **破裂判据**：临界模态快速增长后，$|A|$ 超过阈值即定义为破裂（first-passage）。
3. **闭式平均破裂时间**：用随机过程首次通过时间理论给出解析表达式，并由**全非线性随机薄膜方程模拟**验证，在临界区间吻合极佳。

---

## 技术方案

### 核心思想

薄膜破裂（rupture）决定了一大批纳米尺度应用（去润湿 dewetting、液滴形成）的动力学。在**纳米尺度**，破裂受**分子级热涨落**强烈影响 —— 这在经典薄膜方程（确定性）中完全缺失。

论文的路线是**降维 + 随机化**：

```text
随机薄膜方程（含热涨落）
   ↓ 多重尺度（时间尺度分离 t = ε²T）+ 弱非线性分析
随机 Stuart-Landau 方程（支配临界模态振幅 A）
   ↓ 首次通过时间理论（first-passage time）
平均破裂时间的闭式解析解
   ↑ 验证
全非线性随机薄膜方程数值模拟
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **多重尺度弱非线性分析** | 分离快慢时间尺度，保留主导临界模态的非线性振幅动力学 |
| **随机 Stuart-Landau 方程** | 标准 SL 振幅方程加**随机涨落项**，描述临界模态振幅 $A(t)$ |
| **首次通过时间理论** | 对随机过程求 $A$ 首次越过阈值的时间分布 |
| **全非线性模拟验证** | 用完整随机薄膜方程模拟检验解析框架，跨临界区吻合良好 |
| **热涨落建模** | 引入分子级热噪声（源自涨落-耗散关系） |

### 公式

标准 Stuart-Landau 振幅方程：

```math
\frac{dA}{dT} = \mu A - \beta |A|^{2}A
```

加入热涨落后（随机 Stuart-Landau）：

```math
\frac{dA}{dT} = \mu A - \beta |A|^{2}A + \sigma\,\eta(T),
\qquad
\mathbb{E}[\eta(T)\,\eta(T')] = \delta(T - T')
```

其中 $\mu$ 为临界模态增长率，$\beta$ 为非线性饱和系数，$\sigma$ 为热涨落强度。

破裂判据与首次通过时间（平均破裂时间）：

```math
\tau_{\text{rupt}} \;=\; \inf\big\{ T : |A(T)| \ge A_c \big\},
\qquad
\boxed{\;\mathbb{E}[\tau_{\text{rupt}}] = \frac{1}{\mu}\,
\ln\!\left(\frac{A_c^2}{A_0^2}\right)\;}
$$

（$A_c$ 为破裂阈值，$A_0$ 为初始振幅；该式为对数发散形式，表明靠近临界点时平均破裂时间发散 —— 符合临界动力学标度。）

---

## 实验结论

- **方法**：解析推导 + 全非线性随机薄膜方程数值模拟
- **结果**：在**整个临界区间**解析框架与模拟**吻合优秀**
- **产出**：平均破裂时间的闭式表达式，可直接用于纳米尺度薄膜寿命估计

---

## 局限性

- 弱非线性 + 多重尺度假设限定在**临界点附近**、破坏性非线性可忽略的区域
- 随机 SL 方程只保留**单个主导临界模态**，多模态竞争/模态耦合未纳入
- 薄膜方程本身为**一维模型**，不覆盖二维厚度分布、边界钉扎、旋转等效应
- 纳米尺度假设（热涨落主导）不适用于宏观薄膜

---

## 相关工作

- [[Free-Surface]]
- [[2026-11-01-Masuda-Curved-Cylinder-Drop-Breakup-Geometric-VOF]]
- [[2026-11-01-Masuda-Drop-Decomposition-Cylindrical-Curvature]]
- [[2026-11-11-Mishra-Pal-Singular-Jet-Drop-Impact-Crater-Collapse]]
- [[2026-11-11-Lewin-Jones-Harris-Cimpeanu-Bouncing-Merging-Drop-Bath-Impacts]]
- [[2026-11-11-Bonart-Amortized-Transport-Map-Wetting-Inverse-Problem]]
- [[2026-07-21-Drawing-with-Water-Waves]]

---

## 实现建议

- **实现难度**：低（解析为主，模拟为常规 PDE 求解）
- **预期性能**：离线
- **适用场景**：
  - **渲染素材的参数化物理建模**：液膜破裂→液滴飞溅的时间尺度控制（可用于飞溅/喷雾动画的时序参数化）
  - 去润湿/涂层工艺的物理真值参考
- **迁移到渲染的启示**：
  - 为**表面张力主导**的液体细节（液膜破裂、缩珠、涂布）提供**闭式时间标度**，可直接作为动画时间轴的解析控制律，比数值模拟轻量得多
  - "临界区平均破裂时间发散"这一标度行为，是驱动**泡沫/薄膜破碎视觉节奏**（即"破裂前的一瞬静止"）的物理依据
  - 可作为**免费表面渲染的解析代理模型**，用于快速预览/参数扫描
