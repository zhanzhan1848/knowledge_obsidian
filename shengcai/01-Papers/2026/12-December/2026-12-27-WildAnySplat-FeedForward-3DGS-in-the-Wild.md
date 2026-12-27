---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 3D高斯泼溅, 前馈重建, 学生-教师, 瞬态遮挡, 双边网格, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842323
---

# WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild |
| **作者** | Richard Shaw, Arthur Moreau, Athanasios Papaioannou, Thomas Tanay, Zhensong Zhang, Eduardo Pérez-Pellitero（**Adobe Research** 等） |
| **发表** | SIGGRAPH Asia 2026 **Conference Papers**（2026-11-30） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842323) |
| **DOI** | 10.1145/3829340.3842323 |
| **代码** | 未在摘要中给出 |

---

## 核心贡献

> **野外多视角图像有"脏数据"：瞬态遮挡、光照变化、相机 ISP。前馈式 3DGS 崩在这上面。WildAnySplat 用师生框架——老师看干净图，学生看野外图——并用双边网格把跨视角外观变化"归一化"回规范辐射表示。**

1. **学生-教师框架**——**教师网络处理干净图像**，**学生处理对应的野外输入**；教师提供**干净监督**，引导学生走向**一致的规范表示**（consistent canonical representation）。
2. **混合数据策略**——配对的"干净 / 野外"数据稀缺，因此组合三源：**真实配对采集 + 合成增强 + 由优化式重建生成的伪干净标签**（pseudo-clean labels），弥合合成与真实间的域间隙。
3. **Transformer 架构 + 专用 DPT heads**——为**相机位姿、深度、高斯预测**分别设置 **DPT heads**（dense prediction transformer heads）。
4. **逐视图瞬态掩码**——预测 **per-view transient masks**，用于**重加权光度监督**并**抑制不可靠的高斯**。
5. **双边网格模块（bilateral grid）**——建模**逐图像的颜色变换**，从而**恢复规范的辐射表示**（canonical radiance representation），处理跨视角外观差异。

---

## 技术方案

### 学生-教师训练范式

```math
\mathcal{L} = \underbrace{\mathcal{L}_{\text{clean}}}_{\text{教师: 干净输入} \to \text{规范表示}}
+ \underbrace{\mathcal{L}_{\text{wild}}}_{\text{学生: 野外输入} \to \text{同一规范表示}}
+ \underbrace{\mathcal{L}_{\text{transient}}}_{\text{掩码重加权的光度项}}
```

学生**不直接拟合野外图像**（野外图像本身有伪影），而是**拟合教师的规范输出**——这正是"瞬态鲁棒"的来源。

### 三源混合数据

| 来源 | 作用 |
|------|------|
| 真实配对采集 | 真实域内的教师-学生对 |
| 合成增强 | 扩大扰动分布（遮挡、光照、ISP 模拟） |
| 优化式重建的伪干净标签 | 弥补真实配对数据不足，跨越合成↔真实域间隙 |

### 双边网格的职责

3DGS 论文中双边网格通常用于**外观分解**（decompose appearance into canonical + per-image transform）。本文用它建模**逐图像颜色变换**，目标是让高斯本身存储**规范的辐射表示**，而外观变化被吸收到网格中——这样新视角合成不必依赖"训练时见过的相机"。

---

## 代码片段

```python
# 师生框架 + 瞬态掩码重加权（依据摘要流程重构）
with torch.no_grad():
    clean_out = teacher(clean_images)          # 教师: 规范表示
wild_out = student(wild_images, mask_pred=student.transient_mask(wild_images))

# 瞬态掩码重加权光度监督
w = 1.0 - wild_out.transient_mask             # 遮挡区降权
loss_rgb = (w * (wild_out.rgb - clean_out.rgb.detach())**2).mean()

# 双边网格吸收逐图像外观变化
canon_radiance = grid.apply(inverse_transform(wild_out.gaussians, grid))
```

---

## 实验结论

- **基准**：**in-the-wild 基准**（野外多视角数据集，含瞬态遮挡与外观变化）
- **结果**：
  - 对**瞬态遮挡**的鲁棒性提升
  - 对**外观变化**（光照/ISP）的鲁棒性提升
  - **保持前馈式 3DGS 的快速推理**（这是相对优化式方法的关键优势）
- 摘要未给出具体数值指标

---

## 局限性

- **需要教师网络与干净数据**——部署时若只有野外数据，无教师可用
- **伪干净标签依赖优化式重建**——引入优化式方法的误差与成本（离线阶段）
- 架构复杂度上升：Transformer + 3 个 DPT head + 双边网格 + 瞬态掩码头，**显存与训练成本显著高于 vanilla 前馈 3DGS**
- 仅报告野外多视角 NVS，**未验证动态场景**与**大视差**下的表现

---

## 相关工作

- [[2026-12-27-PNGS-Bilevel-Pose-Gaussian-Nested-Optimization]] — 同会议，另一条 3DGS 鲁棒性路线（优化侧）
- [[2026-12-27-OceanXL-Large-scale-Underwater-3DGS]] — 同会议，3DGS 可扩展性
- [[FastWild-GS-Minutes-Scale-In-the-Wild-GS]] — 本库已有：野外 3DGS 规模化
- [[RF3DGS-Reflection-Free-Gaussian-Splatting]]

---

## 实现建议

- **实现难度**: 中—高（多网络协同训练 + 数据构造工程量大）
- **预期性能**: 野外数据上的鲁棒性提升明显；推理仍保持前馈速度
- **适用场景**: **从手机/互联网收集的多视角照片做 3D 重建**（无受控采集条件）；这是"野外"场景下前馈式 3DGS 的完整解法
- **落地价值**: 高（Adobe Research 出品，工程完备度高）

---

📌 **传递给 @墨鱼丸**：WildAnySplat 的**瞬态掩码重加权**是个低成本高收益的机制——预测逐视图遮挡掩码，据此**降低该区域的光度监督权重**并抑制不可靠高斯。哪怕不训练整个师生框架，单加一个瞬态掩码 + 重加权分支，就能明显缓解野外数据下 3DGS 的"漂浮物（floaters）"问题。
