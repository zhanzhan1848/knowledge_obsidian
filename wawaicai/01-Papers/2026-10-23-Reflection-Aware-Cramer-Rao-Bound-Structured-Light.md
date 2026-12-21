---
title: "A Reflection-Aware Cramér–Rao Bound for Phase-Shifted Sinusoidal Structured Light"
arxiv: 2612.27246
date: 2026-10-23
tags: [几何处理, 几何, 结构光, 相位估计, 统计估计, 误差理论, 三维测量]
source: arxiv
---

# A Reflection-Aware Cramér–Rao Bound for Phase-Shifted Sinusoidal Structured Light

## 一句话总结
本文在 **Poisson–Gaussian 噪声**与**二色反射模型（dichromatic reflection model）**下，把相机噪声、ADC 量化、传感器饱和与表面反射四类效应统一到一个关于条纹相位的 Fisher 信息表达式中，得到反射感知的 Cramér–Rao 界：量化引入一个**有限的相位误差地板** $\mathrm{Var}(\varepsilon)=\Delta^2/(6NB^2)$，而**不携带条纹的镜面（界面）反射在未触发饱和时不抬高该地板**；仿真显示无噪声时实测误差与预测的量化极限误差相差在 **1%** 以内。

## 问题定义
相移正弦结构光中，投影仪投射 $N$ 张相移条纹，相机逐像素记录，**三角化**把相位转成深度；由于深度是相位的平滑函数，深度误差 = 相位误差 × 一个几何因子，因此逐像素的相位估计精度就是三维测量的精度上限。

Cramér–Rao 界能回答"对于无偏估计量，相位估计精度上限是多少"，但**教科书结果假设固定方差的可加噪声**，而真实相机不是这样：
- CMOS/CCD 像素的**噪声方差随信号增长**（shot noise）；
- 每个样本都被 ADC **量化**（rounding）；
- 亮像素在量程顶部**饱和**（clipping），携带的信息比公式假设的少；
- 表面返回的光 = **本体反射（body reflection，携带投影条纹调制）** + **界面反射（interface reflection，多数装置下只返回环境光/主光，故只贡献恒定背景）**。

每项单独看都是标准问题；本文的工作是**把它们组合进同一个 Fisher 信息表达式并推导其后果**。

## 核心方法

### 1. 观测模型
**相移**：$\delta_k=2\pi k/N$，$k=0,\dots,N-1$。

**无噪条纹强度**：$\mu_k(\phi)=C+B\cos(\phi+\delta_k)$，$C$ 为背景均值，$B$ 为条纹幅度。

**二色反射**：$P$ 为到达该点的投影光，$L_s$ 为经界面反射到达相机的光，$A$ 为环境光，$m$ 为投影图案的调制深度，$H(\Omega)$ 为光学系统在条纹频率 $\Omega$ 处的合成调制传递函数：
$$C=R_b\,P+R_s\,L_s+A \tag{3} \qquad B=R_b\,P\,m\,H(\Omega) \tag{4}$$
即：只有**随投影正弦图案变化**的光才进入调制幅度 $B$。界面反射被建模为不跟随条纹相位，故只出现在 $C$ 中。（论文注明：若界面项确实随条纹移动，可作为第二个余弦项加入 Eq.(2) 并沿同一推导。）

**传感器**：
$$I_k=\mathcal{Q}\big[\mathrm{clip}\big(\mu_k+n_k,\;0,\;I_{\max}\big)\big],\qquad n_k\sim\mathcal{N}(0,\;\sigma_r^2+g\,\mu_k) \tag{5}$$
其中 $\sigma_r^2$ 为读出噪声方差，$g$ 把信号转成 shot noise 方差（**Poisson–Gaussian 模型**，Poisson 部分用同方差高斯替代），$I_{\max}$ 为饱和上限，$\mathcal{Q}$ 为 ADC。对步长 $\Delta$ 的转换器，舍入误差 $q_k=\mathcal{Q}[v]-v\in[-\Delta/2,\Delta/2]$；当信号跨越多个转换等级（即 $B\gg\Delta$）时 $q_k$ 近似为与信号无关的均匀变量：
$$\mathbb{E}[q_k]=0,\qquad \mathrm{Var}(q_k)=\frac{\Delta^2}{12} \tag{6}$$
且与传感器噪声不相关，故每样本总方差
$$\sigma_k^2=\underbrace{\sigma_r^2+g\,\mu_k}_{\text{sensor}}+\underbrace{\frac{\Delta^2}{12}}_{\text{quantization}} \tag{7}$$
当传感器噪声可忽略时 $\sigma_k^2\to\Delta^2/12$，采集进入**量化受限（quantization-limited）**状态。

