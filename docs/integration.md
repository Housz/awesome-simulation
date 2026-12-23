# 时间积分与约束动力学

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[时间积分与稳定性](#时间积分与稳定性)**　[方法对比](#方法对比) · [从时间步到优化](#从时间步到优化) · [时间步与迭代误差](#时间步与迭代误差) · [基础与延伸](#基础与延伸)
- **[约束、投影与优化框架](#约束投影与优化框架)**　[约束形式](#约束形式) · [PBD 与 XPBD](#pbd-与-xpbd) · [投影动力学及其推广](#投影动力学及其推广) · [局部与全局更新](#局部与全局更新)

## 时间积分与稳定性

时间积分决定离散轨迹满足的更新关系。稳定性、精度、约束保持和每步成本是不同评价维度。相同时间步数在不同帧率下未必对应相同物理时长。

**相关研究者**　[David Baraff](people.md#p-baraff-david) · [Zherong Pan](people.md#p-pan-zherong) · [Jos Stam](people.md#p-stam-jos) · [Andrew Witkin](people.md#p-witkin-andrew)

### 方法对比

| 方案 | 离散特征 | 典型限制 |
| --- | --- | --- |
| 显式欧拉 | 由当前状态同时更新位置和速度 | 无阻尼线性振子会出现能量增长 |
| 辛欧拉 | 先更新速度再更新位置，或采用伴随次序 | 对可分离哈密顿系统具有辛结构，仍有步长限制 |
| 后向欧拉 | 力在下一时刻评价 | 提高部分刚性问题的稳定性，引入数值耗散与隐式求解 |
| 隐式中点 | 在中点评价向量场 | 二阶精度，需解隐式方程，刚性高频分量未必充分衰减 |
| 显隐式与分裂 | 对不同项或子系统使用不同更新 | 耦合滞后、分裂误差与子步同步 |

### 从时间步到优化

对于常质量矩阵 $M$、位置势能 $E$ 和无约束系统，记步长为 $h$，惯性预测为 $\hat x=x_n+h v_n$。后向欧拉的位置方程对应以下增量势的驻值条件。

$$
\Phi(x)=\frac{1}{2h^2}(x-\hat x)^T M(x-\hat x)+E(x).
$$

其 Hessian 为 $M/h^2+\nabla^2 E$。非凸材料下该矩阵可能不定。速度相关力、非保守接触和一般约束需要补充相应离散关系。此处的增量势与离散作用量推导出的变分积分属于不同构造。

### 时间步与迭代误差

以单自由度振子 $m\ddot x+kx=0$ 为例，无量纲步长为 $h\sqrt{k/m}$。显式欧拉在无阻尼振子上放大振幅，后向欧拉引入耗散，辛欧拉在稳定步长范围内仍有相位误差。加入刚性约束后，未收敛迭代也会改变周期和衰减。

一次大步内增加迭代主要减少该步的求解误差，拆成小步还会更新几何、接触候选与载荷。[约束动力学](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf)、[刚体 XPBD](https://matthias-research.github.io/pages/publications/PBDBodies.pdf)与[隐式布料积分](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)可用同一振子或双摆比较步长、迭代预算与约束残差。

### 基础与延伸

- [经典课程讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[空间与时间离散](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html)、[优化式时间积分](https://phys-sim-book.github.io/simulation-with-optimization/optimization-framework/opt_time_integration.html)分别覆盖初值问题、离散方程及其能量形式。
- [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)讨论线性化隐式推进。[Small Steps in Physics Simulation（2019）](https://mmacklin.com/smallsteps.pdf)比较位置约束中多子步与单步多次迭代。
- [SIGGRAPH 离散微分几何课程](https://geometry.caltech.edu/pubs/GSD06.pdf)包含离散力学与几何积分。[FEM 与 MPM 的组合](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/)提供异构显隐式耦合案例。

关联　[约束、投影与优化框架](#约束投影与优化框架) · [数值求解与优化](solvers.md#数值求解与优化) · [精度、稳定性与计算性能](models.md#精度稳定性与计算性能)

## 约束、投影与优化框架

模拟框架规定状态更新满足的方程、约束或目标函数，数值求解器负责近似求解。局部投影可以出现在多种框架中，物理参数与离散方程的含义需要分别说明。

### 约束形式

- **双边约束**　理想关节与固定边界通常写成等式，可消元或引入拉格朗日乘子。[Constrained Dynamics](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf)给出粒子系统的力学推导。
- **单边约束**　法向间隙或离散速度条件与非负接触作用量构成互补关系。冲击和摩擦另需恢复与切向定律，见[碰撞检测与接触响应](contact.md#碰撞检测与接触响应)。
- **柔顺约束**　允许受力时产生有限形变。[Stable Constrained Dynamics（2015）](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf)讨论弹性与约束表述间的联系。

### PBD 与 XPBD

| 方法 | 主要变化 |
| --- | --- |
| Müller 等 · [Position Based Dynamics（2007）](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | 预测位置后反复修正约束，再从位置更新速度。刚度表现依赖时间步和迭代设置 |
| Müller · [Hierarchical Position Based Dynamics（2008）](https://matthias-research.github.io/pages/publications/hpbd.pdf) | 引入粗层约束，加快长距离误差传播 |
| Macklin 等 · [XPBD（2016）](https://mmacklin.com/xpbd.pdf) | 引入柔度与累计乘子，减轻刚度对步长和迭代次数的依赖。有限迭代仍产生误差 |
| [刚体 XPBD（2020）](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | 将约束修正推广到旋转、关节、碰撞和摩擦 |

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

**团队**　[Interactive Computer Graphics](people.md#g-icg)

### 投影动力学及其推广

Liu 等的[快速质点弹簧求解（2013）](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html)通过辅助变量将方向更新与全局线性求解分离。Bouaziz 等的[投影动力学（PD，2014）](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html)将这一组织方式推广到一类投影能量。固定拓扑、权重、步长与约束结构时，部分全局矩阵可以预分解。

[拟牛顿方法（2017）](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf)从能量优化角度解释局部与全局交替迭代。[ADMM 与 PD（2017）](https://mattoverby.net/pages/admmpd_abstract.html)进一步处理一般超弹性材料和动态约束。PD 的全局一致性求解与 PBD 的逐约束位置修正具有不同的计算结构。

综述与实现　[位置模拟综述](https://www.animation.rwth-aachen.de/publication/0512/) · [Eurographics 课程](https://www.animation.rwth-aachen.de/publication/0553/) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics)

**相关研究者**　[刘天添 Tiantian Liu](people.md#p-liu-tiantian) · [Weiwei Xu](people.md#p-xu-weiwei)

### 局部与全局更新

[Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/)讨论并行 Gauss–Seidel，[Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html)按顶点块最小化局部目标，[Multi-level Quadrature for Projective Dynamics（2026）](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124)从积分近似出发处理 PD 全局计算。局部处理单元、更新顺序和全局一致性误差需分别比较。

**实现与验证**　[PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics)提供约束模型，[交互演示](https://matthias-research.github.io/pages/tenMinutePhysics/index.html)适合观察子步效果，[固体模拟教程](https://github.com/phys-sim-book/solid-sim-tutorial)可对照增量势。记录每步能量、最大约束误差和单位物理时间成本。改变网格分辨率时需根据材料模型重新核对约束权重。

关联　[时间积分与稳定性](#时间积分与稳定性) · [增量势接触（IPC）](contact.md#增量势接触ipc) · [数值求解与优化](solvers.md#数值求解与优化) · [可微模拟](inverse.md#可微模拟)
