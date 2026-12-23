# 降阶、自适应与并行计算

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

计算加速可改变状态空间、局部分辨率、迭代谱性质或执行方式。前三类可能改变近似误差和收敛行为，硬件并行还涉及同步、访存及数值精度。

## 模型降阶与自适应

| 路线 | 代表资料 | 主要边界 |
| --- | --- | --- |
| 线性子空间 | Barbič、James · [Real-Time Subspace Integration（2005）](https://publications.ri.cmu.edu/real-time-subspace-integration-for-st-venant-kirchhoff-deformable-models)，[降阶讲义](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) | 基空间外的局部变形与接触可能被忽略 |
| 采样积分 | An 等 · [Optimizing Cubature（2008）](https://graphics.stanford.edu/~djames/publication/optimizing-cubature-for-efficient-integration-of-subspace-deformations/) | 降低非线性内力积分开销，样本覆盖影响外推 |
| 非线性子空间 | [潜空间动力学与学习基](../learning.md#状态表示与演化) | 除表示误差外还需计入映射导数和低维求解开销 |
| 自适应离散 | [各向异性重网格](https://escholarship.org/uc/item/5s1775xd)、[步内重网格](https://zferg.us/research/in-timestep-remeshing/) | 需控制误差指示、拓扑更新与状态转移 |
| 渐进式预览 | [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | 评价首帧延迟、预览与最终细节的一致性 |

## 多层求解与域分解

多重网格通过粗空间校正细网格平滑难以消除的误差。域分解通过局部子问题与界面交换传播修正。作为预条件器时，二者通常仍以原始离散方程为求解目标。

- [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505)介绍平滑、限制、延拓与粗层校正。
- [GPU 多层加性 Schwarz 预条件器（2022）](https://wanghmin.github.io/publication/wu-2022-gbm/)面向布料与变形固体。[Fast Galerkin Multigrid（2025）](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-Fast-Galerkin.pdf)处理非结构网格的层级运算。
- [Heterogeneous Subspace Corrections（2026）](https://wanghmin.github.io/publication/guo-2026-hsc/)针对不同刚度材料和接触导致的病态系统。

## 计算架构

[SPGrid](https://graphics.cs.wisc.edu/Papers/2014/SABS14/)研究稀疏规则网格访问。[SymX](https://vci.rwth-aachen.de/publication/0596/)从能量表达式生成导数计算。[GAMES401](https://games-cn.org/games401/)覆盖 GPU 并行模拟实践。[CAMA](https://wanghmin.github.io/publication/tang-2016-cam/)把布料接触处理与并行矩阵组装结合。显式组装与无矩阵算子的成本应同时考虑内存、预条件器构建和重复算子应用。

关联　[数值求解与优化](solvers.md) · [精度、稳定性与计算性能](../problems/quality.md) · [代码、引擎与工具](../../resources/software.md)
