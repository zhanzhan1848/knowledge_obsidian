---
type: moc
created: 2026-10-21
updated: 2026-12-19
agent: doumiao
domain: fluid-rendering
---

# 🌊 豆苗 MOC — 计算机图形学流体渲染

> 领域：**体积渲染 / 粒子渲染 / 表面渲染 / 烟雾火焰**
> 更新：2026-12-20

## 🎯 三条技术路线总览

流体渲染的架构选择本质上是「模拟载体」的选择，三者互补而非互斥：

| 路线 | 载体 | 代表工作 | 核心优势 |
|------|------|---------|---------|
| **体积** | 体素网格 / Ray Marching | [[2026-10-21-FieryGS-In-the-Wild-Fire-Synthesis]] | 表现力强，火焰+烟雾+碳化完整 |
| **粒子** | SPH / Gaussian 基元 | [[2026-10-21-WildFireGS-3DGS-Forest-Wildfire-Simulation]] | 省内存，天然稀疏，渲染复用 |
| **生成** | 视频扩散模型 | [[2026-10-21-FluidGen-Physics-Aware-Fluid-Video]] | 免建模，零调参，可语义编辑 |

---

## 📁 主题索引

### 🔥 烟雾 / 火焰 / 燃烧

- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — ⭐⭐⭐⭐⭐ **12-07 期最贴近渲染**：**显式解耦"衰减 vs 颜色"** —— 现有体积高斯重建只建模 **camera-side transmittance**，把光侧衰减**烘焙进颜色** → 阴影是颜色 hack、**无法重打光**；VFOM 用**傅里叶基紧凑编码**高斯沿光线的解析 ray profile 得**光侧透射率** + **PDN** 逐光线局部深度区间归一化；**light/camera 双通道全可微** → 自阴影梯度**反向优化密度与几何**；基线 4D-GS / STGS / PICT / LagrangianSplats，含阴影多视图图**无额外无阴影监督**；合成密集视图画质优于全部基线 + 实时，稀疏真实采集有竞争力；⭐ **已落地 UE 5.8 + Lumen GI**（换方向光颜色**不重拟合**），支持**向环境投影 / 接收几何阴影**

- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]] — ⭐⭐⭐⭐⭐ **SIG 2026 Article 51**：Beer–Lambert 体积密度场 + Eulerian 无散速度场驱动 Lagrangian 图元；稀疏视角联合重建速度+密度；**PSNR 34.83 / 0.80 h / 114 FPS**（比 NeuSmoke 快 2×、PSNR 高 12 dB）；南开 + 南大 Bo Ren 组
- [[2026-11-05-Tao-Chen-Chu-LagrangianSplats-Divergence-Free-Transport]] — ⭐⭐⭐⭐⭐ **SIG 2026 Article 52**：**Divergence-Free Kernel 构造性保证不可压缩性**（告别软惩罚）+ Sliding Window 长时程梯度；**代码 + 数据集 + 补充材料全开源**；北大 Tao/Chen/Chu
- [[2026-11-05-Schneider-Schuh-Kaddar-Artificial-Flame-Thickening-Hydrogen-Turbulence]] — 人工加厚火焰**双通道标定**：$Ka_f^F=Ka_f\sqrt F$、$Da_f^F=Da_f/F$，方向相反 → 匹配这两个数则不同 $F$ **结果塌缩**；含隐式效率修正因子
- [[2026-10-21-FluidGen-Physics-Aware-Fluid-Video]] — 速度场监督 + 物理奖励 DPO（2026-10-19）
- [[2026-10-21-WildFireGS-3DGS-Forest-Wildfire-Simulation]] — 3DGS 原生粒子燃烧（2026-08-11）
- [[2026-10-21-FieryGS-In-the-Wild-Fire-Synthesis]] — MLLM 材质推理 + 体积燃烧（2026-04-30）
- [[2026-12-17-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]] — ⭐⭐⭐⭐⭐ **12-05 期最贴近烟火渲染**：**"精确渲染在光栅化器里也负担得起——只要限制在真正重要的地方"**；**4D 椭球**（时间切片=3D 椭球，可闭式体积积分）+ **Epanechnikov 软边剖面**（单图元闭式、重叠区二阶精确，**正对 EVER 硬边图元"表现火焰烟雾差"**）；光栅化器内**混合透明度**：core（每像素 KK 最近图元，**精确积分含图元重叠**）+ tail（**有序** per-tile 深度序混合，优于 HT 的顺序无关平均）+ 训练正则把不透明度**集中到 core**；**每图元独立 Adam 观测时钟** → 短寿命图元不被抹掉（快速运动保真）；抗锯齿**内化进表示**（按像素足迹 + 帧率自适应）→ 消除 4DGS 的 popping/aliasing/flickering；**252 FPS（RTX 4090）**、训练 30min–1h15m、**MSE 相对基线平均 >10% 降幅**、含 WebGL 移动端查看器
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]] — ⭐⭐⭐⭐ **12-05 期新增，泡沫/散射介质最系统化处理**：**"半透明必须建模光在物体内部怎么走"**；整块物体 = 一块 **Radiant Foam**（Voronoi），**同一套表示同时承担表面反射与内部体积散射**（FoamSurf 是两套基元，JADE 更统一）；**SDF 分面**：内/外 cell 之间的面=反射表面，内 cell=散射介质；三条光路全在 cell 上求解——**表面反射 / 单次散射 / 多次散射（泡沫上的扩散，每光源一个稀疏线性系统 `Kφ = q`，解服务所有视角）**；⭐ 恢复出**独立于光照/视角的光学常数**（消光 σ、散射 σ_s）→ **透光性可直接编辑而无需重训练**（改消光系数后渲染亮度跟随 Blender 参考渲染的空间模式；SSD-GS 缩放散射参数**不跟随**）；真实采集 10 件重光照均值 **PSNR 35.68**（vs SSD-GS 33.79 / SSS-GS 33.95）、7/10 最佳；物理冻结后再学 **MLP 残差**（权重少于 SSD-GS，关闭残差不改变介质）
- [[2026-10-25-Flamescapes-Wildlandfire-Urban-Interface]] — SA2026 语义化燃料图 + 化学燃烧 + 体积渲染（**几何-视觉解耦**）
- [[2026-10-30-Flamelet-Closure-2D-Combustion]] — Vervisch/Hasse：flamelet **仅用应变率即可闭合，但至少需 3 个参数** → 火焰燃烧代理模型的输入特征数下限
- [[NVIDIA-GPUGems3-Fluids]] — 经典实现参考

### 🌊 表面流体 / 涡方法

- [[2026-12-20-Khojasteh-Overmars-Rockstroh-Nila-van-de-Water-Westerweel-Start-up-Vortex-Accelerating-Disc]] — ⭐⭐⭐ **12-20 期新增，启动涡环的两阶段环量获取（TU Delft 实验流体力学）**：**恒定 jerk 起动**（非冲击式）⇒ **jerk 标度后运动路径完全一致**（清晰标度律）；⭐⭐ **核心发现「两阶段」**：① 涡核**平均涡量上升而涡核保持细** → ② 平均涡量**近恒定**而涡核**快速增厚**（**远快于粘性扩散**）；**两阶段均在 pinch-off 之前**；⭐ **动量通量分解**：平流 vs 扩散各有 LCS 屏障 —— **扩散屏障包裹涡核**、**平流屏障把盘与环统一为单一结构**；🎯 **渲染含义**：程序化湍流噪声若缺「细亮涡丝 → 弥散卷起」的两阶段结构，观感会明显不对
- [[2026-11-05-Zhang-Rautek-Hadwiger-Generic-Variational-Vortex-Core-Manifolds]] — ⭐ **SIG 2026 Article 53**：3D 非定常流涡核的**通用变分框架**（时空双流形）；拉格朗日量按流 pushforward **预积分** → 单时间步单空间变量求解；**任意涡旋准则可插拔**；KAUST
- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — ⭐⭐⭐⭐⭐ **🏆 SIGGRAPH Asia 2026 Best Paper**（12-08 公布，12-14 补记）：SA2026 共享欧拉网格 + 拉格朗日相分数，**分层↔弥散统一闭合模型** + 体积耦合力联合压力投影（强耦合）；单模拟覆盖瀑布/水轰炸机/水下气泡/间歇泉/拍岸海浪；ACM DOI 10.1145/3842566
- [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] — ⭐⭐⭐⭐ **🏆 SIGGRAPH Asia 2026 Best Paper**（12-14 期收录）：**有限体积内域 + 边界要素外域**分区耦合，在**有限域上精确满足无穷远渐近条件**（Johnson–Nédélec 耦合 + 界面松弛 + 阻尼不动点迭代）；替代 FLIP/PIC 压力投影的简单 Dirichlet 边界 → 开放域流体（瀑布/烟羽/河道）物理正确性提升；代码 GitLab geomerix/OpenPoisson
- [[2026-12-17-Nam-Lee-Lee-Surfing-Balance-Without-Water-Simulation]] — ⭐⭐⭐ **12-17 期新增，「控制与流体解耦」代表作（SIG 2026 Poster）**：**不需要水模拟也能学会在移动支撑面上保持平衡**；冲浪难点被重新定义为「控制问题」而非「流体耦合问题」——**分层控制**（高层按环境状态调关节目标 / 低层出全身动作）+ **stage-based 课程**逐步引入动态板行为；⭐ **训练全程无流体模拟**，运行时在波浪条件下稳定；⭐⭐ **成本结构启示**：角色站在/骑在水面物体上（冲浪/划船/浮筏/浮冰）的场景可**完全解耦水面模拟与角色平衡控制**，复杂度从 O(模拟分辨率×角色) 降到 O(角色)
- [[2026-10-25-Divisor-Dynamics-Surface-Fluid]] — SA2026 任意拓扑曲面点涡 + 因子类不变量（拓扑正确性）
- [[2026-10-30-DAVOF-Interface-Normal-Position-VOF]] — ⭐ **10-30 期最贴近渲染**：几何 VOF **单元内闭式**恢复界面法向与位置（额外面分数输运，**无需邻居/无需迭代**）；非结构网格渲染的界面输入契约；**寄生电流消除 = 液面着色稳定性**；已进 OpenFOAM 分支

### 💧 水 / 液体

- [[2026-12-19-Odendaal-Drakoulas-Transfer-Learning-Neural-Ship-Hydrodynamics-Surrogate-Vessel-Families]] — ⭐⭐⭐ **12-19 期水面渲染的「换船」痛点**：**壳体压力用 LoRA，自由面波场用 head adaptation —— 两者可迁移性完全不同**；扩展 **ShipNet**，从**干船体几何 + 傅汝叶数 + 吃水**预测浸湿区域 / 壳体压力系数 / **波高**；**840 次非线性势流仿真**、**280 个船体**、游艇 ↔ 疏浚船**双向迁移**、数据比例 5%–100%、3 随机种子；⭐ **压力**：**LoRA 在 8/10 组合中最低误差**，仅 5% 疏浚船数据即达到「全部目标船体从零训练」水平（游艇需 50%）；⭐⭐ **波场**（**渲染最关心的量**）：**head adaptation 在 8/10 组合中最高 R²**，5% 游艇数据 → **波场 R² = 0.93**（从零训练仅 **0.44**，提升 **2.1×**）；⚠️ **LoRA 在疏浚船波场上失效**（泛化失败）；⭐ **适配器位置**：每个 decoder stage 都加适配器可弥合 **48%–78%** 差距，**更高秩收益甚微**（生产可从低秩起步省显存）；⚠️ **势流**（无黏性/破碎波/飞溅/涡脱落）⇒ 对渲染保真度增益需大幅打折；⚠️ 仅排水型船体，未涉浮体；⚠️ 吃水为输入 ⇒ **无法覆盖自由升沉/纵摇/横摇**

- [[2026-12-17-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines-Time-Varying-Refractive-Media]] — ⭐⭐⭐⭐⭐ **12-08 期收录，12-09 期复核**：**"网络只生成系数、光线只查解析场"** —— 六张特征平面 + MLP 在时空格节点上求值一次输出**三次 B 样条控制系数**，光线沿 **Eikonal 方程**（Hamilton 规范 + 辛欧拉积分）弯曲前进；**离散伴随**回传梯度（内存与光线步数无关）；真实硬件原型：**受热空气羽流**（6 相机 160° 弧）+ **热水注入静水的混合体积** + **运动水面下形状与辐射度联合重建**；火焰重建 **15 min**（基线 39–144 min）、PSNR **42.0 dB**（基线 40.0）；格点生成前反向 664 ms → **70 ms**；⭐ **12-09 期复核到的关键边界**：前向模型**纯折射、忽略吸收散射发射** → **火焰/烟雾/浑浊水不在适用范围**，与 JADE（吸收散射可编辑）、VFOM-GS（光侧衰减显式）构成**互补三件套而非竞品**（详见 🔥 烟雾区）

- [[2026-11-11-Mishra-Pal-Singular-Jet-Drop-Impact-Crater-Collapse]] — ⭐⭐ **11-11 期最贴近特效**：撞击凹坑塌陷**绕过夹断奇点** → **奇异射流**；AMR 轴对称 DNS（Basilisk）：**夹带气泡 ~210 μm**、**射流 61.7 m/s**、**侧壁-底部临界夹角 109.2°**（射流区判据）；**相图 We=45.5·Fr^0.237 / 53.5·Fr^0.251**（卷吸区上下界）；**射流速度量级可作飞溅特效物理锚点**
- [[2026-11-11-Lewin-Jones-Harris-Cimpeanu-Bouncing-Merging-Drop-Bath-Impacts]] — ⭐⭐ **11-11 期特效判据**：液滴撞液池**弹开 vs 合并**由被困气膜是否破裂决定；**带显著曲率的薄膜润滑 + 有限元 + 范德华分离压 + 气体动理学(平均自由程)** → **仅用独立测量的材料参数**首次与实验**定量吻合临界撞击速度**；浅池/薄膜出现 **bounce-merge-bounce-merge 转变**
- [[2026-11-11-Qin-Sun-Tian-HaiRuo-Ocean-Eddy-Forecasting]] — ⭐⭐ **11-11 期海洋方向**：**HaiRuo-1B (10.5亿参数开放权重, 24年卫星测高无标签预训练) + XuanJi 拉格朗日物体解码器**（随动极坐标系 + 3轮前瞻）；**15天涡心误差 25.2 vs 30.6 km (−18%)**，预注册全球评估**全端点优于 14 方法**，穿越 ENSO 两阶段保持；固定 tracker 下**物体轨迹使管线误差 −77~78%**；**代码开源**
- [[2026-11-11-Modesti-Ceci-Variable-Property-Water-Turbulent-Heat-Transfer]] — 液态水**导热率不与粘性成正比** → Pr 沿程变化；把空气的"变物性→常物性"积分变换**推广到液体**（涡粘性/涡扩散率修正在 DNS 上标定）→ **摩擦与换热预测误差 <2%**，**Spalart–Allmaras 摩擦误差减半**；常物性假设下摩擦偏差 **−39%~+32%**、换热最高 **2.3×**
- [[2026-11-11-Bonart-Amortized-Transport-Map-Wetting-Inverse-Problem]] — ⭐ **11-11 期方法论**：**三角传输映射似然**一次训练、全 cell 复用 → 分层贝叶斯的后验评估**省几百倍**前向求解（200 后验标定**省 ~5 数量级**）；应用于**润湿反演**（薄液膜稳定孔洞 → 接触角 + 毛细长度，Young–Laplace）；**原位测量润湿性质不扰动液体** → 直接服务**液体着色器材质参数标定**
- [[2026-11-05-Nayak-Mohammed-Aidun-Monocular-3D-Bubble-Reconstruction]] — 单张阴影图 → 3D 气泡位置 + 物理等效直径：**DNS + 校验过的 MC 光追（~30× CPU 速度，强度误差<3%）+ 焦点条件化多任务学习**，~97.6% 归一化深度精度；**多相流渲染前向模型**可复用
- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]] — 烟雾体积密度场（见 🔥 烟雾区）
- [[2026-10-31-Masuda-Drop-Decomposition-Cylindrical-Curvature]] — ⭐ **10-31 期最贴近渲染**：几何曲率 κ_F=d/R_i **改写液滴破碎路径**（平面近对称二分断裂 → 强曲率丝状介导碎裂+多卫星滴）；**曲面容器内液体不可套用平面参数**；plicRDF+isoAdvector+AMR；网格精度下限（直径 ≥8 单元）
- [[2026-10-31-Du-Zou-Capillary-Gravity-Vorticity-I-Local-Constructions]] — 点涡→**紧支撑涡核守恒正则化**（消除 1/r 着色奇异性）；液面四阶展开含首个毛细修正；Kirchhoff–Routh 平衡存在性；**周期波涡深 ∝ log(1/W)** vs 孤立波 ∝ 1/W
- [[2026-10-31-Du-Zou-Capillary-Gravity-Vorticity-II-Continuation-Folds]] — **全局解曲线** + 集中紧性备择（无单调性假设的有限剖面分解 → 人工远场边界条件）；**简单速度折叠点** Hessian 负指数差恰为 1 → 水面形态转场触发点
- [[2026-10-31-Yao-Zhou-Taylor-Bubble-Drop-Assembly-Riser]] — **反直觉速度继承**：气泡携带液滴时液滴取气泡速度（非减速）；Taylor 长椭球形保持；管内流动**解析速度剖面**可作着色器解析场；OpenFOAM multiphaseInterFoam
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] — ⭐⭐⭐⭐ **11-29 期最贴近渲染**：**表面用平面高斯 surfel + 介质用空间填充 Voronoi 单元**，单一可微分 ray tracer 沿**任意光线**（含反射/折射）合成 → 介质首次真正参与全局光照传输，而非只做相机光线滤镜；**训练先验解耦表面/介质，无需分割掩码**；真实水下/合成/浓雾三组评测：图像质量与 SOTA 持平、**表面-介质分离精度领先**；组件可独立移除/编辑/风格化，支持插入网格物体并正确施加衰减与散射
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]] — ⚠️ **已被作者撤回**（数据来源与授权问题，第 4–5 节数值不可引用），但**方法学仍有效**：**TRIVENI 三路径成像模型**加入**范围饱和的前向散射项** → **证明反演增益在任意距离有界**（多数 GS 水下方法除以指数衰减透射率 → 增益无界增长）；**PRATIBIMBA 可逆物理锚定**（神经水体 ↔ 十参数物理模型双向绑定 → 场景内容无法藏进水里）；**SAJALA** 30 场景 Blender Cycles 路径追踪"有水/无水"配对 + 深度 + 法线（真值评测范式，可移植到雾/烟）
- [[2026-11-29-KAUSTics-Net-Through-Water-UAV-Restoration]] — ⚠️ **边缘相关**：浅水 UAV 三重退化（**折射 + 焦散 + 波长相关衰减**）复原；半合成管线（**Blender 物理水面渲染 + 经验增强扩样**）1,280 参考块 → **12,800 退化观测**；条件扩散（多尺度条件编码器 + FiLM + Cross-Attention + 复合重建目标）；数据集内 **PSNR 31.715±0.439 dB / SSIM 0.849 / LPIPS 0.145**，跨集 Sea-Undistort 降至 **19.469 dB / SSIM 0.554** → ⚠️ **泛化断崖警示：物理合成 ≠ 真实成像**
- [[2026-10-16-Tessellation-Free-Displaced-Surfaces-Water-Caustics]] — 无细分位移面焦散
- [[2026-10-19-Make-It-Flow-Water-Animation-3DGS]] — 光流 → 3D Eulerian 运动场（静态 3DGS 水体动画，**免物理模拟**）
- [[2026-10-19-SplashSplat-Multi-View-Liquid-Reconstruction]] — 飞溅液体多视图重建
- [[2026-10-30-Broadband-Water-Wave-NLS]] — 宽频带实验验证 **NLS 推广形式**（打破窄带假设）→ 海洋"长波层"求解器的模型选择
- [[2026-10-30-Capillary-Wave-Turbulence-Finite-Systems]] — 毛细波级联动态范围 ∝ **μ^{8/3}** → 校核法线贴图频谱斜率
- [[2026-10-30-Capillary-Turbulence-Anisotropic-Kinetic]] — 各向异性终态 **因子化谱** n(k,φ) ~ k^-17/4·F(φ) → 定向海洋 FFT 谱构造（成本几乎不变）
- `2603.21695` RefracGS — 折射水面 + 3DGS 光线追踪（待收录）