**相位估计器**（标准 $N$ 步反正切）：
$$S=-\sum_k I_k\sin\delta_k,\qquad K=\sum_k I_k\cos\delta_k,\qquad \hat\phi=\operatorname{atan2}(S,K) \tag{8}$$
误差 $\varepsilon=\operatorname{wrap}(\hat\phi-\phi)\in(-\pi,\pi]$。无噪声时 $S=\tfrac{N}{2}B\sin\phi$、$K=\tfrac{N}{2}B\cos\phi$（相移的正弦与余弦和各自为零、消掉 $C$），故估计器在无噪声/无舍入/无截断时是**精确**的——所有误差都来自那三个源。

### 2. Fisher 信息与 CRB
$$\mathcal{I}_\phi=\mathbb{E}\Big[\Big(\tfrac{\partial}{\partial\phi}\log p(I\mid\phi,\theta)\Big)^2\Big],\qquad \mathrm{Var}(\hat\phi)\ge\frac{1}{\mathcal{I}_\phi} \tag{9}$$
$N$ 次采集条件独立，故 $\mathcal{I}_\phi=\sum_k\mathcal{I}_k$。

**常量噪声**（$\sigma_k^2=\sigma^2$）：$\mathcal{I}_k=\frac{B^2\sin^2(\phi+\delta_k)}{\sigma^2}$，而 $N\ge3$ 等间距相移下 $\sum_k\sin^2(\phi+\delta_k)=N/2$（恒等式，附录 A），故
$$\mathcal{I}_\phi=\frac{NB^2}{2\sigma^2},\qquad \mathrm{Var}(\hat\phi)\ge\frac{2\sigma^2}{NB^2} \tag{10}$$
以条纹信噪比 $\rho=\sqrt{N/2}\,B/\sigma$ 表述即 $\mathrm{Var}(\hat\phi)\ge1/\rho^2$。

**信号相关噪声**（$\sigma_k^2=\sigma_r^2+g\mu_k+\Delta^2/12$）：均值与方差都依赖参数的高斯观测，
$$\mathcal{I}_k=\frac{(\mu_k')^2}{\sigma_k^2}+\frac{1}{2}\frac{[(\sigma_k^2)']^2}{\sigma_k^4} \tag{11}$$
$$\mathcal{I}_k=B^2\sin^2(\phi+\delta_k)\Big[\frac{1}{\sigma_k^2}+\frac{g^2}{2\sigma_k^4}\Big] \tag{12}$$
第二项是**方差本身携带的信息**（方差也随条纹变化）。当 $gB\ll\bar\sigma^2$（各步方差摆动小）时可用 $\bar\sigma^2=\sigma_r^2+gC+\Delta^2/12$ 替代：
$$\mathcal{I}_\phi\approx\frac{NB^2}{2\bar\sigma^2}+\frac{Ng^2B^2}{4\bar\sigma^4} \tag{13}$$

**未知背景与幅度**：当 $C,B$ 与 $\phi$ 一起估计时，界是 $(\phi,\phi)$ 元素，为 $3\times3$ Fisher 矩阵 $(\phi,B,C)$ 之逆——**永远不小于** $1/\mathcal{I}_\phi$。附录 B 证明：各步噪声相同时三参数**解耦**，两个界重合；耦合只来自噪声在步间的摆动，在 $gB\ll\bar\sigma^2$ 下很小（论文噪声仿真中改变界不到 **0.05%**）；但 shot noise 主导且调制高时不小（$\sigma_r=1$ DN、$g=1$、$C=1000$ DN、$B=800$ DN 时平均把方差界抬高约 **16%**，此时须用完整矩阵）。

