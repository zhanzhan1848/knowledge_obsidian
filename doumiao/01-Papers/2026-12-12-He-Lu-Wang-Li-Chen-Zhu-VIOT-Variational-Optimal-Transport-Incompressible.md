---
type: paper
created: 2026-12-12
updated: 2026-12-12
tags: [paper, fluid-rendering, optimal-transport, neural-operator, FNO, incompressible-flow, keyframe-control, density-transport, generative-modeling, interactive, cs.LG, cs.GR]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2609.13729
---

# A Variational Optimal Transport Operator on Incompressible Flow (VIOT)

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Variational Optimal Transport Operator on Incompressible Flow |
| **作者** | Jinjin He、Shenyifan Lu、Sinan Wang、Zhiqi Li、Duowen Chen、**Bo Zhu**（**佐治亚理工学院** 交互计算学院） |
| **发表** | arXiv preprint · **2026-09-12 05:43 UTC** · cs.LG, cs.GR |
| **链接** | [原文](https://arxiv.org/abs/2609.13729) · [HTML](https://arxiv.org/html/2609.13729v1) |
| **DOI** | 10.48550/arXiv.2609.13729 |
| **代码** | 未在摘要中声明 |

---

## 核心贡献

> **把"关键帧之间的密度搬运"变成一个可复用的神经算子**：给定源/目标密度对，VIOT **一次前向**就生成**无散度速度场**与整条搬运轨迹，把伴随法/可微模拟那种**"每对数据优化一小时"**的代价降到**秒级（~10⁴× 在线加速）**。

1. **摊销化的不可压输运算子（Amortized Incompressible Transport）**——把"端点条件化的不可压密度输运"表述为**摊销后的正则化优化问题**，**只用端点密度对训练**（无需任何监督轨迹）。
2. **谱无散度参数化**——用**流函数（2D）/ 向量势（3D）**在 FNO 内部做**谱 curl**，使 `∇·v` 在**舍入误差量级**（~10⁻⁶）而非软惩罚残差上成立。硬约束优于 Helmholtz 投影与软惩罚。
3. **Fourier Neural Operator 骨干**——提供**全局感受野**与**模态索引权重**，可**跨分辨率评估**（零样本跨网格）。
4. **生成性外推**——训练只见孤立 MNIST 数字，却能处理**用户手绘**的任意文字与形状（OOD），并有**实时交互系统**（单 A100 上 0.46 s / 对）。

⭐ **与流体渲染的关系**：这是**"关键帧流体控制"范式的摊销化**——把 Treuille 2003 / McNamara 2004 以来的**逐实例优化**变成**训练一次、任意用**的算子。对渲染而言，它直接对应**烟雾/密度场的关键帧插值、粒子轨迹规划、烟流形态设计**等交互式创作流程。

---

## 技术方案

### 核心思想

**传统范式的瓶颈**：

```
源/目标关键帧  →  每对数据单独做 PDE 约束优化（伴随法 / 可微模拟）
                 →  2D 典型耗时 ~1 小时
                 →  无法交互，无法批量
```

**VIOT 的范式转换**：

```
在「密度对」的分布上训练  →  学到一个算子 f_θ
推理时：给新的 (ρ_current, ρ_target, t)  →  一次网络查询得到流函数/向量势
        →  转成谱无散度速度  →  数值平流推进密度  →  秒级完成
```

**理论依托**：**Benamou–Brenier 动力学最优传输**——在连续性方程约束下最小化动能：

```math
\min_{\bm{v},\rho}\int_0^1\int_\Omega \frac{1}{2}\rho_t(\bm{x})\|\bm{v}_t(\bm{x})\|^2\,d\bm{x}\,dt
```

其最优解 `v_t = ∇Φ_t` 是**无旋的**，一般**不满足**不可压约束。加上不可压约束后，速度必须落在**无散度子空间**（体积保持重排），这正是 VIOT 的目标。

### 关键技术

| 技术 | 说明 |
|------|------|
| **流函数参数化（2D）** | 标量 `ψ`，速度 `v = ∇^⊥ψ = (∂_yψ, −∂_xψ)`；**构造上必然无散度** |
| **向量势参数化（3D）** | `Ψ`，速度 `v = ∇×Ψ` |
| **谱 curl（在 FNO 内部）** | FNO 层内做**傅里叶空间的 curl**，保证输出的谱无散度性；结果做**谱投影**，残差为舍入误差 |
| **正则化输运目标** | 三项：归一化动能 + **耗散正则** `μ` + 终端罚项 `D(ρ₁^pred, ρ₁)`。**平衡"端点精度"与"流动平滑"** |
| **耗散权重 μ 的作用** | `μ=0` → 相对 L2 升到 **0.73±0.22**、平均涡量**爆炸到 204**；`μ∈[10⁻³, 2×10⁻²]` → 相对 L2 稳定在 **0.12–0.14**，平均涡量从 15.0 单调降到 6.8 |
| **FNO 骨干** | 全局感受野 + 模态索引权重；跨分辨率评估（`64²/128²/256²` 分别训练，零样本迁移） |
| **通过平流推进密度** | 推理不是 ODE 数值求解，**是欧拉平流**：反复网络查询 + 平流步 |
| **训练阶段调度** | 3D 最后阶段**关闭动能项**（仅耗散 + 终端罚），因为动能项在 3D rollout 中代价过高 |
| **实时交互系统** | MNIST 训练的操作器部署为"绘画链"界面：左画布画源、中画布画目标 → 右画布生成 50 步无散度 rollout；手绘笔画裁剪、填充到画布 70%、模糊、质量归一化以匹配训练采样器 |

---

## 公式

### 连续时间速度场与流 ODE

```math
\frac{d\phi_t(\bm{x})}{dt}=\bm{v}_\theta(\phi_t(\bm{x}),t),\qquad \phi_0(\bm{x})=\bm{x}
```

密度按**连续性方程**演化：

```math
\partial_t\rho_t+\nabla\cdot(\rho_t\,\bm{v}_\theta)=0
```

### Benamou–Brenier 动力学最优传输

```math
\min_{\bm{v},\rho}\int_0^1\int_\Omega \frac{1}{2}\rho_t(\bm{x})\|\bm{v}_t(\bm{x})\|^{2}\,d\bm{x}\,dt
\quad \text{s.t.}\quad \partial_t\rho_t+\nabla\cdot(\rho_t\bm{v}_t)=0,\ \rho_{t=0}=\rho_0,\ \rho_{t=1}=\rho_1
```

最优值 `= ½W₂²(ρ₀,ρ₁)`。

### 不可压约束（Navier–Stokes）

```math
\partial_t\bm{v}+(\bm{v}\cdot\nabla)\bm{v}=-\nabla p+\nu\Delta\bm{v}+\bm{f},
\qquad
\nabla\cdot\bm{v}=0
```

### 流函数 / 向量势（构造性无散度）

```math
\text{2D:}\quad \bm{v}=\nabla^{\perp}\psi=(\partial_y\psi,\,-\partial_x\psi)
\qquad
\text{3D:}\quad \bm{v}=\nabla\times\bm{\Psi}
```

### 摊销正则化输运目标（训练损失）

```math
\mathcal{L}
=\lambda_{\mathrm{KE}}\underbrace{\int_0^1\!\!\int_\Omega \frac{1}{2}\rho_t\|\bm{v}_t\|^2}_{\text{动能（3D 末段关闭）}}
+\lambda_\mu\underbrace{\int_0^1\!\!\int_\Omega \rho_t\|\bm{v}_t\|^2\,\mathrm{diss}}_{\text{耗散}}
+\lambda_T\underbrace{D(\rho_1^{\mathrm{pred}},\rho_1)}_{\text{终端罚（平方 }L^2\text{）}}
```

### 动量一致性诊断（Leray 投影）

```math
\bm{m}=\partial_t\bm{v}+(\bm{v}\cdot\nabla)\bm{v}-\nu\Delta\bm{v},
\qquad
\bm{f}_{\mathrm{imp}}=\mathbb{P}[\bm{m}]
```

`ℙ` 为 Leray 投影（去掉被周期压力平衡的部分）。归一化比值：

```math
q=\frac{\|\bm{f}_{\mathrm{imp}}\|}{\|\partial_t\bm{v}\|+\|(\bm{v}\cdot\nabla)\bm{v}\|+\|\nu\Delta\bm{v}\|}
```

### 数值诊断量

```math
\delta_M=\frac{\text{钳制/归一化前单步最大绝对质量变化}}{\text{初始质量}},
\qquad
\delta_H=\text{最终与初始格点值排序后的相对 }L^2\text{ 距离}
```

---

## 代码片段

```python
# VIOT 推理：网络查询 → 谱无散度速度 → 平流推进
import torch

class VIOT:
    def __init__(self, fno, dim=2, modes=16, width=32, layers=6, kmax=0.25):
        self.fno, self.dim = fno, dim
        self.modes, self.kmax = modes, kmax

    def velocity(self, rho_t, rho_target, t):
        """FNO 预测流函数(2D)/向量势(3D)，再做谱 curl → 谱无散度速度"""
        psi = self.fno(rho_t, rho_target, t)            # (B, 1, H, W) 或 (B, 3, D, H, W)
        if self.dim == 2:
            v = spectral_curl_2d(psi, kmax=self.kmax)   # v = ∇^⊥ψ
        else:
            v = spectral_curl_3d(psi, kmax=self.kmax)   # v = ∇×Ψ
        return spectral_project_divergence_free(v)       # 残差 ~1e-6（舍入量级）

    @torch.no_grad()
    def rollout(self, rho_source, rho_target, steps=50, T=1.0):
        rho = rho_source.clone()
        dt = T / steps
        for k in range(steps):
            t = torch.full_like(rho_source, k * dt)
            v = self.velocity(rho, rho_target, t)       # 无需优化，直接前向
            rho = advect(rho, v, dt)                    # 2D: midpoint-MacCormack
            rho = clamp_positive(rho)
            rho = renormalize_mass(rho)
        return rho

# ---- 训练：端点对 + 摊销正则化目标（无监督轨迹）----
def train_step(model, rho0, rho1, lam_ke=1.0, lam_mu=1e-2, lam_T=1.0, steps=50):
    rho = rho0
    ke = mu_term = 0.0
    for k in range(steps):
        t = torch.full_like(rho0, k / steps)
        v = model.velocity(rho, rho1, t)
        ke   += 0.5 * (rho * (v**2).sum(dim=1)).mean()
        mu_term += (rho * (v**2).sum(dim=1)).mean()      # 耗散正则
        rho = advect(rho, v, 1.0/steps)
    L_ke = ke / steps
    L_T  = ((rho - rho1)**2).flatten(1).sum(1).mean()    # 终端平方 L2
    # 3D 最后阶段关闭动能项
    return lam_ke*L_ke + lam_mu*mu_term/steps + lam_T*L_T
```

---

## 实验结论

- **2D 数据集**：MNIST 数字（`64²/128²/256²`）、MPEG-7 轮廓
- **3D 数据集**：3D **"SMOKE" 字体序列**、3D 人体姿态序列（HuMMan）、3D 球→飞机输运、3D 体积字体链
- **基线**：**逐实例优化方法**（伴随法/可微模拟基线，每对新端点从零优化，**~1 小时**）；网络骨干对照：CNN+MLP、Transformer、DiT、FNO
- **硬件**：单张 NVIDIA A100

### 骨干对比（MNIST @ 64²，终端 L2 越低越好）

| Backbone | Terminal L2 ↓ | KE/pix | Enst | Params |
|---|---|---|---|---|
| CNN+MLP | 0.0236 | 0.216 | 943 | 7.5 M |
| Transformer | 0.0197 | 0.126 | 473 | 7.7 M |
| DiT | 0.0250 | 0.108 | 508 | **32.6 M** |
| **FNO** | **0.0081** | **0.046** | 67 | 6.4 M |

⭐ **FNO 在终端误差上比次优（Transformer）好 2.4×，且参数量最少**。

### 约束参数化对比（MNIST 128²，100 对）

| Parameterization | Terminal L2 ↓ | Relative L2 ↓ | ⟨\|∇·v\|⟩ |
|---|---|---|---|
| Helmholtz projection | 0.01019 ± 0.00248 | 0.580 ± 0.141 | **3.2×10⁻⁶** |
| Soft penalty | 0.00940 ± 0.00240 | 0.535 ± 0.137 | **0.386** ← 残差大 |
| **VIOT (hard curl)** | **0.00373 ± 0.00074** | **0.212 ± 0.042** | **4.1×10⁻⁶** |

⭐ **关键**：两种硬约束的散度都到舍入误差级；但 **curl 的终端误差比 Helmholtz 投影低 2.7×**。**软惩罚留下 0.386 的散度残差**——说明"软约束"在流体里是不可接受的。

### 性能（单 A100）

| 配置 | 耗时 |
|---|---|
| 2D 256²，50 步 | **0.38–0.46 s** |
| 2D 交互式合成输入基准 | **0.46 s** |
| 3D 128³，50 步 | **~55 s** |
| 对照：逐实例优化基线 | **~1 小时** |

→ **约 10⁴× 在线加速**（⚠️ 仅指在线推理，不含离线训练；总成本 `T_train + Q·T_infer`）。

### 数值诊断

- 每步最大原始质量变化 **< 0.17%**
- 3D 直方图变化较大，源于**单次半拉格朗日平流的数值混合**（故 3D 用单次而非 MacCormack）
- 涡量（enstrophy）：`μ=0` 时爆炸到 **204**；`μ∈[10⁻³,2×10⁻²]` 时从 15.0 单调降到 6.8

### 交互系统

用户手写 "VIOS" → 搬运到多行 "Thx You"。⭐ **训练只见过孤立数字，却能处理手绘文字与连通字形**（OOD 泛化）。"Continue" 按钮把最终密度搬到源画布以接续下一段，**无需重训**。

---

## 局限性

- 实验主要在 **256² (2D) / 128³ (3D)** 网格，训练 rollout 较短
- **更大网格与更长 rollout 增加显存代价**；跨分辨率精度还取决于速度单位与带宽
- ⭐ **谱表示是周期的、且只表示零均值速度**；离格密度采样用边界扩展
- **固壁与无滑移边界条件需要与无散度表示兼容的边界处理**（未做）；独立的平均流需要谐波速度分量
- **不支持受控质量源/汇**；输运目标**不强制动量方程**
- 数值平流、钳制、归一化**会改变密度值分布**（3D 尤甚），某些形变出现**细尺度丝缕**
- **关键帧段之间存在速度跳变**（段接合处）
- 算子**按数据集训练**；HuMMan 实验测的是姿态插值，**未验证对未见受试者/动作片段的泛化**
- 对照集**尚未包含"混合的学习式模拟器 + 控制"管线**
- 未来工作提到 **Blender / Houdini 插件**（把绘画式关键帧过渡带进现有工作流）——⭐ 说明作者自己把定位放在 DCC 创作工具

---

## 相关工作

- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] — 同日入库的求解器级优化（LBM 量化）
- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] — 折射介质反演
- [[2026-03-15-Optimal-Transport-Fluid-Simulation]] — ⭐ **最优传输流体模拟**（同源主题的前置笔记）
- [[2026-03-11-DiffusionHarmonizer-Neural-Reconstruction-Simulation]] — 扩散先验 + 物理重建
- [[2026-12-05-FSI-WM-Control-Oriented-World-Models-Fluid-Solid]] — 控制导向世界模型
- 论文内相关：Treuille et al. 2003、McNamara et al. 2004（关键帧流体控制）、Benamou–Brenier 2000、Arnold 1966、Brenier 1989、Leray 1934、FNO (Li et al. 2020)、Flow Matching (Lipman et al. 2022/2024)、Normalizing Flows (Chen et al. 2018)、Diffusion/OT priors (Wei et al. 2024, Baldan et al. 2025)、Neural Monte Carlo Fluid (Jain et al. 2024)

