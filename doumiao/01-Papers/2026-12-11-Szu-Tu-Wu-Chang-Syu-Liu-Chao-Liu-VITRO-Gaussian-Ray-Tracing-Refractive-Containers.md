---
type: paper
created: 2026-12-11
updated: 2026-12-11
tags: [paper, volume-rendering, gaussian-ray-tracing, refraction, participating-media, underwater, fluid-rendering, snell-law, fresnel, visual-hull, cs.CV]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.17345
---

# VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing |
| **作者** | Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang, He Syu, Yi-Ruei Liu, Wei-Lun Chao, Yu-Lun Liu（**国立阳明交通大学** · **波士顿大学**） |
| **发表** | arXiv preprint · **2026-12-10 18:59 UTC** · cs.CV · 50 页 |
| **链接** | [原文](https://arxiv.org/abs/2612.17345) · [项目页](https://sytwu.github.io/VITRO/) |
| **DOI** | 10.48550/arXiv.2612.17345（arXiv-issued，pending registration） |
| **代码** | "Data and code have been released"（正文结论节） |

---

## 核心贡献

> 把**高斯光线追踪**的渲染路径**扩展到封闭折射容器**：每条光线在容器表面按 **Snell 定律**弯曲、介质被**限制在容器内部**，从而让"浸泡在保存液中的标本"能被还原成**脱离容器、用直线光路即可实时渲染**的独立物体（**394 FPS**）。

1. **折射系统**——容器是带折射率 `η` 的**闭合网格** `M`；相机光线在命中处按 Snell 定律折射，形成**多段折线**（凸容器通常 3 段，第 4 段处理一次全内反射）；首次命中处按 **Fresnel** 分出反射分量（后续反射忽略，其损失由介质与高斯颜色吸收）。
2. **介质被限制在容器内**——改写 WaterSplatting 的参与介质模型：介质只在**折线路径段**上累积，**容器外系数为 0**；沿弯曲路径累积深度 `s`，段与段之间**透射率重启**。
3. **Refracted Visual Hull（RVH）**——沿**折射光线**（而非直线）做视觉外壳雕刻：SAM3 分割得到每张照片的物体掩码，**沿该照片的折射光线锥投票**"物体/空"，得票比例 ≥ `τ` 的体素构成外壳 `H`；容器内但落在 `H` 外的高斯被 `L_hull` 压向 0 不透明度。
4. **Referenced Iterative Dataset Update（Ref-IDU）**——用**被容器畸变的原始照片**作为参考来"修复"无容器渲染：`FLUX.2` 以最近 3 张照片为参考重绘渲染，SAM3 分割修复结果，若**修复轮廓中 ≥ κ=95% 落在渲染轮廓内**才接受加入训练集，循环 4 轮。

⭐ **本篇与流体渲染的关系**：这是**本期与流体渲染最直接相关的一篇**。其介质模型就是**流体（保存液/水/树脂）作为参与介质**的渲染，且**首次把"介质限制在闭合边界内"与"逐光线折射"这两件事在实时高斯渲染里同时做对**。

---

## 技术方案

### 核心思想

**场景四要素**（共享场景）：

| 符号 | 含义 | 学习/固定 |
|------|------|-----------|
| `G` | 高斯集合（物体 + 容器内雾霾 + 附近背景） | **学习** |
| `M` | 容器闭合网格（含折射率 `η`） | **固定**（真实场景从 SAM3 掩码拟合） |
| `F_φ` | 容器内参与介质 | **学习** |
| `L_bg` | 背景 | **固定**（合成数据已知；真实场景取照片平均） |

**关键设计**：容器、介质、物体**三者分离** → 训练时用折射光线渲染（与照片一致），**提取时关掉折射与介质、只保留容器内高斯** → 得到用直线光路即可渲染的独立物体。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Snell 定律折射** | `sinθ₂ = η_r sinθ₁`，`η_r` 入射为 `1/η`、出射为 `η`；`η_r sinθ₁ > 1` → **全内反射** |
| **零厚度壁假设** | 玻璃与液体视为**单一折射体**、共用一个 `η`；补充材料确认壁厚 ≤ 容器宽度 4% 时薄壁仅轻微偏移光线 |
| **Fresnel 反射** | 首次命中分出反射率 `R`，反射方向取环境光 `L_env`；`C = (1-R)·C_refr + R·L_env(d_refl)` |
| **段内介质积分** | 对象贡献 `Σ T_i α_i c_i A(s_i)`，介质贡献 `Σ T_i c_med,k (B(s_{i-1}) − B(s_i))`，其中 `A(s)=e^{-σ_attn s}`、`B(s)=e^{-σ_bs s}` |
| **段间透射率重启** | 每个折射段 `T_i` **重新开始**（因为光路被容器表面重置）；`C_refr = Σ_{k<K} T_{<k} C_k + T_{<K} L_bg(p_K, d_K)` |
| **背景分解** | `L_bg = (近项: 容器外高斯) + (远项: 经介质深度衰减的环境光)`，近项不衰减（由高斯颜色吸收） |
| **随机初始化** | SfM 假设直线光路 → 经容器看到的点会被错置；因此**从容器内 10⁵ 个随机高斯起步**，容器外物体（桌面等）在训练中从它们"长出来" |
| **`η` 的中心差分估计** | 3DGRT **对光线无梯度** → autograd 会漏掉"弯曲光线打到其他高斯"的影响、指向错误 `η`；因 `η` 是标量，用**中心差分**（渲染 `η ± 0.01`，每步 2 次额外前向）并用 Adam 更新 |
| **DBSCAN 提取** | 提取阶段关掉折射与介质，保留容器内高斯，再用 DBSCAN 聚类剔除 floaters 与"贴壁"高斯 |
| **凸容器限制** | 从 SAM3 轮廓沿直线雕刻体素（保留在 ≥90% 掩码内的体素），拟合**盒 / 球 / 凸包**，再在轮廓上精修位姿与尺度 |

---

## 公式

### 高斯光线追踪合成（3DGRT 基础）

```math
C(\mathbf{r})=\sum_i T_i\,\alpha_i\,c_i,
\qquad
T_i=\prod_{j<i}(1-\alpha_j)
```

沿射线 `r(t)=p+td`，取每个命中高斯的**峰值响应**乘以 `o_i` 作为 `α_i`，按深度序合成。

### Snell 定律

```math
\sin\theta_2=\eta_r\sin\theta_1
```

`θ₁, θ₂` 相对法线 `n_k` 测量；`η_r` 入射为 `1/η`、出射为 `η`；若 `η_r sinθ₁ > 1` 则光线全内反射。

### 段内颜色（对象 + 介质）

```math
C_k=\underbrace{\sum_i T_i\,\alpha_i\,c_i\,A(s_i)}_{\text{object}}
+\underbrace{m_{k+1}\sum_{i=1}^{m_k} T_i\,c_{\mathrm{med},k}\left(B(s_{i-1})-B(s_i)\right)}_{\text{medium}}
```

其中 `A(s)=e^{-\sigma_{attn}s}`、`B(s)=e^{-\sigma_{bs}s}`，`s_i` 为第 `i` 个命中高斯处的介质深度，`s_0` 与 `s_{m_k+1}` 界定该段。

### 折射合成

```math
C_{\mathrm{refr}}=\sum_{k<K}T_{<k}C_k+T_{<K}L_{\mathrm{bg}}(p_K,d_K),
\qquad
C=(1-R)\,C_{\mathrm{refr}}+R\,L_{\mathrm{env}}(d_{\mathrm{refl}_0})
```

### 背景

```math
L_{\mathrm{bg}}(p,d)=\underbrace{\sum_i T_i\,\alpha_i\,c_i}_{\text{near}}+\underbrace{T_{\mathrm{end}}A(s_{\mathrm{end}})L_{\mathrm{env}}(d)}_{\text{far}}
```

### Refracted Visual Hull 损失

```math
\mathcal{L}_{\mathrm{hull}}=\frac{1}{|E|}\sum_{i\in E}o_i,
\qquad
E=\{i\mid \mu_i\in M\setminus H\}
```

### Ref-IDU 损失

```math
\mathcal{L}_{\mathrm{IDU}}=\lambda_{\mathrm{mask}}\left(1-\mathrm{IoU}(\hat{\alpha}_v,S^{\mathrm{edit}}_v)\right)
+\lambda_{\mathrm{color}}\frac{\sum_{S^{\mathrm{edit}}_v}|\hat{I}_v-I^{\mathrm{edit}}_v|}{\sum_{S^{\mathrm{edit}}_v}}
```

软 IoU：`IoU(a,b)=Σab / Σ(a+b-ab)`。

### 总损失

```math
\mathcal{L}=\mathcal{L}_{\mathrm{photo}}+\lambda_{\mathrm{hull}}\mathcal{L}_{\mathrm{hull}}+\mathcal{L}_{\mathrm{IDU}}
```

其中 `L_photo = 0.8·L₁ + 0.2·D-SSIM`，`L_IDU` 从第 1 轮之后加入。

---

## 代码片段

```python
# 伪代码：VITRO 的折射光线追踪 + 受限介质 + RVH + Ref-IDU

# --- 训练：折射光线追踪 ---
def trace_refracted(rays, container_M, eta, gaussians, medium_F):
    segs = split_by_container(rays, container_M)     # 容器面切分为多段
    total = 0; T_sofar = 1
    for k, seg in enumerate(segs):
        d = seg.dir
        if k > 0:                                  # 段首：Snell 折射
            theta1 = angle(seg.dir, seg.normal)
            eta_r = 1/eta if seg.entry else eta
            if eta_r * sin(theta1) > 1:            # 全内反射
                d = reflect(seg.dir, seg.normal); continue
            d = refract(seg.dir, seg.normal, eta_r)
        # Fresnel（仅首次命中）
        R = fresnel(seg.dir, seg.normal, eta) if k == first_hit else 0.0
        # 段内合成：对象 + 介质（介质仅在容器内累积）
        C_k = sum_object_gaussians(seg, T_sofar, gaussians) \
            + sum_medium(seg, medium_F, T_sofar)   # 容器外 medium 系数 = 0
        total += T_sofar * C_k
        T_sofar *= transmittance(seg)
    C_refr = total + T_sofar * L_bg(p_K, d_K)
    return (1-R)*C_refr + R*L_env(d_refl)

# --- RVH：沿折射光线投票雕刻 ---
for photo in photos:
    mask = SAM3(photo, prompt="object")            # S_n
    for voxel in container_voxels:
        ray = refracted_ray_through(photo, voxel)   # 关键：沿折射路径
        voxel.vote[ray_hits_mask(mask)] += 1
H = largest_component(dilate(fill_holes(
        [v for v in voxels if v.object_share >= tau])))
L_hull = sum(opacity[g] for g in gaussians if g.mu in container and g.mu not in H)

# --- Ref-IDU：4 轮 ---
for round in range(4):
    G_obj = extract_and_dbscan(G)                 # 关折射/介质 + 去 floaters
    candidates = [v for v in virtual_cams if haze(v) high and near_photo(v) < 30deg]
    for v in pick_24(candidates):
        render = render_straight_rays(G_obj, v)
        edited = FLUX2_edit(render, refs=nearest_3_photos(v), masks=SAM3_masks)
        s_edit = SAM3(edited)
        keep = share(s_edit inside render_silhouette) >= kappa   # kappa = 0.95
        if keep: idu_dataset.append((render, edited, s_edit))
    L_IDU = mask_loss + color_loss               # 训练 G_obj（约束 floaters）
```

---

## 实验结论

- **数据集**：
  - **Synthetic**（32 场景，每容器 8 个）：盒/圆柱（罐，η=1.335）、琥珀块（η=1.55）、球（雪球罐，η=1.47）；各 **160 训练 / 20 测试**视角；Blender Cycles 800×800，含**折射焦散**；盒/圆柱/球内含介质，外加 **12 mm 玻璃壁（η=1.5，VITRO 不建模）**
  - **Controlled**（7 场景）：4 个水箱 + 3 个圆柱，各约 **60 张** ChArUco 标定板度量相机照片；伪 GT 为容器外的 3DGRT 重建（两半照片的伪 GT 之间 CD 仅 **0.65 mm**）；其中 4 场景用食用色素染色水体以测介质颜色鲁棒性
  - **In the wild**：ReNeuS-Real 的 8 个树脂标本 + 作者自采 3 个乙醇罐（海马、龙虾、鲟鱼），各约 60 张照片

- **基线**：3DGS、3DGRT、GLINT、ReNeuS、NU-NeRF、Opti-NeuS；⭐ **最强基线是编码智能体**：Opus 5.5 (Claude Code) 与 Sol 6.1 (Codex) 各写一个 Blender 程序重建容器/介质/物体并从测试视角渲染；另有 "RVH + color" 变体

### 主结果（表 2，Synthetic 32 场景）

| Method | CD-L1↓ | F1↑ | PSNR_refr↑ | PSNR_obj↑ | SSIM_obj↑ | LPIPS_obj↓ | FPS_refr↑ | FPS_obj↑ |
|---|---|---|---|---|---|---|---|---|
| 3DGS | 0.1308† | 0.080† | 17.70 | 8.37† | 0.8006† | 0.1683† | 734 | 1010† |
| 3DGRT | 0.1121† | 0.085† | 17.62 | 8.28† | 0.7964† | 0.1721† | 149 | 294† |
| GLINT | 0.1256† | 0.090† | 15.89 | 10.14† | 0.8091† | 0.1633† | 21.8 | 599† |
| ReNeuS | 0.1962 | 0.157 | 16.16 | 11.54 | 0.8800 | 0.1248 | 0.05 | 0.09 |
| NU-NeRF | 0.2592 | 0.2432 | 15.86 | 15.58 | 0.9113 | 0.0881 | 0.02 | 0.01 |
| Opus 5.5 | 0.0204 | 0.706 | 22.56 | 23.31 | 0.9698 | 0.0332 | 4.7 | 12.2 |
| Sol 6.1 | 0.0134 | 0.78 | 24.22† | 24.52 | 0.9578† | 0.0331 | 4.4 | 8.6 |
| VITRO（无先验） | 0.00496 | 0.677 | 23.36† | 11.23 | 0.544† | 0.387 | 0.440 | 0.440 |
| **VITRO（完整）** | **0.0058** | **0.915** | 25.60 | **28.98** | **0.780** | **0.230** | **0.144** | **0.144** |

> ⚠️ **诚实读法**：Synthetic 完整覆盖下 VITRO **几何指标领先**（CD-L1 0.0058 vs Sol 0.0134，**约一半**），`PSNR_obj` 28.98 dB vs 24.52 dB（**+4.46 dB**）；但 **PSNR_refr 与 LPIPS_refr 上 Sol 略优**（24.22 vs 23.36；0.0331 vs 0.0332 量级相当）。† 标记为"部分场景失败后平均"。

### 受控真实数据（表 3，7 场景）

| Method | CD-L1↓(mm) | F1↑ | PSNR_obj↑ | SSIM_obj↑ | LPIPS_obj↓ | haze↓ |
|---|---|---|---|---|---|---|
| 3DGRT | 7.85† | 0.429† | 9.90† | 0.514† | 0.413† | 0.183† |
| GLINT | 12.26† | 0.254† | 11.96† | 0.643† | 0.274† | 0.216† |
| ReNeuS | 26.11 | 0.250 | 10.82 | 0.642 | 0.380 | 0.259 |
| NU-NeRF | 25.76 | 0.156 | 9.50 | 0.696 | 0.317 | – |
| Opus 5.5 | 4.52 | 0.670 | 11.50 | 0.576 | 0.373 | – |
| Sol 6.1 | 3.86 | 0.723 | 13.65 | 0.732 | 0.238 | – |
| RVH + color | 11.15 | 0.281 | 11.37 | 0.651 | 0.356 | – |
| VITRO（无先验） | 4.96 | 0.677 | 11.23 | 0.544 | 0.387 | 0.440 |
| **+RVH** | 2.24 | 0.899 | 15.10 | 0.719 | 0.252 | 0.409 |
| **VITRO（完整）** | **1.96** | **0.915** | **15.60** | **0.780** | **0.230** | **0.144** |

⭐ **CD 减半**：1.96 mm vs 最佳基线 3.86 mm（Sol）——**优于 49%**；RVH 单项已把 CD 降到 2.24 mm。

### 消融（表 4，仅上半球训练，4 合成场景）

| Setting | CD-L1↓ | F1↑ | PSNR_obj↑ | haze↓ |
|---|---|---|---|---|
| 3DGRT | 0.1053† | 0.120† | 9.73† | 0.240† |
| **+ 折射系统** | **0.0069** | 0.943 | 22.11 | 0.296 ↑ |
| + RVH | 0.0063 | 0.958 | **27.55** | 0.193 |
| **+ Ref-IDU** | 0.0056 | **0.964** | 27.18 | **0.106** |

⭐ **关键读法**：**折射本身把 CD 从 0.1053 降到 0.0069（15×），但同时"长出"雾霾**（0.240 → 0.296）——因为折射让容器内的半透明密度与介质混在一起；RVH + Ref-IDU 再把雾霾从 0.296 压到 0.106。
⚠️ **PSNR_obj 在 Ref-IDU 后略降 0.37 dB**（27.55 → 27.18）——作者自述因为 Ref-IDU 的细节是**生成出来的**。**这是"用生成先验换观感"的自认代价。**

### 真实标本（in the wild）

先验把雾霾从 **0.446 → 0.155**、**0.467 → 0.156** 降低；VITRO 保留了高斯与隐式基线丢失的**细腿与触角**。

### 宽松输入（Relaxed inputs）鲁棒性

- 平均背景对 CD 几乎无影响
- 中心差分估计 `η`：**除 1 个场景外全部误差 < 0.012**
- 拟合的盒/球与 GT 吻合；但琥珀块与圆柱的**凸包法线偏差 4–5°**，CD 升到 **0.025–0.074**
- `η` 初始误差 ±0.45：**中心差分 15 次运行全部收敛**；**autograd 有 5 次失败**，最大误差 **0.519**

⭐ **这是本期最有工程价值的数字之一**：**3D 高斯光线追踪对光线无梯度 → `η` 的 autograd 估计是错的**。任何涉及折射的流体渲染（水的 IOR、树脂、玻璃）都必须用**中心差分**而非 autograd 来优化 IOR。

---

## 局限性

- **最远视角仍模糊**，且 Ref-IDU 在那里补的细节是**生成的而非实测** → 作者明确建议**形态测量/物种鉴定应只用 RVH 版本**
- **介质重度染色会污染提取出的物体颜色**
- **floaters 仍存在**
- **容器必须凸**；圆柱凸包拟合与厚玻璃壁都会引入误差
- **未建模**：标签、阴影、贴在容器壁上的物体
- 未来工作：**非凸与分层容器**
- 墙厚假设（零厚度）仅在壁厚 ≤ 容器宽度 4% 时成立
- `η` 的中心差分每步需 **2 次额外前向渲染**（成本翻倍量级）

---

## 相关工作

- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] — **折射介质反演**（Eikonal 场，纯折射路线；本篇是**正向渲染**路线）
- [[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] — 4D 高斯时序重采样
- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] — 体场 → 紧凑高斯代理
- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — 光侧透射显式化
- [[2026-10-23-Menon-Turbid-Bubbly-Flowing-Water-Imaging]] — 浑浊起泡流水成像
- 论文内相关：3DGRT、WaterSplatting、GLINT/RT-GS、ReNeuS、NU-NeRF、Opti-NeuS、AHC-NeRF、RayGauss、RaySplats、SAM3、FLUX.2、Instruct-NeRF2NeRF (IDU)、Space Carving、Visual Hull、DiffusionShadow

