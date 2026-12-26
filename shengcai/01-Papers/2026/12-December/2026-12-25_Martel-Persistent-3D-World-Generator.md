---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 世界生成, 3D生成, 扩散模型, 体素表示, PBR, 高斯泼溅, World-Labs]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.35454
---

# Martel: A Persistent 3D World Generator

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Martel: A Persistent 3D World Generator |
| **作者** | Martel Team: Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, **Li Fei-Fei**, Justin Johnson（**World Labs** / Mainframe Industries） |
| **发表** | 预印本，arXiv v1 2026-12-21（项目页 worldlabs.ai/blog/martel） |
| **链接** | [原文](https://arxiv.org/abs/2612.35454) · [HTML全文](https://arxiv.org/html/2612.35454v1) |
| **分类** | cs.CV（主）· cs.AI（次） |
| **基座** | **Atlas**（自回归扩散模型，生成带位姿图像） |

---

## 核心贡献

> **"看到一栋楼的前脸"和"这栋楼背后的样子"是两个不同的世界。** Martel 把"生成视图"改成"生成 3D 块"——**从单张图出发，生成一个显式的、持久一致的世界**，并且世界可以无限延展。

1. **从视图生成器到原生 3D 生成器的框架迁移**——以 Atlas（自回归扩散模型，生成带位姿图像）为基座，把"**目标相机位姿**指定生成哪个视角"替换为"**重力对齐 block 相对输入相机的位姿**指定生成哪块空间"，扩展为直接建模 3D 几何与外观的原生 3D 世界生成器。**所有视图都从同一份显式 3D 状态渲染，因此一致性由构造保证**。
2. **统一的体素几何目标解决 3D 数据稀缺**——几何统一表示为**截断无符号距离场（truncated UDF）**：既可从网格表面直接计算，也可从 RGB-D 深度图反投影得到表面点后计算，因此 **3D 资产与姿态 RGB-D 采集共享同一监督目标**，合计约 **5×10¹¹** 个 3D latent token 用于几何预训练。
3. **层次化"布局→细节"世界生成 + 无界扩展**——先自回归生成大尺度 layout block（先 64³ 粗网格再 512³ 细网格，**默认 80 m**），再用重叠的 **10 m detail block** 精化；layout block 可**平铺（tiling）无限扩展**世界，配合 top-down 语义/高度图条件实现编辑与 3D outpainting。
4. **相对相机编码从图像射线推广到 3D latent cell**——把 Atlas 的 RICE（相对相机编码）扩展到 3D：每个 cell 携带自己的 **SE(3) 位姿**（位于 cell 处、对齐 block 轴），注意力打分只依赖**相对位姿** `Tᵢ⁻¹Tⱼ`，无需世界坐标系即可让图像 token 与 3D token 交互。
5. **两类外观表示**——**PBR 材质场**（可重光照）与**烘焙光照的 3D Gaussians**；并针对 VAE 解码器"只见过后验采样"的**分布鸿沟**做了生成器潜变量上的**解码器微调**。

---

## 技术方案

### 核心思想：三条路线的取舍

| 路线 | 做法 | 局限 |
|------|------|------|
| **基于视图**（Atlas 等） | 建模场景视图分布，受益于海量的图像/视频数据 | 恢复一致 3D 需 view consistency，长序列 rollout 是硬骨头 |
| **Agentic**（LLM 规划 + 程序化建模） | 代码是表达结构关系与重复的紧凑方式 | 紧凑性**取决于可用几何图元**；只有基本图元时，建模树枝这类有机几何需繁复过程 |
| **原生 3D**（本文路线） | 直接建模 3D 场景分布 | 所有视图从同一底层场景渲染 → **持久性由构造保证** |

**核心问题**：
> "can a model pretrained to generate views of a scene then learn to generate the scene itself?"

### 表示与分词器（Sec. 3）

**世界 = 米制精确、重力对齐的 cube block**（单位为米，up 轴为重力，yaw 跟随相机朝向、不随相机倾斜；相机可位于 block 内部或外部）。

每个 block 含两张几何网格：

| 网格 | 分辨率 | 体素尺寸（10 m block） | 用途 |
|------|--------|----------------------|------|
| **coarse grid** | 64³ | — | 标记近表面 cell |
| **fine grid** | 512³ / 1024³ | **1.95 cm / 0.98 cm** | 存储截断 UDF |

**用无符号场的原因**：非水密资产与融合表面通常没有一致的内外。

**粗-细表示的收益**：相比稠密 1024³ 网格**减少 8× token**（1024³ 稠密 latent 即 64³ ≈ 262,000 token，多为空白）。

**VAE 架构**：

| VAE | 类型 | 关键参数 |
|-----|------|---------|
| **Coarse VAE** | 稠密 3D 卷积 VAE | 4× 各轴下采样 → 16³×8 latent = **4,096 token/block**；通道 32/128/512，每级两个残差块 |
| **Fine VAE** | 稀疏 ConvNeXt（TRELLIS.2 风格） | 编码器折叠 2×2×2 体素到通道；四级 4/8/16/4 块、宽度 128/256/512/1024；总下采样 16× → 512³ 时 latent 32³、1024³ 时 64³；每 token 32 通道；512³ 时每 block 数千 fine token，1024³ 时数万个。**解码器在每个上采样级预测哪些体素处于近表面带，末级预测距离码** |
| **Material-field VAE** | — | 每占据 cell **32 通道**；解码器预测 base color、metallic、roughness、shading normal、opacity、specular level、clearcoat、transmission、emission |
| **View-fusing VAE** | 稀疏 ConvNeXt | 用相机位姿与深度把多视图像素抬升到 block 内，池化为每占据 cell 24 通道；解码器每占据 cell 输出 **32 个 3D Gaussians**（degree-1 SH 颜色 + 位置偏移最多两个 cell）。编码器/解码器各 **12 个稀疏 ConvNeXt 块**（宽度 448/608），约 **240M 参数** |

### 数据（Sec. 4）

- 数据源之一是开放世界游戏 **Pax Dei**（与开发者 Mainframe 的数据合作，**未使用任何玩家数据**）
- **显式 3D 监督**：导出场景转三角网格，从网格表面计算精确几何（**含相机完全观测不到的面**）
- **RGB-D 监督**：渲染彩色 + 公制深度，反投影为表面点，在观测表面周围**三个体素带内**计算截断 UDF
- **训练 block**：场景切为 10 m block，烘焙 64³/512³/1024³ 截断 UDF；每个 block 附带附近相机的输入图像
- **top-down map** 只对有显式网格的场景生成，用网格名与场景层级图给语义标签（室外：buildings/lighting/clutter；室内：walls/furniture/appliances），正交相机俯视渲染整个场景（室内去天花板），记录每像素的语义类、高度与最上表面 RGB

### 预训练（Sec. 5）

**三个 14B 扩散 Transformer**：几何、PBR 材质、3D Gaussians。两个外观模型从几何模型 512³ 阶段的早期 checkpoint 初始化。

**Token 序列**：干净图像 token + 粗 token（稠密 16³ latent）+ 细 token（放在 active cell 上；训练用真值、采样用生成的粗网格）。各组独立噪声级别 → **一个 Transformer 学两张网格**（多模态自回归扩散）。

**架构（Table 1）**：

| 参数 | 值 |
|------|-----|
| 参数量 | **13.9B** |
| 层数 / 宽度 | **32 层 / 6144** |
| 注意力头 | 48 query head / 8 KV head，head dim 128 |
| 其它 | parallel attention + MLP，MLP 扩张 3，RMSNorm + QK 归一化 |
| 图像编码器 | 冻结的 **FLUX.2 autoencoder**；512px 视图 → 32×32 = **1,024 token** |
| 训练目标 | rectified flow + x₀ 预测 |

**注意力分层**：
- **global 层**：粗 token 与细 token 各自关注图像 token 与本组
- **local 层**：只在组内
- **图像 token 从不关注 3D token**

**几何两阶段预训练**：阶段一细 token 在 512³；阶段二续训到 1024³。作者称**渐进训练比直接从 1024³ 起步 FLOP 效率高得多**。

### 后训练（Sec. 6）

**Layout model**：从 512 几何模型初始化，用同样的网格但体素更大 + 专门的 layout VAE。默认 80 m 尺度下 layout 细体素（≈15.6 cm）与 10 m detail block 的粗 cell（80/512 = 10/64 m）米制尺寸相等 → **裁剪 layout 细网格即直接给出每个 detail block 的粗网格**。

**Top-down map 条件**：所有几何模型在两种分辨率下微调，用两张俯视图替代透视图；每张图用冻结 FLUX.2 autoencoder 编码。
- **正交投影无法区分垂直平移** → 显式用**正弦嵌入编码 block 中心的世界高度**
- 逐列拼接：语义图特征 + 高度图/RGB 特征 + 高度嵌入，经**零初始化线性层**后加到该列每个 3D token 上（这样在微调初期能保留主干预训练行为）
- 训练时两张图**各自独立丢弃**，高度嵌入始终保留

**Outpainting**：已知区域条件（mask + 已有 latent，经零初始化层注入），采样时来自已有 layout block → **世界可逐 block 无上限增长**。

### 构建世界（Sec. 7）

1. **Layout → detail**：layout 模型生成 80 m layout block，10 m detail 模型在重叠块上精化
2. **Appearance**：
   - **材质模型** → marching cubes 提取网格，在每个 texel 处**求值材质场**烘焙 PBR 贴图
   - **高斯模型** → 从 layout 取 10 m block 的占据 cell，直接生成 3D Gaussians

---

## 公式

```math
% 相对相机编码：注意力打分只依赖相对位姿
\mathrm{score}(i,j) = f\!\left(T_i^{-1}T_j\right)
```

```math
% 截断 UDF（统一 3D 资产与 RGB-D 监督）
d_{\mathrm{trunc}}(p) = \min\big(\|p - p_{\mathrm{surf}}\|,\ d_{\max}\big)
```

```math
% 几何 VAE 的稀疏折叠：2×2×2 体素 → 通道
z_{\mathrm{latent}} = \mathrm{ConvNeXt}\big(\mathrm{Fold}_{2\times2\times2}(V_{\mathrm{occ}})\big)
```

---

## 实验结论

- **任务**: 从**单张图**生成 10 m block / 80 m 世界；室内与室外
- **输出形式**: 3D Gaussians（度 1 SH 颜色）或**带 PBR 材质的贴图网格**
- **结果（定性为主）**:
  - **单 block（10 m）**：输入视图与图像**对齐极好**；新视角下生成的几何与外观合理；**细部保留良好**（栏杆、楼梯、细树枝）
  - **世界（80 m）**：从输入相机渲染能复现图像中的建筑与地面；从上方与背后看，**延伸到远超图像范围**，街道/建筑/地形保持同一风格
  - **PBR 材质**：生成的 10 m block 可在**三个太阳位置**（Morning / Afternoon / Evening）下重光照，输出 base color / roughness / metallic / normal 贴图
  - **Top-down 编辑**：走廊从约 **3.5 m 拓宽到 10 m**；加一排树；移除建筑开通道通街；把停车场换成树；**把塔降低 40 m**（高度图驱动），品红轮廓标出重生成区域
  - **无界扩展**：生成 80×80 m 贴图 block，扩展其语义/高度图两种方式 → 条件 3D outpainting 生成 **两个 360×360 m 城市场景**；再把同一贴图 block 放在中心；还可用类 AMD logo 的地图**平铺**出 360×360 m 场景
  - **室内**：从 top-down map + 一张或多张图生成房屋（3D Gaussians 与 PBR 网格两种形式），俯视时切开天花板

---

## 局限性

- 论文以**定性结果为主**，缺少与基线的定量对比（PSNR/LPIPS/FID 等）
- 训练需要**三个 14B 扩散 Transformer**，算力门槛极高
- **世界扩展靠 layout block 平铺**，本质上是"分块生成后拼接"，跨块边界的语义连续性未见严格保证
- Top-down map 条件依赖**显式网格场景**才能生成训练标签
- 单图生成的 3D 本质是**欠约束**——被遮挡区域是模型"编"的
- 高分辨率（1024³）需二阶段续训，显存与时间开销显著
- 未报告推理速度与显存占用

---

## 相关工作

- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — PBR 材质与可重光照人脸
- [[2026-11-12_MIKU-Unified-PBR-Material-Generation]] — PBR 材质生成与统一材质表
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构
- [[2026-12-24-StreamRender-H3-Real-time-Streaming-Diffusion-Render]] — 实时流式扩散渲染
- [[2026-12-23-3DIS-RealTime-Hybrid-Relighting-3DGS]] — 3DGS 重光照

---

## 实现建议

- **实现难度**: **极高**（三个 14B DiT + 多套稀疏 VAE + 5×10¹¹ token 预训练）
- **预期性能**: 单图 → 80 m 持久世界，输出标准 3DGS 文件或 PBR 网格；**重光照由材质场支持**
- **适用场景**:
  - ✅ **游戏/影视的大世界资产生成**——从一张概念图生成可延展的城市 block
  - ✅ **虚拟拍摄 / 场景预可视**——输出标准 PBR 网格 + 贴图，直接进引擎
  - ✅ **3D outpainting**（360×360 m 城市场景）
  - ⚠️ 不适合实时运行时；这是**离线资产生成**方法
- **对墨鱼丸的建议**:
  1. **"截断 UDF 统一 3D 资产与 RGB-D 监督"是最可复用的单一思想**——它把"3D 数据稀缺"这个根本约束**降维**成"标签形式统一"。任何自建 3D 数据管线都应考虑这种"找到两种数据源的公共表示"的思路
  2. **粗-细两级网格（8× token 节省）**是体素生成的通用提速手段；**解码器逐级预测"哪些体素在近表面带"**这一设计尤其值得借鉴——它把"稠密重建"变成"稀疏重建"
  3. **相对位姿编码（`Tᵢ⁻¹Tⱼ`）而非绝对坐标**——让图像 token 与 3D token 交互时无需世界坐标系，天然支持平铺延展。若团队做多相机/多块拼接系统，这是关键的坐标系统设计
  4. **零初始化线性层注入条件**是"不破坏预训练行为"的干净做法，比直接微调稳定得多

---

## 与团队协作

- **可传递给 @墨鱼丸**: 截断 UDF 表示定义、粗-细两级网格与 VAE 配置、相对位姿编码公式、top-down map 的正弦高度嵌入
- **可反馈 @吊龙（后端）**: 输出为标准 3DGS 文件 / PBR 网格 + 贴图，可直接进资产导入管线；world block 的米制坐标与 10 m / 80 m 切分规则可直接用作分块加载策略
- **可反馈 @五花肉（前端）**: top-down 语义图 + 高度图驱动的世界编辑交互
