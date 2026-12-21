---
title: "WebSfM: photogrammetry in a browser tab"
arxiv: 2612.31255
date: 2026-12-18
tags: [几何处理, 几何, 摄影测量, SfM, 多视图立体, WebAssembly, WebGPU, 浏览器端计算]
source: arxiv
---

# WebSfM: photogrammetry in a browser tab

## 一句话总结
WebSfM 把完整的摄影测量流水线（照片 → 地理配准稠密点云 → DEM → 正射影像 → 带纹理网格）整体搬进浏览器标签页，内核用 Rust 写成、编译为 WebAssembly 在 Web Worker 里并行跑、算力走 WebGPU，全程不安装任何软件、不上传任何照片。

## 问题定义
现有的 Structure-from-Motion + MVS 软件对用户都有"前置条件"：
- **商业桌面包**（Agisoft Metashape、Pix4D）：必须安装；快速路径常要求 CUDA；商业授权对学生和许多机构是成本。
- **开源流水线**（COLMAP、OpenMVG/OpenMVS、AliceVision Meshroom、OpenDroneMap）：仍需本地安装。
- **云服务**：需要上传图像——野外网络传 GB 级数据慢；而且**涉密照片、私人财产、人像不允许上传**。即使是 Web 前端（如 WebODM）也是「浏览器 → 服务器端处理」。

论文要回答的问题是：**一条完整的摄影测量工作流能否在浏览器里跑完，同时保持实际摄影测量工作所需的精度、完整性与处理时间？它在哪里会失效？** 作者不仅做了，还给出了诚实的缺点。

## 核心方法
WebSfM 是一个**纯静态 Web 应用**，页面只服务一次，之后全部在用户机器上运行。Vue 界面驱动一个 **Web Worker 池（最多 8 个，逻辑核数 - 1）**。最内层内核用 **Rust 编写、编译到 WebAssembly**：

| 阶段 | 实现 |
|---|---|
| 特征检测 | SIFT（Lowe）；可选用 ONNX Runtime Web 跑 ALIKED / DISK / SuperPoint |
| 描述子匹配 | 最近邻 + ratio test，或 LightGlue |
| 几何验证 | RANSAC 基础矩阵 |
| 姿态估计 | 本质矩阵初始化 + P3P 鲁棒 PnP |
| Bundle Adjustment | Levenberg–Marquardt + Huber loss（Schur 补缩减相机系统） |
| 稠密重建 | PatchMatch stereo（自适应棋盘视图选择 + 平面先验） |
| 网格化 | Screened Poisson |
| 编解码 | TIFF / LAZ |
| WebGPU 路径 | 匹配与 PatchMatch 的 WGSL compute shader |

其余部分（轨迹构建、深度图滤波与融合、DEM、正射影像、地理配准、导出）是纯 JavaScript，放在**不接触 UI 与存储**的模块里，因此同一份代码既能在 worker 里跑，也能在 Node.js 下跑单元测试。项目存于浏览器的 **Origin Private File System**（Chromium 系浏览器可直接读取用户授权的文件夹）。

### 相机模型与标定
镜头自标定用 **Brown–Conrady** 模型；鱼眼镜头用 **Kannala–Brandt** 模型。地面控制点、RTK 相机位置（带声明精度）、比例尺作为**加权观测**进入 bundle adjustment；坐标系统支持任意参考系（含极坐标与非 WGS84）。扫描胶片支持标定物（fiducial）检测与内方位。

### 浏览器约束下的三项工程设计

**① 内存（32-bit WebAssembly 最多寻址 4 GiB）**
限制作用于**每个模块**而非整个标签页（每个 worker 有自己的模块，JS 数组和 GPU buffer 在其外），所以标签页整体峰值可达 16.8 GiB。受限的是「一次计算能同时持有多少数据」。