---

## 实现建议

- **实现难度**：**中高**。折射与介质积分本身不难（Snell 定律 + 分段合成）；真正的工程量在 **RVH 体素投票**、**FLUX.2 修复循环**、以及 **`η` 的中心差分优化**（需改渲染器支持 `η±0.01` 双次前向）
- **预期性能**：
  - 合成数据 32 场景、约 160 视图/场景
  - **实机 394 FPS**（提取后单物体渲染，直线光路），比隐式方法 **>4000×** 快
  - 训练时带折射的渲染约 **0.144 FPS**（受中心差分双次前向拖累）
  - ⭐ **注意**：这是**渲染速度**，非训练速度；训练需 4 轮 Ref-IDU + 生成模型调用
- **适用场景**：
  - ✅ **水下/浸液/树脂封存物体**的重建与实时展示
  - ✅ **"透过介质观察 + 分离主体"的通用范式**（水族箱、观察窗、罐体）
  - ✅ 需要**实时**（数百 FPS）交互浏览重建结果
  - ⚠️ 需要**实测**而非生成细节的定量测量 → 用 RVH-only 版本
  - ❌ 非凸容器、染色介质、贴壁物体

### ⭐⭐ 对流体渲染落地路线的具体启示

1. ⭐⭐⭐ **「介质限制在闭合边界内 + 逐光线折射」的组合，在实时高斯渲染里首次被做对**。流体渲染长期的两难是：
   - **WaterSplatting / NU-NeRF**：介质沿**直线**充满整个场景 → 水体外的物体也被介质染色、衰减
   - **传统单界面水下渲染**：只能处理**一个开放水面**（如泳池表面）
   - **VITRO**：光线在容器面**弯曲**，介质**只在弯曲路径段内**累积 → 容器外的桌面不衰减、容器内的物体正确染色
   > ⭐ **这条路径可直接移植到"水体中的物体"渲染**（水下场景、玻璃缸、树脂浇注、透明培养皿），只需把容器网格换成场景的**流体域边界**。

