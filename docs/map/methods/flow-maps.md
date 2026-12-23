# 流映射（Flow Maps）

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

流映射描述同一流体微团在两个时刻之间的位置对应。前向映射推进材料位置，后向映射给出当前采样点的来源。对向量、协向量或涡量进行输运时，还可能需要映射导数。

## 研究路线

| 文献 | 表示和计算 | 主要权衡 |
| --- | --- | --- |
| [Stable Fluids（1999）](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 单步半拉格朗日回溯 | 实现直接，重复重采样会耗散高频信息 |
| [BiMocq²（2019）](https://www.math.ucla.edu/~cffjiang/research/qu2019advection/qu2019advection.pdf) | 双向映射与误差修正 | 长程输运精度与映射畸变、重置频率 |
| [Covector Fluids（2022）](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | 协向量形式与映射导数 | 改变被输运量及其变换方式 |
| [Neural Flow Maps（2023）](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 以神经速度缓存表示时空速度历史 | 长时间轨迹查询与拟合开销 |
| [Particle Flow Maps（2024）](https://pfm-gatech.github.io/pfm-website/index.html) | 由粒子携带流映射相关状态 | 减少历史查询，需处理粒子覆盖与重采样 |
| [Leapfrog Flow Maps（2025）](https://yuchen-sun-cg.github.io/projects/lfm/) | 混合速度与冲量，采用交错时间推进 | 面向实时预算的精度与成本平衡 |
| [Vortex Particle Flow Maps（2025）](https://vpfm.sinanw.com/) | 涡粒子和流映射结合 | 关注涡结构演化与速度场恢复 |

## 对照实验

旋转场可检查回溯误差，涡环相互作用用于观察结构保持与耗散。比较时应固定网格或有效空间分辨率，报告重置、压力投影及速度历史维护的成本。显式添加的湍流细节应单独评估。

代码　[BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps)

关联　[液体、烟雾与火焰](../systems/fluids.md) · [粒子与网格传递](particle-grid.md) · [神经表示](../learning.md#状态表示与演化)
