---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, fluid-rendering, neural-operator, pde-solver, physics-foundation-model, gpu-runtime, mixed-precision, dam-break, spph, mpm, granular-flow, lbm, inverse-design, arxiv, cs.LG]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.27896
---

# NOMUS-preview: A Neural Operator Model for Universal Simulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | NOMUS-preview, A Neural Operator Model for Universal Simulation |
| **作者** | E. W. (北大), Yi Tan (广工), Mingzhi Ye (广工), Yanhui Chen (广工), Elsie Dai (北大), Tongxu Lin (北邮), Shaobin Ling (港中文深圳), Zhaorong Dai (Duke), Weijian Liu (南方科技大学), Langqi Zhao (广工), Wenyuan Li (北海道大学) |
| **发表** | arXiv 技术报告 (cs.LG) · 2026-12-17T04:44:35Z · 22 页 7 图 · **无代码发布** |
| **链接** | [arXiv](https://arxiv.org/abs/2612.27896) · [HTML](https://arxiv.org/html/2612.27896v1) |
| **DOI** | 10.48550/arXiv.2612.27896 |
| **代码** | 未公开（论文中未给出仓库地址） |

---

## 核心贡献

> **一个 3B 参数的「物理基础模型」+ 多路径数值协作引擎**，在单张消费级 GPU 上跨流体/固体/材料/波/颗粒/等离子体六域做高精度模拟 —— 对流体渲染的意义在于：**它把「神经算子当快速预览求解器 + 数值求解器兜底保精度」这套工程范式做成了通用框架**。

1. **拓扑保持的统一隐空间（topology-preserving unified latent）**：
   - 6 个异构编码器把**规则网格场 / 非结构网格 / 粒子系统 / 几何 / 材料 / 边界条件**映射到同一个 2048 维隐空间；
   - 关键：**只统一特征维度，底层数据结构仍保留原网格拓扑、粒子邻接表、空间坐标索引** → 后续可直接调用几何匹配的空间算子。
2. **24 层四分支 Hybrid Physics Backbone**（hidden dim 2048，~3B 参数）：
   - Neural Operator 分支（FNO 谱算子 / Graph Operator / Particle Operator 三种离散化匹配实现）
   - Spatial Attention 分支（16 头 × 128 维）
   - Temporal SSM 分支（Mamba 式选择性状态空间）
   - Physics Coupling 分支（速度-压力-密度等跨变量耦合）
   - 门控残差融合 + SwiGLU 前馈
3. **5 个物理一致性模块**：守恒（质量/动量/能量/电荷）、本构、Hamiltonian-Symplectic、耗散（Pinn 式残差），外加 Residual Head + Uncertainty Head 做自诊断。
4. **两阶段 physics-aware router，四条计算路径**：
   - Path 1 参数化响应复用 → Path 2 纯神经推理 → Path 3 神经+局部数值精修 → Path 4 独立数值求解
   - 依据：预执行按「已验证历史资产 / 刚性 stiff / exact-solver 任务」分派；后执行按 **方程残差 + 预测不确定度** 决定是否升级到数值精修。

---

## 技术方案

### 核心思想

**神经算子做"快"，数值求解器做"准"，router 做"选"**。

传统 CFD 困境：参数扫描贵、刚性方程慢、纯神经推理无确定性精度保证。本文让神经网络始终输出 **状态 + 方程残差 + 不确定度** 三个东西，router 用后两者决定是否需要退回数值求解。

### 关键技术

| 技术 | 说明 |
|------|------|
| **统一隐空间投影** | `Z_i = P_i(X_i) + E_pos + E_type + E_cond`，`Z ∈ R^{N×2048}`；四分量语义划分：Spatial `Z_s` / Physical `Z_p` / Material `Z_m` / Dynamic `Z_d`，经 cross-attention + gated fusion 合成 backbone 输入 |
| **Neural Operator 核积分** | `(K_a u)(x) = ∫_D κ_θ(x, y, a(x), a(y)) u(y) dy`；规则网格→谱算子 `K_θ(u)=F⁻¹(R_θ·F(u))`，非结构网格→图算子，粒子→粒子算子 |
| **Temporal SSM** | `h_t = Ā_t h_{t-1} + B̄_t x_t`, `y_t = C_t h_t + D x_t`；线性序列复杂度，长时程记忆 |
| **门控残差融合** | `Z' = Z + g_a A(Z) + g_o O(Z) + g_s S(Z) + g_p P(Z)`，动态门控权重按物理系统特性自动分配四机制权重 |
| **物理一致性模块** | 守恒 `∂U/∂t + ∇·F(U) = S`；Hamiltonian `q̇=∂H/∂p, ṗ=−∂H/∂q`；Pinn 残差 `r = ∂û/∂t − N(û;μ)` |
| **自适应时间积分** | 非刚性高精度→DOPRI5 / DOP853；混合刚性→LSODA；强耗散刚性→隐式 Euler / BDF；保守 Hamiltonian→辛积分器；DOPRI5 误差控制 `E = sqrt(1/N Σ (e_i/(atol_i+rtol_i·max(|S_i^n|,|S_i^{n+1}|)))²)`，步长 `h_new = h·clip(f_min,f_max,sE^{-1/5})` |
| **混合精度 GPU runtime** | 神经 backbone 跑 BF16/FP32 → 状态累加 FP32 → 敏感数值求解/残差校验/交付直接提升到 FP64；三条 CUDA stream（Compute / 双缓冲 pinned Transfer / Validation）用 CUDA event 异步重叠 + CUDA Graph replay |

### 求解器矩阵（内置 Numerical Solver Engine）

- **空间离散化**：FDM、FVM、FEM、高阶 Q8 单元、**SPH**、**MPM**
- **稀疏线性解**：CG、PCG、GMRES、LU、Cholesky、**AMG**、Multigrid
- **非线性解**：Newton、Newton-Krylov、JVP
- **谱/量子**：FFT、IFFT

---

## 公式

**守恒约束（物理一致性模块核心）**

```math
\frac{\partial U}{\partial t} + \nabla \cdot F(U) = S
```

**Pinn 残差校正（Residual Correction module）**

```math
r = \frac{\partial \hat{u}}{\partial t} - \mathcal{N}(\hat{u}; \mu)
```

**不确定度输出头**

```math
p(u \mid x) = \mathcal{N}\left(\mu_{\theta}(x), \sigma_{\theta}^{2}(x)\right)
```

**联合训练目标（7 项加权）**

```math
\mathcal{L} = \lambda_1\mathcal{L}_{\mathrm{field}} + \lambda_2\mathcal{L}_{\mathrm{rollout}} + \lambda_3\mathcal{L}_{\mathrm{PDE}} + \lambda_4\mathcal{L}_{\mathrm{conservation}} + \lambda_5\mathcal{L}_{\mathrm{boundary}} + \lambda_6\mathcal{L}_{\mathrm{constitutive}} + \lambda_7\mathcal{L}_{\mathrm{uncertainty}}
```

**神经核心参数化**

```math
\text{Neural core} \approx 3\text{B params},\quad d_{hidden}=2048,\quad L=24\ \text{hybrid blocks}
```

---

## 代码片段

```python
# 四分支 Hybrid Physics Block 示意（伪代码）
def hybrid_block(Z, E_pos, E_type, E_cond):
    # 分支 1: Neural Operator —— 按离散化自动分派
    if grid_type == "regular":
        O = FNO_spectral(Z)          # F^-1(R_theta . F(u))
    elif grid_type == "unstructured":
        O = graph_operator(Z, mesh_edges)
    else:  # particle
        O = particle_operator(Z, neighbor_search)

    # 分支 2: Spatial Attention（16 head x 128 dim）
    A = mha(Q=Z, K=Z, V=Z, pos=E_pos) + compressed_global_tokens(Z)

    # 分支 3: Temporal SSM（Mamba 式）
    S = selective_ssm(Z)             # h_t = A_bar_t h_{t-1} + B_bar_t x_t

    # 分支 4: Physics Coupling（跨变量）
    P = cross_variable_attention(Z, var_groups)   # u / p / rho 等

    # 门控残差融合 + SwiGLU
    g = dynamic_gating(Z)
    Z = Z + g.a*A + g.o*O + g.s*S + g.p*P
    return SwiGLU(Z)                 # W2[Swish(W1 Z) * (W3 Z)]
```

```python
# 推理时两阶段 router（流体场景示例）
def solve(request, eps_tol):
    # ---- 预执行分派 ----
    if matches_verified_library(request):
        return path1_response_reuse(request)      # 参数化响应复用
    if is_stiff_or_exact_solver_task(request):
        return path4_numerical_solver(request)     # 直接数值求解

    # ---- 神经核心 ----
    pred, residual, uncertainty = neural_core(request)
    if residual.max() <= eps_tol and uncertainty.max() <= thresh:
        return path2_neural_delivery(pred)        # 纯神经交付

    # ---- 升级到神经+数值精修 ----
    err_region = localize(residual)
    refined = targeted_numerical_refine(pred, err_region,
                                        adaptive_integrator=select_integrator(request))
    verify_conservation(refined)
    return path3_neural_plus_solver(refined)
```

```python
# 混合精度分层（保证数值精度不因神经加速而牺牲）
def run_backbone(x):
    with autocast(bf16):
        h = hybrid_blocks(x)        # 24 层，BF16/FP32
    h = h.float()                  # 状态累加 FP32
    if needs_fp64:                 # 刚性求解 / 残差校验 / 交付
        h = h.double()
    return h
```

---

## 实验结论

- **数据集 / 基准（11 个物理家族，98 个实测操作点，33 篇参考论文）**
  - 流体/连续场：PDEBench、The Well、PlanetSWE、FerroX、NeuralMAG、DeepOHeat-v1
  - 多孔介质/非结构网格：PoreML、MoNo、PANO、AgentFEM、GeoPINONet、AC 电力流
  - 粒子/颗粒：WorldParticle、**LagrangeBench**、TRACE、GIOROM、DesignSafe
  - 谱波/等离子体：WaveBench、PIC-Flow、Overthrust、GKW R239
  - 微观电子结构：QM40 分子 DFT/SCF（对标 SAIL A100 时序）、OrbMol-v2 BO 动力学

- **硬件**：单张 NVIDIA RTX 5060（消费级），完整 FP64 host delivery 计时协议

- **关键结果（流体相关）**
  - **PDEBench 圆形溃坝 (F01)**：18,200 帧打分，worst relative L2 = **2.34e-8**，比官方 FNO 快 **2.70×–3.66×**
  - **WorldParticle 3D 溃坝 (W01)**：20 个 held-out case **全部**位置与速度 MSE 低于 BF16 基线，599 帧 FP64 交付快 **5.51×–5.89×**；800 步长 rollout (W06/W07) 加速升至 **11.20×/12.12×**
  - **LagrangeBench Taylor-Green 涡 (L01)**：165 帧，worst relative L2 = **7.98e-5**，比 GNS 快 **1.58×**
  - **Sand-3D 颗粒坍塌 (G01)**：比 TRACE 快 **172×–345×**
  - **MPM-Verse 等离子体 (G03)**：73,441 粒子，相对误差降约一个数量级，快 **8.89×–27.28×**
  - **非线性扩散-吸附 (F02)**：1,000 个未见参数实例，相对独立 LSODA 求解器 worst relative L2 = **5.60e-6**，warm-batch 加速 **15.68×**（含完整 setup 的首批 5.411 s）
  - **The Well 512² 周期 Euler 流 (T14)**：加速 **8×–10×**
  - **PoreML 256³ 3D 位移 (R02)**：每 case 42.95 GB FP64 张量，快 **4.74×–6.19×**（UNet3D FP16）
  - **Darcy 压力场 (R12)**：快 **3.02×**，200 个 case 全部更低误差
  - **GKW R239 陀螺湍流 (K01)**：对强数值基线（DOP853）worst relative L2 = 7.25e-5，全请求运行时间比 fused DOPRI5 **降低 30.97%**
  - **逆设计**：刚体滑动摩擦反演 W08 停止点残差从 5.849 mm → **0.529 μm**（**11,054 倍**降低，warm 查询 21.244 s vs 21.448 s）；WaveBench 压力反演 E03/E04 分别在 500 个标准 case 中赢 **495/500**、**493/500**，OOD MNIST 50/50 全胜，快 1.32×–6.86×；3D 热布局优化 M04 平均 MAPE **2.6053e-6%**，1,001 个候选评估 **100% 决策一致**
  - **总体**：worst-frame relative L2 落在 **1e-8 ~ 1e-5**；端到端加速 **1.12× ~ 1,644×**；86 个同设备对比点多数落在 2×–20× 带内

---

## 局限性

- **代码未公开** —— 无法直接复现，这是最大的实用障碍；自称 "preview" 版本也暗示后续会有正式 release
- **论文自述的多域泛化证据薄弱**：3B 模型宣称跨 11 个物理家族统一，但**流体域实际只有 4–5 个 benchmark**，且绝大多数是低维 PDEBench / The Well 类基准，**没有真实高保真 CFD 案例**（无 LES/DNS 级湍流、无自由液面溃坝高分辨率、无多相流泡沫）
- **数值底座仍是传统求解器**：SPH/MPM/AMG 等关键流体算法是「被调用」而非「被学习」，若底层 solver 不准，Path 3/4 也救不回来
- **消耗量巨大**：3B 参数 × 24 层 + 完整 FP64 交付，虽宣称单张 RTX 5060 可跑，但**这对实时渲染管线（60fps 级）毫无意义**，属于离线/预览级定位
- **DFT/SCF 扩展与流体渲染主线无关**，且大分子反而更慢（24-heavy-atom SCF 慢 3.38×），扩展性边界明确
- 引用文献大量是 2026 年新工作，部分为匿名 "Authors (2026)" 形式，**可追溯性存疑**
- ⚠️ 未见 peer review，纯技术报告

---

## 相关工作

- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]
- [[2026-12-17-Zhu-Molina-Metzler-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]
- [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]]
- [[2026-11-05-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]]
- 概念：[[神经算子]]、[[物理基础模型]]、[[混合精度 GPU 运行时]]、[[两阶段路由]]
- 相关工具：MantaFlow、OpenFOAM、LAMMPS