---

## 实现建议

- **实现难度**：**中高**。FNO 本身不难；真正的工作在**谱 curl 的正确实现**（FFT 域求导 + 模态截断）与**通过平流做反向传播**（显存是主要约束）
- **预期性能**：
  - 2D 256² 50 步 rollout：**0.38–0.46 s**（A100）
  - 2D 交互式：**0.46 s** → 可接受交互
  - 3D 128³ 50 步：**~55 s** → **仍不够实时**
  - ⚠️ 训练成本未披露；3D 需"关闭动能项"的分阶段训练
- **适用场景**：
  - ✅ **交互式烟雾/密度场关键帧设计**（画源画目标 → 实时预览）
  - ✅ **形态/字体的流体式变形动画**（3D 字体链是最亮眼的 demo）
  - ✅ 需要**多解复用**的场景（一个算子服务大量端点对）
  - ✅ 需要**严格无散度**的运动规划（硬约束保证）
  - ⚠️ 3D 高分辨率实时 → 需要更强硬件或降分辨率
  - ❌ 固壁/无滑移边界、多相流、粘弹性流、自由表面

### ⭐⭐ 对流体渲染落地路线的具体启示

1. ⭐⭐⭐ **"摊销"是当前流体渲染最被低估的加速杠杆。** 本篇把关键帧流体控制从 **1 小时/对** 压到 **0.46 秒/对**（**~10⁴×**）。⭐ 渲染端的对偶问题同样成立：**给定"起点烟雾形态"和"终点形态"，能否训练一个算子直接生成中间过程？** 这比逐实例优化（伴随法/可微模拟）更适合交互式创作——用户拖动目标形态时，**不能等 1 小时**。

