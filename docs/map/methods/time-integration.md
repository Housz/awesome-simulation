# 时间积分与稳定性

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

时间积分决定离散轨迹满足的更新关系。稳定性、精度、约束保持和每步成本是不同评价维度。相同时间步数在不同帧率下未必对应相同物理时长。

## 方法对比

| 方案 | 离散特征 | 典型限制 |
| --- | --- | --- |
| 显式欧拉 | 由当前状态同时更新位置和速度 | 无阻尼线性振子会出现能量增长 |
| 辛欧拉 | 先更新速度再更新位置，或采用伴随次序 | 对可分离哈密顿系统具有辛结构，仍有步长限制 |
| 后向欧拉 | 力在下一时刻评价 | 提高部分刚性问题的稳定性，引入数值耗散与隐式求解 |
| 隐式中点 | 在中点评价向量场 | 二阶精度，需解隐式方程，刚性高频分量未必充分衰减 |
| 显隐式与分裂 | 对不同项或子系统使用不同更新 | 耦合滞后、分裂误差与子步同步 |

## 从时间步到优化

对于常质量矩阵 $M$、位置势能 $E$ 和无约束系统，记步长为 $h$，惯性预测为 $\hat x=x_n+h v_n$。后向欧拉的位置方程对应以下增量势的驻值条件。

$$
\Phi(x)=\frac{1}{2h^2}(x-\hat x)^T M(x-\hat x)+E(x).
$$

其 Hessian 为 $M/h^2+\nabla^2 E$。非凸材料下该矩阵可能不定。速度相关力、非保守接触和一般约束需要补充相应离散关系。此处的增量势与离散作用量推导出的变分积分属于不同构造。

## 基础与延伸

- [经典课程讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[空间与时间离散](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html)、[优化式时间积分](https://phys-sim-book.github.io/simulation-with-optimization/optimization-framework/opt_time_integration.html)分别覆盖初值问题、离散方程及其能量形式。
- [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)讨论线性化隐式推进。[Small Steps in Physics Simulation（2019）](https://mmacklin.com/smallsteps.pdf)比较位置约束中多子步与单步多次迭代。
- [SIGGRAPH 离散微分几何课程](https://geometry.caltech.edu/pubs/GSD06.pdf)包含离散力学与几何积分。[FEM 与 MPM 的组合](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/)提供异构显隐式耦合案例。

关联　[约束、投影与优化框架](constraints.md) · [数值求解与优化](solvers.md) · [精度、稳定性与计算性能](../problems/quality.md)
