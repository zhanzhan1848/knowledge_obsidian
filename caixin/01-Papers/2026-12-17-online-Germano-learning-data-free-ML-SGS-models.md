---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, LES, SGS, machine-learning, turbulence, Germano-identity, neural-network]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.27198
---

# Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity |
| **作者** | Tom Hickling (Bristol), Justin Sirignano (Oxford), Jonathan MacArt (Notre Dame) |
| **发表** | arXiv:2612.27198 [physics.flu-dyn; cs.LG], 2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.27198) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.27198 |
| **代码** | 未提供（论文声明 all oGL-trained models were found to be stable without ad hoc clipping） |

---

## 核心贡献

> **用 Germano 恒等式做在线损失函数，在 LES 仿真进行过程中直接训练神经网络 SGS 模型——完全不需要 DNS 训练数据，也不依赖低 Re 数据向高 Re 的外推。**

1. 提出 **online Germano learning (oGL)**：在每个时间步对瞬时 Germano 误差做廉价随机梯度下降（SGD），让参数收敛到 Germano 误差**时间平均**的极小值点，从而**隐式地**实现了经典动态模型中的"平均化"稳定机制，无需 ad hoc 裁剪或限幅。
2. 突破经典动态模型的限制：动态 Smagorinsky 依赖对参数的**线性**依赖，而 oGL 支持对参数的**任意非线性依赖**（包括神经网络权重），这正是 ML-SGS 模型难以用动态法标定的根本原因。
3. 在**强迫均匀各向同性湍流 (FHIT)** 与**壁面解析湍流道流**上验证：局部平衡涡粘模型与动态 Smagorinsky 一致；**各向异性 oGL-Stress 模型在所有测试指标上超越所有经典模型**。

---

## 技术方案

### 核心思想

Germano 恒等式给出解析 SGS 应力与网格/测试滤波后可分辨量之间的恒等关系：

$$\mathcal{C}_{ij} = \langle \overline{u_i u_j} - \overline{u_i}\overline{u_j} \rangle - \langle \overline{u_i}\overline{u_j} \rangle$$

模型的预测 SGS 应力张量 $\tau_{ij}^{model}$ 与解析值 $\mathcal{C}_{ij}$ 之间的**逐点平方误差**即构成损失函数 $\mathcal{J}$。oGL 的关键在于：损失依赖模型参数的方式是**一般性的非线性映射**，因此不能用动态模型的线性最小二乘闭式解，而可以用**随机梯度下降在线求解**。

$$
\nabla_{\theta} \mathcal{J} = 2\,\overline{(\tau^{model}_{ij} - \mathcal{C}_{ij})}\,\frac{\partial \tau^{model}_{ij}}{\partial \theta}, \qquad \theta \leftarrow \theta - \eta \nabla_{\theta}\mathcal{J}
$$

因为每一步只取**瞬时**（未平均）的 Germano 误差，噪声很大；但噪声在时间上的平均恰好起到正则化与稳定作用——这正是经典动态模型中"全域平均分母/分子"所起的作用。**这是 oGL 最漂亮的地方：用随机梯度代替显式平均。**

### 关键技术

| 技术 | 说明 |
|------|------|
| **oGL- (Eq. 22)** | 局部平衡涡粘模型：$\tau^{model}_{ij} = -C_\nu \overline{S} \overline{S}_{ij}$，对标量系数 $C_\nu$ 在线优化 |
| **oGL-Stress (Eq. 25)** | 各向异性应力模型：$\tau^{model}_{ij} = -C_\nu \overline{S}(\overline{S}_{ij} - \frac{\delta_{ij}}{3}\overline{S}_{kk})$，张量级 GIE 目标 |
| **Tensor-GIE (Eq. 16)** | 逐点张量级 Germano 恒等式误差，只有一个非局部源（滤波） |
| **Vector-GIE (Eq. 17)** | 矢量级 GIE，非局部源有两个（滤波 + 导数），要求更严 |
| **RMSprop 优化器** | 通道流中问题条件数差，SGD 无效，**必须**用 RMSprop |
| **SGD 优化器** | FHIT 均匀湍流中问题良态，普通 SGD 即可 |
| **学习率衰减** | 设定使学习率在 100 时间单位（FHIT）/ 10 CTU（通道流）内衰减一个数量级 |
| **隐式平均化** | 参数本身充当时间滤波器，天然稳定，无需输出裁剪 |