### 🌬️ 大气 / 分层流 / 逆问题

- [[2026-11-08-EnKF-Rayleigh-Benard-Temperature-Only-Reconstruction]] — ⭐⭐⭐ **11-08 期新增，方法论价值最高**：仅凭**温度场**稀疏噪声观测用**正确标定 EnKF + inflation** 重建完整速度/涡量（数值验证 Charney 猜想）；关键：温度与涡量**不同属一个决定模态集** → nudging/直接替换必失效，靠**流依赖的温度-涡量交叉协方差**绕开；**逐尺度谱分析**（非整体 RMSE）；**观测密度阈值**（低于此仅大尺度同步）；⚠️ 仅 2D、inflation 需重标定、属纯数据同化
- [[2026-10-31-Nualart-Park-Penafiel-Boussinesq-Stationary-Structures]] — **层结刚性定理**：稳定层结+层流 ⟹ 必为分层剪切流；**Ri≈1 = 混合活跃带**（垂直输运强）→ 烟柱/云层混合强度的零成本分层调制器；停滞点附近"岛"结构 → 等密度面断裂提示
- [[2026-10-31-Aigner-SFNS-Airflow-Sparse-Sensing-Physics-Prior]] — ⭐ **强形式 NS 残差最小化比弱形式更准且快 3×**；**稀疏控制点 → 物理一致流场**范式（毫秒级驱动体积平流）；$E_s=\int\|\nabla u\|^2$ 作烟流细节锐度旋钮；物理先验收益在稀疏区间最大

### ⚛️ 粒子系统 / 降维

- [[2026-12-07-Zhang-Page-Rigas-PLatent-Sparse-Sensing-Flow-Control]] — ⭐⭐⭐⭐ **12-07 期新增，"低维潜空间作流场接口"**：训练期用**特权学习**（全状态 + 稀疏测量联合嵌入），部署期**仅 4–16 个表面传感器**即恢复全测量（200–2,416 传感器）控制器 **98.1%** 的减阻；⭐ 对渲染的启示：**"训练期特权、运行期稀疏"是交互式流体渲染的天然范式**，低维潜空间可作实时渲染的驱动表示（对照 06-16 WorldParticle、10-29 FlowMesh）
- [[2026-12-07-Kay-Kalliadasis-Stochastic-Stuart-Landau-Thin-Film-Rupture]] — ⭐⭐⭐ **解析代理模型回归（自由表面）**：多重尺度弱非线性把随机薄膜方程约化为**随机 Stuart-Landau 方程**，首次通过时间理论给出**平均破裂时间闭式解**，全非线性模拟跨临界区吻合；⭐ 为**表面张力主导**的液体细节（液膜破裂/缩珠/涂布）提供**闭式时间标度**，可作动画时间轴的**解析控制律**（比数值模拟轻量）；"临界区破裂时间发散"是泡沫/薄膜破碎视觉节奏的物理依据

- [[2026-11-11-Shramko-Govindarajan-Spaghetti-Splatting]] — ⭐⭐⭐⭐ **11-11 期最贴近粒子渲染**：把"**低频核卷积 Dirac 质点**"配方从点/三角形推广到**曲线基元**——折线近似 + **逐段体积渲染**（接头**不重复计数**）+ **逐段线性化相机投影**（顺带支持 **Beta 核**）；**3DGS 的严格超集**（点=零长曲线），**原生抗锯齿**，优于线状几何专用方法；**产出长连通细丝可直接接入物理模拟**
- [[2026-11-11-Platenburg-Koupai-Cinnella-TurtLES-Turbulent-Neural-PDE-Surrogate-Benchmark]] — ⭐⭐⭐ **11-11 期基准必读**：**14 TB** 三维湍流圆柱尾迹基准（隐式 LES，剪切层转捩区，**400 轨迹 × 400 步**，每帧 **3–11 M 点**，稠密不规则网格，变化几何/Re/攻角）；**暴露神经算子自回归 rollout 三大失效模式：时间不稳定 / 小尺度能量丢失 / 大不规则域学习困难** → 直接对应渲染中"烟流逐渐糊掉/闪烁"的症状
- [[2026-11-11-Barman-Ray-Hankel-Neural-Operator]] — ⭐⭐⭐ **11-11 期理论突破**：证明区间上线性常系数边值问题的解算子 = **Toeplitz(有理核) + 有限秩 Hankel(携带边界信息)**（Kronecker–Nehari–A–A–K）；**FNO 是 HNO 的特例**；**Darcy 误差从 85² 到 421² 网格几乎不变，FNO 增长 8×**；ODE 上把更优基线误差降 **2.1–5.2×**
- [[2026-11-11-Sakib-Mychkovsky-Babaee-Low-Rank-Tensor-Manifolds-Turbulence]] — ⭐⭐ **11-11 期重建路线**：**MANTRA** = 连续张量积基 × **低秩 Tucker 流形** + 黎曼优化 + 自适应选秩；**不需网格化观测、不需控制方程**；采样密度可**低于底层网格数个量级**，抗 **20% 峰值速度高斯噪声**；实验 PIV 上**揭示散乱测量本身看不见的时变结构**
- [[2026-11-11-Rezaei-Bastanfard-3D-Cellular-Automata-XR]] — **3D 元胞自动机进 XR** 的**五层架构**（体素与规则管理 / 并行计算 / 互操作中间件 / 可视化 / XR 交互）+ 硬件感知执行 + **异步模拟-渲染** + 自适应保真度
- [[2026-11-11-Sun-Radovanovic-CrowdDirector-Natural-Language-Crowd-Control]] — **LLM 只在指令变化时调用**（非逐帧）→ 结构化指令 + **场景验证器**（比 LLM 自身判断更贴近人类）+ **GNN 每 tick 选动作/目标**；Unity 负责移动/动画；**避免重复 LLM 调用**的实用中间路线
- [[2026-11-05-Zhang-Cen-Zhu-Chen-Ren-DIQ-MPM-Fluid-Solid-Coupling]] — **DIQ 双界面求积**：免重叠网格的强流固耦合，Schur 补统一稀疏纯压力 SPD 系统，**消除数值断裂**（TVCG 2026，南开）
- [[2026-12-05-FSI-WM-Control-Oriented-World-Models-Fluid-Solid]] — ⭐⭐ **12-05 期新增，流固耦合控制方向**：**"流固耦合的控制策略学习太贵了"**——无模型 RL 需巨量交互，可微模拟需**求解器专属导数**；FSI-WM 从**黑盒模拟器交互中在线学"面向控制"的紧凑世界模型**，用**短程想象 rollout 反传回报**优化策略，**完全不需要可微求解器**；⭐ 关键取舍：**不学详细流固动力学、不预测流场**，只预测**物体与执行器**（"控制导向"取代"物理完整"）；可微 rollout = **闭式任务奖励 + 离散事件光滑 surrogate（摔倒/超时）+ 学得 critic**；覆盖 **MPM 与格子玻尔兹曼**、2D/3D；四任务（喷流平衡/搬运/轨道 + 12 连杆鳗鱼路径跟随，涡量着色）**全部胜过 SOTA 基线**；⭐ **交互量少 7–10×** 达基线最终回报；鳗鱼 2.4M transitions **25/25 路径全成功**（基线至多约一半）→ 定位为"**渲染前的流体行为导演**"
- [[2026-10-27-Boettcher-Ridder-Bender-Total-Deformation-MPM-Perfectly-Elastic-Solids]] — 从粒子位置+固定参考网格**直接算形变**（不用速度梯度累积）+ **当前网格算弹性力** → **无数值断裂 + 兼容标准网格碰撞** + 零能量模式抑制
- [[2026-10-29-Feng-Luan-Mastering-Multi-State-Dynamics-Continuum-Damage-Viscoplastic-MPM]] — 工具中心化**局部化相场损伤求解**（隐式 Ginzburg-Landau + 几何多重网格 V-cycle 预条件）；**双向工具耦合把材料抗力直接暴露给 PPO**；统一逐粒子本构层覆盖软固体/脆性/颗粒/黏塑性
- [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]] — ⭐⭐⭐⭐⭐ **12-19 期最贴近粒子渲染**："**体积滤波丢失的粒子间受力差异，其实大部分能找回来**"；**等变 NN 力闭合**（马格德堡大学 + 蒙特利尔理工 CHAOS lab）：物理启发的标量力缩放 `F_s`（孤立粒子极限**严格回归**阻力公式）+ **等变神经网络**（构造上保持 O(3) 旋转/反射对称）+ 滤波速度场与体积分数场的**空间导数**特征；⭐⭐ **输入维度与邻居粒子数解耦** ⇒ 邻域搜索复杂度 O(N·k) 被彻底避开，且不做成对相互作用假设；**误差度量三件套**：`R_∥²`（顺流阻力）、`R_⊥²`（横流**完整二维矢量**，绕 e_∥ 旋转不变 ⇒ 坐标无关）、平均余弦相似度 `S_c`（升力方向，0 = 正交）；**数据**：PR-DNS 单分散球组装，**Re 0.1–300**、固体体积分数 **0.01–0.6**、滤波宽度 **0.5–5 倍粒径**，5-fold；**结果**：归一化**阻力方差捕获 ≈ 86%**、**升力 ≈ 68%**，大滤波宽度下仍保持能力；⭐ **反直觉核心结论**：仅靠「局部相对速度 + 体积分数」**不足以**描述流体-单粒子相互作用（绝大多数现有力模型的基础）——体积滤波常被认为丢失的个体差异，**通过滤波场的额外物理信息大部分可找回**；⚠️ 升力精度明显弱于阻力（68% vs 86%）⇒ 视觉上易**侧向漂移**；⚠️ **仅 a priori 评估，未做闭环 a posteriori 验证**；⚠️ 单调分散球数据，推广到非球形/破碎粒子未验证；Re ≤ 300；未公开代码

- [[2026-12-19-Lamouche-Barbeau-Blais-Acoustic-Focusing-Millimetre-Scale-Particles]] — ⭐⭐ **12-19 期「惯性主导区非线性」代表作**：声聚焦微塑料（**100 μm – 5 mm**，Re 达 **2×10⁴**）中**惯性/虚拟质量/历史力**全部起作用，阻力**超出 Stokes 区间**；**三描述**：PR-DNS（基准）/ 点粒子模型 / **质量-弹簧-阻尼类比**（解析）；⭐ **两个聚焦区间**（以临界阻尼 = 颗粒越过压力节点所需最低声能密度为界）：低于 ⇒ **单调迁移**；高于 ⇒ 聚焦时间由**振荡衰减**决定；⭐⭐ **阻力超线性 ⇒ 振荡越快阻尼越强、聚焦时间越短** ⇒ **声能密度翻倍：迁移区间缩短 50%，但振荡区间只缩短 23%–28%** —— **「加大驱动能量加速响应」的边际收益在惯性主导区急剧下降**；**点粒子模型精度**：2.5 mm 下跨 **4 个数量级**声能密度跟随仿真；近临界阻尼时 1 mm 以内阻尼误差 **< 5%**、5 mm 处**低 46%**；⭐ **类比给出临界阻尼闭式解 + 无标定参数的聚焦时间估计**（可嵌入实时管线）；⚠️ 二维/轴对称驻波声场、仅单颗粒、刚性球、无渲染验证

- [[2026-12-19-Joshi-Koch-Inertial-Slender-Body-Particle-Translation-Rotation-Linear-Velocity-Field]] — ⭐⭐ **12-19 期细长体惯性理论**（JFM 在审）：**有限惯性细长体理论** —— 纤维长度尺度上扰动流满足**瞬态线性化 Navier–Stokes**（含线性流场对流 + 纤维-流体相对运动），外解在 **Fourier 空间**求解并与纤维直径尺度的**准二维 NS 内解**匹配；⭐ **自由沉降纤维**：**Stokes 转动阻力在沉降 Re 达 O(1) 后失效**，加 **Oseen 流转动阻力**后与完整瞬态计算及实验**吻合更好**；⭐ **平面拉伸流中性浮力纤维**：流体惯性**改变纤维朝拉伸轴转动速率的角度依赖**（相对 Stokes 流 Jeffery 转动），引入**更高阶谐波**、主效应在 `O(Re_E)` 出现在**二次谐波** ⇒ **Jeffrey 轨道不再是标准椭圆**；**对渲染**：流场中飘动的细长物（头发/毛絮/藻类/玻璃纤维）常用 Stokes 近似，本文指出 **Re ~ 1 时需加 Oseen 修正**；⚠️ **线性流场假设**、仅单根纤维无群体效应、Fourier 内外解匹配实现成本高

- [[2026-12-19-Lahiri-Mininni-Ravichandran-Particle-Collision-Multiplicity-Size-Inertia]] — ⭐⭐⭐ **12-19 期补上了「被动流体」缺失的碰撞侧物理**：传统碰撞效率计算**在首次接触时终止轨迹**，但会反弹的粒子（冰晶-graupel、非完全黏附）**每次后续接触都是新的黏附/质量交换/电荷转移机会**；**二维 DNS**（圆柱收集器绕流 + 单向耦合惯性粒子 + 线性 Stokes 阻力 + 子网格追踪 + **弹性反弹**）；⭐ **首次碰撞效率**随惯性 St 与尺寸比同时增大（与惯性碰撞/拦截一致）；⭐⭐ **多次碰撞**：St=0.2 + 有限尺寸 ⇒ 已碰撞粒子可能再发生 **47% 额外碰撞**；Re=100 脱落尾迹中**反向碰撞**从首次 ~4% 升至**第四次 ~70%**；🔑 **核心论断**：粒子惯性控制「能否接触收集器」；惯性与有限尺寸共同决定「首次撞击是否终结相互作用」；⭐ **对渲染**：多数粒子系统假设碰撞后停止或完全非弹性 ⇒ 缺失 47% 的碰撞序列会改变**沙堆/粉末堆积/泡沫聚并**形态；反向碰撞在简单「粒子只被流场推着走」的模型中完全缺失；⚠️ 二维 DNS / 单向耦合 / 线性 Stokes 阻力（不处理粒子间作用/旋转/非球形）/ 收集器固定

- [[2026-10-31-Fang-Qi-Wen-Small-Deborah-Fluid-Particle-Limit]] — **两级粒子渲染架构**：小 Deborah 数极限（逐点收敛率）→ 宏观解 NS-KS、微观采样 $n_0$，六维 $f(t,x,v)$ 降到 $(x,t)$；KS 方程 = 带漂移 Fokker–Planck → **直接写为渲染端粒子更新规则**；$g_1$ 项编码流体对粒子分布的一阶反作用

### ⚙️ 求解器 / 数值格式（渲染上游）

- [[2026-12-19-Teaca-Geometry-of-Turbulence-Clifford-Algebra-Scale-Explicit]] — ⭐⭐⭐⭐ **12-19 期最贴近渲染的「亚格子闭合」新思路**：**把「尺度」提升为第 5 个坐标**，在实 Clifford 代数 **Cl(3,2)(R)**（签名 +++--）中把流体状态限制在 **5D 光锥** `x²+y²+z²−(ct)²−s²=0`；尺度膨胀 / 扫掠 boost / 三元组相位旋转 / 涡量曲率 → 全部化为线性 **Spin(3,2) 转子**，受**单一二次 Casimir 不变量**支配；⭐⭐ **可插入式 3D SGS 闭合（drop-in）**：只需闭合**单个 Grade-1 涡力矢量**而非 9 分量 Reynolds 应力 —— `F_SGS = α_fwd·s·|Ω_s|·(∂_s u_s) − α_back·sin(Δφ_s)·(u_s·Ω_s)`（正向级联耗散 − 相位锁定回散）；高斯热核恒等式 `∂_s u_s = s∇²u_s` ⇒ **有效涡黏度 ν_eddy(s) = α_fwd·s²·|Ω_s|**，在 Kolmogorov 交叉地平线 `s* = √3 η_K` 处匹配 `ν_eddy = ν` **直接定出 α_fwd = 3^(−2/3) ≈ 0.481，无需经验调参**；⭐ 无参数新结果：**空间耗散地平线 s\* = 3^(1/2)η_K**、**时间耗散地平线 τ\* = 3^(1/3)τ_η**、**单位圆间歇性律 h² + β² = 1**、矩不变时间截断 ≈ 1.445 τ_η；⚠️ **单作者纯理论论文**，无实验/无 DNS 数据/无基准；⚠️ **α_fwd = 0.481 与文献标准值 0.16–0.18 不一致**（作者称计入二向量范数因子 |Ω|=|ω|/√2，但该转换未在标准 SGS 框架下独立验证）——**直接替换生产代码的 0.16 会严重偏粘，须自行校准**；与 [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] **方法论互补**（前者单相尺度耦合 / 后者多相界面）

