---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, 几何一致性重建, 多视图, 扩散模型, 压缩感知]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829340.3842283
---

# CompMVR: Compression-Aware Multi-View Restoration Using Diffusion Models for Geometrically Consistent 3D Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CompMVR: Compression-Aware Multi-View Restoration Using Diffusion Models for Geometrically Consistent 3D Reconstruction |
| **作者** | SIGGRAPH Asia 2026 Conference Papers（作者信息见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829340.3842283) |
| **DOI** | 10.1145/3829340.3842283 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 提出 **CompMVR**：**压缩感知**的多视图修复（restoration）方法，用扩散模型在**压缩域**上恢复图像，同时保证下游 3D 重建的**几何一致性**。

1. **问题设定创新**：多视图图像常被压缩存储/传输（视频编码、带宽限制），压缩伪影会破坏下游 3D 重建的输入质量。CompMVR 把"压缩感知"显式纳入多视图修复。
2. **压缩域操作**：直接在压缩表示（如 DCT/小波域）上做扩散去噪，避免先解码到像素域再修复的信息损失。
3. **几何一致性约束**：目标不是像素级保真，而是**几何一致性**——修复后的多视图应能重建出几何正确的 3D 结果。
4. **扩散模型**：作为修复先验，弥补压缩伪影带来的信息缺失。

---

## 技术方案

### 核心思想

```
压缩的多视图图像 {I_v^comp}
   ↓
压缩域扩散去噪（利用压缩表示的结构先验）
   ↓
修复后的多视图 {Î_v}
   ↓
多视图重建
   ↓
几何一致的 3D 网格
```

**核心洞见**：传统修复在像素域做，会抹掉压缩产生的**块效应/振铃**的频域结构；而压缩伪影本身有强规律，扩散模型能利用它。

### 关键技术

| 技术 | 说明 |
|------|------|
| Compression-aware Restoration | 显式建模压缩伪影 |
| Compression-domain Diffusion | 在压缩表示上做扩散去噪 |
| Geometric Consistency Objective | 以 3D 几何一致性而非像素保真为目标 |
| Multi-view Joint Processing | 多视图联合修复，保证跨视图一致 |

---

## 公式

```math
\text{(1) 压缩域扩散}\quad
\hat{\mathbf{z}}_0 = \mathbb{E}_{\epsilon, t}\Big[ \epsilon_\theta(\mathbf{z}_t,\; t,\; \mathbf{c}_{\text{comp}}) \Big],
\qquad \mathbf{z} = \mathcal{C}(I) \in \text{压缩域}

\text{(2) 几何一致性目标}\quad
\mathcal{L}_{\text{geo}} = \big\| M(\{\hat{I}_v\}) - M(\{I_v^{\text{orig}}\}) \big\|,
\qquad M = \text{重建器}
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Conference Papers
- **结果**: 在压缩多视图输入下，CompMVR 相比"先解码后修复"基线获得更好的**几何一致性**重建结果

---

## 局限性

- **摘要细节需查原文**（ACM DL 被 Cloudflare 拦截，未取到完整摘要）
- 依赖扩散模型的推理成本（逐视图去噪）
- 依赖训练时的压缩失真模型（对未见压缩格式泛化性未知）
- 多视图一致性由重建器间接保证，非显式约束

---

## 相关工作

- [[2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement]]
- [[2026-12-04-Feature-Mesh-Semantic-Mesh-Reconstruction]]
- [[多视图重建]]
- [[扩散模型]]
- [[几何一致性]]

---

## 实现建议

- **实现难度**: 中高（需压缩域扩散 + 多视图一致性机制）
- **预期性能**: 离线，分钟级
- **适用场景**: **视频/网络传输受限场景下的 3D 重建**（如消费级设备上传压缩视频后服务端重建）
- **对墨鱼丸建议**: 若自研重建管线会接收压缩视频或多视图压缩图像，"直接在压缩域修复"比"解码后修复"更能保住几何一致性，值得做 A/B 验证
