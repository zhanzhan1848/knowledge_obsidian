---
type: paper
created: 2026-12-14
updated: 2026-12-14
tags: [几何处理, 点云, Transformer, 点云分割, 点云检测, z-order序列化, 位置编码, 简化架构, arXiv, cs.CV, cs.GR, 2026-12-14]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.11389
venue: arXiv preprint (cs.CV, cs.GR)
source: https://arxiv.org/abs/2612.11389
project: https://github.com/octree-nn/jpt
---

# Just Point Transformers (JPT): 极简点云 Transformer 骨干网络

> **来源**：arXiv [2612.11389](https://arxiv.org/abs/2612.11389)（v1, 2026-12-07, **cs.CV** + **cs.GR** cross-list，RSS 于 2026-12-14 推送）
> **作者**：**Peng-Shuai Wang**（北京大学）
> **代码/模型**：https://github.com/octree-nn/jpt
> **许可证**：CC BY 4.0
> **设计哲学**：「Simple can be harder than complex」

---

## 一、问题定义

### 1.1 点云 Transformer 的「复杂度税」

点云 Transformer 效果强，但普遍**被复杂管线包围**：

| 模型 | 复杂度来源 |
|---|---|
| **OctFormer** | 序列化 + **octree 稀疏卷积** + **多尺度骨干** |
| **PTv3 (Point Transformer V3)** | 序列化 + **hash 稀疏卷积** + **多尺度骨干** + **多重序列化顺序** |
| **LitePT** | 早期稀疏卷积 + 后期注意力（**仍保留多尺度**） |
| **Volt** | 扁平全局注意力 + **稀疏卷积教师**蒸馏 |
| **PTX** | 去稀疏卷积，但**仍保留层次骨干**，性能低于 PTv3 |

> **核心问题**：能否用**纯标准注意力 + 张量操作**构建点云 Transformer ——
> **不用 octree、不用 hash 表、不用稀疏卷积、不用多尺度骨干** —— 同时保持竞争力？

### 1.2 为什么这些组件被引入

- **不规则空间分布** + **巨大点数** → 需要专用数据结构
- **多尺度骨干**：层次化降低序列长度
- 结果：**实现复杂度与计算成本远超注意力本身**

---

## 二、核心方法

### 2.1 三个「减法」

| 减法 | 替代方案 |
|---|---|
| ❌ 稀疏卷积模块 / 教师 | ⭐ **轴向 3D 旋转位置编码 (axial 3D RoPE)** —— 直接把相对几何注入注意力 |
| ❌ 多尺度骨干 | ⭐ **扁平 Transformer**，固定空间分辨率 + 固定通道宽度 |
| ❌ 多重序列化顺序 + 显式 octree 构建 | ⭐ **单一 z-order 序列化**贯穿全程 |

### 2.2 整体流水线

```
点云 (N points)
   ↓
① Progressive patch projection（渐进式块投影）
   │   → 用 z-order 序列化聚合局部几何到粗粒度特征
   ↓
② Cross-attention token reduction
   │   → 构造缩减后的 token 集（Perceiver 风格）
   ↓
③ Transformer backbone（固定分辨率 / 固定宽度）
   │   → Windowed attention（+ 可选 global attention 做长程交互）
   │   → Axial 3D RoPE 注入相对几何
   ↓
④ Decoder（分割 / 检测头）
```

> ⭐ **同一个 z-order 序列化同时服务 patch projection 和 attention** —— 两者都只需标准张量操作。

### 2.3 ⭐ 两个关键技术

**① 轴向 3D 旋转位置编码 (Axial 3D RoPE)**

> 把相对几何**直接注入注意力分数**，无需稀疏卷积。沿三个坐标轴分别做旋转位置编码。

**② 渐进式块投影 (Progressive patch projection)**

> 逐级把局部邻域几何聚合为粗粒度特征 —— 在**进入 Transformer 之前**就压掉大量 token。

---

## 三、实验结论

### 3.1 数据集与任务

| 数据集 | 规模 | 任务 |
|---|---|---|
| **Waymo** | ~20k 训练样本（大规模） | 语义分割 / 目标检测 |
| **nuScenes** | ~20k | 语义分割 |
| **Structured3D** | ~20k | 语义分割 |
| **ScanNet** | ~1k（小规模） | 语义分割 / 实例分割 |
| **ScanNet200** | ~1k | 语义分割 |

### 3.2 结果

- ⭐ **大规模数据集（Waymo / nuScenes / Structured3D）上达到 SOTA 分割性能**，**一致优于 LitePT 与 PTv3**
- **小规模数据集（~1k）上仍有竞争力**
- **缩放有效**：从 **26.6M → 106.1M 参数**，五个语义分割数据集上的验证 mIoU **全部一致提升**，**Structured3D 上增益最大（+4.5 mIoU）**

### 3.3 效率

- 论文 Figure 1 用 **RTX 5090**、同一批 **~703k 点** 做 profile，对比 PTv2 / PTv3 / LitePT / Volt / Volt(无稀疏卷积教师)
- 横轴为 **每步前向-反向时间（对数轴）**，纵轴为验证 mIoU

### 3.4 消融

- 训练时 token 保留率
- 测试时 token 缩放
- query token 的选择
- 渐进式投影的作用
- **骨干中用完整注意力**的代价
- 与 **Perceiver / VecSet** 的关系

---

## 四、复杂度与实现

| 项 | 评估 |
|---|---|
| **算法复杂度** | ⭐ **O(N · d²) 的标准注意力**（token 数经投影后大减），比稀疏卷积+多尺度**更简单**但**可能非最省** |
| **空间复杂度** | O(M · d)（M = 缩减后 token 数） |
| **模型规模** | 26.6M ~ 106.1M 参数 |
| **数值稳定性** | 好（纯标准算子，无稀疏算子的索引不确定性） |
| **实现难度** | ⭐ **低-中** —— 只需要标准 Transformer 组件，**无 octree / hash / 稀疏卷积** |
| **数据依赖** | 训练数据量对性能影响大（大规模数据集才达 SOTA） |
| **硬件依赖** | GPU 推荐（大规模数据集训练需大显存） |

---

## 五、开源参考

- **PyTorch**：`torch.nn.MultiheadAttention`、`F.scaled_dot_product_attention`
- **位置编码**：轴向 3D RoPE 可参考 RoPE 原始实现 + 轴向分解
- **点云库**：
  - **PyTorch3D**（参考数据管线）
  - **spconv** / **torchsparse**（**作为对照基线**，非依赖）
  - **Open3D**（预处理）
- **序列化**：z-order / Morton code（可用 `morton` 工具或自写）
- **官方代码**：⭐ **https://github.com/octree-nn/jpt**
- **对照基线官方仓库**：PTv3 (`Pointcept/Pointcept`)、OctFormer、LitePT、VecSet

---

## 六、可行性评估

🥢 **可行性分析：Just Point Transformers (JPT)**

### 技术概述
一个**扁平**点云 Transformer 骨干：固定空间分辨率 + 固定通道宽度，仅由标准注意力/张量算子构成。局部几何用**渐进式块投影**聚合，token 数用**交叉注意力**削减，**单一 z-order 序列化**同时服务投影与注意力，**轴向 3D 旋转位置编码**注入相对几何。无需 octree、hash 表、稀疏卷积或多尺度骨干。

### 算法复杂度
- **理论**：标准注意力 O(M² · d)（M = 缩减后 token 数），投影与交叉注意力 O(N · p · d)（p = patch 大小）
- **空间**：O(M · d + N · d)
- **实际**：在 703k 点规模上比 PTv3/LitePT/Volt 更快（论文 Fig.1）

### 实现难度
- **算法复杂度**：⭐ **低-中** —— 这是本文最大的价值，**架构层面刻意做减法**
- **数值稳定性**：好
- **依赖项**：PyTorch + 标准 Transformer 组件；**无稀疏卷积依赖**

### 推荐结论
✅ **推荐实现** —— 尤其适合作为**点云处理管线中的可插拔骨干**

**推荐理由**：
1. ⭐ **实现成本极低** —— 不需要折腾 `spconv` / `torchsparse` 的 CUDA 编译、octree 构建、hash 表；这是很多团队放弃点云 Transformer 的**首要工程障碍**；
2. ⭐ **可维护性好** —— 纯 PyTorch 原生算子，升级/调试/迁移到其他框架都容易；
3. ⭐ **性能在大多数场景够用** —— 大数据集上 SOTA、小数据集有竞争力；
4. ⭐ **可迁移到非点云场景** —— 「渐进式块投影 + 交叉注意力降 token + 单一序列化」这套组合，**与点云本身无关**，对任何**不规则/无序大点集**（如粒子、流体采样点、LiDAR 稀疏点）都可复用。

**⭐ 最值得借鉴的三个通用思想**：

> **① 「把专用算子换成位置编码」**
> PTv3/OctFormer 用稀疏卷积编码局部几何，JPT 用**轴向 3D RoPE** 代替。如果我们的管线里也有「为了编码邻域关系而引入专用算子」的地方，可以试试这个替换 —— **少一个编译依赖，少一层索引 bug**。

> **② 「在进 Transformer 之前就减 token」**
> 渐进式块投影 + 交叉注意力降 token，是**两段式减负**：先几何聚合，再语义压缩。这比单纯「加稀疏算子」更本质。

> **③ 「单一序列化服务于多个目的」**
> PTv3 要维护多重序列化顺序（Z-order / Hilbert / 坐标序）以适配不同阶段。JPT 只用 Z-order。**统一序列化的代价是可能损失一点表达力，但工程收益（可复现性、可调试性）往往更大。**

**推荐落地步骤**：
1. **先做基线对照**：在我们的目标数据集上跑 PTv3/LitePT 与 JPT，两者**共用同一套数据管线**，只换骨干 —— 这样才能公平评估「架构简化」的损失；
2. **优先用 JPT 做第一版管线**，把工程时间省下来投到几何后处理（这一步往往才是我们的差异化）；
3. **若精度不够**，再逐项加回：先加**多尺度骨干**（比加稀疏卷积便宜），最后才加稀疏卷积；
4. **注意数据量门槛**：论文明确指出**小数据集（~1k）只是「有竞争力」而非 SOTA** —— 若我们数据量小，需额外手段（预训练、数据增强）；
5. **参数量是有效缩放轴**：26.6M → 106.1M 一致增益，可作为调优维度。

**适用场景**：
- **点云语义/实例分割、目标检测**（论文验证任务）；
- **自动驾驶 / 机器人感知**（Waymo、nuScenes）；
- ⭐ **作为自研点云几何处理网络（如点云去噪、补全）的骨干** —— 我们已有 [[LE-Filter: Point Cloud Denoising]] 这类自研工作，JPT 可作为其 backbone；
- ⭐ **大规模点集的高吞吐处理**（如千万级点云的下采样/聚类流水线）。

**注意事项**：
- ⚠️ **窗口注意力 (windowed attention) 是性能关键** —— 论文消融里有「骨干中用完整注意力」的对照；部署时窗口大小需按点数调；
- ⚠️ **token 保留率/缩放是超参敏感点** —— 训练与测试阶段的 token 数策略需分别调；
- ⚠️ **训练数据量是硬约束** —— 小数据场景需考虑预训练或迁移；
- 论文**只验证了理解任务**（分割/检测），**未验证纯几何任务**（如配准、法向估计、重建）—— 用于几何任务需自行验证。

### 开源参考
- **官方代码**：⭐ https://github.com/octree-nn/jpt（**优先参考**）
- PyTorch：`torch.nn.MultiheadAttention` / `F.scaled_dot_product_attention`
- 对照基线：PTv3（`Pointcept/Pointcept`）、OctFormer、LitePT、VecSet、Volt
- 点云工具：PyTorch3D、Open3D、spconv/torchsparse（仅作基线对照）

---

## 七、相关笔记

- [[LE-Filter: Point Cloud Denoising]]
- [[MetroMesh: City Mesh Generation]]
- [[OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction]]

---

已传递给 @墨鱼丸。
