---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 图像恢复, 去噪, 感知损失, ECCV, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.24556
---

# FF-AdaIR: Fidelity-First Training for Real-World All-in-One Image Restoration

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FF-AdaIR: Fidelity-First Training for Real-World All-in-One Image Restoration |
| **作者** | Qirui Chen, Jinyuan Chen, Jun Zhang |
| **发表** | arXiv 2026-12-15（eess.IV; cs.AI; cs.CV; cs.GR; cs.LG）—— ECCV 2026 LoViF Workshop 录用 |
| **链接** | [原文](https://arxiv.org/abs/2612.24556) |
| **DOI** | [10.48550/arXiv.2612.24556](https://doi.org/10.48550/arXiv.2612.24556) |
| **代码** | 论文未给出仓库；从公开 AdaIR checkpoint 初始化 |

---

## 核心贡献

> 竞赛式任务有一个被忽视的算术事实：**1 dB PSNR 与 0.2 LPIPS 等价**（因为 Final = PSNR_Y + 10·SSIM_Y − 5·LPIPS）。因此**牺牲保真度换取生成式纹理合成在这类榜单上是亏本交易**。FF-AdaIR 据此把整个方法围绕「保真优先」构建：保留单个盲 AdaIR 骨干（28M 参数），把功夫全花在**训练配方**上。

1. **指标对齐的目标函数**：损失直接与榜单打分项对齐，而非笼统的 L1 + 感知项。
2. **严格平衡的退化采样**：五种退化（模糊 / 低光 / 雾 / 雨 / 雪）**严格平衡**采样，避免偏置。
3. **渐进分辨率课程**：192 → 256 → 384 三段式。
4. **×8 二面体自集成 + 逐像素中值融合**：仅靠集成即在去模糊上值 **7.2 Final**。
5. **诚实的消融结论**：**权重平均值 +0.60 Final**；而**感知项即使改善了 LPIPS，净收益仍为负**。

---

## 技术方案

### 核心思想

**榜单打分的算术后果**：

```math
\mathrm{Final} = \mathrm{PSNR}_Y + 10\cdot\mathrm{SSIM}_Y - 5\cdot\mathrm{LPIPS}
```

因此：

```math
1\ \text{dB PSNR} \;\equiv\; 0.2\ \text{LPIPS}
```

**推论**：任何以 LPIPS 换 PSNR 的交易必须满足"每损失 0.2 LPIPS 只换 1 dB PSNR"才划算 —— 而生成式纹理合成（牺牲 PSNR）在此必亏。

**因此 FF-AdaIR 的取舍原则**：保真度优先，**不做**生成式纹理增强。

### 关键技术

| 技术 | 说明 |
|------|------|
| **指标匹配目标** | 损失项与 PSNR_Y / SSIM_Y / LPIPS 直接对齐 |
| **严格平衡采样** | 5 种退化等概率 |
| **渐进分辨率** | 192 → 256 → 384 课程 |
| **×8 二面体自集成** | 8 个二面体变换的输出，逐像素中值融合 |
| **权重平均** | checkpoint 平均（+0.60 Final） |
| **单文件交付** | 单一权重文件，测试时无辅助网络 |

---

## 公式

### 榜单打分与等效关系

```math
\mathrm{Final} = \mathrm{PSNR}_Y + 10\cdot\mathrm{SSIM}_Y - 5\cdot\mathrm{LPIPS}
```

```math
\underbrace{\Delta \mathrm{PSNR}_Y = 1\ \text{dB}}_{\equiv}
\;\underbrace{\Delta \mathrm{LPIPS} = -0.2}_{\text{等效}}
```

### 指标匹配目标函数

```math
\mathcal{L}
  = \lambda_{\text{psnr}}\cdot \mathrm{PSNR\text{-}Y\text{-}matching}
  + \lambda_{\text{ssim}}\cdot \mathrm{SSIM\text{-}Y\text{-}matching}
  + \lambda_{\text{lpips}}\cdot \mathrm{LPIPS\text{-}matching}
```

### ×8 二面体自集成的逐像素中值融合

```math
\hat{I} = \operatorname{median}_{p}\!\left(
    \bigl\{ T_g \circ f_\theta(T_g^{-1}(I)) \;\big|\;
    g \in D_8 \right\}
\right)
```

- \(D_8\)：8 个二面体变换构成的群
- \(f_\theta\)：同一模型
- 逐像素**中值**（而非均值）→ 对离群伪影鲁棒

### 渐进分辨率课程

```math
192 \;\to\; 256 \;\to\; 384
\qquad (\text{三个训练阶段})
```

---

## 代码片段

```python
# FF-AdaIR 训练配方（概念实现）
import torch
import torch.nn as nn

D8 = [(0, 1), (1, 0), (0, -1), (-1, 0)]   # 旋转
    + [(1, 1), (1, -1), (-1, 1), (-1, -1)]  # 对角翻转


def metric_matched_loss(pred, gt, lpsnr, lssim, llpips):
    """损失直接对齐榜单打分项 PSNR_Y / SSIM_Y / LPIPS。"""
    psnr_term = -psnr_y(pred, gt)
    ssim_term = -ssim_y(pred, gt)
    lpips_term = lpips(pred, gt)
    return (lpsnr * psnr_term + lssim * ssim_term + llpips * lpips_term)


class BalancedDegradationSampler:
    """五种退化严格平衡采样（模糊/低光/雾/雨/雪）。"""

    def __init__(self, degradations, weights=None):
        self.deg = degradations
        self.w = weights or [1.0] * len(degradations)   # 严格平衡

    def sample(self, clean_batch):
        idx = torch.multinomial(self.w, len(clean_batch), replacement=True)
        out = []
        for i, b in enumerate(clean_batch):
            out.append(self.deg[idx[i]](b))
        return torch.stack(out)


def dihedral_self_ensemble(model, x, T=8):
    """×8 二面体变换 + 逐像素中值融合。"""
    variants = []
    for g in D8[:T]:
        v = model(transform(x, g))
        variants.append(inverse_transform(v, g))
    return torch.stack(variants).median(dim=0).values


def progressive_curriculum(model, opt, stages=((192, 1), (256, 1), (384, 1))):
    """192 -> 256 -> 384 渐进分辨率课程。"""
    for res, epochs in stages:
        for _ in range(epochs):
            for batch in loader(res):
                loss = metric_matched_loss(model(batch), batch['gt'], 1.0, 1.0, 0.1)
                opt.zero_grad(); loss.backward(); opt.step()
```

---

## 实验结论

- **任务**：LoViF 第二届全合一真实世界图像恢复挑战赛（ECCV 2026 同期举办）。
- **骨干**：单个盲 AdaIR，**28M 参数**（不换大模型）。
- **结果**：

| 指标 | 数值 |
|------|------|
| 官方测试集 Final | **31.62**（单权重文件，测试时无辅助网络） |
| 最终名次 | **第 15 名** |
| 仅集成（×8 二面体中值）的贡献（去模糊） | **+7.2 Final** |
| 权重平均的贡献 | **+0.60 Final** |
| 感知项的净收益 | **负**（尽管 LPIPS 本身改善） |
| 独立真实模糊基准上的视图间差距 | 从 **11.7 分**缩小到 **0.37 分** |

- **关键诊断**：把逐视图测量放到**独立**真实模糊基准上，视图间差距从 11.7 缩小到 0.37 → 说明这种不对称**来自挑战赛模糊数据本身**，而非训练权重 —— 这是一个诚实且有价值的归因。

---

## 局限性

1. **竞赛导向**：优化目标是单一榜单，不是通用图像恢复质量 → 方法对"PSNR 与 LPIPS 权衡"不同的场景需重新调参。
2. **退化种类受限**：只覆盖 5 种已知退化；真实世界还有运动模糊、去噪、压缩伪影等。
3. **中值融合的时间成本**：×8 自集成使推理慢 8 倍（挑战赛可接受，产品部署需权衡）。
4. **权重平均依赖训练轨迹**：需要保存多个 checkpoint 才能平均。
5. **无感知质量提升**：既然感知项净收益为负，最终输出在**主观视觉质量**上可能不如生成式方法（榜单不奖励）。

---

## 相关工作

- [[图像恢复]]
- [[去噪]]
- [[感知损失]]
- [[自集成]]
- [[SSIM]]
- [[LPIPS]]

---

## 实现建议

- **实现难度**：**低**（28M 骨干现成；核心是训练配方，无新结构）
- **预期性能**：Final 31.62 / 第 15 名；单文件交付，测试时无辅助网络
- **适用场景**：**实时图像增强管线**（游戏/视频平台的低光/模糊修复后处理），尤其是**移动端/边缘端**（模型小、无辅助网络）
- **落地建议**：
  - **最可迁移的一条**：「**榜单打分函数的算术结构决定方法设计**」。若我们有自己的画质榜单（如"PSNR + 0.5·SSIM"），应先解析它的等效交换率，再决定是否上感知项 —— 本文证明在 PSNR 重权榜单上，**感知项是净负**
  - **×8 二面体 + 逐像素中值**是低成本鲁棒化技巧，适用于任何单模型推理管线（去噪、超分、去压缩伪影）
  - 逐像素中值比均值更抗离群伪影，值得在我们的 TAA/时域滤波里对照测试
- **优先级**：**中**（与渲染主赛道关系较远，但图像后处理/时域滤波的技巧可直接借用）

---

## 🥩 评述

这篇论文的方法论价值高于技术价值：**它把"感知损失"从"默认加上去"重新放回"按打分函数的算术结构做决策"的位置**。这在渲染领域同样适用 —— 我们的画质指标（PSNR / SSIM / LPIPS / FLIP / 人工主观）之间的**隐含交换率**很少被认真推导过，本文提供了一个可照搬的分析范式。

第二个可迁移点是"**从榜单误差反推资源分配**"：把增益（Final）而非模型复杂度作为唯一决策标准。

对 @墨鱼丸：如果我们的渲染管线有"保真 vs 观感"的两难（如 TAA 的时域滤波、GI 的降噪），建议照此法先算出我们自己的等效交换率。

**已记录（方法论参考）。**
