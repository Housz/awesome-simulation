# 刚体与多体动力学

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[模型与算法](#模型与算法) · [多体表示](#多体表示) · [关节动力学与接触求解](#关节动力学与接触求解) · [基准场景与计算成本](#基准场景与计算成本) · [刚体综述与实现](#刚体综述与实现)

刚体以位姿、线速度和角速度描述整体运动。多体系统还需要关节拓扑、允许的相对运动与外部接触。自由度表示会改变约束规模、矩阵结构和奇异性来源。

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Kenny Erleben](people.md#p-erleben-kenny) · [Takahiro Harada](people.md#p-harada-takahiro) · [Ben Jones](people.md#p-jones-ben) · [Young J. Kim](people.md#p-kim-young) · [Zoran Popović](people.md#p-popovic-zoran) · [Tamar Shinar](people.md#p-shinar-tamar) · [Kui Wu](people.md#p-wu-kui)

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

**相关研究者**　[Roy Featherstone](people.md#p-featherstone-roy) · [Zherong Pan](people.md#p-pan-zherong)

## 关节动力学与接触求解

| 问题 | 输入与输出 | 典型算法 |
| --- | --- | --- |
| 逆动力学 | 从位姿、速度、加速度和外力求广义驱动力 | 递归牛顿–欧拉算法（RNEA） |
| 正动力学 | 从状态和驱动力求加速度 | 关节体算法（ABA），或由复合刚体算法（CRBA）构造质量矩阵后求解 |
| 闭环与接触 | 联合求解满足连接、非穿透及摩擦条件的状态增量 | 乘子法、[互补时间步进](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf)、[序列冲量](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf)、[刚体 IPC](https://ipc-sim.github.io/rigid-ipc/) |

[Featherstone](https://link.springer.com/book/10.1007/978-1-4899-7560-7) 的树形递归避免显式处理树内关节约束。闭环可在切开后加入闭合条件。[关节体隐式积分](https://arxiv.org/abs/2010.14691)把高刚度驱动与姿态更新放在同一时间步内处理。[Vibrational Affine Body Dynamics（2026）](https://sa2026.conference-schedule.org/presentation/?id=papers_1178&sess=sess124)在整体运动之外保留振动响应，适用于刚性近似不足的场景。

**相关研究者**　[Sheldon Andrews](people.md#p-andrews-sheldon) · [David Baraff](people.md#p-baraff-david) · [Erin Catto](people.md#p-catto-erin) · [Erwin Coumans](people.md#p-coumans-erwin) · [Jeff Trinkle](people.md#p-trinkle-jeff)

## 基准场景与计算成本

- **无外力自由旋转**　比较角动量、转动能与旋转矩阵正交误差。姿态归一化可以修正表示误差，但无法保证动量守恒。
- **长链与闭环**　[交互式关节演示](https://matthias-research.github.io/pages/tenMinutePhysics/25-joints.html)可观察连接点的相对运动。逐步增加杆数和质量比，区分树形递归、约束组装和闭环迭代成本。测量关节漂移与驱动力误差。
- **堆叠、冲击与穿透**　分别测量静止抖动、反弹速度和初始穿透消解。[S4R（2026）](https://frank-zy-dou.github.io/projects/S4R/index.html)研究已有相交下的刚体配置修复。

[Pinocchio](https://github.com/stack-of-tasks/pinocchio)、[RBDL](https://github.com/rbdl/rbdl)适合分离测试正逆动力学。[Box2D](https://box2d.org/)、[Bullet](https://github.com/bulletphysics/bullet3)和[MuJoCo](https://mujoco.org/)支持含接触的场景。跨引擎对照需统一质量属性、碰撞几何、恢复系数、摩擦和子步设置。

## 刚体综述与实现

[Bender 等的刚体动力学综述](https://animation.rwth-aachen.de/publication/0525/)覆盖表示、积分、碰撞与约束。[软件索引](software.md#刚体与多体)区分完整引擎和动力学算法库。

关联　[碰撞检测与接触响应](contact.md#碰撞检测与接触响应) · [约束、投影与优化框架](integration.md#约束投影与优化框架) · [数值求解与优化](solvers.md#数值求解与优化) · [角色动力学](characters.md)
