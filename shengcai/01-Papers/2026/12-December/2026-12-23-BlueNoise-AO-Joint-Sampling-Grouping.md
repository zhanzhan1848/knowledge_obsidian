---
type: paper
created: 2026-12-23
updated: 2026-12-23
tags: [paper, 渲染, 环境光遮蔽, AO, 光线追踪, 蓝噪声, 采样, 去噪, 实时渲染, 2026-12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.36645
---

# Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Joint Sampling and Grouping Optimization for Blue-Noise Ambient Occlusion with Occlusion-Point Reuse |
| **作者** | Haojie Jin, Jierui Ren, Yanchen Zhang, Sheng Li（通讯）|
| **单位** | 北京大学（Peking University, Beijing, China）|
| **发表** | arXiv cs.GR, 2026-12-22 |
| **链接** | [原文](https://arxiv.org/abs/2612.36645) · [HTML](https://arxiv.org/html/2612.36645v1) |
| **DOI** | — |
| **代码** | —（作者未公开）|
| **关键词** | Ambient occlusion, ray tracing, occlusion-point reuse, spatiotemporal blue noise, joint optimization |

---

## 核心贡献

> 光线追踪 AO 中"遮挡点复用"（occlusion-point reuse）虽然提升了采样效率，但固定像素分组会把误差耦合成分块状（block-like）伪影，且能穿透去噪器存活——本文把**像素分组本身**也纳入蓝噪声优化目标，与采样值联合离线求解。

1. **复用感知的时空能量模型**：基于 AO 采样域中"完整共享样本集"的相似度，构造空间 + 时间能量项，取代 STBN 的单样本相似度项。
2. **交替优化策略**：通过 value swap（交换采样值）与 grouping swap（交换组成员）交替进行，联合确定采样集分布与像素分组。
3. **质量提升**：在相同主光线预算、相当 AO pass GPU 开销下，显著减少分块伪影、降低感知误差（FLIP）、去噪后更干净、相机运动下闪烁更少。

---

## 技术方案

### 核心思想

经典屏幕空间 AO 只需单层深度，但**光线追踪 AO（ray-traced AO）**直接查询场景几何，能包含深度表示中缺失的遮挡物（包括相机视野外的几何）。代价是：实时帧预算内光线数不足，采样噪声可见。

**遮挡点复用**：让相邻像素共享"首次命中遮挡物"的样本，再在各自接收点重新评估贡献 → 每条光线被更充分利用。但共享会**耦合使用同一候选集的像素的误差**。

**核心洞察**：复用后的噪声同时取决于
1. **完整共享样本集的相似度**（fixed group 保留了规律共享模式 → 块状伪影）
2. **共享这些样本集的像素排列方式**（random group 忽略了集之间的相似度）

因此需要把"共享模式"本身纳入采样设计。

### 关键技术

| 技术 | 说明 |
|------|------|
| **AO 域集不相似度** | 将采样参数映射到半球方向的圆盘投影，再用双向最近邻距离比较两个无序样本集 |
| **时空能量** | 空间项抑制同帧内邻近像素的相似共享集；时间项抑制同一像素跨帧重复 |
| **Value swap** | 同帧内选两个组，交换其全部对应位置的采样值（保持组成员不变）|
| **Grouping swap** | 同一 block 内选两个不同组的像素，交换其组成员身份与采样值（保持每组样本集与大小不变）|
| **接受调度** | 接受能量下降的提议；其他提议以概率 $a_i$ 接受，$a_i$ 随优化衰减 |
| **运行时集成** | 资源离线生成，运行时直接加载采样场 + 分组场，**无需运行时能量计算**、无额外光线 |

### 资源结构

构造周期性 $F \times H \times W$ 资源（帧、高、宽），$N=FHW$ 个采样位置：

- 每帧是空间网格 $\mathcal{P}$，划分为 $4 \times 8$ 像素 block（宽×高）
- 每 block 含 4 个组，每组 $m=8$ 像素
- $u_{p,t} \in [0,1)^2$：像素 $p$ 在帧 $t$ 的采样值
- $\mathcal{G}_t(p)$：像素 $p$ 所属组；共享样本集 $S_{p,t} = \{u_{q,t} : q \in \mathcal{G}_t(p)\}$

> 示例资源尺寸 $16 \times 32 \times 16$；实际使用 $64 \times 128 \times 128$。

---

## 公式

### AO 域集不相似度（关键创新）

采样参数到圆盘投影的映射（处理角度周期性与非线性径向映射）：

```math
\phi(u) = \sqrt{u_x}\,\bigl(\cos(2\pi u_y),\, \sin(2\pi u_y)\bigr)
```

双向最近邻集距离（对称、不强制一对一匹配）：

```math
D(A,B) = \tfrac{1}{2}\Bigl[
\sum_{a \in A}\min_{b \in B}\|\phi(a)-\phi(b)\|_2
+ \sum_{b \in B}\min_{a \in A}\|\phi(b)-\phi(a)\|_2
\Bigr]
```

### 交互核与能量

```math
K(A,B) = \exp\!\left(-\frac{D(A,B)}{\sigma_{S}^{2}}\right)
```

同组像素恒有 $K=1$ → **仅改采样值无法降低该项**，因此分组必须参与优化。

```math
e(p,t;q,s) = K(S_{p,t}, S_{q,s}) \cdot
\begin{cases}
w_s(q-p), & t = s \\
w_t(s-t), & p = q \\
0, & \text{otherwise}
\end{cases}
```

```math
w_s(\delta) = \exp\!\left(-\frac{\|\delta\|_2^2}{\sigma_I^2}\right), \qquad
w_t(\tau) = \exp\!\left(-\frac{\tau^2}{\sigma_T^2}\right)
```

总能量：

```math
E = E_{\mathrm{spatial}} + E_{\mathrm{temporal}}
```

```math
E_{\mathrm{spatial}} = \sum_{t}\sum_{p \in \mathcal{P}}\sum_{q \neq p} e(p,t;q,t)
```

```math
E_{\mathrm{temporal}} = \sum_{p}\sum_{t}\sum_{s \neq t} e(p,t;p,s)
```

> 注：遮挡点共享本身是空间性的；时间项塑造的是采样序列。

---

## 代码片段

交替优化（伪代码，来自 Alg. 1）：

```python
def joint_sampling_grouping(sample_values, groups, Q, accept_schedule):
    E = compute_energy(sample_values, groups)
    for i in range(1, Q + 1):
        if i % 2 == 0:
            trial = value_swap(sample_values, groups)   # 同帧内交换两个组的采样值
        else:
            trial = grouping_swap(sample_values, groups) # 同 block 内交换两个像素的组成员
        delta_E = compute_energy(trial) - E
        xi = random.uniform(0, 1)
        if delta_E < 0 or xi < accept_schedule[i]:
            sample_values, groups = trial
            E += delta_E
        # 周期性重算完整能量以抑制数值漂移
    return sample_values, groups
```

运行时集成（渲染路径）：

```cpp
// 每个有效像素：用分配的采样追踪一条主 AO 光线
// 共享其遮挡物给同组像素，由既有 reuse estimator 合成
uint32_t lane   = group_lane[groupId];        // 组内 lane 分配
vec2   sample  = load_sample_field(frame, px); // 优化好的采样场
vec3   origin  = ray_gen_pixel_origin(px);
vec3   dir     = cosine_weighted_hemisphere_dir(sample);
Hit    hit     = trace_ao_ray(origin, dir);    // 复用其遮挡物
occlusion_points[groupId][lane] = hit;
```

---

## 实验结论

- **数据集**：8 个场景（CartoonRoom / FirePlaceRoom / BistroInterior / BistroExterior / Sibenik / Sponza / Kitchen / MeasureOneF5），54 视角，1920×1080；参考解为 100,000 spp 白噪声双精度累加
- **实现**：Falcor 8.0 + Vulkan 后端，compute shader 内联光线查询；NVIDIA RTX 3080 + i7-12700F
- **基线**：M0 无复用；M1 = STBN + 固定 $4\times2$ 组（主基线）；M2 = STBN + 随机组；M3 = 优化采样 + 固定组；**M4 = 优化采样 + 优化分组（本文）**
- **去噪**：OptiX 9.0，同一配置

### 关键结果（1 spp，全图误差相对 M0 的比值，越小越好）

| 配置 | 去噪前 MSE | 去噪前 FLIP | 去噪后 MSE | 去噪后 FLIP |
|------|-----------|-----------|-----------|-----------|
| M0（无复用）| 1.00× | 1.00× | 1.00× | 1.00× |
| M1（固定组 STBN）| 0.18× | 0.87× | **8.96×** | **1.89×** |
| M2（随机组）| 0.25× | 0.78× | 1.25× | 1.18× |
| M3（仅优化采样）| 0.15× | 0.78× | 6.41× | 1.65× |
| **M4（联合优化，本文）** | 0.22× | **0.67×** | **0.79×** | **0.91×** |

> **关键发现**：M4 去噪前 MSE 略高于 M1/M3，但**去噪后 MSE/FLIP 全面最优**。→ **误差结构与误差幅值同等重要**；单纯降低输入 MSE 并不保证更好的重建结果。

### 相机运动（Sibenik 300 帧轨迹，1 spp）

| TAA | 指标 | M0 | M1 | **M4** |
|-----|------|-----|-----|--------|
| Off | MSE (×10⁻³) | 42.61 | **8.02** | 9.83 |
| Off | FLIP (×10⁻²) | 6.39 | 5.59 | **4.45** |
| On | MSE (×10⁻³) | 3.05 | 1.19 | **0.75** |
| On | FLIP (×10⁻²) | 5.68 | 3.71 | **2.83** |

### 性能与存储

- AO pass GPU 时间：M0 = 0.244 ms/frame，M1 = 0.276，M4 = **0.271 ms/frame**（相对 M0 为 1.11×，与固定组相当）
- 存储：分组用 32-bit 块内像素索引，$64\times128\times128$ 占 4 MiB；采样+分组共 **12 MiB**，与输出分辨率无关
- 离线生成：$100N$ 次 swap 提议生成 $64\times128\times128$ 资源约 **96 分钟**（单 CPU 线程）
- CPU 优化加速 **88×**（mapped-coordinate caching 13.65×，group-pair caching 累计 48.76×，SIMD 累计 87.83×），四种实现输出**逐位一致**
- 优化参数：$\sigma_I=1.0$，$\sigma_T=1.9$，$\sigma_S=2.1$

### 消融（1 spp 未去噪 FLIP 相对 M0 比值，8 场景平均）

| 变体 | FLIP 比值 |
|------|----------|
| M1（固定组 STBN）| 0.873× |
| M2（随机组）| 0.780× |
| M3（仅 value swap）| 0.777× |
| **M4（联合，本文）** | **0.674×** |
| M5（仅初始化）| 0.761× |
| M6（仅 grouping swap）| 0.707× |
| M7（$\phi(u)=u$，无 AO 域映射）| 0.731× |
| M8（identity map）| 0.680× |

> AO 域映射（$\phi$）贡献明确：M4 0.674× vs M7 0.731×。

### 迁移到光线追踪阴影

在 Bike 场景 4 spp，用同一有偏复用估计器（solid-angle 域）渲染软阴影：**M4 取得最低 FLIP**，MSE 优于 M1 但劣于 M3。→ AO 优化的资源可无额外改动迁移到阴影。

---

## 局限性

1. **几何兼容性缺失**：目标函数只建模采样域相似性，与局部几何无关。分散的组可能跨越不同表面或可见性不连续处，此时源遮挡物不再是另一接收点的首次命中 → **违反有偏复用的局部一致性假设**。
   - **失败案例**：Airport 场景密集分层几何处，M4 的 MSE/FLIP 反而高于紧凑固定组变体（M1/M3）。
   - **建议扩展**：在集合目标中加入几何兼容性约束，或在可见性不连续处回退到紧凑组。
2. **组大小固定为 8**，未来可根据局部几何选 2/4/8。
3. **离线成本 96 分钟**（单线程），可并行化。
4. **只针对 AO 采样域设计**，迁移到其他复用场景需重新设计不相似度度量。

---

## 相关工作

- [[2026-08-14_Blue-Noise-Lattice-Gibbs-Ensemble]] — 蓝噪声采样的 Gibbs 集合方法
- [[2026-08-16_Blue-Noise-Gibbs-Ensemble]]
- [[2026-10-13_MC-Noise-Spatio-Temporal-Correlation]] — MC 噪声时空相关性
- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]] — 受控时空相关性的单位方差噪声
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]] — 几何对抗采样
- [[2026-08-13-Hybrid-Neural-Microfacet-BRDF-Real-Time-Rendering]]
- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]] — 图像空间俄罗斯轮盘赌
- [[2026-12-18-Log-Linear-Kernel-Cluster-Distillation-Neural-Denoising]] — 神经蒙特卡洛去噪

