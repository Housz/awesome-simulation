# 多物理场耦合与界面

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[多物理场耦合与相变](#多物理场耦合与相变)**　[典型问题](#典型问题) · [多相流与表面张力](#多相流与表面张力) · [计算组织](#计算组织) · [实现与耦合检验](#实现与耦合检验)
- **[界面、边界与拓扑变化](#界面边界与拓扑变化)**　[界面追踪](#界面追踪) · [边界条件与交换](#边界条件与交换) · [拓扑修改](#拓扑修改)

## 多物理场耦合与相变

耦合模型需要明确各子系统的状态、交换量、交换时刻和界面条件。单向耦合仅将一侧结果作为另一侧输入，双向耦合包含反馈。分区求解也可以实现双向耦合。

**相关研究者**　[Baoquan Chen](people.md#p-chen-baoquan) · [Wei Li](people.md#p-li-wei) · [Stephanie Wang](people.md#p-wang-stephanie)

### 典型问题

| 系统 | 交换与约束 | 代表文献 |
| --- | --- | --- |
| 水、烟与薄壳 | 表面速度、法向通量、压力载荷 | [Coupling Water and Smoke to Thin Deformable Shells（2005）](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) |
| 不可压流与刚体 | 压力、不可穿透条件与物体动量 | Batty 等 · [Variational Fluid–Solid Coupling（2007）](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) |
| 温度与相变 | 热量、相态、材料响应 | [Augmented MPM for Phase-Change and Varied Materials（2014）](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) |
| 液膜、织物与毛发 | 吸附、排液、毛细力与毛发运动 | [液体与毛发](https://www.cs.columbia.edu/cg/liquidhair/index.html)、[细结构模型](cloth.md) |
| 异构离散 | 显式与隐式子系统间的相互作用 | [A Dynamic Duo of Finite Elements and Material Points（2024）](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) |
| 空气、水与沙 | 相体积分数、动量交换与体积保持 | [Volume-Preserving LBM–MPM Coupling（2026）](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) |

**相关研究者**　[Christopher Batty](people.md#p-batty-christopher) · [Philip Dutré](people.md#p-dutre-philip) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Tamar Shinar](people.md#p-shinar-tamar)

### 多相流与表面张力

[多相流与混溶](fluids.md#多相流与混溶) · [表面张力与润湿](fluids.md#表面张力与润湿) · [气泡、泡沫与白水](fluids.md#气泡泡沫与白水)

[水平集两相流](https://www.sciencedirect.com/science/article/pii/S0021999184711557)用隐式界面区分相域，[多液体相互作用](https://www.andyselle.com/papers/4/)处理多个液体区域，[多尺度两相流](https://alexey.stomakhin.com/research/unifluids.html)进一步区分可分辨界面和分散相。体积分数、显式界面和粒子标记对薄膜及破碎的分辨能力不同。

[表面张力主导的流固接触](https://cfcs.pku.edu.cn/baoquan/docs/2021-08/20210801195259756621.pdf)研究固体、液体和空气的交汇线。[大表面能液体](https://dabh.io/papers/implicit_mpm_surface_tension.pdf)将表面能纳入隐式求解。静滴压力跳跃用于检查曲率与表面力平衡，悬浮物和液桥算例可检验润湿与动量交换。

**相关研究者**　[Bernhard Braun](people.md#p-braun-bernhard) · [Baoquan Chen](people.md#p-chen-baoquan) · [David Hyde](people.md#p-hyde-david) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [任博 Bo Ren](people.md#p-ren-bo) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Yonghao Yue](people.md#p-yue-yonghao)

### 计算组织

分区方法允许子系统采用不同离散和时间步。显式交换可能在强反馈下产生时间滞后。界面迭代或统一求解可提高耦合一致性，同时增加每步工作量。验证应包括界面穿透、动量或热量收支及步长敏感性。

综述　[Multiphysics Simulation Methods in Computer Graphics](https://multi.physics-simulation.org/) 汇集 Eurographics 综述和教程。

### 实现与耦合检验

- [流体与固体双向耦合](https://physbam.stanford.edu/papers/stanford2008-01.pdf)中，固壁速度改变流体的法向通量，压力又对固体施力。强耦合问题需测量每次外迭代的界面残差，特别是轻质结构与高密度流体的组合。
- [libWetHair](https://github.com/raymondyfei/libWetHair)与[libWetCloth](https://github.com/raymondyfei/libwetcloth)分别处理毛发和织物的液体相互作用。材料内的含液量、表面液膜与自由液体应共同计入质量平衡。
- [Stark](https://github.com/InteractiveComputerGraphics/stark)提供基于能量的多物理场实现。相变算例需追踪相界面、温度和总焓，碰撞算例则需检查接触间距及机械功。

关联　[流固耦合](fluids.md#流固耦合) · [相变与热输运](fluids.md#相变与热输运) · [界面、边界与拓扑变化](#界面边界与拓扑变化) · [时间积分与稳定性](integration.md#时间积分与稳定性) · [材料点法（MPM）](mpm.md#材料点法mpm) · [数值求解与优化](solvers.md#数值求解与优化)

## 界面、边界与拓扑变化

流体界面、材料断裂与自适应重网格都会改变离散连接。其中只有一部分改变材料自身的连接关系。

### 界面追踪

| 表示 | 特征 | 主要误差 |
| --- | --- | --- |
| 显式表面网格 | 直接保留边界位置和连通性 | 相交检测、局部重构和薄片保持 |
| 水平集 | 零等值面表示边界，合并和分裂由场更新产生 | 重初始化、体积变化和亚网格结构损失 |
| 粒子辅助水平集 | 利用随动粒子修正界面位置 | 粒子分布、重采样和界面重建偏差 |
| 体积分数 | 对控制体内各相所占比例进行输运 | 通量一致性、界面重建和数值扩散 |

[Enright 等的粒子水平集工作](https://www-graphics.stanford.edu/papers/water-sg02/)与[多材料显式表面追踪（2024）](https://visualcomputing.ist.ac.at/publications/2024/SDTF/)分别代表隐式界面与显式网格处理。[多尺度两相流](https://alexey.stomakhin.com/research/unifluids.html)进一步区分可分辨界面与亚网格分散相。

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Christopher Batty](people.md#p-batty-christopher) · [Baoquan Chen](people.md#p-chen-baoquan) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Éric Paquette](people.md#p-paquette-eric) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Greg Turk](people.md#p-turk-greg) · [Chris Wojtan](people.md#p-wojtan-chris) · [Xubo Yang](people.md#p-yang-xubo)

**团队**　[ISTA Visual Computing](people.md#g-ista)

### 边界条件与交换

流体固壁的无穿透条件约束法向速度。无滑移边界还规定切向速度。自由面的大气压条件、表面张力压差与固壁压力条件不能互换。粒子方法在边界附近存在核支撑截断，处理方式见[光滑粒子流体动力学（SPH）](sph.md)。

[流固耦合](#多物理场耦合与相变)中的压力冲量应同步反映到流体和固体。双向交换的基本检查包括界面法向速度差、等量反向作用和能量变化。

**相关研究者**　[Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Dan Koschier](people.md#p-koschier-dan) · [张心欣 Xinxin Zhang](people.md#p-zhang-xinxin)

### 拓扑修改

- [断裂和切割](solids.md#断裂与切割)改变材料连通性，需要建立新边界并更新接触集合。
- [自适应重网格](https://escholarship.org/uc/item/5s1775xd)改变近似空间，材料连接应尽量保持。[In-Timestep Remeshing](https://zferg.us/research/in-timestep-remeshing/)研究时间步内网格更新与求解的相互影响。
- 状态转移的评估包括质量、动量、内部变量和几何误差。转移前后量的定义必须一致。
