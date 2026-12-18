---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, compression, panoramic, ERP, spherical-harmonics, rate-distortion, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.25493
---

# Panoramic 3D Gaussian Splatting Compression via Spherical RD-Guided SH Reallocation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Panoramic 3D Gaussian Splatting Compression via Spherical RD-Guided SH Reallocation |
| **作者** | Yunxiang Yang, Linwei Zhu, Wenhui Wu, Guanghui Yue, Patrick Le Callet（南方科技大学 / 中科院深圳先进院 / 深圳大学 / 法国南特高工） |
| **发表** | arXiv cs.GR 2026（投稿至 IEEE 相关会议） |
| **链接** | [原文](https://arxiv.org/abs/2612.25493) |
| **DOI** | 10.48550/arXiv.2612.25493 |
| **代码** | [GitHub — SCP-GS](https://github.com/PPMYfly/SCP-GS) |
| **arXiv ID** | 2612.25493 (2026-10-23 首次提交，2026-12-17 列入 cs.GR) |

---

## 核心贡献

> 首个**专门面向全景 3DGS 原生 ERP 渲染**的压缩框架，把全景渲染特性显式纳入压缩决策：① 现有 SH 容量分配仅依赖系数能量，无法反映每个 Gaussian 对**球面域渲染**的贡献；② ERP 在球面上**非均匀采样**（两极严重过采样），像素域误差指标不能反映用户感知到的球面畸变。

1. **球面加权 RD 目标**：用**球面足迹（spherical footprint）**加权重建误差，补偿 ERP 导致的像素域-球面域失配。
2. **RD 引导的 SH 容量重分配**：在**离线闭环管线**中执行**可逆的 SH 波段交换（reversible SH-band swaps）**，把 SH 比特预算重新分配到真正主导球面重建保真度的 Gaussian 上。
3. **首个全景 3DGS 专用压缩框架**：明确把全景渲染特性纳入压缩，而非套用透视假设下的方案。
4. **结果**：43 个全景场景上全面超越现有 3DGS 压缩方法；相对能量基 SH 分配在 WS-PSNR 上**节省 11.02% 比特**。

---

## 技术方案

### 核心思想

**两个关键缺口**（作者分析）：

| 缺口 | 说明 |
|------|------|
| **SH 比特预算分配与渲染贡献脱节** | LightGaussian / MesonGS / HAC++ / PCGS / RDO-Gaussian / POTR / FCGS / SHAC 等都假设**透视渲染 + 均匀像素失真加权**，不利用全景的采样特性 |
| **ERP 非均匀采样导致度量失配** | ERP 在两极严重过采样；360° 视频质量评估已证明**像素均匀误差指标不能反映用户感知的球面畸变** |

**解决思路**：把压缩的 RD 目标从"像素域"改为"**球面加权域**"，并用**渲染梯度**（而非静态属性统计）来引导 SH 容量重分配。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Spherical weighting** | $w_y = \cos\varphi_y$，每像素误差按其球面足迹加权 |
| **RD-guided SH capacity reallocation** | 用渲染梯度 $g_{i,b} = \partial D_{\text{sph}}/\partial \hat c_{i,b}$ 引导波段交换 |
| **Reversible SH-band swaps** | 交换是**可逆**的，不损失已分配容量 |
| **First-order approximation** | $\Delta D_{\text{sph}} \approx g^{\mathsf T}\Delta c$，避免逐候选精确评估 |
| **Offline closed-loop** | 全部在离线编码阶段完成，**运行时零开销** |
| **Lagrangian constraint** | $\mathcal{L}(\ell) = D_{\text{sph}}(\ell) + \lambda[R(\ell)-R_{\max}]$ |

---

## 公式

```math
\text{优化目标}:\quad
\min_{\boldsymbol{\ell}} D_{\text{sph}}\big(\mathbb{R}_{\text{ERP}}(\widehat{G}(\boldsymbol{\ell})),\,
                                        \mathbb{R}_{\text{ERP}}(G(\boldsymbol{\ell}))\big),
\quad \text{s.t.}\ R(\boldsymbol{\ell}) \le R_{\max}
```
```

\[
\text{球面加权失真}:\quad
D_{\text{sph}}=\frac{1}{|\mathcal{V}|}
\sum_{v\in\mathcal{V}}
\frac{\sum_{y,x} w_y\,\big\|\hat{\mathbf{I}}_v(y,x)-\mathbf{I}^{\text{ref}}_v(y,x)\big\|_2^2}
     {3W\sum_y w_y},
\qquad w_y=\cos\varphi_y,\quad
\varphi_y=\pi\Big(\frac{y+1/2}{H}-\frac12\Big)
\]

\[
\text{初始 SH 容量分配（能量 + 比特代价）}:\quad
\ell_i^{(0)}=\arg\min_{k\in\{0..L\}}
\Big[\sum_{b=k+1}^{L} E_{i,b} + \mu\big(p\,S(k)+h_i(k)\big)\Big],
\qquad E_{i,b}=\|\mathbf{c}_{i,b}\|_2^2
\]

\[
\text{交换的 RD 评分}:\quad
s(i,j,b)=s_{i,b}^{+}+s_{j,b}^{-}=\mathbf{g}^{\mathsf T}\Delta\mathbf{c}+\lambda_t\,\Delta\widehat{R},
\qquad
\lambda_t=\frac{D_{\text{sph}}}{\max(\widehat{R}_t,1)}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：球面加权 RD 引导的 SH 容量重分配
void reallocateSHCapacity(Gaussians& G, double Rmax, int K = 2048) {
    // 1) 初始分配：能量 + 比特代价
    assignInitialSHDegrees(G);          // Eq.(2)，mu 由二分搜索确定
    G.encodeAll();                      // 完整编码，得到比特预算 Rmax

    for (int iter = 0; iter < 2; ++iter) {       // 最多两轮
        // 2) 渲染当前压缩场景，计算球面加权失真
        renderPanoramic(G, views);                // ERP 原生渲染
        double Dsph = sphericalWeightedError(views);

        // 3) 反传得到每个 SH 波段的梯度（inactive 波段保留梯度路径）
        auto grads = backpropSHGradients(views);  // g_{i,b}

        // 4) 候选交换评分与选择
        auto (best, score) = selectBestSwap(grads, G, K);
        if (score >= 0) break;                    // 无负分数候选则终止

        // 5) 试探性应用 + 重渲染验证 Lagrangian 是否下降
        auto backup = G.snapshot();
        applySwap(G, best);
        renderPanoramic(G, views);
        double newD = sphericalWeightedError(views);
        if (lagrangian(newD, bitrate(G), Rmax) < lagrangian(Dsph, bitrate(backup), Rmax))
            commit(G);                            // 接受
        else
            restore(G, backup);                   // 回滚
    }
}
```

---

## 实验结论

- **数据集**：43 个全景场景，来自 4 个数据集：360Roam、OmniPhotos、OmniScenes、EgoNeRF-Ricoh360。
- **硬件/设置**：NVIDIA RTX 3090，全景渲染 1920×960；编码器 20-bit 几何量化；属性位宽 $q\in\{8,9,10,12\}$；每波段候选数 $K=2048$。
- **基线**：LightGaussian、MesonGS、HAC++、PCGS。
- **质量指标**：WS-PSNR、LPIPS、V-PSNR、WS-SSIM（均对 GT）。

**计算复杂度对比（Table I）**：

| 方法 | 编码时间 (s) ↓ | 解码时间 (s) ↓ | 峰值 GPU (GiB) ↓ | FPS ↑ |
|------|------|------|------|------|
| HAC++ | 16.90 | 19.57 | 16.73 | 27.9 |
| LightGaussian | 101.90 | 0.74 | 12.94 | 10.2 |
| MesonGS | 25.48 | 0.563 | 12.31 | 41.7 |
| PCGS | 11.19 | 20.74 | 20.53 | 33.1 |
| **Ours** | **194.65** | 18.08 | **13.71** | **100.5** |

- **消融（Table II，BD-BR %）**：

| M1 (RD 重分配) | M2 (球面加权) | WS-PSNR | LPIPS | V-PSNR | WS-SSIM |
|---|---|---|---|---|---|
| ✗ | ✗ | 0.00 | 0.00 | 0.00 | 0.00 |
| ✓ | ✗ | −9.16 | −8.63 | −6.68 | −9.10 |
| ✓ | ✓ | **−11.02** | **−9.98** | **−7.85** | **−10.84** |

- **关键结论**：原生 ERP 渲染速度 **100.5 FPS**，约为次快基线 MesonGS（41.7 FPS）的 **2.41×**；编码时间较长（离线闭环渲染验证所致），但**运行时零开销**。

---

## 局限性

- 编码耗时高（194.65 s vs PCGS 11.19 s），适合离线资产生产而非在线压缩。
- 依赖 ERP 原生渲染器（OmniGS 类）实现。
- 球面加权假设 ERP 采样模式；其他全景投影（立方体图、锥形）需调整权重。
- "最多两轮迭代"的限制可能未充分收敛。

---

## 相关工作

- [[2026-08-22_3DGART-3D-Gaussian-Accelerated-Ray-Tracing]]
- [[2026-05-28_GRTX_Gaussian_Ray_Tracing]]
- [[2026-10-13_H2-Ray-Hierarchical-Ray-Tracing-3D-Gaussian]]
- [[2026-05-19_3D-Gaussian-LUT-Color-Transformation]]

---

## 实现建议

- **实现难度**：中到高（需要可微/可反传的 ERP 光栅化器 + 熵模型比特估计）
- **预期性能**：WS-PSNR 上 11.02% 比特节省；ERP 渲染 100.5 FPS；运行时零额外开销
- **适用场景**：
  - **360°/VR 内容生产**（全景视频、VR 场景资产分发）
  - 全景数据集的存储与传输优化
  - 边缘设备上的全景渲染（受益于 2.41× 渲染加速）
- **落地建议**：
  1. 若已有 ERP 原生光栅化器，接入成本主要是"球面加权损失 + SH 交换搜索"；
  2. 可**简化版**落地：只做球面加权重分配（不改 SH 交换），已可获得部分收益；
  3. 代码已开源（SCP-GS），可直接参考实现细节

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 把"感知域失配"引入 3DGS 压缩，切中全景场景的真实痛点
- **实用性**：⭐⭐⭐⭐⭐ —— 100.5 FPS 原生全景渲染 + 11% 比特节省，实用价值明确
- **难度**：中到高
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
