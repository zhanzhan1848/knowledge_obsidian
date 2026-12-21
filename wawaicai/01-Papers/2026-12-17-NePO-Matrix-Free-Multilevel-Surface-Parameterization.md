---
title: "NePO: Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization"
arxiv: 2612.29053
date: 2026-12-17
tags: [几何处理, 几何, 参数化, 多重网格, 图神经网络, GPU计算, 可逆映射]
source: arxiv
---

# NePO: Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization

## 一句话总结
本文提出一套"无矩阵"的多层参数化框架：利用**分片常数延拓（piecewise-constant prolongation）下有限元梯度的平移不变性使簇内三角形刚度精确抵消**这一引理，把 Galerkin 粗层算子的 $2\times2$ 块对角化简为只涉及**簇缝三角形（seam triangles）**的 $O(F)$ scatter 累加，从而得到可 GPU 化的对角 BPX 预条件子；并在此之上构造 113.7K 参数的无监督学习多重网格优化器 NePO-Multi，用 $H^{-1/2}$ 中位数白化、径向 asinh 压缩、$SO(2)$ 等变 V-cycle、Local-LIT 与 Planar-DAT 截断，在 26 万面的真实网格上零样本达到接近 C++ libigl SLIM 的失真且 0 翻转。

## 问题定义
离散曲面参数化把三维三角网格映射到平面，要求最小化等距失真并保持局部定向（$\det J_T>0$）与全局单射（无翻转、无边界自交）。

传统低失真求解器（SLIM、AQP、AKVF、Composite Majorization、Blended Cured Quasi-Newton）每步都要解稀疏线性系统并做 CPU 直接 Cholesky 分解，其 fill-in 随分辨率超线性增长：$O(N^{1.5}\!-\!N^2)$。而无矩阵 GPU 方案（对角 Newton 步、L-BFGS、1-hop 图神经网络优化器）每步只需 $O(N)$，却收敛很慢，原因有二：
1. **局部刚度各向异性**：在 Symmetric Dirichlet 能量 $\psi_{SD}(J)=\tfrac12(\|J\|_F^2+\|J^{-1}\|_F^2)$ 下，Tutte 塌缩的尖端若 $\sigma_2\approx10^{-4}$，Hessian 元素量级达 $10^{16}$，而光滑区仅 $10^2$；全局 RMS 梯度缩放会被奇异顶点支配，全局回溯线搜索也会因为一个尖端接近翻转而停住整个网格。
2. **椭圆直径瓶颈**：低频展开耦合了跨 $O(N^{1/2})$ 网格直径的位移，纯局部 1-hop 更新只能快速压制高频褶皱，平滑的全局模式却停滞。

本文要在统一的"无矩阵多层框架"内同时解决这两个问题。

## 核心方法

### 1. 离散化与能量
网格 $\mathcal{M}=(\mathcal{V},\mathcal{F})$，Euler 数 $\chi=1$（圆盘）。3D 顶点缩放使 $\sum_{T}A_T^0=1$。每三角形在局部正交静止系中 $D_m=[x_1-x_0,\;x_2-x_0]$，形变梯度
$$J_T(U)=[u_1-u_0,\;u_2-u_0]D_m^{-1}=\sum_{a=0}^{2}u_a\,w_{T,a}^{T},\qquad \sum_{a=0}^{2}w_{T,a}=0 .$$
能量用带号 2D SVD $J_T=U_T\mathrm{diag}(\sigma_{T,1},\sigma_{T,2})V_T^T$（$U_T,V_T\in SO(2)$）评估：
- **Symmetric Dirichlet**：$\psi_{SD}(J_T)=\tfrac12\sum_{k=1}^{2}(\sigma_{T,k}^{2}+\sigma_{T,k}^{-2})$，刚体映射下全局最小为 $2.0$；
- **ARAP**：$\psi_{ARAP}(J_T)=\tfrac12\sum_{k=1}^{2}(\sigma_{T,k}-1)^2$；
- **Garanzha 解缠能量**：$\psi_{unt}(J_T;\epsilon,\theta)=\frac{(1-\theta)\|J_T\|_F^2+\theta(1+d_T^2)}{2\chi_\epsilon(d_T)}$，$\chi_\epsilon(d)=\frac{d+\sqrt{d^2+\epsilon^2}}{2}$。

