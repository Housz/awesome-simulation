# 约束、投影与优化框架

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

模拟框架规定状态更新满足的方程、约束或目标函数，数值求解器负责近似求解。局部投影可以出现在多种框架中，物理参数与离散方程的含义需要分别说明。

## 约束形式

- **双边约束**　理想关节与固定边界通常写成等式，可消元或引入拉格朗日乘子。[Constrained Dynamics](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf)给出粒子系统的力学推导。
- **单边约束**　法向间隙或离散速度条件与非负接触作用量构成互补关系。冲击和摩擦另需恢复与切向定律，见[碰撞、接触与摩擦](../problems/contact.md)。
- **柔顺约束**　允许受力时产生有限形变。[Stable Constrained Dynamics（2015）](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf)讨论弹性与约束表述间的联系。

## PBD 与 XPBD

| 方法 | 主要变化 |
| --- | --- |
| Müller 等 · [Position Based Dynamics（2007）](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | 预测位置后反复修正约束，再从位置更新速度。刚度表现依赖时间步和迭代设置 |
| Müller · [Hierarchical Position Based Dynamics（2008）](https://matthias-research.github.io/pages/publications/hpbd.pdf) | 引入粗层约束，加快长距离误差传播 |
| Macklin 等 · [XPBD（2016）](https://mmacklin.com/xpbd.pdf) | 引入柔度与累计乘子，减轻刚度对步长和迭代次数的依赖。有限迭代仍产生误差 |
| [刚体 XPBD（2020）](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | 将约束修正推广到旋转、关节、碰撞和摩擦 |

## 投影动力学及其推广

Liu 等的[快速质点弹簧求解（2013）](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html)通过辅助变量将方向更新与全局线性求解分离。Bouaziz 等的[投影动力学（PD，2014）](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html)将这一组织方式推广到一类投影能量。固定拓扑、权重、步长与约束结构时，部分全局矩阵可以预分解。

[拟牛顿方法（2017）](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf)从能量优化角度解释局部与全局交替迭代。[ADMM 与 PD（2017）](https://mattoverby.net/pages/admmpd_abstract.html)进一步处理一般超弹性材料和动态约束。PD 的全局一致性求解与 PBD 的逐约束位置修正具有不同的计算结构。

综述与实现　[位置模拟综述](https://www.animation.rwth-aachen.de/publication/0512/) · [Eurographics 课程](https://www.animation.rwth-aachen.de/publication/0553/) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics)

关联　[时间积分与稳定性](time-integration.md) · [增量势接触（IPC）](ipc.md) · [数值求解与优化](solvers.md) · [可微模拟](differentiable.md)