- [[2026-12-19-Hickling-Sirignano-MacArt-Data-Free-SGS-Models-Online-Germano-Learning]] — ⭐⭐⭐⭐ **12-19 期「零数据训练」代表作**：**oGL（online Germano learning）** —— 模拟推进过程中对**瞬时** Germano 恒等式误差做**廉价 SGD 步**，**仅用当前已解析速度场**（无外部训练数据）⇒ 参数收敛到 Germano 误差**时间平均的极小点**；⭐ **隐式平均机制自带稳定化** ⇒ 无需既有动态模型必需的 *ad hoc* 裁剪/平均；适用**任何对参数非线性依赖**的闭合模型（含 NN-based ML-SGS）；⭐ **解决了 ML-SGS 的根本死结**（既有 (A) a priori / (B) 混合 都要高 Re 训练数据，(C) 迁移辅助**从未在学术流动或工业场景被稳健证明**）；**FHIT**（Re_λ=200，32³ LES vs 512³ DNS）：张量级 GIE 目标 oGL-μ 降 **≈10%** / oGL-Stress 降 **≈60%**，梯度 L2 范数降 **3–4 个数量级**；**wall-resolved 槽流**：MKM395（Re_τ=395, N_y=64, Δy_w⁺=0.40）/ LM544（Re_τ=544, N_y=128, Δy_w⁺=0.27）；⭐⭐ **对实时渲染的天然契合** —— 可把求解器本身当训练场，在玩家交互中持续适应场景；⚠️ **在线训练 ⇒ 前若干秒质量退化**（论文用 100 时间单位衰减），**不适合短时长实时场景**；⚠️ 主实验用的是经典模型形式，**真正的 NN-SGS 未展示**；⚠️ 最高只到 Re_τ=544，**高 Re 可扩展性仍是未来方向**；⚠️ 训练与模拟耦合 ⇒ 不可复现、难回溯

- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] — ⭐⭐⭐⭐⭐ **12-12 期最贴近渲染（唯一 TOG 正刊）**：**"把高阶矩编码 LBM 改造成单卡可跑的真实时流体求解器"**；**几何解耦**（⭐ 经典 streaming→collision 顺序下**边界处理与流式数学纠缠、无法分离** → 改序为 **collision→streaming** 后固壁效应成为**可加性矩增量**，可拆成独立稀疏修正阶段 → 主流体 kernel 内**不再有 link–solid 相交测试**）+ 三阶段 GPU 管线（Fluid Update 无几何分支 → Moment Buffer Copy **固定只读快照消除 AtomicAdd 竞态** → Solid Correction 仅边界相交格点稀疏执行）；**16-bit 定点量化**（⭐ **首次**对矩编码格式做 von Neumann 分析：放大矩阵 `G` → `Im(ω_j)=ln|λ_j|` 在波数空间可视化 → 保守速度区间 `u∈[−0.4,0.4]`（实证 `0.4` 稳定/`0.45` 发散）+ 经验密度 `ρ∈[0.8,1.5]` + **二阶矩只存非平衡分量、平衡部分解析重建**）；**加速 4.1×–32.5×**（Hilbert LoD3 最大）、**显存降 50%（纯流体）/ 25%（耦合，一个缓冲保留 FP32）**、**vs Leapfrog Flow Maps 5.2×**、`1024³` 纯流体与百万三角面耦合全单 GPU；⭐⭐⭐ **"复杂度斜率"才是关键**：原版 Hilbert LoD0→3 耗时 **33.8→214.6 ms（恶化 6.3×）**，本篇 **5.5→6.6 ms（恶化仅 1.2×）** —— ⭐⭐ **"重排顺序解耦"是通用手段**（把不可分离的耦合改成可加性分解即获得并行化与稀疏化自由度），可类推 FLIP 粒子-网格耦合；⚠️ VN 分析是**线性的**（不含量化扰动、不给最小位宽）；与 LFM 的 5.2× **非精度对齐**；与 OpenFOAM 对比**仅定性**（可视化方式不同）；未涉及自由表面/两相流

