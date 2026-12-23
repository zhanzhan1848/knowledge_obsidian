---
type: paper
created: 2026-12-23
updated: 2026-12-23
tags: [paper, 渲染, 神经渲染, 生成式渲染, 游戏引擎, 参考图引导, 扩散模型, 2026-12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.35623
---

# RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering |
| **作者** | Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger |
| **单位** | **Qualcomm AI Research** |
| **发表** | arXiv cs.CV, 2026-12-21 |
| **链接** | [原文](https://arxiv.org/abs/2612.35623) · [HTML](https://arxiv.org/html/2612.35623v1) |
| **DOI** | — |
| **代码** | —（论文提及 RenderWeave Worlds 基准）|
| **许可证** | CC BY-NC-SA 4.0 |
| **关键词** | neural rendering, object-routed attention, reference-guided generation, game engine, VACE, diffusion |

---

## 核心贡献

> 游戏物件的外观传统上靠逐个物体手工制作的 UV 贴图与材质参数——RenderWeave 探索"无贴图游戏"：艺术家把**视觉参考图**指派给持久物体 ID，神经渲染器结合引擎导出的 depth + object-ID mask + 场景 prompt 合成 RGB 帧，物体外观自动跟随其参考图。

1. **RenderWeave 渲染器**：对象路由注意力（object-routed attention）+ 对象画布引导（canvas guidance），支持**多物体各自绑定不同参考图**的联合渲染，包括稠密的场景级条件。
2. **参考一致性训练目标**（reference consistency training）：鼓励使用正确的参考图、抑制被条件化物体之外的意外变化。
3. **RenderWeave Worlds 基准**：Unreal Engine 引擎原生导出的 depth + object-ID buffer，配对参考图，含 Character / Scene / Scene-Cut 三种设定。

---

## 技术方案

### 核心思想

传统游戏管线中，RGB 编辑器需要已渲染帧（而这些帧本身就依赖已制作的贴图/材质），形成循环依赖。生成式渲染器已在"用结构 buffer 条件化渲染"方向前进，但多聚焦于场景级外观控制。

**无贴图游戏**需要：
- 结构条件（depth）指定布局与运动，但**不决定哪个参考图属于哪个物体**
- 物体在移动、重叠、离开再进入视野、跨镜头切换时，各自的外观必须保持

**核心挑战**：在一次推理中让多个物体各自条件化在不同参考图上，同时保持各自外观；更换一个物体的参考图应只影响该物体。

### 关键技术

| 技术 | 说明 |
|------|------|
| **对象路由参考注意力** | 用 object-ID mask 下采样到时空 token 网格建立指派 $\pi(i)=\tilde{M}^{\mathrm{tok}}(i)$；解耦 cross-attention 将每个 token 的 query 限制在其物体的参考特征（key/value）|
| **位置绑定** | token 位置 $\mathbf{r}_i$ 相对帧内物体 mask 中心归一化，MLP 产生每个参考 patch 一个偏置 $\mathbf{b}_i$，补足内容匹配的不足 |
| **对象画布** | 参考图缩放到物体逐帧包围盒、贴到黑色画布 $C_t$；其 VAE 编码与二值占据 mask $B_t$ 通道拼接后与 depth 一起送入 VACE 控制分支 |
| **参考一致性损失** | 同一噪声潜变量与时间步下跑三分支：(+) 指定参考、(−) 某物体换成错误参考（参考嵌入空间近邻硬负样本）、(0) 移除全部参考 |
| **净化 caption** | 训练时从 caption 中移除被选中物体的外观描述，但保留场景布局、天气、光照 |

---

## 公式

### 参考特征编码与路由注意力

```math
\mathbf{E}_k \in \mathbb{R}^{P \times d_r} \xrightarrow{\ \psi\ } \mathbf{H}_k = \psi(\mathbf{E}_k) \in \mathbb{R}^{P \times d}
```

```math
\mathbf{q}_i^\ell = \mathcal{Q}^\ell(\mathbf{z}_i^\ell), \qquad
\mathbf{V}_k^\ell = \mathcal{V}_{\mathrm{ref}}^\ell(\mathbf{H}_k), \qquad
\mathbf{K}_k^\ell = \mathcal{K}_{\mathrm{ref}}^\ell(\mathbf{H}_k) + \mathbf{P}_{\mathrm{key}}
```

```math
\alpha_{ij}^\ell = \operatorname{softmax}_{j \in \{1,\ldots,P\}}
\left(\frac{(\mathbf{q}_i^\ell)^{\top}\mathbf{k}_{k,j}^\ell}{\sqrt{d_h}} + b_{ij}\right)
```

```math
\mathbf{a}_i^\ell = \sum_{j=1}^{P} \alpha_{ij}^\ell \,\mathbf{v}_{k,j}^\ell
```

### 对象重建损失

```math
\mathcal{L}_{\mathrm{obj}} = \frac{1}{|\mathcal{K}|}\sum_{k\in\mathcal{K}}
\frac{1}{|\Omega_k|}\sum_{i\in\Omega_k}
\left\|\widehat{\mathbf{v}}^{(+)}_{s,i} - \mathbf{v}_{s,i}\right\|^{2}
```

其中 $\Omega_k = \{i : \tilde{M}^{\mathrm{lat}}(i) = k\}$ 为物体 k 在潜空间网格上的区域，$\mathcal{K}$ 为非空区域集合。

> 总损失含 flow matching 重建损失 $\mathcal{L}_{\mathrm{FM}}$ + $\mathcal{L}_{\mathrm{obj}}$ + 参考一致性损失。

---

## 代码片段

```python
# 对象路由注意力（核心）
def routed_attention(z_tokens, ref_feats, obj_id_tokens, ref_bbox_centers, ref_bbox_wh):
    """
    z_tokens:      [N, d]   主干 token
    ref_feats:    [K, P, d] 每物体参考图的 P 个 patch 特征
    obj_id_tokens:[N]       每个 token 所属物体 ID
    """
    out = []
    for obj_id in obj_id_tokens.unique():
        mask = (obj_id_tokens == obj_id)
        k = obj_id.item()
        Hk = ref_feats[k]                                  # [P, d]
        for block in blocks:
            q = W_q[block](z_tokens[mask])                 # [n, d]
            Kb = W_k_ref[block](Hk) + P_key                # [P, d]
            Vb = W_v_ref[block](Hk)                        # [P, d]
            # 位置绑定：token 相对物体 mask 中心的归一化偏移
            r = (token_pos[mask] - ref_bbox_centers[k]) / ref_bbox_wh[k]
            b = MLP_bias(r)                               # [n, P]
            alpha = softmax((q @ Kb.T) / sqrt(dh) + b, dim=-1)
            out.append(alpha @ Vb)
    return add_residual(z_tokens, out)
```

```python
# 参考一致性训练：三分支比较
def reference_consistency_loss(model, noisy_latent, timestep, refs, wrong_ref, depth, caption):
    v_plus = model(noisy_latent, timestep, refs,   depth, caption)
    v_minus= model(noisy_latent, timestep, wrong_ref, depth, caption)  # 某物体换错参考
    v_zero = model(noisy_latent, timestep, no_refs,  depth, caption)  # 移除全部参考
    # 在目标物体区域内：正参考应优于错误/无参考
    L_ref = masked_positive_margin(v_plus, v_minus, v_zero, object_mask)
    return L_ref
```

---

## 实验结论

- **基准**：SAIL-VOS + RenderWeave Worlds 的 Character / Scene / Scene-Cut 三种设定（共 4 个多物体设定）
- **基线**：OmniVCus、UniVideo、LoomVideo、ASTRA、Qwen-Image + VACE
- **评价指标**：Obj.（物体保真度）、Dep.（结构一致性）、Vq.（视觉质量）、Pr.（prompt 遵循）、Co.（composite）

### 主结果

| 设定 | RenderWeave Composite | 说明 |
|------|---------------------|------|
| **总体平均** | **44.0** | 四个设定的平均 composite，**最高** |
| RenderWeave Worlds Character | 43.5 | 泛化到引擎原生 buffer 后最高 |
| RenderWeave Worlds Scene-Cut | 41.9 | 跨镜头切换后最高 |
| RenderWeave Worlds Scene | 39.9 | 稠密场景级条件同样领先 |

- 四个设定中，RenderWeave **在 composite 与物体保真度上全部第一**
- 盲测 pairwise 用户研究：在**参考跟随、结构一致性、时间一致性、整体视觉质量、跨镜头鲁棒性**五个标准上，对每个基线都是胜多于负

### 消融（四设定平均）

| 变体 | Obj. | Dep. | Vq. | Pr. | Co. |
|------|------|------|-----|-----|-----|
| **完整方法 (Ours)** | **48.9** | 81.2 | **59.9** | 16.0 | **44.0** |
| w/o canvas | 43.2 | 81.3 | 59.1 | 16.0 | 42.5 |
| w/o reference consistency | 38.6 | 80.8 | 57.3 | 15.6 | 40.7 |
| w/o positional binding | 40.8 | 80.4 | 54.0 | 15.1 | 40.1 |
| Canvas only（无路由）| 14.7 | 80.9 | 56.3 | 16.3 | 32.2 |
| Routed pooled reference | 23.6 | 81.1 | 57.4 | 15.3 | 35.7 |
| VAE reference features | 5.3 | 78.7 | 47.7 | 15.5 | 23.4 |
| CLIP reference features | 39.6 | 81.4 | 59.9 | 16.0 | 41.7 |
| DINOv3 reference features | 41.7 | 81.1 | 59.5 | 16.0 | 42.2 |
| Shared attention | 25.0 | 81.6 | 60.0 | 16.4 | 37.5 |
| LoRA rank 128 | 41.6 | 80.3 | 58.2 | 15.6 | 41.5 |
| 128 reference tokens | 33.5 | 81.7 | 58.3 | 16.6 | 40.2 |
| w/o mismatched-reference loss | 44.3 | 81.1 | 59.0 | 15.9 | 42.6 |
| Object-routed attention only | 29.5 | 79.5 | 53.4 | 15.8 | 37.3 |
| Unsanitized captions | 27.5 | 79.8 | 52.5 | 15.3 | 36.3 |

> **关键发现**：
> - 路由 + 画布**两者缺一不可**（Canvas only 32.2，Routed only 37.3，完整 44.0）
> - 参考特征编码器很关键：**VAE 特征崩到 23.4**，CLIP 41.7 / DINOv3 42.2 → 需要保留**空间布局**的 patch 特征
> - caption 净化（Unsanitized captions 36.3 vs 44.0）影响巨大
> - 错配参考损失贡献约 1.4 点 composite（44.0 vs 44.3）

### 定性结果

- **Scene-Cut**：两个角色在切换后交换位置。LoomVideo / OmniVCus / ASTRA / UniVideo 让外观跟着屏幕位置走（女性继承男性的花纹衬衫，男性在她位置上重现）；RenderWeave **跟随 object ID**，保持各自的外套
- **稠密场景（Scene）**：单次推理中 8 个参考图同时引导 3 个角色 + 门、楼梯等建筑表面

---

## 局限性

1. **生成式渲染的质量上限**：本质是扩散模型，细节（文字、logo、小物件）可能不可读。
2. **推理成本**：视频扩散模型逐帧推理，实时性依赖特定部署（论文未详述 FPS）。
3. **依赖引擎 buffer**：需要引擎导出 depth + object-ID mask，对纯离线管线不适用。
4. **object-ID mask 需要场景标注**：跨物体身份追踪由引擎保证，非引擎管线需要额外解决身份一致性。
5. **参考图不包含的信息无法凭空生成**：场景光照/天气需由 prompt 提供。

---

## 相关工作

- [[2026-12-22-NeuRender-Photorealistic-Generative-Rendering-Engine-Signals]] — 同为 Qualcomm，引擎信号→照片级生成
- [[2026-08-18-GS-Voxel-Fitting-Free-Structured-Latents]]
- [[2026-12-16-CSVR-Code-World-Simulator-Video-Models-Real-Time-Renderers]]
- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]]
- [[2026-12-20-ShaderAgent-Self-Evolving-Procedural-Material]]

