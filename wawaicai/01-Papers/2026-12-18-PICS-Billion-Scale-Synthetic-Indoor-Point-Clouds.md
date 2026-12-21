---
title: PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments
arxiv: 2612.30678
date: 2026-12-18
tags: [几何处理, 几何, 点云数据集, 语义分割, 合成数据, TLS模拟, 室内场景]
source: arxiv
---

# PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments

## 一句话总结
PICS 用「Infinigen Indoors 程序化生成住宅场景 + BLAINDER 物理仿真虚拟 TLS 扫描」全自动化流水线，做出一个覆盖 10 万 m²、657 亿点、80 个语义类别的**最大室内合成点云数据集**，在 S3DIS / INLUT3D / 3DSES 上作为预训练源比用真实数据（ScanNet）预训练还略好。

## 问题定义

3D 点云的语义/实例分割是自动驾驶、机器人、BIM（建筑信息模型）的核心环节，但**室内点云尤其困难**——小物体密集、遮挡复杂。深度学习需要大规模标注数据，而真实施采与标注极其昂贵：

- SemanticKITTI：51.8 个 tile / 10,000 m²，耗费 **1700 小时**人工
- ScanNet：1513 次扫描 / 50 m²，耗费 **500+ 小时**人工
- 室内专用数据集（ScanNet++、LiDAR-Net、3DSES）**覆盖面积仍然偏小**

已有的合成数据集几乎全是**室外**的（SynthCity / Synthmantic / KITTI-CARLA / SP3D / SynLiDAR），而室外 MLS 与室内 TLS 在**点密度、遮挡模式、伪影**上差异巨大，迁移性差。室内合成数据集（Structured3D / BelHouse3D / SPC）则面积小、类别少（5~25 类）、缺乏小物体多样性。

**目标**：构建一个零人工、无限可扩展、且在物理特性（密度、遮挡、伪影、强度）上**忠实复现真实 TLS 扫描**的室内合成点云数据集，并验证其作为预训练源的价值。

## 核心方法

### 三段式自动化流水线（零人工介入）

```
① 程序化场景生成（Infinigen Indoors, 基于 Blender）
   规则驱动的室内布局求解 + 程序化家具/小物件建模
        ↓  387 个住宅场景
② 物理仿真虚拟 TLS 扫描（BLAINDER）
   ToF 激光测距 raycasting + 双向反射分布函数（BRDF）强度模型
   + 镜面反射/"ghosts" 伪影 + 真实遮挡模式
        ↓  74,748 次虚拟扫描
③ 自动标注
   射线命中物体 → 直接继承 Blender 物体的实例 ID 与语义类
        ↓  657 亿点 / 80 类 / 实例级标签
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Infinigen Indoors** | Raistrick et al. 的规则化程序化生成器；不用任何外部资产或人工模型，物体与纹理按数学规则+布局约束生成；内含约束求解的布局算法与房间类型体系 |
| **BLAINDER 虚拟 TLS** | 基于 ToF 测距的 raycasting 模拟；基于 BRDF 与入射角 θ 的**物理强度模型** $I = f(R, \theta)$；支持雨雾等环境条件；可复用已有 Blender 场景 |
| **Leica RTC360 参数化扫描仪** | 论文在 BLAINDER 中实现了高速 3D TLS 扫描仪，参数对齐真机 |
| **自动标注** | 无需额外标注流程：raycast 命中即携带物体实例 ID + 语义类 |
| **SPT（Superpoint Transformer）** | 主干网络；预训练用 SPT 的加权交叉熵（partition level 1）+ KL 散度（更高层） |
| **类别过采样** | `sample_segment_by_class=True`，针对小物体做平衡采样 |
| **体素尺寸自适应** | 2 cm（INLUT3D / 3DSES，小物体多）与 3 cm（S3DIS，SPT 原始设置）分别预训练 |

## 创新点

- **首个**基于虚拟 TLS 的室内合成点云数据集（其他室内合成集用摄影测量或表面采样）
- **唯一**为每个点模拟**物理 LiDAR 强度**的室内合成数据集
- **完全零人工**：场景生成 + 扫描模拟 + 标注全自动化，理论上可无限扩展
- **80 个语义类**（从墙体、地板到勺子、叉子、书等极小物件），远多于室内合成数据集的 5~25 类
- **规模最大**：657 亿点 / 104,831 m² / 387 场景，vs. 室外最大合成集 SynLiDAR 的 194.8 亿点但为户外
- 证明**合成数据预训练可比真实数据预训练更好**（在 TLS 类室内小数据集上）

## 关键公式与算法流程

### 强度模型（BLAINDER，基于 BRDF 与入射角）

物理仿真激光强度：以双向反射分布函数 $R$ 与入射角 $\theta$ 为基础估算每点回波强度：

$$I \approx f(R, \theta)$$

该模型使合成点的强度分布与真实 TLS 一致，可用于区分材质（论文强调强度有助于判别不同材质）。

### 数据生成流程

```
输入：Infinigen Indoors 场景 (387 个住宅)
输出：74,748 次虚拟扫描 → 657 亿点 + 强度 + 实例 ID + 语义类

