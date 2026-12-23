# 快速上手

[首页](../../README.md) › [学习指南](README.md)

以下演示来自 Matthias Müller 的 [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html)，可直接在浏览器运行。每次只改一个参数，先记录预期，再对照运动结果。

| 实验 | 操作 | 观察与解释 |
| --- | --- | --- |
| [刚体运动](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html) | 固定场景，调整 Time step size，重新开始 | 比较相同模拟时刻的姿态。步长会改变积分误差，画面刷新率是另一个量。 |
| [布料折叠](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html) | 切换 Handle collisions，保持弯曲柔度不变 | 观察多层布的穿越与堆叠。弯曲刚度和非穿透条件作用在不同的自由度关系上。 |
| [水体晃动](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | 打开 Particles 和 Grid，在 PIC 与 FLIP 两端分别运行 | 比较波动衰减和粒子噪声。两种传递规则从同一网格提取不同信息。 |

## 第一个程序

[GAMES103](https://games-cn.org/games103/) 的质点弹簧练习适合作为第一个程序。

1. 先实现一个固定端和一个自由质点。记录静止长度、质量、刚度与步长。
2. 关闭重力和阻尼，将自由质点沿弹簧方向拉开少许。用振幅和周期检查时间积分。
3. 扩展为布面网格，固定两个角，加入重力和球形障碍物。分别记录拉伸误差与最小间距。
4. 将步长减半，模拟相同的物理时长。比较运动轨迹和总耗时。

流体方向可从[二维欧拉网格实验](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html)开始，对照输运前后与压力投影前后的速度场。

下一步可进入[时间积分与稳定性](../map/methods/time-integration.md)、[碰撞、接触与摩擦](../map/problems/contact.md)与[粒子与网格传递](../map/methods/particle-grid.md)。