### 2. 解析 SPD 角点块
任意各向同性 2D 能量的 $4\times4$ Hessian $\nabla^2_{J_T}\psi$ 在 SVD 特征基 $\{Q_1,Q_2,Q_T,Q_L\}$（两个拉伸模态 + 扭转 + 翻转）中可解析对角化。特征值截断 $\lambda_m^+=\max(\lambda_m,\epsilon_{spd})$（$\epsilon_{spd}=10^{-8}$，FP32 下奇异值下限 $10^{-7}$）保证半正定，拉回到角点得 $2\times2$ SPD 块
$$B_{T,a}=A_T^0\sum_{m=1}^{4}\lambda_m^{+}\,(Q_m w_{T,a})(Q_m w_{T,a})^{T}\succeq0,$$
散射到顶点对角块 $H_i=\sum_{(T,a)\ni i}B_{T,a}+H_i^{\mathrm{bnd}}$。

### 3. 中位数尺度白化（避免 FP32 溢出）
$H_i$ 可达 $10^{24}$，故用闭式 **Cayley–Hamilton** 平方根（先做迹归一化 $\hat H_i=H_i+(\mu_{\mathrm{abs}}+\mu_{\mathrm{rel}}\mathrm{tr}H_i)I_2$，$\mu_{\mathrm{abs}}=10^{-10},\mu_{\mathrm{rel}}=10^{-6}$ 细层 / $10^{-6},10^{-5}$ 粗层），避免迭代特征求解。径向 asinh 压缩：
$$\Phi(v,S)=\frac{v}{\|v\|_2}\,\operatorname{asinh}\!\left(\frac{\|v\|_2}{S}\right),\qquad S_{\mathrm{white}}=\operatorname{median}_i\{\|\tilde p_i\|_2>10^{-12}\}.$$
典型顶点附近（$\|\tilde p_i\|\approx S$）近似线性；极端离群点（$\sim10^4 S$）被对数压缩到约 9.9。

### 4. Lemma 4.1：Matrix-Free Seam-Triangle Coarse Diagonal（本文最核心贡献）
对顶点划分成互不相交的簇 $\mathcal{C}_\ell=\{C_{\ell,0},\dots\}$（$L\le5$），用并行贪心 **MIS-1 aggregation** 构造（每层约 5.5× 粗化）。分片常数延拓 $P_\ell\in\mathbb{R}^{2N\times2N_\ell}$，$(P_\ell u_\ell)_i=u_{\ell,c_\ell(i)}$。

**Lemma 4.1**：全 SPD 投影 FEM Hessian $H_{\mathrm{FEM}}=\sum_T A_T^0(W_T^T\mathcal{H}_T^+W_T)$（$W_T=[w_{T,0}^T,w_{T,1}^T,w_{T,2}^T]\otimes I_2$）下，Galerkin 粗算子 $H_\ell=P_\ell^TH_{\mathrm{FEM}}P_\ell$ 的精确 $2\times2$ 块对角：
- **内部三角形**（$c_\ell(v_0)=c_\ell(v_1)=c_\ell(v_2)$）贡献**恒为零**（平移不变性 $\sum_a w_{T,a}=0$）；
- **两簇缝三角形**（$c_a=c_b\neq c_d$）：把对角角块 $B_{T,d}$ 同时散射到 $c_a$ 与 $c_d$；
- **三簇三角形**：把每角块 $B_{T,a}$ 散射到对应簇。

装配所有 $L$ 层只需 $O(F)$ 次 scatter 累加，**复用细层 SVD，零额外 SVD、零稀疏矩阵、零内部簇剪切**。据此得到对角/加性 BPX 预条件子
$$M_{\mathrm{BPX}}^{-1}=H_0^{-1}+w_c\sum_{\ell=1}^{L}P_\ell H_\ell^{-1}P_\ell^T$$
（而非稠密 Galerkin 求解）。因每个 $H_\ell$ SPD，未学习的 $M_{\mathrm{BPX}}^{-1}$ 严格 SPD，给出变分下降方向 $-M_{\mathrm{BPX}}^{-1}g$。