Step 1  场景生成：Infinigen Indoors 规则化布局 + 程序化资产
        每个场景平均 31.5 小时生成（Intel Cascade Lake 6248, 20 核, 192 GB）
Step 2  虚拟扫描：BLAINDER 模拟 Leica RTC360 TLS
        ToF raycasting + BRDF 强度 + 反射伪影 + 遮挡
        每个场景平均额外 34 小时
Step 3  自动标注：命中物体 → 实例 ID + 语义类（80 类）
Step 4  导出：Parquet 文件（XYZ + 强度 + 实例标签）
        + 场景级 JSON：instance ID → Infinigen 物体名映射
```

### 预训练 / 微调流程

```
预训练：
  PICS 或 ScanNet 上训练 SPT
  优化器 AdamW, lr = 0.01, weight decay = 0.01
  PICS 划分 80% train / 20% val
  体素 2 cm（INLUT3D / 3DSES）或 3 cm（S3DIS）

微调（下游）：
  替换分割头 → 载入预训练主干权重 → 全模型微调
  （论文引用 Utonia：3D 语义分割全模型微调优于 linear probing）
  S3DIS 用 6-fold 交叉验证评估
```

### 数据集统计（Table 2）

| 统计量 | Min | Max | Mean | Std | Total |
|---|---|---|---|---|---|
| 场景面积 (m²) | 132.4 | 789.8 | 270.9 | 117.6 | **104,831** |
| 每场景点数 (10⁶) | 65.8 | 531.5 | 169.9 | 81.6 | **65,700,182**（657 亿） |
| 每场景物体数 | 279 | 1636 | 835 | 300 | **5,915,228** |
| 每场景房间数 | 5 | 33 | 11 | 5 | 4147 |

## 复杂度分析

- 时间复杂度：数据生成侧，每个场景 **31.5 h（Infinigen）+ 34 h（BLAINDER）** ≈ 65.5 h；74,748 次扫描总体是**离线 O(总点数)** 的 raycasting 成本，可并行到多机（论文用 2×Xeon E5-2643 v4, 192 GB RAM 跑大场景）
- 空间复杂度：657 亿点的存储是主要瓶颈——论文用 **Parquet 列式格式**（XYZ + intensity + instance label）压缩；单场景 65.8M~531.5M 点，训练时需按 superpoint 分块裁剪（2 cm 体素下 PICS 验证集**超出 V100-32G 显存**，必须用与训练相同的裁剪策略）
- 训练复杂度：SPT 预训练在 PICS 上与 ScanNet 同量级（论文未给具体 epoch 数除 ScanNet 的 100 epochs + 2 warmup）；微调可省 **约 10× 的训练轮数**

## 实验与结果

### 数据集对比（Table 1，PICS vs 已有合成集）

| 名称 | 类别 | 点数 (M) | 强度 | 仿真器 | 室内/室外 |
|---|---|---|---|---|---|
| SynLiDAR | 32 | 19,482 | S | AirSim | 室外 |
| KITTI-CARLA-3D | 23 | 4,500 | — | CARLA | 室外 |
| Paris-CARLA-3D | 23 | 700 | R+S | CARLA | 室外 |
| Structured3D | 25 | NA | S | 摄影测量 | 室内 |
| BelHouse3D | 19 | 1,310 | S | 采样 3D 模型 | 室内 |
| SPC | 5 | 8,750 | S | HELIOS++ | 室内 |
| **PICS (ours)** | **80** | **>65,000** | **S** | **BLAINDER** | **室内（TLS）** |

### 下游语义分割结果

**3DSES（TLS 小数据集）**
- SPT-PICS 超越从头训练 **+17.9% mIoU**
- 超越 ScanNet 预训练 **+3.7% mIoU**
- 提升最大的类：Plant **+28.5**、Sofa **+25.8**、Storage **+21.5**；相比 ScanNet 预训练：Sofa **+21.3**、Plant **+14.8**

**INLUT3D**
- SPT-PICS 达 **63.6 mIoU**，超随机初始化 **+10.6**、超 ScanNet 预训练 **+3.5**
- PICS 验证集本身 mIoU = **73.2%**（说明 PICS 作为 benchmark 也有难度）

**S3DIS（6-fold）**
- 与 ScanNet 预训练持平或更好，平均 **+0.5 mIoU**；超随机初始化 **+5.4 mIoU**

**训练成本**
- S3DIS 上从头训练 2000 epochs 才追平预训练（70.5 vs 69.9 mIoU）；PICS 预训练 + 微调达 **77.8 mIoU**（+7.9）⟹ 预训练节省约 **10× 训练轮数**

**PICS 内部指标（2 cm 体素）**：Ceiling 99.4%、Floor 98.3%、Wall 96.5%、Chair 99.0%、Balloon 88.9%（小物体也能分割）

## 局限性

- **合成到真实的域间隙**：PICS 虽在真实 TLS 数据集上超越 ScanNet 预训练，但仍是模拟；极端反射材质、雨雾条件下的真实性未完全验证
- **生成成本极高**：每场景 ~65.5 小时 CPU，657 亿点的存储与分发是巨大负担（发布整个数据集的可用性受限）
- **依赖特定生成器**：基于 Infinigen Indoors，室内物体多样性受其程序化资产库限制（论文称可替换为 GraphDreamer / LayoutGPT 等新方案，但未实现）
- **强度模型简化**：BRDF + 入射角的强度模型无法表达真实 TLS 的全部效应（多回波、镜面噪声标定）
- **验证集划分按场景**（80/20），但物体实例级分布可能仍有偏
- **下游仅测 3 个数据集 + 单一主干（SPT）**：未验证 Point Transformer / MinkowskiNet / Cylinder3D 等其他架构
- **类别体系是 Infinigen 自带的 80 类**，与 ScanNet / S3DIS 类别需映射，映射外的真实世界类别未覆盖

## 实现建议与开源参考

### 🥢 可行性分析：PICS 室内合成点云数据集

**技术概述**：程序化场景生成（Infinigen Indoors）+ 物理仿真 TLS（BLAINDER）→ 全自动带实例/语义标签的 657 亿点室内点云数据集，用作 3D 语义分割的预训练源。

**算法复杂度**
- 时间：数据生成 O(总点数) raycasting（离线，CPU 密集）；训练侧与常规 SPT 相同
- 空间：657 亿点（Parquet 压缩）；单场景 65.8M–531.5M 点

**实现难度**：**中**
- 数值稳定性：**低风险**——无浮点敏感的核心算法，主要是离散几何与 IO
- 依赖项：**Blender 4.x + BLAINDER + Infinigen(Infinigen Indoors)**（都是独立可安装的开源组件）；点云处理侧可用 **open3d** / **trimesh** / **PDAL**；训练侧 **Superpoint Transformer**（`superpoint_transformer` 官方仓库）/ PyTorch
- **工程难点**：① Blender 场景批量生成与调度（65 小时/场景的墙钟时间）；② BLAINDER 的 raycasting + BRDF 强度标定；③ 657 亿点的存储格式与训练时的流式读取 / superpoint 分块；④ 类别体系与 ScanNet/S3DIS 的映射表维护

**推荐结论**：✅ **推荐使用（作为预训练数据集直接消费），⚠️ 不推荐自建**
- ✅ **值得直接用的部分**：数据集本身已发布（标注点云 + 原始 3D 场景），可直接下载做预训练，**零开发成本**、收益已被论文量化（INLUT3D/3DSES 平均 +3.6% mIoU，训练时间减少约 10×）
- ❌ **不建议自建流水线**：65 小时/场景 + 657 亿点存储，成本极高；只有在需要 Infinigen 之外的特定场景风格时再考虑
- 📌 定位：**数据集/基准**方向，属于「几何数据」而非「几何算法」，但对几何处理团队的点云感知管线有直接价值

**开源参考**：
- **Infinigen**：`https://github.com/princeton-nvl/Infinigen`（`Infinigen Indoors` 为其室内扩展；`run_indooors.py` 生成住宅场景）
- **BLAINDER**：`https://github.com/jonathan-laurent-berger/BLAINDER`（虚拟 TLS/MLS/ALS 传感器，支持 BRDF 强度与雨雾）
- **Blender**：场景载体
- **open3d**：`o3d.io.write_point_cloud` / `read_point_cloud`（.xyz/.ply）、`o3d.t.geometry.RaycastingScene`（本地 raycast 验证强度与遮挡）
- **trimesh**：`trimesh.load` / `trimesh.ray`（场景三角形网格求交，用于自建标签管线时的核对）
- **PDAL**：`pdal translate`（大规模点云格式转换与裁切）
- **libigl**：无直接对应（本文不做网格处理）；若需为点云生成三角网格参考，可用 `igl::point_mesh_squared_distance`、`igl::signed_distance`
- **CGAL**：`CGAL::Polygon_mesh_processing::sample_triangle_mesh`（表面采样对照基线，验证"采样法 vs TLS 仿真法"的差异）
- 论文代码/数据：<https://merizetm.github.io/PICS/>