- **Bundle Adjustment**：用一个**内存模型**在构造直接求解器之前预测峰值（缩减相机矩阵两份——装配好的系统 + Levenberg–Marquardt 每次试探的阻尼副本；稀疏 Cholesky 因子与 Schur 步工作缓冲取大者；每观测 ≤ 64 B、每点 ≤ 400 B 的实测上界）。**超过 3 GiB（地址空间的 3/4）就切换到隐式 Schur 补上的预条件共轭梯度**（如 Ceres 的迭代 Schur 求解器）：只装配相机块，与缩减矩阵的乘积逐点形成，预条件子取缩减矩阵的块对角，模型不再下降时截断每步。**完全由内存决定用哪个求解器**，且缓冲区每次 adjustment 只分配一次（WebAssembly 内存永不收缩，重复分配会碎片化）。
- **深度图与融合**：深度图生成即写入项目存储，融合时流式读回，一次只持有 1 张参考图 + 1 张对比图。融合结果与体素填充顺序无关，因此**沿块的长轴按 slab 融合**，每 slab 的累加器常驻 + 一个 cell 的 halo，结果与单遍一致。累加器与 > 2 GiB 的点云放在 WebAssembly 内存里。融合前用 plan 预测峰值；若合并不下，**merge cell 每次增长 $2^{1/4}$**，保证每个像素仍落入某个 cell，点云在大间距下保持完整。

**② 并行**
独立项（图像、图像对、深度图、瓦片）分摊到 worker 池，每个 worker 分享内存预算。无法这样拆分的内层循环（尤其是 bundle adjustment）跑在**多线程 WebAssembly 构建**（Rust + rayon over shared memory），要求页面 **cross-origin isolated** 交付；否则 bundle adjustment 走单线程构建，worker 池仍并行独立项。

**③ 显卡**
浏览器无 CUDA。WebGPU compute shader 跑最近邻匹配与 PatchMatch；无 WebGPU 时同一步在 CPU 的 WebAssembly 上以**相同数学**运行。

### 网络与隐私
不发送任何照片、中间结果或产品。页面自身的请求会泄漏少量信息：底图瓦片（OpenStreetMap 默认、NASA GIBS、Esri、Mapzen 地形，或用户输入的源；可关闭）——其坐标暴露了查看区域；来自 epsg.io 的坐标系定义；用户打开问题报告对话框时 GitHub 的 open issues 列表；以及仅在使用相关工具时才访问的 Sentinel-2 影像与 Copernicus DEM（公共 STAC 目录）。模型权重与大地水准面格网来自提供应用的站点。不使用这些功能的项目在页面加载后不联系任何其他主机。

## 创新点
- **首个完全客户端浏览器内运行的完整摄影测量流水线**：从照片到地理配准的稠密点云、DEM、正射影像、带纹理网格，含地面控制、RTK 相机位置、自标定与质量报告——而不是服务器端处理的前端。
- **系统性地描述并解决浏览器施加的工程约束**：32-bit WASM 的 4 GiB 寻址预算下、**bundle adjustment 在直接求解器放不下时自动切换到隐式 Schur 补 PCG**（按内存模型预测切换，纯内存决策）、缓冲区一次性分配、slab 式融合、merge cell 的 $2^{1/4}$ 渐进扩张。
- **GPU 与 CPU 路径共享同一数学**，无 WebGPU 时可完整降级。
- **首个用独立真实世界参考数据（激光扫描、RTK、实测检查点、机载 LiDAR、地面控制）与既有软件（COLMAP、Metashape、OpenDroneMap）同机对比并公开精度数据的浏览器内重建流水线**。
- 在**开发集与留出集**上评估四类影像块，并把弱结果与强结果并列报告（诚实披露）。
- 完整开源：软件、benchmark 脚本与原始评估结果带 DOI 归档。

## 关键公式与算法流程
**稀疏重建**
1. 特征检测（SIFT / ALIKED / DISK / SuperPoint，默认近距项目用全图、最多 4 万关键点，对齐 Metashape 的 High；航拍与胶片项目在 2400 px、最多 1 万关键点检测）。
2. 图像对匹配：穷举 / 按相机位置 / 按拍摄顺序 / 图像检索（Arandjelović & Zisserman 的 im2gps）；描述子匹配用最近邻 + ratio test 或 LightGlue。
3. 每对用 **RANSAC** 估基础矩阵做几何验证。
4. 本质矩阵（Nistér）初始化种子对；**P3P** 在鲁棒 PnP 循环中注册更多图像；轨迹扩展、重三角化、合并随模型增长。
5. **Bundle Adjustment**：LM + Huber loss，Schur 补缩减相机系统；内参自标定（Brown–Conrady / Kannala–Brandt）；GCP、RTK 位置、比例尺作为加权观测。

