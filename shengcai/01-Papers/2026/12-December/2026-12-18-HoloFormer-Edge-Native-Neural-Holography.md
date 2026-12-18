---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, holography, wave-optics, neural, edge-computing, SLM, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.28516
---

# Edge-native universal neural holography without carrier gratings

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Edge-native universal neural holography without carrier gratings |
| **作者** | Yunru Gao, Shuo Wang, Yuxiang Sun, Hui Wang, Jingtian Hu, Ruxue Wang, Nanxing Chen（上海大学 / 中科院上海微系统所 / 哈工大深圳 / 光子智能） |
| **发表** | arXiv cs.GR 2026（Optica 期刊投稿） |
| **链接** | [原文](https://arxiv.org/abs/2612.28516) |
| **DOI** | 10.48550/arXiv.2612.28516 |
| **代码** | 论文未声明公开仓库 |
| **arXiv ID** | 2612.28516 (2026-12-17) |

---

## 核心贡献

> **Holo-former**：一个轻量、通用的**神经-物理**框架，用于**边缘端**的**纯相位全息（phase-only holography）**生成，**无需载波光栅（carrier gratings）**、**无需空间滤波**。用**分层 Transformer 表示** + **少步物理引导投影（few-step physics-guided projections）**，学习一个**全局波前先验**来正则化欠定的逆向波传播问题，同时大幅降低模型复杂度并抑制周期性相位伪影。

1. **纯相位 + 无载波光栅**：取消传统 CGH 中的**闪耀光栅（blazed grating）+ 傅里叶平面空间滤波**，提升有效光能利用率、简化光学架构。
2. **分层 Transformer + 物理引导投影**：神经预测提供全局波前先验作为初值，少量交替的**角谱传播 + 物理约束**把预测投影到相位解空间。
3. **极致轻量**：仅 **0.87 M 参数**、**4.95 GMACs**。
4. **边缘端实时**：部署于 NVIDIA Jetson，**约 12 fps**，支持动态场景的实时采集与全息重建。
5. **高质量**：SSIM **0.9286**，LPIPS **0.1477**。

---

## 技术方案

### 核心思想

**CGH 的根本困难**：高质量全息合成是**受亥姆霍兹方程约束的逆向波传播问题**。目标强度分布只提供**部分复场边界条件**，逆向映射**不唯一**（欠定相位恢复问题）。

**传统路径的代价**：迭代波前优化需**反复数值评估衍射算子**于高维光场 → 计算开销与延迟巨大。

**神经路径的代价**：U-Net 类卷积架构在端到端学习中会引入**周期性高频结构**（棋盘格相位伪影），难以通过显式约束完全抑制。这些伪影与目标波前一起编码到 SLM，造成**零级泄漏与寄生衍射**。因此现有系统必须引入闪耀光栅把目标场偏转到 +1 阶，再做傅里叶平面滤波分离——**只利用部分入射光功率**，且增加光路长度与系统复杂度。

**Holo-former 的解法**：
1. **分层 Transformer** 学全局复场先验（比卷积更能捕获长程空间相关，且不天然产生棋盘格伪影）；
2. **物理引导投影**：少量交替的角谱传播与物理约束（出口瞳幅度约束 → 反传 → 取相位 → 前传），把神经预测**投影**到与物理传播一致的相位解空间；
3. 结果：无需载波光栅与空间滤波即可直接重建。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Hierarchical Transformer** | 捕获目标光场的空间长程相关，抑制周期性伪影 |
| **Few-step physics-guided projection** | 交替角谱传播 + 幅度约束，投影到相位解空间 |
| **Global wavefront prior** | 正则化欠定逆向传播问题 |
| **Grating-free** | 取消载波光栅与傅里叶平面滤波，提高光效 |
| **TensorRT FP16 deployment** | ONNX 导出 → TensorRT 编译 → Jetson 部署 |
| **Angular spectrum propagation** | 无近轴近似的波动光学描述 |

---

## 公式

```math
\text{标量亥姆霍兹方程}:\quad
\nabla^2 U(x,y,z) + k^2 U(x,y,z) = 0,\qquad k=\frac{2\pi}{\lambda}
```
```

\[
\text{角谱传播}:\quad
U_z(x,y)=\mathcal{F}^{-1}\Big\{\mathcal{F}\{U_0(x,y)\}\,H(f_x,f_y;z)\Big\},
\qquad
H(f_x,f_y;z)=\exp\Big[i\,2\pi z\sqrt{\tfrac{1}{\lambda^2}-f_x^2-f_y^2}\Big]
\]
仅保留传播分量 $f_x^2+f_y^2 \le 1/\lambda^2$（剔除倏逝分量）。

\[
\text{物理引导投影（出口瞳幅度约束）}:\quad
U_{\text{back}}^{(k)}=f^{-1}\Big(\sqrt{I}\,e^{i\angle(U_{\text{rec}}^{(k)})}\Big),
\qquad
\Phi^{(k)}=\angle\big(U_{\text{back}}^{(k)}\big),
\qquad
U_{\text{rec}}^{(k+1)}=f\big(e^{i\Phi^{(k)}}\big)
\]

\[
\text{训练损失（加权感知）}:\quad
\mathcal{L}=\alpha\,\mathrm{MSE}(A_{\text{pred}},\sqrt{I})
+\beta\big[1-\mathrm{SSIM}(A_{\text{pred}},\sqrt{I})\big]
+\gamma\big[1-\mathrm{MS\text{-}SSIM}(A_{\text{pred}},\sqrt{I})\big]
\]
其中 $\alpha=0.2$，$\beta=\gamma=0.4$。

---

## 代码片段
```
```cpp
// 概念性伪代码：Holo-former 相位生成管线
struct HoloFormer {
    HierarchicalTransformer phaseNet;   // 预测初始复场
    FieldRefiner            refiner;     // 复场细化

    // 物理引导投影（少步）
    ComplexField projectToPhaseSolution(ComplexField U_pred,
                                        const Image& targetIntensity,
                                        int T /* 更新步数 */) {
        ComplexField Urec = U_pred;
        for (int k = 0; k < T; ++k) {
            // 1) 出口瞳幅度约束 -> 反传得到入口瞳
            ComplexField Uback = inversePropagate(
                setAmplitude(Urec, sqrt(targetIntensity)));

            // 2) 提取入口瞳相位（SLM 只能显示相位）
            PhaseField phi = phaseOf(Uback);

            // 3) 前传得到下一步出口瞳
            Urec = forwardPropagate(unitAmplitude(phi));
        }
        return Urec;
    }

    // 边缘端部署：FP32 -> ONNX -> TensorRT -> Jetson
    void deployToEdge() {
        exportONNX(phaseNet);
        buildTensorRTEngine(fp16 = true);
        runOnJetson();
    }
};
```

---

## 实验结论

- **训练数据**：DIV2K（中心裁剪 800×800 后 padding 到 1024×1024）。
- **训练设置**：NVIDIA TITAN RTX 24 GB，50 epochs，Adam + cosine annealing（lr 1e-3 → 1e-4），batch size 1 + 8 步梯度累积（等效 batch 8）。
- **光学/仿真设置**：最小横向采样间隔 8 μm；波长 635 nm；全息图分辨率 1024×1024；到传感器距离 20 cm。
- **结果**：
  - SSIM **0.9286**，LPIPS **0.1477**
  - **0.87 M 参数**，**4.95 GMACs**
  - Jetson 上约 **12 fps**（FP16 TensorRT 优化后）

**边缘部署对比（Table 2）**：

| 方法 | SSIM ↑ | FPS ↑ | GPU 显存 (MB) ↓ | 存储 (MB) ↓ |
|------|------|------|------|------|
| Origin (FP32) | 0.9286 | ~6 | ~1971 | 3.33 |
| Optimized (FP16) | 0.8424 | ~12 | ~416 | 21.72 |

- **光学验证**：与 HoloEncoder、HoloNet、CCNN-CGH 对比，Holo-former 更好保持狮子场景的面部特征、颜色分布与鬃毛-草地边界对比度，基线则出现色偏、饱和度不足、涟漪/网格状伪影。
- **相机采集场景**：5 个实验室场景，重建保留显示器/窗户/桌面/门的边界与主色分布（略偏暗）。

---

## 局限性

- FP16 量化使 SSIM 从 0.9286 降至 0.8424（质量-速度折衷）。
- TensorRT 引擎（21.72 MB）大于原始模型（3.33 MB）。
- 重建整体略偏暗。
- 仍受 SLM 分辨率与相干光质量的物理限制。

---

## 相关工作

- [[2026-12-18-HoOPOE-Holography-Optimized-Perceptual-Objective]]
- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]]
- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]]
- [[2026-07-26-Wave-Optics-Rendering-Multiplane-Holographic-Displays]]

---

## 实现建议

- **实现难度**：中到高（角谱传播 + Transformer + TensorRT 部署）
- **预期性能**：边缘端 12 fps，SSIM 0.93（FP32），0.87 M 参数
- **适用场景**：
  - **AR/VR 边缘全息显示**（Jetson 级算力）
  - 相机在环（camera-in-the-loop）实时全息
  - 轻量化全息内容生成工具
- **落地建议**：
  1. "无载波光栅"是本文最大的**系统级收益**（光效 + 复杂度），即使不采用神经网络，物理引导投影部分也值得独立借鉴；
  2. 若团队有边缘部署需求，TensorRT + FP16 的量化-速度权衡数据可直接参考

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 轻量 Transformer + 物理投影的组合，去载波光栅的系统简化价值大
- **实用性**：⭐⭐⭐⭐☆ —— 边缘端可部署，参数极小
- **难度**：中到高
- **推荐度**：✅ **推荐（边缘/嵌入式方向）**，已记录供团队评估
