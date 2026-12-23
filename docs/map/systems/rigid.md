# 刚体与多体系统

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

刚体以位姿、线速度和角速度描述整体运动。多体系统还需要关节拓扑、允许的相对运动与外部接触。自由度表示会改变约束规模、矩阵结构和奇异性来源。

## 模型与算法

| 方向 | 文献 | 贡献与适用条件 |
| --- | --- | --- |
| 自由刚体 | Witkin、Baraff · [Rigid Body Dynamics](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 从质心、惯性张量和角动量推导旋转运动 |
| 约束接触 | Baraff（1994）· [Fast Contact Force Computation](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | 非穿透刚体的接触力求解，区分持续接触与瞬时碰撞 |
| 冲量方法 | Mirtich（1996）· [Impulse-Based Dynamic Simulation](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | 通过局部冲量处理相互作用，涉及事件调度与碰撞查询 |
| 堆叠 | Guendelman 等（2003）· [Nonconvex Rigid Bodies with Stacking](https://www-graphics.stanford.edu/papers/rigid_bodies-sig03/) | 非凸表示、碰撞和静止堆叠的稳定性 |
| 关节系统 | Featherstone（2008）· [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | 空间向量、递归牛顿–欧拉算法与关节体算法 |
| 位置约束 | Müller 等（2020）· [Detailed Rigid Body Simulation with XPBD](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | 以位置和姿态修正处理关节与接触 |

## 多体表示

- **最大坐标**　每个物体保留独立位姿，关节通过显式约束施加。闭环连接表达直接，需控制约束漂移与冗余。
- **约化坐标**　树形关节自由度直接参数化。外部接触和闭环条件仍需处理，递归动力学可减少对全局质量矩阵的显式运算。
- **仿射体**　[Affine Body Dynamics（2022）](https://research.adobe.com/publication/affine-body-dynamics-fast-stable-and-intersection-free-simulation-of-stiff-materials/)用仿射变换表示物体，并以能量限制非刚性形变。[M-ABD（2026）](https://minsuglly.github.io/mabd/)进一步处理大规模关节系统。仿射近似的刚性误差与关节闭合误差需分别报告。

## 资料与实现

[Bender 等的刚体动力学综述](https://animation.rwth-aachen.de/publication/0525/)覆盖表示、积分、碰撞与约束。[软件索引](../../resources/software.md#刚体与多体)区分完整引擎和动力学算法库。

关联　[碰撞、接触与摩擦](../problems/contact.md) · [约束、投影与优化框架](../methods/constraints.md) · [数值求解与优化](../methods/solvers.md) · [角色动力学](characters.md)
