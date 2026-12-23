# 光滑粒子流体动力学（SPH）

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

SPH 以邻域粒子和核函数近似连续场及其导数。压力处理、核支撑范围、边界采样和时间步共同影响压缩性、噪声与计算代价。

## 压力与不可压缩性

| 方法 | 代表工作 | 控制量 |
| --- | --- | --- |
| 基础粒子流体 | Müller 等（2003）· [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | 由密度及状态关系计算压力，另处理黏性和表面作用 |
| PCISPH | Solenthaler、Pajarola（2009）· [Predictive-Corrective Incompressible SPH](https://www.ifi.uzh.ch/dam/jcr%3Affffffff-daa5-74d6-0000-00005a4f5c99/pcisph.pdf) | 预测密度并迭代校正压力 |
| PBF | Macklin、Müller（2013）· [Position Based Fluids](https://blog.mmacklin.com/position-based-fluids/) | 将密度误差表达为位置约束 |
| IISPH | Ihmsen 等（2014）· [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | 通过压力对预测密度的影响构造隐式系统 |
| DFSPH | Bender、Koschier（2015）· [Divergence-Free SPH](https://animation.rwth-aachen.de/publication/054/) | 分别控制密度误差与速度散度 |
| 多相压力 | [Primal SPH Solver（2026）](https://publications.rwth-aachen.de/record/1040610) | 针对强耦合、高密度比多相流的求解 |

## 边界与评测

固壁会截断粒子邻域，边界体积、镜像粒子与隐式表示对近壁密度和摩擦的处理不同。多相场景还要检查压力梯度在密度跳跃处的一致性。

静水测试用于衡量近壁误差与残余速度。水柱坍塌用于比较前沿和飞溅。性能对比需统一分辨率、物理时长和容许密度变化，计入邻域重建与迭代。

## 综述与实现

[Eurographics 2019 教程](https://sph-tutorial.physics-simulation.org/) · [2022 年 SPH 综述](https://animation.rwth-aachen.de/publication/0577/) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [交互式数值示例](https://interactivecomputergraphics.github.io/physics-simulation/)

关联　[液体、烟雾与火焰](../systems/fluids.md) · [界面、边界与拓扑变化](../problems/interfaces.md) · [位置约束](constraints.md) · [粒子与网格混合方法](particle-grid.md)
