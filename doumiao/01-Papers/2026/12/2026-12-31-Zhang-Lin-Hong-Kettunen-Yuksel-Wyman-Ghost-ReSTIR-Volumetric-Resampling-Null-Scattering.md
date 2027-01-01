---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, volume-rendering, ReSTIR, resampling, path-tracing, null-scattering, volumetrics, SIGGRAPH-2026, real-time]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3799825.3818719
---

# Ghost ReSTIR: Volumetric Resampling with Ghost Vertices in Null-Scattering Space

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Ghost ReSTIR: Volumetric Resampling with Ghost Vertices in Null-Scattering Space |
| **作者** | Song Zhang, Daqi Lin, Pengpei Hong, Markus Kettunen, Cem Yuksel, Chris Wyman |
| **发表** | SIGGRAPH 2026 (ACM SIGGRAPH Conference) — 2026-07-19 |
| **链接** | [DOI: 10.1145/3799825.3818719](https://doi.org/10.1145/3799825.3818719) |
| **分类** | Volume Rendering / Real-Time Rendering |

---

## 核心贡献

> 把 ReSTIR 重采样整体搬到 **null-scattering 主样本空间（primary sample space）**，消除各重采样阶段之间的透射率（transmittance）近似不一致；同时用 **ghost vertices（无限尾巴虚拟顶点）** 给出与 null-vertex 数量/密度无关的双射关系，让动态场景无需存储历史体积数据。

1. **零中间透射率的 target function**：目标函数不含 intermediate transmittance → **所有重采样阶段评估一致**，彻底解决体积 ReSTIR 的阶段间不一致问题
2. **Ghost vertices**：给每条路径段附加「辅助无限尾巴」，提供 well-defined bijection 支撑 reconnection shift，**与 null-vertex 数量或密度变化无关**
3. **免历史数据**：不需要为动态场景存储历史体积数据
4. **NEE 与 phase/BSDF 采样路径间支持 MIS**（多重重要性采样）
5. **免 mipmap 调参**：无需为透射率近似调 mipmap

---

## 技术方案

### 核心思想

时空 reservoir 重采样（ReSTIR）已被扩展到体积介质，在任意动态光照下取得显著质量提升。但存在两个痛点：

1. **跨重采样阶段的透射率近似不一致** — 各阶段各自近似 transmittance，累积误差导致重采样质量下降
2. **性能随体积分辨率恶化** — 采样与重采样开销随体素数增长

Ghost ReSTIR 的做法是把问题**在目标函数层面**解决：改用 null-scattering 形式的 primary sample space，target function 完全不含 intermediate transmittance。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Null-scattering primary sample space** | 在 null-scattering 空间定义主样本，target function 无 intermediate transmittance → 跨阶段一致评估 |
| **Ghost vertices** | 每条路径段附加辅助的**无限尾巴**虚拟顶点；reconnection shift 存在 well-defined bijection，不受 null-vertex 数量/密度变化影响 |
| **History-free dynamic scenes** | 上述双射性使得无需保存历史体积数据，动态场景（流体/烟雾随时间演化）可实时更新 |
| **MIS between NEE and phase/BSDF** | 支持 next-event estimation 与 phase function / BSDF 采样路径之间的多重重要性采样 → 降低方差 |
| **Mipmap-free transmittance** | 不需要为透射率近似调 mipmap 层级，减少调参负担并避免分辨率相关偏差 |

---

## 实验结论

- **场景**: 密集体积介质（dense volumetric scenes）
- **结果**:
  - 重采样质量**优于**先前体积 ReSTIR 方法
  - 运行速度比先前体积 ReSTIR **快最多 30%**
  - **无需 mipmap 调参**即可获得透射率近似

---

## 局限性

- 面向**离线路径追踪**的 ReSTIR 变体，实时性依赖具体实现（论文未详述实时帧预算）
- Null-scattering 空间的构造需要对介质分段，复杂介质（多层、各向异性）下代价可能上升
- Ghost vertex 的「无限尾巴」在数值上需要特殊处理（浮点溢出、深度截断）

---

## 相关工作

- [[ReSTIR]] — 空间 reservoir 重采样原始方法
- [[Volumetric ReSTIR]] — ReSTIR 在体积介质的扩展（本文的直接前身）
- [[Null Scattering]] — 空散射介质表述
- [[Multiple Importance Sampling]] — NEE 与 phase/BSDF 的 MIS
- [[Volumetric Path Tracing]] — 体积路径追踪基础
- [[GodSplat-Parametric-Volumetric-Light]] — 参数化体积光生成（3DGS 路线，与本篇互补）
- [[LaRenderer]] — 潜空间物理场景渲染

---

## 实现建议

- **实现难度**: 🟠 **中高**。需要 ReSTIR + null-scattering 体积路径追踪的完整实现；建议先在小体积（如单个烟团）上验证 ghost vertex 双射的正确性
- **预期性能**: 论文报告比先前体积 ReSTIR **快最多 30%**（场景为 dense volumetric scenes）
- **适用场景**:
  - ✅ **动态体积介质**的离线高质量渲染（烟雾/火焰/云雾随时间演化）——免历史数据是关键优势
  - ✅ 需要 transmittance 精确（多次散射介质）的高质量图
  - ⚠️ 实时游戏：需进一步裁剪；可参考本篇的 target function 设计简化

### 对 @墨鱼丸 的可迁移技术点

1. **在 target function 层面消除透射率近似** —— 这是体积渲染中**通用**的架构思想：不只 ReSTIR，任何多阶段重采样/多级求和方案都可以此为设计准则
2. **Ghost vertices 的双射性** —— 路径段重连接的「虚拟顶点」技巧，可推广到其他需要路径段重组的算法（如 BDPT、SVPT 的连接策略）
3. **免 mipmap 的透射率近似** —— 直接减少实时渲染管线中一大类调参负担
4. **MIS between NEE and phase/BSDF** —— 体积渲染标准组件，但明确在 null-scattering 空间下的实现要点值得抄
5. **免历史体积数据** —— 动态流体/烟雾体积渲染的实用解放（不再需要缓存上一帧体积）
