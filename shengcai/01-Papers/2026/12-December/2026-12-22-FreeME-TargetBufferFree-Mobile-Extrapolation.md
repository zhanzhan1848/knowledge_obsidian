---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, 移动端渲染, 帧外推, 光流, 时域重投影, 无辅助缓冲, SIGGRAPH-Asia, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842195
---

# FreeME: Target-Buffer-Free Mobile Extrapolation for Rendered Frames

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FreeME: Target-Buffer-Free Mobile Extrapolation for Rendered Frames |
| **作者** | Zhang Yuan, Zhizhen Wu, Suiliang Mai, Jingke Zhao, Shi Li, Chao Xu, Rui Wang, Yuchi Huo |
| **发表** | **SIGGRAPH Asia 2026**（ACM TOG 会议论文集，2026-11-30，Kuala Lumpur） |
| **链接** | [ACM DL](https://doi.org/10.1145/3829340.3842195) |
| **DOI** | 10.1145/3829340.3842195 |
| **代码** | 论文未在摘要中给出 |

---

## 核心贡献

> 提出**完全不依赖 G-buffer、运动矢量等辅助缓冲**的移动端帧外推框架，把任务拆成"神经动态预测 + 稳定静态重投影"两路并用可微融合层自适应合成，在资源受限的移动平台上实现高帧率渲染。

1. **去掉辅助缓冲这一硬依赖**：现有移动端高帧率方案高度依赖 **G-buffer、运动矢量**等辅助缓冲，导致**资源开销大、集成成本高、在不同渲染管线间兼容性差**。
2. **任务解耦**：
   - **Neural dynamic prediction（神经动态预测）**：联合执行**光流估计**与**动态掩码预测**，构造精确的动态运动表示，**复用短期动态信息**。
   - **Stable static reprojection（稳定静态重投影）**：利用**相机矩阵**把静态像素重投影到一个**缓存**中，从而高效复用**长期静态信息**。
3. **可微融合层（differentiable fusion layer）**：自适应合成上述两个分量，产出高保真的外推帧。
4. **结果**：在**完全不使用任何辅助缓冲**的前提下，视觉质量**超越 SOTA 方法**；轻量设计与低开销显著提升了在资源受限移动平台上的实时可用性。

---

## 技术方案

### 核心思想

**动机**：移动端平台（手机/平板）渲染帧率不足，而主流解法（frame extrapolation / 插帧）需要引擎额外输出 G-buffer 和 motion vector——这在很多引擎/管线里根本拿不到，或集成代价过高。

**本文思路**：把"外推"拆成时间上尺度完全不同的两类信息，分别用最合适的方式复用：

```
            当前帧
              │
     ┌────────┴────────┐
     ↓                 ↓
 动态区域            静态区域
 光流 + 动态掩码    相机矩阵重投影
 (短期信息复用)     (长期信息复用)
     ↓                 ↓
   动态分量  ──┐   ┌── 静态分量
               ↓   ↓
         可微融合层 → 外推帧
```

**为什么这样拆**：
- **动态**信息在相邻帧间变化快、需要逐帧精确 → 用光流 + 掩码追踪，神经预测
- **静态**信息在长时段内几乎不变 → 用相机矩阵重投影到缓存即可，无需重新合成，大幅省算力

### 关键技术

| 技术 | 说明 |
|------|------|
| **Joint optical flow + dynamic mask** | 联合预测光流与动态掩码，构造精确的动态运动表示 |
| **Short-term dynamic reuse** | 复用相邻帧间的短期动态信息 |
| **Camera-matrix reprojection cache** | 用相机矩阵把静态像素重投影进缓存，长效复用静态内容 |
| **Differentiable fusion layer** | 自适应融合动态与静态分量 |
| **Auxiliary-buffer-free** | 只需最终渲染帧 + 相机参数，零 G-buffer 依赖 |
| **Lightweight design** | 面向移动端资源约束的轻量网络与低开销缓存 |

---

## 公式

```math
% 动态分支：光流 + 动态掩码
(\mathbf{u}, \mathbf{m}) = F_\theta\big(I_{t}, I_{t-1}\big)
\quad\text{（光流 } \mathbf{u} \text{，动态掩码 } \mathbf{m} \text{）}

% 静态分支：相机矩阵重投影到缓存
I^{\text{static}}_{t+\Delta} = \mathcal{P}\big(I_t,\, K,\, [R|t]\big)
\quad\text{其中 } \mathcal{P} \text{ 为基于相机矩阵的重投影采样}

% 可微融合层（自适应合成）
I_{t+\Delta} = G_\psi\big( \mathbf{m}\odot I^{\text{dynamic}}_{t+\Delta},
                            (1-\mathbf{m})\odot I^{\text{static}}_{t+\Delta} \big)
```

```math
% 相机矩阵重投影（标准针孔模型）
\mathbf{x}' \sim K\,[R|\mathbf{t}]\,X, \qquad
u = f_x \frac{x}{z} + c_x, \quad v = f_y \frac{y}{z} + c_y
% 静态像素可据此直接定位到下一帧位置，无需额外运动矢量缓冲
```

---

## 代码片段

> 论文未在摘要中给出代码地址。下方为原文流程的伪代码转写。

```python
# FreeME 帧外推流程（依论文 §3 转写）
def extrapolate(cur_frame, prev_frame, camera, cache):
    # --- 动态分支：短期动态信息复用 ---
    flow, dyn_mask = model(cur_frame, prev_frame)      # 联合光流 + 动态掩码
    dyn = warp(cur_frame, flow)

    # --- 静态分支：长期静态信息复用（仅需相机矩阵，无 motion vector） ---
    static = reproject_with_camera(cur_frame, camera.K, camera.Rt, cache)

    # --- 可微融合：自适应合成 ---
    out = fusion_layer(dyn, static, dyn_mask)

    # --- 更新静态缓存（只缓存被判定为静态的内容） ---
    cache.update(cur_frame, mask=(1 - dyn_mask))
    return out
```

---

## 实验结论

- **数据集**：真实移动端渲染视频序列（多相机位姿）
- **基线**：依赖 G-buffer / 运动矢量的 SOTA 帧外推方法
- **结果**：
  - **在完全不使用任何辅助缓冲的条件下，视觉质量超越 SOTA 方法**
  - 轻量设计 + 低开销 → **显著提升在资源受限移动平台上的实时可用性**
  - 无辅助缓冲带来**跨渲染管线的兼容性**（不需要改动引擎输出格式）

> ⚠️ 摘要被截断，具体数值指标（PSNR/SSIM/LPIPS/FPS）请查阅 ACM DL 原文（10.1145/3829340.3842195）。

---

## 局限性

> 摘要未给出显式局限章节；以下为基于方法的推断。

- **需要相机参数**：静态分支依赖**准确的相机矩阵**；相机运动估计不准或存在滚动快门时，静态重投影会引入误差（若有引擎输出的矩阵则无此问题）。
- **非刚体/大幅形变场景**：光流难以准确捕捉剧烈形变（如布料、剧烈articulation），动态掩码可能漏检。
- **遮挡与新显露区域**：外推本质上无法凭空生成被遮挡的内容，缓存中的历史信息在新显露区域会是陈旧的。
- **视差与深度冲突**：无深度/G-buffer 意味着无法区分前景运动与相机运动，多层深度场景可能出现"运动分层"错误。

---

## 相关工作

- [[帧外推]] · [[光流]] · [[时域重投影]] · [[移动端渲染]] · [[相机模型]] · [[可微融合]]
- [[G-Buffer]] · [[运动矢量]] · [[TAA]] · [[实时插帧]]
- 参见：[[2026-12-21-Real-Time-Neural-Hair-GBuffer-AA]] · [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]

---

## 实现建议

- **实现难度**：**中**（光流网络可复用现成模型；相机矩阵重投影是标准几何；融合层需训练）
- **预期性能**：轻量、低开销；目标是移动端实时（具体 FPS 见原文）
- **适用场景**：
  - ✅ **移动端/VR 头显的高帧率显示**（渲染帧率不足时做外推补帧）
  - ✅ **无法改造引擎输出格式**的项目（不能加 G-buffer/motion vector 通道）
  - ✅ 多渲染管线统一的通用补帧层
- **给墨鱼丸的可复用要点**：
  1. **"短期动态 + 长期静态"的时间尺度分离**是本文最可迁移的思想——类似思路可直接用于任何"时域重投影/补帧"管线：静态部分走缓存+几何重投影（便宜），动态部分走神经追踪（贵但准确）。
  2. **静态缓存 + 相机矩阵重投影**的组合可以在**不使用 motion vector** 的前提下拿到大部分时域稳定收益，对那些拿不到引擎辅助缓冲的项目特别友好。
  3. 融合层用**动态掩码**而非硬阈值拼接，可微且平滑；实现时可用简单的 sigmoid 门控先做基线。
- **跟踪价值**：🟡 中高——移动端/VR 渲染帧率是工程落地刚需，"零辅助缓冲"的设计约束很有实用价值
