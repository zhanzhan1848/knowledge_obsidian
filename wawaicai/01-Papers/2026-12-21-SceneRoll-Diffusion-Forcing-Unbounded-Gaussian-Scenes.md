---
title: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing
arxiv: 2612.29054
date: 2026-12-17
tags: [几何处理, 几何, 扩散模型, 3D高斯场景生成, Diffusion Forcing, TRELLIS结构化潜变量, 波前采样器, 无界场景]
source: arxiv
---

# Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing

## 一句话总结
SceneRoll 把 **Diffusion Forcing** 扩展到密集体素画布上的 3D 高斯场景——给每个 token 独立的噪声级别，使窗口重叠区**保持部分噪声**、在场景增长过程中仍可被修正——并配套提出**波前采样器（wavefront sampler）**（沿反对角线滚动、每窗口恒定成本）与**Wavefront Forcing**（用采样器的噪声图训练去噪器），实现单一模型同时支持无条件生成、场景补全与场景扩展，且扩展时随距离的漂移几乎为零。

## 问题定义
3DGS 成为游戏、VR、具身智能中大环境的流行表示，生成模型也已能合成 3D 高斯场景，但**现有模型都在固定大小的体积上工作**，更大场景靠把模型应用到**重叠窗口**上获得。

用窗口方式生成无界场景面临的核心矛盾：
- **逐窗口自回归/外绘**（outpainting / autoregressive token prediction）：可以无限扩展，但**已生成内容被固定**——它无法适应后续窗口，其错误会传播到后续。实践中自回归生成的质量随离首个窗口的距离退化；外绘场景的外观逐渐偏离首个窗口。
- **所有窗口联合去噪**（MultiDiffusion 式）：重叠窗口保持一致，但**场景范围必须预先固定**，且每个去噪步都处理整个场景。

论文的目标：用一个只操作固定尺寸窗口的扩散模型，生成**任意尺度**的 3D 高斯场景，且**首个窗口的质量能维持在任意距离之外**。

## 核心方法

### 3.1 预备
**Diffusion Forcing (DF)**：给每个 token 独立的噪声级别 $\ell_{\bm u}\in[0,1]$（0 = 干净，1 = 纯高斯噪声）。干净 token 加噪为
$$\bm{x}_{\bm u}=\sqrt{\bar\alpha(\ell_{\bm u})}\,\bm{x}^0_{\bm u}+\sqrt{1-\bar\alpha(\ell_{\bm u})}\,\bm\epsilon_{\bm u},\qquad \bm\epsilon_{\bm u}\sim\mathcal{N}(\bm{0},\bm{I})$$
$\bar\alpha$ 用 **cosine schedule**。噪声级别**充当掩码**：$\ell=0$ 的 token 对去噪器完全可见，$\ell=1$ 不携带信息，中间级别传递部分信息。以独立级别训练的 DF 去噪器因此可以条件于任意 token 子集。给定时为**干净上下文（fixed）**的 token 停在 $\ell=0$，永不更新。

**结构化潜变量**：**TRELLIS** 把形状表示为体素网格中 $M$ 个占据表面体素上的潜变量 $\bm{z}=\{(\bm{p}_i,\bm{z}_i)\}$，冻结编码器 $\mathcal{E}$ 把 DINOv2 的多视图渲染特征平均到这些体素，冻结解码器 $\mathcal{D}$ 把潜变量映射为 3D 高斯。沿用 WorldGrow，每栋房屋切成规则的 **4 m tile**，从房屋网格裁剪、缩放到单位立方、用不变的 TRELLIS 编码器编码。

### 3.2 密集画布上的 Diffusion Forcing
**密集潜变量画布（Dense Latent Canvas）**
TRELLIS 与 WorldGrow 是**两阶段**：先生成稀疏占据，再生成占据体素的特征。这种解耦**恰恰阻止了后续窗口修正前面窗口的几何**。SceneRoll 改为：每个体素存储潜变量通道（空体素置零）**加上一个占据通道**（占据 +1、空 -1）。于是**几何与外观联合去噪**，在体素完成前都可被修正。窗口是画布的一个裁剪，相邻窗口**偏移半个 tile**。为让 full attention 可行，把小的立方体素块打包成 token。

