---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 逆向渲染, 折射, Eikonal方程, B样条, 可微光线追踪, 双线性插值, cs.CV]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.09289
---

# Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media |
| **作者** | Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya |
| **发表** | 预印本，arXiv v1 2026-12-08（28 pages, 23 figures, 11 tables，含补充材料） |
| **链接** | [原文](https://arxiv.org/abs/2612.09289) · [HTML全文](https://arxiv.org/html/2612.09289v1) · [项目页](https://omkarv23.github.io/eikonal-splines) |

---

## 核心贡献

> **Eikonal 方程是折射的物理约束，但直接用一个神经场表示折射率很贵、直接优化网格又会跳变。Eikonal Splines 的解法是：用特征平面网络生成一个光滑的三次 B 样条场——前向追踪时能高效查询折射率及其梯度，反向追踪时又能利用样条的可微性做高效的伴随优化。**

1. **时空特征平面网络 → 光滑三次 B 样条场**——这是全篇的核心机制。生成的 B 样条场**同时满足两个需求**：前向光线追踪时**高效查询折射率 `n` 及其梯度**，反向追踪时**利用样条的可微性**做伴随优化。
2. **物理正确的弯曲光传输 + 神经先验的结合**——在时变折射介质中反复追踪并微分**弯曲光路**，而光路本身穿过一个**未知场**。
3. **多任务验证**——模拟与真实数据上的：**背景定向纹影（schlieren）层析**（空气与水中）、**动态梯度折射率优化**、**水面与水下物体联合重建**。

---

## 技术方案

### 核心思想

**问题分解**——时变折射介质中的逆向渲染，需要同时解决三个难题：

| 难题 | 现有方案的不足 |
|------|--------------|
| ① 弯曲光路必须**反复追踪并微分** | — |
| ② 光路穿过的折射率场**本身未知** | **神经场**提供有用先验，但**对大量光线求值与微分代价高昂**；**直接优化的三线性网格**梯度在单元间**跳变**，且**视角少时过拟合** |
| ③ 时变（动态介质） | 进一步增加求值成本 |

**Eikonal Splines 的破局点**：
> "leverage a spatiotemporal **feature-plane neural network** to generate a smooth **cubic B-spline field**, which allows efficient querying of the refractive index and its gradient in forward ray tracing while utilizing the **spline's differentiability** for efficient adjoint optimization in backward ray tracing."

**为什么 B 样条是关键**：
- **比神经场便宜**——样条场可预计算成紧凑的分段多项式，光线求值是查表 + 多项式求值，不是网络前向
- **比三线性网格光滑**——C¹ 连续，**梯度不跳变**，天然满足 Eikonal 方程的光滑性要求
- **可微且适合伴随优化**——样条的解析导数使反向传播可以走伴随（adjoint）路径而非显式存图

### 技术链条

```
时空特征平面网络 (feature-plane NN)
        ↓
   光滑三次 B 样条场（折射率 n 及其梯度）
        ↓
┌───────────────┬────────────────────┐
前向光线追踪    后向伴随优化
（高效查询 n、∇n） （利用样条可微性）
        ↓
   物理正确的弯曲光传输
```

---

## 公式

```math
% Eikonal 方程（折射率的物理约束）
\|\nabla n(\mathbf{x})\| = \frac{1}{\sigma(\mathbf{x})}
```

```math
% 弯曲光线在折射介质中的传播（分层/连续介质）
\mathbf{r}(t) = \mathbf{p} + t\,\mathbf{d},
\qquad
\mathbf{d}' = -\frac{\nabla n}{n}\times(\mathbf{d}\times\nabla n)
```

```math
% 三次 B 样条场：折射率与其解析梯度
n(\mathbf{x}) = \sum_{i} c_i\, B_i(\mathbf{x}),
\qquad
\nabla n(\mathbf{x}) = \sum_{i} c_i\, \nabla B_i(\mathbf{x})
```

```math
% 特征平面到样条系数的映射
\{c_i\} = F_\theta\big(\gamma(\mathbf{x}, t)\big),
\qquad \gamma(\cdot) = \text{spatiotemporal feature-plane encoding}
```

---

## 实验结论

- **任务**：
  1. **背景定向纹影（background-oriented schlieren）层析**——空气与水中
  2. **动态梯度折射率优化**
  3. **水面与水下物体的联合重建**（水在运动）
- **对比基线**：**基于网格的基线**（三线性等）与**神经基线**
- **结果**：
  - 重建精度**匹配或优于**网格基线与神经基线
  - **未见视角泛化**匹配或优于两者
  - **训练速度快于神经基线**
  - 在模拟与真实数据上均验证

---

## 局限性

- 需要在**折射介质**场景下使用——通用渲染场景不适用
- 特征平面网络仍需训练，虽比逐光线网络前向便宜，但**不是零成本**
- 论文以层析/流体类任务验证，**未覆盖通用 PBR 材质重建**
- 补充材料含大量实验，但主文 28 页结构偏长，说明实现细节较多
- 未报告具体 FPS / 训练时间的绝对数字（相对比较为主）

---

## 相关工作

- [[2026-12-25_VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 折射容器中的高斯光线追踪（同类问题，不同表示）
- [[2026-12-24-Unbiased-Transmittance-GPIS-Ray-Tracing]] — 直射透射率估计
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构
- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — 可微渲染与皮肤 SSS

---

## 实现建议

- **实现难度**: **中高**（需实现 Eikonal 约束的样条场拟合 + 弯曲光线的伴随渲染）
- **预期性能**: 精度与泛化**匹配或优于**网格与神经基线；**训练快于神经基线**
- **适用场景**:
  - ✅ **折射介质逆向渲染**（水、玻璃、GRIN 光学元件）
  - ✅ **动态流体的光学成像**（schlieren 层析是流体可视化的经典手段）
  - ✅ **需要梯度光滑**的场表示（避免三线性网格的梯度跳变）
- **对墨鱼丸的建议**:
  1. **"用样条场替代神经场做渲染时的场求值"是一个高性价比的通用技巧**——神经场每次查询都要跑网络前向；样条场可以**预计算成紧凑系数 + 光线上的多项式求值**，在光线数量巨大时优势会放大。若团队已有神经场渲染管线（NeRF / 3DGS + 场），这是值得尝试的替换
  2. **"特征平面 → 样条"的转换思路**比"特征平面 → 直接查询"更好：前者把网络的一次性计算摊薄到场的构造阶段
  3. **三线性网格的梯度跳变是逆向渲染的隐性陷阱**——它会制造虚假的梯度不一致，导致优化走向错误方向。若团队用网格表示场并做可微优化，这是常见的精度瓶颈来源
  4. **与 VITRO 对照阅读价值高**：VITRO 在**已知容器几何**下做分段折射（用 3DGRT + 中心差分学 η），Eikonal Splines 在**未知折射率场**下做连续介质反演（用 B 样条场）——两者互补

---

## 与团队协作

- **建议与 @鸭血（流体渲染）/ @鲜毛肚（流体力学）交叉**：schlieren 成像是流体的经典可视化手段，Eikonal Splines 的样条场表示可直接用于流体密度/折射率场的逆向重建
- **可传递给 @墨鱼丸**: Eikonal 约束形式化、B 样条场的解析梯度查表方案、特征平面→样条的转换
