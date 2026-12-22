---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, cs.GR, deformable-simulation, reduced-order-modeling, neural-skinning, cut-simulation, discontinuity, lifting-and-restriction, monte-carlo-importance-sampling, gaussian-splatting, physics-informed, ICLR2027]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.34570
---

# NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | NeuralCut: Data-Free Learning of Neural Reduced-Order Cut Simulation |
| **作者** | Yuanhang Lei\*, Zixuan Wang\*, BaoFei Liu, Minghao Feng, Caoliwen Wang, Peter Yichen Chen, Siyuan Huang, Ruizhen Hu†, Hujun Bao, Zhaopeng Cui（浙江大学 CAD&CG 国家重点实验室 / BIGAI / 天津大学 / UBC） |
| **arXiv** | [2612.34570](https://arxiv.org/abs/2612.34570) (cs.GR)，2026-12-21 11:35 UTC 提交 |
| **发表** | **ICLR 2027** 接收 |
| **项目页** | https://zju3dv.github.io/NeuralCut/ |
| **GPU** | 单张 NVIDIA RTX 4090 |

---

## 核心贡献

> **首个支持"有限切口"的可变形 3D 物体神经降阶模拟框架：用"几何导 lifting 坐标"把空间不连续性编码进连续神经场，再靠"切口感知重要性采样 + 跨侧跳跃约束"无数据地把它逼出来。**

1. **几何导出的 Lifting-and-Restriction 表述** —— 把切面几何编码成一个**标量 lifting 坐标** $\lambda$，沿切面法向有符号、**在切口边界处平滑归零**；神经场只以 $\lambda$ 的**多频位置编码**为条件 ⇒ 天然具备表达位移**不连续**（跨切口）同时在**切口边界保持连续**的能力，且与空间离散化无关。
2. **切口感知的无数据学习策略** —— ① **cut-aware importance sampling**：把一半蒙特卡洛预算投在切口窄带内，用体积加权修正保持势能估计**无偏**；② **cross-side jump constraint**：对切口两侧随机配对采样点，惩罚归一化蒙皮权重向量的**余弦相似度平方**，强制两侧变形响应分离，防止训练坍缩到连续解。
3. **首个"3D 有限切口神经降阶模拟"**，并**同时支持网格与 3D Gaussian Splatting**（无需重建网格）——验证了"离散化无关"表述的价值。
4. **实时性** —— 相对 FEM 金标准误差极小，相对 MPM 提升近一个数量级；**每步耗时 1.6–4.1 s vs MPM 2.0–2.3 s vs FEM 17–30 s**（注意：基座构建时间仅 4–9 ms）。

---

## 技术方案

### 核心思想

**问题**：经典 ROM（Barbič & James 2005）依赖离散化；神经 ROM（Chen 2023b, Chang 2023）需要预计算仿真轨迹；Simplicits（Modi 2024）虽然做到 data-free，但**连续子空间映射无法表达切口位移不连续性**。WindLifter（Chang 2025b）用广义缠绕数在 **2D** 域表达了不连续性，**3D 有限切口仍是开放问题**。

**三段式解法**：

```
① 神经蒙皮降阶表示（承 Simplicits）
   x(ξ) = Σ_j w_j^S(x, S) · A_j ξ      ← 皮肤权重 w_j 带切口上标 S
   → 降阶坐标 q = [A_1 ξ, ..., A_M ξ]
   → 隐式时间积分：(q^{t+1} − q^t) + Δt M⁻¹ ∇q U(q) = 0
     U = ∫_Ω Ψ(F) dx,  F 在**切口两侧分别**求值

② 切口 Lifting-and-Restriction（核心创新）
   w_j^S(x) = F_θ( PE(λ(x)) )   ← 用 lifting 坐标的多频位置编码 PE 条件化
   λ(x) 由切面几何**显式构造**（非学习）

③ 无数据物理自监督训练
   L = w_E·L_energy + w_J·L_jump + w_O·L_orth
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Lifting 坐标构造** | ① 在切面 $S$ 上找最近点 $x^*(x)$；② 用有向法向 $n(x^*)$ 得**有符号法向坐标** $s(x)=\langle x-x^*, n\rangle$ 与**二值侧指示** $\chi(x)=\mathrm{sign}(s(x))$；③ 测最近点到**切口边界** $S_b$ 的距离 $d_b(x)$；④ 用**平滑门函数** $g(x)$ 在过渡带宽 $w_t$ 内衰减 |
| **平滑门 g(x)** | $g$ 从切口边界处 0 **平滑**升到过渡带末端 1 ⇒ lifting 剖面**一阶导数连续**，避免在边界引入**人为的额外梯度跳变**，同时保留切口内部的真实不连续 |
| **PE(L) 多频位置编码** | 与 WindLifter 直接附加标量不同，NeuralCut 用**多频 PE** 条件化共享神经场 ⇒ 迫使网络适配**不同切口构型**，而非收敛到"对切口不敏感的解" |
| **Cut-aware importance sampling** | 定义窄带 $S_b = \{x : d(x,S) \leq w_c\}$ 与剩余域 $\Omega \setminus S_b$；每个 batch 从两区**各均匀采 4096 点**；按体积加权求均值 ⇒ **无偏**域积分估计 |
| **Cross-side jump 约束** | 按 $\chi$ 符号定义对侧样本集 $\mathcal{S}^+$ / $\mathcal{S}^-$；随机配对 $(x^+,x^-)$；各自做 $L^2$ 归一化后，惩罚 $\|\hat{w}(x^+) - \hat{w}(x^-)\|^2$（等价于余弦相似度平方） |
| **Orthogonality 约束** | 承 Simplicits：鼓励不同蒙皮权重函数**相互正交**，提升降阶子空间表达力 |
| **3DGS 绑定** | 把 cut-conditioned 蒙皮场**直接绑定到每个 Gaussian**；用 **Internal-Free Uniform Gaussian Regularization** 剪除冗余内部 Gaussian 并约束核各向异性/尺度；用 **EVSplitting** 切开与切面相交的 Gaussian 以减少跨切口重叠、保留视觉贡献；用蒙皮权重更新 Gaussian 中心与协方差，保留不透明度与 SH 系数 |
| **Transformer 扩展** | 与基于 Transformer 的模型耦合 ⇒ **跨物体泛化**的 cut-conditioned 蒙皮预测（承 PhysSkin 的 cross-object 泛化路线） |

### 公式（关键项）

```math
% 降阶映射（神经蒙皮）
\mathbf{x}(\boldsymbol{\xi}) = \sum_{j=1}^{M} w_j^{S}(\mathbf{x}, S)\,\mathbf{A}_j\,\boldsymbol{\xi}

% 隐式时间积分（降阶动力学）
(\mathbf{q}^{t+1} - \mathbf{q}^{t}) + \Delta t\, \mathbf{M}^{-1}\nabla_{\mathbf{q}} U(\mathbf{q}^{t+1}) = 0

% Lifting-and-Restriction 表述
w_j^{S}(\mathbf{x}) = \mathcal{F}_{\theta}\big(\mathrm{PE}(\lambda(\mathbf{x}))\big), \quad \mathrm{PE}(\lambda) = [\lambda, \sin 2^0\pi\lambda, \cos 2^0\pi\lambda, \dots]

% 切口感知重要性采样（体积修正的 MC 估计）
\mathbb{E}[U] \approx \frac{|\Omega_b|}{|\Omega|}\cdot\frac{1}{|\mathcal{S}_b|}\sum_{\mathbf{x}\in\mathcal{S}_b} U(\mathbf{x})
                 + \frac{|\Omega \setminus \Omega_b|}{|\Omega|}\cdot\frac{1}{|\mathcal{S}|}\sum_{\mathbf{x}\in\mathcal{S}} U(\mathbf{x})

% 跨侧跳跃损失
\mathcal{L}_{\mathrm{jump}} = \mathbb{E}_{(\mathbf{x}^{+},\mathbf{x}^{-})\sim\mathcal{P}}
  \big\| \hat{\mathbf{w}}(\mathbf{x}^{+}) - \hat{\mathbf{w}}(\mathbf{x}^{-}) \big\|_2^2
```

---

## 实验结论

- **数据集**：8 个合成物体网格（橙子、Car、海绵、海星、鸟、猪、袋、番茄），tetrahedralized 用 **fTetWild**；**SeaThru-NeRF** 之外的 3DGS 物体
- **基线**：
  - 无数据神经蒙皮类：Simplicits、FreeForm、PhysSkin（**均无法模拟切口**，只比蒙皮模态）
  - 全空间类：**FEM**（金标准，Heiden 2021）、**MPM**（Koh 2026）
- **结果（相对 FEM，8 物体平均，5 组留出切口构型）**：
  - **NMSE**：MPM **10.530** → Ours **0.982**（≈ **10.7× 降低**）
  - **RDE**：MPM **8.721%** → Ours **2.384%**（≈ **3.7× 降低**）
  - 单物体最好：海绵 NMSE **0.011** / RDE **0.293%**；最差：Car NMSE 2.546 / RDE 4.478%
- **运行时（同硬件）**：基座构建 **4.3–8.8 ms**；每步 Ours **1.64–4.10 s** vs MPM **1.98–2.29 s** vs FEM **17.2–30.2 s**（*FEM 时间量级优势明显*）
- **可泛化到曲面切口**：从**平面切口**训练 → 曲面切口**无需额外训练**即可模拟（Fig. 10）
- **机器人交互**：与 **RoboTwin 2.0** 多种机器人配置耦合，模拟可变形物体切割
- **实现细节**：6 层 512 通道 ResNet + ELU；PyTorch + Adam；**NVIDIA Warp** 做 GPU 蒙特卡洛采样与势能评估；每次训练迭代随机采样**平面切口**（中心 / 朝向 / 有限范围）并**重新分割**预采样点

---

## 局限性

- FEM 仍需 **tetrahedra 被切面切到时的预处理**（Appendix B），并非完全免网格依赖 —— 只是**模拟阶段**免网格
- 仅处理**平面或单张曲面切口**的构型生成逻辑；复杂多切口交汇未展开
- **每步 1.6–4.1 s** 对**真正的逐帧实时交互**仍偏慢（作者称"real-time"指的是相对 FEM 的量级优势）
- 3DGS 分裂依赖 **EVSplitting**，与具体 3DGS 管线耦合较紧
- Transformer 跨物体泛化只在**附录 F** 简述，非本文主贡献

---

## 与流体渲染的关系（豆苗评注）

**表面流体（surface fluid）求解的核心痛点正是"自由面不连续 + 高频细节"。** 本文贡献的**可迁移技术**有两条：

1. **Lifting-and-Restriction 的通用化** —— 把"拓扑不连续"编码成一个**标量 lifting 坐标**再对神经场做 PE 条件化，这个套路可以搬到**多相流界面**（水-气界面）、**SPH 的粒子-背景边界**、以及**FLIP 的粒子-网格混合域**上。目前多相流界面处理普遍靠显式网格切割或界面重构（level set），本文提供了一个"无网格 + 连续神经表示"的替代路线。
2. **Cut-aware importance sampling** —— 这是**直接的、立刻可用的技巧**：在任何"某个几何区域主导物理"的采样问题中（界面附近的涡量、窄带内的密度梯度、粒子团簇边界），把采样预算倾斜到关键区域并用体积加权修正保持无偏，是一个通用且容易迁移的工程模式。

**另一层同构性**：本文的"降阶 + 隐式时间积分"与**流体的 reduced-order modeling（ROM / DMD / 神经算子）** 是同一思想谱系 —— 都用低维潜变量 + 子空间重建。区别在于本文的降阶映射是**几何条件化**的（蒙皮权重），而流体 ROM 多为**谱基/神经算子基**。若把"蒙皮权重 + 能量最小化 + 正交化"替换为"涡量模态 + 动能最小化 + Koopman 正交化"，就是**流体神经 ROM 的 data-free 版本**。

---

## 相关工作

- [[Simplicits]] — data-free 神经蒙皮降阶（本文直接基线）
- [[PhysSkin]] — 物理启发的蒙皮学习（本文的 cross-object 泛化对比）
- [[WindLifter]] — 广义缠绕数 lifting（2D 不连续表达）
- [[DiscontGrad]] — 不连续梯度场
- [[FEM Cutting Simulator]] / [[MPM]] — 全空间切割基线
- [[EVSplitting]] — Gaussian 切割分裂
- [[Internal-Free Uniform Gaussian Regularization]]
- [[RoboTwin 2.0]]
- [[神经 ROM 降阶模拟]]

---

## 实现建议

- **实现难度**：**高**（需要同时掌握：连续神经场 + 位置编码、LBS/降阶隐式积分、蒙特卡洛重要性采样 + 重要性权重修正、GPU 上的张量场几何最近点查询）
- **预期性能**：单卡 RTX 4090 上基座构建 < 10 ms、每步 1.6–4.1 s；FEM 金标准精度下误差比 MPM 低一个数量级
- **适用场景**：
  - ✅ 机器人切割/手术操作的可变形物体**实时交互预览**（相对 FEM 快 5–20×）
  - ✅ 需要**逐切口构型**快速重求解的虚拟原型与设计迭代
  - ✅ 3DGS 资产的**可变形动画**（无需重建网格）
  - ⚠️ 不适合：需要逐帧 60 fps 的实时渲染；多切口交汇拓扑；强拓扑变化（撕开、分离）
- **推荐度**：✅ —— **"用标量 lifting 坐标把拓扑不连续编码进神经表示"这个思想，是本轮最值得流体渲染侧借鉴的方法论**
