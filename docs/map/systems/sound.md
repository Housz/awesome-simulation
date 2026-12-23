# 物理声音合成

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

物理声音合成将模拟中的接触、振动和流体事件映射为声信号。画面与声音共享激励信息，但声学采样频率、传播模型和听觉评价需要独立处理。

## 从运动到声信号

| 研究对象 | 代表工作 | 主要贡献 |
| --- | --- | --- |
| 弹性体振动 | O’Brien 等 · [Synthesizing Sounds from Physically Based Motion（2001）](https://jamesobrien.com/papers/Obrien-SSF-2001-08/index.html) | 由固体运动估计振动与声辐射 |
| 几何与声辐射 | [Precomputed Acoustic Transfer（2006）](https://graphics.stanford.edu/~djames/publication/precomputed-acoustic-transfer-output-sensitive-accurate-sound-generation-for-geometrically-complex-vibration-sources/) | 将振动激励与到达听者的声学传递分开，部分运算离线预计算 |
| 液体声 | [Harmonic Fluids（2009）](https://www.cs.cornell.edu/projects/HarmonicFluids/) | 将流体产生的气泡事件与气泡振荡声联系起来 |
| 声学反演 | [DiffImpact（2021）](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 对冲击声合成求导，依据声音估计物体相关参数 |
| 移动声源 | [WaveBlender（2024）](https://graphics.stanford.edu/papers/waveblender/) | 处理快速运动、形变和振动界面产生的声源 |

## 评价与资料

刚体碰撞可产生激励时刻与冲量，物体音色还取决于弹性振动模态、阻尼、接触持续时间和辐射效率。典型比较量包括共振峰、衰减时间、事件同步和听觉评价。

[Physically Based Sound for Computer Animation](https://graphics.stanford.edu/courses/sound/) · [Stanford CS 448Z](https://graphics.stanford.edu/courses/cs448z/) · [Doug James 研究目录](https://graphics.stanford.edu/~djames/research/physics-based-sound/)

关联　[碰撞、接触与摩擦](../problems/contact.md) · [降阶、自适应与并行计算](../methods/scalability.md) · [液体、烟雾与火焰](fluids.md) · [控制、设计与反问题](../problems/inverse.md)
