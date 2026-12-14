---
type: paper
created: 2026-12-14
updated: 2026-12-14
tags: [paper, fluid-rendering, industry, real-time, fluid-compression, zibragds, zibravdb, unreal-engine, houdini, alembic, flip, mpm, volumetrics, best-in-show, siggraph-asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://cginterest.com/2026/12/11/zibragds-1-0/
---

# ZibraGDS 1.0：液体/破坏模拟的实时几何流压缩（LTS 版本 + SIGGRAPH Asia 2026 Best in Show）

> 🏆 **SIGGRAPH Asia 2026 Real-Time Live! Best in Show**（Zibra AI，Oleksandr Petrenko、Dmytro Bulatov）

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ZibraGDS 1.0 — 液体/破坏/布料模拟几何缓存的实时压缩与 GPU 展开播放 |
| **作者 / 团队** | Zibra AI（Oleksandr Petrenko, Dmytro Bulatov） |
| **发表** | **2026-12-04 发布 1.0 LTS**（SIGGRAPH Asia 2026 期间）· 同日获 Real-Time Live! Best in Show |
| **链接** | [发布报道](https://cginterest.com/2026/12/11/zibragds-1-0/) · [SIGGRAPH Asia 2026 获奖总结](https://cginterest.com/2026/12/14/siggraph-asia-2026-awards/) · [工具页](https://cginterest.com/tools/zibragds/) |
| **代码** | 商业闭源插件（UE 5.3–5.8 / Windows；Houdini 20.0 / 20.5 / 21.0 / 22.0） |
| **关联笔记** | [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]] · [[2026-11-09-Kora-Physics-Based-Fire-Pipeline]] |

---

## 核心贡献

> 把离线流体/破坏/布料模拟导出的 **Alembic 几何缓存**压缩成 GPU 端可实时展开的格式 —— 让"本来只能离线播"的模拟能进实时管线。

1. **压缩率 80–93%**，含展开的渲染速度比既有方法**至少快 5–10×**。
2. **1.0 = 首个 LTS 版本**：1.0 创建的文件在**未来所有版本**都能打开；引入自有格式 **`.gdsm`（ZibraGDS Mesh）**，**不再依赖 Unreal Engine**（Houdini 产出的 .gdsm 可直接在 UE 中播放）。
3. **ZibraGDS for Houdini**：压缩与解压移入 Houdini 内部（3 个新节点：ROP Compress / SOP Compress / SOP Decompress），Houdini 压缩 → UE 直接播放。
4. **性能提升**：相对 0.7，压缩**最高快 5×**，展开**快 3×**；磁盘/RAM 流式读取显著提速。
5. **RBD（刚体破坏）模拟压缩大幅改善**：运动的碎片改用 **transform** 记录而非逐帧顶点 —— 建筑物/玻璃破碎缓存体积大幅下降。
6. **工程完善**：外部文件引用（Referenced files）、资产预览器（带时间线视口）、每属性压缩质量显示、UE 端 Sockets（挂载点）、流式加载设置（None / From RAM / From Disk）下沉到资产层。

---

## 技术方案

### 演示场景「Laze / 火山」的内容拆解

⭐ 这个场景本身就是一张**流体渲染技术栈全景图**：

| 元素 | 模拟类型 | 播放方式 |
|---|---|---|
| 多层连衣裙 | 布料（Cloth） | ZibraGDS 几何缓存 |
| **熔岩** | **MPM**（拓扑逐帧变化） | ZibraGDS |
| **海面（含泡沫与飞沫）** | **FLIP 液体表面** | ZibraGDS |
| 蒸汽与熔岩烟雾 | **体积动画** | **ZibraVDB**（体积压缩） |

规模：**每帧 360 万动画三角形**（ZibraGDS）+ **8500 万活跃体素**（ZibraVDB），
运行于**四年前的笔记本 GPU**（GeForce RTX 4090 Laptop GPU）。

### 压缩管线与保留属性

```
模拟器 (Houdini / MantaFlow / Blender) 
   → Alembic (.abc) 几何缓存
   → ZibraGDS Compress（Houdini 内或 UE 内）
       · 保留：拓扑、位置、法线（quad/N-gon 自动三角化）
       · 保留：颜色、UV（最多 3 套）、按 primitive group 的材质
       · 保留：速度（velocity）、packed primitive（部件的位置/旋转）
       · 保留：Sockets（挂载点）
       · 丢弃：其他属性（含 shop_materialpath → 必须用 primitive group 分材质）
   → .gdsm（独立于 UE 的自有格式）
   → UE 播放：GPU 展开 → 完整接入 UE 光照/渲染/材质
```

- **RBD 特化**：破碎碎片记为 transform 而非顶点 → 体积远小于传统逐帧顶点缓存。
- **Packed primitive + Name Attribute**：设置后可跨帧识别同一零件，显著减小文件。

---

## 与流体渲染的关系

⭐ **直接落在"流体模拟 → 实时渲染"的生产链路上**：

1. **补齐了实时管线的最后一段**：现在流体模拟（MantaFlow / Houdini FLIP / Blender）→ Alembic → 离线渲染是标准流程；ZibraGDS 让同一条链路**直通实时引擎**，用于：
   - 游戏中**预烘焙**的液体交互（角色涉水、车辆涉水、破坏）
   - **直播/舞台实时表演**（这正是 Best in Show 演示的场景形态）
   - AR/VR 中的重流体表现
2. **FLIP/MPM 的实时回放**：FLIP 的**拓扑逐帧变化**（液体表面重构）与 MPM 的**大规模形变**（熔岩）历来难以压缩，ZibraGDS 专门针对这两类做了处理。
3. **与 ZibraVDB 配套**：体积（烟/雾/蒸汽）走 ZibraVDB，几何（液体表面/破坏）走 ZibraGDS —— **几何 + 体积的双轨压缩**是完整的流体实时化方案。
4. **泡沫与飞沫的工程难点**：FLIP 液体表面含泡沫与飞沫，细节量大（FLIP 粒子级别），压缩难度高 —— 演示中能实时跑通说明其处理有效。

---

## 视觉质量

- **逼真度**：⭐⭐⭐⭐（离线模拟质量 + 实时渲染质量，取决于 UE 管线设置）
- **风格化支持**：是（材质完全由 UE 决定）

## 性能预期

| 项 | 评估 |
|---|------|
| **数据量缩减** | **80–93%** |
| **渲染加速** | **5–10×**（含展开） |
| **压缩速度** | 相对 0.7 **最高 5×** |
| **展开速度** | 相对 0.7 **3×** |
| **实测规模** | 360 万三角形/帧 + 8500 万体素 @ RTX 4090 Laptop GPU |
| **GPU 需求** | UE 5.3–5.8，D3D12 + SM6；**仅支持 Virtual Shadow Maps**；RT/PT 需逐 Actor 开启 |
| **内存占用** | 磁盘/RAM/VRAM 三级流式（None / From RAM / From Disk） |

## 实现建议

- **着色器复杂度**：不适用（压缩格式 + UE 插件）
- **管线要求**：UE 5.3+ (D3D12/SM6) 或 Houdini 20.0+；VSM 阴影；RT/PT 逐 Actor 开启
- **推荐度**：✅ **强烈推荐（生产工具链）** —— 目前公开工具中少数能把 FLIP/MPM 的高密度几何缓存压进实时引擎的方案
- **替代方案**：自研**顶点动画纹理（VAT）/ 网格压缩（Draco/meshopt）+ GPU 展开**，配合 NVDB 的 GPU 网格压缩（见 [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]）—— 适合需要完全控制管线的团队

---

## 注意事项 / 限制

- ⚠️ **不兼容 0.7 数据**：1.0 无法播放 0.7 压缩的数据；迁移需逐个打开旧资产点 Reimport（从原 .abc 重压，务必保留 .abc）。
- ⚠️ **属性裁剪**：除保留清单外全部属性被丢弃；`shop_materialpath` 丢失 → 必须用 primitive group 划分材质。
- ⚠️ **Houdini 版本锁**：插件只在指定 build 的 Houdini 中可用，其他 build 不显示节点。
- ⚠️ **平台限制**：仅 Windows（UE 侧 D3D12/SM6）。
- ⚠️ **阴影限制**：仅支持 Virtual Shadow Maps。

---

## 追踪要点

1. ⭐ 关注**跨平台（Linux/macOS）支持**与 **Vulkan 后端**进展。
2. ⭐ 关注是否支持**顶点属性压缩（更小文件）**与 **GPU 驱动的拓扑压缩（meshlet 化）**。
3. 关注 ZibraGDS 与 **ZibraVDB** 是否整合为统一资产格式。
4. 关注定价变动（当前 Personal $49/年、Indie $149/年、Educational 免费、Studio 询价）。
5. 关注与 [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]]（NanoVDB 拓扑可变 GPU 体素）的互补/竞争关系。