**逐 token 噪声级别**
视频 DF 给每帧一个级别，这里**给每个体素块一个**（因为补全与扩展可作用于窗口的任意部分）。**噪声级别图即定义任务**：
- 常数图 → 从零生成窗口
- 已知 token 处为 0 的图 → 补全
- §3.3 的图 → 扩展场景

**去噪器**
$\bm{f}_\theta$ 是 **DiT**，full attention + **3D rotary position embeddings**，在窗口的 token 上运算。输入：加噪 token、体素噪声级别（额外输入通道）、**tile phase** $\bm\phi$（每个 token 在其 tile 内的位置——因为窗口偏移半个 tile 而 TRELLIS 解码器要求 tile 对齐，故告知去噪器 tile 边界在哪），以及**自条件估计** $\bm{h}$（干净画布的估计，来自 Chen et al. 的 self-conditioning）。损失（速度目标）：
$$\mathcal{L}=\mathbb{E}\Big[\tfrac{1}{|\mathcal{U}|}\textstyle\sum_{\bm u\in\mathcal{U}}\big\|f_{\theta}(\bm{x},\bm\ell,\bm\phi,\bm{h})_{\bm u}-\bm{v}_{\bm u}\big\|_{2}^{2}\Big]$$
其中 $\mathcal{U}$ 是 $\ell_{\bm u}>0$ 的 token 集合，$\bm{v}_{\bm u}=\sqrt{\bar\alpha(\ell_{\bm u})}\bm\epsilon_{\bm u}-\sqrt{1-\bar\alpha(\ell_{\bm u})}\bm{x}^0_{\bm u}$。损失**覆盖所有通道，包括空体素的零潜变量**，因此单一损失同时监督几何与外观。

### 3.3 波前采样器（Wavefront Sampler）
**窗口顺序**：把平面图切成**半个窗口**大小的格子；每个窗口由 4 个格子组成，每个内部格子被 4 个窗口覆盖。一个窗口在其**左邻与下邻**都被处理后即可处理；且所有 $i+j$ 相同的窗口同时到达该点。于是**每次遍历一条反对角线**：
$$G_d=\{W_{ij}:i+j=d\}$$
其中 $d$ 是到首个窗口的格距。同反对角线的窗口互相独立，构成一个 batch。

**交接规则（Handoff Rule）**
每个格子从级别 1 开始，单调去噪。四个覆盖某内部格子的窗口属于**三条连续反对角线**，让每个窗口去掉**相同份额**的噪声。设 $N_c$ 为覆盖格子 $c$ 的反对角线数，则第 $n$ 条反对角线过后，该格子停在：
$$\ell^{\rm stop}_c(n)=1-\frac{n}{N_c}$$
$N_c$ 在采样前就从请求的场景格架算出，**因此也计入尚未到达的反对角线**。处于未完成前沿的格子会停在 $\ell=1-n/N_c>0$，直到其剩余反对角线被处理；只有格架外边界上的格子（边 $N_c=2$、角 $N_c=1$）会提前完成。**因此没有格子在它最后一个窗口之前完成**，后来的窗口可以修正早先的内容。

**去噪一条反对角线**
在 $G_d$ 内，每个 token 的级别从起始级别 $\ell^{\rm start}_{\bm u}$ 线性插值到停止级别，$\tau$ 从 0 到 1：
$$\ell_{\bm u}(\tau)=(1-\tau)\,\ell^{\rm start}_{\bm u}+\tau\,\ell^{\rm stop}_{\bm u}$$
每一步，每个窗口先在自己的裁剪上评估 $f_\theta$。同反对角线的相邻窗口共享一个格子，**在该格子上平均它们的干净估计**（类似 MultiDiffusion）：
$$\hat{\bm{x}}^0_{\bm u}=\frac{1}{|\mathcal{W}_d(\bm u)|}\sum_{W\in\mathcal{W}_d(\bm u)}\hat{\bm{x}}^0_{W,\bm u}$$

