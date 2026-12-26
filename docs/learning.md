# 数据驱动与学习型模拟

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[材料与本构](#材料与本构) · [状态表示与演化](#状态表示与演化) · [表示、降阶与滚动预测](#表示降阶与滚动预测) · [混合求解](#混合求解) · [观测重建与控制](#观测重建与控制) · [数据、实现与基准](#数据实现与基准) · [模型评估](#模型评估)

材料本构、状态转移和线性系统求解都可以作为学习目标。监督信号可以来自物理测量、高分辨率计算和既有模拟器，也可由物理目标函数直接给出。同一网络用于预测加速度或提供迭代初值时，误差传播路径不同。

## 材料与本构

| 工作 | 学习或标定内容 | 保留的物理结构 |
| --- | --- | --- |
| Wang 等 · [Data-Driven Elastic Models for Cloth（2011）](https://wanghmin.github.io/publication/wang-2011-dde/) | 从织物测量拟合方向相关的力学响应 | 布料动力学及数值积分 |
| Ma 等 · [Learning Neural Constitutive Laws（2023）](https://proceedings.mlr.press/v202/ma23a.html) | 从运动观测中识别本构关系 | 连续介质求解与运动方程 |
| [Neural-Assisted Homogenization of Yarn-Level Cloth（2024）](https://wanghmin.github.io/publication/feng-2024-nah/) | 将纱线级响应近似为宏观材料行为 | 细观模拟与宏观布面计算间的分工 |

材料响应拟合需在未参与标定的载荷路径上检验。不同几何、分辨率和材料参数下的可迁移性需要分别报告。

**相关研究者**　[Pingchuan Ma](people.md#p-ma-pingchuan) · [王华民 Huamin Wang](people.md#p-wang-huamin)

## 状态表示与演化

| 路线 | 代表工作 | 范围 |
| --- | --- | --- |
| 回归与粒子动力学 | [Data-Driven Fluid Simulations Using Regression Forests（2015）](https://cgl.ethz.ch/publications/papers/paperJeo15a.php) | 由特征估计单粒子加速度 |
| 潜空间与降阶 | [Latent-Space Dynamics（2019）](https://www.dgp.toronto.edu/projects/latent-space-dynamics/)、[Simplicits（2024）](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation) | 在低维表示中保留弹性计算，比较表示能力与低维求解代价 |
| 参数化生成 | [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/) | 从控制参数生成特定流动族的速度场 |
| 图网络 | [Graph Network-based Simulators（2020）](https://proceedings.mlr.press/v119/sanchez-gonzalez20a)、[MeshGraphNets（2021）](https://openreview.net/forum?id=roNqYL0_XP) | 粒子或网格上的状态推进，重点检验长时间滚动误差 |
| 服装图网络 | [HOOD（2023）](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | 多层图上的服装运动和自监督训练，需另检验碰撞与长期稳定性 |
| 神经算子 | [Fourier Neural Operator（2021）](https://openreview.net/forum?id=c8P9NQVtmnO) | 学习场到场的算子映射。需说明网格、边界和任务分布 |
| 神经表示与输运 | [Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 以神经场保存速度历史，仍显式计算轨迹与流映射 |

**相关研究者**　[Dan Casas](people.md#p-casas-dan) · [Peter Yichen Chen](people.md#p-chen-peter) · [Mengyu Chu](people.md#p-chu-mengyu) · [Yitong Deng](people.md#p-deng-yitong) · [Markus Gross](people.md#p-gross-markus) · [Navami Kairanda](people.md#p-kairanda-navami) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

**团队**　[ETH Zürich · Simulation and Animation](people.md#g-eth)

## 表示、降阶与滚动预测

[CROM](https://arxiv.org/abs/2206.02607)用连续神经表示构造降阶空间，在低维变量上求解物理问题。[NeuralGarSim](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/)以连续场预测准静态衣物几何。[WorldParticle（2026）](https://worldparticle.github.io/WorldParticle_Web/)以拉格朗日粒子为对象学习演化。三类结果分别依赖基空间覆盖、几何拟合和长时间反馈，单帧顶点误差无法同时衡量它们。

| 方法 | 推理时保留的计算 | 公平对照 |
| --- | --- | --- |
| [Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 轨迹积分、映射导数与流体更新 | 相同速度历史预算下与显式缓存比较 |
| [Simplicits](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation)、[CROM](https://arxiv.org/abs/2206.02607) | 在学习表示上求解动力学或离散残差 | 对照线性子空间、全阶模型和重建开销 |
| [MeshGraphNets](https://openreview.net/forum?id=roNqYL0_XP)、[HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | 由图结构和网络预测状态变化 | 改变网格密度、接触拓扑、滚动长度和初态噪声 |

## 混合求解

- **[流体压力投影](fluids.md#学习型求解与细节生成)**　Tompson 等 · [Accelerating Eulerian Fluid Simulation（2017）](https://proceedings.mlr.press/v70/tompson17a.html)用网络近似压力求解。投影后的速度散度与长期漂移是重要指标。
- **误差修正**　[Solver-in-the-Loop（2020）](https://arxiv.org/abs/2007.00016)在数值演化过程中引入学习修正，并使训练覆盖多步反馈。
- **连续表示与数值算子**　[Neural Monte Carlo Fluid Simulation（2024）](https://pranav-jain.github.io/projects/nmcfs/index.html)结合神经速度场、显式边界条件和蒙特卡洛压力求解。
- **迭代更新**　[NeDO（2026，预印本）](https://zhoujingyu.com/nedo/)在隐式欧拉增量势上学习迭代更新。比较对象包括[牛顿法与 VBD](solvers.md#数值求解与优化)。应在同一目标、同一时间预算下比较残差和穿透情况。

**源代码与论文对照**　[图网络模拟器](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html)学习粒子状态更新，[NeuralClothSim](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/)学习薄壳变形场，[NeDO 预印本](https://arxiv.org/abs/2612.31513)学习优化迭代。三者分别需要检验长期轨迹、物理能量与残差下降。[diffSPH](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191)保留粒子离散，并为算子微分和混合训练提供实现。

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Nils Thuerey](people.md#p-thuerey-nils) · [Kiwon Um](people.md#p-um-kiwon) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**团队**　[TUM Physics-Based Simulation](people.md#g-tum)

## 观测重建与控制

[物理约束神经场](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf)从图像[重建烟雾的时空表示](fluids.md#观测重建与参数辨识)，[神经本构](https://proceedings.mlr.press/v202/ma23a.html)由运动反推材料关系。观测误差可在训练视角和新视角分别计算，辨识出的物理模型还需要在新外力和边界条件下正向检验。

[DeepMimic](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html)与[AMP](https://xbpeng.github.io/projects/AMP/)学习角色策略或动作先验，模拟器仍负责接触和状态更新。模型误差可通过换用不同时间步、求解容限和接触条件进行诊断。

## 数据、实现与基准

- **数据划分**　按场景、轨迹和材料划分。相邻帧分入训练集与测试集时，结果主要反映时间插值能力。
- **物理约束**　不可压缩流检查散度和体积，弹性体检查力与能量，布料检查自接触和应变上限。预测后采用投影时，分别给出投影前后的误差与耗时。
- **计算预算**　报告数据生成、离线训练、场景特定拟合、每步推理和数值修正。[Operator Lexicon（2026）](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/)用机器学习算子实现数值计算，需区分计算内核优化与训练所得的物理近似。

## 模型评估

[可微模拟](inverse.md#可微模拟)提供导数，过程可完全由解析物理模型构成。[物理角色控制](characters.md)中，策略输出动作，环境动力学仍可由常规模拟器承担。[PhysGaussian](https://xpandora.github.io/PhysGaussian/)以连续介质驱动视觉表示，使用学习得到的几何外观不自动意味着学习了动力学。

评价应同时包含短期误差、多步稳定性、物理约束、跨材料与边界的泛化，以及数据生成、训练和推理成本。与传统方法的对比需固定可接受误差或总计算预算。

教材与代码　[Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [NeDO](https://github.com/zhojyu/nedo)
