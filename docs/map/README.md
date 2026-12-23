# 研究地图

[首页](../../README.md)

[物理系统与现象](systems/README.md) · [研究问题与挑战](problems/README.md) · [物理模型与计算方法](methods/README.md) · [数据驱动与学习型模拟](learning.md)

研究按三种关系组织。**物理系统**限定状态变量和运动规律，**研究问题**界定需要满足的条件或评价目标，**计算方法**描述从连续模型到可执行算法的选择。一个问题可跨越多个系统，一种方法也可服务于多个问题。

## 交叉索引

| 物理系统与现象 | 共性问题 | 相关方法 |
| --- | --- | --- |
| [关节机构与刚体堆叠](systems/rigid.md) | [冲击、静摩擦与关节漂移](problems/contact.md) | [约束动力学](methods/constraints.md)、[互补与分块求解](methods/solvers.md) |
| [大变形固体](systems/solids.md) | [单元翻转与高刚度](problems/quality.md) | [FEM](methods/fem.md)、[预条件与降阶](methods/scalability.md) |
| [衣物与薄壳](systems/cloth-and-rods.md) | [自接触、厚度与摩擦](problems/contact.md) | [IPC](methods/ipc.md)、[XPBD 与 PD](methods/constraints.md) |
| [毛发与细杆](systems/cloth-and-rods.md#杆与毛发) | [润湿与多尺度耦合](problems/interfaces.md) | [杆模型](methods/models.md)、[流固交换](systems/coupled.md) |
| [液滴与自由水面](systems/fluids.md) | [界面合并、边界与质量守恒](problems/interfaces.md) | [SPH](methods/sph.md)、[FLIP 与 APIC](methods/particle-grid.md) |
| [烟雾与火焰](systems/fluids.md#烟雾与燃烧) | [输运耗散与涡量损失](problems/quality.md) | [流映射](methods/flow-maps.md)、[算子分裂](methods/time-integration.md) |
| [积雪与沙土](systems/grains.md) | [压实、屈服与摩擦](methods/models.md) | [MPM](methods/mpm.md)、[粒子与网格传递](methods/particle-grid.md) |
| [断裂、撕裂与切割](systems/solids.md#断裂与切割) | [裂纹扩展与拓扑更新](problems/interfaces.md) | [单元离散](methods/fem.md)、[自适应](methods/scalability.md) |
| [传热、相变与多相流](systems/coupled.md) | [跨界面通量与双向耦合](problems/interfaces.md) | [材料点法](methods/mpm.md)、[耦合线性系统](methods/solvers.md) |
| [振动声与液体声](systems/sound.md) | [声音反演](problems/inverse.md) | [模态降阶](methods/scalability.md)、[可微模拟](methods/differentiable.md) |
| [角色与生物运动](systems/characters.md) | [轨迹控制与设计](problems/inverse.md) | [多体动力学](systems/rigid.md)、[地面接触](problems/contact.md) |

## 方法之间的关系

- **层次**　FEM 确定空间近似，隐式欧拉确定时间离散，牛顿法迭代求解非线性方程。三者可用于同一弹性体模拟。
- **组成**　MPM 可采用 APIC 进行粒子与网格之间的动量传递。APIC 也可用于液体模拟。
- **替代**　PIC、FLIP 和 APIC 的传递规则可在相同投影求解器下比较。改变传递方式与改变材料本构对应不同实验。
- **跨层**　IPC 同时涉及接触建模、时间步优化与碰撞检测。主条目位于计算方法，接触问题页比较其与其他路线的差异。

## 交叉专题

[数据驱动与学习型模拟](learning.md)按学习算法介入模拟的位置归类。[可微模拟](methods/differentiable.md)讨论目标量对输入参数的导数，[控制、设计与反问题](problems/inverse.md)讨论待估计的参数、可观测量与目标函数。这三者可以独立使用，也可以共同构成反演流程。

[资源索引](../resources/README.md)收录教材、课程、学者和实现。研究论文与方法演变按专题编排。