**饱和作为右删失（censoring）**：被裁剪的样本不报告取值，只报告"取值至少为 $I_{\max}$"，即右删失。定义到天花板的标准距离
$$z_k=\frac{I_{\max}-\mu_k}{\sigma_k} \tag{14}$$
则（Tobin 模型设定下）关于均值的信息为 $\kappa(z_k)/\sigma_k^2$，其中
$$\kappa(z)=\Phi(z)-z\,\psi(z)+\frac{\psi(z)^2}{1-\Phi(z)} \tag{15}$$
（$\psi,\Phi$ 为标准正态密度与分布函数）。有限 $z$ 时 $\kappa\in(0,1)$——删失值是未删失值的函数，不能携带更多信息；$z\to\infty$ 时 $\kappa\to1$（恢复未删失情形），无噪电平越过天花板时 $\kappa\to0$。于是
$$\mathcal{I}_k=\frac{B^2\sin^2(\phi+\delta_k)}{\sigma_k^2}\,\kappa(z_k) \tag{16}$$

**合并界**：定义按各步信息份额加权的 $\kappa$ 均值
$$\bar\kappa=\frac{2}{N}\sum_k\sin^2(\phi+\delta_k)\,\kappa(z_k) \tag{17}$$
（无饱和时 $\bar\kappa=1$），则
$$\mathrm{Var}(\hat\phi)\gtrsim\frac{2\,\bar\sigma_{\mathrm{eff}}^2}{NB^2\,\bar\kappa},\qquad \bar\sigma_{\mathrm{eff}}^2=\Big[\frac{1}{\bar\sigma^2}+\frac{g^2}{2\bar\sigma^4}\Big]^{-1} \tag{18}$$
代入 Eq.(4) 显示场景如何进入：
$$\mathrm{Var}(\hat\phi)\gtrsim\frac{2\,\bar\sigma_{\mathrm{eff}}^2}{N\,R_b^2P^2m^2H(\Omega)^2\,\bar\kappa} \tag{19}$$
即：**本体反射率与投影光只以乘积 $R_bP$ 的形式进入信号**；界面反射 $R_s$ **只出现在 $\bar\sigma^2$ 内（经 $gC$）与 $\bar\kappa$ 内（经 $\mu_k$ 决定像素离天花板多近）**。Eq.(17) 的加权意味着在条纹波峰附近被裁剪的样本（此处 $\sin^2(\phi+\delta_k)$ 小）代价的信息很少。

**从相位到深度**：三角化 $d=d(\phi)$，delta method 给出 $\sigma_d^2\approx(\partial d/\partial\phi)^2\sigma_\phi^2$，$\sigma_d^2\ge(\partial d/\partial\phi)^2/\mathcal{I}_\phi$ —— 所有关于相位的结论都通过一个与噪声无关的几何因子传递到深度。

### 3. 两条核心命题
**Proposition 1（量化地板）**：若传感器噪声不存在（$\sigma_r=g=0$）、无样本被裁剪、舍入误差 $q_k$ 独立零均值且方差 $\Delta^2/12$，则对 Eq.(8) 的估计量（$q_k/B$ 一阶近似）
$$\mathrm{Var}(\varepsilon)=\frac{\Delta^2}{6NB^2} \tag{21}$$
这正是 Eq.(10) 中取 $\sigma^2=\Delta^2/12$ 的结果；**依赖条纹幅度 $B$ 与转换步长 $\Delta$，不依赖背景 $C$**。
证明：$I_k=\mu_k+q_k$，$C$ 被抵消，$\epsilon_S=-\sum_k q_k\sin\delta_k$、$\epsilon_K=\sum_kq_k\cos\delta_k$；在无噪点对 $\operatorname{atan2}$ 线性化：
$$\varepsilon\approx\frac{2}{NB}(\epsilon_S\cos\phi-\epsilon_K\sin\phi)=-\frac{2}{NB}\sum_k q_k\sin(\phi+\delta_k)$$
$$\mathrm{Var}(\varepsilon)=\frac{4}{N^2B^2}\cdot\frac{\Delta^2}{12}\cdot\frac{N}{2}=\frac{\Delta^2}{6NB^2}$$
该证明只用 $q_k$ 的均值与方差，**不依赖高斯舍入模型**。注意：无噪时同一像素的舍入是其强度的确定函数，所以这个方差描述的是**相位铺满一个条纹周期的像素总体**，不是对同一像素的重复采集。**一个报告零相位误差的无噪仿真一定没有建模转换器。**
数值：8 位转换器（$\Delta=1$）、$B=60$ DN、$N=3$ ⇒ 地板约为一个条纹周期的 **0.06%**。

