# 粒子与网格传递

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

粒子携带随材料运动的状态，背景网格用于计算压力、力或边界响应。粒子到网格的传递常写作 P2G，反向传递写作 G2P。传递规则与网格上的物理方程可以独立变化。

## 同一网格更新下的对比

| 方案 | 关键操作 | 典型特征 |
| --- | --- | --- |
| PIC | 将更新后的网格速度插值回粒子 | 反复往返产生滤波，速度变化趋于平滑 |
| FLIP | 把网格速度变化量插值后累加到原粒子速度 | 降低传递耗散，网格无法感知的粒子模式可能累积 |
| APIC | 每个粒子携带平移及局部仿射速度信息 | 更好地保留旋转和局部线性速度变化，增加存储与运算 |
| PolyPIC | 将局部表示扩展到更高阶的多项式基 | 提高局部近似能力，增加拟合与稳定性要求 |

## 文献脉络

- Brackbill、Ruppel（1986）· [FLIP](https://www.sciencedirect.com/science/article/pii/0021999186902111)讨论粒子与网格间的增量传递。[Animating Sand as a Fluid（2005）](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf)将相关传递用于图形学颗粒模拟。
- Jiang 等（2015）· [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/)讨论动量传递、滤波和粒子速度近似。
- Fu 等（2017）· [A Polynomial Particle-In-Cell Method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf)扩展局部速度空间。[MLS-MPM（2018）](https://yuanming.taichi.graphics/publication/2018-mlsmpm/)从移动最小二乘角度联系传递与应力离散。

## 误差定位

固定粒子分布并关闭外力和压力更新。均匀平移、刚体旋转与局部涡旋的往返传递可分别检查线动量、角动量和小尺度耗散。完整流体场景还叠加压力、输运与边界误差。

演示与实现　[PIC / FLIP 实验](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) · [Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) · [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm)

关联　[材料点法（MPM）](mpm.md) · [液体、烟雾与火焰](../systems/fluids.md) · [流映射（Flow Maps）](flow-maps.md)
