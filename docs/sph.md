# 光滑粒子流体动力学

[English](en/sph.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [专题索引](#专题索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 专题索引

| 现象与任务 | 方法入口 | 对照专题 |
| --- | --- | --- |
| 水体、液滴、飞溅 | [压力与不可压缩性](#压力与不可压缩性) · [表面张力与润湿](#表面张力与润湿) · [薄层与液面重建](#薄层与液面重建) | [自由表面与多尺度](fluids.md#自由表面与多尺度) |
| 高速流、黏性流、旋涡 | [核函数与粒子分布](#核函数与粒子分布) · [黏性与涡量](#黏性与涡量) | [涡旋与湍流](fluids.md#涡旋与湍流) |
| 浮体、壳、吸水材料 | [壁面与开放边界](#壁面与开放边界) · [双向动量交换](#双向动量交换) · [热输运与多孔介质](#热输运与多孔介质) | [多物理场耦合](coupling.md#多物理场耦合与相变) |
| 混合、变形、破裂 | [多相与非牛顿流体](#多相与非牛顿流体) · [弹性体与颗粒](#弹性体与颗粒) | [沙、雪与颗粒材料](mpm.md#沙雪与颗粒材料) |
| 计算规模与控制 | [邻域搜索与自适应](#邻域搜索与自适应) · [控制与可微模拟](#控制与可微模拟) | [粒子与网格传递](fluids.md#粒子与网格传递) · [梯度检验](inverse.md#梯度检验) |

**相关研究者**　[Philip Dutré](people.md#p-dutre-philip) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [Dan Koschier](people.md#p-koschier-dan) · [李胜 Sheng Li](people.md#p-li-sheng) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Matthias Teschner](people.md#p-teschner-matthias) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**团队**　[ETH Zürich · Simulation and Animation](people.md#g-eth) · [Interactive Computer Graphics](people.md#g-icg)

## 粒子离散的适用范围

| 离散对象 | 粒子携带的量 | 邻域或网格运算 |
| --- | --- | --- |
| 经典 SPH | 质量、位置、速度、密度 | 质量加权核求和或积分连续性方程，粒子对交换动量 |
| 位置流体 | 位置、预测位置、约束乘子 | 由邻域密度约束校正位置，再更新速度 |
| 固体 SPH | 参考构形、形变梯度、应力 | 在参考或当前邻域离散位移梯度与内力 |
| 混合求解 | 粒子速度、网格速度与压力 | [IISPH 与 FLIP](#邻域搜索与自适应) · [MPM 传递](mpm.md#传递与材料误差) |
| 液面重建 | 样本中心、核形状与权重 | 重建等值面，核尺度可独立于动力学离散 |

### 核函数与粒子分布

| 问题 | 代表工作 | 离散方法 |
| --- | --- | --- |
| 起源 | Lucy（1977）· [A Numerical Approach to the Testing of the Fission Hypothesis](https://doi.org/10.1086/112164) | 自引力流体的粒子近似 |
| 核插值 | Gingold、Monaghan（1977）· [Smoothed particle hydrodynamics: theory and application to non-spherical stars](https://doi.org/10.1093/mnras/181.3.375) | 以移动采样点重建密度及其空间导数 |
| XSPH | Monaghan（1989）· [On the Problem of Penetration in Particle Methods](https://www.sciencedirect.com/science/article/pii/0021999189900326) | 将邻域相对速度的核平均加入粒子平流速度，抑制流束相互穿透 |
| 紧支撑核 | Wendland（1995）· [Piecewise Polynomial, Positive Definite and Compactly Supported Radial Functions of Minimal Degree](https://doi.org/10.1007/BF02123482) | 不同维数与光滑阶数下的紧支撑径向基 |
| 可变形体 | Desbrun、Gascuel（1996）· [Smoothed Particles: A new paradigm for animating highly deformable bodies](https://doi.org/10.1007/978-3-7091-7486-9_5) | 核加权插值和无网格内力 |
| 交互式动画 | Müller 等（2003）· [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | 分别构造密度、压力梯度、黏性和表面力算子 |
| 人工应力 | Monaghan（2000）· [SPH without a Tensile Instability](https://doi.org/10.1006/jcph.2000.6439) | 在受拉区域引入短程排斥 |
| 配对失稳 | Dehnen、Aly（2012）· [Improving convergence in smoothed particle hydrodynamics simulations without pairing instability: SPH without pairing instability](https://doi.org/10.1111/j.1365-2966.2012.21439.x) | 核的傅里叶性质、Wendland 核与大邻域采样 |
| 一致性 | Litvinov 等（2015）· [Towards consistence and convergence of conservative SPH approximations](https://doi.org/10.1016/j.jcp.2015.08.041) | 粒子求积误差与守恒型梯度的收敛 |
| 核归一化 | Calderon-Sanchez 等（2019）· [A geometric formulation of the Shepard renormalization factor](https://doi.org/10.1016/j.compfluid.2019.02.020) | 截断邻域中的 Shepard 归一化 |
| 一阶导数 | Westhofen 等（2023）· [A comparison of linear consistent correction methods for first-order SPH derivatives](https://doi.org/10.1145/3606933) | 比较线性场重现与梯度修正 |
| 密度扩散 | Antuono 等（2010）· [Free-surface flows solved by means of SPH schemes with numerical diffusive terms](https://doi.org/10.1016/j.cpc.2009.11.002) | 连续性方程中的数值扩散与压力噪声 |
| δ-SPH | Marrone 等（2011）· [δ-SPH Model for Simulating Violent Impact Flows](https://doi.org/10.1016/j.cma.2010.12.016) | 用密度扩散处理强冲击下的非物理压力振荡 |
| 粒子位移 | Lind 等（2012）· [Incompressible smoothed particle hydrodynamics for free-surface flows: A generalised diffusion-based algorithm for stability and validations for impulsive flows and propagating waves](https://doi.org/10.1016/j.jcp.2011.10.027) | 按粒子分布调整采样位置并修正场值 |
| 输运速度 | Adami 等（2013）· [A transport-velocity formulation for smoothed particle hydrodynamics](https://doi.org/10.1016/j.jcp.2013.01.043) | 区分物理动量速度与粒子平流速度 |
| 拉伸失稳 | Sun 等（2018）· [Multi-resolution Delta-plus-SPH with tensile instability control: Towards high Reynolds number flows](https://doi.org/10.1016/j.cpc.2017.11.016) | 多分辨率 δ⁺-SPH 的负压处理 |

**相关研究者**　[Andreas Kolb](people.md#p-kolb-andreas) · [Afonso Paiva](people.md#p-paiva-afonso) · [Greg Turk](people.md#p-turk-greg) · [Xubo Yang](people.md#p-yang-xubo)

**关联**　[核近似与无网格法](models.md#核近似与无网格法) · [粒子邻域与并行](solvers.md#稀疏存储与装配)

## 压力与不可压缩性

| 压力路线 | 代表工作 | 方程与未知量 |
| --- | --- | --- |
| 自由表面 | Monaghan（1994）· [Simulating Free Surface Flows with SPH](https://doi.org/10.1006/jcph.1994.1034) | 弱可压缩液体与自由表面 |
| 投影法 | Cummins、Rudman（1999）· [An SPH Projection Method](https://doi.org/10.1006/jcph.1999.6246) | 由无压预测速度构造压力泊松方程 |
| 弱可压缩 WCSPH | Becker、Teschner（2007）· [Weakly Compressible SPH for Free Surface Flows](https://cg.informatik.uni-freiburg.de/publications/2007_SCA_SPH.pdf) | 由 Tait 状态方程把密度偏差转为压力，人工声速限制显式步长 |
| 预测校正 PCISPH | Solenthaler、Pajarola（2009）· [Predictive-corrective incompressible SPH](https://doi.org/10.1145/1531326.1531346) | 迭代预测密度并累积压力增量 |
| 局部泊松 | He 等（2012）· [Local Poisson SPH For Viscous Incompressible Fluids](https://www.graphics.pku.edu.cn/docs/20180717165117640087.pdf) | 在局部邻域近似压力与黏性耦合 |
| 约束动力学 | Bodin 等（2012）· [Constraint Fluids](https://doi.org/10.1109/tvcg.2011.29) | 以约束力控制密度 |
| 位置约束 PBF | Macklin、Müller（2013）· [Position based fluids](https://blog.mmacklin.com/position-based-fluids/) | 迭代移动粒子以修正密度 |
| 隐式密度 IISPH | Ihmsen 等（2014）· [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | 线性化预测密度对压力的依赖 |
| 散度约束 DFSPH | Bender、Koschier（2015）· [Divergence-free smoothed particle hydrodynamics](https://animation.rwth-aachen.de/publication/054/) | 分步校正速度散度和预测密度误差 |
| 压力右端项 | Cornelis 等（2019）· [An optimized source term formulation for incompressible SPH](https://doi.org/10.1007/s00371-018-1488-8) | 压力系统的源项离散 |
| 压力与黏性 | Liu 等（2022）· [Adapted SIMPLE Algorithm for Incompressible SPH Fluids With a Broad Range Viscosity](https://doi.org/10.1109/tvcg.2021.3055789) | SIMPLE 压力修正与速度迭代 |
| 双粒子 | Liu 等（2024）· [A Dual-Particle Approach for Incompressible SPH Fluids](https://doi.org/10.1145/3649888) | 为压力和速度选择不同的采样位置 |
| 半隐式压力 | He 等（2025）· [A Semi‐Implicit SPH Method for Compressible and Incompressible Flows with Improved Convergence](https://doi.org/10.1111/cgf.70043) | 可压缩与不可压缩流的压力更新 |
| 隐式速度投影 | Kee 等（2026）· [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | 对投影松弛 Jacobi 的固定点更新作隐式化 |

**关联**　[约束投影](integration.md#约束投影与优化框架) · [网格压力投影](fluids.md#压力投影与边界)

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Markus Gross](people.md#p-gross-markus) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara) · [Markus Ihmsen](people.md#p-ihmsen-markus)

## 黏性、边界与耦合

### 黏性与涡量

| 问题 | 代表工作 | 方法 |
| --- | --- | --- |
| 物理黏性 | Flebbe 等（1994）· [Smoothed Particle Hydrodynamics: Physical viscosity and the simulation of accretion disks](https://doi.org/10.1086/174526) | 剪切应力的粒子近似 |
| 隐式黏性 | Takahashi 等（2015）· [Implicit Formulation for SPH‐based Viscous Fluids](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf) | 隐式离散黏性力并求解速度系统 |
| 速度梯度 | Peer 等（2015）· [An implicit viscosity formulation for SPH fluids](https://doi.org/10.1145/2766925) | 由目标速度梯度重建速度 |
| 旋转分量 | Peer、Teschner（2017）· [Prescribed Velocity Gradients for Highly Viscous SPH Fluids with Vorticity Diffusion](https://doi.org/10.1109/tvcg.2016.2636144) | 指定速度梯度并控制涡量 |
| 不可压缩黏性流 | Bender、Koschier（2017）· [Divergence-Free SPH for Incompressible and Viscous Fluids](https://doi.org/10.1109/tvcg.2016.2578335) | 散度与密度约束下的黏性更新 |
| 守恒与耗散 | Weiler 等（2018）· [A Physically Consistent Implicit Viscosity Solver for SPH Fluids](https://doi.org/10.1111/cgf.13349) | 粒子对黏性作用、刚体转动与动量守恒 |
| 局部涡旋 | Zhu 等（2010）· [Creating and Preserving Vortical Details in SPH Fluid](https://www.cs.ubc.ca/~yefan/pg_sph.pdf) | 局部生成涡量并随粒子输运 |
| 微极流体 | Bender 等（2017）· [A micropolar material model for turbulent SPH fluids](https://doi.org/10.1145/3099564.3099578) | 独立角速度与线速度的耦合 |
| 泡沫 | Bender 等（2019）· [Turbulent Micropolar SPH Fluids with Foam](https://doi.org/10.1109/tvcg.2018.2832080) | 微旋转与泡沫细节 |
| 涡量细化 | Liu 等（2021）· [Turbulent Details Simulation for SPH Fluids via Vorticity Refinement](https://doi.org/10.1111/cgf.14095) | 从粗尺度速度补充涡旋细节 |
| 随机采样 | Ye 等（2024）· [Monte Carlo Vortical Smoothed Particle Hydrodynamics for Simulating Turbulent Flows](https://doi.org/10.1111/cgf.15024) | 蒙特卡洛估计与涡量演化 |

### 壁面与开放边界

| 边界表示 | 代表工作 | 边界量 |
| --- | --- | --- |
| 虚粒子 | Schechter、Bridson（2012）· [Ghost SPH for animating water](https://doi.org/10.1145/2185520.2185557) | 补足自由表面和固壁处的核支撑 |
| 压力外推 | Adami 等（2012）· [A generalized wall boundary condition for smoothed particle hydrodynamics](https://doi.org/10.1016/j.jcp.2012.05.005) | 从流体外推固壁压力 |
| 半解析积分 | Ferrand 等（2013）· [Unified semi‐analytical wall boundary conditions for inviscid, laminar or turbulent flows in the meshless SPH method](https://doi.org/10.1002/fld.3666) | 边界截断的核积分及壁面项 |
| 密度图 | Koschier、Bender（2017）· [Density maps for improved SPH boundary handling](https://doi.org/10.1145/3099564.3099565) | 预计算固体对流体密度的贡献 |
| 压力边界 | Band 等（2018）· [Pressure Boundaries for Implicit Incompressible SPH](https://doi.org/10.1145/3180486) | 固壁处的隐式压力 |
| 移动最小二乘 | Band 等（2018）· [MLS pressure boundaries for divergence-free and viscous SPH fluids](https://doi.org/10.1016/j.cag.2018.08.001) | 重建边界压力，处理散度与黏性 |
| 体积图 | Bender 等（2019）· [Volume Maps: An Implicit Boundary Representation for SPH](https://doi.org/10.1145/3359566.3360077) | 隐式几何对应的局部边界体积 |
| 亚粒径几何 | Winchenbach 等（2020）· [Semi-analytic boundary handling below particle resolution for smoothed particle hydrodynamics](https://doi.org/10.1145/3414685.3417829) | 小于采样间距的固壁特征 |
| 管状坐标 | Nogina、Sellán（2026）· [Tube Maps: Fast SPH Boundary Handling with Tubular Coordinates](https://gatc.cs.columbia.edu/projects/tubemaps.html) | 在最近表面点附近估算边界密度 |
| 摩擦 | Bender 等（2020）· [Implicit Frictional Boundary Handling for SPH](https://doi.org/10.1109/tvcg.2020.3004245) | 隐式处理切向相对运动 |
| 入口与出口 | Tafuni 等（2018）· [A versatile algorithm for the treatment of open boundary conditions in Smoothed particle hydrodynamics GPU models](https://doi.org/10.1016/j.cma.2018.08.004) | 缓冲区域内粒子生成、移除与状态指定 |
| 消波边界 | Ni 等（2018）· [A SPH numerical wave flume with non-reflective open boundary conditions](https://doi.org/10.1016/j.oceaneng.2018.06.034) | 控制数值水槽出口的反射 |

### 双向动量交换

| 相互作用 | 代表工作 | 交换机制 |
| --- | --- | --- |
| 薄壳 | Lenaerts、Dutré（2008）· [Unified SPH Model for Fluid-Shell Simulations](https://graphics.cs.kuleuven.be/publications/USPHMFFSS/index.html) | 流体与壳使用统一粒子表示 |
| 刚体 | Akinci 等（2012）· [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | 边界粒子体积加权及反作用力 |
| 弹性体 | Akinci 等（2013）· [Coupling elastic solids with smoothed particle hydrodynamics fluids](https://doi.org/10.1002/cav.1499) | 固体变形与流体压力交换 |
| 布料 | Huber 等（2015）· [Boundary Handling at Cloth–Fluid Contact](https://doi.org/10.1111/cgf.12455) | 薄边界接触与穿漏控制 |
| 强耦合 | Gissler 等（2019）· [Interlinked SPH Pressure Solvers for Strong Fluid-Rigid Coupling](https://doi.org/10.1145/3284980) | 关联液体与刚体的压力解 |
| 接触摩擦 | Probst、Teschner（2023）· [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | 联立刚体接触与流体约束 |
| 运动边界 | Liu 等（2026）· [A Semi‐Analytical Energy Model for Particle‐Based Fluid Simulation Involving Complex Moving Boundaries](https://doi.org/10.1111/cgf.70333) | 以半解析能量模型处理复杂运动边界 |
| 自由表面接触 | Probst、Teschner（2024）· [Unified Pressure, Surface Tension and Friction for SPH Fluids](https://doi.org/10.1145/3708034) | 统一压力、表面张力与摩擦求解 |

**相关研究者**　[Fabian Löschner](people.md#p-loeschner-fabian)

**关联**　[刚体与流体](rigid.md#流体场与破坏) · [流体与异构离散](coupling.md#粒子与异构离散) · [摩擦接触](contact.md#跨介质接触)

### 表面张力与润湿

| 表示 | 代表工作 | 作用量 |
| --- | --- | --- |
| 粒子间力 | Tartakovsky、Meakin（2005）· [Modeling of surface tension and contact angles with smoothed particle hydrodynamics](https://doi.org/10.1103/physreve.72.026301) | 材料对作用参数、界面张力与接触角 |
| 内聚与附着 | Akinci 等（2013）· [Versatile surface tension and adhesion for SPH fluids](https://doi.org/10.1145/2508363.2508395) | 液体内聚、表面曲率与固壁黏附 |
| 粒子分类 | Zorilla 等（2020）· [Accelerating Surface Tension Calculation in SPH via Particle Classification and Monte Carlo Integration](https://doi.org/10.3390/computers9020023) | 限制需要表面力计算的粒子集合 |
| 隐式表面力 | Jeske 等（2024）· [Implicit Surface Tension for SPH Fluid Simulation](https://doi.org/10.1145/3631936) | 在速度更新中处理毛细刚性 |
| 界面分类 | Tang 等（2026）· [Implicit Surface Tension for Incompressible SPH Fluids with Interface Classification](https://doi.org/10.1111/cgf.70658) | 按界面类型构造隐式表面张力 |

### 多相与非牛顿流体

| 材料 | 代表工作 | 离散与本构 |
| --- | --- | --- |
| 密度跳跃 | Hu、Adams（2006）· [A multi-phase SPH method for macroscopic and mesoscopic flows](https://doi.org/10.1016/j.jcp.2005.09.001) | 多相界面的体积权重与压力力 |
| 不可压缩多相流 | Hu、Adams（2007）· [An incompressible multi-phase SPH method](https://doi.org/10.1016/j.jcp.2007.07.013) | 多密度粒子的压力投影 |
| 混合物 | Ren 等（2014）· [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | 组分体积分数与相对漂移速度 |
| 多相固液 | Yan 等（2016）· [Multiphase SPH simulation for interactive fluids and solids](https://doi.org/10.1145/2897824.2925897) | 相组分输运与固液相互作用 |
| 形变与体积 | Ren 等（2022）· [Incompressibility Enforcement for Multiple-Fluid SPH Using Deformation Gradient](https://doi.org/10.1109/tvcg.2021.3062643) | 由形变梯度约束多流体不可压缩性 |
| 高密度比 | Bender 等（2026）· [Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios](https://diglib.eg.org/items/48169c40-2d31-4fdb-95a0-613a825148f4) | 以原始变量联立多相运动 |
| 双密度松弛 | Clavet 等（2005）· [Particle-Based Viscoelastic Fluid Simulation](https://diglib.eg.org/items/7cad7994-b781-40ce-ad04-0bf61dc94279) | 密度与近密度松弛，粒子间弹簧产生黏弹性 |
| 黏弹性 | Takahashi 等（2016）· [Volume preserving viscoelastic fluids with large deformations using position-based velocity corrections](https://doi.org/10.1007/s00371-014-1055-x) | 大形变下的体积保持 |
| 构象张量 | Barreiro 等（2017）· [Conformation constraints for efficient viscoelastic fluid simulation](https://doi.org/10.1145/3130800.3130854) | 以约束形式更新黏弹性状态 |
| 多相流变 | Zhang 等（2024）· [Multiphase Viscoelastic Non‐Newtonian Fluid Simulation](https://doi.org/10.1111/cgf.15180) | 耦合相组分与非牛顿黏弹性 |

**关联**　[非牛顿粒子模型与熔化](https://sites.google.com/icmc.usp.br/apneto/publications) · [磁流体](fluids.md#磁流体) · [多相流与混溶](fluids.md#多相流与混溶)

### 热输运与多孔介质

| 过程 | 代表工作 | 状态量 |
| --- | --- | --- |
| 热传导 | Cleary、Monaghan（1999）· [Conduction Modelling Using Smoothed Particle Hydrodynamics](https://doi.org/10.1006/jcph.1998.6118) | 非均匀导热系数下的热通量 |
| 蒸发凝结 | Hochstetter、Kolb（2017）· [Evaporation and condensation of SPH-based fluids](https://doi.org/10.1145/3099564.3099580) | 气液转换与粒子质量 |
| 焊接 | Jeske 等（2023）· [Quantitative evaluation of SPH in TIG spot welding](https://doi.org/10.1007/s40571-022-00465-x) | 传热、熔池运动与实验量测 |
| 吸液 | Lenaerts 等（2008）· [Porous flow in particle-based fluid simulations](https://doi.org/10.1145/1360612.1360648) | 自由液体与多孔介质之间的液体输运 |
| 不可压缩渗流 | Böttcher 等（2025）· [Implicit Incompressible Porous Flow using SPH](https://doi.org/10.1145/3763325) | 孔隙流动与隐式压力约束 |

**相关研究者**　[Stefan Rhys Jeske](people.md#p-jeske-stefan)

### 弹性体与颗粒

| 模型 | 代表工作 | 离散与材料响应 |
| --- | --- | --- |
| 颗粒 | Alduán、Otaduy（2011）· [SPH granular flow with friction and cohesion](https://doi.org/10.1145/2019406.2019410) | 摩擦与黏聚 |
| 零能模式 | Ganzenmüller（2015）· [An hourglass control algorithm for Lagrangian Smooth Particle Hydrodynamics](https://doi.org/10.1016/j.cma.2014.12.005) | 总拉格朗日形式的沙漏控制 |
| 线弹性 | Peer 等（2018）· [An Implicit SPH Formulation for Incompressible Linearly Elastic Solids](https://doi.org/10.1111/cgf.13317) | 不可压缩固体的隐式求解 |
| 雪 | Gissler 等（2020）· [An implicit compressible SPH solver for snow simulation](https://doi.org/10.1145/3386569.3392431) | 可压缩雪的压力与压实 |
| 共旋弹性 | Kugelstadt 等（2021）· [Fast Corotated Elastic SPH Solids with Implicit Zero-Energy Mode Control](https://doi.org/10.1145/3480142) | 旋转分解和隐式零能模式控制 |
| 超弹性 | Kee 等（2023）· [An Optimization‐based SPH Solver for Simulation of Hyperelastic Solids](https://doi.org/10.1111/cgf.14756) | 形变能的优化求解 |
| 弹塑性断裂 | Probst、Teschner（2026）· [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | St. Venant–Kirchhoff 弹性与不可逆破裂 |

**关联**　[无网格固体](solids.md#无网格欧拉与边界方法) · [离散颗粒](mpm.md#离散元与颗粒接触)

### 薄层与液面重建

| 尺度 | 代表工作 | 表示 |
| --- | --- | --- |
| 气泡与喷雾 | Ihmsen 等（2012）· [Unified spray, foam and air bubbles for particle-based fluids](https://doi.org/10.1007/s00371-012-0697-9) | 从主流场产生并输运次级粒子 |
| 各向异性核 | Yu、Turk（2013）· [Reconstructing surfaces of particle-based fluids using anisotropic kernels](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf) | 邻域协方差确定等值面的核形状 |
| 显式表面 | Yu 等（2012）· [Explicit Mesh Surfaces for Particle Based Fluids](https://doi.org/10.1111/j.1467-8659.2012.03062.x) | 用移动三角网格保留表面特征 |
| 稀疏液丝 | He 等（2014）· [Robust Simulation of Sparsely Sampled Thin Features in SPH-Based Free Surface Flows](https://doi.org/10.1145/2682630) | 保留粒子采样不足的薄层与细丝 |
| 表面检测 | Sandim 等（2016）· [Boundary Detection in Particle‐based Fluids](https://doi.org/10.1111/cgf.12824) | 从粒子分布识别边界样本 |
| 薄膜 | Wang 等（2021）· [Thin-film smoothed particle hydrodynamics fluid](https://doi.org/10.1145/3450626.3459864) | 沿薄层离散粒子运动与膜厚 |

## 邻域搜索与自适应

| 任务 | 代表工作 | 技术 |
| --- | --- | --- |
| GPU 粒子计算 | Kolb、Cuntz（2005）· [Dynamic Particle Coupling for GPU-Based Fluid Simulation](https://www.cg.informatik.uni-siegen.de/de/node/112) | 在图形硬件上计算邻域相互作用 |
| 并行查询 | Ihmsen 等（2011）· [A Parallel SPH Implementation on Multi-Core CPUs](https://doi.org/10.1111/j.1467-8659.2010.01832.x) | 空间排序、近邻索引与并行遍历 |
| 多级存储 | Winchenbach、Kolb（2020）· [Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics](https://doi.org/10.1111/cgf.14090) | 多种支撑半径下的粒子与邻域存储 |
| 八叉树 | Fernández-Fernández 等（2022）· [Fast Octree Neighborhood Search for SPH Simulations](https://doi.org/10.1145/3550454.3555523) | 自适应空间分块与邻域批量查询 |
| 分裂与合并 | Adams 等（2007）· [Adaptively sampled particle fluids](https://doi.org/10.1145/1276377.1276437) | 按局部几何与流动调整采样 |
| 双尺度 | Solenthaler、Gross（2011）· [Two-scale particle simulation](https://doi.org/10.1145/2010324.1964976) | 细节区域与粗尺度模拟交换信息 |
| 连续自适应 | Winchenbach 等（2017）· [Infinite continuous adaptivity for incompressible SPH](https://doi.org/10.1145/3072959.3073713) | 连续改变粒径和局部分辨率 |
| 采样优化 | Winchenbach、Kolb（2021）· [Optimized Refinement for Spatially Adaptive SPH](https://doi.org/10.1145/3363555) | 优化细分后粒子的位置与分布 |
| 时间步 | Violeau、Leroy（2015）· [Optimal time step for incompressible SPH](https://doi.org/10.1016/j.jcp.2015.02.015) | 稳定条件与不可压缩迭代成本 |
| 异步步进 | Reinhardt 等（2017）· [Fully asynchronous SPH simulation](https://doi.org/10.1145/3099564.3099571) | 不同粒子的局部更新时间 |
| 粒子与水平集 | Losasso 等（2008）· [Two-Way Coupled SPH and Particle Level Set Fluid Simulation](https://doi.org/10.1109/tvcg.2008.37) | 在两种表示间双向传递 |
| 网格加速 | Cornelis 等（2014）· [IISPH‐FLIP for incompressible fluids](https://doi.org/10.1111/cgf.12324) | 在混合粒子网格结构中应用隐式压力 |

## 控制与可微模拟

| 任务 | 代表工作 | 输入与输出 |
| --- | --- | --- |
| 回归预测 | Ladický 等（2015）· [Data-driven fluid simulations using regression forests](https://doi.org/10.1145/2816795.2818129) | 用局部邻域特征回归粒子的运动更新 |
| 骨架控制 | Lu 等（2019）· [A Rigging‐Skinning Scheme to Control Fluid Simulation](https://doi.org/10.1111/cgf.13856) | 由骨架和蒙皮驱动流体控制 |
| 动画引导 | Schoentgen 等（2020）· [Particle‐based Liquid Control using Animation Templates](https://doi.org/10.1111/cgf.14103) | 目标模板与流体粒子运动 |
| 观测重建 | Nie 等（2021）· [Fluid Reconstruction and Editing from a Monocular Video based on the SPH Model with External Force Guidance](https://doi.org/10.1111/cgf.14203) | 单目视频到可编辑的粒子流 |
| 可微算子 | Toshev 等（2024）· [JAX-SPH: A Differentiable Smoothed Particle Hydrodynamics Framework](https://arxiv.org/abs/2403.04750) | 在自动微分框架中组织粒子离散和时间推进 |
| 刚体控制 | Li 等（2023）· [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | 由目标刚体运动反传流体作用 |
| 混合学习 | Winchenbach、Thuerey（2026）· [diffSPH: Differentiable Smoothed Particle Hydrodynamics for Hybrid Machine Learning Solutions in Fluid Mechanics](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191) | 可微粒子算子与学习项 |
| 梯度稳定性 | Cao 等（2026）· [End-to-End Differentiable Smoothed Particle Hydrodynamics for Fluid–Rigid Optimization with Gradient Stabilization](https://doi.org/10.1145/3860999) | 流体与刚体的端到端优化 |

**关联**　[粒子图网络](learning.md#粒子与图网络) · [粒子求导](inverse.md#流体与粒子求导) · [反演与梯度](fluids.md#可微流体与优化)

<a name="边界与评测"></a>

## 数据与基准

| 算例 | 控制条件 | 观测量 |
| --- | --- | --- |
| 常量场与线性场 | 内部、近壁、自由面分别取样，改变支撑半径与粒距之比 | 核权重和、一阶矩、梯度重现误差 |
| 收敛序列 | 记粒子间距 Δx、平滑长度 h、核支撑半径 κh，分别测试固定 h/Δx 与 h → 0 且 Δx/h → 0 | 核近似误差、粒子求积误差、邻居数与收敛阶 |
| 弱可压缩与投影 | 固定分辨率，分别改变人工声速、时间步及投影残差容限 | 最大马赫数、相对密度误差、压力噪声和单位模拟时间耗时 |
| 静水柱与移动壁 | 水深、重力、边界粒子层数或体积图分辨率 | 静水压力剖面、残余速度、穿透量 |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) · [PySPH 溃坝脚本](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | 依实验几何设置水柱、障碍物与探针，另列脚本中的初值 | 水位、前沿、测点压力时间序列、冲量 |
| 周期 Taylor–Green 涡 | 黏度、分辨率、步长、压力容差 | 动能衰减、散度与内部密度误差 |
| 静止球滴与座滴 | 半径、界面张力、接触角 | 三维 Laplace 压差 2σ/R、伪流与接触线 |
| 浮体与弹性梁 | 固液密度比、时间步与界面迭代次数 | 浮力、梁端位移、系统线动量与角动量 |
| 自适应与并行 | 相同物理时长、误差容限与初值 | 邻居数分布、重建耗时、迭代数与峰值内存 |
| 可微步进 | 固定邻域的扰动与跨核支撑边界的扰动分开测试 | 方向导数、中心差分、长时梯度范数 |

<a name="综述与实现"></a>

## 教材与综述

| 类别 | 文献 |
| --- | --- |
| 基础 | Monaghan（1992）· [Smoothed Particle Hydrodynamics](https://doi.org/10.1146/annurev.aa.30.090192.002551) |
| 基础 | Monaghan（2005）· [Smoothed particle hydrodynamics](https://doi.org/10.1088/0034-4885/68/8/r01) |
| 方法 | Liu、Liu（2010）· [Smoothed Particle Hydrodynamics (SPH): an Overview and Recent Developments](https://doi.org/10.1007/s11831-010-9040-7) |
| 自由表面 | Violeau、Rogers（2016）· [Smoothed particle hydrodynamics (SPH) for free-surface flows: past, present and future](https://doi.org/10.1080/00221686.2015.1119209) |
| 多相流 | Wang 等（2016）· [An overview of smoothed particle hydrodynamics for simulating multiphase flow](https://doi.org/10.1016/j.apm.2016.06.030) |
| 数值分析 | Vacondio 等（2021）· [Grand challenges for Smoothed Particle Hydrodynamics numerical schemes](https://doi.org/10.1007/s40571-020-00354-1) |
| 图形学 | Ihmsen 等（2014）· [SPH Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2014_EG_SPH_STAR.pdf) |
| 图形学 | Koschier 等（2022）· [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) |

## 课程与讲义

- Koschier、Bender、Solenthaler、Teschner · [Eurographics SPH 教程](https://sph-tutorial.physics-simulation.org/) · [课程示例](https://interactivecomputergraphics.github.io/SPH-Tutorial/)
- Interactive Computer Graphics · [物理模拟交互讲义](https://interactivecomputergraphics.github.io/physics-simulation/)
- SPHERIC · [Grand Challenges](https://www.spheric-sph.org/grand-challenges)

## 开源实现

| 工具 | 模块 |
| --- | --- |
| [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [CompactNSearch](https://github.com/InteractiveComputerGraphics/CompactNSearch) | 多种压力、黏性与边界方案，邻域搜索 |
| [PySPH](https://github.com/pypr/pysph) · [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) | 方程与算例、CPU 和 GPU 自由表面模拟 |
| [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) | 流体、固体与多物理场 |
| [diffSPH](https://github.com/tum-pbs/diffSPH) · [JAX-SPH](https://github.com/tumaer/jax-sph) | 可微流动与混合学习 |

[专题索引](#专题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
