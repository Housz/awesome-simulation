# 物理声音合成

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[从运动到声信号](#从运动到声信号) · [模态、传播与重建](#模态传播与重建) · [实现与可重复实验](#实现与可重复实验) · [评价与资料](#评价与资料)

物理声音合成将模拟中的接触、振动和流体事件映射为声信号。画面与声音共享激励信息，但声学采样频率、传播模型和听觉评价需要独立处理。

**相关研究者**　[Doug L. James](people.md#p-james-doug) · [Timothy Langlois](people.md#p-langlois-timothy) · [Wei Li](people.md#p-li-wei) · [Zhehao Li](people.md#p-li-zhehao) · [Ming C. Lin](people.md#p-lin-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Kui Wu](people.md#p-wu-kui) · [Changxi Zheng](people.md#p-zheng-changxi)

**团队**　[Berkeley Graphics](people.md#g-berkeley) · [Stanford Computer Graphics Laboratory](people.md#g-stanford)

## 从运动到声信号

| 研究对象 | 代表工作 | 主要贡献 |
| --- | --- | --- |
| 弹性体振动 | O’Brien 等 · [Synthesizing Sounds from Physically Based Motion（2001）](https://jamesobrien.com/papers/Obrien-SSF-2001-08/index.html) | 由固体运动估计振动与声辐射 |
| 几何与声辐射 | [Precomputed Acoustic Transfer（2006）](https://graphics.stanford.edu/~djames/publication/precomputed-acoustic-transfer-output-sensitive-accurate-sound-generation-for-geometrically-complex-vibration-sources/) | 将振动激励与到达听者的声学传递分开，部分运算离线预计算 |
| 液体声 | [Harmonic Fluids（2009）](https://www.cs.cornell.edu/projects/HarmonicFluids/) | 将流体产生的气泡事件与气泡振荡声联系起来 |
| 声学反演 | [DiffImpact（2021）](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 对冲击声合成求导，依据声音估计物体相关参数 |
| 移动声源 | [WaveBlender（2024）](https://graphics.stanford.edu/papers/waveblender/) | 处理快速运动、形变和振动界面产生的声源 |

## 模态、传播与重建

线性小变形下，可在参考几何上求解广义特征问题 $K\phi_i=\omega_i^2 M\phi_i$。模态向量给出振型，特征值决定无阻尼固有频率。碰撞位置与冲量方向决定各模态激励。刚体运动提供的单个冲量无法唯一确定接触力的高频时程。

| 环节 | 方法 | 局限与检验 |
| --- | --- | --- |
| 振动与激励 | [模态合成](https://gamma-web.iacs.umd.edu/AUDIO_MATERIAL/examplebasedsoundsynthesis.pdf)、[物理运动驱动的声音](https://jamesobrien.com/papers/Obrien-SSF-2001-08/index.html) | 截断模态影响音色。固定激励后比较频谱峰与衰减包络 |
| 声辐射 | [预计算声学传递](https://graphics.stanford.edu/~djames/publication/precomputed-acoustic-transfer-output-sensitive-accurate-sound-generation-for-geometrically-complex-vibration-sources/)、[运动边界波动求解](https://graphics.stanford.edu/papers/waveblender/) | 固定形状的传递函数对大幅变形的适用性有限 |
| 流体声 | [气泡声](https://www.cs.cornell.edu/projects/HarmonicFluids/)、[水声合成](https://graphics.stanford.edu/~djames/publication/improved-water-sound-synthesis-using-coupled-bubbles/) | 气泡尺度与周围介质影响谐振频率。液面形状不能唯一确定气泡分布 |
| 反演与编辑 | [Inverse-Foley Animation](https://www.cs.cornell.edu/Projects/Sound/ifa/)、[DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 分别从声音约束运动和物性。接触时间、材料及房间效应可能互相混淆 |

[BubbleGym（2026）](https://li-zhehao.github.io/BubbleGym-OpenSource/)研究气泡形状与声源频率的关系。等体积球体、椭球近似和强变形气泡提供不同复杂度的测试对象。[项目代码](https://github.com/stanford-gfxsim/BubbleGym)可用于检查几何表示改变时的频率估计误差。

## 实现与可重复实验

[TDW PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md)提供碰撞事件驱动的声音示例。[Stanford 物理声音项目](https://graphics.stanford.edu/~djames/research/physics-based-sound/)汇集模态合成、传播与水声论文。独立实验可采用相同几何、不同敲击位置的悬挂薄板。对比时保持录音增益、采样率和听者距离一致，分别报告模拟时钟、声学采样和视频帧率。

## 评价与资料

刚体碰撞可产生激励时刻与冲量，物体音色还取决于弹性振动模态、阻尼、接触持续时间和辐射效率。典型比较量包括共振峰、衰减时间、事件同步和听觉评价。

[Physically Based Sound for Computer Animation](https://graphics.stanford.edu/courses/sound/) · [Stanford CS 448Z](https://graphics.stanford.edu/courses/cs448z/) · [Doug James 研究目录](https://graphics.stanford.edu/~djames/research/physics-based-sound/)

关联　[碰撞检测与接触响应](contact.md#碰撞检测与接触响应) · [降阶、自适应与并行计算](solvers.md#降阶自适应与并行计算) · [气泡、泡沫与白水](fluids.md#气泡泡沫与白水) · [控制、设计与反问题](inverse.md#控制设计与反问题)
