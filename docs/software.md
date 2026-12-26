# 代码、引擎与工具

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[刚体与多体](#刚体与多体) · [变形体与接触](#变形体与接触) · [流体与连续介质](#流体与连续介质) · [可微与学习型模拟](#可微与学习型模拟) · [专题实现与实验数据](#专题实现与实验数据) · [线性代数与并行工具](#线性代数与并行工具) · [制作与实验环境](#制作与实验环境)

研究原型用于核对论文假设和算例，算法库提供可组合的模块，模拟引擎组织场景和时间步，制作工具支持动画流程。

## 刚体与多体

| 类别 | 资源 | 主要用途 |
| --- | --- | --- |
| 实时刚体 | [Box2D](https://box2d.org/)、[Bullet / PyBullet](https://github.com/bulletphysics/bullet3)、[ODE](https://ode.org/)、[ReactPhysics3D](https://www.reactphysics3d.com/) | 二维或三维刚体、碰撞与约束。Box2D 专注二维 |
| 多体系统 | [DART](https://dartsim.github.io/index.html)、[MuJoCo](https://mujoco.org/)、[Simbody](https://github.com/simbody/simbody)、[Project Chrono](https://projectchrono.org/) | 关节动力学、接触、机械或生物系统 |
| 动力学算法库 | [Pinocchio](https://github.com/stack-of-tasks/pinocchio)、[RBDL](https://github.com/rbdl/rbdl)、[RigidBodyDynamics.jl](https://github.com/JuliaRobotics/RigidBodyDynamics.jl)、[GEAR](https://github.com/junggon/gear) | 运动学、质量矩阵与递归动力学，可独立于接触求解 |
| 异构与 GPU 模拟 | [PhysX](https://github.com/NVIDIA-Omniverse/PhysX)、[Newton](https://github.com/newton-physics/newton)、[FleX，历史项目](https://developer.nvidia.com/flex) | 实时模拟与多类物体的计算组织 |

关联　[刚体与多体系统](rigid.md) · [碰撞检测与接触响应](contact.md#碰撞检测与接触响应)

## 变形体与接触

| 项目 | 类型与适用方向 | 文献入口 |
| --- | --- | --- |
| [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial)、[Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/)、[PolyFEM](https://github.com/polyfem/polyfem) | 教学代码、变形体有限元库、通用有限元框架 | [FEM](solids.md#有限元法fem) |
| [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) | 位置约束与变形体示例 | [PBD / XPBD](integration.md#约束投影与优化框架) |
| [IPC](https://github.com/ipc-sim/IPC)、[IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit)、[Rigid IPC](https://github.com/ipc-sim/rigid-ipc) | 原始模拟器、几何接触组件与刚体扩展 | [增量势接触](contact.md#增量势接触ipc) |
| [GPU IPC](https://github.com/KemengHuang/GPU_IPC)、[libuipc](https://github.com/spiriMirror/libuipc) | GPU 接触与统一模拟框架 | [并行计算](solvers.md#降阶自适应与并行计算) |
| [Stark](https://github.com/InteractiveComputerGraphics/stark) | 基于能量的多物理场模拟与接触 | [耦合](coupling.md#多物理场耦合与相变) |
| [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/)、[OpenCloth](https://github.com/mmmovania/opencloth)、[BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) | 自适应布料、算法示例、B 样条薄壳 | [布料与壳](cloth.md) |
| [DisMech](https://github.com/structurescomp/dismech-rods)、[libWetHair](https://github.com/raymondyfei/libWetHair)、[libWetCloth](https://github.com/raymondyfei/libwetcloth) | 杆、毛发和织物与液体的耦合 | [细结构](cloth.md#杆与毛发) |

## 流体与连续介质

| 类别 | 资源 | 任务 |
| --- | --- | --- |
| 网格与混合模拟 | [Fluid Engine Dev / Jet](https://github.com/doyubkim/fluid-engine-dev)、[Mantaflow](https://github.com/thunil/mantaflow)、[Shiokaze](https://github.com/ryichando/shiokaze) | 速度与压力场、边界、粒子传递、自适应网格 |
| SPH | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) | 多类压力算法与边界处理 |
| 材料点 | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm)、[Ziran](https://github.com/penn-graphics-research/ziran2019)、[Newton](https://github.com/newton-physics/newton) | 传递、弹塑性、大形变与耦合 |
| 映射输运 | [BiMocq²](https://github.com/ziyinq/Bimocq)、[Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code)、[Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) | 对照速度历史、映射重建与涡量保持 |
| 研究资料 | [PhysBAM 与 Stanford 论文资料](https://physbam.stanford.edu/) | 固体、流体、燃烧和耦合模拟的原始论文与算例 |

关联　[流体实现](fluids.md#开源实现) · [流体数据与基准](fluids.md#数据与基准) · [粒子与网格传递](fluids.md#粒子与网格传递) · [光滑粒子流体动力学（SPH）](sph.md) · [材料点法（MPM）](mpm.md#材料点法mpm) · [流映射（Flow Maps）](fluids.md#流映射flow-maps)

## 可微与学习型模拟

- **程序与求解器微分**　[DiffTaichi](https://github.com/taichi-dev/difftaichi) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [ΦFlow](https://github.com/tum-pbs/PhiFlow)。
- **学习运动与求解**　[MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [NeDO](https://github.com/zhojyu/nedo)。
- **评价依据**　[梯度检验](inverse.md#梯度检验) · [跨分布评价](learning.md#模型评估)。

## 专题实现与实验数据

| 对象 | 项目 | 可复现实验 |
| --- | --- | --- |
| 声音 | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) · [PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) | 形状与气泡频率、刚体撞击事件与声音 |
| 植被与地形 | [L-Py](https://github.com/openalea/lpy) · [Fastscape](https://github.com/fastscape-lem/fastscape) | 分枝规则、地貌演化与沉积 |
| 角色 | [DeepMimic](https://github.com/xbpeng/DeepMimic) · [ProtoMotions 实验文档](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) | 参考动作、运动模仿与控制 |
| 可微流体 | [diffSPH](https://github.com/tum-pbs/diffSPH) · [PySPH 溃坝算例](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | 粒子算子、梯度与自由面测试 |
| 衣物 | [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) | 神经变形场与样条基上的薄壳离散 |
| 碰撞与体离散 | [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/) · [多面体离散评测](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | CCD 退化输入、网格质量与误差对比 |

## 线性代数与并行工具

| 用途 | 工具 |
| --- | --- |
| 稠密与稀疏线性代数 | [Eigen](https://libeigen.gitlab.io/) · [oneMKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html) · [PARDISO](https://www.pardiso-project.org/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) |
| 几何与稀疏体数据 | [libigl](https://libigl.github.io/) · [OpenVDB](https://www.openvdb.org/) |
| 并行内核 | [Taichi](https://www.taichi-lang.org/)（[代码](https://github.com/taichi-dev/taichi)）· [NVIDIA Warp](https://nvidia.github.io/warp/) |
| 符号表达与导数 | [SymX](https://vci.rwth-aachen.de/publication/0596/) · [Matrix Calculus](https://www.matrixcalculus.org/) |

## 制作与实验环境

[Blender](https://www.blender.org/)、[Houdini](https://www.sidefx.com/products/houdini/) 和 [Maya](https://www.autodesk.com/products/maya/) 支持动画与特效制作。[Unity](https://unity.com/) 和 [Unreal Engine](https://www.unrealengine.com/) 提供交互场景。[ZENO](https://github.com/zenustech/zeno) 提供节点式图形计算环境。

[Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html)、[David Li 网页演示](https://david.li/)、[SimpleSimulationEngine](https://github.com/ProkopHapala/SimpleSimulationEngine) 和 [NumericalProjectsCollections，社区整理](https://github.com/Leon-Zhaohw/NumericalProjectsCollections) 用于查找示例。[Code Replicability in Computer Graphics](https://replicability.graphics/)记录部分论文代码的编译与运行结果。