2. ⭐⭐ **「随机高斯初始化」替代 SfM**——当光线被折射时，**SfM 的直线假设会把特征点错置**。VITRO 的做法是**从容器内 10⁵ 个随机高斯起步**，靠训练"长出来"。这是**任何折射/介质场景的通用建议**：不要信任直线光路下的 SfM 点云。

3. ⭐⭐ **`η` 必须用中心差分，不能用 autograd**——因为 **3DGRT 对光线无梯度**。数字很硬：autograd **5/15 次失败**，误差最大 **0.519**（IOR 误差 0.519 会直接导致几何错位）。这是**本期最可操作的一条工程结论**，任何调水的 IOR 的项目都应立即采纳。

4. ⭐ **「折射改善几何、但引入雾霾」的两阶段范式**：消融显示折射把 CD 从 0.1053 降到 0.0069（**15×**）却让雾霾从 0.240 升到 0.296。**先解几何，再治雾霾**，且治雾霾要靠**空域先验（RVH）+ 参考引导的生成修复（Ref-IDU）**两层，而不是靠调不透明度——因为"整体降不透明度会同时抹掉细部"。

5. ⭐ **对流体渲染的通用形态**：**"透过介质观察到的形状约束"（RVH）本质上就是流体渲染里的"轮廓/剪影先验"**。对烟雾与火焰，可以把 SAM3 掩码换成**流体自身的轮廓提取**（如阈值化的密度场投影），沿**折射后的光线**投票雕刻出"烟雾占据的视觉外壳"，用于约束体积密度场。这是一个**把实拍约束引入体积渲染**的可行通道（呼应 12-08 期"实验真值缺口"的议题）。

---

## 相关笔记

- [[2026-12-11-Daily-Paper-Search-Report]]
- [[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]]
- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]]
