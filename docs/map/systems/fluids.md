# 液体、烟雾与火焰

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

图形学流体模拟常将速度输运、外力、黏性与压力投影分步处理。液体需要追踪自由表面。烟雾涉及密度、温度等场的输运。燃烧还涉及反应、热释放及可能的体积膨胀。

## 主要文献

| 方向 | 资料 | 主要内容 |
| --- | --- | --- |
| 网格流体 | Stam（1999）· [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 半拉格朗日输运、隐式扩散与压力投影。大步长下仍需关注数值耗散 |
| 液体与自由面 | Foster、Fedkiw（2001）· [Practical Animation of Liquids](https://graphics.stanford.edu/papers/water/water.pdf)，Enright 等（2002）· [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | 水面表示、粒子辅助追踪及界面细节 |
| 波浪 | [Water Wave Packets（2017）](https://visualcomputing.ist.ac.at/publications/2017/WWP/) | 用波包表示色散与传播，适用范围取决于波浪模型假设 |
| 格子玻尔兹曼方法 | [Kinetic Simulation of Turbulent Multifluid Flows（2024）](https://www.physicsbasedanimation.com/2024/05/11/kinetic-simulation-of-turbulent-multifluid-flows/) | 将多相场与格子速度分布结合，处理不同混溶条件 |
| 多尺度两相流 | [A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows（2026）](https://alexey.stomakhin.com/research/unifluids.html) | 统一处理网格可分辨的分层流与亚网格分散相 |
| 连续场表示 | [Gaussian Fluids（2025）](https://xjr01.github.io/GaussianFluids/) | 以高斯函数表示速度场，结合空间微分与优化求解 |

## 自由表面与多尺度

- [八叉树流体（2004）](https://physbam.stanford.edu/papers/stanford2004-02.pdf)在局部提高空间分辨率。[黏性自由表面（2008）](https://www.cs.ubc.ca/labs/imager/tr/2008/Batty_ViscousFluids/)关注黏性边界离散及卷曲、屈曲等现象。
- [Wave Particles（2007）](https://www.cemyuksel.com/research/waveparticles/)与波包方法以降维方式表示水波。它们的主要用途是自由表面传播，翻卷、卷气和破碎通常需要另行建模。
- [多材料网格追踪](https://www.cs.columbia.edu/cg/multitracker/)处理泡沫、液膜与交汇线。几何重建和界面力离散共同影响小尺度稳定性。

## 烟雾与燃烧

- Fedkiw、Stam、Jensen（2001）· [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/)引入涡量约束力以补偿粗网格烟雾中的细节损失。
- Nguyen 等（2002）· [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/)以反应界面描述燃料与高温产物。
- [涡粒子法（2005）](https://www.graphics.stanford.edu/papers/vortex_particle-sig05/)以随动粒子传递小尺度旋转信息，结合网格求解烟雾、水体和爆炸效应。
- [Wavelet Turbulence（2008）](https://graphics.stanford.edu/~djames/publication/wavelet-turbulence-for-fluid-simulation/)利用多尺度信号补充细节。[流映射（Flow Maps）](../methods/flow-maps.md)关注输运过程本身的耗散，两者的评价依据不同。
- [Flamescapes（2026）](https://helgewrede.github.io/flamescapes/)研究野地与城市交界区域的火灾传播，涉及不同燃料和空间尺度。

## 路线与资料

网格方法侧重离散散度、压力投影和边界处理。[光滑粒子流体动力学（SPH）](../methods/sph.md)通过粒子邻域构造算子。[粒子与网格传递](../methods/particle-grid.md)结合粒子输运和网格求解。[界面、边界与拓扑变化](../problems/interfaces.md)比较液面追踪与多相耦合。

综述与实现　[图形学流体模拟综述](https://link.springer.com/article/10.1007/s41095-023-0368-y) · [Bridson 教材](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) · [SIGGRAPH 讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) · [软件索引](../../resources/software.md#流体与连续介质)