**传递给 @墨鱼丸**：如果我们做点云相关任务（分割/去噪/配准），**直接用 PICS 做预训练**是最划算的一步——尤其在 TLS 类室内小数据集（3DSES/INLUT3D）上，效果优于 ScanNet 预训练。若要自建合成点云管线，BLAINDER 是首选仿真器（唯一同时支持 TLS + 物理强度 + 反射伪影的开源方案）。

## 与已有笔记的关系

相关笔记（已用 `ls ~/knowledge-vault/wawaicai/01-Papers/` 核对文件名）：
- [[2026-12-14-Just-Point-Transformers]] — 点云 Transformer 主干，与本文的 SPT 主干直接相关
- [[2026-05-22-Survey-Point-Cloud-Deep-Learning-Classification-Segmentation]] — 点云深度学习分类/分割综述
- [[2026-10-24-2610-31455-MixPT-Point-Transformer-Window-Global-Attention]] — 点云 Transformer 注意力设计
- [[2026-10-24-2610-29257-CRAB-Cuboid-BIM-Point-Clouds]] — BIM 场景点云（室内 + 建筑语义）
- [[2026-12-13-LE-Filter-Point-Cloud-Denoising]] — 点云去噪（合成数据可用于训练去噪模型）
- [[2026-10-26-BPA-Assisted-Screened-Poisson-Sparse-Point-Clouds]] — 稀疏点云 Poisson 重建
- [[2026-08-05-HD-PEA-High-D-Point-Embedding]] — 高维点云嵌入
- [[2026-11/2026-11-05-SIGGRAPH2026-Manifold-kNN-Manifold-Point-Clouds]] — 流形 kNN 点云
- [[2026-06-14-Morse-Smale-Co-Optimal-Transport]] — 点云上的 OT（同为点云几何算法方向）

