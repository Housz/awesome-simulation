# 材料点法与颗粒材料

[English](en/mpm.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [专题索引](#专题索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 专题索引

| 材料与问题 | 模型入口 | 数值方法 |
| --- | --- | --- |
| 连续介质大变形 | [材料点法（MPM）](#材料点法mpm) · [黏弹性与多场材料](#黏弹性与多场材料) | [传递与材料误差](#传递与材料误差) · [求积与网格穿越](#求积与网格穿越) · [时间积分与稳定性](#时间积分与稳定性) |
| 纤维、壳与破损 | [接触与材料分离](#接触与材料分离) · [裂纹与损伤](#裂纹与损伤) | [有限元](solids.md#有限元法fem) · [布料与薄壳](cloth.md#布料与薄壳) |
| 颗粒堆积、料仓、沙柱 | [沙、雪与颗粒材料](#沙雪与颗粒材料) · [离散元与颗粒接触](#离散元与颗粒接触) · [干砂与连续流变](#干砂与连续流变) · [弹塑性与屈服条件](#弹塑性与屈服条件) | [颗粒与连续体转换](#颗粒与连续体转换) · [摩擦接触](contact.md#碰撞检测与接触响应) |
| 雪、泥浆、湿沙 | [雪与雪崩](#雪与雪崩) · [孔隙流与湿颗粒](#孔隙流与湿颗粒) | [地貌演化](terrain.md#地貌演化) · [多物理场耦合](coupling.md#多物理场耦合与相变) |
| 大规模与反问题 | [并行与自适应](#并行与自适应) · [可微模拟与材料辨识](#可微模拟与材料辨识) | [并行计算](solvers.md#降阶自适应与并行计算) · [学习本构](learning.md#材料与本构) |

**相关研究者**　[Gilles Daviet](people.md#p-daviet-gilles) · [高明 Ming Gao](people.md#p-gao-ming) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [David Hyde](people.md#p-hyde-david) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Joseph Teran](people.md#p-teran-joseph) · [Stephanie Wang](people.md#p-wang-stephanie) · [Yonghao Yue](people.md#p-yue-yonghao)

**团队**　[NVIDIA High-Fidelity Physics Research](people.md#g-nvidia)

## 材料点法（MPM）

### 基本结构

| 离散环节 | 状态与算子 | 检查量 |
| --- | --- | --- |
| 材料点 | 质量、体积、位置、速度、形变梯度、塑性历史和内部变量 | 质量与体积的单位，参考构形与当前构形 |
| 粒子到网格 P2G | 形函数加权散射质量和动量，可附加局部仿射速度 | 权重和、一次矩、线动量与角动量 |
| 内力装配 | 用第一类 Piola 应力与参考体积，或 Cauchy 应力与当前体积构造弱式 | 形函数梯度所在构形、应力对称性与功率 |
| 网格更新 | 内外力、压力、接触、摩擦与边界约束 | 有效质量、反力、残差和接触耗散 |
| 网格到粒子 G2P | 回传速度或速度增量，更新位置、速度梯度与形变 | 重复传递的耗散、速度振荡和体积漂移 |
| 本构积分 | 弹性试算、屈服判定、塑性返回与硬化更新 | 屈服残差、塑性体积与不可逆耗散 |

**相关研究者**　[Martin Berzins](people.md#p-berzins-martin) · [Deborah Sulsky](people.md#p-sulsky-deborah)

### 代表文献

| 路线 | 代表工作 | 基本构造 |
| --- | --- | --- |
| 历史变量 | Sulsky 等（1994）· [A particle method for history-dependent materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | 材料点保存内部状态，背景网格承担动量平衡 |
| 固体 PIC | Sulsky 等（1995）· [Application of a particle-in-cell method to solid mechanics](https://doi.org/10.1016/0010-4655%2894%2900170-7) | 用网格形函数离散固体内力 |
| 广义插值 GIMP | Bardenhagen、Kober（2004）· [The Generalized Interpolation Material Point Method](https://www.techscience.com/CMES/v5n6/33378) | 在有限粒子域上积分形函数 |
| 共动粒子域 CPDI | Sadeghirad 等（2011）· [A convected particle domain interpolation technique to extend applicability of the material point method for problems involving massive deformations](https://doi.org/10.1002/nme.3110) | 用随形变演化的粒子域近似积分 |
| 图形学雪模拟 | Stomakhin 等（2013）· [A material point method for snow simulation](https://alexey.stomakhin.com/research/snow.html) | 乘法分解、塑性压实、硬化与半隐式步进 |
| MLS-MPM 与 CPIC | Hu 等（2018）· [A moving least squares material point method with displacement discontinuity and two-way rigid body coupling](https://yuanming.taichi.graphics/publication/2018-mlsmpm/) | 移动最小二乘传递与力离散，按兼容性处理切割和刚体 |
| 混合形式 | Daviet（2026）· [Mixed Material Point Methods for Stiff Elastoplasticity](https://research.nvidia.com/labs/prl/mixed_mpm/) | 比较速度、应力近似空间及近不可压缩约束 |
| 固定求积点 | Feng 等（2026）· [MPM Lite: Linear Kernels and Integration without Particles](https://mpmlite.github.io/) | 把粒子状态重采样至体素求积点，在网格完成内力与步进 |

### 传递与材料误差

| 传递 | 代表工作 | 保留的自由度与误差来源 |
| --- | --- | --- |
| PIC | Harlow（1962）· [The particle-in-cell method for numerical solution of problems in fluid dynamics](https://doi.org/10.2172/4769185) | 插值网格速度，重复平滑削弱小尺度运动 |
| FLIP | Brackbill、Ruppel（1986）· [FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions](https://doi.org/10.1016/0021-9991%2886%2990211-1) | 回传速度增量，粒子高频分量可持续保留 |
| 加权拟合 | Wallstedt、Guilkey（2011）· [A weighted least squares particle‐in‐cell method for solid mechanics](https://doi.org/10.1002/nme.3041) | 用最小二乘重建局部速度场 |
| 高阶插值 | Edwards、Bridson（2012）· [A high‐order accurate particle‐in‐cell method](https://doi.org/10.1002/nme.3356) | 扩展粒子与网格之间的多项式精度 |
| APIC | Jiang 等（2015）· [The affine particle-in-cell method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | 携带仿射速度，在匹配的传递算子下守恒角动量 |
| 角动量守恒 | Jiang 等（2017）· [An Angular Momentum Conserving Affine-Particle-in-Cell Method](https://doi.org/10.1016/j.jcp.2017.02.050) | 仿射粒子与网格间的动量转移条件 |
| PolyPIC | Fu 等（2017）· [A polynomial particle-in-cell method](https://doi.org/10.1145/3130800.3130878) | 扩充粒子携带的局部多项式模态 |
| 分离与耗散 | Fei 等（2021）· [Revisiting integration in the material point method: a scheme for easier separation and less dissipation](https://doi.org/10.1145/3450626.3459678) | 调整积分与传递以减弱非物理黏连 |
| 幂图单元 | Qu 等（2022）· [The power particle-in-cell method](https://doi.org/10.1145/3528223.3530066) | 用加权 Voronoi 单元组织粒子与网格的传递 |

**相关研究者**　[Ron Fedkiw](people.md#p-fedkiw-ron)

**关联**　[PIC、FLIP 与流体动画](fluids.md#粒子与网格传递) · [核插值与 SPH](sph.md#核函数与粒子分布)

### 求积与网格穿越

| 问题 | 代表工作 | 空间离散 |
| --- | --- | --- |
| 求积误差 | Steffen 等（2008）· [Analysis and reduction of quadrature errors in the material point method (MPM)](https://doi.org/10.1002/nme.2360) | 粒子分布变化、网格穿越与光滑基函数 |
| 时空误差 | Steffen 等（2010）· [Decoupling and balancing of space and time errors in the material point method (MPM)](https://doi.org/10.1002/nme.2787) | 分离时间步、网格尺寸与求积误差 |
| 材料界面 | Sadeghirad 等（2013）· [Second‐order convected particle domain interpolation (CPDI2) with enrichment for weak discontinuities at material interfaces](https://doi.org/10.1002/nme.4526) | 二阶共动粒子域与弱不连续增强 |
| 运动学锁定 | Mast 等（2012）· [Mitigating kinematic locking in the material point method](https://doi.org/10.1016/j.jcp.2012.04.032) | 粒子约束密度与网格自由度 |
| 体积锁定 | Coombs 等（2018）· [Overcoming volumetric locking in material point methods](https://doi.org/10.1016/j.cma.2018.01.010) | 对近不可压缩材料修正体积变形 |
| 混合离散 | Iaconeta 等（2019）· [A stabilized mixed implicit Material Point Method for non-linear incompressible solid mechanics](https://doi.org/10.1007/s00466-018-1647-9) | 稳定化的位移与压力耦合 |
| 本质边界条件 | Cortis 等（2018）· [Imposition of essential boundary conditions in the material point method](https://doi.org/10.1002/nme.5606) | 在材料边界施加位移约束 |
| 样条边界 | Bing 等（2019）· [B-spline based boundary conditions in the material point method](https://doi.org/10.1016/j.compstruc.2018.11.003) | B 样条在离散边界处的处理 |
| 总拉格朗日 | de Vaucorbeil 等（2020）· [A Total-Lagrangian Material Point Method for solid mechanics problems involving large deformations](https://doi.org/10.1016/j.cma.2019.112783) | 在参考构形中保持形函数与粒子关联 |
| 局部增强 | Zhu 等（2016）· [Dynamically Enriched MPM for Invertible Elasticity](https://doi.org/10.1111/cgf.12987) | 对极端形变区域补充自由度 |
| 紧支撑核 | Liu 等（2025）· [CK-MPM: A Compact-Kernel Material Point Method](https://doi.org/10.1145/3731155) | 缩小传递模板并控制跨单元误差 |

**相关研究者**　[Wojciech T. Sołowski](people.md#p-solowski-wojciech)

**关联**　[粒子与背景网格](models.md#粒子与背景网格) · [单元求积](solids.md#单元与数值积分) · [时间步与迭代误差](integration.md#时间步与迭代误差)

### 时间积分与稳定性

| 显式更新次序 | 内力计算与应力更新 | 梯度采样 |
| --- | --- | --- |
| USF（Update Stress First） | 在网格动量更新前推进应力，用新应力组装内力 | 取本步初始节点速度梯度 |
| USL（Update Stress Last） | 以旧应力组装内力，网格动量更新后推进应力 | 取动量更新后的节点速度梯度 |
| MUSL（Modified USL） | 先更新粒子速度，再次映射动量到网格后更新应力 | 取二次映射得到的节点速度梯度 |

| 求解路线 | 代表工作 | 数值问题 |
| --- | --- | --- |
| 能量平衡 | Bardenhagen（2002）· [Energy Conservation Error in the Material Point Method for Solid Mechanics](https://doi.org/10.1006/jcph.2002.7103) | 固体 MPM 的离散能量误差 |
| 显式方案 | Wallstedt、Guilkey（2008）· [An evaluation of explicit time integration schemes for use with the generalized interpolation material point method](https://doi.org/10.1016/j.jcp.2008.07.019) | 比较应力更新和速度更新的先后次序 |
| 时间步限制 | Sun 等（2020）· [Effective time step restrictions for explicit MPM simulation](https://doi.org/10.1111/cgf.14101) | 材料波速、粒子运动与显式稳定条件 |
| 稳定性分析 | Bai、Schroeder（2022）· [Stability analysis of explicit MPM](https://doi.org/10.1111/cgf.14620) | 显式传递与力更新的联合稳定性 |
| 隐式积分 | Guilkey、Weiss（2003）· [Implicit time integration for the material point method: Quantitative and algorithmic comparisons with the finite element method](https://doi.org/10.1002/nme.729) | 非线性平衡和切线刚度，与有限元对照 |
| 能量一致性 | Love、Sulsky（2006）· [An energy‐consistent material‐point method for dynamic finite deformation plasticity](https://doi.org/10.1002/nme.1512) | 有限变形塑性动力学中的内力功与时间积分 |
| 隐式动力学 | Sulsky、Kaul（2004）· [Implicit dynamics in the material-point method](https://doi.org/10.1016/j.cma.2003.12.011) | 大变形动力学的隐式迭代 |
| 分层优化 | Wang 等（2020）· [Hierarchical Optimization Time Integration for CFL-Rate MPM Stepping](https://doi.org/10.1145/3386760) | 以多层求解降低隐式步的计算代价 |
| 不可压缩投影 | Kularathna、Soga（2017）· [Comparison of two projection methods for modeling incompressible flows in MPM](https://doi.org/10.1016/s1001-6058%2816%2960750-3) | 比较 MPM 速度场的两种投影 |
| 自由表面 | Zhang 等（2017）· [Incompressible material point method for free surface flow](https://doi.org/10.1016/j.jcp.2016.10.064) | 体积约束与压力边界 |
| 二阶步进 | Su 等（2021）· [A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change](https://doi.org/10.1145/3450626.3459820) | 黏弹性液体、相变与时间离散 |

### 接触与材料分离

| 几何与接触 | 代表工作 | 机制 |
| --- | --- | --- |
| 颗粒接触 | Bardenhagen 等（2000）· [The material-point method for granular materials](https://doi.org/10.1016/s0045-7825%2899%2900338-2) | 在共享背景网格上区分相邻物体的动量和速度 |
| 多材料接触 | Ma 等（2014）· [A new contact algorithm in the material point method for geotechnical simulations](https://doi.org/10.1002/nag.2266) | 区分网格节点上不同材料的速度 |
| 断裂与接触 | Homel、Herbold（2017）· [Field‐gradient partitioning for fracture and frictional contact in the material point method](https://doi.org/10.1002/nme.5317) | 按场梯度划分材料点并处理摩擦 |
| 热摩擦 | Nairn 等（2018）· [Generalized contact and improved frictional heating in the material point method](https://doi.org/10.1007/s40571-017-0168-1) | 界面滑动与摩擦生热 |
| 纱线与毛发 | Jiang 等（2017）· [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | 各向异性弹塑性和纤维间摩擦 |
| 薄壳 | Guo 等（2018）· [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | 细分壳单元与材料点接触 |
| 多材料摩擦 | Han 等（2019）· [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://stephaniewang.page/files/hybrid_mpm_paper.pdf) | 混合表示下的分离与切向约束 |
| 流固共存 | Yan 等（2018）· [MPM simulation of interacting fluids and solids](https://doi.org/10.1111/cgf.13523) | 流体压力与固体应力共同驱动网格运动 |
| 界面求积 | Fang 等（2020）· [IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids](https://doi.org/10.1145/3386569.3392438) | 非黏着界面的强双向流固耦合 |
| 有限元与 MPM | Li 等（2024）· [A Dynamic Duo of Finite Elements and Material Points](https://doi.org/10.1145/3641519.3657449) | 两类自由度间的运动交换 |

### 裂纹与损伤

| 表示 | 代表工作 | 状态与几何 |
| --- | --- | --- |
| 显式裂纹 | Nairn（2003）· [Material Point Method Calculations with Explicit Cracks](https://www.techscience.com/CMES/v4n6/33290) | 裂纹几何与裂面两侧的独立速度场 |
| 黏聚力 | Sulsky、Schreyer（2004）· [MPM simulation of dynamic material failure with a decohesion constitutive model](https://doi.org/10.1016/j.euromechsol.2004.02.007) | 界面牵引随分离衰减 |
| 相场裂纹 | Kakouris、Triantafyllou（2018）· [Material point method for crack propagation in anisotropic media: a phase field approach](https://doi.org/10.1007/s00419-017-1272-7) | 各向异性材料的弥散损伤带 |
| 连续损伤 | Wolper 等（2019）· [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | CD-MPM 中材料软化与动态断裂 |
| 延性断裂 | Wang 等（2019）· [Simulation and Visualization of Ductile Fracture with the Material Point Method](https://doi.org/10.1145/3340259) | von Mises 等屈服判据与软化、裂面可视化 |
| 各向异性损伤 | Wolper 等（2020）· [AnisoMPM: animating anisotropic damage mechanics](https://doi.org/10.1145/3386569.3392428) | 方向相关的破坏与裂纹路径 |
| 破裂设计 | Cao 等（2020）· [Fracture Patterns Design for Anisotropic Models with the Material Point Method](https://doi.org/10.1111/cgf.14129) | 材料各向异性与目标图案 |
| 脆性裂纹 | Fan 等（2022）· [Simulating Brittle Fracture with Material Points](https://doi.org/10.1145/3522573) | 破裂区域的运动分离与裂纹传播 |

**关联**　[断裂与切割](solids.md#可变形固体断裂与切割) · [拓扑修改](coupling.md#拓扑修改)

### 黏弹性与多场材料

| 现象 | 代表工作 | 耦合变量 |
| --- | --- | --- |
| 熔化与凝固 | Stomakhin 等（2014）· [Augmented MPM for phase-change and varied materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | 压力、热量与材料相态 |
| 黏弹性与海绵 | Ram 等（2015）· [A material point method for viscoelastic fluids, foams and sponges](https://doi.org/10.1145/2786784.2786798) | 黏性流动和弹性恢复 |
| 泡沫 | Yue 等（2015）· [Continuum Foam: A Material Point Method for Shear-Dependent Flows](https://doi.org/10.1145/2751541) | 剪切依赖的本构响应 |
| 橡胶与黏塑性 | Fang 等（2019）· [Silly rubber: an implicit material point method for simulating non-equilibrated viscoelastic and elastoplastic solids](https://doi.org/10.1145/3306346.3322968) | 非平衡应力与隐式松弛 |
| 烘焙 | Ding 等（2019）· [A thermomechanical material point method for baking and cooking](https://doi.org/10.1145/3355089.3356537) | 温度变化与材料膨胀变形 |
| 高表面能 | Hyde 等（2020）· [An implicit updated lagrangian formulation for liquids with large surface energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | 表面能与隐式时间积分 |
| 毛细作用 | Chen 等（2021）· [A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients](https://doi.org/10.1145/3450626.3459874) | 表面能、接触角与张力梯度 |
| 磁性材料 | Sun 等（2021）· [A material point method for nonlinearly magnetized materials](https://doi.org/10.1145/3478513.3480541) | 非线性磁化和材料形变 |
| 相场与相变 | Tu 等（2024）· [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | 相场变量、弹性与黏塑性演化 |

**关联**　[材料点法与流体](fluids.md#材料点法与流体) · [相变与热输运](fluids.md#相变与热输运)

**相关研究者**　[Alexey Stomakhin](people.md#p-stomakhin-alexey)

**团队**　[Disney Animation Research](people.md#g-disney)

## 沙、雪与颗粒材料

### 尺度与本构

| 表征 | 变量 | 可对照的现象 |
| --- | --- | --- |
| 离散元 DEM | 粒径与形状、平动与转动、法向和切向作用、黏结历史 | 力链、滚动、筛分、架桥与崩落 |
| 连续颗粒介质 | 压力、剪切率、内摩擦角、屈服面、塑性体积 | 堆积角、剪切带、挤压与塌落 |
| 多相混合物 | 孔隙率、饱和度、固液分相速度、孔压和拖曳 | 渗流、液化、侵蚀与沉积 |
| 雪与黏聚材料 | 密度、硬化、抗拉强度、压实与损伤 | 脚印、雪球破碎、弱层塌陷与雪崩 |
| 混合尺度 | 连续应力、离散粒子、转换区域与通量 | 近景颗粒、远场堆积与相互过渡 |

### 弹塑性与屈服条件

| 本构量或模型 | 屈服与演化 | 材料算例 |
| --- | --- | --- |
| Hencky 应变 | 以弹性主伸长的对数表示主应变，体积与偏量分开计算 | [干砂大形变](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| J2 塑性 | von Mises 等效应力由偏应力第二不变量确定，屈服强度可随塑性历史变化 | [延性变形与破坏](https://doi.org/10.1145/3340259) |
| Drucker–Prager | 屈服强度随围压变化，在主应力空间用圆锥近似摩擦屈服 | [无黏聚砂堆](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| Mohr–Coulomb | 剪切强度由有效法向压应力、内摩擦角和黏聚力决定 | [土坡受震](https://doi.org/10.1002/nme.7383) |
| 黏聚型 Cam-Clay | 在平均应力与偏应力平面上以带帽屈服面表示压实和抗拉强度，随塑性变形硬化或软化 | [多孔雪弱层](https://doi.org/10.1038/s41467-018-05181-w) |
| 雪的主伸长限制 | 约束弹性主伸长，超出部分并入塑性形变，按塑性体积调整弹性参数 | [雪团压实](https://alexey.stomakhin.com/research/snow.html) |

### 离散元与颗粒接触

| 接触模型 | 代表工作 | 颗粒尺度 |
| --- | --- | --- |
| 离散元 | Cundall、Strack（1979）· [A Discrete Numerical Model for Granular Assemblies](https://doi.org/10.1680/geot.1979.29.1.47) | 逐接触更新作用力与颗粒运动 |
| 图形学颗粒 | Bell 等（2005）· [Particle-based simulation of granular materials](https://doi.org/10.1145/1073368.1073379) | 粒子团簇近似不规则颗粒形状 |
| 摩擦与黏聚 | Alduán、Otaduy（2011）· [SPH granular flow with friction and cohesion](https://doi.org/10.1145/2019406.2019410) | SPH 邻域内的摩擦和黏聚 |
| 高细节颗粒 | Ihmsen 等（2013）· [A Lagrangian framework for simulating granular material with high detail](https://doi.org/10.1016/j.cag.2013.04.010) | 拉格朗日粒子与局部颗粒运动 |
| 光滑与非光滑 DEM | Servin 等（2014）· [Examining the smooth and nonsmooth discrete element approaches to granular matter](https://doi.org/10.1002/nme.4612) | 比较有限刚度接触力与非光滑接触约束 |
| 黏结断裂 | Lu 等（2025）· [Implicit Bonded Discrete Element Method with Manifold Optimization](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-discrete-Element.pdf) | 可断连接、旋转自由度与流形优化 |

### 干砂与连续流变

| 模型 | 代表工作 | 应力与运动 |
| --- | --- | --- |
| 料仓卸料 | Więckowski 等（1999）· [A particle-in-cell solution to the silo discharging problem](https://doi.org/10.1002/%28sici%291097-0207%2819990730%2945:9%3C1203::aid-nme626%3E3.0.co%3B2-c) | 粒子网格离散下的颗粒出流 |
| 隐式颗粒 PIC | Cummins、Brackbill（2002）· [An Implicit Particle-in-Cell Method for Granular Materials](https://doi.org/10.1006/jcph.2002.7101) | 隐式处理颗粒介质应力 |
| 流体近似 | Zhu、Bridson（2005）· [Animating sand as a fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | 用摩擦判据识别整体运动区域 |
| μ(I) 流变 | Jop 等（2006）· [A Constitutive Law for Dense Granular Flows](https://www.nature.com/articles/nature04801) | 摩擦系数随惯性数变化 |
| 自由堆积 | Narain 等（2010）· [Free-flowing granular materials with two-way solid coupling](https://doi.org/10.1145/1882261.1866195) | 可分离的颗粒流与刚体双向作用 |
| Drucker–Prager | Klár 等（2016）· [Drucker-prager elastoplasticity for sand animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | 对数应变空间的摩擦屈服与返回映射 |
| 非光滑摩擦 | Daviet、Bertails-Descoubes（2016）· [A semi-implicit material point method for the continuum simulation of granular materials](https://doi.org/10.1145/2897824.2925877) | 半隐式求解连续颗粒的摩擦约束 |
| 整体优化 | Takahashi、Batty（2021）· [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | 同时处理颗粒内部与刚体界面的摩擦约束 |

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Rahul Narain](people.md#p-narain-rahul)

### 颗粒与连续体转换

| 尺度变换 | 代表工作 | 传递内容 |
| --- | --- | --- |
| 多尺度外观 | Meng 等（2015）· [Multi-scale modeling and rendering of granular materials](https://doi.org/10.1145/2766949) | 颗粒几何与体介质外观 |
| 混合颗粒 | Yue 等（2018）· [Hybrid grains: adaptive coupling of discrete and continuum simulations of granular media](https://doi.org/10.1145/3272127.3275095) | 局部自适应地在 DEM 与连续介质之间转换 |
| 多尺度过渡 | Gao 等（2021）· [Simulating Multi-Scale, Granular Materials and Their Transitions With a Hybrid Euler-Lagrange Solver](https://doi.org/10.1109/tvcg.2021.3107597) | 欧拉与拉格朗日模型间的状态转换 |
| 介观非弹性 | Qu 等（2023）· [Power Plastics: A Hybrid Lagrangian/Eulerian Solver for Mesoscale Inelastic Flows](https://doi.org/10.1145/3618344) | 混合离散中的局部塑性流动 |
| 刚性障碍物 | Ceccato 等（2018）· [Impact forces of granular flows on rigid structures: Comparison between discontinuous (DEM) and continuous (MPM) numerical approaches](https://doi.org/10.1016/j.compgeo.2018.07.014) | 用相同结构的冲击载荷对照 DEM 与 MPM |
| 车轮与沙土 | Agarwal 等（2019）· [Modeling of the interaction of rigid wheels with dry granular media](https://doi.org/10.1016/j.jterra.2019.06.001) | 车轮刚体运动和干颗粒阻力 |
| 数值均质化 | Chen 等（2025）· [Numerical Homogenization of Sand from Grain-level Simulations](https://visualcomputing.ist.ac.at/publications/2025/HomogenizedSand/) | 从颗粒级加载试验获取宏观应力响应 |

### 雪与雪崩

| 尺度 | 代表工作 | 过程 |
| --- | --- | --- |
| 局部接触 | [Stomakhin 等（2013）](https://alexey.stomakhin.com/research/snow.html) | 积雪压实、塑性变形和破碎 |
| 弱层破坏 | Gaume 等（2018）· [Dynamic anticrack propagation in snow](https://doi.org/10.1038/s41467-018-05181-w) | 雪层塌陷及动态反裂纹传播 |
| 坡面积雪 | Cordonnier 等（2018）· [Interactive Generation of Time‐evolving, Snow‐Covered Landscapes with Avalanches](https://doi.org/10.1111/cgf.13379) | 积雪演化与地形上的雪崩 |
| 可压缩粒子 | Gissler 等（2020）· [An implicit compressible SPH solver for snow simulation](https://doi.org/10.1145/3386569.3392431) | 可压缩 SPH 的雪材料模型 |
| 粉雪悬浮 | Nascimento 等（2025）· [Digital Animation of Powder-Snow Avalanches](https://doi.org/10.1145/3730862) | 雪崩中的稀相粉雪云 |

### 孔隙流与湿颗粒

| 相组成 | 代表工作 | 界面作用 |
| --- | --- | --- |
| 饱和介质 | Zhang 等（2009）· [Material point method for dynamic analysis of saturated porous media under external contact/impact of solid bodies](https://doi.org/10.1016/j.cma.2008.12.006) | 固体接触加载、骨架变形与孔压 |
| 固液颗粒 | Lenaerts、Dutré（2009）· [Mixing Fluids and Granular Materials](https://doi.org/10.1111/j.1467-8659.2009.01360.x) | 流体与离散颗粒混合 |
| 多组分沙水 | Tampubolon 等（2017）· [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | 孔隙率、相间拖曳和含水沙 |
| 多孔滑坡 | Tran 等（2024）· [MPMICE: A Hybrid MPM-CFD Model for Simulating Coupled Problems in Porous Media. Application to Earthquake-Induced Submarine Landslides](https://doi.org/10.1002/nme.7383) | MPM 骨架、孔隙流与地震扰动 |
| 颗粒入格 | Tang 等（2025）· [The Granule-In-Cell Method for Simulating Sand–Water Mixtures](https://doi.org/10.1145/3763279) | 离散颗粒与网格流体交换动量 |
| 毛细桥 | Xu 等（2026）· [Dynamic Capillary Bonds: A Unified Particle Framework for Multiphase Sand-Water Mixtures](https://doi.org/10.1145/3873961) | 动态液桥与湿颗粒黏聚 |
| 气水沙 | Xiao 等（2026）· [Volume-Preserving LBM-MPM Coupling for Air-Water-Sand Mixtures](https://doi.org/10.1145/3811302) | LBM 与 MPM 的体积保持耦合 |

**相关研究者**　[Gilles Daviet](people.md#p-daviet-gilles) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Jia-Ming Lu](people.md#p-lu-jia-ming) · [Krishna Kumar](people.md#p-kumar-krishna)

**团队**　[Computational Geomechanics · Berkeley](people.md#g-cbgeo)

## 并行与自适应

| 粒度 | 代表工作 | 计算组织 |
| --- | --- | --- |
| 空间自适应 | Gao 等（2017）· [An adaptive generalized interpolation material point method for simulating elastoplastic materials](https://doi.org/10.1145/3130800.3130879) | 大形变区域的网格与粒子分辨率 |
| 区域时间步 | Fang 等（2018）· [A Temporally Adaptive Material Point Method with Regional Time Stepping](https://doi.org/10.1111/cgf.13524) | 子区域按局部稳定限制更新 |
| GPU | Gao 等（2018）· [GPU optimization of material point methods](https://mingg13.github.io/papers/2018_GPU_MPM.pdf) | 粒子排序、网格散射和内存访问 |
| 多 GPU | Wang 等（2020）· [A massively parallel and scalable multi-GPU material point method](https://doi.org/10.1145/3386569.3392442) | 分区、边界同步与负载分配 |
| 并行求解器 | de Vaucorbeil 等（2021）· [Karamelo: an open source parallel C++ package for the material point method](https://doi.org/10.1007/s40571-020-00369-8) | 分布式材料点及材料模型接口 |
| 稀疏分布式网格 | Qiu 等（2023）· [A Sparse Distributed Gigascale Resolution Material Point Method](https://doi.org/10.1145/3570160) | 激活网格块与跨节点计算 |

**关联**　[稀疏存储与装配](solvers.md#稀疏存储与装配) · [区域时间步](integration.md#多速率与异步更新)

## 可微模拟与材料辨识

| 任务 | 代表工作 | 输入输出 |
| --- | --- | --- |
| 自动微分 | Hu 等（2020）· [DiffTaichi: Differentiable Programming for Physical Simulation](https://arxiv.org/abs/1910.00935) | 材料点步进与反向梯度 |
| 软体操控 | Huang 等（2021）· [PlasticineLab: A Soft-Body Manipulation Benchmark with Differentiable Physics](https://arxiv.org/abs/2104.03311) | 控制轨迹与塑性物体目标形状 |
| 本构辨识 | Ma 等（2023）· [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | 从运动恢复材料响应 |
| 降阶应力 | Zong 等（2023）· [Neural Stress Fields for Reduced-order Elastoplasticity and Fracture](https://doi.org/10.1145/3610548.3618207) | 压缩弹塑性与损伤状态 |
| 高斯表示 | Xie 等（2024）· [PhysGaussian: Physics-Integrated 3D Gaussians for Generative Dynamics](https://arxiv.org/abs/2311.12198) | 用材料运动更新高斯中心和协方差 |

**关联**　[材料与系统辨识](inverse.md#材料与系统辨识) · [测量与本构](learning.md#测量与本构) · [流体与粒子求导](inverse.md#流体与粒子求导)

<a name="代表算例"></a>

## 数据与基准

| 算例 | 控制量 | 观测量 |
| --- | --- | --- |
| 一维弹性杆振动 | 相同网格、质量矩阵及时间步，切换 USF、USL 和 MUSL | 动能与应变能交换、相位误差和长时漂移 |
| 匀速平移、刚体旋转 | 仅重复 P2G 和 G2P，改变粒子偏移与核阶数 | 线动量、角动量、动能和速度场重现 |
| 跨网格弹性波 | 相同波长与材料，独立改变步长和每格粒子数 | 相位、应力振荡与误差收敛率 |
| 不可压缩块压缩 | 泊松比、粒子密度、位移边界与压力空间 | 反力、体积比、锁定与压力振荡 |
| 摩擦斜面与两块分离 | 摩擦系数、坡角、接触法向和初速度 | 起滑角、切向冲量、残留黏连 |
| [Lube 等的轴对称颗粒柱坍塌](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/axisymmetric-collapses-of-granular-columns/63A4EB819D115C4BD6123708E454BBE7) | 初始高宽比、粒径、基底粗糙度 | 归一化铺展半径、最终高度与前沿时间序列 |
| 堆积、料仓与直剪 | 级配、孔口、接触参数和围压 | 安息角、流量、堵塞概率与剪胀 |
| [雪层传播试验](https://www.nature.com/articles/s41467-018-05181-w) | 弱层厚度、载荷与初始切口 | 临界长度、传播速度和塌陷位移 |
| [PlasticineLab](https://github.com/hzaskywalker/PlasticineLab) | 相同初态、控制步数和目标几何 | 到目标的误差、梯度方向与训练样本数 |

## 教材与综述

| 类别 | 文献 |
| --- | --- |
| 方法 | Zhang 等（2016）· [The Material Point Method: A Continuum-Based Particle Method for Extreme Loading Cases](https://shop.elsevier.com/books/the-material-point-method/zhang/978-0-12-407716-4) |
| 综述 | de Vaucorbeil 等（2020）· [Material Point Method after 25 Years: Theory, Implementation, and Applications](https://doi.org/10.1016/bs.aams.2019.11.001) |
| 颗粒流 | Forterre、Pouliquen（2008）· [Flows of Dense Granular Media](https://doi.org/10.1146/annurev.fluid.40.111406.102142) |
| 地质灾害 | Soga 等（2016）· [Trends in large-deformation analysis of landslide mass movements with particular emphasis on the material point method](https://doi.org/10.1680/jgeot.15.lm.005) |
| 雪与冰 | Goswami（2024）· [Snow and Ice Animation Methods in Computer Graphics](https://doi.org/10.1111/cgf.15059) |

<a name="课程与实现"></a>

## 课程与讲义

- Jiang 等（2016）· [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)
- Hu 等（2019）· [On Hybrid Lagrangian-Eulerian Simulation Methods](https://yuanming.taichi.graphics/publication/2019-mpm-tutorial/) · [中文短代码讲解](https://zhuanlan.zhihu.com/p/97700605)

## 开源实现

| 项目 | 入口 |
| --- | --- |
| [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) | MLS-MPM、CPIC 与可微材料点示例 |
| [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) | 弹塑性材料与接触求解 |
| [CB-Geo MPM](https://github.com/cb-geo/mpm) | 岩土与连续介质大变形算例 |
| [LAMMPS 颗粒接触](https://docs.lammps.org/pair_granular.html) · [Project Chrono](https://projectchrono.org/) | 颗粒摩擦、黏聚与颗粒刚体相互作用 |

[专题索引](#专题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
