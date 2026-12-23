# 可微模拟

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

可微模拟研究输出或目标量对输入、初态和物理参数的导数。导数可用于材料辨识、运动控制、设计优化和学习。实现可基于解析导数、自动微分或隐式微分。

## 导数对象

设一个时间步满足 $R(x_{n+1},x_n,\theta)=0$。在局部光滑、状态雅可比可逆且当前状态固定时，下一状态对参数的偏导满足

$$
R_{x_{n+1}}\frac{\partial x_{n+1}}{\partial\theta}=-R_\theta .
$$

多步模拟的总导数还包括先前状态的参数依赖。直接对固定次数迭代求导得到具体程序的导数。隐式微分基于离散方程的局部解，前向求解误差会影响二者的一致性。

## 代表路线

| 工作 | 导数与应用 |
| --- | --- |
| [Fluid Control Using the Adjoint Method（2004）](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | 沿时间反传控制目标对流体输入的敏感性 |
| [ChainQueen](https://yuanming.taichi.graphics/publication/2019-chainqueenthesis/)、[DiffTaichi（2020）](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | 可微材料点模拟及模拟程序的源代码变换 |
| [DiffPD](https://diffpd.csail.mit.edu/) | 利用投影动力学结构加快隐式弹性模拟的反向计算 |
| [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/)、[接触形变的可微求解](https://huangzizhou.github.io/research/diffipc.html) | 处理接触和摩擦下的导数、材料与形状优化 |
| [接触梯度分析（2023）](https://proceedings.mlr.press/v211/zhong23a.html) | 区分碰撞时刻变化与离散碰撞响应对导数的贡献 |
| [SIGGRAPH 2026 专题研讨会](https://dpgai.github.io/SIGGRAPH2026/) | 可微物理在图形学、设计与学习中的研究议题，属于研讨会资料 |

## 梯度检验

方向导数与中心差分应在一组扰动幅度下比较。接触集改变、干摩擦黏滑切换和拓扑变化可能造成不可微点。平滑近似对应修改后的模型，需同时评估正向物理偏差与反向优化效果。

实现　[DiffTaichi](https://github.com/taichi-dev/difftaichi) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [PolyFEM](https://github.com/polyfem/polyfem)

关联　[控制、设计与反问题](../problems/inverse.md) · [增量势接触（IPC）](ipc.md) · [数据驱动与学习型模拟](../learning.md)