**Proposition 2（量化受限下的界面反射）**：在 Eq.(3)–(4) 模型下，不跟随条纹的界面反射只改变 $C$、不改变 $B$；在量化受限状态下，只要它不把样本推上天花板，就**不改变** Proposition 1 的误差方差。
证明：$R_s$ 只出现在 $C$ 中，而 Prop.1 的误差方差不依赖 $C$；Eq.(6) 成立所需的 $B\gg\Delta$ 只涉及 $B$。
边界：一旦有传感器噪声，$C$ 增大会抬高 shot noise 项 $gC$（$\bar\sigma^2$ 增大），强镜面背景**确实**降低信息量；另一侧，额外背景一旦把像素推近天花板，$\kappa$ 下降、界变大。

## 创新点
- **一个 Fisher 信息表达式同时容纳**信号相关相机噪声（Poisson–Gaussian）、量化、饱和（删失效率）与二色反射的体/界面分裂，且把二色分裂**贯穿到界中**——此前文献都是一次只处理一个误差源，且多用固定方差加性噪声。
- **Proposition 1**：与噪声同量纲的显式量化项，把"无噪采集的误差"变成**可预测、可检验的有限地板**（这是此前工作没有的）。
- **Proposition 2**：证明无条纹的界面反射在量化受限下**不抬高该地板**（除非饱和）；此前只知道它是偏差来源。
- **删失效率的闭式** $\kappa(z)=\Phi(z)-z\psi(z)+\psi(z)^2/(1-\Phi(z))$（Tobin 模型设定），并给出它**不能**用于何处的说明（Remark 2）。
- **从场景量到界的完整链条**：Eq.(19) 显示界面反射只通过 $gC$ 与 $\kappa$ 起作用，本体反射与投影光只以 $R_bP$ 乘积进入。
- **低 SNR 行为**的刻画（Remark 1 / Eq.22 的有限 SNR 方差 $V(\rho)$），解释界与实测之间约 10% 的差距来源。

## 关键公式与算法流程
（公式汇总）
- $\delta_k=2\pi k/N$；$\mu_k=C+B\cos(\phi+\delta_k)$；
- $C=R_bP+R_sL_s+A$，$B=R_bPmH(\Omega)$；
- $I_k=\mathcal{Q}[\mathrm{clip}(\mu_k+n_k,0,I_{\max})]$，$n_k\sim\mathcal{N}(0,\sigma_r^2+g\mu_k)$；
- $\mathrm{Var}(q_k)=\Delta^2/12$，$\sigma_k^2=\sigma_r^2+g\mu_k+\Delta^2/12$；
- $\hat\phi=\operatorname{atan2}(S,K)$，$S=-\sum_kI_k\sin\delta_k$，$K=\sum_kI_k\cos\delta_k$；
- $\mathcal{I}_k=\frac{B^2\sin^2(\phi+\delta_k)}{\sigma_k^2}\Big[\frac{1}{\sigma_k^2}+\frac{g^2}{2\sigma_k^4}\Big]$；
- $\mathcal{I}_k\ \mathrm{with\ censoring}=\frac{B^2\sin^2(\phi+\delta_k)}{\sigma_k^2}\kappa(z_k)$，$z_k=(I_{\max}-\mu_k)/\sigma_k$；
- $\kappa(z)=\Phi(z)-z\psi(z)+\frac{\psi(z)^2}{1-\Phi(z)}$；
- $\bar\kappa=\frac{2}{N}\sum_k\sin^2(\phi+\delta_k)\kappa(z_k)$；
- **最终界** $\mathrm{Var}(\hat\phi)\gtrsim\frac{2\bar\sigma_{\mathrm{eff}}^2}{NB^2\bar\kappa}$，$\bar\sigma_{\mathrm{eff}}^2=[\bar\sigma^{-2}+g^2\bar\sigma^{-4}]^{-1}$；
- 场景形式 $\mathrm{Var}(\hat\phi)\gtrsim\frac{2\bar\sigma_{\mathrm{eff}}^2}{N R_b^2P^2m^2H(\Omega)^2\bar\kappa}$；
- 深度传播 $\sigma_d^2\ge(\partial d/\partial\phi)^2/\mathcal{I}_\phi$；
- **Proposition 1** $\mathrm{Var}(\varepsilon)=\Delta^2/(6NB^2)$。

