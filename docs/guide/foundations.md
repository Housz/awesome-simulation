# 数学与力学基础

[首页](../../README.md) › [学习指南](README.md)

| 知识 | 对应计算 | 核心资料 |
| --- | --- | --- |
| 向量、矩阵与分解 | 旋转、局部坐标、奇异值分解、极分解 | [线性代数的本质](https://www.bilibili.com/video/BV1ys411472E?spm_id_from=333.999.0.0)、[Kavan 科学计算](https://www.youtube.com/watch?v=Ikl1wnwIOmM&list=PL_a9tY9IhJuPDEDq97tq0uKXpsTZYBIXe) |
| 微分与优化 | 力与能量梯度、切线刚度、约束雅可比 | [Boyd 与 Vandenberghe](https://web.stanford.edu/~boyd/cvxbook/)、[矩阵求导笔记](https://zhuanlan.zhihu.com/p/24709748) |
| 常微分方程 | 初值问题、稳定域、局部与全局误差 | [微分方程和粒子系统讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[数值分析](https://www.bilibili.com/video/BV18741177td) |
| 刚体力学 | 位姿、惯性张量、广义坐标、关节约束 | [图形学刚体综述](https://animation.rwth-aachen.de/publication/0525/)、[Featherstone](https://link.springer.com/book/10.1007/978-1-4899-7560-7) |
| 连续介质 | 形变梯度、应力、守恒律与本构 | [有限元教程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)、[材料点法课程](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| 场与偏微分方程 | 梯度、散度、通量、压力泊松方程 | [流体讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[数值分析进阶](https://www.bilibili.com/video/BV1T4411D7x5) |
| 数值线性代数 | 正定性、条件数、预条件、迭代停止准则 | [Shewchuk](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)、[Saad](https://epubs.siam.org/doi/book/10.1137/1.9780898718003)、[多重网格教程](https://epubs.siam.org/doi/10.1137/1.9780898719505) |

## 离散化后的共同结构

对于构型向量 $q$ 与势能 $E(q)$，保守力满足 $f=-\nabla E$。固定质量矩阵、无速度相关力时，隐式欧拉可写成惯性项与势能之和的驻值问题。线性化以后，内层线性系统的矩阵性质决定了可用的求解器。单边接触、干摩擦和约束乘子会改变问题结构。

不可压缩流体中，压力承担散度约束的乘子作用。离散梯度、散度及边界处理共同决定压力系统的对称性和零空间。两类问题的求解都涉及稀疏线性代数，但物理未知量和误差含义不同。

关联专题　[物理建模与几何表示](../map/methods/models.md) · [时间积分与稳定性](../map/methods/time-integration.md) · [数值求解与优化](../map/methods/solvers.md) · [参考书目](../resources/books.md#数学与科学计算)
