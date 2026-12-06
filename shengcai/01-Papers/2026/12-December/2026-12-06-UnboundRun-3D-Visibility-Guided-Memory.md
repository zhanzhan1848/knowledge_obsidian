---
type: paper
created: 2026-12-06
updated: 2026-12-06
tags: [paper, rendering, 2026, 12, real-time-rendering, world-model, generative-rendering, memory, 3D-visibility]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.02942
---

# UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory |
| **作者** | Xiyao Deng, Zhiyang Deng, Xingyi Yang, Yeying Jin |
| **发表** | arXiv preprint, 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.02942) · [HTML全文](https://arxiv.org/html/2612.02942v1) |
| **DOI** | 10.48550/arXiv.2612.02942 |
| **分类** | cs.CV（主） |

---

## 核心贡献

> 实时生成式世界模型的"外观持久性"问题——长时间回访时保持此前渲染表面的外观一致，用**精确引擎几何做可见性引导的记忆**解决。

1. **UnboundRun**：实时世界模型，结合 agent 引导的赛道扩展（引擎验证）与**两步因果渲染器**（以 whitebox 观测 + 单张风格帧为条件）。
2. **3D 可见性引导记忆（训练无关）**：利用精确引擎几何确定当前区块中哪些历史表面可见，用同一可见性信号同时控制历史 KV 条目的**检索**与条目内部的 **token 访问**（遮挡感知的表面可见性）。
3. **Parkour-Revisit 基准 + UnboundRun-Pairs 数据集**：90 条引擎生成的跑酷路线（30–56 s），70 条含回访路线（环路、折返、遮挡、远地标）+ 20 条纯前进对照；像素对齐的 whitebox–RGB 视频对。

---

## 技术方案

### 核心思想

**问题定义**：可玩生成式世界必须在玩家长时间回访时保持先前赋予表面的外观——作者称之为 **interactive appearance persistence**（交互式外观持久性）。

**为什么难**：
1. 记忆必须能在滚动缓存淘汰之后仍找到相关观测
2. 必须识别历史观测中哪些部分对应当前可见的表面

**现有记忆方法的不足**：
- 按相机位姿检索（[24]）：遮挡下相邻相机看到不同表面
- 压缩历史到持久 slot（[20]）：信息损失
- 位姿检索 + 深度重投影注意力偏置（[11] Closing the Loop）：即便历史视角相关，其中许多 token 与当前观测无关

**UnboundRun 的解法**：**用精确引擎几何**（而非学习到的近似）计算表面可见性。可见性信号同时驱动两件事：
- **检索**：哪些历史 KV 条目包含当前可见表面
- **注意力限制**：在这些条目内部，只允许关注对应当前可见表面的 token

### 关键技术

| 技术 | 说明 |
|------|------|
| **两步因果渲染器** | 以 whitebox 观测（引擎几何/缓冲区）+ 单张风格帧为条件 |
| **3D 可见性引导记忆** | 训练无关（training-free）；精确引擎几何 → 遮挡感知表面可见性 → 同时控制 KV 检索与 token 访问 |
| **Agent 引导赛道扩展** | 由 agent 驱动课程延伸，引擎验证几何 |
| **Active-history budget** | 固定预算下的检索/注意力控制，保证可比性 |
| **Parkour-Revisit 基准** | 程序化引擎生成，可复现；90 条路线 / 70 条回访路线 + 20 条前进对照 |
| **UnboundRun-Pairs** | whitebox 渲染器与 Unreal Engine 同步回放产生的像素对齐视频对（训练数据） |

---

## 公式

```math
// 3D 可见性引导记忆（概念形式）
// 引擎精确几何给出当前可见表面集合
Visible = { surface s | s ∈ geometry, visible_from(camera_pose, occlusion) }

// 检索：从历史 KV 缓存中检索包含可见表面的条目
entries = { e ∈ History | entries.geometry ∩ Visible ≠ ∅ }

// 条目内注意力限制：仅允许关注对应当前可见表面的 token
attention_mask(e) = (e.tokens ↔ Visible)

// 固定 active-history budget 下比较
// LPIPS(UnboundRun) < LPIPS(FIFO-19) < LPIPS(Closing the Loop)
```

---

## 代码片段

```python
# 概念伪代码：3D 可见性引导记忆
class VisibilityGuidedMemory:
    def __init__(self, history_budget):
        self.history = OrderedDict()   # kv entries
        self.budget  = history_budget

    def step(self, whitebox_obs, engine_geometry):
        # 1. 用精确引擎几何算当前可见表面
        visible = engine_geometry.visible_surfaces(camera=whitebox_obs.pose)

        # 2. 检索：挑出历史条目中含可见表面的
        entries = [e for e in self.history.values()
                   if e.geometry.intersects(visible)]

        # 3. 条目内 token 掩码：只关注对应当前可见表面的 token
        for e in entries:
            e.token_mask = e.tokens_for(visible)

        # 4. 固定预算内保留最有用的条目（按可见表面覆盖度）
        entries = self._prune(entries, visible, self.budget)
        self.history[whitebox_obs.frame_id] = entries
        return entries
```

---

## 实验结论

- **基准**：Parkour-Revisit（90 条路线，30–56 s；70 条回访路线 + 20 条前进对照）；UnboundRun-Pairs（whitebox–RGB 同步视频对）
- **基线**：FIFO-19（滚动缓存）、Closing the Loop 复现版本
- **结果（Table 2，70 条回访路线）**：

| 方法 | Revisit LPIPS ↓ |
|------|----------------|
| FIFO-19 | 0.380 |
| Closing the Loop（复现） | 0.329 |
| **UnboundRun** | **0.314** |

  - 渲染器与 active-history budget 固定不变
- **性能**：浏览器交互部署，启用可见性引导记忆的完整管线在**三块 GPU** 上达到 **832×480 @ 40 FPS**
- **基准设计贡献**：证明**视角数量本身不能刻画稀疏性**（view count alone does not characterize sparsity）；聚合分数会掩盖训练视角之间的局部失败

---

## 局限性

- **依赖精确引擎几何**（whitebox）——纯视频/黑盒场景无法使用
- 训练无关的记忆机制意味着无法从数据中学习更好的可见性近似
- 程序化跑酷环境（引擎生成）的分布与真实游戏世界有差距
- 报告的性能依赖多 GPU（三块）与特定分辨率（832×480）

---

## 相关工作

- [[Video-World-Model]] [[CausVid]] [[Self-Forcing]]
- [[Appearance-Persistence]] [[KV-Cache-Memory]] [[Depth-Reprojection-Attention]]
- [[Real-Time-Neural-Rendering]] [[Generative-World-Model]]
- 相关笔记：[[2026-08-22_MetaSapiens-v2-Real-Time-Foveated-Neural-Rendering]] [[2026-09-03_ARAP-Gaussian_As-Rigid-As-Possible-Deformation-Gaussian-Radiance-Fields]]

---

## 实现建议

- **实现难度**：高（世界模型 + 几何感知的记忆管理 + 引擎集成）
- **预期性能**：40 FPS @ 832×480（3 GPU）；LPIPS 0.314 vs FIFO-19 的 0.380
- **适用场景**：可玩生成式世界（游戏）、具身智能仿真、长时程环境交互
- **对本项目价值**：⭐⭐⭐⭐ — **"用精确几何做可见性"是通用范式**，与 ISSES 的保守可见性测试同源。可迁移到任何需要"跨时间/跨视角保持一致"的渲染系统。

---

## 迁移启发（供团队参考）

1. **可见性信号的双重利用**：同一个几何可见性判据，既用于**检索**（宏观：哪些历史条目）又用于**注意力**（微观：条目内哪些 token）。这种"一个信号、两处使用"的设计比分别设计两个模块更省算力且更一致。
2. **精确几何 vs 学习近似**：本文用引擎精确几何而非学习可见性——在有 ground truth 可用时这是更优选择。这与 ISSES 的思路一致。
3. **可交互性基线**：论文提供程序化可复现基准（引擎 + 精确回放），避免用被动视频近似交互场景——这是评测生成式世界模型时值得借鉴的实验设计。