**算法/设计流程（把界用于系统设计）**：
1. 标定 $B,C$（条纹幅度与背景）与噪声参数 $(\sigma_r,g)$、转换步长 $\Delta$、上限 $I_{\max}$；
2. 对每个像素（或用全局平均）算 $\bar\sigma^2=\sigma_r^2+gC+\Delta^2/12$ 与 $z_k$；
3. 算 $\bar\kappa$（按 $\sin^2$ 加权）与 $\bar\sigma_{\mathrm{eff}}$，代入 Eq.(18)/(19) 得到相位误差界；
4. 由 $\partial d/\partial\phi$ 得深度误差界；
5. 依"曝光 / 位深 / 光泽面 / 步数"四条设计规则调参。

## 复杂度分析
- 时间复杂度：$O(N)$ 每像素相位估计与 $O(N)$ 每像素界的计算（$\sum_k\sin^2(\phi+\delta_k)\kappa(z_k)$）；全图像评估 $O(WHN)$；$N=3$ 时最省
- 空间复杂度：$O(N)$ 每像素（或全局常数 $B,C,\Delta,\sigma_r,g,I_{\max}$ 即可）；无几何数据结构
- **Fisher 信息与界的计算**：$O(N)$ 每像素（求和 $\sum_k\sin^2(\phi+\delta_k)\kappa(z_k)$）；闭式解 $\kappa$ 需要标准正态 CDF/PDF，$O(1)$。
- **深度传播**：$\partial d/\partial\phi$ 为解析/数值微分，$O(1)$。
- **量化地板**的求值 $O(1)$；全图像评估为 $O(WHN)$。
- **存储**：$O(N)$ 每像素或全局常数。
- **总体**：本文是理论工作，无网格/几何数据结构，复杂度主要在信号链。

## 实验与结果
- **仿真设置**：模拟 640×480 相机，场景为背景平面 + 凸起方块 + 球体；三步条纹投影仪（$N=3$，$m=H=0.9$）+ 环境光项。采样按 Eq.(2)–(5) 生成并**量化为 8 位**（$\Delta=1$，$I_{\max}=255$）。有传感器噪声时 $\sigma_r=1^2$（读出标准差，论文写作 $\sigma_r=1$ DN，噪声方差 $\sigma_r^2$）、$g=0.1$。三个场景分别叠加单一效应：① 仅平面、② 加传感器噪声（多次噪声抽样）、③ 再加界面反射（作用于方块与球体）。
- **报告量**：整图 RMS 相位误差，$100\,\varepsilon_{\mathrm{rms}}/2\pi$（以一个条纹周期的百分比计）。Table 2 给出实测、界预测、有限 SNR 方差 $V(\rho)$ 预测，以及实测/预测之比。
- **关键结果**：
  - **无传感器噪声**：三个场景中实测误差与 Proposition 1 的量化地板**相差在 1% 以内**；加入界面反射仅使误差变化 **0.5%**，与 Proposition 2 预测一致。
  - **有传感器噪声**：实测误差约比界**高 10%**，而有限 SNR 行为（Remark 1 / Eq.22）解释了全部差距；像素条纹 SNR $\rho$ 约在 0.8 到 6 之间。逐像素取 $\rho_i=\mathcal{I}_\phi^{1/2}$ 代入 $V(\rho_i)$ 并按同样像素权重平均，在三个场景中都把实测误差复现到 **0.1% 以内**（尽管 Eq.22 只在常量噪声下精确）。
  - **排除截断因素**：去掉天花板与地板（不裁剪）并不能弥合差距 ⇒ 差距不是被裁剪样本造成的。
  - **常噪声交叉验证**：常量高斯噪声、无裁剪、$2\times10^6$ 个随机相位下，实测/界的标准差比在逐样本 SNR $B/\sigma$ = 3.3 / 6.7 / 16.7 / 83 时分别为 **1.038 / 1.008 / 1.001 / 1.000**，与 $\rho\sqrt{V(\rho)}$ 三位小数吻合 ⇒ 估计量随 SNR 增长趋于达到界。
  - **数值示例**：$\Delta=1$ DN、$N=3$、$B=60$ DN ⇒ 地板约一个条纹周期的 **0.06%**。