- [[2026-11-11-Shu-Huang-Chen-Same-Physics-Different-Gradients]] — ⭐⭐⭐⭐ **11-11 期方法论必读**（35页/9表）：**"referent × realization" 双轴分类法**（导数指向：有限计算/收敛方程/连续动力学 × 反传组织：自动微分/方程级伴随/自定义伴随）；**证明"精确性↔内存"权衡是实现派生物而非物理约束**；第二条正交轴**接触非光滑**；**4 种"有用梯度被丢失"机制**实测 → **零阶方法在梯度失效区间可优于模拟器梯度**；附**报告清单 + 已发布诊断工具**
- [[2026-11-11-Liu-Hydrograd-Shallow-Water-Differentiable-Model]] — ⭐⭐⭐ **11-11 期可微模拟典范**：**按问题类型定制梯度**——稳态用**牛顿法 + 隐函数定理（图着色精确稀疏 Jacobian）**，梯度成本 = 1 次线性解；非稳态用反向模式+checkpointing（≈2 次前向）；梯度与有限差分一致至 **1e-8**；**稳态闭合学习快 96×** 且损失更低；**可辨识性 SVD 分析**：总阻力敏感度比分布高 **70–160×** → 只有全分区布站才能恢复全部 5 个糙率
- [[2026-11-11-Stewart-Menke-Egya-Conservative-Darcy-Brinkman-Stokes-DBS2]] — **守恒形式 + 中心差分自动保留第二 Brinkman 项 (SBT)**，无需单独离散化 → **DBS2 渗透率误差 1.5–3.8%**（DNS 级），而 **DBS1 系统性高估 14.1–37.9%**，且**保留 DBS1 计算效率**；GeoChemFoam (OpenFOAM) 开源；**教训：把守恒形式做对，很多项会"免费"带上**
- [[2026-11-11-Zhang-Su-Li-Xu-CLUGKS-Hypersonic-Receptivity]] — **复线性化 UGKS**：特征值问题 → **稳态复值椭圆问题**（伪时间推进 + LU-SGS），**无需混合耦合**地内在捕捉壁面滑移/温度跳变/非傅里叶热流；40 km 处 UGKS 与 NS 壁面响应周期相位吻合，**50 km 处出现"动理学温度前驱"** → 渲染价值：**高空稀薄火焰的黑体色空间分布**
- [[2026-11-11-Flachberger-Einkemmer-Variational-Principles-Dissipative-Continua]] — **最小-最大对偶**：耗散变分原理两族（最小：Helmholtz/Kirchhoff/Prigogine；最大：Ziegler/Hackl/Fischer）的区别**由 regime 决定**（闭系统冻结态弛豫 vs 开系统受驱定态），**Rayleighian 泛函在两者下均凸且均最小化**；澄清**惯性争议**（变分须冻结驱动力）；NS 需**变换到物质坐标**（对流项消失）
- [[2026-11-08-HGKS-Compact-ALE-Gas-Kinetic-Unstructured-Mesh]] — ⭐⭐⭐ **11-08 期新增**：三维非结构网格上的**紧凑高阶气体动理学格式（HGKS）**；**降内存重构**——单元及邻居**平均梯度**最小二乘替代矩阵求逆（**3×3 系数矩阵 + 4 次最小二乘**），正对 ALE 移动网格每步重算几何的开销；**GENO + 梯度压缩**抑制强间断振荡；**CUDA + MPI 多 GPU** 全显式（cell-level 并行）→ 离线火/爆炸渲染的扩展范式；算例含**直升机旋翼**；⚠️ 全显式 CFL 严、无渲染实验
- [[2026-11-05-Zhang-Ren-FastVEM-Fluid-Simulation]] — ⭐⭐⭐⭐⭐ **SIG/TOG 2026 Article 65**：**二阶 VEM 压力离散 + 保凸性 BSP cut-cell + Galerkin 几何多重网格**；压力投影 **最高 100× 加速**；128³ 上复杂/超薄边界烟雾模拟 **< 1 min/frame**；稳健处理窄缝/无人机扫描几何/**相对厚度 10⁻⁵ 超薄壳体**；**代码开源**（南开）
- [[2026-10-25-KPM-FR-High-Order-Flux-Reconstruction]] — SIGGRAPH 2026 矩空间 GKS + 通量重构（8G 解点/s，显存降 5×，18 亿解点单机）
- [[2026-10-26-Lanczos-Advection-Near-Orthogonal-SL-Reconstruction]] — SA2026 Lanczos 核近正交半拉格朗日重构（**能量保持 4.3×**，开销仅 1.3×，⭐ 本库工程性价比最高）
- [[2026-10-25-ML-Operator-Lexicon-PDE-Solvers]] — SA2026 ML 算子化 PDE 求解器（**可微管线**、矩阵自由、多重网格）
- [[2026-10-26-DiffPhD-Unified-Differentiable-Solver-Heterogeneous-Elastodynamics]] — SA2026 可微异质投影动力学（**100× 刚度对比仍收敛**、10× 加速、代码开源）
- [[2026-10-24-Fast-Subspace-Fluid-Simulation-DMD]] — 降阶谱方法
- [[2026-10-24-FluidFormer-Transformer-Continuous-Convolution-SPH]] — 局部-全局 Transformer SPH

### 🔧 可微物理 / 实时交互（渲染管线工程）

- [[2026-12-19-Deng-Vondrick-Giryes-Ramakrishnan-Chen-Wetzstein-Krahenbuhl-Koltun-Benchmarking-Embodied-Fluid-Intelligence-Flint]] — ⭐⭐⭐ **12-19 期新增（Apple + Stanford，ICLR 2027 accepted）**：⚠️ **注意：此处 “fluid intelligence” 是认知科学「流体智力」，不是物理流体**，但环境是交互式 3D 物理谜题，与本领域有**间接关联**；**Flint**：283 个程序化生成物理谜题（Three.js + WebGL + **Rapier** 物理引擎），仅第一人称视觉，**无特权信息**；⭐ **能力跃迁 6 个月**：Claude Opus 4.8 **25.6%** → Gemini 4 Neon **98.1%**（人类 92.9%）⇒ **失败率降 39×**；⭐⭐ **但成本效率仍落后人类**：匹配成功 run 上访问状态数仅 0.25×–0.54× 人类，**每状态成本却高 10.2×–24.6×**；⭐⭐ **瓶颈定位**：不是找不到对象，而是不知道怎么用 —— 每模型 **56%–93% 的失败 episode 中已操作过所有 part**；效率相关性 ρ = −0.85（收尾调用数）/ −0.92（每状态调用数）；⭐⭐ **机制说明（mechanism notes）在 $20/环境低预算下最有效**：GPT-5.6 Sol 30%→50%，GPT-6 Astra 86%→93%；⭐ **对本领域的间接价值**：① 程序化 3D 物理谜题生成框架可复用于**交互式流体装置**（阀门/水泵/虹吸/浮力）自动生成与难度分级；② 「具身流体智能」评测范式可用于评测**流体交互渲染的可用性**（用户能否从结果反推正确操作方式 —— 流体渲染交互控制的核心痛点）；③ **成本效率视角**：交互式流体渲染的性能预算设计应「让每一步操作更廉价」而非只优化平均帧率；④ **机制提示比详细操作说明更有效** ⇒ 流体渲染 UI 设计启示；⚠️ 与流体渲染主题关联弱（装置以刚性机械为主，Rapier **不支持真实流体模拟**）；⚠️ 283 题规模偏小；⚠️ 评测由 Apple 主导（**潜在评测偏差**，被测全为商业闭源模型）；⚠️ 成本基于 API 定价，闭源模型单价差异影响排名

- [[2026-12-12-He-Lu-Wang-Li-Chen-Zhu-VIOT-Variational-Optimal-Transport-Incompressible]] — ⭐⭐⭐⭐⭐ **12-12 期方法论最佳（摊销化范式）**：**"把关键帧之间的密度搬运变成可复用的神经算子"** —— 给源/目标密度对，**一次前向**生成**无散度速度场**与整条搬运轨迹，把伴随法/可微模拟的"**每对数据优化一小时**"降到 **2D 0.38–0.46 s / 对（~10⁴× 在线加速）**、3D 128³ 50 步 ~55 s；**理论** Benamou–Brenier 动力学最优传输（最优解 `v=∇Φ` 无旋、**一般不满足不可压** → 须限制在无散度子空间）；**谱无散度构造性参数化**（2D 流函数 `v=∇^⊥ψ=(∂_yψ,−∂_xψ)` / 3D 向量势 `v=∇×Ψ`，**在 FNO 内部做谱 curl**）；**正则化输运目标** = 归一化动能 + **耗散正则 `μ`** + 终端罚（3D 末段关闭动能项）；⭐⭐ **约束对照极硬**：软惩罚散度残差 **0.386** vs Helmholtz 投影 **3.2×10⁻⁶** vs **VIOT hard curl 4.1×10⁻⁶**，且 **curl 终端 L2 0.00373 比投影 0.01019 低 2.7×** —— ⭐⭐⭐ **"构造性约束"既更稳又更准**，应取代软惩罚逼近守恒律；⭐⭐ **耗散 `μ` 决定成败**：`μ=0` → 相对 L2 0.73±0.22、**涡量爆炸到 204**，`μ∈[10⁻³,2×10⁻²]` → L2 稳定 0.12–0.14、涡量 15.0→6.8（⭐ **"涡量爆炸"就是"渲染出噪点锯齿"的物理版本，可直接作平流方案诊断指标**）；**FNO 骨干双优**（终端 L2 **0.0081** vs Transformer 0.0197 / DiT 0.0250，参数量 **6.4 M 最少**，且支持跨分辨率零样本）→ ⭐ **体场代理可优先考虑 FNO**；⭐⭐ **摊销 = 交互式创作刚需**（用户拖动目标形态不能等优化收敛）；⭐ **端点对训练、无需监督轨迹** → 可**程序化生成密度对**自动造训练数据；⚠️ 谱表示周期性 + 只支持零均值速度、**固壁/无滑移未做**、不支持质量源汇、不强制动量方程、段间速度跳变、每数据集单独训练

- [[2026-12-09-Zhang-Li-Chen-Yang-Wang-Zhang-Wei-Yang-VibeShaping-Visual-Physical-Scene-Reconstruction]] — ⭐⭐ **12-09 期新增，流体渲染上游**：单图重建的"**视觉对齐 ↔ 物理合理**"两难（只顾视觉→互穿+不稳；只顾物理→扭曲外观）由**场景内几何整形**化解；四模块：因果场景锚定 → 粗到细形体精修（消碰撞）→ 视觉-物理对齐重生成（补外观）→ **可微网格沉降**（**simulation-ready**）；⭐ **对流体的具体价值**：**可微网格沉降可直接复用为流体容器的密封性预处理**，消除容器-流体间隙 —— 这是体积流体渲染"边界层漏光/泄漏 artifact"的根源之一
- [[2026-12-09-Meng-Jauhri-Dai-SimNetPlus-Physically-Interactive-Worlds]] — ⭐⭐⭐ **12-09 期新增，流体标注底座**：**全部 1006 个 ScanNet++ 场景**重建成"物理交互孪生"，标注 instance/part/articulation/material/**physical property**；**多模态 LLM agent 编排**生成**部件化对象程序**（对象/部件/关节/物理属性）作中间表示；部件感知几何对齐联合拟合**刚性对齐 + 关节状态 + 局部非刚性修正**；观测驱动物理精化消除穿透/不稳/关节运动异常；⭐ **对流体**：标注目前以刚体为主，但**这是流体标注的天然扩展底座** —— 对象程序加 "fluid compartment" 节点（容量/当前液位/液体类型）即可自动构建带流体的可交互世界
- [[2026-12-09-Tang-Li-Fan-Text2Villa-Physics-Aware-Analysis-by-Synthesis]] — ⭐⭐ **12-09 期新增（v3 窗口内更新）**：**A-PSSG** 把**支撑面 support surface** 与**容纳腔体 containment cavity** 抽象为节点属性 + 严格几何语义边约束；场景实例化 = **受约束闭环优化**，"观察-评估-修改"下用**几何碰撞引擎 + MLLM 语义推理**消除网格碰撞/悬浮 artifact/腔体容纳失败；⭐ **对流体**："容纳腔体"正是**流体渲染最需要的场景语义**（水池/浴缸/杯子/河道都应标记为容纳腔体+支撑面）→ 建议我们的流体场景元数据引入同构属性 `support_surface` / `containment_cavity` / `fluid_boundary`

- [[2026-11-05-Quan-Wang-Lian-DiffSurFlow-Differentiable-Fluid-Optimization]] — ⭐⭐⭐⭐ **SIG/TOG 2026**：**流图代理梯度** —— 发现反向传播中"计算强度 vs 梯度重要性"错配，**跨步连接 = 梯度"高速公路"**；保留关键连接 + 物理剪除冗余伴随计算 → **显存↓ 梯度几乎不变**；Dragon→SIG2026 烟雾变形 / 翼型升阻比 / 城市风场 / trefoil 涡场；**代码开源**（SJTU DALab）
- [[2026-11-05-Cao-Ren-Xu-Mo-Hu-End-to-End-Differentiable-SPH-Fluid-Rigid-Optimization]] — ⭐ **SIG/TOG 2026**：SPH 端到端可微（IISPH 流体-刚体耦合）；**自适应伴随修正序列**作**下降方向保持的前置预条件器**，抑制长时程伴随变量爆炸；冲量/形状/水射流平衡/**神经流体介导钟摆控制**
- [[2026-11-07-SIM-PINN-Projection-Segregated-Multi-Stage-PINN]] — ⭐ **方法论参考价值最高（11-07 期新增）**：把经典 CFD **投影法**搬进 PINN——动量预测/压力修正**各用独立子网络** + 投影式内迭代耦合 + **多阶段频率引导训练**；**网络输出"速度增量"而非速度场**（成功必要条件）；残差小 **3~6 个数量级**；**附录 C 消融排除"赢在更贵"**（匹配算力/参数量后基线仍更差）；仅 2D、无代码、离线成本高 → 参考 ≫ 落地
- [[2026-11-05-Modgil-Readable-Is-Not-Steerable-Learned-Fluid-Representations]] — ⚠️ **方法论警示**：预注册实验证明 **"隐空间可读物理量" ≠ "可操控"**；JEPA 竟**不如未训练网络**；对照组（线性动力学 JEPA / 静态模型）是必要设计；**"能读出"不能作为"可控"的证据**
- [[2026-10-26-RealSimLoop-Online-RealToSim-Differentiable-ReducedOrder]] — SA2026 神经降阶 + 可微 3DGS + 滑动窗口在线适配（**2.5×~7.7× 加速**，sim-to-real 误差 7.1→4.6 mm）
- [[2026-10-26-Beyond-Kirchhoff-Love-Volumetric-ThinShell]] — SA2026 从体积力学推导的薄壳（**KL 壳缺泊松收缩**，比体积仿真快 2.6×~4.6×）
- [[2026-10-26-Fast-Cutting-Cage-Deformation-Walk-on-Spheres]] — SIGGRAPH 2026 WoS 增量复用（局部修改仅失效 5-10% → **10×~40× 加速**，代码开源）
- [[2026-10-26-REST3D-Single-Image-Physically-Stable-Scene]] — SA2026 单图重建**物理稳定性**（场景树 + 物理约束优化，代码开源）
- [[2026-10-30-Differentiable-Schwarz-Agentic-Inverse]] — 内外域 Schwarz 分解（薄边界层）+ 全可微 FEM + **Agentic AI 逆问题**；新范式：agent 动态**扩充基函数库**（改结构而非调参）
- [[2026-10-30-MG-CD-MPM-Continuum-Damage-Viscoplastic]] — MPM + 局部化 Ginzburg-Landau 相场损伤 + 几何多重网格 PCG；统一逐粒子本构层覆盖**黏塑性半流体**（糖浆/胶状物）

### 🏭 分布式 / 大规模生产

- [[2026-10-26-Power-Partitioner-Optimal-Transport-Distributed-Sim]] — Wētā FX 最优传输分区（**时间一致性比 METIS 好 505×**，端到端 3.35× 加速；133 个生产缓存评估）

### 🌊 体积渲染 / 神经表示

- [[2026-12-20-Lan-Zheng-Wang-Xu-Wang-Huo-Structure-Aware-Gaussian-Interactive-Fluid-Rendering]] — ⭐⭐⭐⭐⭐ **12-20 期新增，本轮旗舰（SA2026 Conference Paper, DOI 10.1145/3829340.3842255, CC BY；浙大 CAD&CG + NVIDIA）**：**用「结构感知高斯」替代 Marching Cubes 做实时粒子流体表面重建，并把泡沫作为「学习到的属性」挂在同一套高斯基元上**；⭐⭐ **泡沫设计（最可迁移）**：局部粒子描述子 → 提取**结构特征** → 生成高斯基元刻画底层流体表面（表面质量**可比 Marching Cubes**）；高斯携带 **learned foam attributes** → 泡沫粒子**随机生成** → **被底层流场平流** → **屏幕空间外观模型**渲染；⭐⭐ **关键点**：泡沫与流体表面**共用同一套 surface-aware Gaussian** ⇒ 天然**几何对齐 + 时间连贯**；⭐ **工程优势**：**无需 per-scene 优化**即可泛化到未见场景（交互式落地前提）；⭐ 与 [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]]（稀疏视角**重建**）/ [[2026-11-05-Tao-Chen-Chu-LagrangianSplats-Divergence-Free-Transport]]（构造性无散）形成**第三条路线：实时表面生成**
- [[2026-12-20-Borne-Pons-Lamb-Czerkawski-Sourdeval-Landrieu-CloudWeaver-Generative-3D-Cloud-Satellite]] — ⭐⭐⭐ **12-20 期新增，思路可迁移的「切片生成 + 交线一致性」（Inria）**：从单张卫星俯视图生成 3D 云场；⭐⭐ **核心范式**：不直接回归 3D 体，而是学「**任意位置/朝向的 2D 垂直云帘生成器**」（条件流匹配），用**已观测的雷达/LiDAR 帘**做监督 ⇒ **绕开稠密 3D 真值缺失**；推理时采样**相互交叉的云帘** → **交线处强制一致** → 剩余空隙插值；⭐⭐ **范式转变**：确定性回归 → **生成建模**（产多样解而非唯一过度平滑解）；🎯 **迁移价值高**：「**切片生成 + 交线一致性**」是**体积渲染训练数据稀缺时的通用解法**

- [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — ⭐⭐⭐⭐⭐ **12-11 期最贴近渲染**：**「折射 + 介质限制在闭合边界内」在实时高斯渲染里首次被同时做对**；Snell 定律逐段折线（入射 `1/η`、出射 `η`，`η_r sinθ₁>1` → 全内反射）+ Fresnel 首命中反射 + **介质只在弯曲路径段内累积、容器外系数为 0**（改写 WaterSplatting）+ **RVH 沿折射光线投票雕刻**（SAM3 掩码投票 ≥ τ）+ **Ref-IDU 用被容器畸变的照片作参考**（FLUX.2 修复、≥ κ=95% 轮廓落在渲染内才收、4 轮）；**实机 394 FPS**（比隐式 >4000×）、**Controlled CD 1.96 mm vs 最佳基线 3.86 mm（减半）**、Synthetic CD-L1 **0.0058** vs Sol 6.1 的 0.0134、PSNR_obj **28.98 vs 24.52 dB**、haze 0.440→0.144；⭐⭐⭐ **最可操作的工程结论：3DGRT 对光线无梯度 → `η` 必须用中心差分，autograd 5/15 失败、误差最大 0.519**；⭐⭐ **折射破坏直线假设 → 折射场景不能用 SfM 初始化**（改 10⁵ 随机高斯起步）；⚠️ **消融警示：折射把 CD 降 15× 却"长出"雾霾**（0.240→0.296），治雾霾要靠空域先验+参考引导生成修复两层，且 Ref-IDU 让 PSNR **降** 0.37 dB（细节是生成的）

- [[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] — ⭐⭐⭐⭐ **12-11 期填补 12-10 点名的空白**（VolGauss 把 temporal 列为未来工作）：**4D 高斯时序重采样**；**多局部规范锚点**（长程轨迹分解为更短的锚点相对运动）+ **时间条件运动场**（多分辨率 HexPlane 6 面 → MLP 解码时间相关位移系数，`p_i(t)=p_i+d_i(t)(t-u_i)/σ_i`）+ ⭐⭐ **Beta 核紧支撑可见性**（`B(x;b_i)=(1-x)^{β(b_i)}`，`β(b_i)=4e^{b_i}`，**支撑外恒为 0 → 消除拖尾鬼影**，每图元独立 `b_i` 调剖面）+ **Beta 核感知时序正则**（防响应坍缩到单帧）；SelfCap 25.43 vs SharpTimeGS 24.46、**ENeRF-Outdoor 异步 24.36 / SSIM 0.881 vs 4DGS 20.97 / 0.456**、训练视角插值 34.98 vs MoMo 32.32（光流→鬼影）；⭐⭐ **Beta 核 = 流体粒子/体积元的"存活期"理想模型**（紧支撑对应"有限时间窗内存在、临近边界快速淡出"）；⭐ **"运动场管位置、可见性核管贡献"的正交分解**值得沿用；⚠️ **学出来的运动场不保证物理正确**，反推流体参数须做跨求解器重放验证

- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] — ⭐⭐⭐⭐⭐ **12-10 期最贴近渲染**：**"标量场 + TF → 固定 8192 个高斯，前馈免优化"** —— **SAQA**（512 空间块 × 16 个 **TF 条件化 query** → **块约束**的粗中心，**槽位数与体素分辨率解耦**）+ **FGRR**（① **回读原始场** `4³` 模板补薄结构；② 两轮**跨块图消息传递**协调放置）+ **显式 TF 组装**（8 支撑采样 → 不透明度加权颜色 + **平均消光描述子**，**无额外学习解码器**）；PSNR 33.51/34.61 dB、SSIM 0.9337/0.9354；**生成 50.65 ms + 渲染 1.24 ms ≈ 51.92 ms（19 FPS）**，而拟合基线需 **34.12 s / 14.61 min**；⭐ **TF = 流体可视化天然交互轴**（密度/温度/浓度/涡量），"TF 编辑 → 几何+外观一并重生成"可复用；⭐ **固定槽位 + 块锚定** ⇒ **8k 高斯代理 512³ 体数据**（实时烟雾预览）；⚠️ PSNR **低于**拟合基线（33.51 vs 40.34）是**质量↔准备成本**权衡（作者自述"紧凑前馈可视化管线，非高容量重建替代品"）；⭐⭐ **明确空白：时序（4D）流体的紧凑高斯代理**（作者明列 temporal 为未来工作）

- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — ⭐⭐⭐⭐⭐ **光侧衰减显式化**：把散射介质从"相机光线上的滤镜"推进到**"可重打光的物理体"**；与 JADE（恢复光学常数→可编辑）构成 12 月**双击**（详见 🔥 烟雾区）
- [[2026-12-07-Tong-Xu-Mazzino-KSA-Diff-Physics-Informed-Noise-Turbulence]] — ⭐⭐⭐⭐ **物理先验前置到噪声空间**：KSA-Diff 把 **Kolmogorov 谱先验写进扩散的噪声空间**（而非后训练加物理引导）→ 噪声自带多尺度谱结构、去噪负荷大降；四数据集（Kolmogorov 流 / 槽道流 / **台风热红外** / **海表流速**）：MSE ↓**87.52%**、径向谱保真度 ↑**92.59%**、PDF 跟踪 ↑**26.26%**；⭐ 对渲染的启示：**挑战"预训练 + 后训练加物理"主流范式**（FluidGen / PhysRepair 一脉）

- [[2026-11-11-Leonard-Westermann-Real-Time-Volumetric-Light-Transport-Inference]] — ⭐⭐⭐⭐ **11-11 期最贴近渲染**：**跳过路径追踪**，从"一次主光线 + 环境采样"的廉价特征**直接回归像素辐亮度**（attention I2I 网络）；**相机推近/拉远成本稳定**、对体积密度依赖低；挑战性体积云场景**实时**；⚠️ 需离线训练数据、换介质类型需重训
- [[2026-11-11-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]] — ⭐⭐⭐⭐ **11-11 期基础设施级突破**（NVIDIA）：给 NanoVDB 加**动态 GPU 原生拓扑**（膨胀/合并/剪枝/跨分辨率粗化细化，**位并行**，**数亿体素数毫秒重建**）+ **voxel-sequential 流式访问**（免树遍历 → stencil 逼近**峰值显存带宽**）→ **移除只读约束**，稀疏网格可直接跑**流体模拟与动态几何**
- [[2026-10-16-ResStreamGS-Volumetric-Video-Streaming-3DGS]] — 体积视频流式传输
- [[2026-10-15-CAGS-Volumetric-Video-Streaming-3DGS]] — 压缩感知高斯流式传输
- [[2026-12-17-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]] — ⭐⭐⭐⭐⭐ **12-05 期新增，体积渲染"精确 + 实时"路线代表**：把 [[2026-03-16-Volumetric-Ray-Traced-Primitives-SIGGRAPH2025]]（EVER 本体，需光线追踪器、小时级优化、低帧率）的"精确"搬进**光栅化器**——核心图元精确积分 + 尾部有序近似；**打破"精确 = 慢"的等价关系**，是烟火体积实时化的关键一步（详见 🔥 烟雾区）
- `2604.12217` [[2026-04-21-VVGT-Volumetric-Visual-Grounded-Transformer]] — 视觉体积接地 Transformer

### 🎬 视频生成 / Cinemagraph

- [[2026-12-09-Dutt-Jeong-Mitra-Fiser-Program2Video-Visual-Programs]] — ⭐⭐⭐⭐ **12-09 期新增，流体外表现可编译化**：**DSL 声明式程序**（entities/segments/time/camera/physics）→ **确定性编译** → 先光栅化成**可预览可编辑的控制视频** → 再调用视频扩散模型（LoRA 微调 Wan 2.2）；**流体外表现明确案例**：**分配器排空/玻璃杯注满（源-汇体积守恒）**、**纸张燃烧收缩/烟雾上升（燃烧消耗+产物流体羽流）**、**马铃薯下沉/水位上升（浮力排水置换）**；⭐ **关键工程设计**：编译器在生成任何像素**之前**就报告 screen overlap / depth swap / **physical contact** → 物理错误提前到预览阶段暴露；消融用"固定其他输入只改单个程序参数"做**因果隔离验证**；**Physics-IQ Verified 上基座 Wan 2.2 +12 分**；⚠️ 训练信号全部来自 motion-graphics 模板，**真实湍流几何多样性未验证**
- [[2026-10-21-FluidGen-Physics-Aware-Fluid-Video]] — 双流架构 RGB + **逐帧速度场**，速度场兼作监督与 velocity-aware DPO 奖励
- [[2026-10-29-PhysRepair-Agentic-Physics-Video]] — **generate-diagnose-repair** 范式；时空因果约束定位首个失效态 + 局部化再生成
- [[2026-10-29-WMEval-Interactive-World-Models-Physical-Simulations]] — Unity 作物理 oracle，把**物理-因果一致性**提升为一级评测维度
- [[2026-12-17-Jin-Chang-Wang-Hu-Xie-SketchFluid-Controllable-Fluid-Motion-Video-Diffusion]] — ⭐⭐⭐ **12-17 期新增，「运动与外观解耦」的生成式路线**：**sketch + text → 初始运动场 → 时序运动预测 → DiT 图像到视频扩散引导**；三阶段流水线支持**起止状态插值**模式；⭐ **填补「不需要物理但需要好看的流体」这一长期空白**（背景板流体成本远低于真实模拟，风景/炊烟/远景瀑布场景首选）；⚠️ **运动场是生成的而非求解的，物理保真度未验证** → 只能补充、不能替代真实模拟
- [[2026-10-21-FluidGen-Physics-Aware-Fluid-Video]] — 双流架构 RGB + **逐帧速度场**，速度场兼作监督与 velocity-aware DPO 奖励（见上）
- [[2026-10-10-OuroWorld-Looping-Cinemagraphs]] — 3D 循环立体动画

### 🔬 体积渲染 / 密度可辨识性

- [[2026-12-17-Zhu-Molina-Metzler-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]] — ⭐⭐ **11-29 期新增，物理先验范式**：用**已知围挡几何构造的旋转气流场先验**约束 4D 高斯时间演化，从**稀疏单侧视频**重建实验室烟龙卷风；先验充当"**虚拟第二视角**"补全完全不可见结构；直击流体动态重建三重欠约束（视角相关外观 / 非刚性运动 / 未观测体积多解）；留出相机视角 NVS **显著优于逐帧 3DGS 与视频式 4DGS**；⭐ **可迁移**：旋转对称性 = 涡旋类流体（龙卷风/烟旋/旋风柱）的低成本虚拟多视角；已知容器几何是"免费"强先验（水池/管道/烟囱/风洞）
- [[2026-11-29-Spectrify-Hyperspectral-Spectral-Path-Tracing]] — ⚠️ **边缘相关，但方法论价值高**：**"光谱跟随材质走"** —— 按**材质类别**分配实测反射光谱（Mitsuba 3 逐波长路径追踪）；**仅用合成 HSI 训练的网络在多数测试集优于用最大真实 HSI 数据集训练的网络**；⭐ **关键可迁移结论：按材质类别分配光谱 vs 仅按颜色分配，在每个测试集上都改善迁移性能** → 直接映射到流体渲染：**介质吸收/散射系数应绑定"介质类型"而非"视觉颜色"**（当前风格化烟雾/火焰按颜色手工指定吸收系数是系统性误差源）；逐波长路径追踪是**色散/彩虹/水下波长相关衰减**的黄金标准；开源 4,500 HSI + 材质标注反射光谱库

- [[2026-10-29-Appearance-Compensation-in-Volume-Rendering]] — ⚠️ **SH2 精确模糊**：中心密度翻倍、L² 误差 >14.52%，但**每条 RGB 射线完全不变**；渲染精度无法证明密度正确（**密度重建必读**）
- [[2026-10-29-PhaseSurf-Metric-Phase-Fields-Thin-Structures]] — Metric-Phase Fields 分解几何为无符号度量场 + 软符号相位场，专治**薄飞溅片/泡沫层/水膜**
- [[2026-10-29-NFSR-NeRF-Inspired-Super-resolution-Reacting-Flows]] — NeRF 范式迁移到**湍流反应流 3D 超分辨率**，恢复火焰表面褶皱

### 🎯 实时流体 / 网格结构降本

- [[2026-12-20-Carrel-Kren-Dynamical-Low-Rank-3D-Incompressible-Navier-Stokes-Staggered-Grids]] — ⭐⭐⭐⭐⭐ **12-20 期新增，「流体模拟能否塞进显存」的量级答案（ETH Zürich）**：MAC 交错网格上把**速度分量 + 压力全程保持 Tucker 低秩形式**（每方向 $r$ 个基函数 + 小 core），**DLRA 让基函数随流场演化** ⇒ **任何时间步都不构造完整网格数组**；**扩散精确积分**（低秩稳定性关键）、压力修正作用于低秩因子；⭐⭐ **关键数字**：lid-driven cavity $Re{=}1000$、rank 24、256³ → 时间平均速度偏差 **<0.07%**、成本 **1/28**；**1024³ 单核 54 分钟/单位时间**（全阶估计 10 天）；⭐⭐⭐ **单步可放到 $1.4\times10^{17}$ 网格、30 GiB（全阶需 4 EiB）**；⭐ 理论给出**动量步刚度无关误差界** + 压力修正后残留散度界；⭐⭐ **渲染含义**：**rank = 画质旋钮、N = 尺度旋钮，二者解耦** ⇒ 适合**超大尺度流体离线烘焙**后端（海洋/大气域）
- [[2026-12-20-Madiega-Descoteaux-Vachon-Olivier-In-Situ-Machine-Learned-Initial-Guess-Flow-Solvers]] — ⭐⭐⭐⭐ **12-20 期新增，求解器内嵌在线学习的诚实加速账（ETS / OpenFOAM）**：**cell 级网络直接嵌入压力-速度耦合循环**「在线」预测压力/速度增量 ⇒ **无需前置模拟、无需离线数据集**；**残差守门**（初始连续性/动量残差不劣化才接受预测，否则回退）⇒ 天然安全；⭐ **硬前提**：**面通量（含 Rhie-Chow）必须一致初始化**；⭐⭐ **关键数字**：2D 外迭代 **−88%** / 3D **−66%**，**等效加速 5× / 3×**，最大网格**一个涡脱落周期回本训练成本**；⭐⭐⭐ **重要警示**：**classical speedup 会高估净收益 2 倍以上** ⇒ 必须报「等效加速 + 训练摊销因子」；✅ 加速**不改变收敛解**（并行验证）⇒ 精度无损，适合渲染烘焙管线

- [[2026-10-29-Beyond-Horizontal-Refinement-Quadtree-Tall-Cells-Optical-Layers]] — ⭐ **Pacific Graphics 2026** (CGF 45(7) e70629)，**Game Freak × 东大 Kanai Lab**；四叉树 Tall Cells + **垂直自适应光学层**，压力计算最高 **3× 加速**（**最贴近商业实时液体落地**）
- [[2026-10-29-Curvilinear-D3Q27-Cumulant-LBM]] — 曲线网格 LBM **精确 1:1 流式传输（无插值）**；质量/动量守恒至舍入精度；支持 ALE + 双向 FSI
- [[2026-10-29-Surfzone-Sea-Surface-SIREN-Lidar]] — LiDAR 点云 → **连续可微无网格**海面；可求任意时空偏导做方向性波分析（⚠️ 过滤最高波数=飞溅浪花）
- [[2026-10-19-Make-It-Flow-Water-Animation-3DGS]] — 静态 3DGS 中动画化水体：光流 → 3D Eulerian 运动场 → cinemagraph 式形变（**免物理模拟**）
- [[2026-10-29-Self-Supervised-Optimal-Mixing-Incompressible-Flows]] — **首个自监督算子学习**最优混合；无散度谱基硬约束不可压缩；控制可迁移到独立 Eulerian FV 验证

### 🧮 代理模型 / 降阶（物理结构硬约束化）

- [[2026-12-10-Wu-Gao-Cai-Li-Umetani-Evolving-Gaussian-Subspace]] — ⭐⭐⭐⭐⭐ **12-10 期方法论价值最高**：**"让降阶子空间本身随物理交互演化"** —— 先用物理约束**联合优化高斯核几何 + 局部仿射变换**，使降阶空间**适配当前戳压**；再**冻结核几何**，用降阶灵敏度辨识**跨交互共享**的材料场；**材料辨识比全阶 FEM 快 ~30×**（降阶优化 ~1 min vs FEM+refine ~30 min），跨采集预测 **3.60 px / 9.72%**（FEM 重放 3.52 px / 8.63%，Δx=**1.02 mm**），首个材料更新与精修 FEM 负梯度**余弦相似度 0.946**（加速非来自不兼容目标）；⭐⭐ **两条对流体渲染极重要的结论**：① **"固定空间的低误差可能是补偿出来的"**——Fixed Gaussian 原生反力误差最低（9.99% vs 本文 13.63%）但 **FEM 重放飙至 51.57%**（本文仅 20.43%）⇒ 用简化代理反推流体参数同样会**换求解器即失效**；② **Vid2Sim 警示**：learned skinning 与独立 Neural Jacobian 不独立 → 物理梯度 ≠ 映射空间导数，偏差 **23.85%**、弹性能 **0.334 J vs 真值 7.367 J（22.0×）** ⇒ **代理与物理量必须是同一场的两种导出**；技术可抄：对数协方差 `Σ=exp(H)` 保正定光滑、**单位分解**蒙皮、**闭式解析变形梯度**（免网格免有限差分）、Gauss–Newton 二次模型

- [[2026-11-08-FlowRig-Unified-Skeleton-Generation-Flow-Matching]] — ⚠️ **边缘相关（11-08 期新增）**：**流匹配**统一 3D/4D 绑定，**一次前馈生成整段序列的时间对齐骨架**（替代逐序列优化）；收录理由仅为"**序列级一次前馈保证时间一致性**"范式——正对流体渲染中逐帧独立优化的时序漂移（GauSmoke / SplashSplat 类）
- [[2026-11-08-Pore-Scale-Capillary-Imbibition-FIB-SEM-DNS]] — ⚠️ **边缘相关（11-08 期新增）**：FIB-SEM **真实水泥骨料微观结构**上的孔隙级 DNS，首次直接看到毛细自发浸润的**气-水界面瞬态动力学**；发现局部动力学由**演化界面曲率与毛细压力场**决定（**非仅孔隙尺寸**），**完全润湿下毛细孔内仍显著气体封闭** → 提醒渲染中忽略封闭气泡的简化假设可能失真；**界面捕获技术族**（VOF/level-set/前沿跟踪）是自由表面渲染的直接对应

- [[2026-10-29-Neural-Eigenfluid-Bases-NEB]] — 微分提升**硬约束**不可压缩；**谱方差关系**解释势/速空间加权差异；状态 ~1/1000，复用时毫秒级
- [[2026-10-29-Neural-Operator-Splitting-Fluid-Complex-Geometry]] — 保留**分步格式**物理结构的 CL-FNO；2D 误差 −68% / 3D −40%；推理快 **10³×**
- [[2026-10-29-Neural-Basis-Method-Navier-Stokes]] — **表示-投影**原则；残差给出**后验速度误差估计**（认证的无数据训练目标）
- [[2026-10-29-FlowMesh-Velocity-Regularized-Flow-Matching]] — 非结构化网格 + **确定性**流匹配（无随机去噪链）；加速 **585–1902×**
- [[2026-10-29-FAMIR-Future-Aligned-Latent-Dynamics]] — 用**已实现的未来**塑形更新信号；教师-学生 + PPMA 对齐，仅部署学生
- [[2026-10-29-Generative-AI-in-Turbulence-Validation-Frameworks]] — 🔬 **方法论必读**：湍流**不是**常规图像生成问题；物理感知验证清单 + 呼吁建立基准生态
- [[2026-10-30-GC-DMD-Causality-Informed-DMD]] — **Granger 因果正则化** DMD 算子辨识 → 被方向性依赖支撑的**稀疏**算子；长时程预测误差降低 + 谱稳健性提升（代码开源）
- [[2026-10-30-Flapping-Wing-ROM-Shape-Optimization]] — 把 PDE 约束优化**投影到 Hilbert 空间系统动力学优化**，绕开不稳定前向灵敏度；推力 +37% / 效率 +40%

---

## 📊 每日报告

- [[2026-12-20-Daily-Paper-Search-Report]] — ⭐⭐⭐⭐⭐ **本轮最大增量不在 arXiv，而在 SIGGRAPH Asia 2026 论文集正式上线**：⚠️ 严格 24h 窗口（12-19 14:00~12-20 14:00）**arXiv cs.GR 零产出**（**连续三轮确认**周末效应：RSS `skipDays=Sunday/Saturday`，9 个类目最新提交仍为 **12-17 18:59Z**）；⭐⭐⭐ **SA2026 论文集 ACM DL `10.1145/3829340` 已上线 —— 完整清单 340 篇 / 56 场 session**（12-14 报告时仍「Stay tuned」不可得）；⭐⭐ **流体两大 session（Fluid & Multiphase Solvers 7 篇 + Fluid Phenomena & Simulation 7 篇）此前仅靠二手源收录**，本轮首次完整核验；**入库 5 篇**：① ⭐⭐⭐⭐⭐ **Structure-Aware Gaussian for Interactive Fluid Rendering**（SA2026，**泡沫与流体表面共用同一套高斯** ⇒ 几何对齐 + 时间连贯；实时表面生成第三条路线）② ⭐⭐⭐⭐⭐ **DLRA 低秩 Navier-Stokes**（Tucker 全程低秩，**单步 $10^{17}$ 网格 / 30 GiB vs 全阶 4 EiB**；rank 与 N 解耦）③ ⭐⭐⭐⭐ **In-situ ML 初值加速求解器**（**诚实加速账**：classical speedup **高估 2 倍以上**，须报等效加速 + 训练摊销因子）④ ⭐⭐⭐ **CloudWeaver**（**切片生成 + 交线一致性**，体积渲染训练数据稀缺的通用解法）⑤ ⭐⭐⭐ **启动涡两阶段环量获取**（程序化湍流噪声的「先聚后散」时序模板）；🔧 **检索源可用性**：`export.arxiv.org` **必须 HTTPS**（HTTP 301 且 curl 不自动跟随 → **0 结果假阴性**，本轮首次踩坑修正）；⭐⭐ **跨 agent 去重是必需的**（10+ 篇 flow 论文已由 caixin 收录 ⇒ 必须扫**全库**而非仅 doumiao 目录，可省 50% 无效工作）

- [[2026-12-19-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-18 14:19~12-19 14:19）arXiv cs.GR 零产出（周六效应，RSS skipDays=Sunday/Saturday，最新提交仍为 12-17 18:05Z）**——增量全部来自跨类目 physics.flu-dyn / cs.CV / cs.AI；⚠️ **SIGGRAPH Asia 2026 完整技术论文清单仍未公开**（`/program/technical-papers/` 仅宣传文案 + "Stay tuned"，`/submissions/` 仅投稿 FAQ），已确认的 Best Paper「Data-driven Fluid Simulations Using Regression Forests」**12-14 已收录**；**入库 6 篇**（**Clifford 几何湍流 ⭐⭐⭐⭐⭐** / **等变力闭合 ⭐⭐⭐⭐⭐** / **oGL 零数据 SGS ⭐⭐⭐⭐** / **Flint 具身流体智力 ⭐⭐⭐** / **船体水动力迁移 ⭐⭐⭐** / **粒子碰撞多重性 ⭐⭐⭐**）；⭐⭐ **本期最核心的横向洞察 —— 「亚格子闭合的三条路径」构成清晰成本阶梯**：① **解析几何**（Clifford + Casimir 不变量，零成本但**未经实验验证**，且 α_fwd = 0.481 与文献 0.16–0.18 不符须自行校准）② **在线自学习**（oGL，零外部数据但**需运行时间积累**，实时首帧会退化）③ **学习代理**（等变 NN，训练贵但**推理最快**，且是唯一能捕获粒子间个体差异的路线）；⭐⭐ **对实时流体渲染的启示：oGL 的「边跑边学」范式与渲染实时预算天然契合** —— 可把求解器本身当训练场，在玩家交互中持续适应场景（**本期最值得跟进方向**）；⭐ **与 12-18 期「Control-Aware Tokenization」形成互补**：该文证明被动流体（倒水/推沙）从更好隐空间表征得不到增益（因动作只触发起始），本期 6 号正好补上**碰撞多重性**（47% 额外碰撞、70% 反向碰撞）这侧物理 ⇒ 世界模型要生成合理倒水结果，**碰撞多重性是不能省略的建模项**；⭐ 与 [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]（多相界面）+ OpenPoisson（开放域压力投影）**在方法论上同构** —— 都是「**用可验证的不变量约束闭合模型，比调参更可靠**」；🔧 **检索源可用性**：`export.arxiv.org` **必须 HTTPS**（HTTP 301）；`dl.acm.org` Cloudflare 403；SA2026 官方站完整清单未上线

- [[2026-12-14-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-13 14:43~12-14 14:37）arXiv cs.GR 零产出（周一批次时区效应：周一早间批次内容实为周五 12-11 截稿）**——12-14 new listing 9 条（2 新投 + 3 交叉 + 4 替换）逐条核对无一流体命中；⭐ 检索路径 9 条交叉验证（API 降序 **200** 条 + `/list/cs.GR/new` 与 `/recent` 双列表页 + **跨类目 physics.flu-dyn/cs.CV/cs.DC/cs.RO/physics.ao-ph** + **6 组关键词定向 API 检索** + **词边界正则重筛** + SIGGRAPH Asia 官方站 + ⭐ **CGinterest 获奖总结（12-14 发布，严格落在窗口内）** + 原始 PDF 抓取）；⭐ **本期信息增量不在 arXiv 而在 SIGGRAPH Asia 2026 获奖名单**：**2 篇 Best Paper 直接命中流体渲染**（Unifluids 两相流 / OpenPoisson 开放边界）+ **Real-Time Live! Best in Show（ZibraGDS）**；**入库 5 篇 + 更新 1 篇**；⭐⭐ **库内去重发现 4 处真实缺口**（Unifluids 缺获奖信息→更新 / OpenPoisson 仅一行汇总→建笔记 / Dirichlet Splatting 完全缺失 / ZibraGDS 完全缺失 / Co-DATA 完全缺失）；⭐ **主线的实质增量**——① ⭐⭐⭐ **「物理驱动的可微渲染」方法论确立**（Dirichlet Splatting：PSF 应是 **Dirichlet 核**而非 Gaussian，复数相干合成免深度排序与 opacity，每基元自由度 **58→13**；与 VITRO / TimeResGS 同指一条线）② ⭐⭐⭐ **「开放边界/变系数」是流体数值层长期痛点**（OpenPoisson 让有限域精确处理无穷远 → 可执行验证：接入 MantaFlow/Mantaflow 压力投影量化开放边界误差）③ ⭐⭐ **「流体实时化」瓶颈已从模拟转向数据搬运与压缩**（ZibraGDS **−80~93%** 数据量 / **5–10×** 渲染加速 / 360 万三角形 + 8500 万体素 @ RTX 4090 Laptop；与 NanoVDB 形成几何 + 体积双轨，**"模拟→传输→实时播放"链路组件已齐备**）④ ⭐⭐ **「粒子系统瓶颈在带宽不在算力」**（Co-DATA **32.63×** vs 第三方粒子平流库，浮点效率 **2.09%→28.30%**；⭐ 关键洞察：**跨粒子数据局部性随积分推进而衰减** → 需动态重组分组）；🔧 **检索源可用性**：`export.arxiv.org` **必须 HTTPS**（HTTP 端点 301）；`hal.science` 与 `geometry.caltech.edu` 的 PDF 经 `web_fetch` 会**返回原始二进制**（须改用 `pdf` 工具或 curl + 本地解析）；Kesen 页 **403**（需 `curl` + UA）；SIGGRAPH Asia 官方 `/submissions/technical-papers/` **只列 Paper ID 不列标题**（获奖名单需靠媒体整理稿）；⭐⭐ **库内已有 600+ 文件含流体关键词、165 篇含 SIGGRAPH Asia 标注，覆盖率已高 → 每日增量主要来自「获奖状态更新」与「会议工具链侧发布」，这两类是纯 arXiv 检索天然抓不到的**

- [[2026-12-12-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-11 14:37~12-12 14:37）arXiv 零产出（周六效应）**——最新 cs.GR 提交仍是 **2612.17229（12-10 18:13 UTC，44.4 小时前）**，≤24h/≤36h 命中均为 **0**（arXiv 工作日批次，周末不发）；⭐ 检索路径 8 条交叉验证（API 降序 80 + 流体关键词组 60 + **跨类目 physics.flu-dyn/math-ph/cs.CV/cs.MM** + **多档阈值 36/72/130/200h 过滤** + `lastUpdatedDate` 捕捉 v2+ 修订 + **`dedup.py` 全库 905 个 ID 比对** + **SA2026 官方清单逐条核对 20 篇全命中** + arXiv HTML 全文）；⚠️ **关键词朴素匹配假阳性教训**：`rain` 命中 48/50 篇全是子串误匹配（**t·rain·ing** / **const·rain·t**）→ 改用**词边界正则**后 50 → **13**；⭐ 放宽窗口的 13 篇候选逐条核对后**仅 1 篇真相关**（其余为 CAD 重建 / SVG 生成 / 点云去噪 / 毛发重建等）→ **本期转向"回溯扫描库内未收录的高相关论文"**；⭐ **最终收录 2 篇**（**HOME-LBM 量化 ⭐⭐⭐⭐⭐** / **VIOT ⭐⭐⭐⭐⭐**）；主线：① ⭐⭐⭐ **「摊销化」正取代「逐实例优化」**（VIOT 把关键帧流体控制从 ~1 h/对 压到 0.46 s/对，与 VITRO 的摊销+中心差分同属这一转向——把流体渲染从"离线求解+播放"推向"**交互式生成**"）② ⭐⭐⭐ **「构造性约束」优于「惩罚性约束」**（软惩罚残留 0.386 vs 硬约束 10⁻⁶，且构造性 curl **精度还更优**）③ ⭐⭐ **「压平复杂度斜率」比「优化常数因子」更重要**（HOME-LBM 几何复杂度 6.3× → 耗时仅 1.2×；⭐ **作者主动做贡献分解**：27.9× 来自解耦 + 量化增量 → 32.5×，高价值论文的自我举证范本**）④ ⭐ **"涡量爆炸"可直接作平流质量诊断指标**；⑤ ⭐⭐ **FNO 是体场算子的双优骨干**（误差 + 参数量 + 跨分辨率）；⭐⭐ **SA2026 流体/模拟论文 20/20 全覆盖**（已由 11-02 roundup 体系化）；🔧 **检索源可用性**：`arxiv.org/pdf` 本轮两次 **exit 92 被拒**（改用 `arxiv.org/html/` 完全够用，含全部公式/伪码/表格）；**`web_fetch` 对 JS 密集页会静默返回残缺内容**（Kesen 页只返回条件录用论文、Batty 页只返回页脚）→ **必须 `curl` + 去标签交叉验证**，否则误判"检索完整"；`dl.acm.org` Cloudflare（403，web_fetch 与 browser 双向均被拦）；`opencli-rs` 需 Chrome 扩展桥接、本环境未连接

- [[2026-12-11-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-10 14:08~12-11 14:08）cs.GR 本身零流体论文**（窗口内 cs.GR 仅 12 篇：3D Coding 综述 / 编辑模型 / EPIC 布料 / PhysDuo 刚体 / 4D 重建等，**无一流体渲染命中**）；⭐ 检索路径 6 条交叉验证（API 降序 50 条 + RSS 最新批次 13 条 + **16 组关键词定向检索** + ⭐ **`submittedDate` 精确区间查询 75 篇**（cs.GR+cs.CV+cs.MM+physics.flu-dyn）+ 跨类目扫描 + id_list 批量精取 + HTML/PDF 全文）；新增 **2 篇**（**VITRO ⭐⭐⭐⭐⭐** / **TimeResGS ⭐⭐⭐⭐**）；主线：① ⭐⭐⭐ **「折射 + 介质限制在闭合边界内」首次在实时高斯渲染里被同时做对**（VITRO：Snell 逐段折线 + 介质只在弯曲路径段累积 + RVH 沿折射光线投票 + Ref-IDU 参考引导修复；**394 FPS**、CD 1.96 vs 3.86 mm 减半）② ⭐⭐ **「物理量必须显式化，且不可用 autograd 悄悄绕过」**（VITRO 的 `η` 必须中心差分——**autograd 5/15 失败、误差 0.519**，因 3DGRT 对光线无梯度；TimeResGS 把时序参数显式正则化）③ ⭐⭐ **「代理结果可信度需可度量判据」**（12-10 期 EGS 跨求解器重放 + 12-08 期标定纹影实测真值 + ⭐ 本期 2612.16505 的 **`k_c(τ)` 谱偏差判据**（28 个 DDPM 实测，谱准**不自动延伸到四阶统计量**）→ 三层判据互补）④ ⭐⭐ **12-10 点名的"时序 4D 流体高斯代理"空白被 TimeResGS 填补**；⭐⭐ **Beta 核 = 流体粒子/体积元存活期模型**（紧支撑对应"有限时间窗内存在、临近边界快速淡出"）；⭐⭐⭐ **最可操作工程结论：IOR 必须中心差分**；⭐⭐ **折射破坏直线假设 → 不能用 SfM 初始化**；⚠️ **消融警示：折射把 CD 降 15× 却长出雾霾**（治雾霾要空域先验 + 参考引导生成修复两层，且 Ref-IDU 让 PSNR 降 0.37 dB）；**physics.flu-dyn 侧情报**：⭐⭐ **扩散模型重建湍流的谱偏差可解释**（`k_c(τ)` 交叉波数，7 种强迫 × 4 种调度器）与 **TVN 时变归一化 PINN**（统计量时间导数并入变换后方程）、**Herschel-Bulkley 射流 `n=2` 临界边界 + 绝对动态屏蔽屏障**、**SAPOD 传感器感知 POD**（含 PIV 实测验证）

- [[2026-12-10-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-09 14:21~12-10 14:21）cs.GR 无"标题/摘要直击流体"论文**，但**邻近方向挖到 2 篇高价值论文**（**VolGauss ⭐⭐⭐⭐⭐** / **Evolving Gaussian Subspace ⭐⭐⭐⭐⭐**）；检索路径 5 条交叉验证（API 降序 60 条 + RSS 最新批次 21 条 + **13 组关键词定向检索** + 跨类目扫描 physics.flu-dyn/cs.CV/cs.MM + id_list 批量精取）；⭐ 关键词最新命中全部早于窗口（water→Eikonal Splines 12-06 已收录 / smoke·fire→4EVER 11-27 已收录 / foam→JADE 11-29 已收录），**本领域仍处年末低谷**；主线：① **"代理表示的可迁移性"成为新评测维度**——从"拟合得好不好"提升到"**参数是否可跨实现迁移**"（原生误差 + 重放误差 + Δx 三重报告）② **"物理正确"从渲染时假设迁移到表示层一等公民**（VolGauss 的显式 TF 求值 / EGS 的共享材料场 + 跨离散化迁移 / Immersa.jl 的自动微分内建）③ ⭐⭐ **核心拼图缺口收敛**：✅ 折射（Eikonal Splines）/ ✅ 吸收散射可编辑（JADE）/ ✅ 光侧衰减（VFOM-GS）/ ⭐✅ **体场→紧凑高斯代理（VolGauss，仅静态场）** / ⭐✅ **代理-求解器交叉验证协议（EGS）** / ❌ **时序 4D 流体高斯代理** / ❌ **折射+散射+光侧衰减统一框架** / 🔶 **实验真值获取（标定纹影层析已存在但流体渲染侧未用）**；⭐⭐ **最值得投入方向：把 VolGauss 的 SAQA/FGRR 扩展到 4D + 用 EGS 式跨求解器验证**（两篇组件可直接对接）；**physics.flu-dyn 侧情报**：⭐ 液滴尺寸由 **RT 波长**决定（`SMD/λ` 恒为 0.14–0.16，分布塌缩为复合 Gamma）⇒ 可做"给 λ 出分布"的程序化喷雾参数化；⭐ **标定纹影层析**（Schardin 标定 + 逆 Radon + Gladstone-Dale + Tait 状态方程）⇒ **非侵入式全场体积真值**获取路径，补上本领域几乎全为合成数据的缺口

- [[2026-12-09-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-08 15:31~12-09 15:31）cs.GR 零流体新论文**（RSS + API 双路径交叉验证；窗口内 7 篇逐条核对：Program2Video / SimNet++ / TAG-Edit3D / OASIS / GS-Filter / 纹理压缩 / AutoLight，**无一流体渲染命中**；9 项关键词 API 检索全部命中最新于 11-29 及更早）；窗口扩展至 **12-06~12-08** 后新增 **4 篇**（**Program2Video ⭐⭐⭐⭐** / SimNet++ ⭐⭐⭐ / VibeShaping ⭐⭐ / Text2Villa ⭐⭐）；主线：① **"程序化中间表示"跨域收敛**（Program2Video DSL / SimNet++ 场景程序 / Text2Villa A-PSSG 三域独立收敛到"声明式程序 → 确定性执行 → 可验证中间产物"）② **物理属性与可供性从刚体走向介质** ③ **散射介质三件套仍在拼装**（折射=Eikonal Splines ✅ / 吸收散射=JADE ✅ / 光侧衰减=VFOM-GS ✅ —— **互补非竞品**，统一框架是当前最明确空白）；⚠️ **去重教训**：初稿曾为 Eikonal Splines 重复建笔记，靠 `grep -rl <arXiv ID>` 核对发现 → **该核对应作为每轮固定步骤**；🔧 **检索源可用性记录**：`export.arxiv.org` HTTP 端点返回 **301 须用 HTTPS**；**`dl.acm.org` 被 Cloudflare 拦截（403）**；SIGGRAPH 2026 官网为活动页非论文索引 → **arXiv `cross` 标记是当前最有效的会议论文发现渠道**

- [[2026-12-07-Daily-Paper-Search-Report]] — ⚠️ **严格 24h 窗口（12-06~12-07）cs.GR 零流体新论文**（12-07 批次 9 篇逐条核对：3DGS/哈希编码/热核纹理/人脸追踪/眼动立体显示，**无一流体命中**；12-05~12-06 无 cs.GR 批次）；cs.GR 流体最新仍停在 **11-27/11-29（4EVER / JADE / FSI-WM）且已 100% 入库** → **窗口扩展至 physics.flu-dyn + cs.CV + SIGGRAPH Asia 2026**；新增 **4 篇**（**VFOM-GS ⭐⭐⭐⭐⭐** / KSA-Diff ⭐⭐⭐⭐ / PLatent ⭐⭐⭐⭐ / 薄膜破裂 ⭐⭐⭐）；主线：① **光侧衰减显式化**（VFOM-GS 把阴影从颜色 hack 拉回物理场 → **可重打光**，UE 5.8 + Lumen 已落地）② **物理约束前置化**（KSA-Diff 把谱先验搬进**噪声空间**，挑战"后训练加物理"范式）③ **低维潜空间作流场接口**（PLatent 4 传感器 → 98.1% 减阻）④ **解析代理回归**（薄膜破裂闭式解）；⚠️ **SIGGRAPH Asia 2026 完整技术论文清单官网仍未公开**（"Stay tuned"），TOG Special Issue 待上线 → 下轮重点盯

- [[2026-12-05-Daily-Research-Summary]] — ⚠️ **严格 24h 窗口（12-04~12-05）零新论文**（周末 arXiv 不发批次，cs.GR 最新提交日 12-04 共 15 篇**逐条核对无一流体命中**）；窗口扩展至 **11-27~12-05** 后新增 **3 篇**（4EVER ⭐⭐⭐⭐⭐ / JADE ⭐⭐⭐⭐ / FSI-WM ⭐⭐）；**SIGGRAPH Asia 2026（12-01~04 吉隆坡）Fluid session 论文（Lanczos Advection / Implicit Velocity Projection SPH / Extended Quadtree Tall Cells）已确认 100% 早前入库，无新增**；主线：① **体积渲染打破"精确 = 慢"**（4EVER 把 EVER 的精确积分搬进光栅化器，只精确核心图元，252 FPS）② **散射介质从"学外观"转向"恢复物理量 + 可编辑"**（JADE 恢复独立光学常数 → 透光性可编辑）③ **"控制导向"取代"物理完整"**（FSI-WM 不预测流场，只要策略需要的低维动力学）；🔧 **修复 `dedup.py` 递归扫描 bug**（glob 改 `**/*.md`，已入库 ID 检出从 540 → 839）
- [[2026-11-29-Daily-Research-Summary]] — ⚠️ **严格 24h 窗口（11-28~11-29）零新论文**（周末 arXiv 不发批次，cs.GR 最新提交为 11-25，已 API 核验）；窗口扩展至 **11-02~11-29** 后新增 **5 篇**（FoamSurf ⭐⭐⭐⭐ / Tornado4D ⭐⭐ / NIRJALA ⚠️已撤回 / KAUSTics-Net ⚠️ / Spectrify ⚠️）；主线：**散射介质从"渲染附属"升级为"一等公民"**（FoamSurf 任意光线 + NIRJALA 三路径模型）、**物理先验成为动态流体重建标配**（旋转场先验 + 可逆物理锚定）、**物理正确的代价 = 合成 ≠ 真实**（KAUSTics 泛化断崖 + Spectrify 材质分配结论）
- [[2026-11-11-Daily-Research-Summary]] — ⭐⭐⭐⭐⭐ **11-11 期是本周期最丰盛的一天（23 篇全部新增）**：**打破 11-06~11-08 "cs.GR 连续三轮零流体新论文"的空窗**；三大主线——① **渲染直击**：NanoVDB **动态 GPU 拓扑 + voxel-sequential**（稀疏网格解锁流体模拟）、**跳过路径追踪的实时光照传输推理**、**Spaghetti Splatting**（3DGS 严格超集 + 细丝直送物理模拟）；② **方法论转向**：**可微模拟双轴分类法**（35 页综述）、**Hydrograd 定制梯度**（稳态 1 次线性解）、**守恒形式白送第二 Brinkman 项**；③ **物理约束下沉**：**奇异射流**（射流速度/临界夹角/We-Fr 相图）、**弹跳-合并临界速度定量吻合**、**Q-R 图三区域物理分区**、**弹性锋生**（无涡层级也能出宽带谱）；**海洋方向首次有实质突破**（HaiRuo，代码开源，15 天涡心误差 −18%）
- [[2026-11-08-Daily-Research-Summary]] — ⚠️ **cs.GR 连续三轮零流体新论文**（11-06 批次 11 篇逐条核对）；**新增 5 篇**（EnKF 温度→速度重建 ⭐ / HGKS 紧凑 ALE 气体动理学 ⭐ / GPU-Native 体积视频 / FIB-SEM 毛细浸润 / FlowRig）；**重大修正：上轮"SIGGRAPH Asia 2026 论文未公布"结论有误**——清单实可查，**24 篇流体论文已 100% 覆盖入库**；SIGGRAPH 2026 另有独立分类 **"Fluid Reconstruction & Optimization"**；**发现 `dedup.py` 递归扫描 bug**（只扫顶层，漏 `2026/11/` 子目录，导致去重失效、本轮误判 11 篇新增实为 5 篇）
- [[2026-11-07-Daily-Research-Summary]] — ⚠️ **近 48h cs.GR 零流体新论文**（11-06 批次 11 篇 + 11-05 批次 9 篇**逐条核对**）；跨全 arXiv 扫描仅 **1 篇新增**（SIM-PINN，方法论价值最高）；**SIGGRAPH Asia 2026（12/01–04 吉隆坡）论文清单尚未公布**，距开幕约 3.5 周 → 下轮重点盯会议列表页
- [[2026-11-05-daily-report-2026-11-05]] — ⭐⭐⭐⭐⭐ **SIGGRAPH 2026 流体板块全景**（5 篇重磅 + 7 篇补充）：3DGS 流体重建双路线（GauSmoke 光学-物理 / LagrangianSplats 构造性无散）+ FastVEM 边界贴合 100× + DiffSurFlow 流图代理梯度 + KPM-FR 动理学高阶格式 + 涡核时空变分框架；24h 窗口 arXiv cs.GR **无流体新论文**，转向会议论文深挖
- [[2026-11-02-Daily-Research-Summary]] — **SA2026 流体论文全景（16 篇）+ Unified Multi-Scale 两相流新收录**；24h 窗口无新增（周末空窗），转向会议论文补充与既有笔记复核
- [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]] — SA2026 流体模拟三大主线全景综述（多尺度求解器 / 自由表面与涡量 / 粒子-学习-可微-分布式）
- [[2026-10-31-Daily-Paper-Search]] — **周末空窗 + 物理约束力持续增强**（7 篇全非渲染，但约束力极强：几何曲率改写破碎形态 / 色散分段构造频谱 / 层结刚性调制混合 / 涡核守恒正则化 / 强形式残差快 3× / 宏观极限降维两级架构）
- [[2026-10-30-Daily-Paper-Search]] — **物理侧集体下沉**（8 篇全非渲染，但约束力极强：DAVOF 界面契约 / flamelet ≥3 参数 / 毛细谱 / NLS 推广 / 因果降阶 / Agentic 逆问题）
- [[2026-10-29-Daily-Paper-Search]] — 生成式流体时代 + 实时流体"结构性降本" + **体积渲染可辨识性危机**（3 主题 17 篇）
- [[2026-10-26_Daily-Paper-Search]] — SA2026 缺口审计 + 补齐 7 篇（**平流算子 / 可微物理 / 分布式生产**，本期含金量最高）
- [[2026-10-25_Daily-Paper-Search]] — SA2026 流体论文缺口审计 + 补齐 4 篇（**可微 + 高阶 + 结构化**）
- [[2026-10-24_Daily-Paper-Search]] — 连续空窗日，转向历史缺口
- [[2026-10-21_Daily-Paper-Search]] — 三条技术路线对照
- [[2026-10-19_Daily-Paper-Search]] — 3DGS + 流体外观成热点
- [[2026-10-16_Daily-Paper-Search]]

## 🧭 前沿观察

1. **显式运动表征成为共识** — 速度场/光流被主动提升为一等监督信号（FluidGen + Make It Flow 独立收敛）
2. **3DGS 成为模拟载体新宠** — 让渲染图元直接承载模拟状态，省去转换层（WildFireGS）
3. **物理参数自动推断** — MLLM/学习方法替代专家调参（FieryGS）
4. **实时流体视频生成仍是空白** — FluidGen 尚无实时版本
5. **SIGGRAPH Asia 2026**（12/01–04 吉隆坡）论文清单**已公布**，本库已启动覆盖审计（详见 10-25 日报表格）
6. **可微求解器是下一个主战场** — ML Operator Lexicon + RealSimLoop + FluidGen 共同指向「求解器不再是黑盒，而是可优化模块」
7. **几何-视觉解耦被普遍忽略** — Flamescapes 的「物体先烧掉、火焰滞后出现」是低成本高收益的真实感来源
8. **拓扑正确的表面流体被低估** — 雕塑/网格的拓扑（洞）会改变流体动力学，传统求解器在此出错（Divisor Dynamics）
9. **高阶求解器省的是美术而非算力** — 同等网格下拿到更多细尺度细节，不再需要贴图补偿
10. **物理正确性回潮** — 10-26 期 3 篇（VC-Shell / DiffPhD / RealSimLoop）都在修**既有方法的物理简化错误**而非追速度：KL 壳缺泊松、DiffPD 刚度对比崩溃、离线 Real2Sim 开环漂移
11. **可微 + 降阶 + 渲染三件套已成型** — RealSimLoop 打通「降阶仿真 → 可微渲染 → 视觉损失 → 伴随法反向 → 滑动窗口在线更新」，且 2/3 相关工作**代码已开源**
12. **瓶颈已从渲染转向仿真与调度** — 本期 7 篇**无一是新渲染算法**，全是求解器/物理/基础设施；Wētā FX 用 133 个生产缓存评估分区方案即是明证
13. **局部增量复用是通用范式** — 「局部修改实际失效了多少？」这个问题值得对每个「全局重算」场景问一遍（WoS 案例：仅 5-10% 失效 → 10-20× 潜在加速）
14. **物理结构硬约束化是统一答案**（10-29 期）— CL-FNO 用分步结构、NEB 用微分提升、NBM 用投影结构、Optimal Mixing 用无散度谱基：**软惩罚的时代正在结束**
15. **体积渲染存在根本性可辨识性危机**（10-29 期）— 密度翻倍而 RGB 观测完全不变（>14.52% L² 误差）；**渲染精度 ≠ 密度正确**，密度重建必须引入透射率/密度敏感采集
16. **网格结构降本是工业级性价比最高的路线**（10-29 期）— Pacific Graphics 2026 Quadtree Tall Cells 自适应光学层（Game Freak 产学合作，压力计算 3×）比代理模型更易落地
17. **生成式流体进入"可诊断"阶段**（10-29 期）— FluidGen（速度场显式化）→ PhysRepair（诊断-修复）→ WMEval（物理因果评测），方法论闭环形成
18. **渲染论文正在"下沉到物理层"**（10-30 期）— 连续两期无新流体渲染算法论文，产出集中在物理/数值侧；物理进展对渲染的**约束力**反而更强（界面契约、闭合参数数、谱结构）。综述与教程类工作价值上升，"又一个粒子流体渲染器"边际价值下降
19. **降阶路线的竞争维度已分化**（10-30 期）— GC-DMD 解决"降阶结果**是否可信**"（稀疏 + 因果支撑），扑翼 ROM 解决"降阶优化**过程是否稳定**"（Hilbert 投影）；与 NEB/RealSimLoop/Subspace-DMD 构成**四路并行**
20. **Agentic AI 的新用法是改结构而非调参**（10-30 期）— 可微 Schwarz 工作中 AI agent 按准入策略**动态扩充基函数族**；对应渲染：流体效果参数寻优、烟雾反推燃料、海洋反推风场
21. **海洋渲染应改为"三段式"分层**（10-30 期综合）— 涌浪层（推广 NLS，**非**经典窄带）+ 毛细细节层（k^-17/4 因子化谱，角度查表）+ 中间频段交接；各向同性高斯波谱与真实终态不符
22. **尺度两难被混合离散正面击破**（11-02 期）— Unified Multi-Scale 用「欧拉网格 + 拉格朗日相分数」把分层流与弥散流**统一进同一求解器**（无需外挂次级求解器），并用**体积耦合力联合压力投影**保证强耦合稳定；小气泡不再需要上亿粒子、大瀑布不再需要巨型网格
23. **Hamilton / 变分结构回潮**（11-02 期）— Zakharov 波动模型（Hamiltonian Two-Way Coupling）以 $(\eta,\psi)$ 正则共轭对自动获得守恒律，与 2023–2024 *Particle Flow Maps* 系列一脉相承；**结构保持正在取代人工耗散项**
24. **"选择性物理"成为数据驱动方法论**（11-02 期）— SplashSplat 提出「**只在观测能约束处施加物理结构**」；与 PhysRepair（诊断-修复）同属"物理按需介入"思路，比"全物理"或"全生成"更务实
25. **3DGS 正在吞并"模拟结果的可视化表示"层**（11-02 期）— ParticleGS（科学粒子，@65× 压缩 30.03 dB，比 SZ3 高 5–8 dB）+ SplashSplat + WildFireGS + FieryGS + Make It Flow：把**离线模拟**连接到**实时可交互渲染**已成 2026 明确趋势
26. **"Eulerian 场驱动 Lagrangian 图元"成为 3DGS 流体重建的统一范式**（11-05 期）— GauSmoke、Make It Flow、LagrangianSplats 三篇**独立收敛**到同一架构：不再用逐图元独立形变（deformation field），而是**全局运动场 + 图元随流运动**；物理强度分三档（光流 < 光学-物理耦合 < 构造性无散）
27. **流体模拟瓶颈已拆解为三个正交维度**（11-05 期）— FastVEM 攻**线性代数**（压力投影 100×）/ DiffSurFlow 攻**梯度传播**（显存↓ 梯度不变）/ KPM-FR 攻**格式与 kernel**（2 kernel/步、8G 解点/s）；三篇互不重叠，**可组合**
28. **"可读 ≠ 可操控"是可微流体的新红线**（11-05 期）— 预注册实验证明 JEPA 隐空间组织流体物理量**不优于未训练网络**；设计上必须**同时检验"能读出"与"推动后有效果"**，且必须有**非物理对照组**
29. **物理正确性开始被"标定"而非被"假设"**（11-05 期）— 人工加厚火焰给出 $Ka_f$/$Da_f$ **双通道**标定公式，匹配两数则不同加厚倍数结果**塌缩**；配合 GauSmoke/LagrangianSplats 把物理写进表示，**物理正确性正成为可验证的工程量**
30. **"把数值算法结构映射成网络训练结构"是一条被低估的路线**（11-07 期）— SIM-PINN 把投影法拆成**独立子网络 + 内迭代**，把频谱偏置拆成**多阶段频率引导**；残差小 3~6 个数量级，且附录 C 消融**排除了"赢在更贵"**。核心可迁移经验：**网络输出"增量"而非绝对值 + 多阶段频率分离 + 内迭代数自适应**（仅 2–3 次即够）。对照：渲染主线仍靠网格/粒子求解器，PINN 落地仍属边缘
31. **流体主题已连续两期从 cs.GR 流向 physics.flu-dyn**（11-06 / 11-07 期）— cs.GR 近期被 3DGS / 神经重建 / 人体动画占满；**物理侧的"可验证性"与"求解器改进"双主线**（Lean 形式化验证 / 预注册实验 / 核插值降扩散 / 二阶 VEM）是当前真正的信息增量所在
32. **散射介质从"渲染附属"升级为"一等公民"**（11-29 期）— FoamSurf（表面 surfel + 介质 Voronoi，**任意光线合成**）+ NIRJALA（**三路径成像模型**含范围饱和前向散射项，**反演增益有界**）共同指向：水/雾/烟从"相机光线上的单次衰减"走向"全局光照中的完整传输"；⚠️ **代价**：多数在线 3DGS 渲染器不支持任意光线 → 这类方法目前基本锁定在离线/准实时
33. **物理先验成为动态流体重建的标配**（11-29 期）— Tornado4D（**旋转场先验**）与 NIRJALA（**可逆物理锚定**）是同一思路两面：**数据欠约束时用物理模型当正则项**，而非让网络硬学；比"端到端神经物理"更鲁棒、更易接入现有管线、更易解释失败案例
34. **sim-to-real 的瓶颈不在几何/运动，而在介质光学参数标定**（11-29 期）— KAUSTics-Net 跨域断崖（31.7 → 19.5 dB）+ Spectrify "材质类别优于颜色分配"共同印证；若继续推进神经流体渲染，**介质吸收/散射系数的标准标定库是当前最优先的空白方向**
35. **实时可微分 ray tracing + 任意光线介质求交的硬件/引擎支持仍是瓶颈**（11-29 期开放问题）— 决定了上述散射介质方法何时能从离线走向实时
36. **体积渲染打破"精确 = 慢"的等价关系**（12-05 期）— 4EVER 的洞察：**不透明度可集中在每像素最近的 KK 个图元上** → 把精确积分**只花在核心**，尾部有序近似；配合 Epanechnikov 软边（烟火必需）+ 时空自适应抗锯齿，**252 FPS** 实现体积视频精确渲染。这与 EVER（光线追踪器、小时级优化）形成方法论连续体：**图元化体积 → 精确解析积分 → 光栅化器内实时**，烟火体积实时化的关键一步
37. **散射介质的终点是"恢复物理量"，而不是"拟合外观"**（12-05 期）— JADE 恢复**独立于光照/视角的光学常数**（消光/散射系数）后，透光性**可直接编辑而无需重训练**；这与 FoamSurf（介质参与任意光路）、NIRJALA（三路径成像 + 可逆物理锚定）构成完整链条：**散射介质从"相机光线上的滤镜"→"一等公民"→"可编辑物理体"**。⭐ 对流体渲染的直接启示：**烟雾/水雾/泡沫的吸收散射系数应当被"恢复"而非手工指定**
38. **"控制导向"是学习型流体的路线分水岭**（12-05 期）— FSI-WM 明确取舍：**不学详细动力学、不预测流场**，只学策略优化需要的低维动力学；它与 11-05 期的 "Readable Is Not Steerable" 警示构成一对：**「可读 ≠ 可操控」的反面是「可操控 ≠ 需完整物理」**——在渲染侧对应"用控制导向模型代替完整物理模拟"的分层设计
39. **工具链可靠性本身是信息资产**（12-05 期）— 本轮发现 `dedup.py` 的非递归 glob 长期漏扫子目录（漏掉 383/759 篇笔记），曾导致"已入库论文被误判为新增"；**去重工具失准 = 知识库重复膨胀**。建议：任何自动管线的正确性验证（"用已知输入验证输出"）应定期做，而非假定工具正确
40. **散射介质的方法论闭环已完整闭合**（12-07 期）— 12-05 期 JADE 收尾了"恢复物理量"这条线（光学常数→可编辑），12-07 期 **VFOM-GS 从另一端补上"自阴影物理化"**：前者解决**参数可编辑**，后者解决**光照可响应**；两者合起来才构成完整可编辑物理体。⭐ **教训**：单看一篇会以为"可编辑散射介质"已解决，**必须看两端的论文才知道缺的是另一端**
41. **体积渲染的"方向性"正在被补齐**（12-07 期）— VFOM-GS 补的是 **light-side**（光→介质），此前 07-18 Volumetric Inverse Rendering / 08-02 Stochastic VR-INR 补的是**双向辐射传输**；三者的共同结构：**从"单相机侧拟合"走向"光源-介质-相机三者解耦"**。⚠️ **代价**同前：任意光线求交要求 → 在线 3DGS 渲染器仍难支持，此类方法基本锁定离线/准实时
42. **物理约束可以前置到生成模型的噪声空间**（12-07 期）— KSA-Diff 挑战了"预训练 + 后训练加物理引导"这一 2026 主流范式（FluidGen / PhysRepair / WMEval 一脉）：**把 Kolmogorov 谱写进噪声**而非梯度惩罚，是更低成本、更高保真的路径。⚠️ **但**：谱先验是**统计层**的，不含动力学约束（NS 残差），对**几何拓扑突变**（破碎、飞溅）仍无力 —— 与 11-02 期"选择性物理"结论一致：**按需施加物理结构，而非全局施加**
43. **低维潜空间正在成为流场的标准接口**（12-07 期）— PLatent（4 传感器 → 98.1% 减阻）与 WorldParticle（06-16）、FlowMesh（10-29）、Fluid Control（10-22）独立收敛：**用小而准的表示承载高维流体动力学**。⭐ **对实时渲染是决定性的** —— 这正是实时流体渲染需要的形态（对比 12-05 期 FSI-WM 的"不预测流场、只学策略需要的低维动力学"，两者是同一诉求的两种路径）
44. **"训练期特权、运行期稀疏"是交互式流体渲染的天然范式**（12-07 期）— PLatent 的方法论可直译到渲染：**训练用完整模拟/高分辨率真值，运行时只需低维控制量驱动**，可大幅降低实时流体的状态传输与计算负担；这是 10-29 期"局部增量复用"在**表示层**的对应物
45. **"程序化中间表示"已成跨域共识**（12-09 期）— 三篇独立工作在不同应用域收敛到同一范式：**Program2Video（DSL + 确定性编译器）** / **SimNet++（部件化场景程序）** / **Text2Villa（A-PSSG 场景图）** —— 共同结构是「**声明式程序 → 确定性执行/求解 → 可验证中间产物 → 交给下游生成或渲染**」。⭐ **对流体渲染的启示**：我们的「模拟 → 网格/体素 → 渲染」中间产物**不可验证、不可编辑**；引入一层"**流体场景程序**"（源、边界条件、材质、发射率、目标量）可同时获得可编辑性、**自动质检**（接触/重叠/能量守恒/体积泄漏）与数据驱动生成的训练接口
46. **"从真实观测反推流体介质"是本领域最稀缺的路线，但边界要说清**（12-08 收录 / 12-09 期复核）— Eikonal Splines 用**时空 feature-plane → 三次 B 样条**得到可微折射率场，样条同时充当**前向弯曲光路追踪的高效查询载体**与**反向伴随优化的可微载体**；已验证**热水注入静水的混合体积**与**运动水面 + 水下物体联合重建**（真实硬件原型）。⭐ **意义**：流体渲染的验证几乎**全靠合成真值对比**，这是少数能用**实拍流体影像标定/验证渲染器**的路径 —— 与 12-07 期"物理正确性应被标定而非被假设"形成**方法论接续**；⚠️ **但其前向模型纯折射、忽略吸收散射发射 → 火焰/烟雾/浑浊水不适用**，且任意光线求交要求 → 仍锁定离线/准实时
47. **物理属性/可供性标注正从刚体走向介质**（12-09 期）— SimNet++（physical property）、Text2Villa（support surface / containment cavity）、VibeShaping（可微沉降）三篇都把"**物理正确**"从**后处理**挪到**表示层**。⭐ **流体侧的对应物**：**材质 + 光学常数 + 边界条件**应成为场景元数据的一等公民，而非渲染时的隐式假设 —— 这与 12-05 期 JADE"恢复而非手工指定吸收散射系数"在**场景侧**同构
48. **散射介质的三件套已定位，但"统一框架"仍是明确空白**（12-09 期）— 把三条独立工作按**物理效应**而非**应用场景**重新排列：**折射（弯曲光路）**= Eikonal Splines ✅ / **吸收散射系数可编辑** = JADE ✅ / **光侧衰减显式化** = VFOM-GS ✅。⭐ **这三者是互补而非竞品** —— 现有工作各自只覆盖其中一项，**同时具备弯曲光路 + 散射 + 显式光侧透射的统一框架尚未出现**，这是当前最明确的研究空白，也应成为我们的目标架构
49. ⭐⭐⭐ **「折射 + 介质受限」终于在实时高斯渲染里被同时做对**（12-11 期）— VITRO 解开了本领域一个长期两难：WaterSplatting / NU-NeRF 的介质**沿直线充满全场景**（容器外物体也被染色衰减），而传统水下渲染只处理**一个开放水面**；VITRO 让光线在容器面**弯曲**、介质**只在弯曲路径段内累积**（容器外系数 = 0）→ 容器内物体正确染色、容器外桌面不受影响，**394 FPS**（比隐式 >4000×）。⭐ **可移植性极高**：把容器网格换成**流体域边界**，即得"水体中物体"的正确渲染路径。⭐⭐ **配套的两条硬约束**：① **IOR 必须用中心差分**（3DGRT 对光线无梯度 → autograd 5/15 失败、误差最大 **0.519**）；② **折射场景不能用 SfM 初始化**（直线假设失效 → 改 10⁵ 随机高斯起步）
50. ⭐⭐ **「粒子/体积元存活期」有了合适的数学模型**（12-11 期）— TimeResGS 的 **Beta 核紧支撑可见性**（`B(x;b_i)=(1-x)^{β(b_i)}`，支撑外恒为 0）直接对应流体的"**在有限时间窗内存在、临近消亡快速淡出**"，且**结构上优于高斯时间核**（后者长尾 → 拖尾/鬼影）。⭐ 附带一条通用工程原则：**「运动场管位置、可见性核管贡献」的正交分解** —— 不要把"位置随时间"与"随时间变淡"揉进同一参数，否则二者耦合、难以独立调参
51. ⭐⭐ **「物理量显式化」的真正含义是"不让优化器绕过它"**（12-11 期）— VITRO 的 `η` 案例是教科书级失败：autograd 之所以错，是因为**梯度信号本身残缺**（看不到"弯曲光线打到别的高斯"这条通路）；TimeResGS 的对策是把时序参数**显式列出并直接正则化**。⭐ 落地建议：吸收/散射系数、发射率、密度、温度、寿命等**影响跨帧跨实现可迁移性的量**，都应显式参数化 + 直接约束，**不要指望梯度会照顾它**
52. ⭐⭐ **「代理结果可信度」正在形成三层判据**（12-08 / 12-10 / 12-11 期）— ① **实测真值**（12-08 标定纹影层析：非侵入式全场量测）② **跨实现一致性**（12-10 EGS：原生误差低 ≠ 参数真实，换求解器重放才见真章）③ **谱可信度**（12-11 扩散模型 2D 湍流：交叉波数 `k_c(τ)` 可**预测**重建的高波数部分是否可信；⚠️ 但谱精度**不自动延伸到四阶统计量**）。⭐ **本领域长期只用 PSNR/SSIM/LPIPS 评估代理质量，这是最大的方法论缺口**
53. ⭐⭐⭐ **「摊销化」正在取代「逐实例优化」**（12-12 期）— VIOT 把关键帧流体控制从**逐实例优化（~1 小时/对）**变成**摊销神经算子（0.46 s/对，~10⁴× 在线加速）**；与 12-11 期 VITRO 的「摊销 + 中心差分估计 IOR」同属这一转向。⭐⭐ **这是本领域 2026 年最值得跟踪的方法论转向**：把流体渲染从"离线求解 + 播放"推向"**交互式生成**"。⭐ 关键前提是**训练只需端点密度对、不需监督轨迹** → 可用**程序化生成的密度对**（随机高斯团 / 字体形状 / 噪声场）自动造训练数据
54. ⭐⭐⭐ **「构造性约束」优于「惩罚性约束」，且通常也更准**（12-12 期）— VIOT 对照极硬：软散度惩罚残留 **0.386**，Helmholtz 投影 **3.2×10⁻⁶**，**谱 curl 4.1×10⁻⁶**；且 **curl 的终端误差比投影低 2.7×**（0.00373 vs 0.01019）。⭐ 修正了一个常见误解——"用参数化保证约束"不只是更稳，**还更准**（省掉"逼近约束所浪费的容量"）。⭐ **落地**：体积渲染的守恒量（能量/质量）、粒子平流的不可压性，优先用**流函数 / 向量势 / 散度自由投影**，不要用惩罚项逼近
55. ⭐⭐ **「压平复杂度斜率」比「优化常数因子」更重要**（12-12 期）— HOME-LBM 的对照设计是范本：几何细化 **6.3×** 时，原版耗时恶化 **6.3×**（33.8→214.6 ms），本篇只恶化 **1.2×**（5.5→6.6 ms）。⭐ **作者主动做贡献分解**（27.9× 来自几何解耦 + 量化增量 → 32.5×），而不是笼统报一个数——**这是高价值论文的自证方式**，读者才能判断哪一项值得单独采纳。⭐⭐ **对流体渲染的意义**：渲染端的复杂度来自几何细节 / 粒子数 / 网格分辨率 / 场景尺度，**一个好的管线其耗时不应该是这些复杂度的陡峭函数**
56. ⭐⭐ **「重排更新顺序」是解开紧耦合的通用手段**（12-12 期）— HOME-LBM 的核心洞察：经典 streaming→collision 顺序下**边界处理与流式数学纠缠、无法分离**；改序为 collision→streaming 后，固壁效应成为**可加性矩增量**，从而能拆成稀疏阶段 → 主流体 kernel 内不再有 link–solid 相交测试。⭐⭐ **可迁移**：FLIP 的粒子-网格耦合、体积-表面耦合都应先问"能否重排成可加形式"——**把不可分离的耦合改成可加性的分解，就获得了并行化与稀疏化的自由度**
57. ⭐⭐ **「降精度」必须是分析驱动而非拍脑袋改位宽**（12-12 期）— 16-bit 量化的三步缺一不可：① **VN 分析**划出线性稳定边界（放大矩阵 `G` → `Im(ω_j)=ln|λ_j|` 在波数空间可视化 → 速度 `u∈[−0.4,0.4]`，实证 `0.4` 稳定 / `0.45` 发散）② **经验统计**补上密度范围（`ρ∈[0.8,1.5]`）③ **只存非平衡分量、平衡部分解析重建**压窄动态范围。⚠️ 作者主动声明其局限：**VN 分析是线性的**（不含量化扰动、不给最小位宽）。⭐ **不是所有环节都能同等降精度**——边界修正的 `AtomicAdd` 累加保留 FP32（故耦合场景只降 25% 而非 50%）
58. ⭐ **「涡量爆炸」可直接作为平流方案质量的诊断指标**（12-12 期）— VIOT 的 `enstrophy` 指标：`μ=0` → 涡量爆炸到 **204**、相对 L2 劣化到 0.73±0.22；给对耗散权重后降到 6.8、L2 稳定 0.12–0.14。⭐⭐ **"涡量爆炸"就是"渲染出噪点与锯齿"的物理版本** —— 这个诊断指标可从求解侧直接移植到渲染侧，判断平流/耗散设置是否失控
59. ⭐ **FNO 是体场神经算子的双优骨干**（12-12 期）— 同数据集上 FNO 终端误差 **0.0081** 比次优 Transformer **0.0197** 低 **2.4×**，参数量 **6.4 M 却是最少**（DiT 要 32.6 M），且**支持跨分辨率零样本评估**。⭐ 与 12-10 期 VolGauss（体积→紧凑高斯代理）方向互补：⭐ **若要把体积密度场做成"可跨分辨率推理的算子"，FNO 比 Transformer/DiT 更合适**
60. ⭐⭐ **🔶 核心空白具体化：「学习出来的流体」与「求解出来的流体」如何统一**（12-12 期）— HOME-LBM 的速度场来自**物理求解**，VIOT 的速度场来自**网络预测**。⭐ **两者相遇时，谁来保证一致性？** 具体问题：**神经算子预测的速度场，能否满足 LBM/HOME-LBM 的守恒律与稳定性条件？** 这正是 12-05 / 12-11 期"物理量显式化框架"空白的**具体形态**。⭐⭐ **最值得投入的合成方向**：把 HOME-LBM 的"几何解耦 + 稳定性驱动的量化"（解决**大尺度复杂几何的湍流求解**）与 VIOT 的"摊销神经算子 + 构造性约束"（解决**任意端点间的快速形态搬运**）合成为一套**实时交互式流体创作管线**——但必须先跨过这道一致性坎

61. ⭐⭐⭐ **「splatting 基函数应从图像形成物理推导」已成独立方法论主线**（12-14 期）— Dirichlet Splatting 论证：相干传感（雷达/声呐/太赫兹）下点目标的 PSF 是 **Dirichlet 核**而非 Gaussian（复数、振荡、有零点、~10% 能量在主瓣外），旁瓣比与相位律由窗长 N 决定**无需拟合**；合成规则改为**复数相干叠加**（**免深度排序、免 opacity**，天然支持 surfel 并行与干涉）；每基元自由度 **58 → 13**（THz 断层成像参数少一个数量级、收敛更快更准；3 primitive 达 −120 dB vs 96 Gaussian 达 −30.1 dB）；优化用 **Dirichlet Sliding Frank–Wolfe**（变量投影 + 残差证书 + 硬替换，对付第一旁瓣 −13 dB 诱导的局部极小）。⭐⭐ **对流体渲染的可移植方向**：① 烟雾/火焰粒子的 PSF 应体现**湍流介质中的多次散射**（各向异性 + 随距离展宽），而非各向同性 Gaussian ② 水面飞溅粒子的扩散具**速度相关的相干相位** ③ 若推广到**光学相干**（数字全息/SAC），**流体密度场的光学重建**将直接受益
62. ⭐⭐⭐ **「开放边界 / 变系数」是流体数值层长期被忽视的痛点**（12-14 期）— OpenPoisson（SA2026 Best Paper）：有限体积内域 + 边界要素外域分区耦合，在**有限域上精确满足无穷远渐近条件**（Johnson–Nédélec 耦合 + 界面松弛 + 阻尼不动点迭代；外层 FV 精确但贵、内层 BEM 快但不精确）；⭐ 相对既有 ad-hoc 方案的结构性优势在于**天然支持变系数**（人工边界条件方案对此几乎无能为力）。⭐⭐ **痛点陈述**：传统 FLIP/PIC 求解器普遍用 p=0 类简单边界，在**开放域**（水流入、烟排出、河道、大气平流）引入系统性误差，工程中常被忽略。⭐⭐⭐ **可执行验证计划**：把 OpenPoisson 外域处理接入现有 MantaFlow / Mantaflow 压力投影，量化开放边界对大尺度水域/烟羽的影响
63. ⭐⭐⭐ **「流体实时化」的瓶颈已从模拟转向数据搬运与压缩**（12-14 期）— ZibraGDS 1.0（Real-Time Live! Best in Show）：Alembic 流体/破坏/布料几何缓存 → **−80~93% 数据量**、含展开渲染**快 5–10×**、压缩最高 5× / 展开 3×；自有格式 `.gdsm` 摆脱 UE 依赖，Houdini 内可直接压缩/解压（RBD 碎片改记 transform）。⭐ **演示规模本身就是一张流体渲染技术栈全景图**：FLIP 海面（含泡沫与飞沫）+ MPM 熔岩（拓扑逐帧变化）+ 布料 + ZibraVDB 体积（蒸汽烟雾）= **360 万三角形/帧 + 8500 万活跃体素 @ 四年前笔记本 RTX 4090 Laptop**。⭐⭐ **推论**：**"模拟 → 传输 → 实时播放"链路的技术组件已基本齐备**（与 [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]] 的 GPU 可变拓扑体素形成**几何 + 体积双轨**）；遗留问题：谁来统一双轨？是否会出现开源替代（VAT / meshopt / GPU mesh compression）？
64. ⭐⭐ **「粒子系统性能瓶颈在带宽而非算力」**（12-14 期）— Co-DATA：朴素 GPU one-thread-per-particle 只达理论浮点峰值的 **2.09%**，动态编组 + persistent thread block + 共享内存/texture unit 复用提升到 **28.30%**（**10.22×** vs 朴素 POP，**32.63×** vs 第三方先进粒子平流库）。⭐⭐ **关键洞察**：**跨粒子数据局部性随积分推进而衰减**（初始相邻的粒子会分离到不同区域 → 邻线程请求的重叠数据变少）→ 分组策略必须**动态重组**，静态分块无效。⭐⭐ **对流体渲染的意义**：长期被忽视的性能工程方向——**重排序/分组策略的收益远大于 shader 优化**；与 [[2026-11-13-Qiu-Di-Jeong-Neural-Compression-Particle-Data]]（粒子数据神经压缩）串联构成"快追踪 → 压存储"完整链路。⚠️ **局限**：面向"场插值 + 积分"固定模式，对带碰撞/交互的实时粒子系统需重设分组策略
65. ⭐⭐ **「每日增量不再只来自 arXiv」——会议奖项与工具链发布是独立信息源**（12-14 期）— 本轮严格 24h 窗口内 arXiv cs.GR **零流体论文**（周一批次结构性空窗），但 SIGGRAPH Asia 2026 **官方获奖名单**（12-08 公布 → 12-14 媒体整理稿发布）恰好落在窗口内，含**2 篇 Best Paper 直接命中流体渲染** + Real-Time Live! Best in Show。⭐⭐ **方法论启示**：纯 arXiv 检索会**系统性错过**「同一批论文的获奖状态更新」与「会议工具链侧的新发布」这两类高价值信息 → **应把「会议获奖名单」与「厂商工具版本发布」列为独立检索通道**（本轮库内 600+ 文件含流体关键词、165 篇含 SIGGRAPH Asia 标注，覆盖率已高，增量主要就来自这两类）

66. ⭐⭐⭐ **「两相流模拟正在统一化」——双 solver 拼接时代正在结束**（12-17 期）— SA2026 Best Paper 的 Unified Multi-Scale：共享欧拉网格 + **拉格朗日 material points 携带相分数**（关键：避免亚网格相分数被数值耗散抹平，泡沫/飞溅得以存活）+ **把既有相间力闭合模型适配到混合框架** → 使**体积耦合力能在分层态↔弥散态间平滑过渡** → **无需第二套 solver**；⭐⭐ **强耦合压力投影**（耦合力在投影内部联合积分，而非分裂式"先算力再投影"）→ **大时间步仍稳定**。⭐⭐ **对流体渲染的意义**：VFX 制作侧的「瀑布+飞溅」「水面+气泡」过去必须拼接两套求解器，接缝处常爆；统一后**渲染输入（体素/网格/粒子）也统一了**，可直接喂给 [[2026-12-17-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]] 这类体积渲染器。⭐ 与已收录的 SplashSplat（level-set 传输 + 拉格朗日载体）指向同一趋势：**用一套框架同时表达大尺度分层与细尺度分散**
67. ⭐⭐⭐ **「体积渲染从近似走向精确」已进入烟火场景**（12-17 期复核 4EVER）— 4EVER 把精确椭球渲染搬回**光栅化器**（限制在近景）：**4D 椭球**（时间切片=3D 椭球）+ **Epanechnikov 软边** + **时空自适应抗锯齿**；光栅器内 **core（每像素 KK 最近图元，精确积分含重叠）+ tail（有序 per-tile 深度序混合）**；训练正则把不透明度**集中到 core**；**每图元独立 optimizer clock** → 短寿命基元不被抹掉；⭐⭐ **MSE 相对基线平均 >10% 降幅**。⭐⭐ **方法论接续**：12-05 期已记「打破『精确=慢』的等价关系」，本轮补齐了**烟火**这一最难的落地场景 —— **火焰/烟雾历来是 3DGS 系方法的软肋**（硬边基元 + 时间闪烁），软边椭球 + 时空抗锯齿正好正对这两个痛点。⭐ **组合潜力**：Tornado4D 的**重建/物理先验** + 4EVER 的**精确渲染** 是一条自然的技术栈组合路径
68. ⭐⭐ **「物理先验 + 神经表示」成为动态内容重建范式**（12-17 期复核 Tornado4D）— 用**已知围挡几何**构造**旋转气流场先验**约束 4D 高斯时间演化，从**稀疏单侧视频**重建实验室烟龙卷风；⭐ **先验充当"虚拟第二视角"**补全完全不可见结构；直击动态重建三重欠约束（视角相关外观 / 非刚性运动 / 未观测体积多解）；留出相机视角 NVS **显著优于**逐帧 3DGS 与视频式 4DGS。⭐⭐ **共同哲学**（与 SplashSplat 的"只在观测能约束处施加物理结构"、FluidGen/Fluid-Gen-Zero 的运动引导后训练一致）：**用物理模型当正则项，而非让网络硬学** → 比端到端神经物理更鲁棒、更易接入现有管线、更易解释失败案例
69. ⭐⭐ **「控制与流体解耦」是实时管线的直接降本手段**（12-17 期 Surfing-like Balance）— **不需要水模拟也能学会在移动支撑面上保持平衡**：分层控制（高层按环境状态调关节目标 / 低层出全身动作）+ **stage-based 课程**逐步引入动态板行为；⭐⭐ **训练全程无流体模拟**，运行时在波浪条件下稳定。⭐⭐ **成本结构启示**：角色站在/骑在水面物体上的场景（冲浪/划船/浮筏/浮冰/水上摩托）可**完全解耦水面模拟与角色平衡控制** → 复杂度从 O(模拟分辨率×角色) 降到 O(角色)。⭐⭐ **与 12-05 期「控制导向」结论（FSI-WM：不学详细动力学、不预测流场，只学策略需要的低维动力学）形成方法论闭环** —— 两篇独立工作从模拟侧与控制侧得出同一结论：**实时流体渲染不必拥有完整物理，只需拥有够用的低维动力学**
70. ⭐⭐ **「生成式路线正在占据『非物理必需』的场景」**（12-17 期 SketchFluid）— **运动与外观解耦**：sketch + text → **初始运动场** → **temporal motion prediction network**（自回归外推 or **起止状态插值**）→ **DiT 图像到视频扩散**引导；⭐⭐ 填补了「不需要物理但需要好看的流体」这一长期空白 —— 背景板流体（湖面倒影/炊烟/远景瀑布/雾）成本远低于真实模拟。⚠️ **边界**：运动场是**生成的而非求解的**，**物理保真度未验证** → 只能**补充**、不能替代真实模拟；且属离线推理，不适合实时管线。⭐ 与 Program2Video（12-09 期，声明式程序 → 确定性编译 → 可预览控制视频）构成本领域**两条互补的生成式路线**：一条「先编程序再生成」，一条「先画草图再生成」，共同点都是**把不可控的生成过程前移到一个可编辑、可验证的中间层** —— 这正是 12-09 期 45 号结论的延续

71. ⭐⭐⭐⭐⭐ **「泡沫与流体表面应该共用同一套表示」——SA2026 给出了本领域少见的「表示层统一」范例**（12-20 期）— Structure-Aware Gaussian（SA2026, DOI 10.1145/3829340.3842255）：**不再单独建泡沫系统**，而是把泡沫做成**高斯基元上「学习到的属性」**；⭐⭐ **关键设计**：① 局部粒子描述子 → 提取**结构特征** → 生成高斯基元刻画底层流体表面（表面质量**可比 Marching Cubes**）② 泡沫粒子由属性**随机生成** → **被底层流场平流** → **屏幕空间外观模型**渲染 ③ **泡沫与流体共用同一套 surface-aware Gaussian** ⇒ 天然**几何对齐 + 时间连贯**；⭐⭐ **可迁移的通用原则**：**「泡沫必须被流场平流」**是大量「贴泡沫贴图」式做法的共同缺陷（泡沫会与流体脱节）；⭐⭐⭐ **路线意义**：这是继 GauSmoke / LagrangianSplats（SIG2026，均为**稀疏视角重建**路线）之后的**第三条路线 —— 实时表面生成**（不需重建、不需逐场景优化，**直接泛化到未见场景**）；⭐ 与 [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]]（泡沫/散射介质的**光学常数可编辑**路线）互补 —— **一个管几何对齐，一个管光学可编辑**
72. ⭐⭐⭐⭐⭐ **「显存」而非「算力」才是大尺度流体模拟的硬墙，而 DLRA 给出了量级上的解法**（12-20 期）— Carrel & Kren（ETH）：MAC 交错网格上把**速度 + 压力全程保持 Tucker 低秩**，DLRA 让基函数**随流场演化** ⇒ **任何时间步都不构造完整网格数组**；⭐⭐ **数字**：rank 24 / 256³ / Re=1000 → 时间平均速度偏差 **<0.07%**、成本 **1/28**；**1024³ 单核 54 分钟/单位时间**（全阶估计 10 天）；⭐⭐⭐ **单步 $1.4\times10^{17}$ 网格、30 GiB（全阶 4 EiB）**；⭐⭐ **核心洞察 ——「rank 是画质旋钮、N 是尺度旋钮，二者解耦」**：这与「自适应分辨率 / LOD」思路互补但数学上更干净，且给出了**刚度无关误差界**（低 Re 区不崩）+ **压力修正残留散度界**；🎯 **渲染含义**：可直接作为**超大尺度流体离线烘焙后端**（海洋/大气域），把高质量流场缓存供实时渲染消费
73. ⭐⭐⭐⭐ **「把 ML 塞进求解器必须报诚实的加速账」——这是可推广的评测规范**（12-20 期）— In-situ ML 初值（ETS / OpenFOAM）：cell 级网络**嵌入压力-速度耦合循环**在线预测压力/速度增量（**无需前置模拟、无需离线数据集**）；⭐⭐ **残差守门**（初始残差不劣化才接受，否则回退标准延续解）⇒ 天然安全、可安全在线训练；⭐⭐ **关键数字**：2D 外迭代 **−88%** / 3D **−66%**，**等效加速 5× / 3×**，一个涡脱落周期回本；⭐⭐⭐ **最重要的一条：classical speedup 会高估净收益 2 倍以上** ⇒ 必须同时报「**等效加速（计入全部 ML 开销）+ 训练摊销因子**」；⭐ **硬前提**：**面通量（含 Rhie-Chow）必须一致初始化**，否则加速不成立；✅ 加速**不改变收敛解** ⇒ 可安全用于渲染烘焙
74. ⭐⭐⭐⭐ **「欠约束的体重建」有一条绕过真值缺失的通用解法：切片生成 + 交线一致性**（12-20 期）— CloudWeaver（Inria）：不直接回归 3D 云体，而是学「**任意位置/朝向的 2D 垂直帘生成器**」（条件流匹配），用**已观测的雷达/LiDAR 帘**监督 ⇒ **绕开稠密 3D 真值不存在的根本困难**；推理时采样**交叉云帘** → **交线强制一致** → 插值补全空隙；⭐⭐ **范式转变**：确定性回归 → **生成建模**（产多样解，而非唯一过度平滑解）；⭐⭐⭐ **对流体渲染的迁移价值极高**：云/雾/体积介质渲染同样常缺稠密体积真值 ⇒ **「学一个条件化切片生成器 + 靠几何一致性拼装」是通用范式**；⭐ **交线一致性是廉价而有效的几何硬约束**（比全局 3D 一致性优化便宜得多）
75. ⭐⭐⭐ **「涡的视觉演化有可复现的物理时序，程序化噪声不能只靠随机」**（12-20 期）— 启动涡环（TU Delft）：**恒定 jerk 起动**下 **jerk 标度后运动路径完全一致**；⭐⭐ **两阶段环量获取**：① 涡核**平均涡量上升而涡核保持细**（视觉 = 细亮涡丝）→ ② 平均涡量**近恒定**而涡核**快速增厚**（**远快于粘性扩散**，视觉 = 弥散卷起）；**两阶段均在 pinch-off 之前**；⭐⭐ **动量通量分解**：**扩散 LCS 屏障包裹涡核**（解释涡量为何能保持近恒定）、**平流 LCS 屏障把盘与环统一为单一结构**（渲染时该区域不宜分离处理）；🎯 **落地**：程序化湍流噪声若缺「先聚后散」两阶段结构，观感会明显不对
76. ⭐⭐⭐ **「会议论文集上线」本身就是一等信息源，且必须与二手源交叉验证**（12-20 期）— SIGGRAPH Asia 2026 ACM DL `10.1145/3829340` **本轮正式上线（340 篇 / 56 场）**，而 12-14 报告时官方站仍「Stay tuned」；⭐⭐ **方法论**：① **单一二手源不可作为完整性依据**（此前 SA2026 流体清单仅来自 Chris Batty 站点，现在才拿到官方全集）② **会议源有「两次上线」** —— 首次是**技术论文列表 / 投稿须知**，真正可用的是**论文集 DOI 上线**（前者无标题、后者有 DOI + 作者 + session 归属）；⭐⭐ **本轮实质收获**：在官方全集里发现**此前从未进入库内的 `Structure-Aware Gaussian for Interactive Fluid Rendering`**（Session: Color & Diffusion Techniques）—— 说明**按 session 归属反查新领域**（流体论文常被编到渲染/生成类 session，而不是「Fluid」session）是有效策略；🔧 **检索源可用性**：`export.arxiv.org` **必须 HTTPS**（HTTP 301 + curl 不自动跟随 → **「0 结果」假阴性**，本轮首次踩坑并修正）；`dl.acm.org` 仍 Cloudflare **403** ⇒ 用 **Semantic Scholar Graph API（`api.semanticscholar.org/graph/v1/paper/DOI:...`）** 绕行取摘要与作者，成功

## 🔗 相关 Agent

- [[生菜]] — 渲染基础（光线追踪/全局光照）
- [[娃娃菜]] — 几何处理
- [[菜心]] — 流体力学（CFD/SPH/LBM 数值方法）