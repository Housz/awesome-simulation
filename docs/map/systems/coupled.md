# 多物理场耦合与相变

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

耦合模型需要明确各子系统的状态、交换量、交换时刻和界面条件。单向耦合仅将一侧结果作为另一侧输入，双向耦合包含反馈。分区求解也可以实现双向耦合。

## 典型问题

| 系统 | 交换与约束 | 代表文献 |
| --- | --- | --- |
| 水、烟与薄壳 | 表面速度、法向通量、压力载荷 | [Coupling Water and Smoke to Thin Deformable Shells（2005）](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) |
| 不可压流与刚体 | 压力、不可穿透条件与物体动量 | Batty 等 · [Variational Fluid–Solid Coupling（2007）](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) |
| 温度与相变 | 热量、相态、材料响应 | [Augmented MPM for Phase-Change and Varied Materials（2014）](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) |
| 液膜、织物与毛发 | 吸附、排液、毛细力与毛发运动 | [液体与毛发](https://www.cs.columbia.edu/cg/liquidhair/index.html)、[细结构模型](cloth-and-rods.md) |
| 异构离散 | 显式与隐式子系统间的相互作用 | [A Dynamic Duo of Finite Elements and Material Points（2024）](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) |
| 空气、水与沙 | 相体积分数、动量交换与体积保持 | [Volume-Preserving LBM–MPM Coupling（2026）](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) |

## 计算组织

分区方法允许子系统采用不同离散和时间步。显式交换可能在强反馈下产生时间滞后。界面迭代或统一求解可提高耦合一致性，同时增加每步工作量。验证应包括界面穿透、动量或热量收支及步长敏感性。

综述　[Multiphysics Simulation Methods in Computer Graphics](https://multi.physics-simulation.org/) 汇集 Eurographics 综述和教程。

关联　[界面、边界与拓扑变化](../problems/interfaces.md) · [时间积分与稳定性](../methods/time-integration.md) · [材料点法（MPM）](../methods/mpm.md) · [数值求解与优化](../methods/solvers.md)