### 3.4 Wavefront Forcing
采样器的噪声级别图（**波前图**）只依赖格架、不依赖内容。一个窗口内它们在 4 个格子上各为常数，并**从左下升到右上**。标准 DF 独立采样每 token 的级别，**几乎不可能形成 4 个常数块**——去噪器只在测试时见到自己采样器的图。仿照滚动视频模型（避免训练/推理不匹配）的做法，**Wavefront Forcing 把波前图加入训练混合**：

- 一次性枚举波前图（**不运行网络**）。窗口的图由起止级别与进度 $\tau$ 决定，采样器只访问少数起止对。
- 训练时按采样器访问该对的频率抽取起止对，$\tau$ 均匀抽取，并随机沿格架轴镜像。
- 与其他任务的图混合，从混合分布抽取：
$$p(\bm\ell)=w_{\rm ind}p_{\rm ind}+w_{\rm sh}p_{\rm sh}+w_{\rm wave}p_{\rm wave}+w_{\rm comp}p_{\rm comp}$$
其中 $p_{\rm ind}$ 独立逐 token 抽样、$p_{\rm sh}$ 整个窗口共享一个级别、$p_{\rm wave}$ 波前图、$p_{\rm comp}$ 补全图（在 slab / box / half / quarter / L 形已知 token 集上为 0，其余共享一个级别）。**由于发现更大的波前图权重会降低单窗口质量，独立与共享级别占一半混合权重。**

## 创新点
- **首个把 Diffusion Forcing 应用于密集体素画布上 3D 高斯场景生成的模型**：逐 token 噪声级别，**几何与外观联合去噪**，单一模型同时做生成与补全。
- **密集潜变量画布**（occupancy 与 latent 同存于一个稠密体素网格），打破 TRELLIS/WorldGrow 的两阶段几何冻结。
- **波前采样器**：沿反对角线滚动，保持重叠区部分噪声直到其最后一个窗口，**每窗口恒定成本**，无窗口条件于已完成内容。
- **Wavefront Forcing**：把采样器的波前噪声图加入训练分布，消除训练/推理不匹配。
- **交接规则** $\ell^{\rm stop}_c(n)=1-n/N_c$：在**采样前**从格架算出 $N_c$（含未到达的反对角线），保证「无格子提前完成」。
- **首个把漂移（drift）作为一等问题度量与优化的无界场景生成方法**：drift 随距离的斜率为 0.00。

## 关键公式与算法流程
**Diffusion Forcing 加噪**
$$\bm{x}_{\bm u}=\sqrt{\bar\alpha(\ell_{\bm u})}\,\bm{x}^0_{\bm u}+\sqrt{1-\bar\alpha(\ell_{\bm u})}\,\bm\epsilon_{\bm u},\qquad \ell\in[0,1],\ \bar\alpha \text{ 用 cosine schedule}$$

**去噪器损失**
$$\mathcal{L}=\mathbb{E}\Big[\tfrac{1}{|\mathcal{U}|}\textstyle\sum_{\bm u\in\mathcal{U}}\big\|f_{\theta}(\bm{x},\bm\ell,\bm\phi,\bm{h})_{\bm u}-\bm{v}_{\bm u}\big\|_{2}^{2}\Big],\quad \bm{v}_{\bm u}=\sqrt{\bar\alpha(\ell_{\bm u})}\bm\epsilon_{\bm u}-\sqrt{1-\bar\alpha(\ell_{\bm u})}\bm{x}^0_{\bm u}$$

