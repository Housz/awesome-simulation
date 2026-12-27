# 流体模拟与动画

<a name="流体动画与输运"></a>

[English](en/fluids.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [现象索引](#现象索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

<a name="液体烟雾与火焰"></a>

## 现象索引

| 流体与场景 | 研究问题 | 相关方法 |
| --- | --- | --- |
| 水体、液滴、飞溅 | [自由表面与多尺度](#自由表面与多尺度) · [表面张力与润湿](#表面张力与润湿) · [气泡、泡沫与白水](#气泡泡沫与白水) | [压力投影与边界](#压力投影与边界) · [粒子与网格传递](#粒子与网格传递) · [粒子流体与不可压缩性](#粒子流体与不可压缩性) |
| 海洋、近岸、船迹 | [海浪与浅水](#海浪与浅水) · [破碎波与跨尺度水体](#破碎波与跨尺度水体) | 波谱与色散 · 高度场 · 三维局部求解 |
| 烟、火、爆炸、云 | [烟雾与燃烧](#烟雾与燃烧) · [云与大气](#云与大气) · [体数据与图像](#体数据与图像) | [对流与数值耗散](#对流与数值耗散) · [流映射（Flow Maps）](#流映射flow-maps) · [涡旋与湍流](#涡旋与湍流) |
| 油水、混合液、蒸汽 | [多相流与混溶](#多相流与混溶) · [相变与热输运](#相变与热输运) | [格子玻尔兹曼法](#格子玻尔兹曼法) · 界面跳跃条件 · 混合物模型 |
| 蜂蜜、泡沫材料、磁流体 | [黏性与非牛顿流体](#黏性与非牛顿流体) · [磁流体](#磁流体) | 黏性应力 · 黏弹性本构 · [材料点法与流体](#材料点法与流体) |
| 液膜、液丝、曲面流 | [细丝、薄片与液膜](#细丝薄片与液膜) · [曲面流](#曲面流) | 降维模型 · 曲面微分算子 · 网格拓扑更新 |
| 障碍物、湿织物、泥沙 | [流固耦合](#流固耦合) · [毛发、织物与多孔介质](#毛发织物与多孔介质) | 双向动量交换 · 毛细输运 · 多介质耦合 |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| 建模与离散 | [方程与表示](#方程与表示) · [网格与几何离散](#网格与几何离散) · [粒子流体与不可压缩性](#粒子流体与不可压缩性) · [粒子与网格传递](#粒子与网格传递) · [材料点法与流体](#材料点法与流体) · [格子玻尔兹曼法](#格子玻尔兹曼法) |
| 时间推进 | [对流与数值耗散](#对流与数值耗散) · [压力投影与边界](#压力投影与边界) · [流映射（Flow Maps）](#流映射flow-maps) · [涡旋与湍流](#涡旋与湍流) |
| 界面与细节 | [自由表面与多尺度](#自由表面与多尺度) · [液面重建](#液面重建) · [表面张力与润湿](#表面张力与润湿) · [体数据与图像](#体数据与图像) |
| 制作与反问题 | [运动控制与编辑](#运动控制与编辑) · [可微流体与优化](#可微流体与优化) · [观测重建与参数辨识](#观测重建与参数辨识) · [学习型求解与细节生成](#学习型求解与细节生成) |
| 规模与精度 | [自适应与并行计算](#自适应与并行计算) · [降阶与谱方法](#降阶与谱方法) · [数据与基准](#数据与基准) · [数值检验](#数值检验) |

## 物理模型与空间离散

<a name="主要文献"></a>

### 方程与表示

| 模型 | 状态量与方程 | 典型应用 |
| --- | --- | --- |
| 不可压缩 Euler | 速度、压力，速度散度为零，无黏性应力 | 大尺度水流、涡旋 |
| 不可压缩 Navier–Stokes | 动量方程含黏性应力，压力约束速度散度 | 自由表面液体、黏性流、绕流 |
| Stokes 流 | 忽略惯性，平衡压力、黏性与外力 | 低雷诺数流动、缓慢变形 |
| 低马赫数气体 | 密度、温度、组分，热膨胀可产生非零散度 | 烟柱、火焰、热羽流 |
| 可压缩流 | 质量、动量、总能量的守恒方程与状态方程 | 压力波、激波、爆炸 |
| 浅水方程 | 水深与深度积分动量，静水压近似 | 洪水、岸滩、河道 |
| 势流与表面波 | 无旋区域的速度势、自由表面高度或边界未知量 | 色散波、海面传播、边界积分 |

| 离散视角 | 运动与采样 | 实例 |
| --- | --- | --- |
| 欧拉 | 在空间位置更新场量，显式处理对流项 | MAC 网格、有限体积、LBM |
| 拉格朗日 | 采样点随流运动，更新粒子、曲线或网格上的状态 | SPH、涡丝、移动网格 |
| 混合 | 移动样本携带状态，在辅助网格上计算力或投影 | PIC、FLIP、APIC、MPM |
| 界面或降维 | 在边界、液面、曲面或中心线上离散 | 边界积分、薄膜、黏性细丝 |

**基础资料**　[流体方程与离散](https://www.cs.ubc.ca/~rbridson/fluidsimulation/fluids_notes.pdf) · [连续介质](models.md#运动与材料) · [时间积分](integration.md#时间积分与稳定性) · [几何与状态表示](models.md#几何与状态表示)

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Jos Stam](people.md#p-stam-jos) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [任博 Bo Ren](people.md#p-ren-bo) · [王笑琨 Xiaokun Wang](people.md#p-wang-xiaokun) · [Doyub Kim](people.md#p-kim-doyub) · [Sunil Hadap](people.md#p-hadap-sunil) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Chang-Hun Kim](people.md#p-kim-chang-hun) · [Yiying Tong](people.md#p-tong-yiying)

**团队**　[Stanford Computer Graphics Laboratory](people.md#g-stanford) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [TUM Physics-Based Simulation](people.md#g-tum) · [Computational Sciences Group · KAUST](people.md#g-csg)

### 网格与几何离散

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 交错网格 | Harlow、Welch（1965）· [Marker-and-Cell（MAC）](https://doi.org/10.1063/1.1761178 "Numerical Calculation of Time-Dependent Viscous Incompressible Flow of Fluid with Free Surface") | 单元中心存压力，面上存法向速度，标记粒子界定液体域 |
| 三维液体 | Foster、Metaxas（1996）· [Realistic Animation of Liquids](https://doi.org/10.1006/gmip.1996.0039) | 三维网格求解速度与压力，追踪液体和障碍物 |
| 四面体网格 | Ando 等（2013）· [Highly Adaptive Liquid Simulations on Tetrahedral Meshes](https://doi.org/10.1145/2461912.2461982) | 用自适应四面体网格离散压力，粒子携带液体运动 |
| 重叠网格 | English 等（2013）· [Chimera Grids for Water Simulation](https://doi.org/10.1145/2485895.2485897) | 局部网格随物体运动，网格间交换场量 |
| 间断 Galerkin | Edwards、Bridson（2014）· [Detailed Water with Coarse Grids](https://doi.org/10.1145/2601097.2601167 "Detailed water with coarse grids: combining surface meshes and adaptive discontinuous Galerkin") | 自适应高阶离散与显式液面网格 |
| 移动多面体 | de Goes 等（2015）· [Power Particles](https://www.geometry.caltech.edu/pubs/dGWH%2B15.pdf) | 用带权 Voronoi 单元体积约束粒子运动 |
| 最优传输 | Lévy（2022）· [Partial Optimal Transport](https://doi.org/10.1016/j.jcp.2021.110838 "Partial optimal transport for a constant-volume Lagrangian mesh with free boundaries") | 用部分最优传输构造带自由边界的定体积拉格朗日网格 |
| 多面体 PIC | Tao 等（2022）· [VEMPIC](https://doi.org/10.1145/3528223.3530138 "VEMPIC: particle-in-polyhedron fluid simulation for intricate solid boundaries") | 虚单元投影与多面体网格上的粒子传递 |
| 蒙特卡洛 | Rioux-Lavoie 等（2022）· [A Monte Carlo Method for Fluid Simulation](https://cs.uwaterloo.ca/~thachisu/mcfluid.pdf) | 随机采样估计不可压缩流的投影与扩散 |
| 连续基函数 | Xing 等（2025）· [Gaussian Fluids](https://xjr01.github.io/GaussianFluids/) | 高斯基函数表示速度场，优化更新基函数参数 |
| 贴体离散 | Zhang、Ren（2026）· [Fast VEM Fluid Simulation](https://arxiv.org/abs/2607.17725) | 贴体多边形或多面体网格、虚单元与几何多重网格 |
| 动理学通量重构 | Xu、Zhang、Liu（2026）· [Kinetic Predicted-Moment Flux Reconstruction for High-Order High-Performance Fluid Simulation](https://kpm-fr.zike.graphics/) | 以预测矩构造高阶通量，减少动理学流体模拟所需的存储 |

**相关研究者**　[Fernando de Goes](people.md#p-de-goes-fernando) · [Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Christopher Batty](people.md#p-batty-christopher) · [Mengyu Chu](people.md#p-chu-mengyu)

### 粒子流体与不可压缩性

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 光滑粒子流体动力学（SPH） | Lucy（1977）· [A Numerical Approach to the Testing of the Fission Hypothesis](https://doi.org/10.1086/112164)、Gingold、Monaghan（1977）· [Smoothed Particle Hydrodynamics](https://doi.org/10.1093/mnras/181.3.375 "Smoothed particle hydrodynamics: theory and application to non-spherical stars") | 以有质量的粒子和光滑核近似连续场 |
| 移动粒子半隐式法 | Koshizuka、Oka（1996）· [Moving-Particle Semi-Implicit Method（MPS）](https://doi.org/10.13182/nse96-a24205 "Moving-Particle Semi-Implicit Method for Fragmentation of Incompressible Fluid") | 基于邻域权重构造粒子算子并求解不可压缩压力 |
| 图形学 SPH | Müller 等（2003）· [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | 核插值构造密度、压力、黏性与表面力 |
| 弱可压缩 SPH | Becker、Teschner（2007）· [WCSPH](https://cg.informatik.uni-freiburg.de/publications/2007_SCA_SPH.pdf) | 由状态方程把密度偏差转为压力 |
| 预测校正 | Solenthaler、Pajarola（2009）· [Predictive-Corrective Incompressible SPH（PCISPH）](https://doi.org/10.1145/1531326.1531346 "Predictive-corrective incompressible SPH") | 迭代预测粒子位置和密度，累积压力修正 |
| 位置约束 | Macklin、Müller（2013）· [Position Based Fluids（PBF）](https://blog.mmacklin.com/position-based-fluids/ "Position based fluids") | 迭代投影粒子位置以满足密度约束 |
| 隐式压力 | Ihmsen 等（2014）· [Implicit Incompressible SPH（IISPH）](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf "Implicit Incompressible SPH") | 线性化预测密度对压力的依赖，迭代解压力系统 |
| 密度与散度 | Bender、Koschier（2015）· [Divergence-Free SPH（DFSPH）](https://animation.rwth-aachen.de/publication/054/) | 分别约束预测密度和速度散度 |
| 自由表面与固壁 | Schechter、Bridson（2012）· [Ghost SPH for Animating Water](https://doi.org/10.1145/2185520.2185557) | 虚粒子补足自由表面与固体附近的核支撑 |
| 隐式固壁 | Koschier、Bender（2017）· [Density Maps](https://doi.org/10.1145/3099564.3099565 "Density maps for improved SPH boundary handling") | 预计算固体对邻域密度的贡献 |
| 固壁体积 | Bender 等（2019）· [Volume Maps](https://animation.rwth-aachen.de/media/papers/65/2019-MIG-VolumeMaps.pdf) | 以隐式体积图近似固体在核邻域内的体积贡献 |
| 边界密度 | Nogina、Sellán（2026）· [Tube Maps](https://gatc.cs.columbia.edu/projects/tubemaps.html "Tube Maps: Fast SPH Boundary Handling with Tubular Coordinates") | 由最近表面点附近的几何与管状坐标估算边界密度 |
| 多相压力 | Bender 等（2026）· [Primal SPH Solver](https://diglib.eg.org/items/48169c40-2d31-4fdb-95a0-613a825148f4 "Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios") | 高密度比多相粒子的强耦合压力求解 |
| 速度投影 | Kee 等（2026）· [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | 对不可压缩条件进行隐式速度投影 |

**专题**　[核离散](sph.md#粒子离散的适用范围) · [压力求解](sph.md#压力与不可压缩性) · [固壁与评测](sph.md#边界与评测) · [PBD 与 XPBD](integration.md#pbd-与-xpbd)

**相关研究者**　[Matthias Müller-Fischer](people.md#p-muller-matthias) · [Matthias Teschner](people.md#p-teschner-matthias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara) · [Jan Bender](people.md#p-bender-jan) · [Dan Koschier](people.md#p-koschier-dan) · [Miles Macklin](people.md#p-macklin-miles) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Markus Ihmsen](people.md#p-ihmsen-markus)

### 粒子与网格传递

<a name="速度传递规则"></a>

| 传递 | 粒子携带的速度信息 | 网格到粒子（G2P） |
| --- | --- | --- |
| PIC | 速度 | 插值更新后的网格速度 |
| FLIP | 原速度 | 累加网格速度增量的插值 |
| APIC | 速度与局部仿射场 | 重建平移与一阶速度变化 |
| PolyPIC | 局部多项式系数 | 投影到选定的多项式基 |

<a name="文献脉络"></a>

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 粒子网格法 | Harlow（1962）· [Particle-in-Cell（PIC）](https://doi.org/10.2172/4769185 "The particle-in-cell method for numerical solution of problems in fluid dynamics") | 用随动粒子输运材料，在网格上离散流体方程 |
| 速度增量 | Brackbill、Ruppel（1986）· [FLIP](https://doi.org/10.1016/0021-9991%2886%2990211-1 "FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions") | 保留粒子速度，回传网格更新量 |
| 图形学应用 | Zhu、Bridson（2005）· [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | 粒子输运、网格投影、摩擦与颗粒表面重建 |
| 仿射传递 | Jiang 等（2015）· [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | 用局部仿射速度表示保留旋转与剪切 |
| 窄带模拟 | Ferstl 等（2016）· [Narrow Band FLIP](https://doi.org/10.1111/cgf.12825 "Narrow Band FLIP for Liquid Simulations") | 近液面采用 FLIP，内部采用欧拉输运 |
| 高阶传递 | Fu 等（2017）· [A Polynomial Particle-In-Cell Method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf) | 扩展粒子上的局部速度基 |
| 冲量传递 | Sancho 等（2024）· [Impulse Particle-In-Cell（IPIC）](https://doi.org/10.1111/cgf.15022 "The Impulse Particle‐In‐Cell Method") | 在 APIC 传递中引入冲量变量与涡结构输运 |
| 时空离散 | Braun 等（2026）· [Spatiotemporal FLIP for Fast Free-Surface and Two-Phase Simulation with Very Large Time Steps](https://ge.in.tum.de/publications/spatiotemporal-flip/) | 时空传递与大步长自由表面、两相流模拟 |

**专题**　[粒子到网格（P2G）与网格更新](mpm.md#基本结构) · [传递与材料误差](mpm.md#传递与材料误差) · [交互演示](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html)

**相关研究者**　[蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Rook Bridson](people.md#p-bridson-rook) · [Bernhard Braun](people.md#p-braun-bernhard) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Jan Bender](people.md#p-bender-jan) · [Fernando de Goes](people.md#p-de-goes-fernando) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**团队**　[Disney Animation Research](people.md#g-disney)

### 材料点法与流体

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 热力耦合 | Stomakhin 等（2014）· [Augmented MPM for Phase-Change and Varied Materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | 材料点携带相态，网格上求解热扩散与力学更新 |
| 剪切相关流动 | Yue 等（2015）· [Continuum Foam](https://doi.org/10.1145/2751541 "Continuum Foam: A Material Point Method for Shear-Dependent Flows") | 用材料点描述泡沫的剪切相关本构 |
| 传递与应力 | Hu 等（2018）· [MLS-MPM 与 CPIC](https://yuanming.taichi.graphics/publication/2018-mlsmpm/ "A moving least squares material point method with displacement discontinuity and two-way rigid body coupling") | 移动最小二乘传递、应力离散与不连续边界 |
| 高表面能 | Hyde 等（2020）· [An Implicit Updated Lagrangian Formulation for Liquids with Large Surface Energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | 在更新拉格朗日框架内隐式处理液体表面能 |
| 界面积分 | Fang 等（2020）· [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | 用界面求积处理流固双向作用与滑移 |
| 接触线 | Chen 等（2021）· [Momentum-Conserving Implicit MPM](https://doi.org/10.1145/3450626.3459874 "A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients") | 表面张力梯度、接触角与动量守恒 |

**专题**　[材料点法（MPM）](mpm.md#材料点法mpm) · [沙、雪与颗粒材料](mpm.md#沙雪与颗粒材料) · [表面张力与润湿](#表面张力与润湿) · [毛发、织物与多孔介质](#毛发织物与多孔介质)

**相关研究者**　[胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [David Hyde](people.md#p-hyde-david) · [Joseph Teran](people.md#p-teran-joseph) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Yonghao Yue](people.md#p-yue-yonghao)

### 格子玻尔兹曼法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 气体流动 | Wei 等（2004）· [The Lattice-Boltzmann Method for Simulating Gaseous Phenomena](https://doi.org/10.1109/TVCG.2004.1260768) | 用格子速度分布模拟气体和障碍物的相互作用 |
| 自由表面 | Thürey、Rüde（2005）· [Turbulent Free Surface Flows with the Lattice Boltzmann Method](https://www10.cs.fau.de/publications/reports/TechRep_2005-07.pdf) | 离散速度分布的碰撞与迁移，自由表面单元与网格粗化 |
| 湍流 | Liu 等（2014）· [Adaptive Multi-Relaxation Lattice Boltzmann Modeling](https://doi.org/10.1109/tvcg.2012.303 "Turbulence Simulation by Adaptive Multi-Relaxation Lattice Boltzmann Modeling") | 按流动状态调整不同矩的松弛 |
| 多尺度 | Li 等（2019）· [Continuous-Scale Kinetic Fluid Simulation](https://doi.org/10.1109/tvcg.2018.2859931) | 跨空间尺度的动力学流体离散 |
| 多相输运 | Li 等（2021）· [Kinetic-Based Multiphase Flow Simulation](https://doi.org/10.1109/tvcg.2020.2972357) | 用分布函数演化多相流动 |
| 混溶与分层 | Li 等（2024）· [Kinetic Simulation of Turbulent Multifluid Flows](https://www.geometry.caltech.edu/pubs/LWD24.pdf) | 守恒相场与格子玻尔兹曼离散，处理不同混溶程度 |
| 空气、水与沙 | Xiao 等（2026）· [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | LBM 流体与 MPM 颗粒耦合，保水模型与体积约束 |

**专题**　[LBM 课程](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) · [网格离散](models.md#网格离散) · [多相流与混溶](#多相流与混溶)

**相关研究者**　[刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [Wei Li](people.md#p-li-wei) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Kui Wu](people.md#p-wu-kui)

## 输运、压力与涡量

### 对流与数值耗散

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 半拉格朗日法 | Stam（1999）· [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 沿特征线回溯并插值，分步处理对流、扩散和投影 |
| 往返误差补偿 | Kim 等（2005）· [FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0) | 前向与反向输运估计误差，BFECC 修正初值后再次输运 |
| 预测校正 | Selle 等（2008）· [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | 两次半拉格朗日输运与局部极值限制 |
| 守恒输运 | Lentine 等（2011）· [Mass and Momentum Conservation for Fluid Simulation](https://doi.org/10.1145/2019406.2019419) | 校正半拉格朗日传递中的质量与动量误差 |
| 长程回溯 | Sato 等（2018）· [Spatially Adaptive Long-Term Semi-Lagrangian Method](https://doi.org/10.1007/s41095-018-0117-9 "Spatially adaptive long-term semi-Lagrangian method for accurate velocity advection") | 按局部条件调整回溯时间，减少速度重采样 |
| 对流与投影分裂 | Zehnder 等（2018）· [Advection-Reflection](https://doi.org/10.1145/3197517.3201324 "An advection-reflection solver for detail-preserving fluid simulation") | 反射更新减少对流与投影分步产生的耗散 |
| 重采样 | Kim、Um（2026）· [Lanczos Advection](https://rtg.hufs.ac.kr/publications/SIGRAPHASIA26_lowres.pdf) | 用加窗 sinc 核重建半拉格朗日采样值 |

**关联**　[步长与时间误差](integration.md#时间步与迭代误差) · [流映射（Flow Maps）](#流映射flow-maps) · [数值检验](#数值检验)

### 压力投影与边界

| 条件 | 离散对象 | 约束或界面数据 |
| --- | --- | --- |
| 常密度不可压缩 | 速度散度、压力梯度、泊松方程 | 投影后速度散度为零 |
| 变密度不可压缩 | 面上逆密度、变系数压力算子 | 法向速度与界面压力跳跃 |
| 不可穿透固壁 | 固壁速度与流体法向通量 | 法向相对速度为零，无滑移另约束切向速度 |
| 单相自由表面 | 液面位置与外侧压力 | 忽略黏性法向应力和表面张力时，液面压力等于环境压力 |
| 封闭域纯 Neumann 问题 | 压力零空间、净通量 | 每个独立连通域满足通量相容条件并固定压力基准 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 投影法 | Chorin（1968）· [Numerical Solution of the Navier-Stokes Equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | 分离速度预测与无散投影 |
| 界面跳跃 | Fedkiw 等（1999）· [Ghost Fluid Method（GFM）](https://doi.org/10.1006/jcph.1999.6236 "A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)") | 用虚拟状态处理跨界面的不连续量 |
| 自由面压力 | Gibou 等（2002）· [Symmetric Discretization of the Poisson Equation on Irregular Domains](https://doi.org/10.1006/jcph.2001.6977 "A Second-Order-Accurate Symmetric Discretization of the Poisson Equation on Irregular Domains") | 按真实界面到网格点的距离离散 Dirichlet 条件 |
| 切割单元 | Batty 等（2007）· [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 由动能最小化构造含部分充填单元与固壁的投影 |
| 流函数法 | Ando 等（2015）· [A Stream Function Solver for Liquid Simulations](https://doi.org/10.1145/2766935) | 由流函数或向量势构造无散速度，处理液面与固壁 |
| 几何多重网格 | Weber 等（2015）· [A Cut-Cell Geometric Multigrid Poisson Solver](https://doi.org/10.1111/cgf.12577 "A Cut‐Cell Geometric Multigrid Poisson Solver for Fluid Simulation") | 跨网格层次处理切割单元的压力方程 |
| 薄障碍与窄缝 | Azevedo 等（2016）· [Preserving Geometry and Topology for Fluid Flows](https://cs.uwaterloo.ca/~c2batty/papers/Azevedo2016.pdf "Preserving geometry and topology for fluid flows with thin obstacles and narrow gaps") | 在单元内部保留分离流域与狭窄通道的连通性 |
| 分离边界 | Lai 等（2020）· [Fluid Pressure Equations with Separating Solid Boundaries](https://doi.org/10.1111/cgf.13909 "Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions") | 固壁允许脱离时的单边接触与压力求解 |
| 无界外域 | Ni 等（2026）· [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | 内部有限体积与外部边界元耦合，匹配解与法向导数 |

**关联**　[离散压力方程](models.md#压力投影与输运) · [预条件与线性系统](solvers.md#线性系统与预条件) · [多重网格](solvers.md#多层求解与域分解) · [流固耦合](#流固耦合)

**相关研究者**　[Christopher Batty](people.md#p-batty-christopher) · [Rook Bridson](people.md#p-bridson-rook) · [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Nuttapong Chentanez](people.md#p-chentanez-nuttapong)

### 流映射（Flow Maps）

<a name="长时间输运"></a>

| 表示 | 输运对象 | 数值操作 |
| --- | --- | --- |
| 前向映射 | 参考位置到当前位置 | 积分粒子轨迹，散射或重建场量 |
| 后向映射 | 当前位置到参考位置 | 回查参考场，合成多步映射 |
| 映射微分 | 线元、协向量或通量 | 按输运对象选取雅可比、转置或余子式变换 |
| 历史与重置 | 参考场、源项、累积误差 | 映射重初始化、粒子重采样、速度历史更新 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 双向映射 | Qu 等（2019）· [BiMocq²](https://doi.org/10.1145/3306346.3322945 "Efficient and conservative fluids using bidirectional mapping") | 前后向映射、误差补偿与自适应重置 |
| 协向量 | Nabizadeh 等（2022）· [Covector Fluids](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | 对速度对应的一形式做拉回，再投影到无散场 |
| 神经速度缓存 | Deng 等（2023）· [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 用时空神经场保存速度历史，积分轨迹及映射导数 |
| 粒子流映射 | Zhou 等（2024）· [Eulerian-Lagrangian Fluid Simulation on Particle Flow Maps](https://pfm-gatech.github.io/pfm-website/index.html) | 用粒子表示双向映射，按输运量采用双尺度映射 |
| 颗粒负载流 | Li 等（2024）· [Particle-Laden Fluid on Flow Maps](https://doi.org/10.1145/3687916) | 在流映射框架内处理颗粒与载流体的交换 |
| 自适应流映射 | Wang 等（2025）· [Cirrus](https://doi.org/10.1145/3731190 "Cirrus: Adaptive Hybrid Particle-Grid Flow Maps on GPU") | 粒子输运冲量并引导 GPU 网格自适应 |
| 涡粒子 | Wang 等（2025）· [Fluid Simulation on Vortex Particle Flow Maps](https://vpfm.sinanw.com/) | 粒子携带涡量与映射信息，重建速度场 |
| 实时积分 | Sun 等（2025）· [Leapfrog Flow Maps](https://yuchen-sun-cg.github.io/projects/lfm/ "Leapfrog Flow Maps for Real-Time Fluid Simulation") | 速度与冲量混合表示，交错时间推进 |
| 可压缩流 | Chen 等（2025）· [Fluid Simulation on Compressible Flow Maps](https://doi.org/10.1145/3731192) | 将流映射输运扩展到可压缩流动 |

**实现**　[BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) · [神经表示](learning.md#状态表示与演化)

**相关研究者**　[Yitong Deng](people.md#p-deng-yitong) · [Yuchen Sun](people.md#p-sun-yuchen) · [朱博 Bo Zhu](people.md#p-zhu-bo)

<a name="涡旋与曲面流"></a>

### 涡旋与湍流

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 涡量约束 | Fedkiw 等（2001）· [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/) | 在粗网格烟雾中施加沿涡结构集中的约束力 |
| 涡粒子 | Selle 等（2005）· [A Vortex Particle Method for Smoke, Water and Explosions](https://www.graphics.stanford.edu/papers/vortex_particle-sig05/) | 随动粒子保留局部旋转信息，与网格速度耦合 |
| 涡丝 | Angelidis、Neyret（2005）· [Simulation of Smoke Based on Vortex Filament Primitives](https://evasion.inrialpes.fr/Publications/2005/AN05/) | 以离散涡丝诱导速度，驱动烟雾运动 |
| 涡丝重连 | Weißmann、Pinkall（2010）· [Filament-Based Smoke](https://page.math.tu-berlin.de/~pinkall/forDownload/filaments.pdf) | 边界涡脱落与涡丝的变分重连 |
| 涡片 | Pfaff 等（2012）· [Lagrangian Vortex Sheets for Animating Fluids](https://cgl.ethz.ch/Downloads/Publications/Papers/2012/Pfa12/Pfa12.pdf) | 在随动曲面上离散涡片强度与浮力生涡 |
| 涡量恢复 | Zhang 等（2015）· [Restoring the Missing Vorticity](https://doi.org/10.1145/2766982 "Restoring the missing vorticity in advection-projection fluid solvers") | 估计并恢复对流与投影过程中损失的涡量 |
| 微极流体 | Bender 等（2017）· [A Micropolar Material Model for Turbulent SPH Fluids](https://doi.org/10.1145/3099564.3099578) | 在粒子平动速度之外引入微旋转自由度 |
| 涡段 | Xiong 等（2021）· [Incompressible Flow Simulation on Vortex Segment Clouds](https://doi.org/10.1145/3450626.3459865) | 用非结构化涡段集合离散涡量并恢复速度 |

**几何与势函数表示**

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 几何积分 | Mullen 等（2009）· [Energy-Preserving Integrators for Fluid Animation](https://geometry.caltech.edu/pubs/MCPTD09.pdf) | 离散微分形式与能量保持时间推进 |
| 波函数 | Chern 等（2016）· [Schrödinger’s Smoke](https://cseweb.ucsd.edu/~alchern/projects/SchrodingersSmoke/SchrodingersSmoke.pdf) | 由复值波函数重建不可压缩速度与涡结构 |
| Clebsch 变量 | Yang 等（2021）· [Clebsch Gauge Fluid](https://doi.org/10.1145/3450626.3459866) | 组合随流输运的标量势，表示具有涡量的速度场 |
| 冲量变量 | Feng 等（2023）· [Impulse Fluid Simulation](https://doi.org/10.1109/tvcg.2022.3149466) | 输运冲量并通过投影恢复速度 |

**关联**　[几何表示](models.md#几何与状态表示) · [曲面流](#曲面流) · [烟雾与燃烧](#烟雾与燃烧) · [降阶与谱方法](#降阶与谱方法)

**相关研究者**　[Albert Chern](people.md#p-chern-albert) · [Peter Schröder](people.md#p-schroder-peter) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Shiying Xiong](people.md#p-xiong-shiying) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Yuchen Sun](people.md#p-sun-yuchen) · [朱博 Bo Zhu](people.md#p-zhu-bo) · [Fabrice Neyret](people.md#p-neyret-fabrice)

## 液体、海洋与气液界面

### 自由表面与多尺度

| 界面表示 | 存储量 | 几何更新 |
| --- | --- | --- |
| 流体体积法（VOF） | 单元内各相体积分数 | 面通量输运与单元内界面重建 |
| 水平集（Level Set） | 隐式函数及其零等值面 | 场输运、重初始化、法向与曲率估计 |
| 粒子水平集（PLS） | 水平集与界面两侧标记粒子 | 用越界粒子纠正局部界面误差 |
| 显式网格 | 顶点、边、面与连接关系 | 顶点推进、碰撞处理、重网格与拓扑修改 |
| 相场（Phase Field） | 有限厚度过渡区内的相变量 | 对流与扩散，按模型加入自由能或界面压缩项 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体积分数 | Hirt、Nichols（1981）· [Volume of Fluid Method](https://doi.org/10.1016/0021-9991%2881%2990145-5 "Volume of fluid (VOF) method for the dynamics of free boundaries") | 按控制体积追踪自由边界 |
| 水平集 | Osher、Sethian（1988）· [Fronts Propagating with Curvature-Dependent Speed](https://doi.org/10.1016/0021-9991%2888%2990002-2 "Fronts propagating with curvature-dependent speed: Algorithms based on Hamilton-Jacobi formulations") | 用隐式函数描述移动界面及拓扑变化 |
| 快速行进法 | Sethian（1996）· [Fast Marching Method](https://doi.org/10.1073/pnas.93.4.1591 "A fast marching level set method for monotonically advancing fronts.") | 按到达时间求解 Eikonal 方程，构造到界面的距离场 |
| 三维液体动画 | Foster、Fedkiw（2001）· [Practical Animation of Liquids](https://graphics.stanford.edu/papers/water/water.pdf) | 网格流体、粒子与隐式表面的组合 |
| 粒子水平集 | Enright 等（2002）· [A Hybrid Particle Level Set Method](https://doi.org/10.1006/jcph.2002.7166 "A Hybrid Particle Level Set Method for Improved Interface Capturing")、Enright 等（2002）· [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | 粒子校正界面输运，保留翻卷、薄片和断裂细节 |
| 动态网格 | Brochu、Bridson（2009）· [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) | 显式曲面的碰撞安全更新与拓扑操作 |
| 质量守恒 | Chentanez、Müller（2012）· [Mass-Conserving Eulerian Liquid Simulation](https://matthias-research.github.io/pages/publications/masscon_sca.pdf) | 用欧拉网格上的局部通量维持液体质量 |
| 薄液片 | Ando 等（2012）· [Preserving Fluid Sheets](https://ryichando.graphics/sheetflip/tvcg.html "Preserving Fluid Sheets with Adaptively Sampled Anisotropic Particles") | 用各向异性粒子检测细薄区域并自适应补采样 |
| 界面误差 | Bojsen-Hansen、Wojtan（2013）· [Liquid Surface Tracking with Error Compensation](https://doi.org/10.1145/2461912.2461991) | 由液面跟踪误差构造校正项 |
| 体积与几何 | Cho、Ko（2013）· [Geometry-Aware Volume-of-Fluid Method](https://doi.org/10.1111/cgf.12058) | 子网格水平集与体积分数联合重建 |
| 边界积分 | Da 等（2016）· [Surface-Only Liquids](https://www.cs.columbia.edu/cg/surfaceliquids/) | 在三角网格上求解无黏、等密度液体的表面速度和边界力 |
| 多材料界面 | Heiss-Synak 等（2024）· [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | 非流形表面网格与隐式拓扑更新 |

**关联**　[界面追踪](coupling.md#界面追踪) · [拓扑修改](coupling.md#拓扑修改) · [液面重建](#液面重建) · [多相流与混溶](#多相流与混溶)

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Christopher Batty](people.md#p-batty-christopher) · [Zhehao Li](people.md#p-li-zhehao) · [Chris Wojtan](people.md#p-wojtan-chris) · [Takashi Kanai](people.md#p-kanai-takashi) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

### 液面重建

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 等值面提取 | Lorensen、Cline（1987）· [Marching Cubes](https://graphics.stanford.edu/courses/cs348a-20-winter/Papers/Marching_Cubes.pdf) | 从单元顶点标量值和等值面交点生成三角网格 |
| 粒子隐式面 | Zhu、Bridson（2005）· [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | 用局部加权粒子中心与半径定义隐式表面 |
| 屏幕空间 | van der Laan 等（2009）· [Screen Space Fluid Rendering with Curvature Flow](https://doi.org/10.1145/1507149.1507164) | 粒子深度图、曲率流平滑与法线重建 |
| 各向异性核 | Yu、Turk（2013）· [Reconstructing Surfaces of Particle-Based Fluids Using Anisotropic Kernels](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf) | 按粒子邻域协方差调整核形，重建薄片与细流 |
| 边界识别 | Sandim 等（2016）· [Boundary Detection in Particle-Based Fluids](https://doi.org/10.1111/cgf.12824) | 识别粒子云中的自由表面样本 |
| 嵌入式液面 | Goldade 等（2016）· [High-Resolution Embedded Liquid Surfaces](https://doi.org/10.1111/cgf.12826 "A Practical Method for High‐Resolution Embedded Liquid Surfaces") | 将液面细节与流场分辨率分开处理 |

**相关研究者**　[Greg Turk](people.md#p-turk-greg) · [Afonso Paiva](people.md#p-paiva-afonso) · [Takashi Kanai](people.md#p-kanai-takashi)

### 表面张力与润湿

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 表面液滴 | Wang 等（2005）· [Water Drops on Surfaces](https://faculty.cc.gatech.edu/~turk/my_papers/droplet.pdf) | 固体表面的液滴运动、接触角与形变 |
| 压力跳跃 | Hong、Kim（2005）· [Discontinuous Fluids](https://doi.org/10.1145/1073204.1073283) | 在气液界面保留密度与压力跳跃，处理表面张力 |
| 粒子表面力 | Akinci 等（2013）· [Versatile Surface Tension and Adhesion for SPH Fluids](https://doi.org/10.1145/2508363.2508395) | 粒子内聚、表面曲率效应与固壁黏附 |
| 降维表面能 | Wang 等（2020）· [Codimensional Surface Tension Flow](https://doi.org/10.1145/3386569.3392487 "Codimensional surface tension flow using moving-least-squares particles") | 移动最小二乘粒子描述细丝与薄片上的表面张力 |
| 强表面力 | Hyde 等（2020）· [Liquids with Large Surface Energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf "An implicit updated lagrangian formulation for liquids with large surface energy") | 隐式更新表面能主导的液体运动 |
| 三相接触线 | Ruan 等（2021）· [Solid-Fluid Interaction with Surface-Tension-Dominant Contact](https://cfcs.pku.edu.cn/baoquan/docs/2021-08/20210801195259756621.pdf) | 固体、液体与空气交汇处的界面力和耦合 |
| 接触角与梯度 | Chen 等（2021）· [Implicit MPM for Surface Tension](https://doi.org/10.1145/3450626.3459874 "A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients") | 接触角、空间变化的表面张力与动量守恒 |
| 非局部变分法 | Liu 等（2026）· [A Nonlocal Monolithic Variational Framework for Free Surface Flows](https://s2026.conference-schedule.org/presentation/?id=papers_1171&sess=sess108) | 在粒子优化中联立不可压缩性、黏性与表面张力 |

**关联**　[多相流与表面张力](coupling.md#多相流与表面张力) · [细丝、薄片与液膜](#细丝薄片与液膜) · [材料点法与流体](#材料点法与流体)

**相关研究者**　[王华民 Huamin Wang](people.md#p-wang-huamin) · [Greg Turk](people.md#p-turk-greg) · [David Hyde](people.md#p-hyde-david)

### 气泡、泡沫与白水

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 分散气泡 | Kim 等（2010）· [A Practical Simulation of Dispersed Bubble Flow](https://doyub.com/a-practical-simulation-of-dispersed-bubble-flow/) | 亚网格气泡与周围液体的相互作用 |
| 液态泡沫 | Busaryev 等（2012）· [Animating Bubble Interactions in a Liquid Foam](https://doi.org/10.1145/2185520.2335414) | 离散气泡的接触、形变与邻接关系 |
| 弥散粒子 | Ihmsen 等（2012）· [Unified Spray, Foam and Bubbles for Particle-Based Fluids](https://cg.informatik.uni-freiburg.de/publications/2012_CGI_sprayFoamBubbles.pdf) | 按局部流动生成弥散粒子，在水雾、泡沫与气泡间切换 |
| 卷气与生成 | Patkar 等（2013）· [Bubble Generation and Dynamics](https://doi.org/10.1145/2485895.2485912 "A hybrid Lagrangian-Eulerian formulation for bubble generation and dynamics") | 拉格朗日气泡与欧拉流体混合求解 |
| 水雾 | Nielsen、Østerby（2013）· [A Two-Continua Approach to Eulerian Simulation of Water Spray](https://doi.org/10.1145/2461912.2461918) | 用两个连续相描述空气与分散水滴 |
| 气泡声 | Langlois 等（2016）· [Toward Animating Water with Complex Acoustic Bubbles](https://doi.org/10.1145/2897824.2925904) | 气泡的生成、振动与水声合成 |
| 气泡环 | Padilla 等（2019）· [On Bubble Rings and Ink Chandeliers](https://doi.org/10.1145/3306346.3322962) | 变截面黏性涡丝与环状结构 |
| 封闭气腔 | Goldade 等（2020）· [Constraint Bubbles and Affine Regions](https://doi.org/10.1145/3386569.3392455 "Constraint bubbles and affine regions: reduced fluid models for efficient immersed bubbles and flexible spatial coarsening") | 体积约束气泡与局部仿射速度降阶 |
| 白水 | Wretborn 等（2022）· [Guided Bubbles and Wet Foam](https://doi.org/10.1145/3528223.3530059 "Guided bubbles and wet foam for realistic whitewater simulation") | 离散气泡与稀疏网格双向耦合，生成湿泡沫 |

**关联**　[气泡声与辐射](sound.md#气泡声学) · [细丝、薄片与液膜](#细丝薄片与液膜) · [破碎波与跨尺度水体](#破碎波与跨尺度水体)

**相关研究者**　[Doyub Kim](people.md#p-kim-doyub) · [Timothy Langlois](people.md#p-langlois-timothy) · [Doug L. James](people.md#p-james-doug) · [Changxi Zheng](people.md#p-zheng-changxi)

### 海浪与浅水

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 几何波形 | Fournier、Reeves（1986）· [A Simple Model of Ocean Waves](https://www.iro.umontreal.ca/~poulin/fournier/papers/p75-fournier.pdf) | 用参数化粒子轨道生成传播与近岸变形 |
| 浅水高度场 | Kass、Miller（1990）· [Rapid, Stable Fluid Dynamics for Computer Graphics](https://ohiostate.pressbooks.pub/app/uploads/sites/45/2017/09/kass-miller.pdf) | 水深、水平速度与底部地形上的波传播 |
| 海浪频谱 | Tessendorf（2001）· [Simulating Ocean Water](https://people.computing.clemson.edu/~jtessen/reports/papers_files/coursenotes2002.pdf) | 风浪谱、频域演化与逆 FFT 合成 |
| 波粒子 | Yuksel 等（2007）· [Wave Particles](https://www.cemyuksel.com/research/waveparticles/) | 粒子携带局部波形，处理传播、细分与反射 |
| 交互波动 | Tessendorf（2008）· [Simulation of Interactive Surface Waves](https://jtessen.people.clemson.edu/reports/papers_files/SimInterSurfWaves.pdf) | iWave 卷积算子与局部扰动 |
| 边界积分 | Keeler、Bridson（2014）· [Ocean Waves Animation Using Boundary Integral Equations](https://doi.org/10.1145/2614217.2614245 "Ocean waves animation using boundary integral equations and explicit mesh tracking") | 在显式水面网格上求解势流 |
| 色散核 | Canabal 等（2016）· [Dispersion Kernels for Water Wave Simulation](https://doi.org/10.1145/2980179.2982415) | 尺度相关的相速度与障碍物交互 |
| 波包 | Jeschke、Wojtan（2017）· [Water Wave Packets](https://visualcomputing.ist.ac.at/publications/2017/WWP/) | 用波包追踪不同频段的群速度与相位 |
| 水面小波 | Jeschke 等（2018）· [Water Surface Wavelets](https://doi.org/10.1145/3197517.3201336) | 在空间、方向与频率上组织局部波能 |
| 波前曲线 | Skrivan 等（2020）· [Wave Curves](https://doi.org/10.1145/3386569.3392466 "Wave curves: simulating lagrangian water waves on dynamically deforming surfaces") | 在动态水面上追踪拉格朗日波前 |

**相关研究者**　[Jerry Tessendorf](people.md#p-tessendorf-jerry) · [Cem Yuksel](people.md#p-yuksel-cem) · [Stefan Jeschke](people.md#p-jeschke-stefan) · [Camille Schreck](people.md#p-schreck-camille) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Chris Wojtan](people.md#p-wojtan-chris)

### 破碎波与跨尺度水体

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 翻卷 | Mihalef 等（2004）· [Animation and Control of Breaking Waves](https://doi.org/10.1145/1028523.1028565) | 局部控制破碎波的形成与翻卷形态 |
| 浅水破碎 | Thürey 等（2007）· [Real-Time Breaking Waves for Shallow Water Simulations](https://cgl.ethz.ch/Downloads/Publications/Papers/2007/Thue07b/Thue07b.pdf) | 由浅水模拟检测波前，附加翻卷曲面 |
| 高度场与飞溅 | Chentanez、Müller（2010）· [Real-Time Simulation of Large Bodies of Water with Small Scale Details](https://matthias-research.github.io/pages/publications/hfFluid.pdf) | 高度场与飞溅、泡沫粒子之间的转换 |
| 三维局部细化 | Chentanez 等（2015）· [Coupling 3D Eulerian, Heightfield and Particle Methods](https://doi.org/10.1109/tvcg.2015.2449303 "Coupling 3D Eulerian, Heightfield and Particle Methods for Interactive Simulation of Large Scale Liquid Phenomena") | 局部三维网格、高度场与粒子交换水量 |
| 船舶与尾流 | Huang 等（2021）· [Ships, Splashes, and Waves on a Vast Ocean](https://doi.org/10.1145/3478513.3480495) | 船体附近的体积流动与远场表面波耦合 |
| 远近场耦合 | Schreck、Wojtan（2022）· [Coupling 3D Liquid Simulation with 2D Wave Propagation](https://doi.org/10.1111/cgf.14478 "Coupling 3D Liquid Simulation with 2D Wave Propagation for Large Scale Water Surface Animation Using the Equivalent Sources Method") | 三维 Navier–Stokes 求解与二维等效源波传播 |

**关联**　[地貌侵蚀与沉积](terrain.md#地貌演化) · [流固耦合](#流固耦合) · [气泡、泡沫与白水](#气泡泡沫与白水)

**相关研究者**　[Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Nils Thuerey](people.md#p-thuerey-nils) · [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Camille Schreck](people.md#p-schreck-camille)

## 烟、火与大气

### 烟雾与燃烧

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 程序风场 | Stam、Fiume（1993）· [Turbulent Wind Fields for Gaseous Phenomena](https://doi.org/10.1145/166117.166163) | 随机风场与多尺度气体运动 |
| 热气体 | Foster、Metaxas（1997）· [Modeling the Motion of a Hot, Turbulent Gas](https://doi.org/10.1145/258734.258838) | 温度输运、浮力与障碍物交互 |
| 爆炸冲击波 | Yngve 等（2000）· [Animating Explosions](https://publications.ri.cmu.edu/animating-explosions) | 求解可压缩气体中冲击波传播及其与物体的相互作用 |
| 烟雾 | Fedkiw 等（2001）· [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/) | 烟密度与温度输运、浮力、涡量约束 |
| 反应前沿 | Nguyen 等（2002）· [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/) | 用水平集追踪火焰前沿，处理燃料与产物的速度跳跃 |
| 粉尘爆炸 | Feldman 等（2003）· [Animating Suspended Particle Explosions](https://doi.org/10.1145/882262.882336) | 悬浮燃料颗粒、燃烧放热与气体膨胀 |
| 反应动力学 | Ihm 等（2004）· [Animation of Reactive Gaseous Fluids through Chemical Kinetics](https://diglib.eg.org/items/244092d4-3b6e-4a4b-9434-6ac8ff994573) | 组分与反应速率驱动的热释放 |
| 高低速流动 | Gao 等（2009）· [Simulating Gaseous Fluids with Low and High Speeds](https://graphics.eecs.berkeley.edu/papers/Gao-SGF-2009-10/) | 高、低速区域的气体动力学与数值耦合 |
| 燃烧声 | Chadwick、James（2011）· [Animating Fire with Sound](https://www.cs.cornell.edu/projects/Sound/fire/) | 从火焰模拟中的燃烧过程合成声音 |
| 野地火灾 | Wrede 等（2026）· [Flamescapes](https://helgewrede.github.io/flamescapes/ "Flamescapes: Simulating the Wildlandfire Urban Interface") | 野地与城市交界区域的燃料、植被与火势传播 |

**湍流细节与外观**

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 程序细节 | Bridson 等（2007）· [Curl-Noise for Procedural Fluid Flow](https://doi.org/10.1145/1275808.1276435) | 对噪声势场取旋度，构造无散速度扰动 |
| 多尺度合成 | Kim 等（2008）· [Wavelet Turbulence for Fluid Simulation](https://graphics.stanford.edu/~djames/publication/wavelet-turbulence-for-fluid-simulation/) | 根据低分辨率流场能谱合成细节并输运纹理坐标 |
| 壁面湍流 | Liao 等（2018）· [Animating Wall-Bounded Turbulent Smoke](https://doi.org/10.1109/tvcg.2017.2665551 "Animating Wall-Bounded Turbulent Smoke via Filament-Mesh Particle-Particle Method") | 用涡丝、网格与粒子相互作用处理近壁烟雾 |
| 外观迁移 | Jamriška 等（2015）· [LazyFluids](https://doi.org/10.1145/2766983 "LazyFluids: appearance transfer for fluid animations") | 将样例中的纹理细节转移到流体动画 |
| 风格化 | Kim 等（2019）· [Transport-Based Neural Style Transfer for Smoke Simulations](https://doi.org/10.1145/3355089.3356560) | 在输运约束下调整烟雾外观 |

**关联**　[涡旋与湍流](#涡旋与湍流) · [流映射（Flow Maps）](#流映射flow-maps) · [运动控制与编辑](#运动控制与编辑) · [植被与风](terrain.md#生长与风致运动) · [物理声音](sound.md)

**相关研究者**　[Ron Fedkiw](people.md#p-fedkiw-ron) · [Jos Stam](people.md#p-stam-jos) · [Theodore Kim（Ted Kim）](people.md#p-kim-theodore) · [Chenfeng Li](people.md#p-li-chenfeng) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Enhua Wu](people.md#p-wu-enhua) · [Dominik L. Michels](people.md#p-michels-dominik) · [Sören Pirk](people.md#p-pirk-soren)

**团队**　[Computational Sciences Group · KAUST](people.md#g-csg)

### 云与大气

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 云团演化 | Dobashi 等（2000）· [A Simple, Efficient Method for Realistic Animation of Clouds](https://cgl.ethz.ch/Downloads/Seminar_Arbeiten/2002_03/dobashiSiggraph00clouds.pdf) | 元胞自动机更新水汽、云与活动状态 |
| 云动力学 | Harris 等（2003）· [Simulation of Cloud Dynamics on Graphics Hardware](https://markmark.net/cloudsim/) | 温湿度输运、凝结与潜热反馈 |
| 积云控制 | Dobashi 等（2008）· [Feedback Control of Cumuliform Cloud Formation](https://imelab.jp/doba/projects/cloud_control/cloud_control.htm) | 以目标轮廓反馈调节积云形成 |
| 地表风场 | Wejchert、Haumann（1991）· [Animation Aerodynamics](https://doi.org/10.1145/122718.122719) | 物体与气流间的气动力及周边扰动 |

**相关研究者**　[Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Fabrice Neyret](people.md#p-neyret-fabrice)

### 体数据与图像

| 环节 | 数据与操作 | 资料 |
| --- | --- | --- |
| 稀疏体场 | 密度、温度、速度与活动体素 | Museth（2013）· [VDB](https://doi.org/10.1145/2487228.2487235) · [OpenVDB](https://www.openvdb.org/) |
| GPU 体数据 | 动态拓扑、体素顺序处理 | Sifakis 等（2026）· [Dynamic GPU Sparse Grids and Voxel-sequential Processing in NanoVDB](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/) |
| 参与介质 | 消光、散射、发射与透射率 | [Ray Tracing: The Next Week](https://raytracing.github.io/books/RayTracingTheNextWeek.html) · [Physically Based Rendering](https://www.pbr-book.org/4ed/Light_Transport_II_Volume_Rendering/The_Equation_of_Transfer) |
| 体场重建 | 多视图图像、密度序列、速度估计 | [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) · [观测重建与参数辨识](#观测重建与参数辨识) |

**相关研究者**　[Ken Museth](people.md#p-museth-ken) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Peter Shirley（Pete Shirley）](people.md#p-shirley-pete) · [Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek)

## 多相流与复杂流体

### 多相流与混溶

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 不混溶界面 | Hong、Kim（2005）· [Discontinuous Fluids](https://doi.org/10.1145/1073204.1073283) | 气液界面的密度差、压力跳跃与曲率力 |
| 多液体分区 | Losasso 等（2006）· [Multiple Interacting Liquids](https://www.andyselle.com/papers/4/) | 多区域粒子水平集与各相速度、压力更新 |
| 气液双向作用 | Boyd、Bridson（2012）· [MultiFLIP](https://doi.org/10.1145/2159516.2159522 "MultiFLIP for energetic two-phase fluid simulation") | 同时求解不可压缩空气和液体，保留卷气与排气过程 |
| 交汇线 | Da 等（2014）· [Multimaterial Mesh-Based Surface Tracking](https://www.cs.columbia.edu/cg/multitracker/) | 多材料显式网格与三相交汇线的拓扑变化 |
| 混合物 SPH | Ren 等（2014）· [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | 体积分数、混合速度与相间漂移 |
| 部分混溶 | Yang 等（2015）· [Fast Multiple-Fluid Simulation Using Helmholtz Free Energy](https://doi.org/10.1145/2816795.2818117) | 自由能驱动的扩散、萃取与部分溶解 |
| 无散混合物 | Jiang 等（2020）· [A Divergence-Free Mixture Model for Multiphase Fluids](https://doi.org/10.1111/cgf.14102) | 各相输运与混合物的无散条件 |
| 多组分相场 | Li 等（2024）· [Kinetic Simulation of Turbulent Multifluid Flows](https://www.geometry.caltech.edu/pubs/LWD24.pdf) | 混溶、部分混溶与不混溶流动的统一相场表示 |
| 自适应气液界面 | Braun 等（2025）· [Adaptive Phase-Field-FLIP](https://ge.in.tum.de/publications/very-large-scale-two-phase-flip/ "Adaptive Phase-Field-FLIP for Very Large Scale Two-Phase Fluid Simulation") | 相场与 FLIP 结合，在大规模两相流中自适应分配分辨率 |
| 分层相与分散相 | Wretborn 等（2026）· [A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows](https://alexey.stomakhin.com/research/unifluids.html) | 共享网格上的双流体方程与材料点相分数，连接可分辨界面和亚网格分散相 |
| 两相气体动理学格式 | Wu、Bai、Liu（2026）· [An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation](https://faculty.sist.shanghaitech.edu.cn/faculty/liuxp/projects/gks-two-phase/gks-two-phase.html) | 用扩展气体动理学格式处理两相流的界面输运与内存开销 |

**关联**　[多相流与界面力](coupling.md#多相流与表面张力) · [SPH 压力与不可压缩性](sph.md#压力与不可压缩性) · [气泡、泡沫与白水](#气泡泡沫与白水)

**相关研究者**　[任博 Bo Ren](people.md#p-ren-bo) · [Ming C. Lin](people.md#p-lin-ming) · [Nils Thuerey](people.md#p-thuerey-nils) · [Chenfeng Li](people.md#p-li-chenfeng) · [Matthias Teschner](people.md#p-teschner-matthias) · [Christopher Batty](people.md#p-batty-christopher) · [Alexey Stomakhin](people.md#p-stomakhin-alexey)

### 相变与热输运

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 熔化 | Carlson 等（2002）· [Melting and Flowing](https://faculty.cc.gatech.edu/~turk/melting/melting.html) | 温度相关黏度与熔化后的流动 |
| 非牛顿流体 | Paiva 等（2006）· [Particle-Based Non-Newtonian Fluid Animation for Melting Objects](https://doi.org/10.1109/sibgrapi.2006.33) | 用粒子流变模型描述物体熔化与流动 |
| 沸腾 | Mihalef 等（2006）· [Physics-Based Boiling Simulation](https://www.math.fsu.edu/~sussman/sca2006boil.pdf) | 固壁成核、热输运、汽泡生长与脱离 |
| 固液转变 | Stomakhin 等（2014）· [Augmented MPM](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/ "Augmented MPM for phase-change and varied materials") | 网格热扩散、潜热与相态相关的材料响应 |
| 蒸发与凝结 | Hochstetter、Kolb（2017）· [Evaporation and Condensation of SPH-Based Fluids](https://doi.org/10.1145/3099564.3099580) | 液相与气相之间的质量和热量交换 |

**关联**　[热与材料耦合](coupling.md#多物理场耦合与相变) · [云与大气](#云与大气) · [烟雾与燃烧](#烟雾与燃烧)

### 黏性与非牛顿流体

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 自由面黏性 | Batty、Bridson（2008）· [Accurate Viscous Free Surfaces](https://www.cs.ubc.ca/labs/imager/tr/2008/Batty_ViscousFluids/) | 自由表面应力边界与高黏液流的屈曲、盘绕 |
| 隐式黏性 | Takahashi 等（2015）· [Implicit Formulation for SPH-Based Viscous Fluids](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf) | 粒子速度上的隐式黏性系统 |
| 压力与黏性 | Larionov 等（2017）· [Variational Stokes](https://doi.org/10.1145/3072959.3073628 "Variational stokes: a unified pressure-viscosity solver for accurate viscous liquids") | 耦合求解压力、黏性和自由面应力边界 |
| 多重网格 | Aanjaneya 等（2019）· [An Efficient Geometric Multigrid Solver for Viscous Liquids](https://cs.uwaterloo.ca/~c2batty/papers/Aanjaneya2019/Aanjaneya2019.pdf) | 针对速度分量耦合的局部块平滑与多重网格 |
| 网格黏弹性 | Goktekin 等（2004）· [A Method for Animating Viscoelastic Fluids](https://doi.org/10.1145/1186562.1015746) | 输运弹性应变并构造回复力 |
| 粒子黏弹性 | Clavet 等（2005）· [Particle-Based Viscoelastic Fluid Simulation](https://diglib.eg.org/server/api/core/bitstreams/fbe12062-dca1-427c-ba8a-ec78222cec40/content) | 双密度松弛、粒子弹簧与塑性更新 |
| 剪切相关本构 | Yue 等（2015）· [Continuum Foam](https://doi.org/10.1145/2751541 "Continuum Foam: A Material Point Method for Shear-Dependent Flows") | 以连续体本构描述密集微气泡材料的流动 |
| 构象张量 | Barreiro 等（2017）· [Conformation Constraints](https://doi.org/10.1145/3130800.3130854 "Conformation constraints for efficient viscoelastic fluid simulation") | 以构象约束处理黏弹性流体的应力演化 |
| 降维非牛顿流 | Zhu 等（2015）· [Codimensional Non-Newtonian Fluids](https://doi.org/10.1145/2766981) | 在单纯复形上离散丝状、片状非牛顿流动 |

**关联**　[黏性 SPH](sph.md#黏性与涡量) · [应力与本构](models.md#运动与材料) · [细丝、薄片与液膜](#细丝薄片与液膜)

**相关研究者**　[Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Adam Bargteil](people.md#p-bargteil-adam) · [Christopher Batty](people.md#p-batty-christopher) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [李胜 Sheng Li（Li Sheng）](people.md#p-li-sheng) · [Afonso Paiva](people.md#p-paiva-afonso) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Etienne Vouga](people.md#p-vouga-etienne) · [Egor Larionov](people.md#p-larionov-egor)

### 磁流体

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 磁场与自由面 | Huang 等（2019）· [Large-Scale Simulation of Ferrofluids](https://doi.org/10.1145/3306346.3322973 "On the accurate large-scale simulation of ferrofluids") | 磁化、磁场与自由表面形变 |
| 隐式界面 | Ni 等（2020）· [A Level-Set Method for Magnetic Substance Simulation](https://doi.org/10.1145/3386569.3392445) | 水平集界面与磁力计算 |
| 边界求解 | Huang、Michels（2020）· [Surface-Only Ferrofluids](https://doi.org/10.1145/3414685.3417799) | 由边界未知量求磁场与液面运动 |
| 电流环模型 | Shao 等（2023）· [A Current Loop Model for the Fast Simulation of Ferrofluids](https://doi.org/10.1109/tvcg.2022.3211414) | 用等效电流环计算磁场作用 |

### 细丝、薄片与液膜

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 黏性细丝 | Bergou 等（2010）· [Discrete Viscous Threads](https://www.cs.columbia.edu/cg/threads/) | 中心线、截面、拉伸、弯曲与扭转 |
| 黏性薄片 | Batty 等（2012）· [Discrete Viscous Sheets](https://doi.org/10.1145/2185520.2185609) | 面内流动、厚度与黏性弯曲 |
| 肥皂膜与泡沫 | Da 等（2015）· [Double Bubbles Sans Toil and Trouble](https://www.cs.columbia.edu/cg/doublebubbles/ "Double bubbles sans toil and trouble: discrete circulation-preserving vortex sheets for soap films and foams") | 以保持环量的离散涡片推进表面张力驱动的膜网络 |
| 表面附着液膜 | Vantzos 等（2017）· [Functional Thin Films on Surfaces](https://doi.org/10.1109/tvcg.2016.2605083) | 曲面上的膜厚演化与切向输运 |
| 自由液膜 | Ishida 等（2020）· [A Model for Soap Film Dynamics with Evolving Thickness](https://doi.org/10.1145/3386569.3392405) | 耦合膜面运动和膜厚变化 |
| 表面活性剂 | Huang 等（2020）· [Chemomechanical Simulation of Soap Film Flow on Spherical Bubbles](https://doi.org/10.1145/3386569.3392094) | 球面泡膜上的化学输运与表面张力变化 |
| 粒子液膜 | Wang 等（2021）· [Thin-Film Smoothed Particle Hydrodynamics Fluid](https://doi.org/10.1145/3450626.3459864) | 用粒子同时表示膜面形变与切向流动 |
| 水彩薄膜 | Herson 等（2026）· [Dripping Thin Films for Real-time Digital Painting](https://doi.org/10.1111/cgf.70416) | 在重参数化薄膜模型中模拟颜料流动与滴落 |

**关联**　[杆与毛发](cloth.md#杆与毛发) · [薄壳](cloth.md#布料与薄壳) · [表面张力与润湿](#表面张力与润湿) · [气泡、泡沫与白水](#气泡泡沫与白水)

**相关研究者**　[Eitan Grinspun](people.md#p-grinspun-eitan) · [Etienne Vouga](people.md#p-vouga-etienne) · [Max Wardetzky](people.md#p-wardetzky-max) · [Christopher Batty](people.md#p-batty-christopher) · [Chris Wojtan](people.md#p-wojtan-chris)

### 曲面流

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 三角网格 | Shi、Yu（2004）· [Inviscid and Incompressible Fluid Simulation on Triangle Meshes](https://i.cs.hku.hk/~yzyu/publication/fstm.pdf) | 局部参数化、跨三角形输运与曲面无散约束 |
| 算子表示 | Azencot 等（2014）· [Functional Fluids on Surfaces](https://ddg.num.math.uni-goettingen.de/pdf/ff-surf.pdf) | 用作用于标量函数的微分算子表示切向量场 |
| 球面流动 | Hill、Henderson（2016）· [Efficient Fluid Simulation on the Surface of a Sphere](https://doi.org/10.1145/2879177) | 球面上的速度输运与不可压缩条件 |
| 拓扑自由度 | Abt 等（2026）· [Adaptive Fluid Cohomology on Surfaces](https://arxiv.org/abs/2607.12001) | 自适应时空离散与非单连通曲面上的调和分量 |
| 曲面点涡 | Veerkhare、Yin、Chern（2026）· [Divisor Dynamics for Surface Fluid Simulation](https://rudresh.net/publications/divisor-dynamics/) | 联合演化点涡与调和分量，在任意拓扑曲面上模拟涡旋 |

**相关研究者**　[Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Yizhou Yu](people.md#p-yu-yizhou) · [Max Wardetzky](people.md#p-wardetzky-max) · [Albert Chern](people.md#p-chern-albert)

## 流体与其他介质

### 流固耦合

| 耦合情形 | 流体侧 | 固体侧 |
| --- | --- | --- |
| 给定运动的固壁 | 法向通量、滑移或无滑移 | 指定位置与速度 |
| 双向刚体 | 压力与黏性应力 | 合力、力矩与刚体速度 |
| 柔性体与薄壳 | 界面速度、薄壁两侧压力与剪应力 | 形变、弹性力与惯性 |
| 湿润与渗透 | 接触线、跨界面质量通量 | 含液量、毛细作用与阻力 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 薄壳 | Guendelman 等（2005）· [Coupling Water and Smoke to Thin Deformable and Rigid Shells](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) | 对薄壁两侧分别离散流体作用，阻止跨壳泄漏 |
| 变分投影 | Batty 等（2007）· [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 联合处理不可压缩性、固壁运动与压力作用 |
| 刚体与柔性体 | Robinson-Mosher 等（2008）· [Two-Way Coupling of Fluids to Rigid and Deformable Solids and Shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | 将流体压力与固体速度增量耦合求解 |
| 粒子刚体 | Akinci 等（2012）· [Versatile Rigid-Fluid Coupling for Incompressible SPH](https://doi.org/10.1145/2185520.2185558) | 边界粒子体积加权与双向动量交换 |
| 切割单元 | Zarifi、Batty（2017）· [A Positive-Definite Cut-Cell Method](https://doi.org/10.1145/3099564.3099572 "A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies") | 正定系统下的流体与变形体强耦合 |
| 压力、黏性与接触 | Takahashi、Batty（2020）· [Monolith](https://doi.org/10.1145/3414685.3417798 "Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling") | 统一处理流固作用和多刚体接触 |
| 大变形固体 | Fang 等（2020）· [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | 界面求积与非线性弹性体的双向耦合 |

**专题**　[分区与整体求解](coupling.md#计算组织) · [边界条件与交换](coupling.md#边界条件与交换) · [刚体与多体](rigid.md) · [变形体](solids.md) · [接触与摩擦](contact.md)

**相关研究者**　[Tamar Shinar](people.md#p-shinar-tamar) · [Christopher Batty](people.md#p-batty-christopher) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Jan Bender](people.md#p-bender-jan) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya)

### 毛发、织物与多孔介质

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 渗透与润湿 | Patkar、Chaudhuri（2013）· [Wetting of Porous Solids](https://doi.org/10.1109/tvcg.2013.8) | 表面液体与多孔材料内部的吸液过程 |
| 湿毛发 | Fei 等（2017）· [A Multi-Scale Model for Simulating Liquid-Hair Interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | 自由液体、发丝液膜、毛细作用与滴落 |
| 湿织物 | Fei 等（2018）· [A Multi-Scale Model for Simulating Liquid-Fabric Interactions](https://doi.org/10.1145/3197517.3201392) | 织物孔隙压力、液体迁移、浮力与阻力 |
| 黏稠液体与刷毛 | Fei 等（2019）· [Coupling Strands with Shear-Dependent Liquid](https://doi.org/10.1145/3355089.3356532 "A multi-scale model for coupling strands with shear-dependent liquid") | 液膜与剪切相关黏度对细杆运动的影响 |
| 饱和与非饱和沙土 | Tampubolon 等（2017）· [Multi-Species Simulation of Porous Sand and Water Mixtures](https://doi.org/10.1145/3072959.3073651) | 多组分连续介质、孔隙水与沙土骨架 |
| 悬沙与沉积 | Gao 等（2018）· [Animating Fluid Sediment Mixture in Particle-Laden Flows](https://doi.org/10.1145/3197517.3201309) | 局部平均流体方程、材料点输运与相间作用 |
| 三相介质 | Xiao 等（2026）· [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | 空气、水、沙的相体积与含水量变化 |

**专题**　[织物](cloth.md#纱线与织物) · [毛发](cloth.md#杆与毛发) · [颗粒材料](mpm.md#沙雪与颗粒材料) · [侵蚀与沉积](terrain.md#地貌演化) · [耦合检验](coupling.md#实现与耦合检验)

**实现**　[libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth)

**相关研究者**　[费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu)

## 控制、观测与数据驱动方法

### 运动控制与编辑

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 关键帧控制 | Treuille 等（2003）· [Keyframe Control of Smoke Simulations](https://grail.cs.washington.edu/projects/smokeControl/) | 由目标烟雾密度反求随时间变化的外力 |
| 目标形状 | Fattal、Lischinski（2004）· [Target-Driven Smoke Animation](https://doi.org/10.1145/1015706.1015743) | 目标吸引与密度聚集 |
| 细节保持 | Thürey 等（2009）· [Detail-Preserving Fluid Control](https://doi.org/10.1016/j.gmod.2008.12.007) | 控制粒子引导大尺度运动并保留局部流动细节 |
| 局部编辑 | Pan 等（2013）· [Interactive Localized Liquid Motion Editing](https://doi.org/10.1145/2508363.2508429) | 在已有液体动画上指定局部运动 |
| 液体混合动画 | Raveendran 等（2014）· [Blending Liquids](https://doi.org/10.1145/2601097.2601126) | 匹配两段液体运动并构造中间状态 |
| 时空控制 | Pan、Manocha（2017）· [Efficient Solver for Spacetime Control of Smoke](https://doi.org/10.1145/3016963) | 多关键帧约束下的稠密控制力求解 |
| 引导与约束 | Inglis 等（2017）· [Primal-Dual Optimization for Fluids](https://doi.org/10.1111/cgf.13084) | 以原始对偶迭代处理目标速度和物理约束 |
| 流场插值 | Sato 等（2018）· [Editing Fluid Animation Using Flow Interpolation](https://doi.org/10.1145/3213771) | 复用已有流动片段并编辑局部动画 |
| 频域引导 | Forootaninia、Narain（2020）· [Frequency-Domain Smoke Guiding](https://doi.org/10.1145/3414685.3417842) | 按空间频率保留引导运动与细尺度运动 |
| 小波引导 | Lyu 等（2024）· [Fast Wavelet-Domain Smoke Guiding](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content) | 按尺度替换或混合速度场的小波系数 |
| 交互笔刷 | D. James、E. James（2026）· [Mixwell](https://dougjam.github.io/mixwell-2026/) | 由二维解析势流构造可叠加的流体混合笔刷 |

**关联**　[控制与设计](inverse.md#控制设计与反问题) · [降阶与谱方法](#降阶与谱方法) · [烟雾与燃烧](#烟雾与燃烧)

**相关研究者**　[Zoran Popović](people.md#p-popovic-zoran) · [Rahul Narain](people.md#p-narain-rahul) · [Zherong Pan](people.md#p-pan-zherong) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [Enhua Wu](people.md#p-wu-enhua)

### 可微流体与优化

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 伴随法 | McNamara 等（2004）· [Fluid Control Using the Adjoint Method](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | 沿模拟轨迹反向累积目标函数对控制变量的梯度 |
| 自动微分 | Hu 等（2020）· [DiffTaichi](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | 对包括流体在内的物理模拟程序生成反向计算 |
| 物体操作 | Xian 等（2023）· [FluidLab](https://fluidlab2023.github.io/) | 可微流体操作环境与轨迹优化任务 |
| 降阶控制 | Chen 等（2024）· [Fluid Control with Laplacian Eigenfunctions](https://doi.org/10.1145/3641519.3657468) | 在拉普拉斯特征函数张成的速度空间中优化控制 |
| 局部时空窗 | Chen 等（2026）· [Fluid Control with Localized Spacetime Windows](https://arxiv.org/abs/2511.15189) | 限制控制区域和时间区间，用独立粗网格参数化控制力 |
| 粒子算子 | Winchenbach、Thuerey（2026）· [diffSPH](https://doi.org/10.1016/j.jcp.2026.114769 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | 可微 SPH 离散与混合学习 |
| 流映射梯度 | Quan 等（2026）· [DiffSurFlow](https://doi.org/10.1145/3811337 "DiffSurFlow: Efficient and Robust Differentiable Fluid Optimization via Surrogate Strategy on Flow Map") | 沿流映射传递替代梯度，减少高阶反向计算 |

**实现**　[DiffTaichi](https://github.com/taichi-dev/difftaichi) · [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) · [梯度检验](inverse.md#梯度检验)

**相关研究者**　[胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [David I. W. Levin](people.md#p-levin-david) · [Timothy Langlois](people.md#p-langlois-timothy) · [Nils Thuerey](people.md#p-thuerey-nils) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Xubo Yang](people.md#p-yang-xubo)

### 观测重建与参数辨识

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 双目视频 | Wang 等（2009）· [Physically Guided Liquid Surface Modeling from Videos](https://faculty.cc.gatech.edu/~turk/my_papers/liquid_from_video.pdf) | 图像匹配与动力学约束下的液面几何恢复 |
| 多视图层析 | Gregson 等（2012）· [Stochastic Tomography](https://www.cs.ubc.ca/labs/imager/tr/2012/StochasticTomography/) | 从多台相机的图像恢复混合液体的三维浓度分布 |
| 单目烟雾 | Eckert 等（2018）· [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | 联合估计三维密度与运动 |
| 黏性参数 | Takahashi、Lin（2019）· [Video-Guided Real-to-Virtual Parameter Transfer for Viscous Fluids](https://doi.org/10.1145/3355089.3356551) | 从真实视频辨识模拟所需的黏性流体参数 |
| 全局输运 | Franz 等（2021）· [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | 用跨帧输运一致性与学习先验重建体场 |
| 物理约束神经场 | Chu 等（2022）· [Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) | 从稀疏相机观测恢复连续密度场和速度场 |

**关联**　[观测参数化](inverse.md#参数化与观测) · [参数辨识与验证](inverse.md#辨识与验证) · [观测重建与控制](learning.md#观测重建与控制) · [体数据与图像](#体数据与图像)

**相关研究者**　[Mengyu Chu](people.md#p-chu-mengyu) · [王华民 Huamin Wang](people.md#p-wang-huamin) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Ming C. Lin](people.md#p-lin-ming) · [Nils Thuerey](people.md#p-thuerey-nils)

### 学习型求解与细节生成

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 压力近似 | Tompson 等（2017）· [Accelerating Eulerian Fluid Simulation with Convolutional Networks](https://proceedings.mlr.press/v70/tompson17a.html) | 由速度散度与几何信息估算压力校正 |
| 体场超分辨率 | Xie 等（2018）· [tempoGAN](https://doi.org/10.1145/3197517.3201304 "tempoGAN: a temporally coherent, volumetric GAN for super-resolution fluid flow") | 时序判别器与输运约束下的高分辨率烟雾生成 |
| 参数化生成 | Kim 等（2019）· [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/ "Deep Fluids: A Generative Network for Parameterized Fluid Simulations") | 由场景和控制参数合成速度场 |
| 潜空间推进 | Wiewel 等（2019）· [Latent Space Physics](https://doi.org/10.1111/cgf.13620 "Latent Space Physics: Towards Learning the Temporal Evolution of Fluid Flow") | 压缩流体状态并预测潜空间中的时间演化 |
| 粒子图网络 | Sanchez-Gonzalez 等（2020）· [Learning to Simulate Complex Physics with Graph Networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html) | 近邻图上的消息传递与粒子动力学预测 |
| 连续卷积 | Ummenhofer 等（2020）· [Lagrangian Fluid Simulation with Continuous Convolutions](https://github.com/isl-org/DeepLagrangianFluids) | 对非规则粒子邻域卷积，预测流体粒子更新 |
| 迭代误差修正 | Um 等（2020）· [Solver-in-the-Loop](https://arxiv.org/abs/2007.00016) | 把学习修正插入数值求解器并展开多步训练 |
| 神经算子 | Li 等（2021）· [Fourier Neural Operator](https://openreview.net/forum?id=c8P9NQVtmnO) | 频域核参数化与 Navier–Stokes 解算子学习 |
| 粒子上采样 | Roy 等（2021）· [Neural UpFlow](https://doi.org/10.1145/3480147 "Neural UpFlow: A Scene Flow Learning Approach to Increase the Apparent Resolution of Particle-Based Liquids") | 学习场景流，提高粒子液体动画的表观分辨率 |
| 神经场与投影 | Jain 等（2024）· [Neural Monte Carlo Fluid Simulation](https://pranav-jain.github.io/projects/nmcfs/index.html) | 神经速度场、几何边界与蒙特卡洛流体求解 |
| 视频细节合成 | Chen 等（2026）· [Fluid Composer: Fluid Detail Composition and Rendering Using Video Diffusion Models](https://doi.org/10.1111/cgf.70300) | 以粗流动生成控制视频，条件扩散模型合成流体细节与外观 |

**团队**　[AI4Science · Caltech](people.md#g-caltech-ai)

**关联**　[状态表示与演化](learning.md#状态表示与演化) · [混合求解](learning.md#混合求解) · [模型评估](learning.md#模型评估) · [数据与基准](#数据与基准)

**相关研究者**　[Kiwon Um](people.md#p-um-kiwon) · [Mengyu Chu](people.md#p-chu-mengyu) · [Nils Thuerey](people.md#p-thuerey-nils) · [Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Anima Anandkumar](people.md#p-anandkumar-anima) · [Zongyi Li](people.md#p-li-zongyi) · [Alvaro Sanchez-Gonzalez](people.md#p-sanchez-gonzalez-alvaro) · [Benjamin Ummenhofer](people.md#p-ummenhofer-benjamin)

## 计算规模与验证

### 自适应与并行计算

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 自适应网格 | Losasso 等（2004）· [Simulating Water and Smoke with an Octree Data Structure](https://physbam.stanford.edu/papers/stanford2004-02.pdf) | 以八叉树加密界面及局部流动区域 |
| 粒子分辨率 | Adams 等（2007）· [Adaptively Sampled Particle Fluids](https://doi.org/10.1145/1276377.1276437) | 按局部细节拆分与合并粒子 |
| 稀疏分页 | Setaluri 等（2014）· [SPGrid](https://doi.org/10.1145/2661229.2661269 "SPGrid: a sparse paged grid structure applied to adaptive smoke simulation") | 用稀疏分页网格组织高分辨率烟雾与多层运算 |
| 粒径连续变化 | Winchenbach 等（2017）· [Infinite Continuous Adaptivity for Incompressible SPH](https://doi.org/10.1145/3072959.3073713) | 粒子尺寸连续变化与邻域更新 |
| 并行压力求解 | Chu 等（2017）· [A Schur Complement Preconditioner](https://doi.org/10.1145/3092818 "A Schur Complement Preconditioner for Scalable Parallel Fluid Simulation") | 域分解、子域界面与并行泊松预条件 |
| 稀疏 GPU 网格 | Wu 等（2018）· [Fast Fluid Simulations with Sparse Volumes on the GPU](https://doi.org/10.1111/cgf.13350) | 稀疏分层体素上的 FLIP 模拟 |
| 分布式模拟 | Mashayekhi 等（2018）· [Distributing Eulerian and Hybrid Fluid Simulations in the Cloud](https://doi.org/10.1145/3173551 "Automatically Distributing Eulerian and Hybrid Fluid Simulations in the Cloud") | 跨节点划分网格与粒子任务，交换子域边界数据 |
| 异步时间步 | Koike 等（2020）· [Asynchronous Eulerian Liquid Simulation](https://doi.org/10.1111/cgf.13907) | 不同网格区域按局部时间步更新 |
| 液面自适应 | Ando、Batty（2020）· [A Practical Octree Liquid Simulator](https://doi.org/10.1145/3386569.3392460 "A practical octree liquid simulator with adaptive surface resolution") | 按液面细节控制局部网格分辨率 |
| 粒子存储 | Winchenbach、Kolb（2020）· [Multi-Level Memory Structures for SPH](https://doi.org/10.1111/cgf.14090 "Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics") | 多分辨率粒子的存储、邻域搜索与绘制 |
| 自适应高单元 | Narita、Kanai（2026）· [Adaptive Optical Layers: Efficient Tall Cell Grids for Liquid Simulation](https://doi.org/10.1111/cgf.70357) | 随液面动态调整细网格层厚度，远离界面处使用纵向合并单元 |

**专题**　[稀疏求解与预条件](solvers.md#线性系统与预条件) · [域分解](solvers.md#多层求解与域分解) · [并行架构](solvers.md#计算架构) · [工具](software.md#线性代数与并行工具)

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Andreas Kolb](people.md#p-kolb-andreas) · [Ken Museth](people.md#p-museth-ken)

### 降阶与谱方法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 样本子空间 | Treuille 等（2006）· [Model Reduction for Real-Time Fluids](https://doi.org/10.1145/1141911.1141962) | 由高维流场样本建立低维速度基 |
| 特征函数 | De Witt 等（2012）· [Fluid Simulation Using Laplacian Eigenfunctions](https://doi.org/10.1145/2077341.2077351) | 用无散特征基离散非线性对流 |
| 重复模拟 | Kim、Delaney（2013）· [Subspace Fluid Re-Simulation](https://doi.org/10.1145/2461912.2461987) | 复用参考模拟的子空间并编辑动力学 |
| 几何降阶 | Liu 等（2015）· [Model-Reduced Variational Fluid Simulation](https://doi.org/10.1145/2816795.2818130) | 变分积分与降维速度表示 |
| 可扩展谱方法 | Cui 等（2018）· [Scalable Laplacian Eigenfluids](https://doi.org/10.1145/3197517.3201352) | 利用模态交互结构降低存储与计算开销 |
| 径向区域 | Cui 等（2021）· [Spiral-Spectral Fluid Simulation](https://doi.org/10.1145/3478513.3480536) | 用螺旋谱基表示圆盘、球体等区域中的流动 |

**关联**　[模型降阶与自适应](solvers.md#模型降阶与自适应) · [可微流体与优化](#可微流体与优化) · [潜空间与滚动预测](learning.md#表示降阶与滚动预测)

### 数据与基准

| 数据或算例 | 数据来源 | 可比较量 |
| --- | --- | --- |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) | 三维溃坝实验、几何文件与测量数据 | 自由液面演化、测点水位与压力 |
| [PySPH 三维溃坝](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | 数值算例脚本 | 粒子间距、边界布置、液体前沿位置 |
| [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) · [论文](https://arxiv.org/abs/2011.10284) | 真实烟羽多视图采集及体场重建 | 观测图像、重建密度与估计速度 |
| [PDEBench](https://github.com/pdebench/PDEBench) · [数据](https://doi.org/10.18419/darus-2986) | 多类偏微分方程数值解 | 逐步预测误差、频段误差、守恒量 |
| [FluidLab](https://fluidlab2023.github.io/) | 流体操作与轨迹优化环境 | 任务目标、优化迭代与计算预算 |
| [Perceptual Evaluation of Liquid Simulation Methods](https://www.cs.cit.tum.de/fileadmin/w00cfj/cg/Research/Publications/2017/um2017sig.pdf) | 液体模拟感知实验 | 观察者判断与数值指标 |

<a name="误差定位"></a>
<a name="对照实验"></a>

### 数值检验

| 问题 | 算例与控制变量 | 观测量 |
| --- | --- | --- |
| 对流 | 周期平移、刚体旋转一周，固定初始标量场与网格 | 回到初始位置后的场误差、峰值和总量变化 |
| 粒子网格传递 | 关闭外力、对流与投影，固定粒子位置，重复 P2G / G2P | 线动量、角动量、动能及仿射场再现误差 |
| 压力投影 | 指定预测速度、固壁通量和线性求解容限 | 压力方程残差、投影后散度、法向通量误差 |
| SPH 不可压缩性 | 静水柱、溃坝，固定粒子间距与核半径 | 内部粒子相对密度偏差、速度散度、压力迭代次数 |
| 自由表面 | 周期形变与逆向恢复，固定界面分辨率 | 体积漂移、界面位置偏差、薄片连通性 |
| 表面张力 | 半径为 R 的静止三维球滴，常表面张力系数 σ | 内外压差与 2σ/R 的偏差、寄生流速 |
| 黏性 | 平板 Couette 流、平面 Poiseuille 流 | 稳态速度剖面与解析解的误差 |
| 涡量与能量 | 周期二维 Taylor–Green 涡、涡环相互作用 | 动能衰减、环量、涡量平方积分 |
| 波传播 | 给定波长、水深与边界，分频带测量 | 相速度、群速度、反射与振幅衰减 |
| 流固双向作用 | 封闭系统内运动刚体，计入外部冲量 | 界面速度差、系统动量收支、液体穿透 |
| 学习与反演 | 未见边界、跨分辨率、多步滚动、留出视角 | 场误差、长期漂移、图像误差、梯度方向导数 |
| 计算成本 | 同一物理时长、硬件与精度目标 | 总耗时、峰值内存、迭代次数、有效自由度 |

**关联**　[误差分解](models.md#误差分解) · [收敛与停止准则](solvers.md#收敛与停止准则) · [数值正确性与感知](models.md#数值正确性与感知) · [复现记录](guide.md#复现记录)

## 文献与实现

<a name="路线与资料"></a>

### 教材与综述

| 作者 | 书目 | 出版信息 |
| --- | --- | --- |
| Bridson | [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 第 2 版，CRC Press |
| Stam | [The Art of Fluid Animation](https://www.routledge.com/The-Art-of-Fluid-Animation/Stam/p/book/9781498700207) · [中译本](https://book.douban.com/subject/30269335/) | CRC Press |
| Kim | [Fluid Engine Development](https://www.routledge.com/Fluid-Engine-Development/Kim/p/book/9781498719926) · [配套文档](https://fluidenginedevelopment.org/documentation/) · [中译本](https://www.aijiaocai.com/textbook/details?textbook_id=8968904) | CRC Press |

| 作者 | 综述 | 期刊与会议 |
| --- | --- | --- |
| Wang 等 | [Physics-Based Fluid Simulation in Computer Graphics: Survey, Research Trends, and Challenges](https://doi.org/10.1007/s41095-023-0368-y) · [全文](https://eprints.bournemouth.ac.uk/39854/7/s41095-023-0368-y.pdf) | Computational Visual Media，2024 |
| Darles 等 | [A Survey of Ocean Simulation and Rendering Techniques in Computer Graphics](https://diglib.eg.org/items/13496d23-2351-443a-bbc9-f07c1510b574) | Computer Graphics Forum，2011 |
| Ihmsen 等 | [SPH Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2014_EG_SPH_STAR.pdf) | Eurographics STAR，2014 |
| Koschier 等 | [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) | Computer Graphics Forum，2022 |
| Ren 等 | [Visual Simulation of Multiple Fluids in Computer Graphics: A State-of-the-Art Report](https://cg.informatik.uni-freiburg.de/publications/2018_JCST_multipleFluids.pdf) | Journal of Computer Science and Technology，2018 |
| Holz 等 | [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) | Computer Graphics Forum，2025 |
| Chen 等 | [Data-Driven Simulation in Fluids Animation: A Survey](https://doi.org/10.1016/j.vrih.2021.02.002) | Virtual Reality & Intelligent Hardware，2021 |

### 课程与讲义

| 课程 | 作者或机构 | 资料 |
| --- | --- | --- |
| Fluid Simulation for Computer Animation | Bridson、Müller-Fischer | [SIGGRAPH 2007 讲义与示例](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) |
| Smoothed Particle Hydrodynamics | Koschier、Bender、Solenthaler、Teschner | [SPH 教程](https://sph-tutorial.physics-simulation.org/) · [课程示例](https://interactivecomputergraphics.github.io/SPH-Tutorial/) |
| The Material Point Method for Simulating Continuum Materials | Jiang 等 | [SIGGRAPH 2016 讲义](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| Fluid Simulation with the Lattice Boltzmann Method | Li 等 | [SIGGRAPH 2026 课程](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) |
| Optimal Transport for Fluid Simulation: New and Old | Lévy、Plateau--Holleville | [SIGGRAPH 2026 课程](https://s2026.conference-schedule.org/presentation/?id=gensub_373&sess=sess188) |
| Multiphysics Simulation Methods in Computer Graphics | Löschner 等 | [Eurographics 课程](https://multi.physics-simulation.org/) |
| Physics-Based Animation of Solids and Fluids | CMU | [15-769](https://www.cs.cmu.edu/~15769-f23/) · [15-763](https://www.cs.cmu.edu/~15763-s26/) |
| 基于物理的计算机动画入门 | 王华民 | [GAMES103](https://games-cn.org/games103/) |
| 图形学流体计算 | 中国科学技术大学暑期课程 | 任博 · [多流体模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) · 刘晓培 · [高性能可视流体计算](https://www.bilibili.com/video/BV1Kf4y157WW?p=9) |

### 开源实现

| 方向 | 实现与示例 |
| --- | --- |
| 交互实验 | [欧拉烟雾](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html) · [PIC / FLIP](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) · [高度场水体](https://matthias-research.github.io/pages/tenMinutePhysics/20-heightFieldWater.html) · [火焰](https://matthias-research.github.io/pages/tenMinutePhysics/21-fire.html) |
| 网格与混合模拟 | [Mantaflow](https://github.com/thunil/mantaflow) · [Jet / Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) · [Shiokaze](https://github.com/ryichando/shiokaze) · [Bridson PCG 求解器](https://www.cs.ubc.ca/~rbridson/fluidsimulation/pcgsolver.tar.gz) |
| SPH | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [PySPH](https://github.com/pypr/pysph) · [diffSPH](https://github.com/tum-pbs/diffSPH) |
| 材料点与耦合 | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| 流映射 | [BiMocq²](https://github.com/ziyinq/Bimocq) · [NFM](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [PFM](https://github.com/pfm-gatech/particle-flow-maps) · [VPFM](https://github.com/pfm-gatech/VPFM) · [LFM](https://github.com/yuchen-sun-cg/lfm) · [Cirrus](https://github.com/wang-mengdi/Cirrus) |
| 连续表示 | [Gaussian Fluids](https://github.com/xjr01/Gaussian-Fluids-Code) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) |
| 可微与学习 | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) · [PDEBench](https://github.com/pdebench/PDEBench) |
| 体数据 | [OpenVDB 与 NanoVDB](https://www.openvdb.org/) · [OpenVDB 源码](https://github.com/AcademySoftwareFoundation/openvdb) |

[现象索引](#现象索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md#流体与连续介质) · [研究者与团队](people.md) · [首页](../README.md)
