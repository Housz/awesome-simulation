# 数值求解与大规模计算

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[数值求解与优化](#数值求解与优化)**　[非线性与分块迭代](#非线性与分块迭代) · [线性系统与预条件](#线性系统与预条件) · [收敛与停止准则](#收敛与停止准则) · [接触迭代](#接触迭代)
- **[降阶、自适应与并行计算](#降阶自适应与并行计算)**　[模型降阶与自适应](#模型降阶与自适应) · [多层求解与域分解](#多层求解与域分解) · [计算架构](#计算架构)

## 数值求解与优化

非线性方程、二次子问题、互补系统和线性方程组需要不同的求解结构。离散目标、约束、初值和停止容差共同决定可比较的计算成本。

**相关研究者**　[Erin Catto](people.md#p-catto-erin) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [刘天添 Tiantian Liu](people.md#p-liu-tiantian) · [Yin Yang](people.md#p-yang-yin) · [Denis Zorin](people.md#p-zorin-denis)

### 非线性与分块迭代

| 路线 | 每轮更新 | 主要代价 |
| --- | --- | --- |
| 牛顿与[投影牛顿](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) | 按局部二阶近似求全局方向，必要时修正负曲率并线搜索 | 切线构建、线性求解和可行步长 |
| [拟牛顿](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | 用近似曲率或历史信息构造方向 | 近似质量、预分解有效期 |
| [局部与全局交替](integration.md#投影动力学及其推广) | 局部投影和全局一致性求解 | 局部更新、矩阵复用和整体收敛率 |
| [Vertex Block Descent（2024）](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | 将增量势按顶点自由度分块，逐块更新 | 局部曲率、着色并行与误差传播 |
| [Augmented Vertex Block Descent（2025）](https://graphics.cs.utah.edu/research/projects/avbd/) | 结合增广拉格朗日思想处理刚性与约束 | 乘子更新、惩罚参数与有限迭代误差 |

[Progressively Projected Newton’s Method（2026）](https://diglib.eg.org/items/a05f8dfd-4f78-4be0-b1d5-f63bf11cd307)改变负曲率修正的策略。与每次迭代都投影单元 Hessian 的方法比较时，应记录实际发生修正的单元比例、线搜索次数以及达到相同停止容限的总时间。

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [Miles Macklin](people.md#p-macklin-miles)

**团队**　[Utah Graphics Lab](people.md#g-utah)

### 线性系统与预条件

- **直接法**　Cholesky 分解适用于对称正定系统。结构固定时可复用符号分析。数值分解能否复用取决于矩阵值。
- **CG 与 PCG**　共轭梯度法要求对称正定算子。预条件共轭梯度法使用相容的正定预条件器改善谱分布。[Shewchuk 讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)与[Saad 教材](https://epubs.siam.org/doi/book/10.1137/1.9780898718003)给出推导。
- **鞍点系统**　显式乘子常产生不定 KKT 系统。可采用适配不定系统的分解或迭代，也可消元形成 Schur 补。约束冗余和压力零空间会影响可逆性。

### 收敛与停止准则

| 方程结构 | 方法与假设 | 应报告的量 |
| --- | --- | --- |
| 对称正定系统 | Cholesky 或预条件共轭梯度 | 相对残差、迭代次数、预条件与分解开销 |
| 含乘子的鞍点系统 | 块消元、Schur 补或适用的不定系统迭代法 | 原始和约束残差、零空间处理 |
| 非线性增量势 | 牛顿、拟牛顿、局部与全局交替、分块迭代 | 梯度范数、目标下降、可行步长和每次更新成本 |

[A Purely Algebraic Solver for Locally Stiff Linear Systems（2026）](https://courant.nyu.edu/gcl/papers/2026-stiff-solver.pdf)将全局预条件与局部困难区域的直接分解结合。局部刚性占比和预处理更新频率会影响总成本。[PD 多层求积](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124)与[Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/)分别改变全局近似与并行松弛，计时需包括预处理。

### 接触迭代

投影 Gauss–Seidel（PGS）逐项更新冲量或乘子并投影到允许集合。[Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf)是实时刚体中的相关实践。[精确约化库仑摩擦的分裂方法（SCA 2026）](https://www.cs.ubc.ca/research/fbf-friction/)则从摩擦问题的数学分解构建迭代。多接触下的更新顺序、热启动和摩擦近似都会影响有限迭代结果。

内层线性残差、外层非线性残差和几何违约量应分开报告。[学习型迭代](learning.md#混合求解)以相同目标与时间预算作对照。

资料　[线性系统讲义](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html) · [降阶、自适应与并行计算](#降阶自适应与并行计算) · [数值库](software.md#线性代数与并行工具)

## 降阶、自适应与并行计算

计算加速可改变状态空间、局部分辨率、迭代谱性质或执行方式。前三类可能改变近似误差和收敛行为，硬件并行还涉及同步、访存及数值精度。

### 模型降阶与自适应

| 路线 | 代表资料 | 主要边界 |
| --- | --- | --- |
| 线性子空间 | Barbič、James · [Real-Time Subspace Integration（2005）](https://publications.ri.cmu.edu/real-time-subspace-integration-for-st-venant-kirchhoff-deformable-models)，[降阶讲义](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) | 基空间外的局部变形与接触可能被忽略 |
| 采样积分 | An 等 · [Optimizing Cubature（2008）](https://graphics.stanford.edu/~djames/publication/optimizing-cubature-for-efficient-integration-of-subspace-deformations/) | 降低非线性内力积分开销，样本覆盖影响外推 |
| 非线性子空间 | [潜空间动力学与学习基](learning.md#状态表示与演化) | 除表示误差外还需计入映射导数和低维求解开销 |
| 自适应离散 | [各向异性重网格](https://escholarship.org/uc/item/5s1775xd)、[步内重网格](https://zferg.us/research/in-timestep-remeshing/) | 需控制误差指示、拓扑更新与状态转移 |
| 渐进式预览 | [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | 评价首帧延迟、预览与最终细节的一致性 |

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Jernej Barbič](people.md#p-barbic-jernej) · [Jiong Chen](people.md#p-chen-jiong) · [Peter Yichen Chen](people.md#p-chen-peter) · [François Faure](people.md#p-faure-francois) · [黄劲 Jin Huang](people.md#p-huang-jin) · [Doug L. James](people.md#p-james-doug) · [Takashi Kanai](people.md#p-kanai-takashi) · [John Keyser](people.md#p-keyser-john) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Rahul Narain](people.md#p-narain-rahul) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek) · [Yiying Tong](people.md#p-tong-yiying) · [Ye Zhao](people.md#p-zhao-ye)

### 多层求解与域分解

多重网格通过粗空间校正细网格平滑难以消除的误差。域分解通过局部子问题与界面交换传播修正。作为预条件器时，二者通常仍以原始离散方程为求解目标。

- [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505)介绍平滑、限制、延拓与粗层校正。
- [GPU 多层加性 Schwarz 预条件器（2022）](https://wanghmin.github.io/publication/wu-2022-gbm/)面向布料与变形固体。[Fast Galerkin Multigrid（2025）](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-Fast-Galerkin.pdf)处理非结构网格的层级运算。
- [Heterogeneous Subspace Corrections（2026）](https://wanghmin.github.io/publication/guo-2026-hsc/)针对不同刚度材料和接触导致的病态系统。

**相关研究者**　[Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan) · [王华民 Huamin Wang](people.md#p-wang-huamin) · [张心欣 Xinxin Zhang](people.md#p-zhang-xinxin) · [Denis Zorin](people.md#p-zorin-denis)

### 计算架构

[SPGrid](https://graphics.cs.wisc.edu/Papers/2014/SABS14/)研究稀疏规则网格访问。[SymX](https://vci.rwth-aachen.de/publication/0596/)从能量表达式生成导数计算。[GAMES401](https://games-cn.org/games401/)覆盖 GPU 并行模拟实践。[CAMA](https://wanghmin.github.io/publication/tang-2016-cam/)把布料接触处理与并行矩阵组装结合。显式组装与无矩阵算子的成本应同时考虑内存、预条件器构建和重复算子应用。

[VDB](https://ken.museth.org/Publications_files/Museth_TOG13.pdf)将稀疏体数据组织为分层结构，[动态 NanoVDB（2026）](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/)增加 GPU 端拓扑操作。[Operator Lexicon](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/)把稀疏域上的离散算子映射到机器学习计算内核。比较吞吐量时需固定活跃体素数、稀疏分布与拓扑变化率。

**实现与基线**　[Eigen](https://libeigen.gitlab.io/)、[SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse)和[PARDISO](https://www.pardiso-project.org/)可建立线性求解基线。[Taichi](https://www.taichi-lang.org/)与[Warp](https://nvidia.github.io/warp/)用于实现并行算子。首帧编译、重复分解、同步和设备传输应单独记录。

关联　[数值求解与优化](#数值求解与优化) · [精度、稳定性与计算性能](models.md#精度稳定性与计算性能) · [代码、引擎与工具](software.md)

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Erwin Coumans](people.md#p-coumans-erwin) · [高明 Ming Gao](people.md#p-gao-ming) · [Takahiro Harada](people.md#p-harada-takahiro) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [Andreas Kolb](people.md#p-kolb-andreas) · [Lei Lan](people.md#p-lan-lei) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [唐敏 Min Tang](people.md#p-tang-min)