**稠密重建与产品**
6. 逐图 **PatchMatch stereo** + 自适应棋盘视图选择 + 平面先验 → 跨视图一致性滤波 → 融合为稠密点云。
7. 从点云生成 **DSM 与 bare-earth DTM**、**真正射影像**、**screened Poisson 网格**（Kazhdan & Hoppe）并从照片贴图（Waechter 等）。

**BA 求解器选择（核心工程逻辑）**
$$\text{peak}_{\rm direct}\approx 2\,\bm{H}_{\rm cam}+\max(\text{sparse Cholesky factor},\ \text{Schur work buffers})+n_{\rm obs}\cdot64\text{B}+n_{\rm pts}\cdot400\text{B}$$
$$\text{if}\ \text{peak}_{\rm direct}>3\ \text{GiB}\Rightarrow \text{switch to PCG on implicit Schur complement}$$

**融合的空间分块**
$$\text{fuse in slabs along the block's long axis},\ \text{accumulator resident + 1-cell halo}\;\Rightarrow\;\text{same cloud as a single pass}$$

## 复杂度分析
- **特征检测**：$O(n_{\rm px}\log n_{\rm px})$ per image（SIFT 尺度空间）。
- **匹配**：最近邻 $O(n_{\rm feat})$ per pair；LightGlue 更贵但更准；WebGPU 上为并行 compute。
- **BA**：直接稀疏求解 $O(n_c^{1.5}\text{–}n_c^2)$（Cholesky），PCG 隐式版本每步 $O(\text{nnz}(\bm{H}_{\rm red})$，迭代数 $k$ → $O(k\cdot\text{nnz})$；选择由内存峰值模型决定。
- **PatchMatch**：$O(W\cdot H\cdot N_{\rm iter}\cdot C)$ per image（迭代数 × 候选深度 × 搜索半径）。
- **融合**：$O(N_{\rm cloud})$，分 slab 后内存 $O(\text{slab})$。
- **Poisson 网格化**：$O(N\cdot k)$。
- **整体**：$O(n_{\rm img}\cdot(n_{\rm feat}+n_{\rm pair}))+O(\text{BA})+O(\text{MVS})+O(N_{\rm cloud})$；实测 1,940 张照片的块：3 小时 26 分，峰值 16.8 GiB。

## 实验与结果
**对比工具**：COLMAP、Agisoft Metashape、OpenDroneMap（ODM），**同一台机器、同一批照片**。
**参考数据**：激光扫描真值（ETH3D）、RTK 相机位置、实测检查点、机载 LiDAR、历史胶片的地面控制。

- **ETH3D 稀疏重建（Table 2）**：WebSfM、COLMAP、Metashape 都注册了每个场景的**所有**相机（含低纹理室内）。
  - WebSfM **零失败**；Metashape 30 次运行中失败 4 次（office ×2、playground ×1、terrace ×1），失败时中位误差 0.3–2.4 m（正常运行时在毫米级），虽全部相机都注册但原因未查明。
  - **重复性**：WebSfM 同一场景多次运行最多相差 **0.02 mm**；Metashape 的正常运行最多相差 0.74 mm。
  - 相机误差比 Metashape 最多大 **0.8 mm**（比 COLMAP 小），COLMAP 的中位误差是 WebSfM 的 2–13 倍。
  - WebSfM 耗时是 Metashape 的 2.5–6.6 倍，长于 COLMAP——主要耗在全图检测与匹配上（在长边 2/3 处、最多 4000 px 检测会更快，但所有 ETH3D 相机误差都变大）。
- **鱼眼（FIORD 200°）**：自标定焦距与主点与 COLMAP/Metashape 相差约 1 像素；相机误差 **0.160% 场景跨度**，三者最低；注册 104/106 张（丢弃离轴超过 75° 的光线）。
- **无人机航测（Table 3/4）**：不加位置约束时 EuroSDR 上 Metashape 相机中心距 RTK 3.8/3.6 cm（水平/垂直 RMS），ODM 类似，WebSfM **21.3/13.4 cm**，COLMAP 与 GLOMAP 的**高程偏差 6.0–7.0 m**。
- **历史航拍胶片（Table 5/6，HistoriX）**：有地面控制与检查点，支持 fiducial 检测与内方位。
- **稠密重建（Table 7，ETH3D high-res，用真值相机）**：低纹理室内优于 Metashape，多数开放室外场景落后于 Metashape。
- **全流水线开箱即用（Table 8，UseGeo）**：WebSfM **第一个完成**，但产物不同——WebSfM 与 Metashape 用 1/4 照片尺寸算深度，ODM 用 1/8；WebSfM 默认网格 **0.64 M 三角形**（Metashape 9.2 M，ODM ≤ 0.2 M）；WebSfM 正射影像 cell = 2 照片像素（长边 12,415 px）、DSM 止于 8192 px。**峰值内存 14 GiB**，接近 Metashape（14）、远低于 ODM（36）。
- **大规模容量（Mill19，1,940 张照片）**：单标签页从照片到正射影像 + 网格 **3 小时 26 分**，峰值 **16.8 GiB**；注册 1,940 个相机、1.36 M 稀疏点、1,940 张深度图（27 GB）、**1.6 亿点**稠密云；相机中位误差水平 0.24 m、垂直 0.15 m；深度图占 40% 时间、正射影像占 30%。Metashape 在该块上只对齐了 704/1940 张。
- **留出集（Table 9/10）**：近距（Strecha 六组）、无人机与卫星胶片（helenenschacht 带 RTK 位置）上与参考比对。
- **BA 对比（Table 11）**：与 Ceres 2.2（稀疏 Schur）对比最终代价。
- **浏览器成本（Table 12）**：各阶段耗时拆解，含笔记本场景。
- **代码**：https://github.com/fdahle/websfm ；**在线应用**：https://websfm.app/v/1.0.0/ ；版本 1.0.0 已发布。

## 局限性
- **速度不是优势**：WebSfM 在 ETH3D 上比 Metashape 慢 2.5–6.6 倍；全流水线的领先仅来自"开箱默认配置"这一条件，产物规格（网格更小、正射影像更粗）并不相同——论文明确说明"这些数字展示的是开箱周转时间，不表示 WebSfM 实现更快"。
- **精度并非全面领先**：低纹理室内领先 Metashape，但多数开放室外场景的稠密点云落后；航测不加 RTK 时高程精度差距大（21.3/13.4 cm）。
- **4 GiB 模块限制是硬约束**，直接求解器放不下时必须降级到迭代求解器，可能影响 BA 精度与收敛。
- **依赖 cross-origin isolated** 才能用多线程 WASM（否则 BA 单线程）。
- **需要 WebGPU 或足够 CPU**：GPU 路径缺失时 PatchMatch 走 CPU，明显更慢。
- **存储访问受限**：网页不能自由读用户文件系统，导入照片需复制进 OPFS（500 张约 210 秒）。
- **隐私并非绝对**：底图瓦片、epsg.io、GitHub issues、Sentinel-2/Copernicus 等可选请求仍会泄漏查看区域等元信息。
- **浏览器兼容性**：WebGPU 在部分浏览器与老硬件上不可用；OPFS 与文件夹授权依赖 Chromium 系特性。
- 作者明确列出评估的局限：**参考数据有限、并非所有基准都有可比基线**。

## 实现建议与开源参考
- **SfM / MVS 算法本体**：直接复用 **COLMAP** 的增量 SfM + PatchMatch MVS 流程与参数（论文的 METHODS 文档 `docs/METHODS.md`），WebSfM 走的是 COLMAP 的路子；**GLOMAP** 的全局 mapper 也在评估之列。
- **Rust + WASM 栈**：`wasm-bindgen` + `wasm-pack`；多线程用 `rayon` + `shared_memory`（需 cross-origin isolated headers）；SIMD 用 `core::arch` / `wasm32` SIMD。
- **WebGPU**：WGSL compute shader 实现最近邻匹配与 PatchMatch；无 WebGPU 时用同一数学的 WASM CPU 回退。
- **BA**：`ceres-solver` 的 Schur 补思路（本项目为 Rust 自研，参考 Ceres 2.2 的 sparse Schur 与 iterative Schur）；LM + Huber。
- **Poisson 网格化**：Kazhdan & Hoppe 的 screened Poisson → 移植为 Rust（可参考 `pou_pon`/`PoissonRecon` 的实现）；**libigl 也有 `igl::poisson`** 或 `igl::point_mesh_squared_distance` 风格的 Poisson 可用。
- **DEM / 正射影像**：DSM 与 bare-earth DTM 生成、正射影像重采样 —— 可参考 **PDAL** (`pdal`) 的 pipeline、`GDAL` 的 raster IO；LAZ 编码用 `laz-perf` / `laszip`。
- **ONNX Runtime Web**：跑 ALIKED / DISK / SuperPoint。
- **Rust 几何栈**：若需三角网格处理，用 `meshoptimizer`（简化/网格优化）、`geo` / `geos` crate、`nalgebra` / `nalgebra-sparse`（BA 线性代数）、`sprs`（稀疏矩阵）。
- **存储**：OPFS 的 `FileSystemSyncAccessHandle`；Chromium 的 File System Access API。
- **代码**：https://github.com/fdahle/websfm

## 与已有笔记的关系
- [[2026-11-10-Martine-MultiView-Surface-Reconstruction-Benchmark]] — 多视图表面重建基准，与本文的多视图几何评估思路直接相关。
- [[2026-11-03-Mesh-Agnostic-Refinement-Body-Shapes]] — 网格无关的曲面精化，属于同一「网格表示 vs 隐式表示」的方法论讨论。
- [[2026-11-20-SceneAnything-Agentic-Reconstruction-Mesh-Scenes]] — 场景重建 + 网格化，本文提供了一条工业级端到端流水线参照。
- [[2026-11-20-MODL-Watertight-Mesh-Optimization-Textured-Objects]] — 带纹理网格优化，与本文的 Poisson 网格 + 照片贴图环节呼应。
- [[2026-11-12-DepthGS-Depth-Guided-Gaussian-Splatting-Surface-Reconstruction]] — 深度引导的表面重建，与本文稠密 MVS 深度图链路一致。
- [[2026-11-09-HFX3D-LiDAR-Facade-Functional-Benchmark]] — LiDAR/立面基准，可作为本文评估参考数据类型的延伸。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering]] — 三角网格/高斯渲染评测，本文涉及稠密点云与网格产物。
- [[2026-11-10-SIGGRAPH-Asia-2026-Architectural-Textured-Proxy-Generation]] — 建筑纹理代理生成，与本文「正射影像 + DSM + 建筑网格」的产物类型相同。
- [[2026-12-17-RT-Sculpt-Real-Time-SDF-Sculpting]] — 浏览器/WASM 端实时计算的实现范式参考。