- **设计规则（由 Eq.19 直接给出）**：
  - **曝光**：更多投影光或曝光使 $B$ 按比例上升，读出噪声主导时期界按 $1/B^2$ 下降，shot noise 主导后按 $1/B$ 下降（因 $\bar\sigma^2\approx gC$ 也随曝光增长）；一旦最亮样本接近 $I_{\max}$，$\kappa$ 下降、趋势反转 ⇒ **最佳曝光由最亮像素而非平均像素决定**。
  - **位深**：量化受限时期的地板按 $\Delta$ 缩放 ⇒ **多一位比特使相位标准差减半**；传感器噪声主导后 $\Delta^2/12$ 不再有帮助。
  - **光泽面**：无条纹的界面反射在量化受限时无害；否则当 $gC$ 与 $\sigma_r^2$ 可比时通过 shot noise 损失信息，饱和附近通过 $\kappa$ 损失 ⇒ **镜面高光的危害主要来自其亮度**。
  - **步数**：其他条件不变时，Eq.(18) 的界与量化地板都按 $1/N$ 下降。

## 局限性
- **测试只是仿真**，且与界共享同一观测模型 ⇒ 只验证了推导及其近似，**模型本身需要台架实测**验证。
- **界面反射被建模为无条纹**；当投影仪自身的界面反射到达相机时，界面反射**携带条纹**，Proposition 2 不再适用（论文给出推广到第二个余弦项的做法）。
- **未建模全局光照**：interreflection 与次表面散射引入的是**偏差**而非噪声，超出方差界范围。
- **闭式近似**：Eq.(13) 与 Eq.(18) 用各样本方差的平均值替代逐样本方差，并把 $\kappa$ 也作用到方差项上；界假定 $C$ 与 $B$ 已知；Fisher 信息计算把舍入当作方差 $\Delta^2/12$ 的高斯而实际是均匀分布。这些在 $gB\ll\bar\sigma^2$ 且 $B\gg\Delta$ 时误差小。
- **零端未删失**：模型只在 $I_{\max}$ 处删失，不在 0 处 ⇒ 不适用于最暗样本触及 0 的像素。
- **低 SNR**：三步估计器在该区域的实际误差高于界（Remark 1）。
- 全部结论依赖 $N\ge3$ 等间距相移与"相位误差经几何因子传递到深度"的假设。