---

## 公式

### Germano 恒等式与损失

$$
\mathcal{C}_{ij} = \overline{\overline{u_i u_j}} - \overline{u_i}\,\overline{u_j}
$$

$$
\mathcal{J}_{ij}(\theta) = \left(\tau^{model}_{ij}(\theta) - \mathcal{C}_{ij}\right)^2, \qquad
\mathcal{J}(\theta) = \overline{\mathcal{J}_{ij}(\theta)}
$$

### 壁面摩擦系数误差指标

$$
\epsilon_{c_f} = \frac{|c_f^{LES} - c_f^{DNS}|}{c_f^{DNS}}
$$

---

## 代码片段

```python
# oGL 主循环伪代码（作者实现为 Python/MPI）
for step in range(n_steps):
    # 1) 推进求解器一步（MAC 交错网格 + projection）
    u = advance_FSI(u, dt)

    # 2) 计算网格滤波与测试滤波后的解析 SGS 应力
    C_ij = compute_germano_identity(u, filter_type="box")

    # 3) 模型预测
    tau_model = sgs_model(u, theta)          # tau = f(u, theta), theta 可为 NN 权重

    # 4) 在线梯度步（只用瞬时误差，噪声由时间平均自然抑制）
    loss = ((tau_model - C_ij)**2).mean()
    loss.backward()
    optimizer.step()                          # FHIT: SGD ; 通道流: RMSprop
    optimizer.zero_grad()

    # 5) 学习率按预定时间尺度衰减一个数量级
    scheduler.step()
```

> 注意：**不需要**任何 clipping / limiting / positivity constraint。稳定性来自参数在时间上的隐式平均。

---

## 实验结论

### 算例 1：强迫均匀各向同性湍流 (FHIT)

- 三重周期域，Taylor 尺度 Reynolds 数（按 Nista et al. 设置），涡量球形波数范围内的无散强制
- LES 网格为 DNS 的**激进化粗化**，网格间距 = 0.3 Kolmogorov 微尺度
- oGL 模型参数由**标准 SGD** 更新

**Table 1（动能谱误差 ε 与 PDF 的 Wasserstein 距离）**

| 模型 | GIE (%) | ε_kinetic (%) | W_vorticity | W_strainrate |
|------|---------|--------------|-------------|--------------|
| No model | – | 41.9 | 34.5 | 49.2 |
| 静态 Smagorinsky | – | 10.6 | 6.87 | 4.57 |
| DS (动态 Smagorinsky) | – | 11.8 | 5.54 | 2.52 |
| oGL-$C_\nu$ | 12.0 (Tensor) | 5.84 | 3.13 | – |
| **oGL-Stress** | **3.23 (Tensor)** | **4.01** | **0.939** | – |

- 归一化瞬时 tensor-GIE 估计：oGL-$C_\nu$ 降低 **~10%**，oGL-Stress 降低 **60%**
- 梯度 L2 范数下降 **3–4 个数量级**（在统计采样所需时间之前即收敛）
- **oGL-Stress 在所有三项误差指标上最低**，相对最优经典模型改进倍数：动能谱 **3.3×**、涡量 PDF **2.7×**

### 算例 2：壁面解析湍流道流

| 算例 | 参考 | $Re_\tau$ | 域长（半壁高倍数） |
|------|------|---------|-------------------|
| MKM395 | Moser et al. | 395 | 6,900 |
| LM544 | Lee & Moser | 544 | 10,000 |

