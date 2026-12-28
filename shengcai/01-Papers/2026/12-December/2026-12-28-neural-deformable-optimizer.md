---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 布料仿真, 学习型求解器, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.31513
---

# Neural Deformable Optimizer

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Neural Deformable Optimizer |
| **作者** | Jingyu Zhou, Chenyang Zhou, Junjie Cao, Miles Macklin, Anka He Chen（\* 共同一作，† 通讯作者） |
| **发表** | arXiv preprint, 2026（v1: 2026-11-18；v2: 2026-12-22）；v2 摘要已从 "cloth simulation" 扩展为 "deformables simulation" |
| **链接** | [原文](https://arxiv.org/abs/2612.31513) |
| **DOI** | [10.48550/arXiv.2612.31513](https://doi.org/10.48550/arXiv.2612.31513) |
| **代码** | 未公开（论文未给出代码仓库链接） |

> arXiv ID: 2612.31513 · Categories: cs.GR (主), cs.CV, cs.LG, cs.RO
> Venue/comment: 论文未标注会议投稿信息
> 实现栈: PyTorch + NVIDIA Warp (GPU 梯度/碰撞检测/DAT 截断)

---

## 核心贡献

> 把"学习的一步式代理模拟器"改造成"学习的迭代式优化器"——GNN 只读增量势的梯度与历史更新，逐步逼近 implicit Euler 解，从而把数值稳定化技术（DAT 截断）内联进求解循环，实现真正穿透自由且可迭代收敛的可变形体仿真。

1. **学习型迭代求解器**：以 GNN 替代 Newton/VBD 的更新规则，对 implicit Euler 的增量势做迭代最小化。收敛时与 Newton 匹配，而代价只是其一小部分（同等 wall-clock 下 residual 比 VBD 低 2 个数量级、比 Newton-CG 低 4 个数量级）。
2. **穿透自由（penetration-free）**：每次迭代后插入 DAT（Divide and Truncate）平面截断，且**下一迭代从截断后的状态继续**，因此不会像"事后过滤 one-shot 预测"那样把布料"锁死"在过滤点。
3. **"Gradient is All You Need"**：网络只接收当前梯度、前一梯度、前一位移三个量（共 113,574 参数 / 约 110K），**不读质量、材料、位置、形变或 Hessian**。因此新的能量项（缝合、塑性、体积弹性）只需通过梯度"接入"，无需改架构、无需重训；且与离散化无关（三角面片/四面体通用）。
4. **完全无监督训练**：不使用 teacher solver、不使用仿真轨迹数据——**增量势本身就是损失函数**。仅用 56 段人体运动 + 15 个单层服装，在单张 RTX 4090 上训练 98 分钟收敛；所有实验共享同一次训练，无重训或微调。
5. **对传统求解器弱点的鲁棒性**：对高网格分辨率、刚度比、质量比、极端形变的敏感度远低于传统求解器（全局求解器在单元退化时数值失稳，NeDO 可从完全压扁状态恢复）。
6. **跨场景泛化**：单层服装训练 → 多层服装、未见材料参数、无交互伙伴的扭转、多层布料落到旋转球、Franka 机械臂折叠、塑性变形、76K 顶点/181K 四面体体积弹性体，全程保持穿透自由。

---

## 技术方案

### 核心思想

传统数值求解器（Newton、IPC、projective dynamics、L-BFGS、Jacobi/Chebyshev 梯度下降、VBD、PBD、XPBD、AVBD…）各自有固定弱点：局部求解器在高分辨率下信息传播慢、全局求解器单步贵且在极端形变下易失稳、primal 求解器怕高刚度比、dual 求解器怕高质量比。学习型求解器此前分两类：**one-shot 代理模型**（pose-conditioned garment、neural field、neural subspace，维度绑定训练资产）与**mesh-based one-shot simulator**（ContourCraft、SENC、ClothTransformer）——它们虽不绑定单一服装，但**一次前向直接出下一帧**，训练完无法再提升精度（没有 residual 可监控），也没有"迭代"这一载体来挂载 CCD/barrier/DAT 等稳定化技术；只能把碰撞当训练 loss（无穿透自由保证）或事后 CCD 过滤（会锁死）。

NeDO 的做法是**保留求解循环，只学习更新规则**：把布料写成三角网格 `M=(V,E,T)`，每步从 VBD 的 adaptive initialization 出发，用 GNN 反复预测顶点位移 `ΔX`，每次迭代后做 DAT 截断保证状态穿透自由，`K` 次迭代后提交为下一时刻状态。关键在于 GNN 的输入被压到最小——只有增量势梯度与历史更新——这同时带来三个好处：参数量极小、能量形式与网格类型无关（只通过梯度体现）、训练目标就是待最小化的增量势（天然无监督）。

### 关键技术

| 技术 | 说明 |
|------|------|
| **隐式 Euler 增量势** | `G(X) = (1/2h²)||X − Y||_M² + E(X)`，`Y = X^t + h V^t + h² a_g`（重力惯性预测）；`E` 含 stable Neo-Hookean（三角形弹性、去掉 log 项）、hinge-angle 弯曲能、接触与摩擦项 |
| **GNN 节点特征（仅 3 项）** | `f_i = (g_i^{(k)}, g_i^{(k−1)}, Δx_i^{(k−1)})`，其中 `g_i^{(k)} = ∇_{x_i} G(X^{(k)})`；**梯度是唯一从场景读取的物理信息** |
| **梯度归一化** | 整个网格的梯度用当前梯度的同一个 RMS 值归一化，保留当前/前一梯度的相对幅度 |
| **共享 MLP 编码 + 一步邻域聚合** | `v_i = MLP_{f→v}(f_i)`；`v_i ← v_i + MLP_{N→v}( (1/|N(i)|) Σ_{j∈N(i)} v_j )`；**只做 1 跳（one-ring）mean aggregation** |
| **位移分解为 scale × direction** | `Δx_i^{(k)} = s^{(k)} · d_i^{(k)}`；方向头 `d_i = MLP_{v→d}(LayerNorm(v_i))`；尺度头用**全网格 mean pooling** 得到标量 `l`，再 `s^{(k)} = s^{(k−1)} · exp(l^{(k)})`（跨迭代**全局尺度**递推） |
| **初始值** | 首个时间步 `s^{0,(−1)} = 1e−4`，`g^{0,(−1)} = 0`，`Δx^{0,(−1)} = 0`；后续时间步从上一时刻继承 |
| **VBD adaptive initialization** | 每个时间步的 `X^{t,(0)}` 由 VBD 的自适应初始化给出：按顶点上一时间步沿重力方向的加速度大小，缩放惯性预测中的重力项 |
| **三次接触能** | 逐 vertex–triangle 与 edge–edge 对：`E_p = k_c (max(r_c − d_p, 0))³`；`r_c` 为接触激活距离，`d_p` 为图元间距，`k_c` 为惩罚权重。**穿透下仍有限且可微**（因此训练可从相交状态开始） |
| **平滑 Coulomb 摩擦** | 法向载荷 `N_p = |∂E_p/∂d_p|`；`E_{f,p} = μ_f N_p ψ(||u_p||)`，`u_p` 为该对在一个时间步内的相对切向位移，`ψ` 为零附近范数的平滑近似 |
| **DAT (Divide and Truncate)** | 每次迭代后做平面截断：`X^{(k+1)} = X^{(k)} + T(ΔX^{(k)})`。**关键**：下一迭代从截断状态继续，布料继续朝解移动而不锁死 |
| **Animated Body 作为可变形表面** | DAT 只防 cloth–cloth，无法阻止动画身体插入布料。做法：把身体建模为可变形表面，被驱动趋向其规定的动画目标位；身体目标 = 惯性项 + 相对目标几何定义的 membrane/bending 能 + 把身体顶点拉向目标位置的弹簧能；接触能通过梯度耦合 cloth 与 body。**同一网络同时预测两个表面的更新**，并对联合更新做 DAT 截断 |
| **完全无监督训练** | 损失 = 更新后配置处的增量势：`L_train = (1/|B|) Σ_b G_b(X_b + ΔX_b(θ))`；**反传仅穿过当前一次优化迭代**；每个实例的反向梯度单独归一化以平衡不同优化阶段的信号，参数梯度再跨实例平均 |
| **训练实例池与课程** | 池中 12 个仿真实例，每次采样后推进**一次优化迭代**；实例用完 substep 数或数值失稳即重置。采样范围：密度 ρ∈[0.1,1.0]、膜参数 μ∈[5,25]、λ∈[10,50]、弯曲刚度 kb∈[1e−6,0.005]、摩擦 μf∈[0.1,1.5]、体型参数∈[−3,3]；迭代预算从 {10,20,30} 随机选并在实例生命周期内固定 |
| **网络与训练超参** | 96 维 latent，113,574 可学习参数，训练 5×10⁵ steps，lr 从 1e−4 衰减到 1e−7，batch size 8，池 12 实例，RTX 4090 单卡 98 分钟 |
| **推理加速** | 布料状态与梯度存 FP32，网络跑 FP16；`torch.compile` 编译 + **CUDA Graph 捕获整个迭代求解器**以降低 kernel launch 开销 |
| **动态碰撞触发** | 任意点的累积位移达到碰撞检测距离的 85% 的一半时，动态触发碰撞检测 |
| **运行时拆解（Two Layers 场景）** | 碰撞检测 53.5%、DAT 11.4%、网络前向 15.8%、梯度 8.5%、其他 10.7% |

---

## 公式

```math
// (1) 隐式 Euler：最小化增量势
\mathbf{X}^{t+1}
=\arg\min_{\mathbf{X}} G(\mathbf{X})
=\arg\min_{\mathbf{X}}
\left[\frac{1}{2h^{2}}\|\mathbf{X}-\mathbf{Y}\|_{M}^{2}+E(\mathbf{X})\right],
\qquad
\mathbf{Y}=\mathbf{X}^{t}+h\mathbf{V}^{t}+h^{2}\mathbf{a}_{g}

// (2) 迭代更新
\mathbf{X}^{t,(k+1)}=\mathbf{X}^{t,(k)}+\Delta\mathbf{X}^{t,(k)}

// (3) 节点特征（仅梯度与历史）
\mathbf{f}_{i}^{t,(k)}
=\left(\mathbf{g}_{i}^{t,(k)},\;\mathbf{g}_{i}^{t,(k-1)},\;\Delta\mathbf{x}_{i}^{t,(k-1)}\right),
\qquad
\mathbf{g}_{i}^{t,(k)}=\nabla_{\mathbf{x}_{i}}G(\mathbf{X}^{t,(k)})

// (4) 共享 MLP 编码
\mathbf{v}_{i}^{t,(k)}=\text{MLP}_{\mathbf{f}\to v}\!\left(\mathbf{f}_{i}^{t,(k)}\right)

// (5) 邻域聚合（one-ring mean aggregation）
\mathbf{v}_{i}^{t,(k)}
=\mathbf{v}_{i}^{t,(k)}
+\text{MLP}_{\mathcal{N}\to v}\!\left(\frac{1}{|\mathcal{N}(i)|}\sum_{j\in\mathcal{N}(i)}\mathbf{v}_{j}^{t,(k)}\right)

// (6) 位移分解为 scale 与 direction
\Delta\mathbf{x}_{i}^{t,(k)}=s^{t,(k)}\cdot\mathbf{d}_{i}^{t,(k)}

// (7) 方向头
\mathbf{d}_{i}^{t,(k)}=\text{MLP}_{\mathbf{v}\to\mathbf{d}}\!\left(\text{LayerNorm}(\mathbf{v}_{i}^{t,(k)})\right)

// (8) 全局尺度头（mean pooling → 乘性修正）
l^{t,(k)}=\text{MLP}_{\mathbf{v}\to l}\!\left(\frac{1}{|\mathcal{V}|}\sum_{i\in\mathcal{V}}\mathbf{v}_{i}^{t,(k)}\right),
\qquad
s^{t,(k)}=s^{t,(k-1)}\exp\!\left(l^{t,(k)}\right)

// (9) 候选更新
\Delta\mathbf{X}^{t,(k)}=s^{t,(k)}\mathbf{d}^{t,(k)}

// (10) 三次接触能
E_{p}=k_{c}\left({\max}(r_{c}-d_{p},0)\right)^{3}

// (11) DAT 截断
\mathbf{X}^{t,(k+1)}=\mathbf{X}^{t,(k)}+\text{T}(\Delta\mathbf{X}^{t,(k)})

// (12) 无监督训练损失（增量势即损失）
\mathcal{L}_{\mathrm{train}}
=\frac{1}{|\mathcal{B}|}\sum_{b\in\mathcal{B}}G_{b}\!\left(\mathbf{X}_{b}+\Delta\mathbf{X}_{b}(\theta)\right)

// (13) 平滑 Coulomb 摩擦势（附录 B）
E_{f,p}=\mu_{f}N_{p}\,\psi\!\left(\left\|\mathbf{u}_{p}\right\|\right),
\qquad
N_{p}=\left|\partial E_{p}/\partial d_{p}\right|
```

---

## 代码片段

论文未提供代码块/伪代码，但给出了完整的方法伪代码级描述与实现栈。核心循环可还原为：

```python
# NeDO 求解循环（概念还原，非论文原代码）
# 每步: X0 = VBD_adaptive_init(X, V, a_g)
s = 1e-4                      # 全局尺度，跨迭代与时间步递推
for k in range(K):            # K = 迭代预算
    g = grad_incremental_potential(X)          # 唯一读取的场景物理量
    g = g / rms(g)                             # 全网格统一 RMS 归一化
    f = cat([g, g_prev, dX_prev], dim=-1)      # 节点特征: 当前梯度/前一梯度/前一更新
    v = mlp_f_to_v(f)                          # 96-dim latent
    v = v + mlp_n_to_v(mean_over_one_ring(v))  # 1 跳聚合
    d = mlp_v_to_d(LayerNorm(v))               # 方向
    l = mlp_v_to_l(mean_over_all_nodes(v))     # 全局尺度修正
    s = s * exp(l)                             # 乘性递推
    dX = s * d
    X = X + T(dX)                              # DAT 平面截断 → 保持穿透自由
    g_prev, dX_prev = g, dX
X_next = X                     # 提交为下一时刻状态
```

训练侧（完全无监督，反传仅穿过一次迭代）：

```python
# 无监督训练（论文 §3.3 + Appendix A）
for step in range(5e5):
    B = sample_batch(pool, size=8)            # pool 中 12 个仿真实例
    grads = []
    for b in B:
        dX = NeDO(current_grad, prev_grad, prev_dX)   # 一次优化迭代
        X_new = X + dX                       # 训练时不做 DAT（需穿透自由起点）
        loss_b = incremental_potential(X_new) # ← 损失就是待最小化的增量势
        grads.append(backward(loss_b))        # 仅穿过当前迭代
    avg = normalize_per_instance(grads).mean()
    optimizer.step()
```

---

## 实验结论

- **数据集**: 自建训练集——**56 段人体运动序列 + 15 个单层服装资产**（服装用 Linear Blend Skinning 变形到人体姿态）；合成资产部分来自 [[LayersNet]] 与 [[C-IPC]]。**完全无仿真轨迹监督**。评测场景：10 段高难度角色动画序列（Dance、Basketball、Breakdancing、Cartwheel、Hanging、Jump、Straps、Kick、Rumba、Two Layers）。
- **基线**: [[ContourCraft]]、[[SENC]]、[[ClothTransformer]]（学习式 one-shot simulator，用其发布 checkpoint，1/60 s）；[[VBD]]（传统 primal 求解器）；[[GIPC]]（保持穿透自由但每帧需数秒）；收敛性对比还包含 Block-Jacobi、L-BFGS、Newton-CG。为公平起见把 ContourCraft 与 SENC 在 NeDO 的 1/300 s 步长上重训，并同时报告原版与重训版。
- **结果**:

  **A. 与现有方法对比（Table 1，Two layers / Breakdancing，1/300 s 步长）**

  | 方法 | Two layers | Breakdancing |
  |------|-----------|--------------|
  | ContourCraft (1/30 s) | 每帧数百至数千相交，服装滑落 (t=1.13 s) | t=26.33 s 失败 |
  | ContourCraft (1/300 s 重训) | 每帧数百至数千相交，t=8.90 s 滑落 | t=13.02 s OOM |
  | SENC (1/30 s) | 每帧数百至数千相交，t=8.83 s 滑落 | t=7.10 s NaN |
  | SENC (1/300 s 重训) | 每帧数百至数千相交，t=8.90 s 滑落，且慢 8–9× | t=11.60 s NaN |
  | ClothTransformer (1/60 s) | 失败 | 失败 |
  | VBD (5 iter.) | 避免 cloth–cloth 但穿透身体，t=8.8 s 滑落 | 失败 |
  | VBD (20 iter.) | 同上 | 失败 |
  | GIPC | 穿透自由但每帧数秒 | 极慢 |
  | **NeDO (5 iter.)** | **零相交**，最快，比 VBD 快数倍，比 GIPC 快 2 个数量级；实时以上 | 5 iter 不足（布料锁死、发散） |
  | **NeDO (20 iter.)** | 零相交 | **穿透自由完成，不锁死，仍比 GIPC 快 2 个数量级** |

  **B. 收敛性（Fig. 14）**：单次迭代收敛速度与 Newton-CG 相当。**每迭代仅 0.37 ms**，而 VBD 一次迭代 2.43 ms（**6.6×**）。同等 wall-clock 下 residual：比 VBD 低 **2 个数量级**、比 L-BFGS 低 3 个数量级、比 Newton-CG 低 **4 个数量级**。帧率差距较小（VBD 用同一套碰撞检测，两者成本相同）。所有方法均开启 DAT；除 NeDO 与 VBD（无需 line search）外，其他方法不开 line search 无法收敛。

  **C. 鲁棒性（§4.5）**
  - **网格分辨率**：悬挂梁，225 → 501K 顶点，每步 10 次迭代，t=2 s：最细网格上 VBD 的梁比参考长约 **160%**，NeDO 仅长约 **12%**。
  - **刚度比**：交替 10 kPa / 1 MPa 的悬臂梁，15 次迭代时 NeDO 距收敛解 **1.0 mm** 以内，VBD 仍差 **110 mm**。
  - **质量比**：密度比 100 的悬挂梁，NeDO（仅在服装上训练）5 次迭代后距收敛解 **0.5 mm** 以内，XPBD 差 **57 mm**。
  - **极端形变**：teapot（10 kPa）初始完全压扁、每个四面体退化，NeDO 每步 30 次迭代可恢复静止形状（Newton 在此直接失败）；armadillo 100 kPa 同例；armadillo 被拉伸至 3 倍静止高度，NeDO 与收敛参考的 RMS 距离 0.87 s 时 0.6 mm、4 s 时 2.4 mm。

  **D. 消融（Table 2 / Table 4，四条验证序列平均，指标为 objective、梯度范数、最终/初始梯度范数比）**
  - **迭代**：去掉迭代（一步预测）几乎不降梯度（比值 0.634 vs. 0.046）。
  - **输入**：去掉当前梯度 → **发散**；去掉前一梯度 → 比值 0.046 → 0.091；去掉前一位移 → 0.046 → 0.198。
  - **消息传递**：edge-based message passing 比值略降（0.036）但代价 3×；加 hinge edge 有害。上下文窗口 n=3 或 5 无一致帮助，**n=0（无消息传递）仅比 baseline 差 22%**——说明网络更多受益于梯度与历史信息而非消息传递。最终保留 n=1（比值 0.056 → 0.046，代价很小）。
  - **尺度**：移除跨迭代的全局尺度或每步重预测 → 梯度范数升高 3–4×；**per-node scale → 发散**。
  - **额外输入**：加接触力、当前位置、FiLM 材料参数、布料状态、梯度幅值仅边际有益或有害，故保留最简方案。
  - **其他**：attention 替代 mean（0.043 vs 0.046，梯度范数略高）；RMS displacement norm 归一化**发散**；per-node gradient norm 会让验证集梯度范数中位数翻倍；latent 宽度 16–64 梯度范数更差（0.795–1.263 vs 0.658），192 略好（0.520）但 128/256 更差（0.770/0.829），最终取 **96**。

  **E. 迭代预算权衡（Fig. 25，Two layers）**：4 iter. → 71.25 FPS；8 iter. → 51 FPS；16 iter. → 33 FPS；32 iter. → 20.63 FPS。

  **F. 摩擦扫参（Fig. 19）**：μc=μb=0.1 → 外套滑到腰部；0.5 → 从肩滑到上臂；1.0 → 留在肩上。**网络完全相同**，仅增量势的摩擦项变化。

  **G. 训练与运行成本**：单张 RTX 4090 训练 **98 分钟**（<2 h），5×10⁵ steps，batch 8 + 12 实例池；推理时碰撞检测占 53.5% 时间，网络仅 15.8%。

---

## 局限性

论文 §5 Conclusion 末尾明确列出：

1. **运行时瓶颈不在网络**：碰撞检测与 DAT 截断（合计约 65%）而非网络主导耗时。
2. **截断阻断身体运动时，身体会偏离动画**：当 DAT 截断阻断了规定的身体运动时，身体在该步会脱离其动画轨迹。
3. **训练时未把截断放进回路**：因为 DAT 需要从穿透自由状态出发，训练阶段不做 DAT。论文指出"把截断放进训练回路、让网络学会与滤波器协作"是自然的下一步工作。
4. 论文未在 Limitations 中列出但由方法本身带来的隐含限制：训练时若 cloth–cloth 已相交，**三次接触能虽有限可微但不产生正确的接触力**，这类状态只是在训练中被容忍；数值不稳定的实例会被重置而非学习修复。

（附录 D 补充的场景限制：Friction sweep 显示低摩擦下服装仍会从身体滑落，说明摩擦实现依赖接触能量而非显式摩擦约束。）

---

## 相关工作

- [[Implicit Euler / Incremental Potential]] — Baraff & Witkin, 1998, SIGGRAPH "Large steps in cloth simulation"：增量势框架的源头
- [[VBD (Vertex Block Descent)]] — Macklin et al., 2011, SIGGRAPH：块坐标下降求解器；本文既是基线也提供 adaptive initialization
- [[Newton / Newton-CG]] — 全局 primal 求解器，残差基准
- [[IPC / GIPC]] — Li et al., 2020 / 2023：屏障势方法，保持穿透自由但每帧代价高
- [[Projective Dynamics]] — Müller et al., 2016
- [[L-BFGS]] — 准牛顿全局 primal 求解器
- [[PBD / XPBD]] — Macklin et al., 2016/2019：位置/扩展位置动力学，local dual 求解器
- [[AVBD]] — 混合 primal/dual 下降
- [[DAT (Divide and Truncate)]] — Li et al., 2020, SIGGRAPH：每次迭代后平面截断以保持穿透自由
- [[CCD / Conservative advancement / Barrier]] — 传统穿透自由接触处理方案
- [[Metamizer]] — Sanchez-Gonzalez et al., 2020, ICLR：NeDO 的直接前身，基于梯度历史的学习型优化器；只做光滑能量、正则网格，**无接触、无穿透自由保证**
- [[FNOPT]] — Li et al., 2023：用 Fourier Neural Operator 迭代布料加速度，矩形网格、光滑能量
- [[Learning to Learn by Gradient Descent by Gradient Descent]] — Andrychowicz et al., 2016, NeurIPS
- [[ContourCraft]] — Li et al., 2023, SIGGRAPH：one-shot mesh cloth simulator，靠 intersection loss，无穿透自由保证
- [[SENC]] — 2024：one-shot mesh-based 布料模拟
- [[ClothTransformer]] — 2024：one-shot 模拟 + 事后 CCD 过滤，会漏相交
- [[LayersNet]] — 多层服装数据集
- [[C-IPC]] — Li et al., 2023，多层服装碰撞数据
- [[NVIDIA Warp]] — GPU 梯度/碰撞/DAT 加速
- [[PyTorch]] — 网络实现与 `torch.compile` / CUDA Graph 推理加速

---

## 实现建议

- **实现难度**: 中高
  - **难点 1 — 无监督训练闭环**：需要自己实现增量势（stable Neo-Hookean 三角形 + hinge bending + 三次接触 + 平滑 Coulomb）与一阶数值梯度，并把梯度送进网络反向传播；同时要处理"反传仅穿过一次迭代"的梯度尺度问题（论文用 per-instance 梯度归一化解决）。
  - **难点 2 — DAT 截断的正确实现**：平面截断需与碰撞检测、顶点-三角/边-边图元对配合，是最易出 bug 的部分；且必须保证每次迭代后状态穿透自由才能继续。
  - **难点 3 — 交互式身体耦合**：身体作为可变形表面参与同一网络的双表面更新与联合 DAT 截断。
  - **难点 4 — GPU 栈**：PyTorch 网络 + NVIDIA Warp 做梯度/碰撞/DAT，需要 Warp 与 PyTorch 之间的张量互操作与 kernel launch 开销优化（论文用 torch.compile + CUDA Graph 解决）。
  - **超参全部公开**（96 latent、113,574 参数、5e5 steps、lr 1e−4→1e−7、batch 8、pool 12、迭代预算 {10,20,30}、采样范围），复现门槛不高。

- **预期性能**:
  - **速度**：单迭代 0.37 ms（VBD 为 2.43 ms，6.6× 慢）。Two layers 场景有效帧率 71.25 FPS（4 iter.）/ 51（8）/ 33（16）/ 20.63（32），**超过实时**。45K 三角形的两层服装、单张商用 GPU（RTX 4090）即可实时以上。
  - **精度**：同等 wall-clock 下 residual 比 VBD 低 2 个数量级、比 L-BFGS 低 3 个、比 Newton-CG 低 4 个。
  - **穿透**：所有完成运行的序列**零相交**；传统 one-shot 方法每帧数百至数千相交。
  - **鲁棒性**：对网格分辨率/刚度比/质量比/极端形变的敏感度显著低于传统求解器。
  - **训练成本**：单卡 98 分钟；参数量仅约 110K。

- **适用场景**:
  - **影视/游戏角色服装仿真**：多层服装（含缝合约束）、舞蹈/翻滚/高抬腿等剧烈动作，需保证零穿插且实时以上。
  - **机器人布料操作**：Franka 机械臂折叠衣物等任务，新能量项（缝合）无需重训即可接入。
  - **虚拟试穿 / 布料细节增强**：一次性训练、跨服装复用（网络不绑定网格尺寸与拓扑）。
  - **体积弹性体**：四面体网格 + stable Neo-Hookean，用于软体玩具/果冻类资产（训练未见过但可直接迁移）。
  - **不适合**：需要严格物理认证（能量守恒/摩擦锥可证）的场景；以及对碰撞检测极度敏感、无法接受 65% 时间花在碰撞与截断的管线（可考虑用半精度或减少迭代预算）。
