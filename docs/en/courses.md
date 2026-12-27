# Courses and lectures

[中文](../courses.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Resources](../../README_EN.md#resources) · [Researchers and groups](people.md)

- **[Courses by topic](#courses-by-topic)**  [Physical systems](#physical-systems) · [Computational methods](#computational-methods) · [Assignments](#assignments)
- **[Courses and open courseware](#courses-and-open-courseware)**  [Courses in Chinese](#courses-in-chinese) · [University courses and notes](#university-courses-and-notes) · [Numerical methods and prerequisites](#numerical-methods-and-prerequisites)
- **[Specialized courses and talks](#specialized-courses-and-talks)**  [Conference courses](#conference-courses) · [Lecture notes and workshops](#lecture-notes-and-workshops) · [USTC summer courses](#ustc-summer-courses) · [Introductory papers by topic](#introductory-papers-by-topic)

## Courses by topic

### Physical systems

| Topic | Slides, lectures, or recordings | Exercises and examples |
| --- | --- | --- |
| [Rigid and articulated bodies](rigid.md) | [Physically Based Modeling (SIGGRAPH 1997)](https://www.cs.cmu.edu/~baraff/sigcourse/index.html), [Underactuated Robotics](https://underactuated.mit.edu/) | [Rigid-body motion](https://github.com/dilevin/CSC417-a5-rigid-bodies), [Contact planning](https://underactuated.mit.edu/contact.html) |
| [Deformable bodies and finite elements](solids.md) | [FEM Simulation of 3D Deformable Solids (2012)](https://viterbi-web.usc.edu/~jbarbic/femdefo/), [Dynamic Deformables (2020, 2022)](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial), [3D finite element assignment](https://github.com/dilevin/CSC417-a3-finite-elements-3d) |
| [Cloth, thin shells, and rods](cloth.md) | [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10), [Paper by Baraff and Witkin](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | [CMU mass–spring cloth](https://graphics.cs.cmu.edu/nsp/course/15-464/Spring07/assignments/asst3.html), [DisMech](https://github.com/structurescomp/dismech-rods) |
| [Fluids and smoke](fluids.md) | [Fluid Simulation for Computer Animation (2007)](https://www.cs.ubc.ca/~rbridson/fluidsimulation/), [Toronto fluid simulation notes](https://github.com/dilevin/CSC417-physics-based-animation/blob/master/lectures/CSC417-Fluids-Annotated.pdf) | [2D Eulerian grid experiment](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html), [PIC/FLIP water sloshing](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) |
| [Smoothed particle hydrodynamics](sph.md) | [Eurographics tutorial (2019)](https://sph-tutorial.physics-simulation.org/), [GAMES401](https://games-cn.org/games401/) | [Interactive SPH tutorial](https://interactivecomputergraphics.github.io/SPH-Tutorial/), [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) |
| [Material points and granular media](mpm.md) | [The Material Point Method (2016)](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf), [GAMES201](https://games-cn.org/games201/) | [Annotated MLS-MPM code](https://github.com/yuanming-hu/taichi_mpm/blob/master/mls-mpm88.cpp) |
| [Multiphysics](coupling.md) | [Eurographics survey and course](https://multi.physics-simulation.org/), [Multifluids in computer graphics with Lagrangian particle methods (in Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) | [libWetHair](https://github.com/raymondyfei/libWetHair), [libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| Interactions between media | Löschner et al. · [Simulation Methods for Multiphysics Phenomena in Visual Computing](https://www.animation.rwth-aachen.de/publication/05100/) | Eurographics 2026, coupling methods and transfer between discretizations |
| [Terrain and vegetation](terrain.md) | [Galin · Terrain modeling](https://perso.liris.cnrs.fr/egalin/teaching.html) · [Erosion slides](https://perso.liris.cnrs.fr/eric.galin/M2/Landscapes/3-erosion-simulation.pdf), [L-systems and Beyond](https://algorithmicbotany.org/papers/sigcourse.2003.html) | [Fastscape](https://github.com/fastscape-lem/fastscape) for landscape evolution and [L-Py](https://github.com/openalea/lpy) for growth rules |
| [Sound](sound.md) | [Stanford CS 448Z](https://graphics.stanford.edu/courses/cs448z/), [Physically Based Sound for Computer Animation](https://graphics.stanford.edu/courses/sound/) | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym), [PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) |
| [Characters and biological motion](characters.md) | [GAMES105 schedule (in Chinese)](https://games-cn.org/games105/), [Biomechanics of Movement](https://biomech.stanford.edu/) | [DeepMimic](https://github.com/xbpeng/DeepMimic), [OpenSim tutorials](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53088695/Examples%20and%20Tutorials) |

### Computational methods

| Topic | Instructors and materials | Example problems |
| --- | --- | --- |
| [Modeling and discretization](models.md) | Crane · [Discrete Differential Geometry](https://www.cs.cmu.edu/~kmcrane/Projects/DDG/), Strang · [MIT 18.085](https://ocw.mit.edu/courses/18-085-computational-science-and-engineering-i-fall-2008/) | Discrete Laplacians, boundary conditions, and weak forms |
| [Time integration and constraints](integration.md) | Witkin, Baraff · [Differential equations and constraints](https://www.cs.cmu.edu/~baraff/sigcourse/index.html), Bender et al. · [A Survey on Position Based Dynamics (2017)](https://www.animation.rwth-aachen.de/publication/0553/) | Compare explicit and implicit updates with constraint projection for a spring system |
| [Solvers and parallelism](solvers.md) | Johnson · [MIT 18.335J](https://ocw.mit.edu/courses/18-335j-introduction-to-numerical-methods-spring-2019/), [Berkeley CS 267](https://inst.eecs.berkeley.edu/~cs267/) | Krylov iterations, matrix partitioning, and communication costs |
| [Collision, contact and friction](contact.md) | Catto · [Iterative Dynamics](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf), Andrews et al. · [Contact and Friction Simulation for Computer Graphics (2022)](https://siggraphcontact.github.io/) | [Rigid-body contact assignment](https://github.com/dilevin/CSC417-a6-rigid-body-contact), [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) |
| [Inverse problems and differentiable simulation](inverse.md) | Thomaszewski · [Differentiable Simulation](https://history.siggraph.org/wp-content/uploads/2025/09/2021-SA_Courses_Thomaszewski_Differentiable-Simulation.pdf), [The Taichi programming language and differentiable physics simulation (in Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=21) | [DiffTaichi](https://github.com/taichi-dev/difftaichi), [DiffPD](https://github.com/mit-gfx/diff_pd_public) for parameter estimation and control |
| [Learning-based simulation](learning.md) | TUM · [Advanced Deep Learning for Physics](https://tum-pbs.github.io/ADL4P/), Berkeley · [CS 185/285](https://rail.eecs.berkeley.edu/deeprlcourse/) | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) for differentiable solvers and [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) for sequence prediction |

## Courses and open courseware

Assignments and code dependencies vary by semester. Some videos require a course platform login.

### Courses in Chinese

| Instructor or institution | Materials | Topics covered |
| --- | --- | --- |
| Lingqi Yan and Ligang Liu | [GAMES101](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) · [USTC undergraduate computer graphics course (in Chinese)](https://www.bilibili.com/video/BV1iT4y1o7oM) | Geometry, transformations, the graphics pipeline, and animation fundamentals |
| Huamin Wang | [GAMES103](https://games-cn.org/games103/) | Assignments on rigid bodies, mass–spring systems, constraints, finite elements, and fluids |
| Yuanming Hu | [GAMES201](https://games-cn.org/games201/) | Physics engines, Lagrangian and Eulerian methods, hybrid discretizations, and parallel computing |
| Xiaowei He | [GAMES401](https://games-cn.org/games401/) · [Course recordings (in Chinese)](https://www.bilibili.com/video/BV15M4y1U76M/) | PeriDyno, GPU programming, rigid bodies, SPH, and peridynamics |
| Tiantian Liu | [Taichi graphics course channel (in Chinese)](https://space.bilibili.com/1779922645) | Taichi, computer graphics, energy derivatives, and numerical implementation |
| Xi Wang and Libin Liu | [GAMES104](https://www.bilibili.com/video/BV1oU4y1R7Km) · [GAMES105](https://games-105.github.io/) | Physics systems and character animation in game engines |
| Additional practice | [High-performance parallel programming and optimization (in Chinese)](https://www.bilibili.com/video/BV1fa411r7zp/) · [LearnOpenGL](https://learnopengl.com/) · [Chinese tutorials](https://learnopengl-cn.github.io/) | C++, memory access, parallel computing, and visualization |

[USTC summer courses](#ustc-summer-courses) cover elasticity, optimization, fluids, cloth, and differentiable physics.

### University courses and notes

| Instructor or institution | Course | Materials and format |
| --- | --- | --- |
| Ladislav Kavan | CIS 563 · [2014](https://www.youtube.com/watch?v=Q0D3tUViO6Y&list=PL_a9tY9IhJuM2dIVCH_ZC0Pn5871eDY7_) · [2015](https://www.youtube.com/watch?v=Zw81lwV65wk&list=PL_a9tY9IhJuPuw5nu-WU7mG8T8MiX4JnY) · [CS 6660, 2017](https://www.youtube.com/watch?v=sSKyQIxdhdA&list=PL_a9tY9IhJuPc7e6r-3DMw_PbYbloKoWM) | Public videos on classical mechanics, cloth, FEM, and projection methods. See also the [supplementary videos](https://www.youtube.com/user/ltt1598/videos) |
| David I. W. Levin | [CSC 417 / 2549](https://github.com/dilevin/CSC417-physics-based-animation) · [Video channel](https://www.youtube.com/channel/UCIM0HrQVDcUYdrZvSwuUJgA/videos) · [Chinese video platform](https://www.bilibili.com/video/BV1GB4y1u72S) | Algorithm derivations, practical code, and assignments |
| Doug James | [Cornell CS 5643](https://www.cs.cornell.edu/courses/cs5643/2015sp/) · [Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/) · [CS 448Z](https://graphics.stanford.edu/courses/cs448z/) | Classic papers organized by lecture on solids, fluids, collisions, and sound. See also [past courses](https://graphics.stanford.edu/~djames/teaching/) |
| Minchen Li | [CMU 15-769, 2023](https://www.cs.cmu.edu/~15769-f23/) · [CMU 15-763, 2026](https://www.cs.cmu.edu/~15763-s26/) | Seminar on solids and fluids with numerical methods, lecture notes, and code |
| Jernej Barbič | [USC CSCI 520](https://viterbi-web.usc.edu/~jbarbic/cs520-s26/) | Animation, dynamic simulation, and course projects |
| Jan Bender’s group | [Physics Simulation in Visual Computing](https://interactivecomputergraphics.github.io/physics-simulation/) | Simulation algorithms, interactive examples, and mathematical derivations |
| Eitan Grinspun | [Animation and CGI Motion](https://learning.edx.org/course/course-v1:ColumbiaX+CSMM.104x+1T2017/home) | Archived edX course with restricted access to some materials |
| Matthias Müller | [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | Videos, browser demos, and source code. See also [Quick start](guide.md#quick-start) |

**Course archive**  [USC CSCI 520 (2022)](https://viterbi-web.usc.edu/~jbarbic/cs520-s22/) · [Toronto CSC 2504 seminar](https://github.com/dilevin/CSC2504-Physics-Based-Animation) · [ETH Zürich course bibliography](https://cgl.ethz.ch/teaching/simulation16/notes.php)

### Assignments

| Course | Assignment or lecture | Results to check |
| --- | --- | --- |
| Toronto CSC 417 | [1D springs](https://github.com/dilevin/CSC417-a1-mass-spring-1d) · [3D finite elements](https://github.com/dilevin/CSC417-a3-finite-elements-3d) | Analytical oscillation period, element energy gradient, and tangent matrix |
| Toronto CSC 417 | [Cloth](https://github.com/dilevin/CSC417-a4-cloth-simulation) · [Rigid bodies](https://github.com/dilevin/CSC417-a5-rigid-bodies) · [Rigid-body contact](https://github.com/dilevin/CSC417-a6-rigid-body-contact) | Bending and stretching, angular momentum, and velocity changes along the contact direction |
| Numerical differentiation for graphics | Schroeder · [Practical Course on Computing Derivatives in Code](https://doi.org/10.1145/3305366.3328073) | Function derivatives, finite differences, and derivative checks |
| [CMU 15-763, 2026](https://www.cs.cmu.edu/~15763-s26/) | Lectures 3–6 on prescribed displacement, normal contact, friction, restitution, and moving boundaries | Boundary trajectories and contact gaps in Python and CUDA examples |
| [CMU 15-763, 2026](https://www.cs.cmu.edu/~15763-s26/) | Lectures 7–12 on strain energy, stress, finite elements, self-contact, and model reduction | Stress derivatives, frictional self-contact, and model reduction error |
| [CMU 15-763, 2026](https://www.cs.cmu.edu/~15763-s26/) | Lectures 15–16 on hybrid discretizations and MPM | Compare transfer rules, deformation gradients, and particle states |
| [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | [Rigid-body motion](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html), [Cloth folding](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html), [Water sloshing](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | [Experiments on time steps, collisions, and dissipation](guide.md#quick-start) |
| OpenSim | [Kinematics, inverse dynamics, and muscle estimation](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53088695/Examples%20and%20Tutorials) | Marker residuals, joint torques, and activation curves |

### Numerical methods and prerequisites

- **Linear algebra and scientific computing**  [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [3Blue1Brown in Chinese](https://www.bilibili.com/video/BV1ys411472E?spm_id_from=333.999.0.0) · [Kavan EAS 205](https://www.youtube.com/watch?v=Ikl1wnwIOmM&list=PL_a9tY9IhJuPDEDq97tq0uKXpsTZYBIXe) · [Matrix calculus notes](https://zhuanlan.zhihu.com/p/24709748) · [Notation reference](https://en.m.wikipedia.org/wiki/Matrix_calculus).
- **Numerical analysis**  Yanan Zhang · [Soochow University course (in Chinese)](https://www.bilibili.com/video/BV18741177td) · Chi-Wang Shu · [USTC course recordings (in Chinese)](https://www.bilibili.com/video/BV1T4411D7x5).
- **Partial differential equations**  [MIT 18.336 · Numerical Methods for Partial Differential Equations](https://ocw.mit.edu/courses/18-336-numerical-methods-for-partial-differential-equations-spring-2009/) · [Boundaries and projection](fluids.md#pressure-projection-and-boundaries).
- **Optimization**  [Stanford convex optimization textbook and course materials](https://web.stanford.edu/~boyd/cvxbook/) · [Public videos](https://www.bilibili.com/video/BV1Pg4y187Ed) · [Xueting Cui’s course channel (in Chinese)](https://space.bilibili.com/507629580).
- **Supplementary reading**  [UBC CPSC 533D reading list](https://www.cs.ubc.ca/~rbridson/courses/533d-winter-2005/reading.html) · [Stanford CS 248 course archive](https://gfxcourses.stanford.edu/cs248/winter22) · [Community-curated game programming reading list](https://github.com/Asuka109/GameProgramBooks).

Related indexes  [Mathematics and mechanics](guide.md#mathematics-and-mechanics) · [Books and surveys](literature.md#books-and-surveys) · [Programming and reproducing papers](guide.md#programming-and-reproducing-papers)

## Specialized courses and talks

### Conference courses

| Topic | Courses and notes | Topics covered |
| --- | --- | --- |
| General foundations | Witkin, Baraff · [Physically Based Modeling (SIGGRAPH 1997)](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | Differential equations, particles, constraints, and rigid bodies |
| Physics-based animation | Bargteil, Shinar · [An Introduction to Physics-Based Animation](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) · [Course videos](https://www.youtube.com/watch?v=b_WJ-HwalwU) | Initial value problems, deformation, rigid bodies, and collisions |
| Fluids | Bridson, Müller-Fischer · [Fluid Simulation for Computer Animation (2007)](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) | Grid-based fluids, liquid surfaces, pressure, and boundaries |
| Finite elements | Sifakis, Barbič · [FEM Simulation of 3D Deformable Solids (2012)](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 3D elasticity, discretization, and model reduction |
| Material point method | Jiang et al. · [The Material Point Method (2016)](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | Continua, particles and grids, and elastoplasticity |
| Position-based methods | Bender et al. · [A Survey on Position Based Dynamics (2017)](https://www.animation.rwth-aachen.de/publication/0553/) | Constraint projection and position-based simulation |
| Iterative methods | Fratarcangeli, Wang, Yang · [Parallel Iterative Solvers (2018)](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) | Parallel solvers for interactive elasticity · [Course materials](http://www.cse.chalmers.se/~marcof/publication/sa2018course/) |
| SPH | Koschier et al. · [Eurographics tutorial (2019)](https://sph-tutorial.physics-simulation.org/) | Pressure, neighborhoods, boundaries, multiphase flow, and implementation |
| Production practice | Kim, Eberle · [Dynamic Deformables (2020, 2022)](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | Material models and numerical details in production |
| Frictional contact | [Contact and Friction Simulation for Computer Graphics (2022)](https://siggraphcontact.github.io/) | Nonsmooth dynamics, complementarity, and friction cones |
| Multiphysics | [Eurographics survey and course](https://multi.physics-simulation.org/) | Fluids, deformable bodies, rigid bodies, and their interactions |

Supplementary notes  [Real Time Physics Class Notes](https://matthias-research.github.io/pages/publications/realtimeCoursenotes.pdf) · [Discrete Differential Geometry](https://geometry.caltech.edu/pubs/GSD06.pdf) · [Video Game Physics Tutorial (practical guide)](https://www.toptal.com/game/video-game-physics-part-i-an-introduction-to-rigid-body-dynamics)

[Fluid Simulation with the Lattice Boltzmann Method (SIGGRAPH 2026)](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) covers discrete velocity distributions, collision and streaming on a lattice, and applications to fluid animation. [Grid-based fluid simulation notes](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) provide a comparison of pressure projection and kinetic approaches.

### Lecture notes and workshops

| Topic | Course or event | Materials |
| --- | --- | --- |
| Discrete geometry | Grinspun et al. · [Discrete Differential Geometry](https://ddg.cs.columbia.edu/) | Curves, surfaces, and geometric operators, with accompanying [SIGGRAPH notes](https://geometry.caltech.edu/pubs/GSD06.pdf) |
| Plants | Prusinkiewicz et al. · [L-systems and Beyond](https://algorithmicbotany.org/papers/sigcourse.2003.html) | Rewriting systems, plant morphology, and growth processes |
| Sound | [Physically Based Sound for Computer Animation and Virtual Environments](https://graphics.stanford.edu/courses/sound/) | Contact excitation, modal sound, acoustic propagation, and synthesis |
| Characters | [New Techniques in Interactive Character Animation](https://joanllobera.github.io/files/SIGGRAPH_course_outline_v3.pdf) | SIGGRAPH 2021, motion data, character control, and reinforcement learning |
| Dynamics | Tedrake · [Underactuated Robotics](https://underactuated.mit.edu/) | Pendulums, walking, trajectory optimization, feedback, and contact |
| Differentiable computing | [Differentiable Physics for Graphics and AI](https://dpgai.github.io/SIGGRAPH2026/) | SIGGRAPH 2026 forum on reconstruction, design, and optimization |
| Game physics | Catto · [Box2D talk archive](https://box2d.org/publications/) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | Sequential impulses, warm starting, substepping, and soft constraints |

### USTC summer courses

[Recording archive](https://space.bilibili.com/1598639097) · [2026 course website](https://qingfang1208.github.io/SummerSchool2026/index.html).

| Year | Instructor | Subject | Related topic |
| --- | --- | --- | --- |
| 2014 | Weiwei Xu | [Fast physics-based simulation of elastic deformation (in Chinese)](https://www.bilibili.com/video/BV1gf4y1G7CZ?p=5) | [Elastic solids](solids.md#deformable-solids-fracture-and-cutting) |
| 2016 | Jin Huang | [Linearization and model reduction in elasticity simulation (in Chinese)](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) | [Model reduction](solvers.md#reduction-adaptivity-and-parallel-computing) |
| 2017 | Paul Kry | [Physics Based Computer Animation Fundamentals](https://www.bilibili.com/video/BV1364y1v7Rv?p=38) | [Mechanics fundamentals](guide.md#mathematics-and-mechanics) |
| 2018 | Juyong Zhang | [Numerical optimization algorithms for geometry optimization and physical simulation (in Chinese)](https://www.bilibili.com/video/BV1DL4y1e7N2?p=7) | [Numerical optimization](solvers.md#numerical-solvers-and-optimization) |
| 2019 | Tiantian Liu | [Towards Real-time Simulation of Deformable Objects](https://www.bilibili.com/video/BV1hM4y1L7VY?p=5) | [Projection and optimization](integration.md#constraints-projection-and-optimization) |
| 2021 | Bo Ren | [Multifluids in computer graphics with Lagrangian particle methods (in Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) | [Multiphase particle fluids](sph.md) |
| 2021 | Xiaopei Liu | [High-performance fluid simulation for visual computing and its applications (in Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=9) | [Adaptive and parallel computation](fluids.md#adaptive-and-parallel-computation) |
| 2021 | Huamin Wang | [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) | [Cloth](cloth.md) |
| 2021 | Ye Kuang and Jiancheng Liu | [The Taichi programming language and differentiable physics simulation (in Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=21) | [Differentiable simulation](inverse.md#differentiable-simulation) |

### Introductory papers by topic

| Models and methods | Further reading | What to compare |
| --- | --- | --- |
| Rigid bodies and geometric constraints | [Rigid-body notes](https://www.cs.cmu.edu/~baraff/sigcourse/index.html), [Shape Matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | Rigid-body orientation and local shape matching |
| Thin structures | [Large time steps for cloth](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf), [Wrinkles](https://graphics.stanford.edu/papers/cloth2003/), [Quadratic bending model](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf) | Stretch stiffness and bending energy |
| Position constraints | [Hierarchical PBD](https://matthias-research.github.io/pages/publications/hpbd.pdf), [PD](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html), [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | Individual projections and global consistency |
| Volumetric elasticity | Sifakis, Barbič · [FEM notes](https://viterbi-web.usc.edu/~jbarbic/femdefo/), [Stable Neo-Hookean Flesh Simulation](https://graphics.pixar.com/library/StableElasticity/) | Element discretization, near-incompressibility, and inversion |
| Grids and particles | Stam · [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf), Jiang et al. · [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | Velocity advection and particle–grid transfer |
| Particle fluids | Müller et al. · [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf), Macklin, Müller · [Position Based Fluids (PBF)](https://blog.mmacklin.com/position-based-fluids/ "Position based fluids") | Equations of state and position constraints |
| Elastoplasticity | Stomakhin et al. · [A Material Point Method for Snow Simulation](https://alexey.stomakhin.com/research/snow.html), [The Material Point Method (2016)](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | Snow compaction, plasticity updates, and grid forces |
| Frictional contact | Li et al. · [Incremental Potential Contact](https://ipc-sim.github.io/), [Contact and Friction Simulation for Computer Graphics (2022)](https://siggraphcontact.github.io/) | Nonpenetration, friction potentials, and constraint solvers |
| Character control | Peng et al. · [DeepMimic](https://xbpeng.github.io/projects/DeepMimic/), [Code](https://github.com/xbpeng/DeepMimic) | Reference poses, rewards, and motion tracking |
| Learning dynamics | Sanchez-Gonzalez et al. · [Learning to Simulate Complex Physics with Graph Networks](https://arxiv.org/abs/2002.09405), Pfaff et al. · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) | Particle graphs, mesh edges, and multistep prediction |

**Resources**  [Books and surveys](literature.md) · [Experiments by topic](guide.md#experiments-by-topic) · [Implementations and experimental data](software.md#implementations-and-experimental-data) · [Research groups](people.md#research-groups)
