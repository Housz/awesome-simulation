# 代码、引擎与工具

[English](en/software.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **模拟器与算法**　[刚体与多体](#刚体与多体) · [变形体与接触](#变形体与接触) · [流体与连续介质](#流体与连续介质) · [自然现象与角色](#自然现象与角色) · [可微与学习型模拟](#可微与学习型模拟)
- **实验与实现**　[专题实现与实验数据](#专题实现与实验数据) · [几何与空间离散](#几何与空间离散) · [线性代数与并行工具](#线性代数与并行工具) · [制作与实验环境](#制作与实验环境)

## 刚体与多体

| 任务 | 引擎或算法库 | 可直接比较的对象 |
| --- | --- | --- |
| 二维堆叠与碰撞 | [Box2D](https://box2d.org/) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | 接触流形、逐次冲量、子步与柔性约束 |
| 三维实时刚体 | [Bullet / PyBullet](https://github.com/bulletphysics/bullet3) · [ODE](https://ode.org/) · [ReactPhysics3D](https://www.reactphysics3d.com/) · [Jolt](https://github.com/jrouwe/JoltPhysics) | 碰撞形状、关节、堆叠与休眠 |
| 关节动力学 | [Pinocchio](https://github.com/stack-of-tasks/pinocchio) · [RBDL](https://github.com/rbdl/rbdl) · [RigidBodyDynamics.jl](https://github.com/JuliaRobotics/RigidBodyDynamics.jl) · [GEAR](https://github.com/junggon/gear) | 固定关节树的质量矩阵、偏置项、正逆动力学 |
| 机械系统与控制 | [DART](https://dartsim.github.io/index.html) · [MuJoCo](https://mujoco.org/) · [Drake](https://drake.mit.edu/) | 多体约束、执行器、接触与控制输入 |
| 肌骨与车辆 | [Simbody](https://github.com/simbody/simbody) · [OpenSim](https://github.com/opensim-org/opensim-core) · [Project Chrono](https://projectchrono.org/) | 肌肉骨骼、车辆、轮地与颗粒接触 |
| 并行模拟 | [PhysX](https://github.com/NVIDIA-Omniverse/PhysX) · [Newton](https://github.com/newton-physics/newton) · [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp) | 约束批处理、同构场景并行与设备端状态 |
| 统一粒子 | [FleX，历史项目](https://developer.nvidia.com/flex) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) | 粒子邻域、刚体形状约束与布料联动 |

**关联**　[多体表示](rigid.md#多体表示) · [接触迭代](solvers.md#接触迭代) · [控制与运动评估](characters.md#控制与运动评估)

## 变形体与接触

### 弹性、布料与杆

| 任务 | 软件 | 计算对象 |
| --- | --- | --- |
| 弹性离散 | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) | 单元形变、应力导数、稀疏组装与时间推进 |
| 多物理有限元 | [FEniCSx](https://fenicsproject.org/) · [MFEM](https://mfem.org/) · [SOFA](https://www.sofa-framework.org/) | 弱形式、高阶离散、场景组件与交互 |
| 投影方法 | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | 距离、弯曲、体积等约束与柔度 |
| 布料 | [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [OpenCloth](https://github.com/mmmovania/opencloth) · [BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) | 动态重网格、布面算法实例、B 样条薄壳 |
| 曲线与网壳 | [DisMech](https://github.com/structurescomp/dismech-rods) · [ElasticRods](https://github.com/jpanetta/ElasticRods) | 杆的弯曲、扭转、连接与弹性网壳 |
| 湿润细结构 | [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) | 发丝液流、纱线吸液与结构形变 |

### 几何检测与接触求解

| 环节 | 软件 | 输入或输出 |
| --- | --- | --- |
| 距离与相交 | [FCL](https://github.com/flexible-collision-library/fcl) · [libccd](https://github.com/danfis/libccd) | 几何体距离、凸体分离或相交 |
| 连续碰撞检测 | [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/) · [CCD-Wrapper](https://github.com/Continuous-Collision-Detection/CCD-Wrapper) | 给定点面、边边轨迹的碰撞查询 |
| 接触构件 | [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) | 候选对、最小距离、势垒、摩擦与导数 |
| 完整求解 | [IPC](https://github.com/ipc-sim/IPC) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) | 体网格、刚体轨迹、壳与线状单元的接触步进 |
| 多体与并行 | [GPU IPC](https://github.com/KemengHuang/GPU_IPC) · [libuipc](https://github.com/spiriMirror/libuipc) · [Stark](https://github.com/InteractiveComputerGraphics/stark) | GPU 接触计算、统一模拟与能量组装 |

**关联**　[有限元](solids.md#有限元法fem) · [布料与薄壳](cloth.md#布料与薄壳) · [杆与毛发](cloth.md#杆与毛发) · [几何检测](contact.md#几何检测) · [增量势接触](contact.md#增量势接触ipc) · [PBD 与 XPBD](integration.md#pbd-与-xpbd)

## 流体与连续介质

### 网格、传递与输运

| 任务 | 软件或代码 | 对照内容 |
| --- | --- | --- |
| 网格与自由表面 | [Fluid Engine Dev / Jet](https://github.com/doyubkim/fluid-engine-dev) · [Mantaflow](https://github.com/thunil/mantaflow) · [Shiokaze](https://github.com/ryichando/shiokaze) | MAC 网格、压力投影、FLIP 粒子和自适应网格 |
| 有限体积 | [OpenFOAM](https://openfoam.org/) · [Basilisk](https://basilisk.fr/) | 守恒通量、多相流、界面与网格细化 |
| 动理学 | [OpenLB](https://www.openlb.net/) · [LBM Taichi](https://github.com/hietwll/LBM_Taichi) | 离散速度、碰撞、迁移与固壁条件 |
| 流映射 | [BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) | 前后向映射、速度历史和粒子状态 |
| 映射与细节 | [VPFM](https://github.com/pfm-gatech/VPFM) · [LFM](https://github.com/yuchen-sun-cg/lfm) · [Cirrus](https://github.com/wang-mengdi/Cirrus) | 涡量、流映射与流动细节 |
| 连续表示 | [Gaussian Fluids](https://github.com/xjr01/Gaussian-Fluids-Code) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) | 高斯表示与基于点邻域的学习 |
| 算例与论文 | [PhysBAM 与 Stanford 论文资料](https://physbam.stanford.edu/) | 固液耦合、燃烧、自由表面与形变 |

### 光滑粒子、材料点与耦合

| 任务 | 实现 | 对照内容 |
| --- | --- | --- |
| SPH 与邻域 | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [CompactNSearch](https://github.com/InteractiveComputerGraphics/CompactNSearch) | 压力求解、边界采样与邻域搜索 |
| SPH 自由表面 | [PySPH](https://github.com/pypr/pysph) · [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) | 算例脚本、水槽、波浪与固体作用 |
| 多介质粒子 | [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) | 流体、弹性体和界面双向交换 |
| 材料点法 | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [MLS-MPM 示例](https://github.com/yuanming-hu/taichi_mpm/blob/master/mls-mpm88.cpp) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) | 应力更新、粒子网格传递、弹塑性与大变形 |
| 岩土与颗粒 | [CB-Geo MPM](https://github.com/cb-geo/mpm) · [GeoTaichi](https://github.com/Yihao-Shi/GeoTaichi) · [LAMMPS](https://www.lammps.org/) | 土体滑移、连续体与离散颗粒、接触网络 |
| 分区耦合 | [preCICE](https://precice.org/) · [耦合教程](https://github.com/precice/tutorials) | 界面数据映射、时间窗口、子迭代与残差 |

**关联**　[流体实现](fluids.md#开源实现) · [粒子与网格传递](fluids.md#粒子与网格传递) · [流映射](fluids.md#流映射flow-maps) · [SPH](sph.md) · [MPM](mpm.md) · [多物理场](coupling.md#计算组织)

## 自然现象与角色

| 专题 | 实现或环境 | 输入与输出 |
| --- | --- | --- |
| [地貌演化](terrain.md#地貌演化) | [Fastscape](https://github.com/fastscape-lem/fastscape) · [Landlab](https://github.com/landlab/landlab) | 高程、抬升与水系，河网、侵蚀和沉积 |
| [植被与枝条](terrain.md#生长与风致运动) | [L-Py](https://github.com/openalea/lpy) · [PlantGL](https://github.com/openalea/plantgl) · [DisMech](https://github.com/structurescomp/dismech-rods) | 分枝重写、器官几何与弹性杆系 |
| [接触发声](sound.md) | [ModalSound](https://github.com/cxzheng/ModalSound) · [PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) · [Clatter](https://github.com/alters-mit/clatter) | 材料、碰撞与滑动事件合成音频 |
| [流体声](sound.md#从运动到声信号) | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) | 气泡形状与振动频率 |
| [声学传播](sound.md#模态传播与重建) | [pyroomacoustics](https://github.com/LCAV/pyroomacoustics) · [Steam Audio](https://github.com/ValveSoftware/steam-audio) | 房间脉冲响应、遮挡与空间化 |
| [角色模仿](characters.md#动力学与控制) | [DeepMimic](https://github.com/xbpeng/DeepMimic) · [ProtoMotions](https://github.com/NVlabs/ProtoMotions) · [ProtoMotions 实验文档](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) | 动捕片段、目标姿态、策略与状态轨迹 |
| [肌骨动力学](characters.md#软组织与仿生) | [OpenSim](https://github.com/opensim-org/opensim-core) · [Moco](https://github.com/opensim-org/opensim-moco) | 关节与肌肉模型、逆动力学和最优控制 |
| [控制环境](characters.md#实现与对照实验) | [dm_control](https://github.com/google-deepmind/dm_control) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) | 动作接口、任务奖励与批量训练 |

## 可微与学习型模拟

| 研究对象 | 实现 | 可比较量 |
| --- | --- | --- |
| 程序微分 | [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [NVIDIA Warp](https://nvidia.github.io/warp/) · [JAX](https://github.com/jax-ml/jax) | 核函数、时间循环的梯度与显存 |
| 刚体与关节 | [Tiny Differentiable Simulator](https://github.com/bulletphysics/tiny-differentiable-simulator) · [Brax](https://github.com/google/brax) · [Nimble](https://github.com/keenon/nimblephysics) | 状态雅可比、控制梯度与接触切换 |
| 固体与衣物 | [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) · [JAX-FEM](https://github.com/deepmodeling/jax-fem) | 材料、形状、边界输入与轨迹损失 |
| 网格流体 | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [JAX-CFD](https://github.com/google/jax-cfd) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) | 速度、密度和自由表面的目标误差 |
| 粒子流体 | [diffSPH](https://github.com/tum-pbs/diffSPH) · [JAX-SPH](https://github.com/tumaer/jax-sph) | 核函数、压力与邻域变化对梯度的影响 |
| 网格与粒子网络 | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [Graph Network Simulator](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) | 连接关系、消息传递、滚动误差与跨场景预测 |
| 材料与形变 | [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [NeDO](https://github.com/zhojyu/nedo) | 神经布料变形场、形变体迭代优化 |
| 偏微分方程 | [NeuralOperator](https://github.com/neuraloperator/neuraloperator) · [DeepXDE](https://github.com/lululxvi/deepxde) · [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) | 算子学习、方程残差与跨分辨率误差 |

**关联**　[参数辨识](inverse.md#辨识与验证) · [梯度检验](inverse.md#梯度检验) · [滚动预测](learning.md#表示降阶与滚动预测) · [模型评估](learning.md#模型评估)

## 专题实现与实验数据

### 几何、接触与结构

| 数据、算例或复现材料 | 类型 | 复现实验 |
| --- | --- | --- |
| [Thingi10K](https://ten-thousand-models.appspot.com/) · [ABC](https://deep-geometry.github.io/abc-dataset/) | 打印网格与 CAD 几何 | 表面缺陷、体网格生成成功率、单元质量 |
| [多面体离散评测](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | 离散方法对照研究 | 固定解析场与精度指标，比较单元类型和计算成本 |
| [CCD 基准](https://continuous-collision-detection.github.io/) · [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/) | 点面与边边轨迹查询 | 退化输入、漏检、保守误判与单次查询时间 |
| [IPC](https://github.com/ipc-sim/IPC) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) | 体、壳、线模拟算例 | 最小间距、穿透、非线性迭代数、时间步截断 |
| [CLOTH3D](https://github.com/hbertiche/CLOTH3D) · [ClothCap](https://doi.org/10.1145/3072959.3073711) | 合成服装序列、真实穿衣捕获研究 | 身体与服装配准、形变、褶皱和穿插 |
| [SimBenchmark](https://leggedrobotics.github.io/SimBenchmark/) · [ContactBench](https://github.com/Simple-Robotics/contactbench) | 刚体引擎与摩擦接触对照 | 速度、滑移、约束违反与每步耗时 |
| [Tet vs. Hex](https://github.com/polyfem/tet-vs-hex) · [Scalable CCD](https://continuous-collision-detection.github.io/scalable_ccd/) | 体单元评测与连续碰撞测试 | 前者比较精度与自由度，后者比较保守性、并行规模和耗时 |
| [Benchmarking the Sim-to-Real Gap in Cloth Manipulation](https://github.com/dblanm/benchmarking_cloth) | 真实与合成布料操作 | 不同动作与材料条件下的布面误差 |
| [SuiteSparse Matrix Collection](https://sparse.tamu.edu/) | 稀疏矩阵与问题元数据 | 固定矩阵、右端项和残差容限，分列构建与求解耗时 |

### 流体、材料与界面

| 数据或实验 | 类型 | 观测量 |
| --- | --- | --- |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) · [PySPH 溃坝算例](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | 三维溃坝实验与数值脚本，分别记录初始几何 | 液面、水位、测点压力和前沿速度 |
| [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) | 烟羽多视图实验与体场重建 | 留出视角图像、重建密度、估计速度 |
| [Turek–Hron](https://doi.org/10.1007/3-540-34596-5_15) | 流过圆柱与柔性板的数值基准 | 板端振幅、频率、升力、阻力 |
| [PDEBench](https://github.com/pdebench/PDEBench) · [数据](https://doi.org/10.18419/darus-2986) | 偏微分方程数值解 | 场误差、守恒误差与分频段误差 |
| [The Well](https://github.com/PolymathicAI/the_well) · [论文](https://arxiv.org/abs/2412.00568) | 多物理系统数值轨迹 | 跨系统泛化、变量与分辨率迁移 |
| [LagrangeBench](https://github.com/tumaer/lagrangebench) | 拉格朗日流体学习基准 | 粒子轨迹、邻域演化与长时稳定性 |
| [PlasticineLab](https://github.com/hzaskywalker/PlasticineLab) · [FluidLab](https://fluidlab2023.github.io/) | 材料塑形与流体操作任务 | 目标几何差异、任务成功率、优化迭代与样本成本 |

### 运动、声音与地貌

| 资源 | 数据来源 | 可比较量 |
| --- | --- | --- |
| [CMU Motion Capture](http://mocap.cs.cmu.edu/) · [AMASS](https://amass.is.tue.mpg.de/) | 骨架动捕、统一人体参数化 | 重定向后关节轨迹、足滑与姿态误差 |
| [AddBiomechanics](https://addbiomechanics.org/) | 运动学、测力与肌骨模型 | 标记点残差、地面反力、关节力矩 |
| [MyoSuite](https://github.com/MyoHub/myosuite) · [MASS](https://github.com/lsw9021/MASS) · [LocoMuJoCo](https://arxiv.org/abs/2311.02496) | 肌骨控制与运动模仿任务 | 跟踪误差、肌肉激活、扰动恢复与任务回报 |
| [RealImpact](https://arxiv.org/abs/2306.09944) | 多位置敲击声场测量 | 力时程、敲击位置与辐射方向 |
| [SOFA 空间声格式](https://www.sofaconventions.org/mediawiki/index.php/Files) | 空间声数据及交换规范 | 头部相关传递函数的方向、距离和通道顺序 |
| [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) | 机器人模型集合 | 同一模型的关节范围、末端轨迹和接触行为 |
| [ObjectFolder](https://github.com/rhgao/ObjectFolder) | 物体视觉、听觉与触觉数据 | 敲击位置、材质分类与声音频谱 |
| [SRTM](https://www.earthdata.nasa.gov/s3fs-public/2025-05/SRTM_Quick_Guide.pdf) · [OpenTopography](https://opentopography.org/) | 高程栅格、地形与点云 | 高程误差、坡度分布、流域形态与采样尺度 |

**实验记录**　[基准场景](guide.md#基准场景) · [误差定位](guide.md#误差定位) · [流体数据与基准](fluids.md#数据与基准) · [计算性能](models.md#精度稳定性与计算性能) · [复现记录](guide.md#复现记录)

## 几何与空间离散

| 任务 | 工具 | 输出与检查 |
| --- | --- | --- |
| 曲面及离散几何 | [libigl](https://libigl.github.io/) · [CGAL](https://www.cgal.org/) · [Geometry Central](https://geometry-central.net/) | 连接关系、曲率、离散算子与网格质量 |
| 平面与体网格 | [Triangle](https://www.cs.cmu.edu/~quake/triangle.html) · [TetGen](https://wias-berlin.de/software/tetgen/) · [Gmsh](https://gmsh.info/) | 边界约束、单元质量、区域与材料标签 |
| 非规整曲面输入 | [fTetWild](https://github.com/wildmeshing/fTetWild) · [TetWild](https://github.com/Yixin-Hu/TetWild) | 从三角面片生成体网格，检查包络误差与体积 |
| 稀疏体与粒子 | [OpenVDB](https://www.openvdb.org/) · [Partio](https://github.com/wdas/partio) | 距离场、烟雾密度、粒子属性及坐标变换 |
| 网格交换与场数据 | [meshio](https://github.com/nschloe/meshio) · [VTK](https://vtk.org/) · [ParaView](https://www.paraview.org/) | 单元编号、点属性与单元属性、截面及时间序列 |

**关联**　[网格生成与离散几何](models.md#网格生成与离散几何) · [界面追踪](coupling.md#界面追踪) · [自适应与并行计算](fluids.md#自适应与并行计算)

## 线性代数与并行工具

| 计算环节 | 工具 | 对照问题 |
| --- | --- | --- |
| 稠密与稀疏代数 | [Eigen](https://libeigen.gitlab.io/) · [oneMKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html) · [SciPy](https://scipy.org/) | 分解、分块与系数矩阵的存储格式 |
| 稀疏直接法 | [PARDISO](https://www.pardiso-project.org/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) | 排序、符号分析、数值分解、回代与因子复用 |
| 迭代法与多重网格 | [PETSc](https://petsc.org/) · [hypre](https://github.com/hypre-space/hypre) · [AMGCL](https://github.com/ddemidov/amgcl) · [AMGX](https://github.com/NVIDIA/AMGX) | 预条件构建、层间传递、迭代次数和设备内存 |
| 常微分与微分代数系统 | [SUNDIALS](https://sundials.readthedocs.io/) · [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl) · [PETSc TS](https://petsc.org/release/manual/ts/) | 刚性方程、自适应步长、误差容限与非线性迭代 |
| 优化与最小二乘 | [Ipopt](https://github.com/coin-or/Ipopt) · [Ceres Solver](https://ceres-solver.org/) · [CasADi](https://web.casadi.org/) | 非线性约束、稀疏雅可比、轨迹参数与灵敏度 |
| 符号与自动微分 | [SymX](https://vci.rwth-aachen.de/publication/0596/) · [Matrix Calculus](https://www.matrixcalculus.org/) · [Enzyme](https://enzyme.mit.edu/) | 能量的梯度、Hessian 和方向导数 |
| 并行内核 | [Taichi](https://www.taichi-lang.org/)（[代码](https://github.com/taichi-dev/taichi)）· [NVIDIA Warp](https://nvidia.github.io/warp/) · [Kokkos](https://github.com/kokkos/kokkos) | 数据布局、核函数时间、原子更新与主机设备传输 |

**关联**　[时间积分](integration.md#时间积分与稳定性) · [稀疏系统](solvers.md#线性系统与预条件) · [并行计算](solvers.md#计算架构) · [算法与课程作业](courses.md#课程作业)

## 制作与实验环境

| 工作环节 | 软件与入口 |
| --- | --- |
| 动画、特效与节点计算 | [Blender](https://www.blender.org/) · [Houdini](https://www.sidefx.com/products/houdini/) · [Maya](https://www.autodesk.com/products/maya/) · [ZENO](https://github.com/zenustech/zeno) |
| 交互与实时场景 | [Unity](https://unity.com/) · [Unreal Engine](https://www.unrealengine.com/) |
| 动画缓存与场景描述 | [Alembic](https://www.alembic.io/) · [OpenUSD](https://openusd.org/) · [UsdPhysics](https://openusd.org/release/api/usd_physics_page_front.html) |
| 实验与示例 | [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) · [David Li 网页演示](https://david.li/) · [SimpleSimulationEngine](https://github.com/ProkopHapala/SimpleSimulationEngine) · [NumericalProjectsCollections，社区整理](https://github.com/Leon-Zhaohw/NumericalProjectsCollections) |
| 编译与运行记录 | [Code Replicability in Computer Graphics](https://github.com/GraphicsReplicability/replicability.graphics) · [复查数据](https://github.com/GraphicsReplicability/sig20-paper-supplementary-materials) · [复现记录](guide.md#复现记录) |

**跨工具复现**　长度、质量和时间单位 · 坐标系与旋转顺序 · 法线方向与厚度 · 网格拓扑与材料标签 · 模拟步长与缓存帧率 · 求解容限 · 代码版本与数据许可