---

## 实现建议

- **实现难度**：中
  - 离线生成器：中等（能量评估 + 两种 swap + SIMD 优化），CPU 单线程即可，参考实现约 300–500 行
  - 运行时集成：低（复用既有 occlusion-point reuse estimator，只需替换采样场与分组场的查表逻辑）
- **预期性能**：AO pass GPU 开销与固定组 STBN 复用相当（1.11× vs 无复用基线）；主要收益在**去噪后质量**与**相机运动稳定性**
- **适用场景**：
  - 实时路径追踪 / 实时 AO 的低采样率渲染（1 spp 量级）
  - 依赖屏幕空间去噪器（OptiX / OIDN）的管线
  - 需要物体插入、实时重打光的编辑器 / 虚拟制片场景
- **落地建议**：
  1. 优先在 Falcor + Vulkan 或自研 RT 管线中复现"复用 + STBN"基线，确认能重现 M1 的分块伪影
  2. 实现 value swap 单变量版本（M3），先验证"优化采样"本身的收益
  3. 再加入 grouping swap（M4），重点测**去噪后**指标而非去噪前 MSE
  4. 几何兼容性是已知短板，工程上可先做"可见性不连续处回退紧凑组"的启发式
- **推荐度**：✅ 推荐实现（离线成本一次性、运行时零开销、质量提升明确）