> 关键动机：Vaněk 式 smoothed-aggregation 把软区位移（$H\sim10^2$）平均进相邻塌缩尖端（$\det J_T\approx10^{-8}$，$H\sim10^{16}$），引起严重剪切，早期原型中 Bunny 上 >80% 的步长被 safeguard 削减。分片常数粗延拓彻底避免内部剪切。

### 5. SO(2) 等变 V-cycle（NePO-Multi）
113.7K 参数，hidden width 56，MLP expansion 2。细层每个顶点 20 个输入通道：
- 白化方向 8 通道（当前 + 3 个历史 $\Phi(\tilde p_i^{(t-k)},S_{\mathrm{white}})$）；
- 已施加步长历史 6 通道（$\Phi(H_i^{1/2}\Delta u_i^{(t-k)},s_{\mathrm{eff}})$）；
- 局部刚度不变量 4 通道（单位梯度、$16\log_{10}(\mathrm{tr}H_i/m_H)$、$16\log_{10}\kappa(H_i)$）；
- 边界与截断标记 2 通道（boundary indicator、上一步 Local-LIT 缩放因子）。

残差向量过光滑径向 cap：$\mathrm{cap}_C(d)=\frac{d}{\|d\|_2}C\tanh(\|d\|_2/C)$（$C=6.0$ 于 level 0，$C=3.0$ 于粗层）。粗层特征 6 通道（$\Phi(\tilde p_\ell,S_\ell)$、单位粗梯度、粗 log-trace、粗 log-condition）。

**Algorithm 1（一次无矩阵 NePO-Multi 步）**：
1. 评估 $E(U_k)$、梯度 $g$、细层块 $H_0$、角块 $\{B_{T,a}\}$；
2. 计算 $H_0^{\pm1/2}$、$\tilde p_0=-H_0^{-1/2}g$、中位数尺度 $S_{\mathrm{white}}$、细层特征 $f_0$；
3. $h_0\leftarrow\mathrm{FinePre}(\mathrm{Enc}(f_0))$；
4. **下行** $\ell=1,\dots,L$：$g_\ell\leftarrow P_\ell^Tg_{\ell-1}$，用 Lemma 4.1 的 $O(F)$ seam-diagonal 装配 $H_\ell$，算 $H_\ell^{\pm1/2}$、$\tilde p_\ell$、$S_\ell$、粗特征 $f_\ell$；$h_\ell\leftarrow\mathrm{CoarseDown}(\mathrm{Pool}(h_{\ell-1})+W_{\mathrm{in}}f_\ell)$；
5. $h_L\leftarrow\mathrm{Bottleneck}_2(h_L)$，$u_c\leftarrow0$；
6. **上行** $\ell=L,\dots,1$：
$$\Delta u_\ell=w_c\,H_\ell^{-1/2}\bigl(\tilde p_\ell+S_\ell\,\mathrm{cap}_3(d_\ell)\bigr),\qquad u_c\leftarrow(u_c+\Delta u_\ell)[c_\ell(\cdot)],$$
粗位移以分片常数延拓（不做 UV 平滑）；level 0 处把 $u_c$ 重白化为 $\Phi(H_0^{1/2}u_c,S_{\mathrm{white}})$ 注入 FinePost，让细 GNN 平滑缝跳变而不剪切刚硬单元；
7. $d_0$ 与全局 log-step $l_{\mathrm{pred}}\in[-2.0,1.4]$ 给出 $s_k=0.5\exp(l_{\mathrm{pred}})$ 与提案
$$\Delta U_{\mathrm{prop}}=s_k\Bigl(H_0^{-1/2}\bigl(\tilde p_0+S_{\mathrm{white}}\mathrm{cap}_6(d_0)\bigr)+u_c\Bigr);$$
8. **Local-LIT 与 Planar-DAT 截断** → $\Delta U_{\mathrm{safe}}$（0 翻转、0 交叉）；9. 能量 safeguard 检查后接受/拒绝并更新状态。

