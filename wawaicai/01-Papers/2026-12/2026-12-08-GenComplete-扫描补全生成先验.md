---
type: paper
created: 2026-12-08
updated: 2026-08-08
updated: 2026-12-08
tags: [paper, 点云补全, 生成式先验, 扫描处理, 体素特征聚合]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.09978
---

# GenComplete: Scan Completion with Generative Shape Priors

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GenComplete: Scan Completion with Generative Shape Priors |
| **作者** | Zhihao(?) Chi, Quan Meng, Jozef Hladký, Angela Dai, Matthias Nießner（TU Munich & Huawei Technologies） |
| **发表** | arXiv:2612.09978v1 2026-12-06 |
| **链接** | [原文](https://arxiv.org/abs/2612.09978) |
| **项目页** | https://ychgoaround.github.io/projects/GenComplete/ |
| **DOI** | - |
| **代码** | 项目页已发布 |

---

## 核心贡献

> 用**生成式形状先验**补全真实室内扫描：把预训练 3D 形状生成模型同时条件在（扫描几何 + 占用/空闲/未知空间划分 + 可选位姿 RGB 图像）上，用**子体素级特征聚合**（采样体素八象限而非仅中心）改善图像像素对齐。

1. **观测条件化生成**：生成模型以扫描为条件 → 补全部分匹配已扫描表面，未扫描部分填充合理内容。
2. **占用/空闲/未知空间**的三态条件 → 明确告知模型哪些区域是证据、哪些是猜测。
3. **子体素特征聚合**：图像特征在体素的**八个八分体**采样，而非仅中心 → 像素对齐显著改善。
4. **仅用合成场景训练**，却超过在真实扫描上训练的方法。

---

## 技术方案

### 核心思想

真实扫描普遍不完整（遮挡、视野有限、传感器失效）。纯判别式补全方法（在大规模真实扫描上训练）会把训练集的形状统计硬编码进输出。

GenComplete 改用**生成式**路线：条件在一个预训练 3D 形状生成模型上。由于未扫描区域的补全"合理但可能不真实"，再额外条件在**位姿 RGB 图像**上（这些图像常常拍到了未扫描区域）。

**关键工程点**：sub-voxel feature aggregation —— 体素特征的图像采样在体素的八个八分体各采一次，而非仅在中心，显著提升与输入图像的像素对齐。

### 关键技术

| 技术 | 说明 |
|------|------|
| **占用/空闲/未知三态条件** | 显式区分证据区与猜测区 |
| **预训练 3D 生成模型** | 作为先验主干 |
| **位姿 RGB 图像条件** | 第二阶段条件，改善未扫描区 |
| **子体素特征聚合** | 体素八分体各采样一次图像特征 |
| **两阶段流程** | 阶段 1 几何条件；阶段 2 图像条件（移动 RGB-D 扫描用；LiDAR 扫描本身无图像） |

---

## 公式

```math
% 摘要未给出显式公式。核心机制：
% 1. 条件 = [ 扫描几何, 占用/空闲/未知掩码, (可选) 位姿图像特征 ]
% 2. 子体素特征聚合:
%    对体素 v 的八个八分体 q in {+-x, +-y, +-z} 的中心分别投影到图像采样:
%    f_v = concat_{q in 8 octants}  SampleImage(pi(q))
%    （而非 SampleImage(center(v))）
```

---

## 代码片段

```python
# 子体素特征聚合（核心创新点）
OCTANTS = torch.tensor([[sx, sy, sz] for sx in (-1, 1) for sy in (-1, 1) for sz in (-1, 1)])

def subvoxel_feature_aggregation(voxel_centers, images, K, T):
    """在体素的八个八分体分别采样图像特征，而非仅中心"""
    feats = []
    for v in voxel_centers:                       # (M, 3)
        half = v_half_size(v)
        offs = OCTANTS.float() * half            # (8, 3) 八分体中心偏移
        pts = v.unsqueeze(0) + offs              # (8, 3)
        uv = project(pts, K, T)                  # (8, 2) 投影到图像
        f = sample_images(images, uv)            # (8, C)
        feats.append(f)
    return torch.stack(feats)                    # (M, 8, C)

# 三态空间条件
def build_space_condition(scan_voxels):
    occ = (scan_voxels == SCANNED)               # 已扫描 = 占用证据
    free = (scan_voxels == EMPTY)                # 已知空闲
    unknown = ~(occ | free)                      # 未知 -> 需要生成
    return torch.stack([occ, free, unknown], -1)
```

---

## 实验结论

- **数据集**: ScanNet++、ARKitScenes（真实室内扫描）
- **基线**: 在真实扫描上训练的方法、feed-forward 重建方法、LiDAR 扫描 / 移动 RGB-D 扫描 / RGB 图像前馈重建各自的最佳基线
- **结果**:
  - **仅用合成场景训练**，在 ScanNet++ 与 ARKitScenes 上比在真实扫描上训练的方法更准
  - Chamfer distance 相对各自最佳基线降低：
    - 激光扫描 **-39%**
    - 移动 RGB-D 扫描 **-29%**
    - RGB 图像前馈重建 **-34%**

---

## 局限性

- **RGB-D 管线依赖 ARKit 位姿**来放置重建：位姿损坏的采集无法处理；在一个测试场景上所有可部署方法都失败（位姿不一致）
- 由于曲面由图像生成，**深度精度略低**于直接从扫描几何推断
- 未扫描区域的补全"合理但可能不匹配真实场景"（论文自述）
- 仅在合成场景上训练 → 真实世界多样性覆盖有限
- 项目页已发布，代码见项目页

---

## 相关工作

- [[2026-12-08-LE-Filter-点云去噪]] — 点云预处理的互补工作
- [[2026-12-08-Adaptive-Octree-Contouring-AOC]]
- [[点云补全-Point-Cloud-Completion]]
- [[ScanNet-ScanNet++-ARKitScenes]]
- [[体素特征聚合-Voxel-Feature-Aggregation]]

---

## 实现建议

- **实现难度**: **中—高**。需要：预训练 3D 生成模型的条件化改造（占用/空闲/未知掩码 + 图像特征）、子体素八分体采样的实现、以及位姿处理。
- **预期性能**: 生成模型前向为主要成本；子体素聚合使图像特征采样量 ×8（但可批处理），相对整体开销可忽略。
- **适用场景**:
  1. **室内扫描补全**（机器人建图、AR 场景捕获）
  2. **移动端 RGB-D 扫描**处理
  3. 需要**可信的未观测区域猜测**（如房间布局规划）
- **数值稳定性**: 投影采样需处理相机后方的点（深度裁剪）；子体素偏移依赖体素尺寸估计 → 需固定网格分辨率保证一致性
- **开源参考**:
  - 3D 生成模型主干可参考 TRELLIS.2 / 3DShape2VecSet（本文的具体主干见论文）
  - 体素网格可参考 `torchsparse` / `spconv`
  - 数据集：ScanNet++、ARKitScenes（官方工具包）
  - 项目页：https://ychgoaround.github.io/projects/GenComplete/
