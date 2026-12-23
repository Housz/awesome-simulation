# 控制、设计与反问题

[首页](../../../README.md) › [研究地图](../README.md) › [研究问题与挑战](README.md)

给定模型和输入，正向模拟输出状态轨迹。反问题通过观测或设计目标约束未知量。优化变量可以是初始条件、材料、几何、外力或控制序列。

| 任务 | 未知量与目标 | 代表研究 |
| --- | --- | --- |
| 动画控制 | 调整外力或源项，使指定时刻的密度场接近关键帧 | Treuille 等 · [Keyframe Control of Smoke Simulations（2003）](https://grail.cs.washington.edu/projects/smokeControl/) |
| 复杂流体控制 | 从长时间序列的目标误差反推控制输入 | McNamara 等 · [Fluid Control Using the Adjoint Method（2004）](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) |
| 材料辨识 | 用测量数据标定方向相关的拉伸与弯曲响应 | [织物测量与拟合](../learning.md#材料与本构) |
| 逆向设计 | 寻找使裙摆达到目标张角的布料参数 | [DiffCloth（2022）](https://people.csail.mit.edu/liyifei/publication/diffcloth/) |
| 交互创作 | 将混合、输运与用户指定的局部操作结合 | [Mixwell（2026）](https://dougjam.github.io/mixwell-2026/)、[制作流程](https://www.disneyanimation.com/process/simulation/) |

## 辨识与验证

相近的轮廓可能来自不同的刚度、密度、阻尼或边界条件。辨识实验需说明可观测量、参数范围和正则化。用于估计的动作与用于验证的动作应分开。

控制允许外力主动改变运动。材料辨识要求估计结果能在独立条件下预测物理响应。逆向设计则主要评价目标达成、约束满足和对扰动的敏感性。

## 求解路径

[可微模拟](../methods/differentiable.md)提供梯度计算手段。接触切换、断裂等离散事件会影响梯度的连续性。可选路线还包括无导数搜索和代理模型。[数据驱动与学习型模拟](../learning.md)按学习部分的位置区分相关方法。
