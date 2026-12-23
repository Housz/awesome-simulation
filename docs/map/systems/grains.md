# 沙、雪与颗粒材料

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

颗粒运动的表示取决于目标尺度。离散元保留粒间接触与转动。连续介质以密度、应力和内部变量描述集体运动。材料点法中的计算粒子通常代表一部分材料体积，粒子数量与实际沙粒数量可以不同。

## 尺度与本构

| 表示 | 保留的信息 | 文献与局限 |
| --- | --- | --- |
| 离散颗粒 | 单粒几何、转动、接触和摩擦 | [刚体方法](rigid.md)与[接触模型](../problems/contact.md)。颗粒数和接触密度决定开销 |
| 摩擦性流动 | 宏观速度、压力及屈服条件 | Zhu、Bridson（2005）· [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf)，采用网格与粒子混合方法 |
| 可压实积雪 | 弹性形变、塑性压实、硬化 | Stomakhin 等（2013）· [A Material Point Method for Snow Simulation](https://alexey.stomakhin.com/research/snow.html) |
| 摩擦塑性 | 压力相关屈服与剪切流动 | Klár 等（2016）· [Drucker–Prager Elastoplasticity for Sand Animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| 数值均质化 | 细观几何与宏观应力响应 | [颗粒材料均质化（2025）](https://visualcomputing.ist.ac.at/publications/2025/HomogenizedSand/)从离散尺度提取连续模型所需信息 |

## 代表算例

堆积角用于表征稳定堆积，柱体坍塌用于比较流动距离和前沿速度，加载与卸载循环用于区分可恢复形变和塑性历史。只比较最终形状很难分离摩擦、数值耗散与材料硬化的影响。

大刚度条件下的速度与应力混合离散见[材料点法（MPM）](../methods/mpm.md)。饱和与非饱和混合材料中的多相作用见[多物理场耦合与相变](coupled.md)。

实现　[Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) · [传递规则](../methods/particle-grid.md)
