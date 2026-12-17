---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [几何处理, 多视图几何, SfM, 束调整, BA, 点图, pointmap, 相机位姿, 自监督, 几何蒸馏, 3D重建, arXiv, 2026-12-17]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.27153
venue: arXiv preprint (cs.CV) — 20 pages, 12 figures, 12 tables
source: https://arxiv.org/abs/2612.27153
authors: Junyu Xie
---

# SSUP3R: Geometric 3D Vision That Surpasses Its Supervision

> **来源**：arXiv [2612.27153](https://arxiv.org/abs/2612.27153)（v1, 2026-12-16 18:36 UTC, cs.CV）
> **作者**：Junyu Xie
> **篇幅**：20 页，12 图，12 表

---

## 一、问题定义

### 三范式对比（本文的核心论断）

| 范式 | 代表 | 优势 | 缺陷 |
|---|---|---|---|
| **外观型自监督** | RUST、RayZer、XFactor、IRIS、SelfSplat、Pensieve、E-RayZer、NAS3R | 免 3D 标注 | **像素外观是 3D 几何的间接且歧义的代理**；纠缠几何/光照/外观 → **跨域泛化差**，深度精度低 |
| **经典多视图 SfM** | COLMAP、GLOMAP | **几何一致性有保证**，自标定焦距，无需训练 | 依赖**稀疏关键点** → 大多数像素**未被跟踪**；**宽基线**图像对易失败；输出**稀疏** |
| **前馈 3D 基础模型** | DUSt3R、MASt3R、VGGT、D4RT | 直接预测稠密点图 + 位姿 | 依赖**数百万标注了 3D 位姿/深度/SfM 的图像对** |

### 本文的关键发现（论文的第一个贡献）

> **在广泛的室内外基准上，经典多视图 BA 求解器已经**匹配或超过**已发表的外观型自监督 3D 网络**（当视图数足够时）。

> **这揭示了先前评估中的一个盲点。**

---

## 二、核心贡献

1. **一致的评估协议**：证明多视图 BA 求解器在广泛的室内外基准上匹配或超过已发表的自监督 3D 重建方法 → 指出先前评估的关键缺口
2. **几何监督有效**：被近期自监督前馈 3D 模型**largely overlooked** 的几何监督，能有效训练双视图重建模型，**无需外部真值标注**
3. **学生超越老师 + 闭环**：训练出的学生在几何精度上**超过**其多视图 BA 教师；**闭环刷新**进一步提升监督与学生

> **核心洞见**：**初始伪标签质量不是最终模型精度的上界。**

---

## 三、技术方案：闭环几何蒸馏

### 3.0 整体架构

```
                     ┌──────────────── 训练期教师 ────────────────┐
                     │  自标定多视图 BA（16 帧）                    │
  DINOv3 (2D 自监督)  │  → 位姿, 焦距, 稀疏 3D 轨迹                  │
        ↓             └──────────────┬───────────────────────────┘
   冻结 patch tokens                   │ 四项几何损失
        ↓                             ↓
  ┌──────────────────────────────────────────────┐
  │        双视图学生（单次前向）                   │
  │  XMatch | Depth | Cross-Depth | Pose 四个头   │
  └──────────────────────────────────────────────┘
                     │ 学生 XMatch 对应点
                     ↓  （替换教师中的 DINOv3 匹配）
              闭环：重跑 BA → 刷新伪标签 → 继续训练
```

### 3.1 教师：自标定多视图求解器

**输入**：未定位的静态场景片段（16 帧重叠）。**不用** 3D 真值、已知内参、预训练 3D 网络。

#### (a) 亚像素多视图轨迹

- 用**冻结的 DINOv3 patch token** 以不同时间步长匹配帧对
- **dual-softmax** 提取互惠对应点
- **local soft-argmax** 精修到 patch 网格之外
- 合并**循环一致**（cycle-consistent）匹配为多视图轨迹
- 用**局部仿射雅可比**在视图间传播

#### (b) 自标定与配准

- 建模**共享焦距** $f_{\text{BA}}$ 的中心化针孔相机
- 由**成对基础矩阵**经**本质矩阵自标定**初始化 $f_{\text{BA}}$
- **five-point RANSAC** 解种子对 → 三角化初始 3D 轨迹
- **PnP** 增量配准其余帧，必要时回退到**双视图尺度链**

#### (c) BA、致密化与认证

- 在**置信度加权的重投影误差**上做**鲁棒 BA**，联合精化位姿、$\log f_{\text{BA}}$ 与 3D 点
- 通过**多视图对极搜索**致密化轨迹（补上稀疏匹配漏掉的像素）
- **认证**相机与图像对：依据**内点数、重投影误差、相对基线、视差**
  → 未认证的图像对**训练梯度为零**

### 3.2 学生：双视图网络

**输入**：仅两张**未标定**图像。单次前向。

| 组件 | 细节 |
|---|---|
| **骨干** | 多层 DINOv3 patch token（**顶层 encoder block 加 LoRA**） |
| **融合** | 与可学习 **camera token** 拼接 |
| **Transformer** | **交替 cross-view 与 intra-frame 注意力** |
| **对称推理** | $(I_A, I_B)$ 与 $(I_B, I_A)$ 两次前向 |

**四个预测头**：

1. **位姿 + 焦距**：MLP 头作用于 camera token，预测相对相似变换 $(R_{AB}, t_{AB}, s_{AB}) \in \mathrm{Sim}(3)$ 及逐图焦距 $(\hat f_A, \hat f_B)$ → 支持**未标定推理**
2. **稠密 3D 点图**：两个 **DPT 头**回归逐像素 3D 点图 $(X_A^A, X_B^A)$（在相机 A 系下）+ 正置信度图 $(C_A^A, C_B^A)$
3. **Cross-Depth**：交叉深度
4. **XMatch（特征锚定交叉匹配器）**：见下

#### XMatch 的「锚定」设计（本文的精妙之处）

> 原始 2D DINOv3 匹配**缺乏跨视图上下文**且被**量化到 patch 网格**；而无约束的学习式匹配器会**坍缩到自洽的错误**上。

**解法**：**零初始化**的头从交叉注意力 token 预测一个 **tanh 有界残差**，加到每个归一化 DINOv3 token 上

$$\tilde{f} = \frac{f + \Delta}{\|f + \Delta\|}, \qquad \|\Delta\| \text{ 受 tanh 约束}$$

> **关键约束**：精化后的特征保持在原 token 的 **30° 角度锥**内。

→ **注入跨视图上下文的同时不偏离 2D 先验**。随后经 **dual-softmax 粗匹配 + 局部精修**得到亚像素对应点。

### 3.3 训练：两阶段

#### Stage I：直接教师监督

$$\mathcal{L} = \lambda_{\text{pm}}\mathcal{L}_{\text{pm}} + \lambda_{\text{pose}}\mathcal{L}_{\text{pose}} + \lambda_{\text.track}}\mathcal{L}_{\text{track}} + \lambda_{\text{focal}}\mathcal{L}_{\text{focal}}$$

