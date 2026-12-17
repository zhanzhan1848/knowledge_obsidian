---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, FSI, GPU, CUDA, finite-volume, solid-mechanics, OpenFOAM, verification, bitwise-reproducibility]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26766
---

# gncSolids4Foam: A Zero-Dependency, Bitwise-Verified GPU-Native Finite Volume Solid Mechanics and Incompressible FSI Suite

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | gncSolids4Foam: A Zero-Dependency, Bitwise-Verified GPU-Native Finite Volume Solid Mechanics and Incompressible FSI Suite |
| **作者** | Shang-Chih Lin, Ray-Bing Chen, Chih-Yung Wu |
| **发表** | arXiv:2612.26766 [cs.CE; cs.DC; cs.MS], 2026-12-16；23 页，12 图，7 表 |
| **链接** | [原文](https://arxiv.org/abs/2612.26766) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26766 |
| **格式** | Elsevier elsarticle 预印本格式 |

---

## 核心贡献

> **手写 CUDA 的零依赖 GPU 原生有限体积固体力学 + 分区式不可压 FSI 套件：不链接 OpenFOAM / PETSc / AmgX，与未打补丁的上游 solids4foam 达到 0-ULP 逐位一致，单卡 NVIDIA L40 相对 100 核 AMD EPYC 加速 46.2–94.1 倍。**

**三项硬指标：**
1. **0-ULP 逐位一致**：在串行与多 GPU（NP=2/4）执行下，与未打补丁的上游 solids4Foam（OpenFOAM v2606）**逐位相同**，跨越 **1,003 个既有 SASS 内核**保持**零指令差异**
2. **16/16 自动化变异门 (mutation gates) 全部杀死**
3. **性能**：单卡 NVIDIA L40 在 `-fast ParallelVectorAmg` 模式下相对 `-ref` 加速 **46.2×–94.1×**，相对 **100 核 AMD EPYC 9684X** 加速 **1.33×–3.00×**（相对 32 核为 **2.60×–4.37×**），显存占用 **2.27–3.71 GiB**，设备计算驻留率 **98.4%–99.9%**

---

## 技术方案

### 核心思想

**为什么"零依赖"是卖点：** 现有的 GPU 化 OpenFOAM 系路径**要么依赖外部库**（PETSc / AmgX 卸载稀疏线性系统，或 SPUMA 之类的内存池包装器），**要么依赖外部代数栈**（deal.II → Kokkos/Trilinos/hypre/PETSc；MFEM+libCEED → hypre/PETSc/OCCA/CUDA；DOLFINx → PETSc/MPI/Python JIT）。作者全部用手写 CUDA 重写。

**三个核心挑战（作者明确列出）：**

| 挑战 | 说明 |
|------|------|
| **1. 外部运行时依赖与主机同步** | 现有 GPU 路径依赖外部库/包装器，无统一的单元中心 FVM 接触 + 分区 ALE FSI 套件 |
| **2. 高灵敏度的连续体内核** | 有限应变运动学、Nanson 面积余因子、乘法径向返回、Uzawa 增广拉格朗日接触更新、非共形界面牵引投影——**对浮点重排、符号约定、转置错误极其敏感** |
| **3. 百万单元尺度下的椭圆向量刚度条件数** | 分裂式单元中心 FVM 固求解器用**隐式 Laplacian 系数 (impKf)** 而非组装单体块耦合系统；**没有 GPU 驻留的 AMG 预条件子**，PCG+DIC 迭代数随网格细化和近不可压 Poisson 比快速增长；而**朴素的 multi-GPU AMG 在每 GPU 百万单元以下会成为 launch/transfer 受限** |

**"逐位可复现验证链"是本文的方法论核心**（作者原话）：常规的目视或宽松容差比较会掩盖微妙的内核缺陷。

### 关键技术

| 技术 | 说明 |
|------|------|
| **手写 CUDA** | 零运行时链接到 OpenFOAM、PETSc、AmgX |
| **9 个隔离编译单元** | 217 个 `--fmad=false` 内核（关闭 FMA 收缩以保逐位一致） |
| **7 个增量阶段 S0–S6** | 增量验证架构 |
| **ParallelVectorAmg** | GPU 驻留向量 AMG（`-fast` 路径） |
| **PCG+DIC** | 相对路径（`-ref`），作为精度参照 |
| **Nanson 面积余因子** | 有限应变 FVM 的面积映射 |
| **乘法径向返回** | 塑性本构，保持 $\det$ 一致性 |
| **Uzawa 增广拉格朗日接触** | 隐式接触处理 |
| **非共形 AMI 牵引投影** | 分区 FSI 的界面耦合 |
| **impKf 分裂式应力散度** | 避免单体块耦合系统 |
| **Nsight Systems profiling** | 定位瓶颈 |

---

## 公式

### 逐位一致性判据

$$
\text{maxRelDiff}(\mathbf{x}_{\text{GPU}},\ \mathbf{x}_{\text{ref}}) = 0 \quad \text{(0-ULP)}
$$

### 接触中的 Augmented Lagrangian

Uzawa 迭代：
$$
\mathbf{v} \leftarrow \mathbf{v} - \alpha\,\nabla g(\mathbf{v}), \qquad g(\mathbf{v}) \le 0 \text{ (间隙)}
$$

### FSI 力平衡（验证指标）

$$
\|\mathbf{F}_{\text{body}} + \mathbf{F}_{\text{fluid}}\| \le 6.73\times10^{-14}
$$

---

## 代码片段

```python
# 编译与运行要点（从论文描述还原）
nvcc -fmad=false -o gncSolids4Foam *.cu      # 关闭 FMA 收缩以保逐位一致
# 9 个隔离编译单元，217 个内核
# 无需链接 OpenFOAM / PETSc / AmgX

# 运行模式
./gncSolids4Foam -case <case> -fast    # ParallelVectorAmg (AMG 预条件)
./gncSolids4Foam -case <case> -ref     # PCG+DIC (精度参照)
```

---

## 实验结论

### 验证链（Table：分析与物理验证）

| 验证算例 | 指标 | 结果 |
|---------|------|------|
| **Kirsch plateHole** | 外推冠部误差 | **0.480%** |
| **Timoshenko hotCylinder** | $L_2$ | **≤ 0.181%** |
| **14:1 CFRP 各向异性** | 正交性 | **1.53e-12** |
| **180° 刚体旋转客观性** | — | **1.15e-9** |
| **47% 应变 Neo-Hookean 容器** | $L_2$ | **≤ 1.004%** |
| **Cook's Membrane** | 细网格 GCI | **1.596%** |
| **Hill (1950) J2 塑性** | $r_p$ 误差 / 屈服误差 | **0.539%** / **3.58e-16** |
| **Updated Lagrangian Mises 载荷-卸载** | $\max|\det(\bar{b}E)-1|$ | **≤ 3.55e-15** |
| **Augmented Lagrangian Hertz 接触** | 峰值误差 / 穿透 | **0.328%** / **穿透降低 1900 倍** |
| **非共形 AMI FSI** | 力平衡 | **≤ 6.73e-14** |

### Table 7：百万单元 3D 基准（严格空闲隔离 `load1m`）

**总计 303 次基准，282/303 PASS；231/231 GPU PASS，而上游 CPU 在 BM-S5/BM-S6 上有 21/72 次 Iteration-1000 中止。**

| 基准 | DOFs | CPU solids4Foam 32/64/100c (s/step) | 1×L40 `-fast` (s/step) | 1×L40 `-ref` (s/step, vs `-fast`) | vs 32/64/100c | 4/6×L40 `-fast` | VRAM (MiB) | maxRelDiff |
|------|------|------|------|------|------|------|------|------|
| BM-S1 plateHole3D | 3.0M | 13.95 / 10.18 / 9.80 | **424.7** (79.2×) | 2.60 / 1.90 / 1.83 | 9.67 / 12.23 | 2,329 | 1.17e-07 |
| BM-S2 thermal | 4.0M | 79.22 / 57.76 / 38.17 | **2470.7** (85.8×) | 2.75 / 2.01 / 1.33 | 77.91 / 103.09 | 2,489 | 4.64e-06 |
| BM-S2 cfrp (14:1) | 3.0M | — | — | **GPU-only** | — | 378.85 / 482.57 | 2,329 | — |
| BM-S2 cfrpThermal | 4.0M | — | — | **GPU-only** | — | 462.05 / 589.60 | 2,490 | — |
| BM-S3 vessel3D | 3.0M | 25.81 / 20.80 / 17.72 | **273.3** (46.2×) | 4.37 / 3.52 / 3.00 | 16.91 / 18.93 | 3,353 | 9.09e-09 |
| BM-S3 cooks3D | 3.0M | — | — | 3.85 / 2.35 / 2.07 | — | — | — | — |
| BM-S4 perforatedPlate3D | 3.0M | — | — | 3.36 / 2.08 / 1.78 | — | — | — | — |
| BM-S5 Hertz 接触 | — | — | — | GPU **54/54 PASS** | — | — | — | — |
| BM-S6 HronTurekFsi3 | — | — | — | GPU **9/9 PASS** | — | — | — | — |

**逐位一致性**：跨越 **1,003 个既有 SASS 内核零指令差异**；串行与多 GPU（NP=2/4）均达成 **0-ULP**。

**变异测试**：**16/16 自动化变异门全部被杀死**。

**GPU-only 算例**：1M 单元 14:1 CFRP 正交模型（3.0M DOFs, 378.85 s）与耦合 cfrpThermal（4.0M DOFs, 462.05 s）——**因上游 CPU solids4Foam 缺少该正交模型组合的 bulkModulus 支持**。

### 多 GPU 强扩展（Figure 11b）

- **`-ref`（PCG+DIC）路径**：从 2×L40 干净强扩展（2.46× 加速，2×L40 时并行效率最高），在 4×L40 饱和
- **`-fast`（ParallelVectorAmg）路径**：**在所有 1M 单元负载上跨 2→4→6×L40 变慢**（BM-S1、BM-S3 vessel3D、BM-S4 均如此）
- 每 GPU 峰值显存按预期下降（BM-S1 2,329 MiB；BM-S4 3,353 MiB）

### Nsight Systems 剖析结论（作者明确的优化目标）

- **multi-GPU AMG 中 12.8× 的 kernel-launch 瓶颈**
- **1,500×–2,000× 的 H2D/D2H 拷贝瓶颈**
- **FSI3 上升流回退 (upwind-fallback) 的根因**

---

## 局限性

1. **仅支持不可压 FSI**（分区式）；标题与摘要明确限定
2. **多 GPU `-fast` 路径扩展性差**：跨 2→4→6×L40 **变慢** → AMG 是 launch/transfer 受限；**实际生产多卡应走 `-ref`（PCG+DIC）**
3. **对上游的功能缺口**：14:1 CFRP 正交模型的 bulkModulus 支持缺失 → GPU-only
4. **论文是预印本格式**（Elsevier elsarticle），尚未见期刊评审
5. **未提供开源链接**（摘要中未给出仓库地址）
6. **CPU 基准有 21/72 次 Iteration-1000 中止**（接触与 FSI）——上游 CPU 路径在这两类问题上本身不稳定
7. **逐位一致性的代价**：`--fmad=false` 关闭 FMA 收缩 → 性能损失（未量化）
8. 强扩展只测到 6×L40

---

## 相关工作

- **solids4foam** — 开源 FVM 固体力学/FSI 工具箱（本文的上游参照）
- **OpenFOAM** — CFD 框架；`pimpleFluid`, AMI, IQN-ILS
- **PETSc**, **AmgX**, **SPUMA** — GPU 稀疏求解与内存池包装器
- **deal.II**, **MFEM + libCEED**, **DOLFINx (FEniCSx)** — GPU 高阶 FEM 框架
- Uzawa (增广拉格朗日), Nanson (面积映射), multiplicative radial return, Hill (1950) J2 塑性
- Kirchsch 解（plate with hole）、Timoshenko 热圆柱、Cook's Membrane（网格收敛基准）
- HronTurek FSI3 benchmark

---

## 实现建议

- **实现难度**: ❌ **极高** — 手写 CUDA + 217 个 `--fmad=false` 内核 + GPU 驻留向量 AMG + 逐位可复现验证链；这是多年期工程量
- **预期性能**:
  - 单卡 L40：`-ref` 路径相对 100 核 EPYC **1.33–3.00×**；相对 32 核 **2.60–4.37×**
  - `-fast`（AMG）相对 `-ref` **46.2–94.1×**，但**多卡变慢**
  - 显存 **2.27–3.71 GiB**，计算驻留 **98.4–99.9%**
  - 精度：`maxRelDiff` vs `-ref` 在 **1e-9 到 1e-6**
- **适用场景**:
  - ✅ **百万单元级固体力学/FSI**（接触、Hertz、增广拉格朗日）
  - ✅ 需要**逐位可复现**的验证链（回归测试、代码审计）
  - ✅ **单一供应商 GPU 栈**（无 PETSc/AmgX 依赖）→ 部署简化
  - ⚠️ **多 GPU 生产运行** → 用 `-ref` 路径（`-fast` 的 AMG 扩展性差）
  - ❌ 依赖 OpenFOAM 全功能（作者不链接 OpenFOAM，只对齐其行为）
- **落地要点**:
  1. **如果追求 GPU 速度**，注意 `-fast` 的加速主要来自 AMG 预条件；**上多卡前先量多卡扩展性**
  2. **必须实现 `--fmad=false`** 才能保持逐位一致；这是与普通 CUDA 代码的重要差异
  3. **逐位一致是相对未打补丁的上游**——若上游升级，对齐需重做
  4. **建议用 `-ref`（PCG+DIC）作为精度基准**，用 `-fast` 做生产
  5. 变异门（16/16）是很好的**代码质量自检模板**——可借鉴到自己的 CUDA 内核
  6. 接触与 FSI 类算例在 CPU 上游有中止记录 → 这是 GPU 路径的实际价值点
  7. 若要从这套代码出发，**先看 Figure 11b 的多卡扩展性结论**再决定卡数
