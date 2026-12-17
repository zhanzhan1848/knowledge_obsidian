---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [几何处理, 3D生成, TRELLIS, 结构化潜变量, SLat, 3D形变, 形变插值, 感知均匀, 基准, 评测, arXiv, 2026-12-17]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.27192
venue: arXiv preprint (cs.GR / cs.CV)
source: https://arxiv.org/abs/2612.27192
project: https://color.cvc.uab.cat/perceptual3dslider/
authors: David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Javier Vazquez-Corral, Anna Frühstück
affiliation: Adobe Research / Computer Vision Center (UAB) / Universitat Autònoma de Barcelona
---

# Perceptually Uniform Sliders for 3D Editing

> **来源**：arXiv [2612.27192](https://arxiv.org/abs/2612.27192)（v1, 2026-12-16 18:52 UTC, cs.GR）
> **作者**：David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Anna Frühstück（Adobe Research）, Javier Vazquez-Corral（CVC, UAB）
> **项目页**：https://color.cvc.uab.cat/perceptual3dslider/

---

## 一、问题定义

**指令式 3D 编辑**从文本提示返回**单个**编辑后资产 → 用户**无法控制指令被施加的强度**。

> 「让莲花开放」指定了**想要的变化**，而不是**该变化到什么程度**。

艺术家需要**细粒度控制** → 自然界面是**滑杆（slider）**，产生从原资产到编辑结果的**连续资产序列**。

### 滑杆的四个理想性质（本文的形式化）

| # | 性质 | 定义 |
|---|---|---|
| **(i)** | **端点保真** | $\mathcal{S}(0) = \mathcal{A}$，$\mathcal{S}(1) = \mathcal{B}$（精确复现两端） |
| **(ii)** | **保持** | 编辑意图之外的内容应尽可能接近 $\mathcal{A}$ |
| **(iii)** | **有效性** | 每个 $\mathcal{S}(s)$ 都应在视觉与几何上合理 |
| **(iv)** | **感知均匀** | $d(\mathcal{S}(s), \mathcal{S}(s+\Delta)) \approx \Delta\, d(\mathcal{A}, \mathcal{B})$，$d$ 为感知距离（本文用 **DreamSim**） |

### 现有 3D 形态插值方法的三个失败模式

1. **整资产重生成** → 无关部分漂移（违反 i、ii）
2. **局部编辑时会「吸附」到某一端**然后突变 → 中间态可能不真实（违反 iii）
3. **均匀的插值参数 ≠ 均匀的视觉变化**（违反 iv）

**实例**（论文 Fig. 2）：MorphAny3D 在滑杆**最后几步**才加上大部分药瓶；SemanticSlider3D 则在**第一步**就几乎全部加上。两者还都改变了架子的颜色与形状。

---

## 二、核心贡献

1. **免训练的 3D 编辑方法**：以编辑后的**图像**为条件，把输入资产与其提升（lift）版本**结合**，产出**忠实且局部化**的编辑
2. **感知均匀的 3D 滑杆**：把 3D 形态插值**重构为滑杆**（而非插值）→ 避免吸附、端点精确保持、支持**自适应采样**
3. **3D 滑杆专用基准**：含专门指标（指令遵循度、非编辑部分保持度、单调性、均匀性）

---

## 三、技术方案

### 3.1 预备：TRELLIS 的结构化潜变量（SLat）

TRELLIS 用**结构化潜变量**表示 3D 资产：$64^3$ 网格上的**活跃体素位置集合** $\mathbf{O}$ + 每个活跃体素 $p \in \mathbf{O}$ 附一个学习到的特征向量 $\mathbf{f}(p)$。

- **位置**提供空间骨架，**特征**编码局部几何与外观
- SLat 可解码为 **Gaussians / radiance fields / meshes**
- **两阶段生成**：
  - **Stage 1（structure）**：在 $16^3$ 网格上生成粗潜变量 $\mathbf{z}^{\mathrm{S}}$ → 解码得到活跃体素位置 $\mathbf{O}$
  - **Stage 2（feature）**：生成这些位置上的特征向量
- 每阶段用 **rectified flow** 模型，条件 $\mathbf{c}$ 为图像的 **DINOv2 token**（经 cross-attention 注入）

### 3.2 阶段一：图像引导的 3D 编辑

```
渲染 A → 图像编辑器按指令 c 编辑 → Ĩ0 → TRELLIS 提升 → B̃
                                                  ↓
                       对齐 B̃ 到 A（相似变换，由渲染与体素估计）
                                                  ↓
        比较 Ĩ0 与 I0 → 轮廓变化像素 + 颜色变化像素 → 沿相机射线投影到 3D
                                                  ↓
              体素分为三区：shape 区 / color 区 / preserved 区
                                                  ↓
                 区域混合 + 空间非均匀加噪 + SDEdit 精修
                                                  ↓
                            B（保留 A 的其余部分）
```

**关键洞察**：提升结果 $\tilde{\mathcal{B}}$ **遵循指令但不保留 $\mathcal{A}$ 的身份**（例：维京人背上的盾被移除）→ **只把它当作"编辑内容来源"**，而非直接当端点。

#### 三区划分

| 区 | 定义 |
|---|---|
| **shape 区** | 轮廓变化射线上，对齐后的提升**新增或移除**的部分 |
| **color 区** | 颜色变化关联的**可见体素** + 被判定为**同材质**的隐藏体素（→ 编辑也能到达视野之外的侧面） |
| **preserved 区** | 其余体素 |

#### 空间非均匀噪声（本文的技术核心之一）

简单区域混合会在边界留下不一致 → 用 **SDEdit 风格**精修组合后的潜变量，条件为 $\tilde{I}_0$ 的 DINOv2 特征。

**噪声按区域分配**（式 1）：

$$\mathbf{x}_{t'} = \mathbf{m}_{t'} \odot \big(\mathbf{x}_t - (t - t')\mathbf{v}_\theta(\mathbf{x}_t, t, \tilde{\mathbf{c}}_0)\big) + (1 - \mathbf{m}_{t'}) \odot \mathbf{x}_{t'}(\mathbf{z}_0)$$

$$\mathbf{m}_{t'}(p) = \mathbb{1}[t' \leq \tau(p)]$$

- $\mathbf{m}_{t'}(p)$ 选出**已达到其指定噪声水平**的位置
- **未被选中的位置沿自己的加噪路径前进**，为再生成区域提供**上下文**

**初始潜变量**（式 2）：

$$\mathbf{z}_0 = \alpha \odot \mathbf{z}_{\tilde{\mathcal{B}}} + (1-\alpha)\odot \mathbf{z}_{\mathcal{A}}$$

- $\alpha(p) \in \{0,1\}$：**来源掩码**，选资产
- $\tau(p)$：**噪声水平**，shape/color 区高，preserved 区低

**逐阶段的规则**：
- **structure 阶段**：$\alpha=1$（shape 区，从 $\tilde{\mathcal{B}}$ 起步）+ 高噪声 → **由模型决定新体素**；其余 cell 从 $\mathcal{A}$ + 低噪声。仅当 shape 区非空时运行
- **feature 阶段**：在 structure 阶段产出的体素上作用，每个体素取 $\mathcal{A}$ 或 $\tilde{\mathcal{B}}$ 中**最近体素**的特征

### 3.3 阶段二：把形态插值重构为滑杆

原始形态 $M(u),\ u \in [0,1]$；面向用户的滑杆 $\mathcal{S}(s) = M(\phi(s))$，$\phi$ 把滑杆位置映射到形态参数。

#### (a) 锚定帧（Anchored frames）

每个 TRELLIS 阶段从端点潜变量的混合初始化（式 3）：

$$\mathbf{z}_u = (1-u)\mathbf{z}_{\mathcal{A}} + u\,\mathbf{z}_{\mathcal{B}}$$

部分加噪后用 TRELLIS 去噪，噪声水平 **structure 阶段 $\tau_m = 0.8$**，**feature 阶段 $\tau_m = 0.7$**。

**区域 $\mathcal{R}$**：端点占据或特征不同之处，**膨胀两个体素**。
- $\mathcal{R}$ **之外**的潜变量位置沿**输入资产的加噪路径**前进（保持不变）
- $\mathcal{R}$ **之内**的位置被**再生成**
- **仅外观编辑**（体素结构不变）→ **只重跑 feature 阶段**

#### (b) 端点锚定注意力（Endpoint-anchored attention）

**与 MorphAny3D 等的关键差异**：self-attention **不是关注上一帧**，而是**关注两个端点本身**（式 4）：

$$\mathrm{SA}_u(\mathbf{x}) = (1-w)\,\mathrm{SA}(\mathbf{x}) + w\big[(1-u)\,\mathrm{SA}_{\mathcal{A}}(\mathbf{x}) + u\,\mathrm{SA}_{\mathcal{B}}(\mathbf{x})\big]$$

- $\mathrm{SA}_{\mathcal{A}}$ 使用**沿 $\mathcal{A}$ 自身加噪路径记录一次**的 keys/values（$\mathcal{B}$ 同理）
- $w = 0.2$
- **靠近两端时，速度被拉向端点潜变量**

**后果（三个关键性质）**：
1. **精确复现两端** → 保持物体身份，消除相邻步间的跳变
2. **帧间共享噪声**且**不依赖先前生成的中间帧** → 各帧**可独立、任意顺序**求值
3. 独立性 → **停靠点可按感知均匀间隔布置**

#### (c) 感知均匀停靠点

沿用 **UniSlider** 的自适应采样策略：

```
1. 选定滑杆位置 s_i = i/(G-1), i = 0..G-1
2. 从 A 与 B 差异最大区域为中心的视角渲染生成的帧
3. 用感知距离 d 计算每帧的"感知进度分数"
4. 拟合 u ↔ 感知进度的 单调 PCHIP 插值器
5. 反解插值器 → 对应等距进度目标 s_i 的形态参数 u_i
6. 每生成一帧就精化插值器 → 迭代直到得到 G 个停靠点
```

> **迭代过程**：新生成的帧持续改进插值器 → 采样自适应收敛。

---

## 四、算法复杂度

| 项 | 评估 |
|---|---|
| **编辑阶段** | 一次渲染 + 一次图像编辑 + **一次 TRELLIS 提升** + SDEdit 精修（2 阶段） |
| **形态生成** | **$G$ 次独立 TRELLIS 去噪**（每次 2 阶段）。**帧间无依赖 → 可并行** |
| **自适应采样** | 需迭代若干轮（每轮新增帧并精化 PCHIP），总生成帧数 > $G$ |
| **空间复杂度** | SLat 稀疏结构（$64^3$ 网格的活跃体素子集）+ DINOv2 特征缓存 + 两个端点的 self-attention KV 缓存（**各记录一次**） |
| **免训练** | ✅ **全部 training-free** —— 无需微调 TRELLIS |

---

## 五、实现难度与数值稳定性

| 项 | 评估 |
|---|---|
| **算法复杂度** | **中**。核心是 TRELLIS 潜空间的精细操作（区域分类、空间非均匀加噪、修改 cross/self-attention），**无新模型训练** |
| **数值稳定性** | ✅ 设计良好：<br>• **空间非均匀加噪**避免了全局加噪导致身份漂移<br>• **端点锚定注意力**把两端速度拉回端点 → 端点精确<br>• **帧间共享噪声 + 独立求值**避免了顺序依赖的累积误差<br>• **PCHIP 单调插值**保证进度单调 → 滑杆不回退 |
| **依赖项** | TRELLIS（SLat）、DINOv2、图像编辑器（现成）、DreamSim（评测用）、PCHIP 插值 |
| **风险** | 依赖 TRELLIS 的**内部潜空间结构**（改动 attention 实现）→ 升级 TRELLIS 时需适配；感知均匀性**依赖选定的视角**与感知度量 → 换视角可能不均匀 |

---

## 六、实验结论

### 6.1 基准（本文首创）

**首个 3D 滑杆基准**：3D 资产 + 编辑指令 + 专门指标：

| 指标维度 | 衡量 |
|---|---|
| **指令遵循** | 编辑是否符合指令 |
| **其余部分保持** | 非编辑区域是否被破坏 |
| **单调性** | 过渡是否单调推进 |
| **均匀性** | 过渡在感知度量下是否均匀 |

### 6.2 核心结果

| 项 | 结果 |
|---|---|
| **感知均匀性** | 按 **DreamSim** 接近**对角线**（理想）；MorphAny3D 与 SS3D 有**突然跳变** |
| **端点保真** | ✅ **完全重构**输入与编辑后资产（灰框）；其他方法**改变了两端**并沿轨迹产生非期望变化 |
| **编辑保真度** | **在所比较的 3D 编辑器中最高** |
| **均匀性 / 单调性** | 在基准上**优于**现有方法 |
| **跨模态表现** | 在基准上**外观与几何**两方面均改进 |

---

## 七、局限性

- **强依赖 TRELLIS**：需修改其 cross/self-attention 实现与 SLat 内部结构 → **可移植性受限**（论文称"易于移植到其他 3D 生成器"，但未验证）
- **需现成图像编辑器**：编辑质量受限于该编辑器
- **感知均匀性依赖视角与度量**：只在**选定的视角**与 **DreamSim** 下均匀
- **自适应采样需多生成帧**（> $G$）→ 成本高于固定 $G$ 步
- **局部编辑定位依赖提升质量**：若 TRELLIS 提升失败（例：盾牌被移除），三区划分会错
- **无 3D 真值**：中间态评估只能靠感知指标 + 人工判断

---

## 八、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 借鉴「**用空间非均匀噪声代替全局加噪**」 | 这是**保身份**的通用技巧：在需要大改的区域加更多噪声，需要保持的区域加很少 → 边界处不产生不一致。适用于任何"局部精修 + 保持其余部分"的编辑管线 |
| **P0** | 借鉴「**修改注意力以锚定端点，而非关注上一帧**」 | 把插值序列从**顺序依赖**改为**独立可求值** → 消除累积误差、支持并行、端点精确。代价是需要缓存两个端点的 KV |
| **P1** | 借鉴「**单调 PCHIP + 反解 → 自适应采样**」 | **参数均匀 ≠ 感知均匀**。这是把"等步长"翻译成"等感知变化"的标准做法（源自 UniSlider），可直接用于任何参数化编辑管线 |
| **P1** | 借鉴「**三区划分（shape / color / preserved）**」的粒度 | 把"编辑了什么"显式建模为体素级掩码，比"整图/整资产编辑"精细得多 |
| **P2** | 关注「**首次为 3D 滑杆建立基准**」 | 若需评估编辑管线，本文的**四维指标**（遵循 / 保持 / 单调 / 均匀）可直接借用 |
| **P2** | 关联 [[2026-12-17-AlignDeformer-Aligned-Deformation-Spaces]] | 两篇同日论文，一篇做**对齐的变形空间**（几何侧），一篇做**感知均匀的编辑滑杆**（交互侧）→ **互补，且可组合**：用 AlignDeformer 的对齐 code 做滑杆的中间态生成 |

---

## 九、相关笔记

- [[2026-12-17-AlignDeformer-Aligned-Deformation-Spaces]] —— 同日论文，互补
- [[2026-12-16-MATE-CAD-Mechanical-Assembly-Benchmark]] —— CAD 几何与机械关系评测
- [[2026-12-15-Dust-Small-Open-Models-3D-Assets-as-Code]]
- [[2026-12-17-RT-Sculpt-Real-Time-SDF-Sculpting]] —— 交互式几何编辑（几何侧）

---

## 十、原文摘录

```
We present perceptually uniform sliders for 3D editing, a training-free method that
turns a 3D asset and a text instruction into a continuous sequence of assets, where
equal slider steps produce equal perceptual change.

We lift the edited render of the asset to 3D and merge with the input, so that only
the regions touched by the edit are regenerated.

Each intermediate asset is generated independently and anchored to both endpoints.
Reproducing both endpoints exactly preserves object identity and removes jumps between
adjacent steps.

Because each intermediate asset is generated independently of its neighbors, stops can
be placed at perceptually uniform intervals.
```