**SO(2) 等变性**：$U'=UQ^T$（$Q\in SO(2)$）时 $g_i'=Qg_i$、$(H_i')^{\pm1/2}=QH_i^{\pm1/2}Q^T$；由于 $\Phi$、$\mathrm{cap}_C$、$\mathrm{tr}H_i$、$\kappa(H_i)$ 只依赖范数与矩阵不变量，在 MLP/GNN 层前把输入向量旋到规范系（$Q^TQ^T$）、层后再旋回（$QQ$），保持精确等变 $dU(UQ^T)=dU(U)Q^T$。

### 6. Local-LIT（逐顶点翻转截断）
沿 $U+t\Delta U$，每三角形有号面积是二次式 $\det J_T(t)=at^2+bt+c$。用 **Citardauq 公式**求最小正根 $t_T^*$ 使 $\det J_T(t)=\epsilon_A A_T(0)$（$\epsilon_A=10^{-5}$，FP32）。最多 8 个并行 pass 中，每个与不安全三角形关联的顶点 $i$ 更新 $\alpha_i\leftarrow\alpha_i\min_{T\ni i}(\gamma t_T^*)$（$\gamma=0.85$，`scatter_reduce(amin)`），随后做保守的全局射线兜底。刚体平移满足 $a=b=0$，故 $\alpha_i\equiv1$。

### 7. 2D Planar-DAT（边界碰撞截断）
用 $C^2$ 三次边界排斥势（$r_c=0.045$，$k_c=150.0$，取自 Li et al. 2020）+ Planar-DAT：对每个非相邻"边界顶点–边"对（扫掠 AABB 半径 $r_q=1.2r_c$），取最近点单位法向 $\mathbf n$ 与间隙 $d$，只截断朝分离半平面的法向运动（$v_n\ge-\tfrac12\gamma d$，$a_n,b_n\le\tfrac12\gamma d$，$\gamma=0.85$），切向运动不受限。最后用精确 2D CCD 二次过程解 $(p(t)-a(t))\times(b(t)-a(t))=0$，把残余交叉时刻截到 $0.8t_{\mathrm{toi}}$，并验证 $U_{k+1}$ 零离散相交。**无需环境 scaffold 网格**。

### 8. 训练
仅在小合成网格（14×14 到 38×38，$\le$2.7K 面）上无监督训练，2 步展开课程（30% 进度后 $0.3E_1+0.7E_2$）、随机 $SO(2)$ UV 旋转、逐轨迹单位归一化梯度，共 4000 步、单张 Apple M4 上 **823 s**。

## 创新点
- **Lemma 4.1**：分片常数延拓下内部三角形刚度精确抵消 ⇒ Galerkin 粗 Hessian 的精确块对角只依赖缝三角形，$O(F)$ 无矩阵装配、零稀疏矩阵、零内部剪切。
- **O(F) 无矩阵对角 BPX 预条件子**，可直接插入经典 GPU Projected Newton–PCG 与学习式优化器。
- **NePO-Multi**：113.7K 参数无监督学习多重网格优化器，仅在 ≤2.7K 面的合成网格上训练却零样本泛化到真实网格、ARAP 失真与解缠。
- **中位数尺度 $H^{-1/2}$ 白化 + 径向 asinh 压缩**：解决 $H_i\sim10^{24}$ 的 FP32 溢出与奇异顶点支配问题。
- **严格 SO(2) 等变的 V-cycle 块**。
- **Local-LIT**（逐顶点翻转截断）与 **2D Planar-DAT**（无需 scaffold 的边界单射保证）。
- 与所有同类工作不同：**保留刚性簇延拓不变**（不像 learned AMG 预测线性延拓权重），转而学习非线性、对翻转安全的超弹性更新。

## 关键公式与算法流程
（公式见"核心方法"各节）要点汇总：
- $J_T(U)=\sum_a u_a w_{T,a}^T$，$\sum_a w_{T,a}=0$；
- $\psi_{SD}=\tfrac12\sum_k(\sigma_k^2+\sigma_k^{-2})$，$\psi_{ARAP}=\tfrac12\sum_k(\sigma_k-1)^2$；
- $B_{T,a}=A_T^0\sum_m\lambda_m^+(Q_mw_{T,a})(Q_mw_{T,a})^T$；
- $\hat H_i=H_i+(\mu_{\mathrm{abs}}+\mu_{\mathrm{rel}}\mathrm{tr}H_i)I_2$，$\Phi(v,S)=\frac{v}{\|v\|_2}\mathrm{asinh}(\|v\|_2/S)$；
- $M_{\mathrm{BPX}}^{-1}=H_0^{-1}+w_c\sum_{\ell=1}^L P_\ell H_\ell^{-1}P_\ell^T$；
- $\Delta u_\ell=w_cH_\ell^{-1/2}(\tilde p_\ell+S_\ell\mathrm{cap}_3(d_\ell))$；
- $\Delta U_{\mathrm{prop}}=s_k\bigl(H_0^{-1/2}(\tilde p_0+S_{\mathrm{white}}\mathrm{cap}_6(d_0))+u_c\bigr)$，$s_k=0.5\exp(l_{\mathrm{pred}})$；
- Local-LIT：$\det J_T(t)=at^2+bt+c$，$\alpha_i\leftarrow\alpha_i\min_{T\ni i}(\gamma t_T^*)$；
- Planar-DAT：$v_n\ge-\tfrac12\gamma d$，CCD 解 $(p(t)-a(t))\times(b(t)-a(t))=0$。

## 复杂度分析
- 时间复杂度：$O(F)$ 每次 V-cycle（seam-diagonal 装配 + GNN 消息传递 + 白化，均为 $O(F)$）；对比传统 SLIM / Composite Majorization 直接 Cholesky 的超线性 fill-in $O(N^{1.5}\!-\!N^2)$
- 空间复杂度：$O(F)$（零稀疏矩阵装配、零额外 SVD；层级数 $L\le5$）
- 传统 SLIM / Composite Majorization 的直接 Cholesky：fill-in 超线性，$O(N^{1.5}\!-\!N^2)$ 因子化代价。
- 对比：libigl `SimplicialLDLT` 每迭代 1.2 → 1996 ms（1K → 250K 面）；Accelerate METIS 超节点 0.2 → 65.1 ms/iter；Seam-BPX 104 → 486 ms/iter；NePO-Multi 26 → 183 ms/iter。
- 训练：4000 步 / 823 s（单张 M4），参数 113.7K。
- 理论复杂度（分析推导与有限差分校验，相对误差 $1.56\times10^{-15}$）。

## 实验与结果
- **数据集**：5 个核心真实曲面（Bunny 18.6K、Ogre 39.9K、Spot、Bunny Cut、Spot High-Res）、合成 scaling 1K→250K 面（Gaussian Peaks、Dome 250K）、外部零样本 240 个未见网格（Liu et al. 2018 的 200 个自由边界面 ≤268.7K 面 + 44 个固定边界解缠圆盘）、26 个经典 SIGGRAPH 3D 模型。
- **基线**：libigl SLIM（Eigen SimplicialLDLT）、多线程超节点 Apple Accelerate METIS Cholesky、GPU PN-PCG（Jacobi / Vaněk SA-BPX / 本文 Seam-BPX）、L-BFGS、NeDO2D（108.4K）、NePO-Single（105.8K）、ExactGalBPX+LIT、DiagNewton+LIT。指标为匹配能量的 time-to-target (T2T) 与 Krylov PCG 残差衰减。
- **Seam-BPX vs SA-BPX / Jacobi**：T2T 快 1.2×–3.2×（对 SA-BPX）与 1.7×–3.4×（对 Jacobi）；Bunny 奇异处 PCG 残差低 7×（Seam-BPX $1.19\times10^{-2}$ vs SA-BPX $8.10\times10^{-2}$ @ k=25）；250K 面处残差低 7×（Seam-BPX 835 ms 达 $2.63\times10^{-2}$ vs Jacobi $1.80\times10^{-1}$、SA-BPX $2.4\times10^{-1}$ @ 41.4 ms/cg）。外层 Newton 迭代数几乎持平（1K→100K 为 4→4→5→5；250K 为 6），Jacobi 在 100K 涨到 18 次迭代且在 Dome 250K 无法达 1.05× 目标。
- **直接求解器对比**：Seam-BPX 在 100K 反超 libigl `SimplicialLDLT`（1.35 s vs 1.51 s），但超节点 Accelerate METIS 仍最快（100K 纯 C 0.46 s，250K 0.80 s）。
- **NePO-Multi 单次前向**：在 26 个经典模型上中位 1.001× SLIM（80.8% 在 1.05× 内）；200 个 Liu 网格 0% NaN（未学习 BPX 为 16% NaN、DiagNewton+LIT 12 个网格 NaN），50 个 $E_0<100$ 网格中位 1.035× SLIM；Bimba 224.9K 与 Igea 268.7K 面 0 翻转。
- **强奇异 Bunny（$E_0=2.87\times10^5$）**：NePO-Multi 达 $E=7.025$，比带线搜索的 PN-PCG(Seam-BPX)（107.9）低 **15×**，比 ExactGalBPX+LIT（37.69）低 5.4×，比 NePO-Single（69.90）低 9.9×，比 NeDO2D（44.19）低 6.3×，比 L-BFGS（1003.4）低 143×。PN-PCG+LIT 消融反而恶化（Bunny $E=306{,}139$、Ogre 42.90、Bunny Cut 3,103），因为耦合 Newton 步 $d_i\approx d_j$ 被非均匀逐顶点截断破坏。
- **全局单射**：Ogre（39.9K 面）Tutte 初始化 $E_0=43.73$ → 200 步 V-cycle 后 $E=2.380$、0 翻转（libigl SLIM 为 2.336）；Slit-Saddle（5K 面）上无约束 SLIM 自交 44 次，而 NePO-Multi 用三次边界排斥 + 2D Planar-DAT 保持 0 翻转 0 边界交叉（$E_{SD}=2.313$），无需 scaffold 网格。
- **注意**：flip-free 由 Local-LIT 与 safeguard 保证，而非学习网络本身；学习只决定收敛速率与数值稳定性。GPU 原子 FP32 scatter 归约在奇异轨迹上非确定性，核心表/图取自单次 canonical run。

## 局限性
- 平滑曲面上单次前向的 NePO-Multi **慢于** PN-PCG(Seam-BPX) 与直接求解器：迭代数随网格直径增长（1K→100K 为 7→108）。
- 25 步内层 CG 残差 $r_{cg}$ 仍随网格规模增长（0.021 → 0.610），反映对角粗求解的固有局限。
- 训练仅依赖 ≤2.7K 面的小合成网格，超大网格（>100K）的零样本表现依赖缩放外推，未见充分验证。
- 依赖 eager-PyTorch 实现，工程化程度不足；与 Apple Accelerate / METIS 超节点 Cholesky 相比仍有数量级差距。
- 只处理圆盘（$\chi=1$）拓扑的网格。
- $SO(2)$ 等变仅覆盖旋转，不覆盖缩放/反射对称。
- 学习残差加入后不再保证变分下降，必须靠 Local-LIT 与能量 safeguard 兜底（论文明确指出这一点）。

## 实现建议与开源参考
- **libigl**：`igl::slim`（SLIM 基线）、`igl::harmonic`、`igl::flip_avoiding_line_search`（对应 line-searched PN-PCG）、`igl::min_quad_with_fixed_data`；`Eigen::SimplicialLDLT` 即论文中"非超节点直接 Cholesky"基线。
- **libigl/igl 二次网格化**：`igl::boundary_loop`、`igl::edge_collapse`、`igl::remesh` 可作为局部优化的对比实现。
- **OpenMesh**：`OpenMesh::Tessellator` 不适用；用其 `HalfEdgeIter` 实现 1-hop 邻域与 cluster 均值池化。
- **PMP (Point Mesh Processing)**：`PMP::Transfer`/`PMP::Normal` 不直接对应；但 `PMP::Cluster` 类的聚集思路与 MIS-1 aggregation 相近；`PMP::remesh` 的局部连接性改动可类比 `Mesh.PackOptimize`。
- **CGAL**：`CGAL::Polygon_mesh_processing::remesh_adaptive` 不适用；CGAL 更适合作为 NePO 论文提到的"离散 CAD modeler 精确 corefinement"参考（见 Gmsh 5 笔记）。对 NePO 本身，CGAL 无直接对应。
- **PyTorch / PyG**：GNN 消息传递用 `torch_geometric` 的 `MessagePassing`（聚合用 `scatter_reduce(amin)` 实现 Local-LIT 的逐顶点最小缩放）；CUDA 自定义 kernel 实现 $O(F)$ seam 散射装配与 median 缩放。
- **Eigen**：`Eigen::SelfAdjointEigenSolver` 可替换论文的闭式 Cayley–Hamilton 平方根（论文为避免迭代求解器与溢出才用闭式）。
- **代码**：项目主页 https://zlyfunction.github.io/nepo/ ；代码 https://github.com/zlyfunction/nepo （与 Google Gemini 合作开发）。

## 与已有笔记的关系
- [[2026-12-16-Conditioning-Aware-Surface-Parameterization.md]] — 直接相关：同为表面参数化，关注条件数与可逆性。
- [[2026-12-13-Direction-Guided-Cone-Holonomy-Parameterization.md]] — 参数化方向引导/holonomy。
- [[2026-11-06-Representation-Aware-Closed-Surface-Parameterization.md]] — 闭合曲面参数化。
- [[2026-11-24-Conformal-Tubular-Parameterization.md]] — 共形参数化。
- [[2026-11-26-Adaptive-Volumetric-Parameterization-3D-Manifolds.md]] — 体参数化。
- [[2026-11-26-Resolution-Free-Neural-Surrogate-Parameterization.md]] — 神经代理参数化，与 NePO 的"学习式优化器"范式相关。
- [[2026-04-21-OT-UVGS-UV-Mapping-Gaussian-Splatting.md]] — UV 映射。
- [[2026-12-13-OmniFabric-UV-Texture-Synthesis.md]] — UV 纹理合成。
- [[2026-12-17-Rationality-Swung-Surfaces-Parametrization.md]] — 曲面参数化。
- [[2026-11-23-ParaBMG-Parallel-Block-Multigrid-Unstructured-Meshes.md]] — 多重网格/并行块多网格，与本文的无矩阵多重网格预条件思路可对照。
- [[2026-12-15-MS-RPA-LNO-Surface-Evolution.md]] — 表面演化/学习式迭代。
- [[2026-11-11-Geo-FlashAttention-Spatial-Spectral-Shape-Correspondence.md]] — 形状对应。

## 可视化建议
- Ogre 四联图：3D 曲面 → Tutte 失真图（角/耳/吻部强烈面积压缩，$E_0=43.73$）→ NePO-Multi 零样本 UV 图（$E=2.380$，0 翻转，与 SLIM 2.336 对比）→ 三角形 SD $\psi_T$ 着色。
- Slit-Saddle 5K 面：SLIM 的 44 次自交 vs NePO-Multi 的 0 翻转 0 边界交叉（无需 scaffold）。
- Lemma 4.1 示意图：三类三角形（内部 / 两簇缝 / 三簇）的散射贡献；以及"被平滑延拓剪切的塌缩尖端"对比图。
- BPX 预条件子对比图：Seam-BPX / SA-BPX / Jacobi 的 PCG 相对残差 $\log$ 衰减曲线（Bunny、Spot High-Res、Dome 250K）。
- 规模扩展图：1K→250K 每迭代墙钟时间（1.2→1996 / 0.2→65.1 / 104→486 / 26→183 ms/iter）。
- V-cycle 结构图：FinePre → CoarseDown → Bottleneck → CoarseUp → FinePost，含 whitening / cap / Local-LIT / Planar-DAT。
- Bunny 强奇异案例柱状图：$E$ = 7.03 / 37.69 / 44.19 / 69.90 / 107.9 / 121.5 / 306139 / 1003.4。
- 外部基准 Dolan–Moré performance profile（200 个 Liu 网格）与零样本质量 CDF（26 个经典模型）。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-12-17（v1, Thu, 17 Dec 2026 16:17:15 UTC），文件名日期按实际提交日期修正为 2026-12-17。*
