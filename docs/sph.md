# 光滑粒子流体动力学

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[粒子离散的适用范围](#粒子离散的适用范围) · [压力与不可压缩性](#压力与不可压缩性) · [黏性、边界与耦合](#黏性边界与耦合) · [边界与评测](#边界与评测) · [综述与实现](#综述与实现)

SPH 以邻域粒子和核函数近似连续场及其导数。压力处理、核支撑范围、边界采样和时间步共同影响压缩性、噪声与计算代价。

**相关研究者**　[Philip Dutré](people.md#p-dutre-philip) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [Dan Koschier](people.md#p-koschier-dan) · [李胜 Sheng Li](people.md#p-li-sheng) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Matthias Teschner](people.md#p-teschner-matthias) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**团队**　[ETH Zürich · Simulation and Animation](people.md#g-eth) · [Interactive Computer Graphics](people.md#g-icg)

## 粒子离散的适用范围

SPH 以紧支撑核和粒子体积近似局部场量。粒子密度可由邻域质量加权求和，也可通过连续性方程演化。核半径与粒子间距的比值影响邻居数、边界偏差、平滑程度和计算成本。粒子接近自由表面时核支撑不足，直接根据密度误差施力可能产生非物理吸引。

[GPU 粒子耦合](https://www.cg.informatik.uni-siegen.de/de/node/112)讨论粒子方法的并行实现。[各向异性核](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf)侧重液面重建，[PIC 与 FLIP](fluids.md#粒子与网格传递)在网格上求解压力。比较粒子算法需要分别说明粒子承担采样、积分、状态输运还是力计算。

**相关研究者**　[Andreas Kolb](people.md#p-kolb-andreas) · [Afonso Paiva](people.md#p-paiva-afonso) · [Greg Turk](people.md#p-turk-greg) · [Xubo Yang](people.md#p-yang-xubo)

## 压力与不可压缩性

| 方法 | 代表工作 | 控制量 |
| --- | --- | --- |
| 基础粒子流体 | Müller 等（2003）· [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | 由密度及状态关系计算压力，另处理黏性和表面作用 |
| PCISPH | Solenthaler、Pajarola（2009）· [Predictive-Corrective Incompressible SPH](https://doi.org/10.1145/1531326.1531346) | 预测密度并迭代校正压力 |
| PBF | Macklin、Müller（2013）· [Position Based Fluids](https://blog.mmacklin.com/position-based-fluids/) | 将密度误差表达为位置约束 |
| IISPH | Ihmsen 等（2014）· [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | 通过压力对预测密度的影响构造隐式系统 |
| DFSPH | Bender、Koschier（2015）· [Divergence-Free SPH](https://animation.rwth-aachen.de/publication/054/) | 分别控制密度误差与速度散度 |
| 多相压力 | [Primal SPH Solver（2026）](https://diglib.eg.org/items/48169c40-2d31-4fdb-95a0-613a825148f4) | 针对强耦合、高密度比多相流的求解 |

[Implicit Velocity Projection（2026）](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127)把速度投影视为固定点迭代并构造隐式更新。对照 DFSPH 或其他压力迭代时，应同时报告密度偏差、散度、单次迭代代价和可用时间步。

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Markus Gross](people.md#p-gross-markus) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

## 黏性、边界与耦合

- [Local Poisson SPH](https://www.graphics.pku.edu.cn/docs/20180717165117640087.pdf)与[Implicit Formulation for SPH-Based Viscous Fluids](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf)分别涉及局部压力计算与隐式黏性。压力迭代收敛不能直接说明黏性离散准确。
- [统一 SPH 流体与壳](https://graphics.cs.kuleuven.be/publications/USPHMFFSS/index.html)处理薄结构边界，双向耦合需要对照固体受到的合力与流体动量变化。[液滴与液丝](https://www.cs.ubc.ca/~yefan/pg_sph.pdf)关注小尺度自由表面细节。
- [非牛顿粒子模型](https://sites.google.com/icmc.usp.br/apneto/publications)涉及黏度变化与熔化。时间步限制还取决于黏性、外力和表面张力。

## 边界与评测

固壁会截断粒子邻域，边界体积、镜像粒子与隐式表示对近壁密度和摩擦的处理不同。多相场景还要检查压力梯度在密度跳跃处的一致性。

静水测试用于衡量近壁误差与残余速度。水柱坍塌用于比较前沿和飞溅。性能对比需统一分辨率、物理时长和容许密度变化，计入邻域重建与迭代。

**复现实验**　[PySPH 三维溃坝示例](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py)给出几何与初始化。与[SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH)对照时固定粒子间距、物理黏度、重力及边界，记录归一化前沿位置、测点压力历程和单步邻居数。不同核函数下的相同支撑半径未必对应相同离散误差。

[diffSPH（2026）](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191)与[配套代码](https://github.com/tum-pbs/diffSPH)将可微粒子算子用于混合学习。梯度检验可先固定邻居集合，再允许粒子跨越核支撑边界，区分算子微分误差与邻域变化。

## 综述与实现

[Eurographics 2019 教程](https://sph-tutorial.physics-simulation.org/) · [2022 年 SPH 综述](https://animation.rwth-aachen.de/publication/0577/) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [交互式数值示例](https://interactivecomputergraphics.github.io/physics-simulation/)

关联　[粒子流体与不可压缩性](fluids.md#粒子流体与不可压缩性) · [多相流与混溶](fluids.md#多相流与混溶) · [界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化) · [位置约束](integration.md#约束投影与优化框架) · [粒子与网格混合方法](fluids.md#粒子与网格传递)
