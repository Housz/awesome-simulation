# 数据驱动与学习型模拟

[首页](../../README.md) › [研究地图](README.md)

本专题以图形学模拟中的具体计算任务为范围。监督信号可以来自物理测量、高分辨率计算和既有模拟器，也可由物理目标函数直接给出。分类依据是学习结果在模拟中的作用。

## 材料与本构

| 工作 | 学习或标定内容 | 保留的物理结构 |
| --- | --- | --- |
| Wang 等 · [Data-Driven Elastic Models for Cloth（2011）](https://wanghmin.github.io/publication/wang-2011-dde/) | 从织物测量拟合方向相关的力学响应 | 布料动力学及数值积分 |
| Ma 等 · [Learning Neural Constitutive Laws（2023）](https://proceedings.mlr.press/v202/ma23a.html) | 从运动观测中识别本构关系 | 连续介质求解与运动方程 |
| [Neural-Assisted Homogenization of Yarn-Level Cloth（2024）](https://wanghmin.github.io/publication/feng-2024-nah/) | 将纱线级响应近似为宏观材料行为 | 细观模拟与宏观布面计算间的分工 |

材料响应拟合需在未参与标定的载荷路径上检验。不同几何、分辨率和材料参数下的可迁移性需要分别报告。

## 状态表示与演化

| 路线 | 代表工作 | 范围 |
| --- | --- | --- |
| 回归与粒子动力学 | [Data-Driven Fluid Simulations Using Regression Forests（2015）](https://cgl.ethz.ch/publications/papers/paperJeo15a.php) | 由特征估计单粒子加速度 |
| 潜空间与降阶 | [Latent-Space Dynamics（2019）](https://www.dgp.toronto.edu/projects/latent-space-dynamics/)、[Simplicits（2024）](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation) | 在低维表示中保留弹性计算，比较表示能力与低维求解代价 |
| 参数化生成 | [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/) | 从控制参数生成特定流动族的速度场 |
| 图网络 | [Graph Network-based Simulators（2020）](https://proceedings.mlr.press/v119/sanchez-gonzalez20a)、[MeshGraphNets（2021）](https://openreview.net/forum?id=roNqYL0_XP) | 粒子或网格上的状态推进。属于交叉方向的参照方法 |
| 服装图网络 | [HOOD（2023）](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | 多层图上的服装运动和自监督训练，需另检验碰撞与长期稳定性 |
| 神经算子 | [Fourier Neural Operator（2021）](https://openreview.net/forum?id=c8P9NQVtmnO) | 学习场到场的算子映射。需说明网格、边界和任务分布 |
| 神经表示与输运 | [Neural Flow Maps](methods/flow-maps.md) | 以神经场保存速度历史，仍显式计算轨迹与流映射 |

## 混合求解

- **压力投影**　Tompson 等 · [Accelerating Eulerian Fluid Simulation（2017）](https://proceedings.mlr.press/v70/tompson17a.html)用网络近似压力求解。投影后的速度散度与长期漂移是重要指标。
- **误差修正**　[Solver-in-the-Loop（2020）](https://arxiv.org/abs/2007.00016)在数值演化过程中引入学习修正，并使训练覆盖多步反馈。
- **连续表示与数值算子**　[Neural Monte Carlo Fluid Simulation（2024）](https://pranav-jain.github.io/projects/nmcfs/index.html)结合神经速度场、显式边界条件和蒙特卡洛压力求解。
- **迭代更新**　[NeDO（2026，作者公开稿）](https://zhoujingyu.com/nedo/)在隐式欧拉增量势上学习迭代更新。比较对象包括[牛顿法与 VBD](methods/solvers.md)。应在同一目标、同一时间预算下比较残差和穿透情况。

## 范围与评价

[可微模拟](methods/differentiable.md)提供导数，过程可完全由解析物理模型构成。[物理角色控制](systems/characters.md)中，策略输出动作，环境动力学仍可由常规模拟器承担。[PhysGaussian](https://xpandora.github.io/PhysGaussian/)以连续介质驱动视觉表示，使用学习得到的几何外观不自动意味着学习了动力学。

评价应同时包含短期误差、多步稳定性、物理约束、跨材料与边界的泛化，以及数据生成、训练和推理成本。与传统方法的对比需固定可接受误差或总计算预算。

教材与代码　[Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [NeDO](https://github.com/zhojyu/nedo)
