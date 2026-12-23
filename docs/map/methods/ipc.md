# 增量势接触（IPC）

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

IPC 将障碍势、隐式时间推进、可行步长与非线性优化结合。研究目标是在大形变和密集接触条件下保持几何可行性。IPC 可与有限元、薄壳或刚体表示组合。

## 计算环节

| 环节 | 作用 | 边界条件 |
| --- | --- | --- |
| 接触候选 | 识别进入激活范围的图元 | 厚度、邻接关系和运动包围体影响候选集合 |
| 距离势垒 | 使逼近不可行边界的代价增大 | 势垒参数影响刚度、条件数和近接触行为 |
| 可行步长 | 通过 CCD 及必要的单元检查限制搜索方向上的移动 | 依赖初值、运动插值及几何查询的保守性 |
| 摩擦与迭代 | 处理切向耗散、法向信息更新与非线性收敛 | 与静摩擦精度、滑移正则化及停止条件相关 |

## 文献与实现

| 工作 | 研究重点 |
| --- | --- |
| Li 等（2020）· [Incremental Potential Contact](https://ipc-sim.github.io/) | 大形变弹性体的可行时间步与接触优化 |
| [Codimensional IPC（2021）](https://ipc-sim.github.io/C-IPC/) | 曲线、薄面与体积混合接触，涉及厚度和自接触 |
| [Intersection-free Rigid Body Dynamics（2021）](https://ipc-sim.github.io/rigid-ipc/) | 刚体位姿与旋转轨迹的碰撞处理 |
| [GIPC（2024）](https://hku-cg.github.io/publication/gipc-2024/) | 势垒能量的 Gauss–Newton 近似与 GPU 实现 |
| [Robust and Efficient Penetration-Free Elastodynamics without Barriers（2026）](https://simulation-intelligence.github.io/barrier-free/) | 以显式非穿透约束处理接触，为势垒路线提供对照 |

[IPC 原始实现](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [GPU IPC](https://github.com/KemengHuang/GPU_IPC)

## 评价

几何无穿透、材料无翻转、非线性残差与库仑摩擦精度是不同性质。应分别报告最小距离、单元行列式、迭代停止条件和黏滑变化。碰撞工具库提供几何与接触算子，完整时间积分还需要材料模型和求解流程。

关联　[碰撞、接触与摩擦](../problems/contact.md) · [布料、薄壳、杆与毛发](../systems/cloth-and-rods.md) · [时间积分与稳定性](time-integration.md) · [数值求解与优化](solvers.md)
