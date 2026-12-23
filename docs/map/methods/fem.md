# 有限元法（FEM）

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

有限元法在单元上构造有限维近似空间，通过弱形式或能量离散形成系统方程。材料本构、单元类型和时间积分分别影响物理响应、空间误差与时序误差。

## 从连续模型到离散计算

1. 参考构型确定单元几何、基函数和积分权重。线性四面体的单元内部形变梯度为常量。
2. 本构关系将形变和材料历史映射为应力。超弹性模型可由储能密度求导得到应力。
3. 单元贡献汇集为内力与切线矩阵。显式推进需要质量和力，隐式方法通常还需切线或其近似。
4. 边界条件与接触决定额外约束。正定性与零空间决定线性求解器的适用范围。

## 代表文献

| 主题 | 文献 | 技术意义 |
| --- | --- | --- |
| 基础 | Sifakis、Barbič · [FEM Simulation of 3D Deformable Solids](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 三维弹性、有限元实现与模型降阶 |
| 单元翻转 | Irving 等（2004）· [Invertible Finite Elements](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | 在发生退化或翻转后延拓材料响应，区别于严格阻止翻转 |
| 准静态软组织 | Teran 等（2005）· [Robust Quasistatic Finite Elements and Flesh Simulation](https://diglib.eg.org/items/4298110a-8085-4d14-a925-b683cc125b9e) | 在给定构型和边界条件下求弹性平衡 |
| 大形变本构 | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | 改进极端变形下的体积响应和导数处理 |
| 制作实践 | Kim、Eberle · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 形变梯度、谱分解、材料导数与实现细节 |
| 近不可压缩 | [MiNNIE（2024）](https://asia.siggraph.org/2024/presentation/?id=papers_148&sess=sess141) | 混合离散与多重网格，用于缓解体积锁定和求解开销 |
| 高阶薄壳 | [B-Spline Finite Elements for Cloth（2026）](https://simulation-intelligence.github.io/BS-Cloth/) | 改变空间基函数和连续性，以近似薄壳弯曲 |

## 评价与实现

单元拉伸、刚体旋转、体积压缩和弯曲测试分别检查材料响应、客观性、体积锁定与空间逼近。线性系统收敛只说明当前离散问题的求解状态。

[教学代码](https://github.com/phys-sim-book/solid-sim-tutorial) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark)

关联　[可变形固体、断裂与切割](../systems/solids.md) · [时间积分与稳定性](time-integration.md) · [增量势接触（IPC）](ipc.md) · [降阶、自适应与并行计算](scalability.md)
