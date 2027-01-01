---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, rendering, inverse-rendering, gaussian-splatting, Phong, PBR, relighting, real-time, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.47945
---

# MR-GS: Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild Images

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild images |
| **作者** | Duy-Khanh Ngo, Huu-Phu Do, Ching-Chun Huang (通讯) |
| **发表** | arXiv cs.CV 2026-12-30 |
| **链接** | [原文](https://arxiv.org/abs/2612.47945) |
| **DOI** | 10.48550/arXiv.2612.47945 |
| **机构** | Department of Computer Science, National Yang Ming Chiao Tung University, Taiwan |
| **arXiv ID** | 2612.47945 (2026-12-30) |

---

## 核心贡献

> **放弃环境贴图（Env Map），改用「多光源 + Blinn-Phong 解析式」** 表示室外光照——既摆脱了逆渲染中环境贴图的欠定与不稳定，又通过**物理感知正则化**保证材质-光照解耦正确，**渲染速度达 130 FPS（比 LumiGauss 快 2.45×）**。

1. **Phong-based GS**：用 2DGS 作为底层表示，每个 Gaussian 携带 Phong 系数 $\{k_a, k_d, k_s\}$ 与法向 $\mathbf{n}$，通过**解析式 Phong 计算**反射色。
2. **多光源近似（Multi-Light）**：LEM（Lighting Estimation Module）从参考图像估计 $N=10$ 个方向性光源，替代单一 Env Map。
3. **三项物理感知正则化**：漫反射白平衡、方向一致性（方差最小化）、法向一致性（防「把光照烘进法向」）。
4. **实时渲染**：130 FPS @ RTX 2080 Ti，训练仅 30 分钟。

---

## 技术方案

### 核心思想

**问题**：in-the-wild 图像集合重建可重光照场景**高度欠定**——光照不受控、拍摄条件不一致。现有显式逆渲染框架用 **Env Map** 表示光照，在 in-the-wild 下**本质上欠定且不稳定**；隐式方法（per-image embedding）则缺乏物理模型、不可解释、无法直觉控制。

**解法**：用 **Blinn-Phong 解析式 + 多方向光源** 近似真实室外光照。这是**物理可解释**且**计算廉价**的折中——避开 Env Map 的高昂计算与不稳定估计。

### 关键技术

| 技术 | 说明 |
|------|------|
| **2DGS 底层表示** | 每个 Gaussian 带 Phong 系数 $\{k_a,k_d,k_s\}$ 与法向 $\mathbf{n}$；由估计的光照参数 $\{\mathbf{L}_a,\mathbf{L}_d,\mathbf{L}_s,\mathbf{L}_{\text{dir}}\}$ 通过解析式 Phong 计算反射色 |
| **LEM（Lighting Estimation Module）** | 编码器 $\mathcal{E}$ 提取全局视觉线索 + MLP $\theta$ 估计光照 $\mathbf{L}=\theta(\mathcal{E}(\mathbf{D}_{\text{ref}}))$ |
| **多光源扩展** | $\theta$ 的输出从单组扩展为 $N$ 组方向性参数 $\{\mathbf{L}^i_d,\mathbf{L}^i_s,\mathbf{L}^i_{\text{dir}}\}_{i=1}^N$ |
| **漫反射白平衡正则** | 阳光中性色 → $\mathbf{L}_d$ 拉向 (1,1,1) |
| **方向一致性损失** | 天空漫射光各方向强度相近 → 最小化各光源漫反射的方差 |
| **法向一致性损失** | 防止优化把光照变化「烘焙」进法向；用预训练法向估计器蒸馏出伪 GT |
| **交互式材质编辑** | Phong 分量显式可调（论文 Fig.1 右下） |

### 关键公式

**Phong 光照参数化**：

```math
\mathbf{L}=[\mathbf{L}_{a},\mathbf{L}_{d},\mathbf{L}_{s},\mathbf{L}_{\text{dir}}]
```

**多光源扩展**：

```math
\mathbf{L}=\big[\,\mathbf{L}_{a},\{\mathbf{L}^{i}_{d},\mathbf{L}^{i}_{s},\mathbf{L}^{i}_{\text{dir}}\}_{i=1}^{N}\,\big]=\theta\!\left(\mathcal{E}(\mathbf{D}_{\text{ref}})\right)
```

**漫反射白平衡正则**：

```math
\mathcal{L}_{\text{white}}=\|\mathbf{L}_{d}-(1,1,1)\|_{2}^{2}
```

**方向一致性（方差最小化）**：

```math
\mathcal{L}_{\text{var}}=\frac{1}{N}\sum_{i=1}^{N}\|\mathbf{L}_{d}^{i}-\bar{\mathbf{L}}_{d}\|_{2}^{2},\quad\bar{\mathbf{L}}_{d}=\frac{1}{N}\sum_{i=1}^{N}\mathbf{L}_{d}^{i}
```

**法向一致性损失**：

```math
\mathcal{L}_{n}=\|(1-\mathbf{M}_{sky})\odot(\mathbf{N}-\hat{\mathbf{N}})\|_{1}
```

**总目标**：

```math
\mathcal{L}_{\text{total}}=(1-\lambda)\mathcal{L}_{\text{L1}}+\lambda\mathcal{L}_{\text{SSIM}}+\mathcal{L}_{\text{light}}+\lambda_{n}\mathcal{L}_{n}
```

```math
\mathcal{L}_{\text{light}}=\lambda_{\text{var}}\mathcal{L}_{\text{var}}+\lambda_{\text{white}}\mathcal{L}_{\text{white}}
```

**超参数**：$\lambda=0.2$，$\lambda_{\text{white}}=0.03$，$\lambda_{\text{var}}=0.01$，$\lambda_{n}=0.1$，$N=10$

---

## 实验结论

- **数据集**：NeRF-OSR benchmark（outdoor real-world 逆渲染标准基准）
- **基线**：SOL-NeRF、NeRF-OSR、SR-Tensor、LumiGauss、NeuSky
- **定量对比（PSNR ↑ / MSE ↓ / MAE ↓ / SSIM ↑）**：

| 方法 | Lwp PSNR | Lk2 PSNR | St PSNR | Lwp SSIM | Lk2 SSIM | St SSIM |
|------|---------|----------|---------|----------|----------|---------|
| SOL-NeRF | 17.58 | 21.23 | 18.18 | 0.618 | 0.749 | 0.680 |
| NeRF-OSR | 16.65 | 18.72 | 15.43 | 0.501 | 0.468 | 0.517 |
| SR-Tensor | 17.30 | 15.43 | 16.74 | 0.542 | 0.632 | 0.653 |
| LumiGauss | 18.01 | 19.59 | 17.02 | 0.778 | 0.700 | 0.729 |
| NeuSky | 18.31 | **22.50** | 16.66 | — | — | — |
| NeuSky*（作者复现） | 17.31 | 17.92 | 13.82 | 0.646 | 0.426 | 0.476 |
| **MR-GS (Ours)** | **19.81** | 22.28 | **17.96** | **0.807** | 0.742 | **0.754** |

  - **4× 下采样版本**：NeRF-OSR (d/s) 19.86 / LumiGauss (d/s) 18.40 / **Ours (d/s) 22.28（Lk2）**
  - 三项指标（Lwp/Lk2/St）综合最优，NeuSky 官方结果因复现差异（17.31 vs 18.31）需注意

- **效率（RTX 2080 Ti）**：

| 方法 | 训练时间 | FPS |
|------|---------|-----|
| NeuSky | 16 h | 0.004 |
| LumiGauss | 50 m | 53 |
| **MR-GS** | **30 m** | **130** |

  - **130 FPS 实时光照渲染**，比 LumiGauss 快 **2.45×**——因为完全避开 Env Map 计算

- **消融**：
  - **物理正则**：基线配置（无物理约束）性能最低；加入正则有效抑制光照偏移、防止退化的材质估计
  - **光源数 $N$**：$N\in\{1,5\}$ 不足以捕获光照分布；$N=25$ 引入复杂度反而降低估计质量；**最优 $N$ 随场景复杂度缩放**，实验统一取 $N=10$
- **定性**：
  - LumiGauss 因低阶 SH 出现颜色失配；NeuSky 神经骨干产生过平滑模糊结果
  - 光照旋转时 MR-GS 产生平滑时序一致的着色，锐利高光 + 稳定阴影，无闪烁/色偏
  - **跨场景光照迁移**：可从新场景参考图估计光照来重光照已训练场景
  - 物理分量可解释：ambient 捕捉低频全局色调，diffuse 建模方向性着色，specular 隔离窗/屋顶等反射面上的视角相关高光

---

## 局限性

- **Phong 模型的表达能力上限**：无法表示真实 BRDF（如 GGX 的粗糙度分布、各向异性、多次散射）；本质是「有方向的漫反射 + 高光」的近似
- **光源数固定 $N=10$**：对复杂动态场景（如室内多点光、戏剧化布光）可能不足或冗余
- **依赖参考图估计光照**：跨场景迁移时依赖参考图的光照可分辨性
- **法向伪 GT 依赖预训练估计器** → 继承其偏差
- 未处理动态物体（论文评测中对天空与动态物体做了 mask）
- 未与神经渲染/扩散类方法比较（仅经典逆渲染基线）

---

## 相关工作

- [[2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination]]
- [[2026-12-30-LumiField-Surface-Aligned-Irradiance-Fields-Video-Relighting]]
- [[2026-12-31-WiGS-WiFi-Informed-Gaussian-Splatting-Relighting]]
- [[2026-12-29-DEYES-Pretrained-Visual-Priors-Monte-Carlo-Denoising]]
- [[2026-12-16-Invers3R-Streaming-Scene-scale-Inverse-Rendering]]

---

## 实现建议

- **实现难度**：**中**（2DGS + LEM + 三项正则，组件都是成熟的；主要工作量在 LEM 训练）
- **预期性能**：NeRF-OSR 上 PSNR 19.81 / 22.28 / 17.96，**130 FPS 实时渲染**（RTX 2080 Ti）
- **适用场景**：
  - **室外实时重光照 / 交互式材质编辑**——130 FPS 是核心竞争力
  - 游戏/AR 中需要实时换光（Phong 分量显式可调，易于交互）
  - 需要**可解释的**材质-光照分解（避免 Env Map 的黑盒性）
- **工程建议**：
  1. **「放弃 Env Map 换多方向光源」是一个重要的降本思路**——在渲染速度受限时，Env Map 的采样/卷积开销是主因；改用解析式方向光可省掉绝大部分计算
  2. **法向一致性损失（防光照烘焙进法向）是必做项**——逆渲染最常见的退化模式
  3. $N=10$ 是稳健默认值，但**最优 $N$ 随场景复杂度变化**，建议按场景自适应
  4. 三项正则权重（0.03/0.01/0.1）量级小但关键——不要因为数值小就省掉
- **优先级**：**高** — 实时性（130 FPS）+ 简洁物理模型，工程落地性在本批次中最好
