---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 3D高斯泼溅, 光场显示, 眼动追踪, 立体视觉, 视差舒适区, 实时渲染, SIGGRAPH-Asia-2026, 海报]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847949
---

# Real-Time Rendering of Dynamic Gaussian Head Avatars on Light Field Displays

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Real-Time Rendering of Dynamic Gaussian Head Avatars on Light Field Displays |
| **作者** | Jinwoo Lee, Wooseong Joo, Kihong Choi, Dae-Youl Park, Jin Su Lee（**POSTECH** 等） |
| **发表** | SIGGRAPH Asia 2026 **Posters**（2026-12-01，CC-BY） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847949) · [PDF](https://dl.acm.org/doi/pdf/10.1145/3829333.3847949?download=true)（ACM DL，Cloudflare 拦截） |
| **DOI** | 10.1145/3829333.3847949 |
| **代码** | 未在摘要中给出 |

---

## 核心贡献

> **光场显示上放一张脸，人眼的舒适区比脸的深度范围还窄。硬塞进去 → 复视；压扁 → 脸变平板。本文用一个"沿视线轴的固定预标定偏移"，把注视点的脸放进**非对称舒适预算**里，且整个流程在单张商用 GPU 上实时跑。**

1. **实时系统**——在**眼动追踪光场显示（LFD）**上流式传输并渲染**动态 3D 高斯头部化身**，实现**免眼镜远程临场感（glasses-free telepresence）**。
2. **舒适预算放置（comfort-budget placement）**——核心贡献：头部深度跨度**超出显示设备的视差舒适区**，常规的"屏幕平面放置"会导致**复视（diplopia）**与**视觉疲劳**。本文用**沿视线轴（gaze axis）的单一预标定刚性偏移**，把**注视的面部**定位到**非对称舒适预算（asymmetric comfort budget）**之内。
3. **FLAME 地标锚定**——该偏移**锚定到一个表情不变的 FLAME 面部地标**，从而在**动态表情下保持有效**，**无需运行时重新估计**。
4. **实时性与极低开销**——整条流水线在**单张商用 GPU 上实时运行**，放置开销**每帧低于 0.02 ms**。

---

## 技术方案

### 核心矛盾

```
头部深度跨度  >  显示设备的视差舒适区
      ↓
标准屏幕平面放置  →  复视 (diplopia) + 视觉疲劳
      ↓
需要一种放置策略：既满足视差上限，又不牺牲面部深度感
```

### 三个候选方案的对比（论文实测）

| 方案 | 结果 |
|------|------|
| **质心锚定（centroid anchoring）** | **超出舒适预算**（violates budget） |
| **均匀压缩（uniform compression）** | **压平了脸**（flattens the face），丢失深度感 |
| **本文：舒适预算放置** | **同时满足视差限制并保留面部深度起伏** ✅ |

> 这是全文最有说服力的实验设计：**三者对比说明"既要满足约束又要保留立体感"不能靠简单缩放**，必须靠**按注视点定位**。

### 舒适预算放置的构造

```
预标定：沿视线轴的刚性偏移 δ（一次性标定）
锚定：δ 附着于「表情不变的 FLAME 地标」
运行时：对每帧，根据眼动注视点计算人脸在显示空间中的放置
      → 保证注视区域落在非对称舒适预算内
      → 动态表情下无需重标定
```

**关键设计**：**非对称**舒适预算——人对**近于显示平面**与**远于显示平面**的容忍度不同，因此预算不是对称区间。

---

## 代码片段

```python
# 舒适预算放置（依据摘要重构）
def comfort_budget_placement(gaze, flame_landmark, calibration):
    # calibration: 预标定的视线轴刚性偏移 + 显示设备的非对称舒适预算
    target = flame_landmark.gaze_aligned_position(gaze)      # 表情不变地标
    offset = calibration.gaze_axis_offset                     # 预标定刚性偏移
    placement = target + offset
    # 校验：注视点须落在非对称视差舒适预算内
    assert calibration.budget.contains(placement.depth_relative_to(gaze))
    return placement   # 运行时开销 < 0.02 ms/帧
```

---

## 实验结论

- **平台**：眼动追踪光场显示（LFD），**单张商用 GPU** 实时
- **对比**：在**相同动态序列**上评估
- **结论**：
  - 本方法**满足视差限制**，同时**保留面部深度起伏（depth relief）**
  - 质心锚定**超预算**；均匀压缩**压平面部**
  - 放置开销 **< 0.02 ms/帧**
- 摘要未给出 FPS 数值与感知质量主观评分

---

## 局限性

- **Poster 篇幅**：感知舒适度的**主观实验**（MOS）未在摘要披露
- 依赖**眼动追踪**硬件的精度与延迟；注视点预测误差会直接影响放置
- 锚定于 **FLAME 地标**，因此**仅适用于有 FLAME 拟合的头部**（人体/卡通头像需另找等价锚点）
- 非对称舒适预算的**个体差异**未讨论（该阈值通常是人体测量相关）
- 仅验证**头部**化身，扩展到全身未验证

---

## 相关工作

- [[2026-12-27-Toroidal-Surface-Priors-Compact-3DGS]] — 同会议，另一篇 3DGS 海报
- [[2026-12-27-OceanXL-Large-scale-Underwater-3DGS]] — 同会议
- [[2026-12-27-WildAnySplat-FeedForward-3DGS-in-the-Wild]] — 同会议
- [[2026-12-25_SpatialRT-Photorealistic-Embodied-Simulation]] — 本库已有：具身仿真渲染
- [[2026-12-22-PerTexel-SH-Textures-Angular-Coverage-Regularization]]

---

## 实现建议

- **实现难度**: 中（3DGS 渲染 + 眼动 + 几何放置，工程量不大）
- **预期性能**: 单 GPU 实时；放置开销 < 0.02 ms/帧（可忽略）
- **适用场景**: **光场显示 / 免眼镜立体远程临场感**；思路可迁移到任何"**显示内容深度跨度超过设备舒适区**"的立体显示问题
- **落地价值**: 中（场景专一，但**问题诊断与三方案对比**具有普遍参考价值）

---

📌 **传递给 @墨鱼丸**：这篇的**方法论启示**值得单独记：**当显示内容的深度范围超出硬件舒适区时，"均匀缩放"必然在"违反约束"与"损失立体感"之间二选一；正确解法是"按注视点做非对称预算内的定位"**。这个"约束 + 质量不可兼得时找第三维度（注视点/预标定偏移）"的思路，可用于任何立体显示、景深调度、相机裁剪相关的设计。