---

## 实现建议

- **实现难度**：**高**
  - 需要 VACE / 视频扩散模型骨干 + 引擎 buffer 导出管线 + 参考一致性训练
  - 训练成本高（多物体设定 + 硬负样本采样）
- **预期性能**：composite 44.0（基准最高）；推理速度依赖扩散骨干，非帧级实时（除非用少步蒸馏）
- **适用场景**：
  - 游戏 / 虚拟制片中**快速外观迭代**（给物体指派参考图代替精修贴图）
  - 概念图到可渲染内容的短路径
  - 减少对大量手工贴图资产库的依赖
- **落地建议**：
  1. **先验证核心假设**：用简单的双物体设定，验证"object-ID 路由能否在扩散模型里稳定绑定外观"——这是全文最关键的机制
  2. 参考特征编码器**不要用 VAE 特征**（消融显示崩到 23.4），用 CLIP / DINOv3 或自训 patch 特征
  3. 位置绑定（positional binding）实现成本低但 Obj. 分数差 8 点（48.9 vs 40.8），**必做**
  4. caption 净化是**训练期**的事，推理期拿不到——若只做推理适配无法获得这一收益
  5. 引擎侧：object-ID mask 的导出与跨镜头 ID 稳定性需与引擎团队协作
- **推荐度**：⚠️ 谨慎评估（思路新颖、benchmark 有价值；但改造成本高、实时性存疑、许可证 CC BY-NC-SA 4.0 限制商用）