| 算例 | 壁法向网格 | 壁面 $\Delta y^+$ | 中心线 $\Delta y^+$ | 相对 DNS 粗化 |
|------|------------|-----------|----------------|--------------|
| MKM395 | 50 | 0.40 | 37.0 | 19 |
| LM544 | 85 | 0.27 | 25.6 | 20 |

- 壁法向 **tanh 展布**，流向/展向均匀
- LM544 中瞬时 vector-GIE 降低 **just over 40%**，梯度 L2 范数降低 **>2 个数量级**
- **必须用 RMSprop**（SGD 不动）——作者假设源于湍流道流的非均匀性导致优化问题条件数变差
- 通道流中 oGL-Stress **表现很差**（与已知文献一致：壁面解析 LES 中动态各向异性模型本就需要修改优化技术）

### ⚠️ 一个重要的负面结论

> **MKM395 中，误差随隐层单元数增加而增大。** H10 时一阶统计量与 DS 几乎不可区分；H25 在 log-layer 出现明显失配，$y^+ > 20$ 处失配显著，壁法向速度脉动被进一步压低 → 归因于 **SGS 耗散增强**。

**Germano 误差更小 ≠ 解更准确。** 网络宽度实际上成为一个**建模参数**，而 oGL 本身**无法自动确定**它。这是本文最重要的警告：oGL 优化的是一个物理上不完美的目标函数，模型容量必须外部调节。

---

## 局限性

- **优化目标与真值脱耦**：GIE 误差最小化不保证统计量准确；模型容量（网络宽度）成为未确定的超参
- **通道流中各向异性模型失败**：oGL-Stress 在壁面解析 LES 中表现很差，需引入 Morinishi & Vasilyev 类修正
- **通道流需要 RMSprop**：条件数恶化，"在线廉价优化"的承诺打了折扣
- **仍需人为设定学习率衰减时间尺度**（100 时间单位 / 10 CTU），本质是又一个超参
- 论文**未声称**在高 Re 学术流动中完成了稳健验证，oGL 的高 Re 可扩展性仍是**方向性承诺**而非既成事实
- 只测试了局部平衡与单一各向异性闭合形式，未覆盖非平衡闭合

---

## 相关工作

- [[2026-12-16-EARSM-nonlinear-eddy-viscosity-transonic-aerodynamics]] — 同为非线性涡粘，但用离线标定而非在线学习
- [[2026-12-16-slip-velocity-finite-size-fibers-turbulence]] — DNS 作为真值来源的另一种湍流建模路径
- Germano identity / dynamic Smagorinsky 模型族
- ML-SGS: a priori 标定 / hybrid 动态+ML / Germano 辅助外推三类路线

---

## 实现建议

- **实现难度**: ⚠️ 中等偏高 — 需要完整实现 Germano 恒等式（网格滤波 + 测试滤波）、可微分 SGS 模型、以及在 CFD 主循环内嵌 PyTorch/JAX 自动微分。**模型参数必须能穿透求解器传回优化器**
- **预期性能**: 每个时间步仅一次前向 + 一次反向，代价约为无 SGS LES 的 1.3–2×；FHIT 中参数在 ~100 时间单位内收敛
- **适用场景**:
  - ✅ 高 Re 壁面/内部流动的 LES，DNS 数据不可得时
  - ✅ 需要避免 ad hoc 裁剪的工程级 LES（稳定性自动获得）
  - ✅ 各向异性闭合模型的在线标定（各向同性湍流场景）
  - ⚠️ 壁面解析通道流需注意各向异性模型失效
  - ❌ 瞬态强非定常流动（参数来不及收敛）
- **落地要点**:
  1. 起点用 SGD + 各向同性湍流，确认流程跑通后再换 RMSprop + 壁面流
  2. **必须**做宽度扫描（H10 / H25 / H50），并以统计量误差而非 GIE 损失作为选择标准
  3. 学习率衰减时间尺度应与流动的物理时间尺度挂钩（如 convective time units）
  4. 混合精度下梯度噪声会更大，FP32 反向更稳妥
