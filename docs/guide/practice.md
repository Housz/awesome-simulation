# 编程与论文复现

[首页](../../README.md) › [学习指南](README.md)

## 基准场景

| 场景 | 受控变量 | 主要检验量 | 参考实现或资料 |
| --- | --- | --- | --- |
| 单自由度弹簧 | 质量、刚度、步长、阻尼 | 周期误差、振幅衰减、能量漂移 | [离散时空](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html) |
| 四面体拉伸 | 材料参数、边界、单元质量 | 应变能、受力、梯度差分误差 | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) |
| 布料堆叠 | 厚度、摩擦、时间步、初始间距 | 最小间距、穿透、拉伸误差、耗时 | [IPC](https://github.com/ipc-sim/IPC)、[PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) |
| 水柱坍塌 | 分辨率、重力、边界条件 | 前沿位置、密度误差、体积变化 | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH)、[Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) |
| 涡旋输运 | 速度场、网格、时间步 | 轮廓误差、涡量与动能衰减 | [BiMocq²](https://github.com/ziyinq/Bimocq)、[Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) |

## 复现记录

- **来源**　论文、代码版本、数据来源、许可、依赖和构建选项。
- **离散设置**　单位、物理参数、初边值、自由度、时间步、收敛容限与随机种子。
- **结果**　参考数据、定义明确的误差、轨迹或统计量、失效案例。数值收敛、实验一致性与视觉效果分别报告。
- **性能**　同一段模拟时间内的总耗时、峰值内存、预处理与逐步开销。GPU 计时包含必要同步，并区分数据传输和内核执行。
- **可比性**　更换求解器时尽量固定离散系统。更换物理模型时使用共同的可观测量。学习方法额外报告数据、训练及分布外误差。

[Code Replicability in Computer Graphics](https://replicability.graphics/) 收录部分图形学论文的代码运行记录。成功编译只说明特定环境下具备运行条件。

相关目录　[精度、稳定性与计算性能](../map/problems/quality.md) · [代码、引擎与工具](../resources/software.md) · [数据驱动与学习型模拟](../map/learning.md)