**波前采样（推理）**
1. 由请求场景尺寸算出格架与每个格子的 $N_c$（覆盖它的反对角线数，含未到达的）。
2. 从 $G_0$（首个窗口）开始，逐反对角线 $G_d=\{W_{ij}:i+j=d\}$ 处理。
3. 对 $G_d$ 内每个窗口：级别线性插值 $\ell_{\bm u}(\tau)=(1-\tau)\ell^{\rm start}_{\bm u}+\tau\ell^{\rm stop}_{\bm u}$；在窗口裁剪上评估 $f_\theta$。
4. 同反对角线的窗口在共享格子上**平均**干净估计。
5. 交接：把格子级别更新为 $\ell^{\rm stop}_c(n)=1-n/N_c$；未到最后一个窗口的格子保持 $\ell>0$（仍可被后续修正）。
6. 全部窗口去噪完后，用 TRELLIS 解码器 $\mathcal{D}$ 把潜变量转成 3D 高斯。

**Wavefront Forcing 训练混合**
$$p(\bm\ell)=w_{\rm ind}p_{\rm ind}+w_{\rm sh}p_{\rm sh}+w_{\rm wave}p_{\rm wave}+w_{\rm comp}p_{\rm comp}$$
（波前图按采样器访问频率抽取起止对，$\tau$ 均匀，轴向随机镜像；独立+共享占一半权重）

**训练配置**：DiT 24 blocks、width 1024（**318 M 参数**）；100k 步 @ batch 32，shifted cosine schedule（$T=1000,\,s=2$），**Muon** 优化器；再以衰减 lr 续训 20k 步；共约 **40 h + 7 h** 在四张 GH200 上。采样用 **stochastic DDIM（$\eta=1$）**：单窗口与 rollout 首条反对角线用 1,000 步，之后每条用 $K=128$。

## 复杂度分析
- **去噪器**：$O(T\cdot N_{\rm tok}^2)$（full attention，$N_{\rm tok}$ = 窗口内 token 数）；DiT 318 M 参数。
- **采样（波前）**：总步数 = 反对角线数 $D$ × 每条步数；**每个窗口成本恒定**（每窗口处理固定大小裁剪）→ 总成本 $O(D\cdot N_{\rm win})$，**随场景面积线性增长**，且与顺序无关。
- **重叠平均**：每格子被至多 4 个窗口覆盖，平均为 $O(4)$ 额外开销。
- **存储**：密集画布 $O(N_{\rm voxel}\cdot(C_{\rm latent}+1))$，是显式高斯存储的极小比例（潜变量压缩）。
- **对比基线**：GaussianGPT 的自回归 rollout 成本随距离累积增长且质量退化；WorldGrow 的 block inpainting 需重新生成整块；WorldFlow3D 联合去噪**每个去噪步处理整个场景** → 成本 $O(D\cdot N_{\rm total})$ 二次增长（其每 m² 成本随范围增长）。
- **实测**：16×16 m 场景在 A100 上约 **14 min**（含解码），即 **0.06 min/m²**。

## 实验与结果
**数据集**：3D-FRONT 的 GaussianGPT 划分（**4,025 训练 / 447 留出房屋**，去天花板），并用其 8 个竖轴旋转与镜像增强（各自独立编码）→ **597k 训练窗口**（至少 20% token 单元被占据）。真实扫描用 **ScanNet++** 的 SceneSplat 3DGS 拟合，每场景一个 4 m 窗口，对齐地面与墙：**200 窗口作上下文，300 窗口作参考**。

**基线**：GaussianGPT（作者代码 + 设置 + rollout 流程）、WorldGrow（官方模型；无条件取其世界的随机 4 m 窗口；补全用其固定上下文 block inpainting）、WorldFlow3D（联合去噪固定范围的全部 chunk）。

**指标**：KID（×10³）与 FID（10 张轨道渲染对比留出房屋的一个 tile，移除 2.4 m 以上几何）；布局 KID（俯视深度渲染之间）；**drift** = 方法自身远窗口与自身近窗口之间的 KID（若输出不依赖距离则期望为 0）；**drift 斜率**（每窗口距离）；以及**分类器两样本检验**（区分某方法远/近窗口的线性分类器准确率，0.50 = 不可区分）。

**① 无条件生成（Table 1，447 个窗口）**
| 方法 | KID×10³ ↓ | FID ↓ |
|---|---|---|
| WorldFlow3D | 56.8 | 63.9 |
| GaussianGPT | 50.6 | 61.0 |
| WorldGrow | 45.0 | 53.6 |
| **SceneRoll** | **13.8** | **21.2** |