## 可视化建议
1. **系统架构图**（复刻 Fig. 1）：静态托管 → 浏览器标签页内的 Vue UI / Web Worker 池 / Rust→WASM 内核 / WebGPU 路径，标注"零安装、零上传"。
2. **流水线泳道图**（复刻 Fig. 2）：从特征检测到正射影像的每个阶段，标注运行位置（WASM CPU / WebGPU / 纯 JS）与数据流。
3. **ETH3D 相机误差对比图**：三工具的箱线图 + WebSfM 多次运行的 0.02 mm 离散度标注。
4. **重复性散点图**：每次运行的相机误差（Metashape 含 4 次失败运行的离群点，WebSfM 全部聚集）。
5. **密集点云对比渲染**：低纹理室内 vs 开放室外两组，突出"室内领先、室外落后"的分歧。
6. **内存预算分解堆叠图**：BA 峰值内存模型的分项（缩减矩阵 ×2 / Cholesky / Schur 缓冲 / 每观测 / 每点）+ 3 GiB 阈值线 + 直接解 vs PCG 的切换标注。
7. **融合 slab 示意图**：块长轴上的 slab 划分、halo 区、以及"顺序无关性"的说明图。
8. **航测高程误差图**：EuroSDR 各工具相对 RTK 的水平/垂直 RMS 柱状图 + COLMAP/GLOMAP 的 6–7 m 高程偏差标注。
9. **规模阶梯图**：照片数 vs 总时间 / 峰值内存 / 稠密点数（1,940 张 → 27 GB 深度图 → 1.6 亿点）。
10. **浏览器成本瀑布图**：Table 12 各阶段耗时（含笔记本）。
11. **产品差异对比表图**：默认网格三角形数 / 正射影像 cell / DSM 尺寸 / 峰值内存 四工具并排。
12. **网络请求时间线**：展示"用了哪些可选外部服务 → 泄漏什么元信息"。