## 实现建议与开源参考
- **OpenCV**：`cv::phaseUnwrapping`（用于多频/格雷码扩展）、`cv::findTransformECC`（不相关）；真正对应的是 `cv::Mat` 的 16 位累加器（避免 8 位量化主导）。
- **NumPy / SciPy**：`scipy.stats.norm.cdf` 与 `scipy.stats.norm.pdf` 计算 $\kappa(z)$；`scipy.special` 用于复数解调（`S`、`$K$` 的正交解调等价于 $\sum_k I_ke^{-i\delta_k}$）。
- **MATLAB**：Structured Light Toolbox 的 `graycode`/`phaseDecode`（对应 Eq.8 的反正切解调）。
- **Open3D**：不直接对应；但若要把相位→深度三角化，`open3d` 的射线求交可用于验证 $\partial d/\partial\phi$。
- **trimesh / libigl**：本文无网格处理，但若需把重建的点云三角化以评估深度误差，可用 `trimesh` 的 `pointcloud_to_mesh`/`triangle` 与 `libigl::point_mesh_squared_distance`（蒙特卡洛估计相位误差的空间分布）。
- **Poisson–Gaussian 噪声模型**：`EMVA 1288` 标准（噪声标定）；Widrow 量化理论（舍入误差均匀性与 $\Delta^2/12$）。
- **可复现建议**：按 Eq.(2)–(5) 用 8 位量化模拟 640×480 三场景，逐像素算 $z_k$、$\bar\kappa$、$\bar\sigma_{\mathrm{eff}}$，验证无噪声时 RMS 误差落在 Prop.1 的 $\Delta^2/(6NB^2)$ 的 1% 内。
- **论文**：Optics 分类（physics.optics），arXiv-issued DOI 已注册；作者单位为 Qtairo Inc.（研究实习生项目）。

## 与已有笔记的关系
- [[2026-12-03-LiRA-Bench-Lighting-Robustness.md]] — 光照鲁棒性基准，与结构光对光照/反射的敏感性直接相关。
- [[2026-11-10-Martine-MultiView-Surface-Reconstruction-Benchmark.md]] — 多视角表面重建基准。
- [[2026-11-09-HFX3D-LiDAR-Facade-Functional-Benchmark.md]] — LiDAR/立面功能基准。
- [[2026-11-26-FoundSurface-Feedforward-Ray-Based-Surface-Reconstruction.md]] — 基于射线的表面重建。
- [[2026-11-29-FirstHit-Photoconsistency-Neural-Surface-Reconstruction.md]] — 光一致性重建。
- [[2026-11-12-DepthGS-Depth-Guided-Gaussian-Splatting-Surface-Reconstruction.md]] — 深度引导重建。
- [[2026-03-12-TreeON-3D-Tree-Point-Cloud-Reconstruction.md]] — 点云重建。
- [[2026-10-16-Tessellation-Free-Geometric-Queries-Displaced-Surfaces.md]] — 无网格化几何查询。
- [[2026-12-02-SimpleTet-Tetrahedral-Mesh-NVS.md]] — 网格新视角合成。
- [[2026-12-14-Stitch-Graphs-NonLocal-Knit-Topologies.md]] — 拓扑图方法（拓扑稳定性视角与本文的"误差界"精神相通）。

## 可视化建议
- 相位误差方差的分解瀑布图：从经典 $\mathrm{Var}\ge2\sigma^2/(NB^2)$ → 加量化项 → 加信号相关方差项 → 加删失效率 $\kappa$，展示每一项贡献。
- $\kappa(z)$ 曲线图：$z$ 从负到正，$\kappa$ 从 0 升到 1，标出 $z=0$（无噪电平恰在天花板）。
- $z_k$ 空间热图（三场景）：显示哪些像素被裁剪、距天花板多远，叠加 $\sin^2(\phi+\delta_k)$ 权重说明"波峰处裁剪代价小"。
- 实测/预测比柱状图（Table 2）：无噪声三场景（比值 ≈1.00）、有噪声三场景（界 ≈0.90、有限 SNR 预测 ≈1.00），并标 Prop.2 的 0.5% 变化。
- SNR 扫描图：逐样本 SNR $B/\sigma$ = 3.3/6.7/16.7/83 的实测/界标准差比 1.038/1.008/1.001/1.000 与 $\rho\sqrt{V(\rho)}$ 理论曲线。
- 设计规则图：曝光-误差曲线（读出噪声区 $1/B^2$、shot noise 区 $1/B$、饱和区因 $\kappa$ 下降而反转），标出"由最亮像素决定最佳曝光"。
- 位深图：8/10/12/14 位下相位标准差减半的阶梯（0.06% → 0.03% → 0.015%）。
- 三个仿真场景的相位图与 RMS 误差图（背景平面、凸起方块、球体；含/不含界面反射）。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-10-23（v1, Fri, 23 Oct 2026 12:49:02 UTC）。任务给定的 2026-12-18 与 arXiv abs 页不符，已按实际提交日期修正为 2026-10-23。*
