# 碰撞、接触与摩擦

[首页](../../../README.md) › [研究地图](../README.md) › [研究问题与挑战](README.md)

碰撞检测给出候选几何对与接触时刻。接触模型规定允许的相对运动、力或冲量。数值求解器在离散时间内近似满足这些关系。三个环节的误差应分别记录。

## 几何检测

宽阶段使用包围体、层次结构或空间哈希剔除无关几何对。窄阶段执行具体图元测试。离散检测只检查指定时刻，连续碰撞检测（CCD）还检查给定运动插值覆盖的时间区间。

- [Collision Detection for Deformable Objects](https://diglib.eg.org/items/120c9eda-8557-4563-b6df-5e3fa976a3e1)综述包围体层次、空间划分与距离场。
- [Tight Inclusion 与 CCD 基准](https://continuous-collision-detection.github.io/tight_inclusion/)提供近退化几何下的保守检测与对比数据。漏检、误报、容差和查询时间分别统计。
- [薄结构](../systems/cloth-and-rods.md)需要区分中面距离、物理厚度、邻接排除与自接触。刚体旋转路径的连续检测涉及与线性顶点轨迹不同的假设。

## 响应模型

| 表述 | 典型变量 | 代表方法与适用条件 |
| --- | --- | --- |
| 瞬时冲击 | 法向冲量、恢复系数 | [冲量动力学](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html)，碰撞前后的速度跳变 |
| 持续接触 | 间隙、法向力或离散冲量 | [刚体接触力](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf)、[隐式时间步进](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf)，需区分位置、速度与加速度层级 |
| 柔顺接触 | 穿入量或约束违背、刚度、阻尼 | 罚力或柔顺约束允许有限变形，高刚度影响时间步与条件数 |
| 位置修正 | 位置、姿态、乘子 | [PBD 与 XPBD](../methods/constraints.md)，关注投影顺序、柔度及子步 |
| 严格可行路径 | 距离势垒或显式不等式、可行步长 | [IPC 与无势垒路线](../methods/ipc.md)，需检查初态、几何轨迹和求解容差 |

## 多接触与初始相交

[Untangling Cloth（2003）](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf)研究已有相交下的布料解缠。[Robust Treatment of Simultaneous Collisions（2008）](https://www.cs.columbia.edu/cg/RTSC/)处理多个碰撞相互影响的情形。[Asynchronous Contact Mechanics（2009）](https://www.cs.columbia.edu/cg/ACM/)采用异步积分与接触势的分层处理。依赖无交初态的方法还需要单独的初始几何检查。

## 摩擦与验证

库仑模型以法向作用量限定切向作用量。静摩擦允许在摩擦锥内维持黏着，滑动时切向力反抗相对运动。摩擦锥线性化、正则化和接触法向更新均可改变黏滑转换。

评价场景包括斜面起滑、静止堆叠、高速薄片与多层布料。主要指标为最小间距、接触冲量、起滑角、残余速度和单位物理时间成本。

综述与实现　[SIGGRAPH 接触与摩擦课程](https://siggraphcontact.github.io/) · [接触模型比较研究](https://arxiv.org/abs/2304.06372) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [互补求解与迭代](../methods/solvers.md)
