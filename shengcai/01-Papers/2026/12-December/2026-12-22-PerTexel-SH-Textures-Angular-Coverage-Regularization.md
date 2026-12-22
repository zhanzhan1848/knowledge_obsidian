---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, 球谐函数, SH纹理, 材质外观, 视角覆盖, 高斯泼溅, 正则化, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.32675
---

# Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures |
| **作者** | Danyal Sarfraz, Raja Mubashar Karim, Muhammad Tufail |
| **发表** | arXiv preprint (cs.CV / cs.GR) 2026-12-20；18 pages, 8 figures（含补充 PDF 与逐视图结果） |
| **链接** | [原文](https://arxiv.org/abs/2612.32675) |
| **DOI** | - |
| **代码** | 论文未给出 |

---

## 核心贡献

> 严格检验"逐 texel 球谐（SH）纹理"这一外观表示在**采集覆盖空洞**中是否真的优于 diffuse 纹理，并给出把 SH 阶数降到 1 而不损失质量的正则化手段。

1. **更严格的评测协议**：常规做法用**交错（interleaved）**测试视图，这类视图离训练相机很近。本文改为**留出连续相机扇区（contiguous camera sectors）**，直接测量"覆盖缺口内"SH 纹理是否仍有优势——这是更贴近真实使用的场景（用户会从任意新视角观看资产）。
2. **定量结论**：在 6 个场景的 **12 条弧（arcs）**上，参考的 **degree-3** 拟合相对 diffuse 纹理的 **PSNR 优势从近视角到远视角下降 1.95–5.56 dB**。
3. **局部杠杆诊断（local leverage diagnostic）**：提出一个诊断量，揭示**即使是被频繁拍摄的面片上也存在支撑不足的方向**——即 SH 某个系数方向缺乏观测支撑。
4. **岭正则化（Ridge weight）**：在 3 条原始核心弧上，**单一的 ridge 权重即可让 degree 3 在全部 44 个远视角视图上保持领先于 diffuse**——这是无需降阶即可修复泛化的低成本手段。
5. **借助 3DGS 补齐空洞**：用同一批照片训练的高斯泼溅模型渲染出覆盖缺口内的目标。这些目标使得 **degree 1 优于所测试的最佳"纯照片 SH 拟合"**（在 Garden 上 LPIPS 更差）。

---

## 技术方案

### 核心思想

**被检验的命题**：逐 texel SH 纹理（把每个 UV texel 的辐照度展开成球谐级数）是离线资产制作中表示"视角相关外观"的标准做法。但它究竟在多大程度上真的比 diffuse 纹理好？

**评测设计的关键**：
```
常见做法:  训练视图 ←交错→ 测试视图   (测试视图离训练相机很近 → 优势被高估)
本文做法:  留出连续相机扇区           (在覆盖空洞内评测 → 真实使用场景)
```

**两种修复路径**：
1. **纯照片路线**：用岭正则化约束 SH 系数（抑制支撑不足方向上的过拟合），保留 degree 3。
2. **混合路线**：引入 3DGS 渲染目标作为额外监督，让模型学会填补空洞，从而**降到 degree 1 即可**。

**最终资产形态**：保留原有 mesh 与 UV atlas，使用**两张纹理 + 一个 shader**（即 diffuse + SH 增量，由 shader 合成）。

### 关键技术

| 技术 | 说明 |
|------|------|
| **留出连续相机扇区** | 沿相机轨迹划分弧，留出整段扇区不参与训练 |
| **Local leverage 诊断** | 逐 texel 度量 SH 各方向上的观测支撑强度 |
| **Ridge 正则化** | 对 SH 系数加岭惩罚，抑制低支撑方向的噪声放大 |
| **Degree 1 vs Degree 3** | 阶数越高容量越大，但在覆盖空洞处过拟合风险更高 |
| **3DGS 渲染目标** | 同照片训练的 GS 模型提供覆盖空洞内的监督信号 |
| **双纹理 + shader** | 最终资产：原 mesh + UV atlas + 2 张纹理 + 1 个 shader |

---

## 公式

```math
% SH 级数展开（逐 texel 辐照度表示）
L(\omega) \approx \sum_{l=0}^{L}\sum_{m=-l}^{l} c_{lm}^{texel}\, Y_{lm}(\omega)
\quad \text{其中 } L \in \{1, 3\} \text{ 为 degree}

% 近视角到远视角的 PSNR 优势衰减（6 场景 / 12 弧）
\Delta \text{PSNR}_{\text{degree 3 vs diffuse}}:
  \text{near views} \to \text{far views}, \quad \text{下降 } 1.95 \sim 5.56\,\text{dB}
```

```math
% 岭正则化的作用
\min_{\{c_{lm}\}} \sum_{\text{observations}} \big\| L_{\hat\omega}(\{c_{lm}\}) - L_{\text{obs}} \big\|^2
  + \lambda \sum_{l,m} \big\| c_{lm} \big\|^2
\quad\Rightarrow\quad
\text{degree 3 在全部 44 个远视角视图上仍领先 diffuse}
```

```math
% Local leverage 诊断（概念式）
\text{leverage}_{lm}^{texel} \propto \text{观测在该 SH 方向上的支撑强度}
\Rightarrow \text{识别"即使高频拍摄仍有欠支撑方向"的 texel}
```

---

## 代码片段

> 论文未开源。下方为评测与正则化流程的伪代码转写。

```python
# 覆盖空洞评测协议（依论文 §3 转写）
arcs = split_camera_trajectory_into_arcs(cameras)
for arc in arcs:
    train_cams = [c for c in cameras if c not in arc]      # 留出连续扇区
    test_cams  = arc                                        # 覆盖空洞内的远视角

    # 两种纹理共用同一 mesh / UV atlas / 训练照片
    diffuse = fit_diffuse_texture(train_cams)
    sh_L    = fit_sh_texture(train_cams, degree=L)          # L ∈ {1, 3}

    # 岭正则化（单一 ridge 权重即可）
    sh_L_ridge = fit_sh_texture(train_cams, degree=L, ridge_weight=w)

    # local leverage 诊断：找出欠支撑方向
    support = compute_local_leverage(sh_L, train_cams)

    report(PSNR(diffuse), PSNR(sh_L), PSNR(sh_L_ridge), support)

# 混合路线：用 3DGS 渲染目标补齐空洞
gs_model = train_gaussian_splatting(train_photos)
gap_targets = [gs_model.render(cam) for cam in test_cams]   # 空洞内监督信号
# 有了 gap_targets 后，degree 1 即可超过最佳纯照片 SH 拟合
```

---

## 实验结论

- **数据集**：6 个场景，12 条相机弧；另在 3 条原始核心弧上做岭正则化验证
- **对照**：同一 mesh、UV atlas 与训练照片下的 **diffuse 纹理** vs **degree-1 / degree-3 SH 纹理**
- **结果**：
  - degree-3 相对 diffuse 的 **PSNR 优势在远视角下降 1.95–5.56 dB**（近→远）
  - local leverage 诊断显示**即使频繁拍摄的 patch 上也存在支撑不足的方向**
  - **单一 ridge 权重**在 3 条核心弧的**全部 44 个远视角视图**上让 degree 3 保持领先 diffuse
  - 用 3DGS 渲染目标填补空洞后，**degree 1 优于所测最好的纯照片 SH 拟合**（每条弧均是）；Garden 上 **LPIPS 更差**
  - 最终资产保留 mesh 与 UV atlas，采用**两张纹理 + 一个 shader**
- **指标**：PSNR（主）、LPIPS（感知）、local leverage（诊断）

---

## 局限性

- **场景规模有限**：6 个场景、12 条弧；结论的普适性需更大规模验证。
- **Garden 上 LPIPS 更差**：3DGS 补齐方案在感知指标上并非全面占优，说明补齐目标本身的质量受限。
- **依赖 3DGS 作为教师**：混合路线需要额外训练一个 GS 模型，资产制作流程复杂度上升；且 GS 渲染目标本身可能引入偏差。
- **正则化是经验性的**：单一 ridge 权量的最优值与场景、覆盖分布强相关，论文未给出普适选取准则。
- **无开源实现**。

---

## 相关工作

- [[球谐函数]] · [[SH纹理]] · [[材质外观模型]] · [[视角相关外观]] · [[高斯泼溅]] · [[岭正则化]]
- [[环境光遮蔽]] · [[辐照度缓存]] · [[UV参数化]] · [[LPIPS]] · [[PSNR]]
- 参见：[[2026-12-21-Clustered-PCA-SH-Compression-3DGS]] · [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]

---

## 实现建议

- **实现难度**：**低–中**（SH 拟合是成熟技术；核心贡献在**评测协议**与**正则化策略**，工程量小）
- **预期性能**：岭正则化以近乎零成本保住 degree-3 的远视角质量；引入 3DGS 目标可把阶数降到 degree-1，**显存与存储成本大幅下降**
- **适用场景**：
  - ✅ 离线资产制作中"逐 texel SH 外观"的质量验收与正则化配置
  - ✅ 资产需要从**未采集过的视角**观看时的外观补全
  - ✅ 追求 SH 阶数压缩（degree 3 → 1）的资产压缩流水线
- **给墨鱼丸的可复用要点**：
  1. **评测协议的可信度**：用"交错视图"评测会系统性高估视角相关外观方法的优势。若团队在评估任何视角相关表示（SH / GGX 预过滤 / 神经材质），建议改用**留出连续相机扇区**的协议。
  2. **ridge 正则是提升 SH 外推稳健性的一行成本改动**，可直接加入现有 SH 拟合脚本。
  3. **local leverage 诊断**可作为通用的"表示欠支撑"检测工具，用于定位资产中哪些 texel 的外观不可信。
- **跟踪价值**：🟡 中——方法本身无突破，但对**外观资产的工程决策**（阶数、正则化、评测）有明确指导价值