2. ⭐⭐⭐ **硬约束优于软约束，且差距是量级的。** 数据很硬：软散度惩罚留下 **0.386** 的散度残差，两种硬约束都在 **10⁻⁶**（舍入级）；且硬 curl 的终端误差比 Helmholtz 投影**还低 2.7×**。⭐ **对流体渲染的启示**：不要用"加惩罚项"去逼近不可压/守恒律——用**构造性参数化**（流函数、向量势、散度自由投影）从一开始就满足约束，既省去调参，又更准。这是可以直接搬到**密度场平流、粒子输运、纹理平流**上的模式。

3. ⭐⭐ **耗散正则项 `μ` 是"看起来不重要、实际决定成败"的一项。** `μ=0` → 涡量爆炸到 **204**（相对 L2 劣化到 0.73）；给对 `μ` 后涡量降到 6.8、精度稳定在 0.12–0.14。⭐ **输运/平流类模型的共性**：不加平滑/耗散项时，高频结构会指数增长。渲染端的对应物是**平流方案的选择**（MacCormack / BFECC / 涡量约束 / 多步 RK）——⭐ **"涡量爆炸"就是"渲染出噪点与锯齿"的物理版本**，这个诊断指标值得直接借用。

4. ⭐⭐ **FNO 是"跨分辨率 + 全局感受野"的性价比赢家。** 同一数据集上 FNO 终端误差 0.0081，比次优 Transformer 低 2.4×，参数量却最少（6.4M vs DiT 32.6M）。⭐ **对体积渲染的启示**：FNO 的**模态索引权重**天然支持"不同分辨率/不同网格"的复用——这与本库里 VolGauss（体积 → 紧凑高斯代理）关心的问题同源。⭐ **如果要把体积密度场做成"可跨分辨率推理的算子"，FNO 是比 Transformer/DiT 更合适的骨干**。

5. ⭐ **"从端点对训练、不需要监督轨迹"大幅降低了数据门槛。** 训练只需 `(源密度, 目标密度)` 对，**不需要中间过程标注**。⭐ 对渲染端：可以用**程序化生成的密度对**（比如两个随机高斯团、两个字体形状、两个噪声场）**自动造训练数据**，无需人工标注中间动画——这让"训练一个流体风格算子"的成本大幅下降。

6. ⭐ **OOD 泛化来自"算子化"而非"记忆"。** 训练只见孤立 MNIST 数字，却能处理手绘 "VIOS"→"Thx You"。⭐ 这提示：**只要把"任务"表述成算子（输入端点 → 输出过程），就更容易获得泛化**；反过来，逐实例优化的方法**没有任何泛化能力**。

---

## 相关笔记

- [[2026-12-12-Daily-Paper-Search-Report]]
- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]]
- [[2026-03-15-Optimal-Transport-Fluid-Simulation]]