| 损失 | 细节 |
|---|---|
| $\mathcal{L}_{\text{pm}}$ | 尺度归一化、置信度加权的 3D 点图回归损失。**仅在有教师轨迹的像素**（$\Omega_V$）上计算 → **未跟踪像素不受惩罚** → 完整平滑的表面几何**自然涌现**（靠共享 DINOv3 骨干 + 卷积 DPT 头） |
| $\mathcal{L}_{\text{pose}}$ | 相对位姿 $(R_{AB}, t_{AB})$ 与尺度 $s_{AB}$，对齐**规范（gauge-normalized）**目标 |
| $\mathcal{L}_{\text{track}}$ | XMatch 在可见 3D 轨迹上的粗对数似然 + 亚像素坐标 |
| $\mathcal{L}_{\text{focal}}$ | $\log(\hat f / f_{\text{BA}})$ 的 **Huber 损失** |

> **无光度损失、无平滑正则项** —— 纯几何目标。

#### Stage II：闭环监督

Stage I 后，学生的 XMatch 头产出**比冻结 2D DINOv3 特征更干净**的亚像素对应点，尤其在**更宽基线**上。

→ **把教师内部的 DINOv3 匹配替换为 Stage I 学生的对应点**，重跑 BA，刷新伪标签，继续训练。**所有求解器阈值与损失权重保持不变**。

### 3.4 推理

**双视图**：单次前向输出稠密深度 + 3D 点图。位姿两种方式：
- (i) 位姿头**直接读出**（无求解器）
- (ii) **几何后精化（默认）**：由预测的焦距 + 点图 + 亚像素匹配，在 **2D 像素空间**用 five-point + PnP 恢复位姿 → **避免 3D–3D Umeyama 对齐的质心偏差**

**多视图**：聚合成对预测
- 位姿：pose-head 输出的**位姿同步**（无求解器）或**自标定 BA 后精化**（默认）→ 全局一致位姿
- 深度：**置信度加权的星图融合**（star-graph fusion）

> **两种模式下都可在不重训的前提下可选地提供已知内参 $K$。**

---

## 四、算法复杂度

| 项 | 评估 |
|---|---|
| **教师（训练期）** | 16 帧片段上的自标定 BA + 致密化 + 认证。**训练期一次性成本**，推理时不需要 |
| **学生（推理）** | **单次前向**（双视图）。Transformer + 两个 DPT 头 → $O(N_{\text{patch}})$ 注意力 + $O(N_{\text{px}})$ 卷积解码 |
| **多视图推理** | $O(V)$ 次成对前向 + 一次 BA（可选） |
| **空间复杂度** | DINOv3 patch token 缓存 + 点图/深度（稠密，逐像素） |
| **闭环增益** | Stage II 需重跑 BA（教师成本 × 一次） |

---

## 五、实现难度与数值稳定性