KID 比最强基线 WorldGrow **低 3.3×**。定性上 WorldFlow3D 生成有纹理家具但地面墙面灰；GaussianGPT 表面模糊、细部断裂；WorldGrow 几何干净但几乎无纹理；**SceneRoll 合成精细纹理与细结构（椅子腿）**。

**② 场景补全（Table 2）**
- 3D-FRONT（25% / 50% 已知）：SceneRoll KID **12.2 / 11.4**，比 WorldGrow 低 **1.5–1.9×**，比 WorldFlow3D 与 GaussianGPT 低 **3× 以上**。
- 真实 ScanNet++（训练未见过）：**LPIPS 最低（0.123 / 0.103）**；KID 在 25% 已知时领先 WorldFlow3D，50% 已知时领先 GaussianGPT 与 WorldGrow。
- 定性：WorldFlow3D 留下灰地面墙，GaussianGPT 产生模糊漂浮团块，WorldGrow 添加稀疏块状家具，**SceneRoll 用贴合且有纹理的家具延续上下文**。
- **同一权重**：只需把已知 token 的级别置零即完成补全——这就是「噪声图即任务」的设计红利。

**③ 场景扩展（Table 3，6×6 与 12×12 窗口各 100 场景）**
- 所有质量与稳定性指标**全面优于两个基线**；KID 比最佳基线低 **2.3–2.7×**，布局 KID 低 **37–38%**。
- **drift 随距离无趋势（斜率 0.00/窗口）**；分类器区分远/近窗口的准确率最低（**0.58** vs 0.67–0.68）。
- **基线失效模式**：GaussianGPT 随距离退化，KID 从首窗到远窗近乎翻倍，drift 达 **23.6**，且近三分之一远窗为空；WorldGrow 漂移从 3–5 窗的 0.74 增至 16–22 窗的 2.83（**是我们的 7 倍**），每个距离的 KID 约为我们的 2 倍，且**其布局在首窗就已不合理**——房间面积中 **82–89%** 落在真实房间 99 分位（45.6 m²）之上的开放空间，而 SceneRoll 只有 **12–13%**。
- **WorldFlow3D 未列入**：它联合去噪固定范围，论文无扩展模式。

**④ 消融（Table 4，95 M 模型，100 个 6×6 世界）**
| 训练 | 采样器 | KID ↓ | 布局 ↓ | Rise（d≥6 的 KID 减首窗 KID）↓ |
|---|---|---|---|---|
| Wavefront Forcing | Wavefront | **20.6** | **38.9** | **1.4** |
| WF，两阶段 | Wavefront | 27.6 | 45.3 | 7.8 |
| 无 WF | Wavefront | 41.2 | 65.3 | 28.3 |
| （等算力顺序外绘） | — | 更差 | 更差 | — |

**Wavefront Forcing** 是最大贡献项（去掉后 KID 翻倍、Rise 从 1.4 涨到 28.3）；**两阶段（几何先行）明显更差**（Rise 7.8 vs 1.4）——印证「几何与外观联合去噪」的价值。

**⑤ 运行时**：每窗口成本恒定 → 运行时随面积线性增长。16×16 m 场景在 A100 上约 **14 min**（含解码），**0.06 min/m²**；对比 WorldGrow 0.26 min/m²、GaussianGPT 0.8–1.2 min/m²。WorldFlow3D 为 0.26 min/m²（14×14 m），且其每 m² 成本随范围增长。

**项目页**：https://leokeber.github.io/projects/SceneRoll/

