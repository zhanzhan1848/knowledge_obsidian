---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 体积数据处理, 傅里叶变换, 图像配准, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.34025
---

# Accurate 3D Affine Transformations via Fourier-Domain Operations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Accurate 3D Affine Transformations via Fourier-Domain Operations |
| **作者** | Rahel M. Koch, Wenyi Li, Georg Gläser, Rainer Heintzmann（Friedrich Schiller University Jena / Abbe Center of Photonics / Max Planck School of Photonics / Leibniz-IPHT Jena；G. Gläser 另属 IMMS Institut für Mikroelektronik- und Mechatronik-Systeme, Ilmenau） |
| **发表** | arXiv 预印本，v1 于 2026-12-18 提交（eess.IV）；License: CC BY 4.0 |
| **链接** | [原文](https://arxiv.org/abs/2612.34025) |
| **DOI** | N/A（arXiv 未在 abs 页列出 DOI） |
| **代码** | https://github.com/RainerHeintzmann/AffineTransformsFT.jl（Julia 实现，公开） |

**arXiv ID**: 2612.34025v1
**Categories**: eess.IV (主)

---

## 核心贡献

> 把任意 3D 仿射变换（旋转/剪切/缩放/平移）分解为 **4 个剪切 + 1 个缩放 + 1 个平移**，全部在傅里叶域用相位因子与一维 FFT 交错实现（仅需 1 次前向 + 1 次逆向 3D FFT），从而获得**理想 sinc 插值**；并提出 **unwrapping** 替代大尺寸 zero-padding，使计算量与变换幅度无关。

1. **通用 3D 仿射的六算子分解**：$\mathbf{R} = \mathbf{M}_5\mathbf{M}_4\mathbf{M}_3\mathbf{M}_2\mathbf{M}_1$（4 shear + 1 三轴 scaling），9 个参数 $s_1\dots s_9$ 有闭式解。
2. **两种缩放策略**：Fourier scaling（频谱裁剪/零填充，快但缩放因子须离散可达）与 chirp-z transform（任意缩放因子，准但慢约 4 倍）。
3. **Unwrapping 过程**：利用 DFT 周期性「故意利用」wrap-around 而非预防它——通过逆变换检测越界体素并按 floor 修正，把每个体素移回真实位置，从而**免去大 padding**。
4. **Julia 实现开源**（AffineTransformsFT.jl），两种变体均已实现。

---

## 技术方案

### 核心思想

常规仿射变换需要空间域重采样（linear / B-spline / Lanczos），每一步都会平滑信号并改变频谱，连续变换会累积模糊，对接近分辨率极限的结构（细细胞丝、神经突、小血管、植物根）尤其致命。而理想 sinc 插值是唯一能从采样精确重建带限信号的方案，但 sinc 核支撑无限、计算昂贵。

本文的做法：利用 **Fourier shift theorem**（空间域平移 = 频域乘相位因子）与 **Fourier scaling theorem**（空间域缩放 = 频域反向缩放）把整个仿射搬到频域。由于 3D FFT 本身由一串 1D FFT 串联而成，每个 shear 的相位因子可以**插在对应的那一次 1D FFT 之后**施加，从而整个变换只需一次前向和一次逆向 3D FFT，无需额外变换。平移被特意安排在第 2 个 shear 与 scaling 之间施加（此时数据已在完整 3D 频域），以省掉额外的 FFT 次数；代价是平移向量必须**预补偿**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **矩阵分解** | $\mathbf{R}=\mathbf{M}_5\mathbf{M}_4\mathbf{M}_3\mathbf{M}_2\mathbf{M}_1$，其中 $\mathbf{M}_1$（x-shear）、$\mathbf{M}_2$（y-shear）、$\mathbf{M}_4$（x←y shear）、$\mathbf{M}_5$（z-shear）均为单位对角三角阵，$\mathbf{M}_3=\mathrm{diag}(s_4,s_5,s_6)$ 为三轴缩放；每个 shear 只改变一个坐标 |
| **剪切参数闭式解** | $s_4=r_{11}$，$s_3=(r_{23}r_{11}-r_{13}r_{21})/(r_{22}r_{11}-r_{12}r_{21})$，$s_1=r_{12}/r_{11}$，$s_5=r_{22}-r_{12}r_{21}/r_{11}$，$s_2=r_{13}/r_{11}$，$s_9=(r_{32}r_{11}-r_{12}r_{31})/(r_{22}r_{11}-r_{12}r_{21})$，$s_7=r_{21}/r_{11}$，$s_8=r_{31}/r_{11}-(r_{21}/r_{11})s_9$，$s_6=r_{33}-(r_{23}-r_{13}r_{21}/r_{11})s_9-r_{13}r_{31}/r_{11}$ |
| **Shear 的频域实现** | 每个 shear 在对应轴做完 1D FFT 后乘一个坐标相关的相位因子。例如 x-shear（$x'=x+s_1y+s_2z$）乘 $\gamma_1(\xi_x,y,z)=e^{-2\pi i\xi_x(s_1y+s_2z)}$；y-shear 乘 $\gamma_2(\xi_x,\xi_y,z)=e^{-2\pi i\xi_y s_3 z}$；逆向路径上 $\gamma_4(x,\xi_y,\xi_z)=e^{-2\pi i\xi_y s_7 x}$，$\gamma_5(x,y,\xi_z)=e^{-2\pi i\xi_z(s_8x+s_9y)}$ |
| **平移预补偿** | 数学上平移在 $\mathbf{R}$ 之后，但实现上提前到 scaling 之前，因此需解 $\tilde{\mathbf{T}}=\mathbf{M}_3^{-1}\mathbf{M}_4^{-1}\mathbf{M}_5^{-1}\mathbf{T}$，分量形式：$\tilde t_1=t_1/s_4$，$\tilde t_2=(t_2-s_7t_1)/s_5$，$\tilde t_3=(t_3-s_8t_1-s_9t_2)/s_6$；相位因子 $\gamma_{\tilde{\mathbf{T}}}=e^{-2\pi i(\xi_x\tilde t_1+\xi_y\tilde t_2+\xi_z\tilde t_3)}$ |
| **Scaling 方案 A：Fourier scaling** | 依 Fourier scaling theorem，缩放因子 $s_i<1$ 时频域范围需从 $\lvert\xi\rvert\le s_i\xi_{\max}$ **裁剪**（超出的高频不可恢复，该部分不可逆）；$s_i>1$ 时需**零填充**到 $s_i\xi_{\max}$；负因子额外反转对应频率轴但保持 Fourier 中心；缩放因子与数组尺寸乘积非整数时会有离散化误差（大数组小、小数组大） |
| **Scaling 方案 B：Chirp-z transform** | 把缩放直接并入逆变换核：$x'_k=\sum_{n=0}^{N-1}\hat x_n e^{i2\pi skn/N}$，令 $z=e^{i2\pi s/N}$，用 Bluestein 卷积形式 $X_k=z^{k^2/2}\sum_n x_n z^{n^2/2} z^{-(k-n)^2/2}$ 计算；不需要显式裁剪/零填充频谱，支持任意缩放因子；代价是 CZT **不会自动丢弃**超出输出 Nyquist 的频率分量，会混叠，因此需先做低通滤波把中心频率区域外的系数置零 |
| **强度保持选项** | 每个 shear 矩阵行列式为 1，故 $\det(\mathbf{R})=\det(\mathbf{M}_3)=s_4s_5s_6$。默认保持**局部**强度（voxel 值不变，总强度增长 $|\det|$）；可选归一化除以 $|s_4s_5s_6|$ 以**守恒总强度**（适用于光子计数、质量、概率密度） |
| **Initial permutations** | 三个空间轴的排列顺序决定分解结果，尤其决定缩放因子，从而决定频域裁剪掉多少高频。论文**遍历全部 6 种排列**，选保留频域信息最多者，度量 $\mathrm{info}=\prod_{i=4}^{6}\min\{\lvert s_i\rvert,1\}$ |
| **Wrap-around 处理 A：Initial zero-padding** | 追踪输入体 8 个角点穿过整个变换序列，取各维最大坐标确定 bounding box 并据此 padding；成本随变换幅度增长（FFT 成本 $\mathcal{O}(N\log N)$） |
| **Wrap-around 处理 B：Unwrapping（本文新方法）** | 关键洞察：wrap-around 只改变体素位置，**强度值仍正确**；且 wrapped 与 true 坐标之间是一一对应。对每个逆变换步，把所有体素坐标施加逆变换，检查是否落在有效域外，落在外则按 $\lfloor\cdot\rfloor$ 求出 wrap 次数并平移回去；中间步的修正量必须**传播**到后续所有变换。逆变换步序为 $\mathbf{M}_5 \to \mathbf{M}_4 \to \tilde{\mathbf{T}} \to \mathbf{M}_2 \to \mathbf{M}_1$（与执行顺序相反） |
| **Unwrapping 边界伪影修正** | unwrapping 逐体素判定位置，边缘呈**阶梯状**而非插值平滑；且 DFT 周期边界会把一侧图像接到另一侧，产生边界伪影。只需在变换前加**一像素宽的零边框**即可隔开两侧、消除伪影，每维仅多 2 个体素，开销可忽略 |
| **可扩展性** | shear 的相位因子若改为**非线性**坐标依赖，即可扩展到 warp 变形；数据全程经过完整 3D 频域，因此 low-pass / band-pass / deconvolution 滤波、空间变化卷积、空间变化 shear/zoom 都几乎零成本；投影可由 Fourier slice theorem 从频谱中心切片得到（可跳过投影轴的逆变换） |

---

## 公式

```math
// --- 仿射变换与齐次坐标 ---
\vec{x}\,^{\prime}=\mathbf{R}\vec{x}+\mathbf{T},
\qquad
\mathbf{R}\in\mathbb{R}^{n\times n},\quad \mathbf{T}\in\mathbb{R}^{n}

\begin{pmatrix}x^{\prime}\\y^{\prime}\\z^{\prime}\\1\end{pmatrix}
=
\begin{pmatrix}r_{11}&r_{12}&r_{13}&t_{x}\\
r_{21}&r_{22}&r_{23}&t_{y}\\
r_{31}&r_{32}&r_{33}&t_{z}\\0&0&0&1\end{pmatrix}
\begin{pmatrix}x\\y\\z\\1\end{pmatrix}

// --- Fourier shift theorem ---
f'(x)=f(x-t)
\;\Rightarrow\;
\mathcal{F}\{f'\}(\xi)=e^{-2\pi i\xi t}\,\mathcal{F}\{f\}(\xi)

// --- Fourier scaling theorem（式 (2)）---
f'(x)=f(sx),\; s\neq 0
\;\Rightarrow\;
\mathcal{F}\{f'\}(\xi)=\frac{1}{\lvert s\rvert}\,\mathcal{F}\{f\}\!\left(\frac{\xi}{s}\right)

// --- 反射（式 (3)）---
f'(x)=f(-x)
\;\Rightarrow\;
\mathcal{F}\{f'\}(\xi)=\mathcal{F}\{f\}(-\xi)

// --- Chirp-z transform（式 (4)、(5)、(6)）---
X_{k}=\sum_{n=0}^{N-1}x_{n}z^{kn},\qquad k=0,\dots,K-1

z^{nk}=z^{k^2/2}\,z^{n^2/2}\,z^{-(k-n)^2/2}
\;\Rightarrow\;
X_{k}=z^{\frac{k^{2}}{2}}\sum_{n=0}^{N-1}x_{n}z^{\frac{n^{2}}{2}}z^{-\frac{(k-n)^{2}}{2}}

\begin{split}a_{n}&=x_{n}z^{\frac{n^{2}}{2}},\qquad n=0,\dots,N-1\\
b_{k-n}&=z^{-\frac{(k-n)^{2}}{2}},\qquad m=-N+1,\dots,K-1\end{split}

a*b=\mathcal{F}^{-1}\{\mathcal{F}\{a\}\cdot\mathcal{F}\{b\}\}
```

```math
// --- 六算子分解（式 (7)）---
\mathbf{R}=\mathbf{M}_{5}\mathbf{M}_{4}\mathbf{M}_{3}\mathbf{M}_{2}\mathbf{M}_{1}

\mathbf{M}_{1}=\begin{pmatrix}1&s_{1}&s_{2}\\0&1&0\\0&0&1\end{pmatrix},\quad
\mathbf{M}_{2}=\begin{pmatrix}1&0&0\\0&1&s_{3}\\0&0&1\end{pmatrix},\quad
\mathbf{M}_{4}=\begin{pmatrix}1&0&0\\s_{7}&1&0\\0&0&1\end{pmatrix},\quad
\mathbf{M}_{5}=\begin{pmatrix}1&0&0\\0&1&0\\s_{8}&s_{9}&1\end{pmatrix},\quad
\mathbf{M}_{3}=\begin{pmatrix}s_{4}&0&0\\0&s_{5}&0\\0&0&s_{6}\end{pmatrix}

// --- 分解参数闭式解 ---
\begin{aligned}
s_{4}&=r_{11}, &
s_{3}&=\frac{r_{23}r_{11}-r_{13}r_{21}}{r_{22}r_{11}-r_{12}r_{21}}, &
s_{1}&=\frac{r_{12}}{r_{11}},\\
s_{5}&=r_{22}-\frac{r_{12}r_{21}}{r_{11}}, &
s_{2}&=\frac{r_{13}}{r_{11}}, &
s_{9}&=\frac{r_{32}r_{11}-r_{12}r_{31}}{r_{22}r_{11}-r_{12}r_{21}},\\
s_{7}&=\frac{r_{21}}{r_{11}}, &
s_{8}&=\frac{r_{31}}{r_{11}}-\frac{r_{21}}{r_{11}}s_{9}, &
s_{6}&=r_{33}-\left(r_{23}-\frac{r_{13}r_{21}}{r_{11}}\right)s_{9}-\frac{r_{13}r_{31}}{r_{11}}.
\end{aligned}

// --- 逆序乘积展开（附录 B）---
\vec{x}\,^{\prime}=\mathbf{M}_{5}\mathbf{M}_{4}\mathbf{M}_{3}\left[\mathbf{M}_{2}\mathbf{M}_{1}\vec{x}+\tilde{\mathbf{T}}\right],
\qquad
\tilde{\mathbf{T}}=\mathbf{M}_{3}^{-1}\mathbf{M}_{4}^{-1}\mathbf{M}_{5}^{-1}\mathbf{T}
```

```math
// --- 平移预补偿 ---
\tilde{t}_{1}=\frac{t_{1}}{s_{4}},\qquad
\tilde{t}_{2}=\frac{t_{2}-s_{7}t_{1}}{s_{5}},\qquad
\tilde{t}_{3}=\frac{t_{3}-s_{8}t_{1}-s_{9}t_{2}}{s_{6}}

\gamma_{\tilde{\mathbf{T}}}(\xi_{x},\xi_{y},\xi_{z})
=e^{-2\pi i(\xi_{x}\tilde{t}_{1}+\xi_{y}\tilde{t}_{2}+\xi_{z}\tilde{t}_{3})}

// --- Shear 相位因子 ---
x'=x+s_{1}y+s_{2}z
\;\Rightarrow\;
\gamma_{1}(\xi_{x},y,z)=e^{-2\pi i\xi_{x}(s_{1}y+s_{2}z)}

y'=y+s_{3}z
\;\Rightarrow\;
\gamma_{2}(\xi_{x},\xi_{y},z)=e^{-2\pi i\xi_{y}s_{3}z}

\gamma_{4}(x,\xi_{y},\xi_{z})=e^{-2\pi i\xi_{y}s_{7}x}
\qquad
\gamma_{5}(x,y,\xi_{z})=e^{-2\pi i\xi_{z}(s_{8}x+s_{9}y)}
```

```math
// --- Fourier scaling 的频域范围 ---
\mathcal{F}\{f(x/s_{i})\}(\xi)=\lvert s_{i}\rvert\,\mathcal{F}\{f(x)\}(s_{i}\xi),
\qquad s_{i}\in\{4,5,6\}
// s_i < 1  -> 保留 |xi| <= s_i * xi_max（裁剪，高频丢弃，不可逆）
// s_i > 1  -> 需零填充到 s_i * xi_max

// --- Chirp-z 版缩放（式 (9) 连续形式 + 离散形式）---
f(x)=\int_{-\infty}^{\infty}\hat{f}(\xi)e^{i2\pi\xi x}\,\mathrm{d}\xi
\;\Rightarrow\;
f'(x)=f(sx)=\int_{-\infty}^{\infty}\hat{f}(\xi)e^{i2\pi\xi s x}\,\mathrm{d}\xi

x_{k}^{\prime}=\sum_{n=0}^{N-1}\hat{x}_{n}e^{i2\pi skn/N},\qquad k=0,\dots,K-1

z=e^{i2\pi s/N}
\qquad
x_{k}^{\prime}=\sum_{n=0}^{N-1}\hat{x}_{n}z^{kn}
=\sum_{n=0}^{N-1}\hat{x}_{n}z^{\frac{n^{2}}{2}}z^{-\frac{(k-n)^{2}}{2}}
```

```math
// --- 强度守恒（式 (10)）---
\det(\mathbf{A}\mathbf{B})=\det(\mathbf{A})\det(\mathbf{B}),
\qquad
\det(\mathbf{R})=\det(\mathbf{M}_{3})=s_{4}s_{5}s_{6}

// --- 排列选择的信息度量 ---
\mathrm{info}=\prod_{i=4}^{6}\min\left\{\lvert s_{i}\rvert,1\right\}
// |s_i| < 1 的轴会裁掉高频；|s_i| >= 1 的轴不贡献裁剪

// --- Unwrapping：修正公式 ---
\mathbf{M}_{5}^{-1}\vec{x}=\begin{pmatrix}x\\y\\z-s_{8}x-s_{9}y\end{pmatrix}
\quad\Rightarrow\quad
z_{\mathrm{inv}}=z-s_{8}x-s_{9}y

m=-\left\lfloor\frac{z_{\mathrm{inv}}-z_{\min}}{N_{z}}\right\rfloor,
\qquad
z^{\mathrm{uw}}=z+mN_{z}
```

```math
// --- 误差度量 ---
\mathrm{RMSE}=\sqrt{\frac{1}{\lvert\Omega\rvert}\sum_{\vec{x}\in\Omega}\left|f(\vec{x})-g(\vec{x})\right|^{2}},
\qquad
\mathrm{RMSE}_{\%}=100\,\mathrm{RMSE}/I_{\mathrm{sig}}

\mathrm{PSNR}=20\log_{10}\!\left(\frac{\max_{\vec{x}\in\Omega}\lvert f(\vec{x})\rvert}{\mathrm{RMSE}}\right)\,\mathrm{dB}
```

---

## 代码片段

```julia
# 论文的 Julia 实现已公开：https://github.com/RainerHeintzmann/AffineTransformsFT.jl
# 以下为依据论文 §III 重建的核心流程伪代码（非官方逐行代码）

# --- 1. 矩阵分解（§III-A）---
function decompose(R::Matrix{Float64})
    s1 = R[1,2] / R[1,1]
    s2 = R[1,3] / R[1,1]
    s4 = R[1,1]
    s7 = R[2,1] / R[1,1]
    s5 = R[2,2] - R[1,2]*R[2,1]/R[1,1]
    s9 = (R[3,2]*R[1,1] - R[1,2]*R[3,1]) / (R[2,2]*R[1,1] - R[1,2]*R[2,1])
    s3 = (R[2,3]*R[1,1] - R[1,3]*R[2,1]) / (R[2,2]*R[1,1] - R[1,2]*R[2,1])
    s8 = R[3,1]/R[1,1] - (R[2,1]/R[1,1]) * s9
    s6 = R[3,3] - (R[2,3] - R[1,3]*R[2,1]/R[1,1])*s9 - R[1,3]*R[3,1]/R[1,1]
    return (s1,s2,s3,s4,s5,s6,s7,s8,s9)
end

# --- 2. 平移预补偿（§III-D）---
T_tilde1 = T[1] / s4
T_tilde2 = (T[2] - s7*T[1]) / s5
T_tilde3 = (T[3] - s8*T[1] - s9*T[2]) / s6

# --- 3. 前向：1D FFT 与 shear 相位因子交错（§III-C）---
X = fft(vol, 3)                         # forward pass along x
X .*= exp.(-2im*pi*xi_x .* (s1 .* y .+ s2 .* z))   # gamma_1 (x-shear)
X = fft(X, 2)
X .*= exp.(-2im*pi*xi_y .* s3 .* z)                # gamma_2 (y-shear)
X = fft(X, 1)
X .*= exp.(-2im*pi*(xi_x*T_tilde1 .+ xi_y*T_tilde2 .+ xi_z*T_tilde3))  # 平移（完整 3D 频域）

# --- 4. 缩放（§III-E）---
# 方案 A：Fourier scaling —— 裁剪/零填充频谱
spectrum = crop_or_zero_pad(spectrum, s4, s5, s6)
spectrum .*= abs(s4*s5*s6)                       # 幅度因子
# 方案 B：CZT —— 把缩放并入逆变换核
#   x'_k = sum_n hat_x_n * exp(i2pi*s*k*n/N)，用 Bluestein 卷积 + FFT 实现

# --- 5. 逆向：剩余 shear + 逆 1D FFT（顺序不与前向相反）---
Y = ifft(X, 1)
Y .*= exp.(-2im*pi*xi_y .* s7 .* x)              # gamma_4
Y = ifft(Y, 2)
Y .*= exp.(-2im*pi*xi_z .* (s8 .* x .+ s9 .* y)) # gamma_5
Y = ifft(Y, 3)

# --- 6. Unwrapping（§III-G2）：逆序逐步修正 ---
# 对每个逆变换步 M5 -> M4 -> T~ -> M2 -> M1：
#   z_inv = z - s8*x - s9*y
#   m = -floor((z_inv - z_min) / Nz)
#   z_uw  = z + m*Nz
#   再把该修正量传播到后续所有变换
```

---

## 实验结论

- **数据集 / 测试数据**:
  - **实验 1（padding vs unwrapping）**：随机 Float32 的 **128×128×128** 体数据；设所有缩放系数为 1，六个 shear 参数同步变化 $s\in\{0,0.1,\dots,1.0\}$，即 $\vec{s}=(s,s,s,1,1,1,s,s,s)$。
  - **实验 2（缩放精度 vs 速度）**：Pflugfelder & Scharr 提供的 **MRI 植物根体数据 273×273×15**；绕 z 轴分 **32 步**、每步 **11.25°**（$360°/32$）旋转，末态应与原体积重合；对比两种 padded size：**273×273×15**（容纳每步旋转的最小尺寸）与 **312×306×15**。
  - 定性实验使用 TestImages.jl 的 Kodak lighthouse 测试图（3D 数组，通道置于 x 轴）。

- **基线**:
  - **CZT Pflugfelder & Scharr [9]**（Python 实现，仅 2D，逐 slice 施加；本文方法对整个体积旋转）。
  - **Fourier scaling**（本文变体 A）。
  - **CZT + lowpass**（本文变体 B 加低通滤波）。
  - 零填充 vs unwrapping 两种 wrap-around 处理方式。

- **结果**:
  - **Padding vs Unwrapping（Fig. 4）**：**unwrapping 的运行时间几乎与变换幅度无关**。s=0 时 unwrapping 略慢（62.14 ms vs 58.69 ms，因需逐坐标检查 wrap）；s=1 时 zero-padding 达 **13,502.85 ms（13.5 s）**，而 unwrapping 维持约 **60–73 ms** → **加速超过 200×**。内存：s=1 时 zero-padding 需 **16.24 GB**，unwrapping 仅 **1.26 GB** → 内存降低 **超过 92%**。（benchmark 为 10 次运行中位数，BenchmarkTools.jl，排除编译时间）
  - **边界行为（Fig. 5）**：unwrapping 无边框时边缘呈**像素级阶梯**且因周期边界连接出现边界伪影；zero-padding 得到平滑的插值边缘；**unwrapping + 一像素零边框**即可得到与 zero-padding 相当的光滑边缘且消除伪影（每维仅增 2 体素）。
  - **缩放精度对比（Table I，273×273×15 padded）**：
    - CZT Pflugfelder & Scharr：RMSE **1.479%**、PSNR 55.527 dB、单步 **321.2 ms**、总计 **10.08 s**。
    - CZT（本文）：RMSE **1.519%**、PSNR 55.293 dB、单步 123.7 ms、总计 4.78 s（比 P&S 快约 2×，精度相当）。
    - CZT + lowpass：RMSE **1.197%**、PSNR 57.364 dB、单步 125.7 ms、总计 4.80 s（低通滤波带来几乎零成本的显著精度提升）。
    - Fourier scaling：RMSE **8.493%**、PSNR 40.342 dB、单步 **29.6 ms**、总计 **1.27 s**（最快，但此 padding size 下精度差——原因是 Fourier scaling 只能实现离散缩放因子）。
  - **优化 padding size 后（Table I，312×306×15 padded）**：
    - CZT P&S：RMSE 1.515%、PSNR 55.317 dB、单步 910.2 ms、总计 28.72 s。
    - CZT + lowpass：RMSE **1.197%**、PSNR **57.207 dB**、单步 193.0 ms、总计 5.77 s。
    - **Fourier scaling：RMSE 1.219%、PSNR 57.365 dB、单步 25.9 ms、总计 1.16 s —— 精度与速度双最优**（该 padding size 下缩放因子与数组尺寸的乘积接近整数）。
  - **Fig. 7（MIP 差分图）**：Fourier scaling 在 padding 尺寸不佳时会在根部产生成对的正负差分（随离旋转轴距离增大而加剧），证实误差来自**缩放因子取整导致的累积位移**。
  - **环境**：Apple M5 Pro（15 CPU 核）、macOS 26.6、Julia 1.13.1、FFTW.jl 1.10.0、**Float32** 精度；所有 runtime 为 CPU 单线程。

---

## 局限性

论文第 V 节「Conclusion and Outlook」及正文中明确指出：

1. **Unwrapping 仅适用于没有体积内容丢失的变换**：若缩放（如 CZT 且缩放因子 > 1）把部分体素映射到定义域外，丢失的信息无法通过 unwrapping 恢复，结果会出现空洞。
2. **Unwrapping 的边缘伪影**：逐体素判定导致边缘呈阶梯状；DFT 周期边界会把图像一侧接到另一侧。缓解手段是变换前加一像素零边框（但仍非真正的插值平滑边缘）。
3. **Fourier scaling 的缩放因子离散性**：当缩放因子与数组尺寸乘积非整数时实现精度下降；误差在连续多步变换中累积（Fig. 7）。必须**针对具体变换和数据尺寸挑选合适的 padded size**（作者逐一验证了 6 种轴排列与多种 padded size），这削弱了「零配置」的通用性。
4. **CZT 慢约 4 倍**于 Fourier scaling，且需要额外低通滤波防止混叠。
5. **sinc 插值只适用于带限信号**：作者以「双通道荧光数据的 2D 联合强度直方图正交化」为例——直方图按定义不是带限的，其仿射变换会出现伪影（如**表观负值**）。
6. **作者承认的开放问题**：哪些变换类别能用此框架实现、哪些需要额外计算量，尚待详细研究；非线性 warp 变换、空间变化滤波/卷积等扩展方向只是提出构想。

---

## 相关工作

- [[Lawton 1992 Fourier-based affine transformation]] — 多维傅里叶+仿射框架的起点，扩展了 Bluestein chirp 算法
- [[Tong & Cox]] — 把 chirp-z 方法用于 2D/3D NMR 图像旋转
- [[Li et al. 2018 chirp-z resampling framework]] — 通用高频域重采样框架（chirp-z 缩放 + Fourier shift 平移 + windowing/padding）；本文直接继承并扩展其 scaled-rotation shear 分解思路
- [[Pei & Hsiao]] — 2D 通用仿射，3 shear + 1 scaling，scaling 用其称为 MIDFT 的 chirp-z
- [[Pflugfelder & Scharr 2020]] — 基于 SVD + chirp-z 的任意维通用仿射框架，含 2D Python 代码；本文指出其**对称性假设在 3D 不成立**并给出反例（附录 A）
- [[Unser et al. 1991 shear-based rotation factorization]] — 3D 旋转的 shear 分解原理
- [[Bluestein chirp algorithm]] — chirp-z 的卷积化实现
- [[FFTW]] — 高性能 FFT 库
- [[TestImages.jl / Kodak Lossless True Color Image Suite]] — 定性测试图
- 领域内相关：[[Sinc 插值]]、[[Fourier shift theorem]]、[[Fourier scaling theorem]]、[[Volume registration / 医学图像配准]]

---

## 实现建议

- **实现难度**: **中**。数学推导密集但实现直接：FFT + 复数乘法为主。真正的难点是 (a) 6 算子分解与平移预补偿的符号正确性，(b) unwrapping 的逐步逆变换 + 修正量传播，(c) 频域 padding/crop 与轴排列的边界处理。
- **预期性能**:
  - 单次 128³ Float32 变换（含 unwrapping）：约 **60–73 ms**，与变换幅度无关；zero-padding 方案在强 shear 下达 13.5 s（**200× 差距**）。
  - 内存：1.26 GB vs 16.24 GB（**降 92%**）。
  - 精度：CZT + lowpass 达 **RMSE 1.197% / PSNR 57.2–57.4 dB**；Fourier scaling 在选好 padded size 时达 **1.219% / 57.365 dB** 且快 **~4×**（25.9 ms vs 193.0 ms / 步）。
- **适用场景**:
  - **体渲染 / 科学可视化中的体数据重采样**：多视图生成、配准后融合、体数据 oblique slice / 旋转切片。
  - 需要**可逆性**与**无累积模糊**的迭代变换（每步都是理想 sinc 重采样）。
  - 3D Gaussian / 神经场训练中需要在体素网格间做精确仿射的场景。
  - **不适合**：非带限数据（直方图、稀疏标签图）；需要实时（<10 ms）的场景；缩放因子任意且要求高精度时用 CZT 路线（约 4× 慢）。
- **落地建议**：
  1. **默认组合**：优先 Fourier scaling + 遍历 6 种轴排列 + 搜索「使 $\prod\min\{|s_i|,1\}$ 最大且缩放因子与尺寸乘积接近整数」的 padded size；若精度仍不够，切换 CZT + lowpass（低通代价仅约 0.3 ms/步，却把 RMSE 从 1.519% 降到 1.197%）。
  2. **务必开 unwrapping**：先加一像素零边框消除周期边界伪影，再用 unwrapping 替代大 padding；这是本文最大的工程收益（200× 加速 + 92% 省内存）。
  3. **平移不要放到最后**：放在第 2 个 shear 之后、scaling 之前可省下 FFT 次数，务必记得做预补偿 $\tilde{\mathbf{T}}=\mathbf{M}_3^{-1}\mathbf{M}_4^{-1}\mathbf{M}_5^{-1}\mathbf{T}$。
  4. **强度语义要显式选择**：默认保局部强度（总强度按 $|\det \mathbf{R}|$ 增长）；若数据是概率/质量/光子计数，额外除以 $|s_4s_5s_6|$。
  5. **扩展方向**：把 shear 相位因子改为非线性坐标依赖即可支持 warp；数据全程在 3D 频域，低通/带通/反卷积滤波与空间变化卷积几乎零成本；投影可用 Fourier slice theorem 从频谱中心切片直接取出。