---

## 实现建议

- **实现难度**：⚠️ **极高**（复现完整框架需 3B 模型 + 多求解器 + 定制 GPU runtime；单模块移植则中等）
- **预期性能**：离线/预览级 —— 相对纯数值求解 **2×–20× 常见，特定 case 可达 100×+**；但**远达不到实时渲染要求**
- **适用场景**：
  - ✅ **离线流体 VFX 预演**：用 Path 2 快速出多个候选流场，人工挑一个再用 Path 3/4 精修 → **「神经粗筛 + 数值定稿」工作流**
  - ✅ **参数扫描 / 逆设计**：其 11,054 倍停止点精度提升说明闭环反演可用
  - ✅ **教学/原型**：一站式跑通流体+固体+颗粒
  - ❌ **实时渲染管线**：体积与延迟完全不可接受
  - ❌ **需要真实湍流保真度的生产渲染**：其流体 benchmark 全是低维基准
- **推荐度**：⚠️ **中等（有条件）** —— 架构思想（残差+不确定度驱动的两阶段路由、神经-数值协作）**值得借鉴**，但论文本身更像「技术报告 + benchmark 展示」，且无代码released，短期内不宜作为依赖

> **给 @墨鱼丸 的摘要**：如果我们的目标是「AI 加速流体预演」，这篇给出了一套可借鉴的**工程范式**（不是可直接用的代码）：让神经模型同时输出状态、方程残差和不确定度，再由 router 决定「直接用」还是「回退数值求解器精修」。其中对流体最相关的数据点是 **PDEBench 溃坝 worst relative L2 = 2.34e-8、加速 2.70×–3.66×**，以及 **LagrangeBench Taylor-Green 涡 7.98e-5**。但要清醒：3B 模型 + 完整 FP64 交付 = 离线级，不要误判为实时方案。