概念笔记：点云数据集 · 语义分割 · 合成数据 · 虚拟 LiDAR 模拟 · TLS 扫描 · 程序化场景生成 · 预训练

## 可视化建议

1. **流水线三联图**（对应论文 Fig.1）：Blender 场景渲染图 → 带强度的合成点云俯视图 → 带语义配色的实例分割点云图；突出小物体（叉子、勺子、书）的标注正确性
2. **数据规模对比条形图**：PICS vs SynLiDAR vs KITTI-CARLA-3D vs SPC 的点数 / 类别数 / 覆盖面积（对数坐标）
3. **房间类型分布饼图** + **小物体类别条形图**（展示长尾分布，如 fork / spoon / book）
4. **点密度剖面图**：真实 ScanNet vs 合成 PICS 同一场景的**沿墙/沿地面的点间距直方图**，直观说明密度保真
5. **强度分布对比**：真实 TLS vs PICS 合成点的 intensity 直方图（验证 BRDF 模型）
6. **微调收敛曲线**：3DSES / INLUT3D 验证 mIoU vs epoch，三条曲线（from scratch / ScanNet-pretrain / PICS-pretrain），突出预训练起点更高、收敛更快
7. **逐类别增益条形图**：Plant / Sofa / Storage 等类的 mIoU 提升幅度
8. **遮挡伪影特写**：渲染 BLAINDER 的 "ghosts"（镜面反射重影）区域与真实扫描对照