## 局限性
- **需预先指定场景范围**：波前采样器需要知道目标格架以计算 $N_c$（决定交接规则），因此不是严格意义上的「无限滚动」，而是在请求范围内的无界扩展。
- **外边界格子提前完成**：边（$N_c=2$）与角（$N_c=1$）的格子在其最后窗口之前就被固定——作者用「只有边界会提前完成」缓解，但边界附近仍可能被后续窗口"追不上"。
- **两阶段变体明显更差**：表明联合去噪几何与外观是关键，不能简化。
- **波前图权重有折衷**：更大权重降单窗口质量，需在单窗质量与扩展稳定性间取舍（独立+共享占一半）。
- **训练成本高**：318 M 参数 DiT、100k+20k 步、四张 GH200 约 47 小时；597k 训练窗口的数据规模也很大。
- **依赖 TRELLIS 的冻结编解码器**：受限于 TRELLIS 的潜变量空间与单 tile 4 m 尺度。
- **无界但非真正无限**：token 数与注意力仍是 full attention，窗口内 token 数受 tile 尺寸限制。
- **评测依赖 KID/FID 与自比较 drift**：drift 是方法自身不同距离窗口的比较，对"整体一致但都错"不敏感。
- **未报告人类主观评测或真实应用**：如游戏/VR 中的实际可用性未验证。

## 实现建议与开源参考
- **DiT 去噪器**：**diffusers** 的 `DiTTransformer2DModel` 可作基座，但需替换为 **3D RoPE**（可参考 `diffusers` 的 `RoPE` 类或 `torch` 自写）；自适应层归一化做条件注入（adaLN-Zero）；self-conditioning 用 `torch.no_grad()` 下一次前向的输出。
- **TRELLIS 结构化潜变量**：直接复用 **Microsoft TRELLIS** 仓库的 `encode`/`decode`（`StructuredLatentEncoder` / `StructuredLatentDecoder`）；tile 化与编码流程参考 **WorldGrow**（同一作者团队的先前工作）。
- **体素打包成 token**：用 `torch.reshape` 把小立方体素块打包；3D RoPE 需自写。
- **扩散加噪与速度目标**：用 `diffusers` 的 `DDIMScheduler`（cosine schedule，shifted，$T=1000,s=2$）与 `flow_match` 风格的速度目标；采样用 stochastic DDIM（$\eta=1$）。
- **Muon 优化器**：用 `muon`（Keller Jordan 的实现，`pytorch-muon`）；或退而用 AdamW。
- **采样器**：多 GPU/多窗口并行（反对角线内独立）→ 用 `torch.multiprocessing` 或 `ray`；重叠平均用 `index_add_` / scatter-reduce。
- **3D 高斯渲染与导出**：TRELLIS 解码器输出 3D 高斯；渲染用 **gsplat** 或 `diff-gaussian-rasterization`；**轨道渲染**（orbit renders）可用 `nerfstudio` 的相机轨迹工具。
- **点云/网格导出**（若需几何资产）：高斯 → 网格可用 `gsplat` 的 mesh 导出或 `trimesh` + Poisson（`trimesh` 的 `createstl` 依赖 `pymeshlab`/`open3d`）；**Poisson 重建**可参考 `open3d.geometry.TriangleMesh.create_from_point_cloud_poisson`；本文也可用 **CGAL** 的 `CGAL::Polygon_mesh_processing::orient_polygon_soup` / `CGAL::Polygon_mesh_processing::remove_isolated_vertices` 做后处理；**libigl** 可用 `igl::read_triangle_mesh`、`igl::signed_distance` 做隐式重建。
- **体素网格操作**：**OpenVDB**（`nanovdb` / `openvdb` python binding）适合占据场的稀疏存储与形态学；`trimesh.voxel` 亦可。
- **评测**：KID/FID 用 `torchmetrics`；布局 KID 需自写俯视深度渲染脚本；drift 与分类器两样本检验按论文协议自写（参考长视频生成的 start-end 比较）。
- **项目页**：https://leokeber.github.io/projects/SceneRoll/ （代码仓库链接需查证）

