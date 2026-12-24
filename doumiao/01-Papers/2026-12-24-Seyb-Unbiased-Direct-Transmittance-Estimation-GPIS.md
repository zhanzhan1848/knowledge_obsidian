---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, volume-rendering, participating-media, transmittance, monte-carlo, GPIS, gaussian-process, unbiased-estimation, ray-marching, stochastic-geometry]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.37980
---

# Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Unbiased Direct Transmittance Estimation for Gaussian Process Implicit Surfaces |
| **作者** | Dario Seyb |
| **发表** | arXiv preprint (stat.ME / cs.CG / cs.GR), 2026-12-22 (v1) |
| **链接** | [原文](https://arxiv.org/abs/2612.37980) · [HTML 全文](https://arxiv.org/html/2612.37980v1) |
| **DOI** | 10.48550/arXiv.2612.37980 (arXiv-issued, pending registration) |
| **代码** | 未提供（文中提及 ancillary files 含形式化证明，Lean 核验） |
| **许可** | CC BY 4.0 |

---

## 核心贡献

> **GPIS（高斯过程隐式曲面）的透射率（transmittance）首次被无偏估计：把「采样自由飞行」换成「直接估计可见性」，用 Rice 公式给残差闭式上界，再配合单项去偏估计器（single-term debiasing），使估计的期望严格等于连续光线的透射率。**

1. **给出无偏透射率估计器（forced crossing）**：对中心化（zero-mean）场，其期望 $\mathbb{E}Z = T$ **严格等于连续光线的真实透射率**，而现有方法（track-length / 联合符号积分）都因「采样点之间漏掉的过零」而有偏。
2. **用 Rice 公式把无穷多单元的权重闭式求和**：$M=\sum_i q_i$，使得只需**采样一个单元**即可完成去偏（此前需要逐级二分 + 无穷级数估计）。
3. **推导「奇偶界」（parity bound）这一确定性下界**：$T_{\rm lo}=1-\dfrac{Lv+\theta(L)}{2\pi}$，零采样成本，短段上足够精确。
4. **给出自阴影（shadow ray 从 GPIS 命中点出发）的闭式处理**：把出射斜率等单个高斯标量闭式积分，对给定的 launch distribution 无偏。
5. **证伪「局部消光系数」（local extinction）假设**：构造两条**期望过零次数完全相同**但透射率相差近一倍的射线，证明仅靠 $\mathbb{E}N$ 无法决定阴影。

---

## 技术方案

### 核心思想

GPIS 把不确定几何建模为随机场的零集，通过改变均值与协方差，可以表示硬表面、参与介质（participating media）以及二者之间的体积薄片。

渲染 GPIS 的核心量是**透射率** $T$：光线在穿过一段线段而不与曲面相遇的概率。

$$
T=\mathbb{P}[X(t)>0\ \text{for all }t\in[0,L]]
$$

**为什么难？** 高斯过程只在**有限个点**上给出联合分布，但可见性依赖**无穷多点**。一条在所有采样点都「通亮」的光线，仍可能在两点之间穿过曲面。而闭式解只在少数情形已知。

**既有方法的偏差来源（三层）：**

| 方法 | 做法 | 偏差来源 |
|------|------|----------|
| Track-length estimator | 沿光线采样场的实现，直到过零（Seyb et al. 2024；Zhou et al. 2026） | 采样点之间的过零被完全漏掉 |
| 联合符号积分 | 在网格点积分符号联合概率（Sellán & Jacobson 2023） | 同上，偏差转移到网格分辨率 |
| 局部消光系数 | 推导 extinction coefficient 后套用指数透射率无偏估计器（Cui et al. 2026；Huang et al. 2026） | GPIS 透射率**一般不是指数的、也不是可乘的**，系数本身是近似 |

关键论证：**一条一直保持通亮的光线携带了它前方场的信息**，所以透射率不可乘，消光系数法必然引入二次偏差。

### 关键技术

| 技术 | 说明 |
|------|------|
| **三点透射率（闭式控制变量）** | $U_0=1-\dfrac{\theta(0,m)+\theta(m,L)+\theta(0,L)}{2\pi}$，其中 $\theta(s,t)=\arccos\rho(s,t)$。三符号要么全同，要么恰好两对不一致 ⇒ 用期望不一致对数计数即可闭式积分 |
| **漏检单元权重 $q_i$** | 在「,$+,-,+$」交替模式上插入中点会增加 2 个符号变化或 0 个 ⇒ $q_i=\dfrac{\theta(a_i,m_i)+\theta(m_i,b_i)-\theta(a_i,b_i)}{4\pi}$ |
| **Rice 公式求和** | $M:=\sum_i q_i=\tfrac14(\mathbb{E}N-\mathbb{E}D_{G_0})$，把无穷多单元的权重闭式求和（这是本文最关键的组合贡献） |
| **首检分配规则** | 把每条被阻塞光线唯一分配给其「level 顺序上第一个负中点」，避免两个单元重复计数同一光线 |
| **单项随机去偏（single-term debiasing）** | 按 $q_i/M$ 抽一个单元 $I$，条件于 $H_i$ 抽其三元组并测试前缀；返回 $Z=U_0-B\mathbf{1}_{A_I}$ |
| **奇偶界（parity bound）** | 端点符号不同 $\iff$ $N$ 为奇数 ⇒ $T_{\rm lo}=1-\dfrac{Lv+\theta(L)}{2\pi}$ 是零成本的确定性下界 |
| **条件场抽样（避免拒绝采样）** | $q_i=O(h^3)$ 极小，拒绝采样需 $1/q_i$ 次尝试。改为把三元组写为三个独立标准正态的线性映射，在球面上用球面三角形采样（类 Arvo 1995），**平均至多 6 次试验** |
| **Markov 状态前缀测试** | 场值 + 前两阶导构成 Markov 状态（Hartikainen & Särkkä 2010），给定三元组后逐步向外转移，$O(n)$ 次常数代价转移 |

### 关键公式

**三点控制变量（期望已知）：**
$$
U_0:=U_{\{0,m,L\}}=1-\frac{\theta(0,m)+\theta(m,L)+\theta(0,L)}{2\pi}
$$

**漏检单元概率：**
$$
q_i:=\mathbb{P}(H_i)=\frac{\theta(a_i,m_i)+\theta(m_i,b_i)-\theta(a_i,b_i)}{4\pi}
$$

**总权重（Rice 公式闭式）：**
$$
M:=\sum_{i}q_i=\tfrac{1}{4}(\mathbb{E}N-\mathbb{E}D_{G_0})
$$

**残差的精确分解（Eq. 6）：**
$$
d:=U_0-T=\frac{1}{p}\sum_{i:q_i>0}q_i\,\mathbb{P}(A_i\mid H_i)
$$

**强制过零估计器（无偏性来源，Eq. 7–8）：**
$$
B=M/p,\qquad Z=U_0-B\mathbf{1}_{A_I}
$$
$$
\mathbb{E}Z=T,\qquad\operatorname{Var}Z=d(B-d)\leq B^{2}/4
$$

**剩余权重闭式（Eq. 9）：**
$$
B_n=\frac{Lv-n\theta(L/n)}{2\pi}
$$

**奇偶界（确定性下界，Eq. 10）：**
$$
T_{\rm lo}=U_0-B_2=1-\frac{Lv+\theta(L)}{2\pi}
$$

**短段方差量级：**
$$
\operatorname{Var}Z=O(L^{6})\quad\text{vs.}\quad T(1-T)\sim vL/\pi
$$
比值 $\operatorname{Var}Z/[T(1-T)]=O(L^5)$。

**核函数展开（Matérn $5/2$）：**
$$
r(u)=(1+|u|+u^{2}/3)\exp(-|u|)
$$

**分层合成方程（多层烟羽，Eq. 17）：**
$$
L_{j}=(1-T_{j})E_{j}+T_{j}L_{j+1},\qquad L_{25}=L_{\rm studio}
$$

### 算法 1（一次透射率采样）

```
计算 U0 与 B2（Eq. 3 与 Eq. 9）
若 B2 = 0 则返回 U0
n ← 2
while Uniform(0,1) < B_{2n}/B_n do  n ← 2n  end while
在 n 个父单元中均匀选一个
条件于 (+,-,+) 抽其左/中/右值
对每个符号未知的 prefix 站点:
    基于已抽值条件抽样
    若为负则返回 U0
返回 U0 - B2
```

---

## 实验结论

- **基线**：fixed-step marcher（Seyb et al. 2024，已发布版本）、adaptive marcher（Zhou et al. 2026, Alg. 1, Eq. 18）、midpoint control（8 单元）、local extinction（Cui et al. 2026）
- **测量方式**：独立帧间逐像素逐 RGB 通道方差 $V$；$V\times t$（单核 Intel Xeon Platinum 8573C 平均帧时间）衡量无偏估计器的效率；有偏方法用 RMSE

**双烟羽合成场景（24 层独立 Matérn 5/2 场，320×180，24 独立帧）：**

| 估计器 | spp | CPU (s) | 方差 $V$ | RMSE |
|---------|-----|---------|----------|------|
| Adaptive march | 6 | 0.795 | $5.71\times10^{-3}$ | 0.07555 |
| Midpoint (8 cells) | 3 | 0.759 | $2.77\times10^{-7}$ | 0.000527 |
| **Forced crossing** | **1** | **0.628** | **$6.24\times10^{-9}$** | **0.0000790** |

→ 同等 CPU 成本下，**1 次 forced sample 的 RMSE 比 6 次 adaptive free flight 低近三个数量级**。

**阴影与彩色滤器（每受影响像素 1 sample，32 帧 @448×300）：**
- Adaptive march 的方差是 forced crossing 的 **118×**（knot 场景）、**231×**（vessels 场景）
- Midpoint control 在同等时间下仍有 forced crossing 的 $V t$ 的 3.5× 与 3.4×
- 相比 midpoint control，forced crossing 每次采样方差降低：**玉龙内部 17×**、织物草丛 31.5×、树叶 5.9×

**长度权衡（Matérn 5/2，524,288 次独立抽样 × 30 个长度）：**
- 短段方差比 binary visibility **低几个数量级**
- 但在 $L=13.94$ 处，forced crossing 的单次方差已是 binary 的 **2.56×**
- 等时间口径下优势维持到 $L\approx 11$
- 单次 forced draw 耗时为 adaptive free flight 的 0.8–2.0×

**确定性近似：**
- 奇偶界：$0.015$ s/帧，RMSE $3.9\times10^{-5}$（plumes）；但在 knot/vessels 上失败（RMSE $3.8\times10^{-3}$）
- 65-knot 透射率表：构建 0.006 s，渲染 0.010 s/帧，12 张独立表汇总 RMSE $5.0\times10^{-6}$
- **Local extinction 高估透射率**：三个稳态场景 RGB RMSE $4.0\text{–}5.3\times10^{-3}$，长射线上其预测值与真实透射率的比值**指数增长**

**固定步长 marcher 的偏差归因（关键洞察）：**
- 步长 0.25 时，Seyb et al. 2024 的已发布 marcher **多透过约 11 个百分点的背景光**
- 其中**大部分来自未测试的远端点**（其循环从不测终点，而多数 plume 段不到终点）
- 补测远端点后，过量降到 **0.2 个百分点以下**
- ⇒ **在这些短段上，漏掉的点间过零远比未测的末步重要**
- 三站点单独使用 RMSE $5.6\times10^{-4}$，一次 forced sample 降到 $7.95\times10^{-5}$

**自阴影（Matérn 5/2 高度场，64 独立帧 @192×120）：**
- 相对 128 单元符号测试，积分曲率使全图 RGB 方差降低 **1.36×**，方差×CPU 时间降低 **3.31×**
- 典型单样本帧时间从 54.9 ms 降到 22.5 ms
- 隔离光线场景下方差降低 9.6× ~ 约 9000×（长度 1、2）；长度 6 时 forced crossing 仍降 18.7×，但斜率积分的方差是 binary 的 2.7×

**⭐ 反例：相同期望过零次数 ≠ 相同阴影（Table 4）**

| 量 | Ray A | Ray B |
|----|-------|-------|
| 期望过零次数 $\mathbb{E}N$ | 0.914 | 0.914 |
| 端点相关 $\rho$ | 0.550 | −0.441 |
| $\mathbb{P}[N\text{ odd}]$ | 0.31 | 0.65 |
| Local extinction $e^{-\mathbb{E}N}$ | 0.401 | 0.401 |
| 奇偶界 | 0.385 | 0.220 |
| **连续真值 $T$** | **[0.401, 0.405]** | **[0.224, 0.228]** |

→ **Ray A 透过的光几乎是 Ray B 的两倍，尽管期望过零次数完全相同。** 原因：一次过零的贡献 1，**两次过零贡献 2 但只阻塞一次**；Ray A 的过零更常成对出现 ⇒ 同样的期望数集中在更少的实现里 ⇒ 更多实现保持通亮。

---

## 局限性

| 局限 | 细节 |
|------|------|
| **长段失效** | 超过 $L\approx12$（等时间 $L\approx11$）方差超过 binary。长段还可能产生负样本，截断会引入偏差（渲染中：稳态场 0%，混合场 0.05%，龙阴影单样本像素 0.2% 为负） |
| **协方差支持有限** | 要求有限期望过零次数 ⇒ 排除指数核（Matérn 1/2，其期望过零数甚至无穷）。平方指数核满足短段方差界但缺乏有限维 Markov 表示，附录 B.6 给出另一无偏估计器但短段方差为 $O(L^{20})$ |
| **非零均值** | 附录 D 给出无偏采样器，但在谐波测试中方差超过 binary |
| **无法用表格预计算** | 空间变化场中，等长且等 $\mathbb{E}N$ 的射线可透过不同量的光 ⇒ 仅按这两个量索引的表不够用 |
| **路径信息丢失** | launch law 只覆盖 Renewal / Renewal+；Global-$n$ 与 Global 保留更早的观测。陡峭场上（标准差为长度尺度的 0.6 倍），反射光线会「忘记」它离开的曲面，导致渲染偏暗 10–15% |
| **GPU 并行受限** | $L=0.5$ 时一次 draw 平均 3.1 次状态转移，而 32 次独立抽样中最长的平均 22.1 次 ⇒ GPU lockstep 会等待最长者（作者只测了 CPU） |

---

## 相关工作

- [[GPIS-高斯过程隐式曲面]]
- [[体积渲染-透射率估计]]
- [[Ray-Marching]]
- [[参与介质渲染]]
- [[Rice-公式-水平交叉]]
- [[ReCache-GPIS-实现缓存]]
- [[NeDO-神经可变形优化器]]
- [[两相不可混流多尺度模拟]]

---

## 实现建议

- **实现难度**: **高**（需要高斯过程条件抽样、Markov 状态转移、球面三角形采样、Rice 公式实现）
- **预期性能**: 短段（$L\lesssim 11$）同时间下比 adaptive marching 低 2–3 个数量级 RMSE；单样本成本 0.8–2.0× 于 adaptive free flight
- **适用场景**:
  - **体积烟雾 / 参与介质**中「短段、需要高精度透射率」的场景
  - 不确定几何（毛玻璃、烟雾、foliage）的 next-event estimation
  - 阴影光线（当光线长度 < 12 个相关长度时）
  - **不适用**：长段透射率（应回退到 binary marcher）；空间变化场（表格法失效）
- **落地建议**:
  1. 短段用**奇偶界**零成本起步（RMSE $3.9\times10^{-5}$，已优于 1 次 forced sample 的 2 倍误差）
  2. 需要更高精度再上 forced crossing（1 spp 即达 RMSE $7.9\times10^{-5}$）
  3. 稳态场可直接建 65-knot 透射率表（最便宜，但误差跨帧累积）
  4. **务必修正 marching 循环的远端点测试** —— 这比担心点间漏检收益更大（11 个百分点 vs 0.2 个百分点）
  5. GPU 实现需处理 warp divergence（状态转移长度差异达 7×）