| 项 | 评估 |
|---|---|
| **算法复杂度** | **高**。需要：自标定 BA（自写或改 COLMAP）、five-point/PnP/本质矩阵自标定、dual-softmax 匹配、亚像素 soft-argmax、循环一致轨迹合并、局部仿射雅可比传播、DPT 头、LoRA 适配 |
| **数值稳定性** | BA 用**置信度加权 + 鲁棒核**；焦距在 $\log$ 空间优化（$f>0$ 保证）；**认证机制**（内点数/重投影误差/基线/视差）主动剔除坏监督 → **训练梯度质量有保障**。XMatch 的 **30° 角度锥 + tanh 界**是关键的抗坍缩机制 |
| **依赖项** | COLMAP / GLOMAP、DINOv3、PyTorch、LoRA |
| **风险** | 教师求解质量是上限（但**论文证明学生可超越**）；Stage I 伪标签稀疏 → 早期训练信号弱 |

---

## 六、实验结论

### 6.1 核心定量结论

| 任务 | 结论 |
|---|---|
| **双视图位姿** | 超过外观型方法（E-RayZer 等）**与经典 BA** |
| **多视图位姿** | 同上 |
| **稠密深度** | **超过其 16 视图 BA 教师**，闭环刷新后进一步提升 |
| **跨域迁移** | 强于渲染/光度方法 |
| **与 SOTA 自监督模型** | 大幅领先 |
| **多视图经典求解器 vs 自监督网络** | **经典求解器匹配或超过**（视图充足时）→ 揭示先前评估盲点 |

### 6.2 关键定性结论

- 学生**仅用稀疏、含噪的 SfM 伪标签训练**，却在**经典求解器失败之处成功**：
  - 从**仅两张未标定视图**估计准确位姿
  - 预测**求解器未跟踪像素处**的稠密深度
  - 即使在**已跟踪点上**，学生预测**比求解器初始估计更接近真值**
- **可随无标注视频与编码器规模扩展**

---

## 七、局限性

- **教师需要 16 帧重叠片段** → 训练数据必须来自视频序列（限制了纯图像数据集的使用）
- **场景必须静态**（"从静态场景的无定位片段学习"）→ 动态场景不适用
- **代码未发布**（"code will be released upon publication"）
- **Stage II 闭环需重跑 BA** → 训练成本增加
- **多视图推理需聚合成对预测** → 非端到端全局优化

---

## 八、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 采纳「**几何监督 > 光度监督**」的判断 | 若管线中有无标注 3D 数据（多视角视频、扫描序列），**光度重投影/渲染损失会纠缠几何与光照**。本文证明**经典 BA 求解器在多视图下已匹配或超过自监督网络** → **先用 BA 生成伪标签**，再训练前馈网络 |
| **P0** | 采纳「**未跟踪像素不惩罚**」的损失设计 | 只在有真值的像素上算损失，让完整几何**通过共享骨干自然涌现**。这是稀疏监督下训练稠密预测的通用模式 |
| **P0** | 采纳「**认证机制**」：内点数 / 重投影误差 / 基线 / 视差 → 坏样本梯度置零 | 极低成本地**大幅提升伪标签质量**。可直接套用到任何自蒸馏 / 自训练管线 |
| **P1** | 借鉴「**锚定 + 有界残差**」的匹配器设计 | 学习式匹配器易**坍缩到自洽错误**；把残差限制在原特征 **30° 锥**内是简洁有效的正则 |
| **P1** | 借鉴「**避免 3D–3D Umeyama 质心偏差**」的工程细节 | 位姿估计尽量在 **2D 像素空间**（five-point + PnP）做，而非 3D 点云对齐 |
| **P2** | 关注「**学生超越教师 + 闭环刷新**」范式 | 伪标签质量不是精度上界 → **主动用学生改进教师，再刷新伪标签**。这是自蒸馏类方法的通用加速回路 |

---

## 九、相关笔记

- [[2026-12-16-PNFSurf-Projective-Normal-Field-Surface-Reconstruction]] —— 几何重建与法向场
- [[2026-12-15-VoxWeave-Watertight-Mesh-Reconstruction]] —— 稠密网格重建
- [[2026-12-16-MATE-CAD-Mechanical-Assembly-Benchmark]] —— CAD 几何与装配
- [[2026-12-17-Spectral-Frame-Fields-over-Shape-Spaces]] —— 「用可证明结构替代盲目优化」

---

## 十、原文摘录

```
we show that the resulting model far exceeds its own training signal, enabling dense
depth reconstruction, two-view pose estimation and pairwise image correspondences
with quality surpassing its initial multi-view teacher.

Separately, we also show that in a wide range of indoor and outdoor benchmarks,
classical 3D solvers already match or exceed published appearance-based self-supervised
networks when many views are available, highlighting a blind spot in previous evaluations.

Put differently, initial pseudo-label quality is not an upper bound on final model accuracy.

the refined feature within a 30 degree angular cone of the original
```