## 与已有笔记的关系
- [[2026-11-30-Direct3D-V3-Latent-Free-Native-Voxel-Diffusion]] — 原生体素扩散，是与本文「密集体素画布 + 潜变量」最直接的对照（本文借 TRELLIS 潜变量而非从头学 latent）。
- [[2026-11-30-Edit2MeshGS-3D-Scene-Editing-Mesh-Reconstruction.md]] — 3D 高斯场景编辑，与本文的场景生成/补全属同一任务谱系。
- [[2026-11-20-SceneAnything-Agentic-Reconstruction-Mesh-Scenes]] — 场景网格重建。
- [[2026-11-23-SceneAnything-Agentic-Mesh-Scene-Reconstruction.md]] — 同上。
- [[2026-11-09-Dynamic-GPU-Sparse-Grids-NanoVDB]] — 体素稀疏网格 GPU 实现，可用于本文的密集占据场加速。
- [[2026-10-09-Dirichlet-Splatting-Coherent-Imaging]] — 3DGS 的变体基线。
- [[2026-03-26-WorldMesh-Mesh-Conditioned-Image-Diffusion-3D-Scenes]] — 网格条件化扩散生成 3D 场景，与本文生成式 3D 场景同题。
- [[2026-08-06-Fourier-Latent-Diffusion-TPMS-Generation]] — 潜变量扩散生成，是扩散建模的通用技术参考。
- [[2026-11-10-SIGGRAPH-Asia-2026-Architectural-Textured-Proxy-Generation]] — 建筑场景生成，与本文的室内场景生成直接相关。
- [[2026-12-14-Efficient-Open-Boundary-Poisson-Solves]] — Poisson 求解（本文 TRELLIS 的 Poisson 网格化在 WebSfM 那篇中作为对比；本文不做网格化）。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering]] — 渲染评测。
- [[2026-11-08-EDGAR-Diffusion-Driven-Gaussian-Avatar-Refinement.md]] — 扩散驱动的高斯精化。

## 可视化建议
1. **方法总览图**（复刻 Fig. 2 四联）：(a) 冻结 TRELLIS 编码器把每个 4 m tile 映射为密集潜变量+占据画布；(b) DF transformer 逐 token 噪声级别输入；(c) 波前采样器逐反对角线 $G_3,G_6,G_9,G_{12}$ 推进，格子按噪声级别着色（白=干净、蓝=纯噪），轮廓标出该步覆盖的窗口；(d) TRELLIS 解码器输出 3D 高斯。
2. **噪声级别图演化序列**：每个反对角线步后的 $\bm\ell$ 图（$G_0\to G_{12}$），直观展示「重叠区始终保持部分噪声」。
3. **交接规则示意**：内部/边/角三类格子的 $N_c$ 与 $\ell^{\rm stop}_c(n)=1-n/N_c$ 曲线。
4. **无条件生成四联对比**：WorldFlow3D / GaussianGPT / WorldGrow / SceneRoll 在同一 4 m 窗口的地板、床、储物、椅子四个切面渲染，标出 SceneRoll 的纹理与细结构优势。
5. **KID/FID 条形图**（Table 1/2）：三数据集 × 四方法的分组柱状图。
6. **漂移曲线**（复刻 Fig. 6）：KID vs 与首窗最近同型窗口的距离，GaussianGPT / WorldGrow / SceneRoll 三条曲线；SceneRoll 应基本水平（斜率 0.00）。
7. **远/近窗口可分性条形图**：分类器准确率 0.58 vs 0.67–0.68，标注 0.50 基线。
8. **布局合理性图**（复刻 Fig. 5）：俯视深度渲染 + 房间面积 vs 开放空间尺寸的分布直方图（82–89% vs 12–13%）。
9. **消融瀑布图**（Table 4）：WF / 两阶段 / 无 WF / 顺序外绘 的 KID、布局、Rise 三联。
10. **单位面积成本条形图**：0.06 / 0.26 / 0.8–1.2 min/m²（SceneRoll / WorldGrow / GaussianGPT），以及 WorldFlow3D 随范围增长的趋势线。
11. **补全对比三联**：25% / 50% 已知上下文下各方法的补全渲染，橙线标出已知/生成分界。
12. **扩展序列**：6×6 与 12×12 窗口的滚动生成视频帧序列。
