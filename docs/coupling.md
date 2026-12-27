# 多物理场耦合与界面

[English](en/coupling.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [专题索引](#专题索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 专题索引

| 系统 | 物理过程 | 几何与求解 |
| --- | --- | --- |
| 刚体、壳、柔性物体与流体 | [不可压缩流与运动固体](#不可压缩流与运动固体) · [粒子与异构离散](#粒子与异构离散) | [计算组织](#计算组织) · [边界条件与交换](#边界条件与交换) · [压力与接触联立](#压力与接触联立) |
| 油、水、气泡、液膜 | [多相流与表面张力](#多相流与表面张力) · [混合物与组分输运](#混合物与组分输运) · [气泡与泡膜](#气泡与泡膜) | [界面追踪](#界面追踪) · [拓扑修改](#拓扑修改) |
| 湿毛发、布料、泥沙 | [毛细作用与接触线](#毛细作用与接触线) · [润湿纤维与多孔介质](#润湿纤维与多孔介质) · [泥沙与多相颗粒](#泥沙与多相颗粒) | [细结构](cloth.md#纱线与织物) · [颗粒](mpm.md#孔隙流与湿颗粒) |
| 热、相变、反应、外场 | [热输运与相变](#热输运与相变) · [反应与燃烧](#反应与燃烧) · [电磁场与力学](#电磁场与力学) | [流体](fluids.md#相变与热输运) · [地貌与植被](terrain.md#生长与风致运动) |
| 多材料与多尺度 | [异质固体与摩擦](#异质固体与摩擦) · [跨尺度与分布式耦合](#跨尺度与分布式耦合) | [断裂与切割](solids.md#断裂与切割) · [粒子与网格](mpm.md#材料点法mpm) |

## 多物理场耦合与相变

### 典型问题

| 系统 | 交换量 | 界面关系与收支 |
| --- | --- | --- |
| 流体与刚体 | 压力、切向应力、刚体线速度与角速度 | 法向速度相容，积分牵引力与力矩 |
| 流体与薄壳 | 两侧压力、剪切与边界速度 | 各侧流体独立，合力由两侧牵引共同决定 |
| 多液体与空气 | 密度、速度、压力、表面张力 | 速度条件、曲率压差和 Marangoni 切向应力 |
| 液体与多孔固体 | 饱和度、孔压、渗流速度、骨架应力 | 孔隙质量、相间阻力和有效应力 |
| 熔化与蒸发 | 温度、相分数、热流与质量通量 | 相变潜热、体积变化及界面推进速度 |
| 异质弹性体 | 位移、界面力与切向滑动 | 黏合、分离、摩擦及接触功 |
| 磁场与材料 | 磁化强度、磁场、力与力矩 | 场随材料分布和形变变化，磁力反馈至动力学 |

**相关研究者**　[Baoquan Chen](people.md#p-chen-baoquan) · [Wei Li](people.md#p-li-wei) · [Stephanie Wang](people.md#p-wang-stephanie)

### 计算组织

| 维度 | 方案 | 耦合操作 |
| --- | --- | --- |
| 反馈 | 单向、双向 | 规定运动或力作为输入，或两侧相互更新 |
| 时间 | 显式交换、子循环、隐式界面迭代 | 上一步外推、同步时刻插值、界面量收敛 |
| 代数系统 | 分区、整体、分块消元 | 子系统独立求解，或组装块矩阵并消去内部自由度 |
| 空间 | 贴体网格、嵌入边界、非匹配离散 | 界面求积、网格切割、力分配与速度插值 |
| 统一表示 | 能量、粒子、约束 | 联合势能、共享邻域或共同约束投影 |

| 组织方式 | 代表工作 | 求解问题 |
| --- | --- | --- |
| 附加质量 | Causin 等（2005）· [Added-Mass Effect in the Design of Partitioned Algorithms for Fluid–Structure Problems](https://doi.org/10.1016/j.cma.2004.12.005) | 轻质结构与不可压缩流显式交换的稳定性 |
| 分区与整体 | Degroote 等（2009）· [Performance of a New Partitioned Procedure versus a Monolithic Procedure in Fluid–Structure Interaction](https://doi.org/10.1016/j.compstruc.2008.11.013) | 子迭代与整体求解的计算代价 |
| 守恒分区 | Akbay 等（2018）· [An extended partitioned method for conservative solid-fluid coupling](https://doi.org/10.1145/3197517.3201345) | 流固子步间的界面交换 |
| 统一粒子 | Macklin 等（2014）· [Unified particle physics for real-time applications](https://doi.org/10.1145/2601097.2601152) | 不同相与材料共享粒子约束框架 |
| 投影求解 | Weiler 等（2016）· [Projective fluids](https://doi.org/10.1145/2994258.2994282) | 流体约束与投影动力学 |
| 接触分裂 | Xie 等（2023）· [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | 用接触代理分开处理固体和流体子问题 |
| 多体与颗粒 | Tasora 等（2016）· [Chrono: An Open Source Multi-physics Dynamics Engine](https://doi.org/10.1007/978-3-319-40361-8_2) | 以动力学引擎组合刚体、柔性体和颗粒模块 |
| 影视制作 | Lesser 等（2022）· [Loki: a unified multiphysics simulation framework for production](https://doi.org/10.1145/3528223.3530058) | 统一的多物理场制作框架 |

**关联**　[时间积分与稳定性](integration.md#时间积分与稳定性) · [数值求解与优化](solvers.md#数值求解与优化)

### 不可压缩流与运动固体

| 离散 | 代表工作 | 运动与载荷 |
| --- | --- | --- |
| 流体刚体 | Takahashi 等（2002）· [The simulation of fluid-rigid body interaction](https://doi.org/10.1145/1242073.1242279) | 刚体运动与流体作用力 |
| 刚性区域 | Carlson 等（2004）· [Rigid fluid: animating the interplay between rigid bodies and fluid](https://doi.org/10.1145/1015706.1015733) | 流体网格内投影出刚体速度 |
| 双面薄壳 | Guendelman 等（2005）· [Coupling water and smoke to thin deformable and rigid shells](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) | 区分薄壳两侧水体或烟气的流量和压力 |
| 变分切割单元 | Batty 等（2007）· [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 在部分充填单元上最小化动能 |
| 双向耦合 | Robinson-Mosher 等（2008）· [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | 以压力冲量联立流体、刚体、变形体和壳 |
| 切向速度 | Robinson-Mosher 等（2009）· [Accurate tangential velocities for solid fluid coupling](https://doi.org/10.1145/1599470.1599500) | 流固边界附近的切向分量重建 |
| 拉格朗日网格 | Clausen 等（2013）· [Simulating liquids and solid-liquid interactions with lagrangian meshes](https://doi.org/10.1145/2451236.2451243) | 随动液体网格与固体接触 |
| 旋涡 | Vines 等（2014）· [Vortical Inviscid Flows with Two-Way Solid-Fluid Coupling](https://doi.org/10.1109/tvcg.2013.95) | 固体运动与无黏涡流的双向影响 |
| 欧拉固体 | Teng 等（2016）· [Eulerian solid-fluid coupling](https://doi.org/10.1145/2980179.2980229) | 在共同空间网格中更新固体和流体 |
| 正定系统 | Zarifi、Batty（2017）· [A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies](https://doi.org/10.1145/3099564.3099572) | 由切割几何构造流体与弹性体的强耦合 |
| 浸入式降阶 | Brandt 等（2019）· [The reduced immersed method for real-time fluid-elastic solid interaction and contact simulation](https://doi.org/10.1145/3355089.3356496) | 低维弹性体、流体与接触自由度 |
| 流映射 | Chen 等（2024）· [Solid-Fluid Interaction on Particle Flow Maps](https://doi.org/10.1145/3687959) | 由粒子流映射更新固液相互作用 |

**相关研究者**　[Christopher Batty](people.md#p-batty-christopher) · [Philip Dutré](people.md#p-dutre-philip) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Tamar Shinar](people.md#p-shinar-tamar) · [Fabian Löschner](people.md#p-loeschner-fabian)

**关联**　[刚体与流体](rigid.md#流体场与破坏) · [游动与飞行](characters.md#游动飞行与被动运动) · [流体与软体控制](learning.md#流体与软体控制)

### 粒子与异构离散

| 离散组合 | 代表工作 | 状态传递 |
| --- | --- | --- |
| 统一粒子 | Solenthaler 等（2007）· [A unified particle model for fluid–solid interactions](https://doi.org/10.1002/cav.162) | 粒子框架内表达材料相态与相互作用 |
| 直接强迫 | Becker 等（2009）· [Direct Forcing for Lagrangian Rigid-Fluid Coupling](https://doi.org/10.1109/tvcg.2008.107) | 由目标边界速度构造约束力 |
| SPH 与刚体 | Akinci 等（2012）· [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | 边界粒子体积、压力和反作用力 |
| 交错无网格 | He 等（2012）· [Staggered meshless solid-fluid coupling](https://doi.org/10.1145/2366145.2366168) | 交错固液变量和界面交换 |
| 流体与有限元 | Yang 等（2012）· [Realtime Two‐Way Coupling of Meshless Fluids and Nonlinear FEM](https://doi.org/10.1111/j.1467-8659.2012.03196.x) | 无网格流体载荷与非线性弹性位移 |
| SPH 与弹性体 | Akinci 等（2013）· [Coupling elastic solids with smoothed particle hydrodynamics fluids](https://doi.org/10.1002/cav.1499) | 流体与变形边界之间的力传递 |
| MLS-MPM | Hu 等（2018）· [A moving least squares material point method with displacement discontinuity and two-way rigid body coupling](https://doi.org/10.1145/3197517.3201293) | 兼容性判据与双向刚体作用 |
| SPH 与 PBD | Abu Rumman 等（2020）· [ISPH–PBD: coupled simulation of incompressible fluids and deformable bodies](https://doi.org/10.1007/s00371-019-01700-y) | 不可压缩投影和变形约束之间的反馈 |
| IQ-MPM | Fang 等（2020）· [IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids](https://doi.org/10.1145/3386569.3392438) | 以界面求积点施加分离条件 |
| 动理学与固体 | Li、Desbrun（2023）· [Fluid-Solid Coupling in Kinetic Two-Phase Flow Simulation](https://doi.org/10.1145/3592138) | 两相分布函数与固体运动 |
| 可微刚体控制 | Li 等（2023）· [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | 通过 SPH 耦合反传至控制量 |

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

**关联**　[SPH 双向动量交换](sph.md#双向动量交换) · [流固耦合](fluids.md#流固耦合) · [梯度检验](inverse.md#梯度检验)

### 压力与接触联立

| 未知量 | 代表工作 | 约束 |
| --- | --- | --- |
| 压力与黏性 | Larionov 等（2017）· [Variational stokes: a unified pressure-viscosity solver for accurate viscous liquids](https://doi.org/10.1145/3072959.3073628) | 联立不可压缩条件、黏性应力及边界 |
| 刚体与粒子压力 | Gissler 等（2019）· [Interlinked SPH Pressure Solvers for Strong Fluid-Rigid Coupling](https://doi.org/10.1145/3284980) | 关联两个压力求解器 |
| 压力、黏性与接触 | Takahashi、Batty（2020）· [Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling](https://doi.org/10.1145/3414685.3417798) | 整体求解流体和刚体的接触约束 |
| 颗粒与刚体 | Takahashi、Batty（2021）· [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | 颗粒内部应力、接触及摩擦 |
| 弹性体与液体 | Takahashi、Batty（2022）· [ElastoMonolith: A Monolithic Optimization-Based Liquid Solver for Contact-Aware Elastic-Solid Coupling](https://doi.org/10.1145/3550454.3555474) | 弹性势、不可压缩性与接触 |
| SPH 与摩擦 | Probst、Teschner（2023）· [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | 粒子流体和刚体接触的整体求解 |
| 润湿与摩擦 | Probst、Teschner（2024）· [Unified Pressure, Surface Tension and Friction for SPH Fluids](https://doi.org/10.1145/3708034) | 统一压力、表面张力和摩擦约束 |

### 异质固体与摩擦

| 对象 | 代表工作 | 耦合方法 |
| --- | --- | --- |
| 杆、壳与体 | Martin 等（2010）· [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | 统一的弹性几何离散 |
| 共维弹塑性 | Jiang 等（2017）· [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | 纤维与织物的方向相关变形和摩擦 |
| 壳与材料点 | Guo 等（2018）· [A material point method for thin shells with frictional contact](https://doi.org/10.1145/3197517.3201346) | 薄壳弹性能与网格摩擦接触 |
| 多种材料 | Han 等（2019）· [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://doi.org/10.1145/3340258) | 材料点混合离散与接触 |
| 库仑摩擦 | Ding、Schroeder（2020）· [Penalty Force for Coupling Materials with Coulomb Friction](https://doi.org/10.1109/tvcg.2019.2891591) | 材料间的惩罚力和滑动 |
| 多维接触 | Li 等（2021）· [Codimensional incremental potential contact](https://doi.org/10.1145/3450626.3459767) | 点、曲线、薄片与体之间的距离势 |
| 刚体与变形体 | Fernández-Fernández 等（2024）· [STARK: A Unified Framework for Strongly Coupled Simulation of Rigid and Deformable Bodies with Frictional Contact](https://doi.org/10.1109/icra57147.2024.10610574) | 耦合势能、刚体自由度与摩擦接触 |
| FEM 与 MPM | Li 等（2024）· [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | 组合两种空间离散与时间推进 |
| 分区与位移截断 | Chen 等（2026）· [Divide and Truncate: A Penetration and Inversion Free Framework for Coupled Multi-physics System](https://doi.org/10.1145/3799902.3811143) | 按互斥区域截断位移，同时限制穿透和单元翻转 |

**相关研究者**　[Anka He Chen](people.md#p-chen-anka)

**关联**　[增量势接触](contact.md#增量势接触ipc) · [材料分离](mpm.md#接触与材料分离)

### 多相流与表面张力

| 界面类型 | 代表工作 | 跨相处理 |
| --- | --- | --- |
| 两相水平集 | Sussman 等（1994）· [A Level Set Approach for Computing Solutions to Incompressible Two-Phase Flow](https://www.sciencedirect.com/science/article/pii/S0021999184711557) | 由水平集确定密度与黏度分布 |
| 跳跃界面 | Hong、Kim（2005）· [Discontinuous fluids](https://doi.org/10.1145/1073204.1073283) | 表示跨相物理量的不连续性 |
| 多区域水平集 | Losasso 等（2006）· [Multiple interacting liquids](https://www.andyselle.com/papers/4/) | 同时更新多个液体区域 |
| 格子动理学 | Li 等（2021）· [Kinetic-Based Multiphase Flow Simulation](https://doi.org/10.1109/tvcg.2020.2972357) | 以分布函数处理多相流中的相互作用 |
| 亚网格分散相 | Mihalef 等（2009）· [Simulation of two‐phase flow with sub‐scale droplet and bubble effects](https://doi.org/10.1111/j.1467-8659.2009.01362.x) | 小液滴和小气泡与主相的交换 |
| MultiFLIP | Boyd、Bridson（2012）· [MultiFLIP for energetic two-phase fluid simulation](https://doi.org/10.1145/2159516.2159522) | 区分两相粒子的速度更新 |
| 非结构网格 | Misztal 等（2014）· [Multiphase Flow of Immiscible Fluids on Unstructured Moving Meshes](https://doi.org/10.1109/tvcg.2013.97) | 用移动网格显式表示互不相溶的界面 |
| 格子玻尔兹曼 | Guo 等（2017）· [A Unified Detail-Preserving Liquid Simulation by Two-Phase Lattice Boltzmann Modeling](https://doi.org/10.1109/tvcg.2016.2532335) | 两相动理学与液面细节 |
| 动理学模型 | Li 等（2022）· [Efficient kinetic simulation of two-phase flows](https://doi.org/10.1145/3528223.3530132) | 两相流中的分布函数 |
| 冲量 GFM | Sun 等（2024）· [An Impulse Ghost Fluid Method for Simulating Two-Phase Flows](https://doi.org/10.1145/3687963) | 在冲量形式的速度更新中处理两相跳跃 |
| 相场 FLIP | Braun 等（2025）· [Adaptive Phase-Field-FLIP for Very Large Scale Two-Phase Fluid Simulation](https://doi.org/10.1145/3730854) | 自适应相场与粒子网格传递 |
| 高密度比 | Bender 等（2026）· [Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios](https://doi.org/10.1111/cgf.70559) | 原始变量形式的多相 SPH |
| 多尺度两相 | Wretborn 等（2026）· [A unified multi-scale method for simulating two-phase immiscible flows](https://alexey.stomakhin.com/research/unifluids.html) | 连接可分辨分层界面和亚网格分散相 |

### 混合物与组分输运

| 描述 | 代表工作 | 耦合变量 |
| --- | --- | --- |
| 界面自由能 | Cahn、Hilliard（1958）· [Free Energy of a Nonuniform System. I. Interfacial Free Energy](https://doi.org/10.1063/1.1744102) | 组分浓度与梯度能 |
| 混合物 SPH | Ren 等（2014）· [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | 组分体积分数与相对漂移 |
| 自由能驱动 | Yang 等（2015）· [Fast multiple-fluid simulation using Helmholtz free energy](https://doi.org/10.1145/2816795.2818117) | Helmholtz 自由能与多流体混合 |
| 混合控制 | He 等（2015）· [Simulation of fluid mixing with interface control](https://doi.org/10.1145/2786784.2786791) | 组分扩散与界面控制 |
| 固液多相 | Yan 等（2016）· [Multiphase SPH simulation for interactive fluids and solids](https://doi.org/10.1145/2897824.2925897) | 粒子相态和材料间相互作用 |
| 无散混合物 | Jiang 等（2020）· [A Divergence‐free Mixture Model for Multiphase Fluids](https://doi.org/10.1111/cgf.14102) | 混合速度散度与分相质量输运 |
| 非平衡相 | Jiang、Lan（2021）· [A Dynamic Mixture Model for Non‐equilibrium Multiphase Fluids](https://doi.org/10.1111/cgf.14403) | 组分动态相对运动 |
| 隐式混合 | Xu 等（2023）· [An Implicitly Stable Mixture Model for Dynamic Multi-fluid Simulations](https://doi.org/10.1145/3610548.3618215) | 耦合相间作用与隐式稳定化 |
| 黏弹多相 | Zhang 等（2024）· [Multiphase Viscoelastic Non‐Newtonian Fluid Simulation](https://doi.org/10.1111/cgf.15180) | 各相黏弹性应力与混合状态 |

**关联**　[多相流与混溶](fluids.md#多相流与混溶) · [多相与非牛顿 SPH](sph.md#多相与非牛顿流体)

**相关研究者**　[Bernhard Braun](people.md#p-braun-bernhard) · [Baoquan Chen](people.md#p-chen-baoquan) · [David Hyde](people.md#p-hyde-david) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [任博 Bo Ren](people.md#p-ren-bo) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Yonghao Yue](people.md#p-yue-yonghao)

### 毛细作用与接触线

| 力与几何 | 代表工作 | 离散 |
| --- | --- | --- |
| 连续表面力 | Brackbill 等（1992）· [A Continuum Method for Modeling Surface Tension](https://www.sciencedirect.com/science/article/pii/002199919290240Y) | 由曲率与颜色场梯度构造体积力 |
| 表面液滴 | Wang 等（2005）· [Water drops on surfaces](https://doi.org/10.1145/1073204.1073284) | 液滴与固体表面相互作用 |
| 粒子黏附 | Akinci 等（2013）· [Versatile surface tension and adhesion for SPH fluids](https://doi.org/10.1145/2508363.2508395) | 液体内聚与固壁附着 |
| 共维表面张力 | Zhu 等（2014）· [Codimensional surface tension flow on simplicial complexes](https://doi.org/10.1145/2601097.2601201) | 薄膜、液丝与体液的单纯复形 |
| 亚网格界面 | Chen 等（2020）· [An extended cut-cell method for sub-grid liquids tracking with surface tension](https://doi.org/10.1145/3414685.3417859) | 扩展切割单元与表面张力 |
| 高表面能 | Hyde 等（2020）· [An implicit updated lagrangian formulation for liquids with large surface energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | 在更新拉格朗日形式中隐式处理表面能 |
| 三相线 | Ruan 等（2021）· [Solid-fluid interaction with surface-tension-dominant contact](https://cfcs.pku.edu.cn/baoquan/docs/2021-08/20210801195259756621.pdf) | 表面张力主导的固液气接触 |
| 变张力 | Chen 等（2021）· [A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients](https://doi.org/10.1145/3450626.3459874) | 接触角、表面张力梯度与动量守恒 |
| 亲水与疏水 | Liu 等（2022）· [Hydrophobic and Hydrophilic Solid-Fluid Interaction](https://doi.org/10.1145/3550454.3555478) | 固体表面润湿性质与液体运动 |
| 隐式粒子力 | Jeske 等（2024）· [Implicit Surface Tension for SPH Fluid Simulation](https://doi.org/10.1145/3631936) | 表面张力与速度联立 |

### 气泡与泡膜

| 尺度 | 代表工作 | 物理约束 |
| --- | --- | --- |
| 气泡群 | Kim 等（2007）· [Simulation of bubbles in foam with the volume control method](https://doi.org/10.1145/1276377.1276500) | 泡内体积与界面运动 |
| 液态泡沫 | Busaryev 等（2012）· [Animating bubble interactions in a liquid foam](https://doi.org/10.1145/2185520.2185559) | 相邻气泡的几何与力 |
| 多重曲面 | Da 等（2015）· [Double bubbles sans toil and trouble: discrete circulation-preserving vortex sheets for soap films and foams](https://doi.org/10.1145/2767003) | 泡膜交汇与环量 |
| 封闭气腔 | Goldade 等（2020）· [Constraint bubbles and affine regions: reduced fluid models for efficient immersed bubbles and flexible spatial coarsening](https://doi.org/10.1145/3386569.3392455) | 用体积约束表示气泡 |
| 可变厚度 | Ishida 等（2020）· [A model for soap film dynamics with evolving thickness](https://doi.org/10.1145/3386569.3392405) | 液膜几何和局部排液 |
| 表面活性剂 | Huang 等（2020）· [Chemomechanical simulation of soap film flow on spherical bubbles](https://doi.org/10.1145/3386569.3392094) | 表面浓度输运和张力梯度 |
| 气泡声学 | Xue 等（2023）· [Improved Water Sound Synthesis using Coupled Bubbles](https://doi.org/10.1145/3592424) | 耦合气泡振荡与辐射声 |
| 尖锐界面 | Wang 等（2025）· [Kinetic Free-Surface Flows and Foams with Sharp Interfaces](https://doi.org/10.1145/3763288) | 在动理学框架中表示自由面与泡沫 |

**关联**　[气泡、泡沫与白水](fluids.md#气泡泡沫与白水) · [物理声音](sound.md#从运动到声信号) · [气泡声学](sound.md#气泡声学)

### 润湿纤维与多孔介质

| 材料 | 代表工作 | 输运与力 |
| --- | --- | --- |
| 多孔体 | Lenaerts 等（2008）· [Porous flow in particle-based fluid simulations](https://doi.org/10.1145/1360612.1360648) | 自由液体与孔隙储液间的输运 |
| 湿毛发 | Rungjiratananon 等（2012）· [Wetting Effects in Hair Simulation](https://doi.org/10.1111/j.1467-8659.2012.03191.x) | 毛发间液体黏聚 |
| 多孔表面 | Patkar、Chaudhuri（2013）· [Wetting of Porous Solids](https://doi.org/10.1109/tvcg.2013.8) | 润湿与内部吸液 |
| 自由液体与毛发 | Fei 等（2017）· [A multi-scale model for simulating liquid-hair interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | 体液、沿发液膜与纤维间液桥 |
| 织物 | Fei 等（2018）· [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | 织物变形、孔隙压力、阻力和液体迁移 |
| 布料染渍 | Wang 等（2018）· [Stain Formation on Deforming Inelastic Cloth](https://doi.org/10.1109/tvcg.2017.2789203) | 织物形变与溶质沉积 |
| 剪切依赖液体 | Fei 等（2019）· [A multi-scale model for coupling strands with shear-dependent liquid](https://doi.org/10.1145/3355089.3356532) | 细丝运动与非牛顿液膜 |
| 多流体渗流 | Ren 等（2021）· [Unified particle system for multiple-fluid flow and porous material](https://doi.org/10.1145/3450626.3459764) | 多液体与多孔材料的粒子表示 |
| 隐式渗流 | Böttcher 等（2025）· [Implicit Incompressible Porous Flow using SPH](https://doi.org/10.1145/3763325) | 孔隙与自由液体的不可压缩约束 |

**相关研究者**　[Stefan Rhys Jeske](people.md#p-jeske-stefan)

### 泥沙与多相颗粒

| 相组成 | 代表工作 | 耦合方式 |
| --- | --- | --- |
| 流体和颗粒 | Lenaerts、Dutré（2009）· [Mixing Fluids and Granular Materials](https://doi.org/10.1111/j.1467-8659.2009.01360.x) | 颗粒接触、相间作用与混合 |
| 湿沙 | Tampubolon 等（2017）· [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | 孔隙率与多组分沙水动量交换 |
| 沉积物 | Gao 等（2018）· [Animating fluid sediment mixture in particle-laden flows](https://doi.org/10.1145/3197517.3201309) | 悬浮与沉降 |
| 渗流与失稳 | Wang 等（2021）· [Visual Simulation of Soil-Structure Destruction with Seepage Flows](https://doi.org/10.1145/3480141) | 土体受力与渗透破坏 |
| 颗粒入格 | Tang 等（2025）· [The Granule-In-Cell Method for Simulating Sand–Water Mixtures](https://doi.org/10.1145/3763279) | 颗粒体积与水相网格交换 |
| 气水沙 | Xiao 等（2026）· [Volume-Preserving LBM-MPM Coupling for Air-Water-Sand Mixtures](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | LBM 与 MPM 间的体积及动量传递 |
| 动态毛细桥 | Xu 等（2026）· [Dynamic Capillary Bonds: A Unified Particle Framework for Multiphase Sand-Water Mixtures](https://doi.org/10.1145/3873961) | 水分分布与颗粒黏聚 |

**相关研究者**　[Bedřich Beneš](people.md#p-benes-bedrich)

### 热输运与相变

| 过程 | 代表工作 | 状态转换 |
| --- | --- | --- |
| 融冰 | Iwasaki 等（2010）· [Fast Particle‐based Visual Simulation of Ice Melting](https://doi.org/10.1111/j.1467-8659.2010.01810.x) | 冰粒子吸热与液态运动 |
| 凝冰 | Im 等（2013）· [A Particle‐Grid Method for Opaque Ice Formation](https://doi.org/10.1111/cgf.12057) | 粒子网格间热量交换与不透明冰的形成 |
| 固液相变 | Stomakhin 等（2014）· [Augmented MPM for phase-change and varied materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | 压力、温度、相分数与本构 |
| 热黏弹性 | Takahashi 等（2014）· [Fast simulation of viscous fluids with elasticity and thermal conductivity using position-based dynamics](https://doi.org/10.1016/j.cag.2014.06.002) | 热传导与流变性质 |
| 蒸发与凝结 | Hochstetter、Kolb（2017）· [Evaporation and condensation of SPH-based fluids](https://doi.org/10.1145/3099564.3099580) | 液相、气相间的质量与热量转移 |
| 烹饪与形变 | Ding 等（2019）· [A thermomechanical material point method for baking and cooking](https://doi.org/10.1145/3355089.3356537) | 温度变化、体积膨胀和材料响应 |
| 黏弹性相变 | Su 等（2021）· [A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change](https://doi.org/10.1145/3450626.3459820) | 热与本构演化的二阶步进 |
| 热喷涂 | Jeske 等（2022）· [Application and benchmark of SPH for modeling the impact in thermal spraying](https://doi.org/10.1007/s40571-022-00459-9) | 液滴撞击、传热与物态演化 |
| 熔池 | Jeske 等（2023）· [Quantitative evaluation of SPH in TIG spot welding](https://doi.org/10.1007/s40571-022-00465-x) | 热源、固液相边界和流动 |
| 辐射换热 | Bati 等（2023）· [Coupling Conduction, Convection and Radiative Transfer in a Single Path-Space: Application to Infrared Rendering](https://doi.org/10.1145/3592121) | 联合传导、对流与辐射传输 |
| 相场 | Tu 等（2024）· [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | 相场变量和弹黏塑性转换 |
| 薄膜冻结 | Liu 等（2025）· [Controllable Complex Freezing Dynamics Simulation on Thin Films](https://doi.org/10.1145/3731170) | 薄层内的冻结前沿与晶体形态 |

### 反应与燃烧

| 系统 | 代表工作 | 反馈 |
| --- | --- | --- |
| 燃烧界面 | Nguyen 等（2002）· [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/) | 火焰前沿传播与燃烧膨胀 |
| 预混火焰 | Hong 等（2007）· [Wrinkled flames and cellular patterns](https://doi.org/10.1145/1239451.1239498) | 火焰褶皱与胞状不稳定性 |
| 表面燃烧 | Jeong、Kim（2013）· [Combustion Waves on the Point Set Surface](https://doi.org/10.1111/cgf.12230) | 表面上的燃烧波传播 |
| 树木 | Pirk 等（2017）· [Interactive Wood Combustion for Botanical Tree Models](https://storage.googleapis.com/pirk.io/papers/Pirk.etal-2017-WoodCombustion.pdf) | 热解、木质几何变化与热流 |
| 林地与建筑 | Wrede 等（2026）· [Flamescapes: Simulating the Wildlandfire Urban Interface](https://doi.org/10.1145/3842518) | 植被和建筑之间的火势蔓延 |

### 电磁场与力学

| 作用 | 代表工作 | 交换量 |
| --- | --- | --- |
| 电场击穿 | Kim、Lin（2007）· [Fast Animation of Lightning Using an Adaptive Mesh](https://www.tkim.graphics/FAST_LIGHTNING/) | 电势分布和放电通道生长 |
| 永磁体 | Thomaszewski 等（2008）· [Magnets in motion](https://doi.org/10.1145/1409060.1409115) | 刚体位姿、磁力与力矩 |
| 磁流体 | Huang 等（2019）· [On the accurate large-scale simulation of ferrofluids](https://doi.org/10.1145/3306346.3322973) | 液面与空间磁场的反馈 |
| 界面磁力 | Huang、Michels（2020）· [Surface-only ferrofluids](https://doi.org/10.1145/3414685.3417799) | 边界形式的磁流体求解 |
| 非线性磁化 | Sun 等（2021）· [A material point method for nonlinearly magnetized materials](https://doi.org/10.1145/3478513.3480541) | 材料点形变和磁化状态 |
| 磁弹性壳 | Chen 等（2022）· [Simulation and optimization of magnetoelastic thin shells](https://doi.org/10.1145/3528223.3530142) | 外场、磁化方向和薄壳形变 |
| 电流环 | Shao 等（2023）· [A Current Loop Model for the Fast Simulation of Ferrofluids](https://doi.org/10.1109/tvcg.2022.3211414) | 磁流体的等效电流表示 |
| 强耦合刚体 | Westhofen 等（2024）· [Strongly Coupled Simulation of Magnetic Rigid Bodies](https://doi.org/10.1111/cgf.15185) | 隐式更新磁力和刚体运动 |
| 网格磁流体 | Ni 等（2024）· [An Induce-on-Boundary Magnetostatic Solver for Grid-Based Ferrofluids](https://doi.org/10.1145/3658124) | 在材料边界上求解磁静力学 |

**关联**　[磁流体](fluids.md#磁流体) · [磁弹性与主动材料](solids.md#主动材料与流固作用) · [机构设计](inverse.md#机构与软体机器人)

### 跨尺度与分布式耦合

| 子系统 | 代表工作 | 转换与同步 |
| --- | --- | --- |
| SPH 与水平集 | Losasso 等（2008）· [Two-Way Coupled SPH and Particle Level Set Fluid Simulation](https://doi.org/10.1109/tvcg.2008.37) | 交换粒子与网格区域的流动 |
| 水体与高度场 | Chentanez 等（2015）· [Coupling 3D Eulerian, Heightfield and Particle Methods for Interactive Simulation of Large Scale Liquid Phenomena](https://doi.org/10.1109/tvcg.2015.2449303) | 三维水体、二维高度和喷雾粒子间的通量 |
| 离散与连续颗粒 | Yue 等（2018）· [Hybrid grains: adaptive coupling of discrete and continuum simulations of granular media](https://doi.org/10.1145/3272127.3275095) | 根据局部运动切换尺度 |
| 湍流与运动物体 | Li 等（2020）· [Fast and scalable turbulent flow simulation with two-way coupling](https://doi.org/10.1145/3386569.3392400) | 可扩展双向流固求解 |
| 波动与三维液体 | Schreck、Wojtan（2022）· [Coupling 3D Liquid Simulation with 2D Wave Propagation for Large Scale Water Surface Animation Using the Equivalent Sources Method](https://doi.org/10.1111/cgf.14478) | 二维波传播与三维局部运动 |
| 跨节点流体与刚体 | Shi 等（2024）· [Adaptive Distributed Simulation of Fluids and Rigid Bodies](https://doi.org/10.1145/3677388.3696334) | 分布式区域分解与耦合 |
| 非线性波 | Wang 等（2026）· [Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows](https://doi.org/10.1145/3842540) | Hamilton 系统中的波浪与三维流动 |

**关联**　[材料间交换](models.md#材料间的交换) · [多速率更新](integration.md#多速率与异步更新) · [并行与负载均衡](solvers.md#并行与负载均衡)

## 界面、边界与拓扑变化

### 界面追踪

| 表示 | 代表工作 | 几何更新 |
| --- | --- | --- |
| 体积分数 VOF | Hirt、Nichols（1981）· [Volume of Fluid (VOF) Method for the Dynamics of Free Boundaries](https://doi.org/10.1016/0021-9991%2881%2990145-5) | 控制体内的相占比与通量 |
| 水平集 | Osher、Sethian（1988）· [Fronts Propagating with Curvature-Dependent Speed: Algorithms Based on Hamilton–Jacobi Formulations](https://doi.org/10.1016/0021-9991%2888%2990002-2) | 以高维函数的零水平集推进界面 |
| 前沿追踪 | Unverdi、Tryggvason（1992）· [A Front-Tracking Method for Viscous, Incompressible, Multi-Fluid Flows](https://www.sciencedirect.com/science/article/pii/002199919290307K) | 显式前沿与固定网格之间传递界面信息 |
| 粒子水平集 | Enright 等（2002）· [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | 以越界粒子修正符号距离场 |
| 误差补偿 | Bojsen-Hansen、Wojtan（2013）· [Liquid surface tracking with error compensation](https://doi.org/10.1145/2461912.2461991) | 由液面追踪的偏差修正输运 |
| 半拉格朗日轮廓 | Li 等（2016）· [Multiphase Interface Tracking with Fast Semi-Lagrangian Contouring](https://doi.org/10.1109/tvcg.2015.2476788) | 多相轮廓平流与重建 |
| 半显式表面 | Yang 等（2019）· [A Semi-Explicit Surface Tracking Mechanism for Multi-Phase Immiscible Liquids](https://doi.org/10.1109/tvcg.2018.2864283) | 多种互不相溶液体的交界 |
| 梯度与参考映射 | Li 等（2023）· [GARM-LS: A Gradient-Augmented Reference-Map Method for Level-Set Fluid Simulation](https://doi.org/10.1145/3618377) | 回溯界面位置及导数 |
| 神经粒子水平集 | Chen 等（2025）· [A Neural Particle Level Set Method for Dynamic Interface Tracking](https://doi.org/10.1145/3730399) | 学习动态界面的粒子辅助表示 |
| 多相距离场 | Galin 等（2026）· [The PhaseTree: Multiphase Signed Distance Fields](https://doi.org/10.1145/3811379) | 多材料区域与有符号距离的层次表示 |

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Christopher Batty](people.md#p-batty-christopher) · [Baoquan Chen](people.md#p-chen-baoquan) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Éric Paquette](people.md#p-paquette-eric) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Greg Turk](people.md#p-turk-greg) · [Chris Wojtan](people.md#p-wojtan-chris) · [Xubo Yang](people.md#p-yang-xubo) · [Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

**团队**　[ISTA Visual Computing](people.md#g-ista)

### 边界条件与交换

| 条件 | 代表离散 | 近界面检查 |
| --- | --- | --- |
| 无穿透与无滑移 | Peskin（2002）· [The Immersed Boundary Method](https://math.nyu.edu/~peskin/papers/acta_numerica.pdf) | 速度插值与边界力分配的功率一致性 |
| 跨界跳跃 | Fedkiw 等（1999）· [A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)](https://doi.org/10.1006/jcph.1999.6236) | 虚拟状态是否再现给定跳跃 |
| 不规则体素 | Roble 等（2005）· [Cartesian grid fluid simulation with irregular boundary voxels](https://doi.org/10.1145/1187112.1187279) | 边界截断处的法向速度与净通量 |
| 固体分离 | Lai 等（2020）· [Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions](https://doi.org/10.1111/cgf.13909) | 单边压力、间隙和相对法向速度 |
| 粒子壁面 | Bender 等（2019）· [Volume Maps: An Implicit Boundary Representation for SPH](https://doi.org/10.1145/3359566.3360077) | 边界体积与核支撑缺失 |
| 内外域耦合 | Ni 等（2026）· [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | 有限体积与边界元之间的场值和法向导数匹配 |
| 开放边界 | Tafuni 等（2018）· [A versatile algorithm for the treatment of open boundary conditions in Smoothed particle hydrodynamics GPU models](https://doi.org/10.1016/j.cma.2018.08.004) | 进出口流量、反射与粒子增删 |

**相关研究者**　[Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Dan Koschier](people.md#p-koschier-dan) · [张心欣 Xinxin Zhang](people.md#p-zhang-xinxin)

### 拓扑修改

| 事件 | 代表工作 | 几何操作 |
| --- | --- | --- |
| 局部分裂与合并 | Wojtan 等（2009）· [Deforming meshes that split and merge](https://doi.org/10.1145/1531326.1531382) | 变形网格与隐式拓扑检测 |
| 显式表面 | Brochu、Bridson（2009）· [Robust Topological Operations for Dynamic Explicit Surfaces](https://doi.org/10.1137/080737617) | 在碰撞检测下更新连通性 |
| 多材料交线 | Da 等（2014）· [Multimaterial mesh-based surface tracking](https://doi.org/10.1145/2601097.2601146) | 带区域标签的非流形表面 |
| 隐式拓扑 | Heiss-Synak 等（2024）· [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | 局部隐式场确定多材料分离与合并 |
| 自适应布料 | Narain 等（2012）· [Adaptive Anisotropic Remeshing for Cloth Simulation](https://escholarship.org/uc/item/5s1775xd) | 改变离散连接、转移材料状态 |
| 步内重网格 | Ferguson 等（2023）· [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | 在弹性接触求解中更新离散 |
| 材料断裂 | Wolper 等（2019）· [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | 随损伤演化产生新的材料边界 |

<a name="实现与耦合检验"></a>

## 数据与基准

| 基准 | 固定输入 | 测量与误差 |
| --- | --- | --- |
| [Turek–Hron 流固基准](https://docs.feelpp.org/toolboxes/latest/fsi/TurekHron/index.html) | 通道、圆柱与弹性尾板，指定入口及材料参数 | 尾端位移、升阻力、振幅与频率 |
| [Hysing 等上升气泡](https://doi.org/10.1002/fld.1934) | 气液密度比、黏度比、张力与初始半径 | 质心、上升速度、圆度与面积 |
| 静滴、液桥、浮针 | 曲率符号、接触角和张力 | Laplace 压差、伪流、接触线与支承力 |
| 轻质浮体 | 流固质量比、步长、子迭代与松弛 | 法向速度差、合冲量、界面功率与残差 |
| 湿织物滴漏 | 孔隙率、毛细压、注液和排出通量 | 内部储液、附着液膜、自由液体与累计流出量 |
| 一维 Stefan 问题 | 热导率、初始温度、相变潜热和边界温度 | 温度剖面、相界位置、总焓与边界热通量 |
| 涡流反转、两滴合并 | 可逆速度场或指定接触事件 | 回到初态的几何误差、分相体积和连通分量数 |
| 跨网格交换 | 固定载荷，改变两侧分辨率及时间步比 | 总力、总力矩、界面两侧功率之和 |

## 教材与综述

| 类别 | 文献 |
| --- | --- |
| 图形学 | Holz 等（2025）· [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |
| 自由表面 | Scardovelli、Zaleski（1999）· [Direct Numerical Simulation of Free-Surface and Interfacial Flow](https://doi.org/10.1146/annurev.fluid.31.1.567) |
| 分区求解 | Degroote（2013）· [Partitioned Simulation of Fluid-Structure Interaction: Coupling Black-Box Solvers with Quasi-Newton Techniques](https://doi.org/10.1007/s11831-013-9085-5) |
| 粒子多相流 | Wang 等（2016）· [An overview of smoothed particle hydrodynamics for simulating multiphase flow](https://doi.org/10.1016/j.apm.2016.06.030) |
| 磁场 | Ni 等（2026）· [Magnetic Modeling and Simulation for Computer Graphics](https://doi.org/10.1111/cgf.70418) |
| 流体动画 | Bridson（2015）· [Fluid Simulation for Computer Graphics](https://doi.org/10.1201/9781315266008) |

## 课程与讲义

- Holz 等（2025）· [Eurographics STAR 报告与讲义](https://multi.physics-simulation.org/)
- Löschner 等（2026）· [Simulation Methods for Multiphysics Phenomena in Visual Computing](https://multi.physics-simulation.org/)
- Jiang 等（2016）· [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)

## 开源实现

| 实现 | 耦合或几何模块 |
| --- | --- |
| [preCICE](https://github.com/precice/precice) · [教程](https://github.com/precice/tutorials) | 分区求解、跨网格映射和界面迭代 |
| [STARK](https://github.com/InteractiveComputerGraphics/stark) | 刚体、弹性体与摩擦接触 |
| [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) | 毛发、织物、液膜与体积液体 |
| [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) | 边界采样、粒子压力和流固交换 |
| [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) · [El Topo 源码](https://github.com/tysonbrochu/eltopo) | 显式表面追踪与拓扑修改 |

[专题索引](#专题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
