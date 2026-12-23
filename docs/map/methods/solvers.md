# 数值求解与优化

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

非线性方程、二次子问题、互补系统和线性方程组需要不同的求解结构。比较之前需固定离散目标、约束与容差。

## 非线性与分块迭代

| 路线 | 每轮更新 | 主要代价 |
| --- | --- | --- |
| 牛顿与[投影牛顿](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) | 按局部二阶近似求全局方向，必要时修正负曲率并线搜索 | 切线构建、线性求解和可行步长 |
| [拟牛顿](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | 用近似曲率或历史信息构造方向 | 近似质量、预分解有效期 |
| [局部与全局交替](constraints.md#投影动力学及其推广) | 局部投影和全局一致性求解 | 局部更新、矩阵复用和整体收敛率 |
| [Vertex Block Descent（2024）](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | 将增量势按顶点自由度分块，逐块更新 | 局部曲率、着色并行与误差传播 |
| [Augmented Vertex Block Descent（2025）](https://graphics.cs.utah.edu/research/projects/avbd/) | 结合增广拉格朗日思想处理刚性与约束 | 乘子更新、惩罚参数与有限迭代误差 |

## 线性系统与预条件

- **直接法**　Cholesky 分解适用于对称正定系统。结构固定时可复用符号分析。数值分解能否复用取决于矩阵值。
- **CG 与 PCG**　共轭梯度法要求对称正定算子。预条件共轭梯度法使用相容的正定预条件器改善谱分布。[Shewchuk 讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)与[Saad 教材](https://epubs.siam.org/doi/book/10.1137/1.9780898718003)给出推导。
- **鞍点系统**　显式乘子常产生不定 KKT 系统。可采用适配不定系统的分解或迭代，也可消元形成 Schur 补。约束冗余和压力零空间会影响可逆性。

## 接触迭代

投影 Gauss–Seidel（PGS）逐项更新冲量或乘子并投影到允许集合。[Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf)是实时刚体中的相关实践。[精确约化库仑摩擦的分裂方法（SCA 2026）](https://www.cs.ubc.ca/research/fbf-friction/)则从摩擦问题的数学分解构建迭代。多接触下的更新顺序、热启动和摩擦近似都会影响有限迭代结果。

内层线性残差、外层非线性残差和几何违约量应分开报告。[学习型迭代](../learning.md#混合求解)以相同目标与时间预算作对照。

资料　[线性系统讲义](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html) · [降阶、自适应与并行计算](scalability.md) · [数值库](../../resources/software.md#线性代数与并行工具)
