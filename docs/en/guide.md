# Learning guide

[中文](../guide.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Resources](../../README_EN.md#resources) · [Researchers and groups](people.md)

[Quick start](#quick-start) · [Learning paths and topics](#learning-paths-and-topics) · [Experiments by topic](#experiments-by-topic) · [Mathematics and mechanics](#mathematics-and-mechanics) · [Programming and reproducing papers](#programming-and-reproducing-papers) · [Diagnosing errors](#diagnosing-errors)

## Quick start

Run these browser demos from Matthias Müller’s [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html). Change one parameter at a time. Write down a prediction, then compare it with the motion.

| Experiment | What to change | What to watch for |
| --- | --- | --- |
| [Rigid body motion](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html) | Keep the scene fixed, change *Time step size* and restart | Compare orientations at the same simulated time. Step size affects integration error. The display refresh rate is a separate setting. |
| [Folding cloth](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html) | Toggle *Handle collisions* while keeping bending compliance fixed | Watch how layers interpenetrate or stack. Bending stiffness and nonpenetration constrain different combinations of degrees of freedom. |
| [Sloshing water](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | Enable *Particles* and *Grid*. Run once at each end of the PIC–FLIP slider. | Compare wave decay and particle noise. The two transfer rules extract different information from the same grid. |

### First program

**One-dimensional spring**  Measure displacement from equilibrium. Set mass $m=1$, stiffness $k=4$, $x(0)=1$ and $v(0)=0$. With no gravity or damping, the exact solution is $x(t)=\cos(2t)$, the period is $\pi$ and the mechanical energy is $E=2$.

```python
from math import cos

for steps in (50, 100, 200, 400):
    h = 1.0 / steps
    x, v = 1.0, 0.0
    for _ in range(steps):
        v -= h * 4.0 * x
        x += h * v
    print(steps, abs(x - cos(2.0)), 0.5 * v**2 + 2.0 * x**2)
```

**Symplectic Euler**  Update velocity first. Compare the displacement error and mechanical energy at $t=1$.

| Steps | Absolute error at $t=1$ | Mechanical energy |
| ---: | ---: | ---: |
| 50 | 0.018310 | 2.031608 |
| 100 | 0.009124 | 2.015468 |
| 200 | 0.004554 | 2.007651 |
| 400 | 0.002275 | 2.003805 |

1. **Step size**  Take the ratio of displacement errors in successive rows. Extend the run to ten periods and compare phase drift and energy fluctuations.
2. **Update order**  Save the old velocity and use it for the position update to obtain forward Euler. Compare phase portraits from the same initial state.
3. **Spring mesh**  Follow the [GAMES103](https://games-cn.org/games103/) mass–spring exercise. Connect the cloth mesh, pin two corners, and add gravity and a spherical obstacle. Record maximum relative stretch and minimum clearance.
4. **Grid fluids**  In the [2D Eulerian grid demo](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html), record peak speed before and after advection and divergence before and after pressure projection.

**Further reading**  [Time integration and stability](integration.md#time-integration-and-stability) · [Collision detection and contact response](contact.md#collision-detection-and-contact-response) · [Particle–grid transfers](fluids.md#particlegrid-transfers)

## Learning paths and topics

| Path and reading | Prerequisites | Milestone |
| --- | --- | --- |
| **Physics-based animation**<br>[GAMES103](https://games-cn.org/games103/), [Bargteil and Shinar’s introductory notes](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) | Vectors, matrices and basic programming | Implement a time step with gravity, collisions and damping |
| **Solids and contact**<br>[Physics-Based Simulation](https://phys-sim-book.github.io/), [3D FEM course](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | Energy, gradients and sparse matrices | Extend a single element to an elastic body with contact |
| **Liquids and smoke**<br>[Bridson and Müller-Fischer’s notes](https://www.cs.ubc.ca/~rbridson/fluidsimulation/), [Fluid animation textbook](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837), [GAMES201](https://games-cn.org/games201/) | Vector calculus and PDEs | Compare grid projection, particle transport and free-surface treatments |
| **Solvers and parallel computing**<br>[Conjugate gradient notes](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf), [GAMES401](https://games-cn.org/games401/) | Iterative methods, sparse algebra and parallel programming | At a fixed error tolerance, time assembly, solution and data transfer separately |
| **Reproducing research**<br>[CMU 15-763](https://www.cs.cmu.edu/~15763-s26/), [Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/), [Programming and reproducing papers](#programming-and-reproducing-papers) | A complete implementation of at least one simulator | Reproduce experiments, compare methods and identify failure conditions |

### From coursework to research

| Starting model | Next topics | Questions to compare |
| --- | --- | --- |
| Mass–spring system | [Cloth, shells, rods and hair](cloth.md), [Constraints and projection](integration.md#constraints-projection-and-optimization) | When do forces, energies and position constraints agree? |
| Tetrahedral elasticity | [Finite element method (FEM)](solids.md#finite-element-method-fem), [Incremental potential contact (IPC)](contact.md#incremental-potential-contact-ipc) | Constitutive law, element discretization, contact and nonlinear solution |
| Grid smoke | [Smoke and combustion](fluids.md#smoke-and-combustion), [Advection and numerical dissipation](fluids.md#advection-and-numerical-dissipation), [Flow maps](fluids.md#flow-maps) | Projection errors and transport dissipation |
| Particle liquid | [SPH](sph.md), [Particle–grid transfers](fluids.md#particlegrid-transfers), [Material point method (MPM)](mpm.md#material-point-method-mpm) | Particle state, neighbor sums, background grids and transfer errors |

Companion reading  [Books and surveys](literature.md#books-and-surveys) · [Specialized courses and talks](courses.md#specialized-courses-and-talks)

### Experiments by topic

| System and example | Vary one factor | Record |
| --- | --- | --- |
| **[Rigid and articulated bodies](rigid.md)**<br>[MuJoCo](https://mujoco.org/) single and double pendulums | Initial pendulum angle | Joint error, pivot reaction and mechanical energy |
| **[Deformables](solids.md)**<br>[Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) triangles and tetrahedra | Superimpose a rigid rotation | Change in strain energy and direction of internal forces for an objective material |
| **[Cloth and rods](cloth.md)**<br>[PBD library](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) hanging cloth and [DisMech](https://github.com/structurescomp/dismech-rods) cantilever rod | Refine the discretization at fixed dimensions and material properties | Gravitational sag, crease width and twist |
| **[Fluids](fluids.md)**<br>[Bridson and Müller-Fischer’s notes](https://www.cs.ubc.ca/~rbridson/fluidsimulation/), [Fluid Engine Dev / Jet](https://github.com/doyubkim/fluid-engine-dev) | Velocity advection scheme | Vorticity, kinetic energy and liquid volume |
| **[SPH](sph.md)**<br>[SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) hydrostatic column | Progressively tighten the pressure tolerance | Density error, pressure profile and iteration count |
| **[MPM and grains](mpm.md)**<br>[Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) translating block and sand pile | Particles per cell | Stress oscillations at cell crossings and angle of repose |
| **[Multiphysics](coupling.md)**<br>[libWetHair](https://github.com/raymondyfei/libWetHair), [libWetCloth](https://github.com/raymondyfei/libwetcloth) | Toggle feedback from liquid to structure | Absorbed mass, deflection and drip time |
| **[Terrain and vegetation](terrain.md)**<br>[Fastscape](https://github.com/fastscape-lem/fastscape) riverbed and [L-Py](https://github.com/openalea/lpy) branches | Uplift rate or branching angle, independently | Longitudinal profile, drainage area and crown width |
| **[Physical sound](sound.md)**<br>[BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) single bubble | Equivalent radius | Fundamental frequency and spectral peaks versus radius |
| **[Character motion](characters.md)**<br>[DeepMimic](https://github.com/xbpeng/DeepMimic), [ProtoMotions experiment guide](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) | External disturbance magnitude | Tracking error, fall rate and recovery time |

| Problem | Task and resources | Comparison |
| --- | --- | --- |
| [Discretization](models.md) | [Physics-Based Simulation](https://phys-sim-book.github.io/) elastic potential and stress | Apply constant strain and compare analytic element values with quadrature |
| [Time integration and constraints](integration.md) | [PBD tutorial](https://www.animation.rwth-aachen.de/publication/0553/), [PBD library](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) constraint chain | Sweep step size, substeps and iterations separately. Record endpoint position and constraint residual. |
| [Numerical solvers](solvers.md) | [Conjugate gradient notes](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf), [SuiteSparse Matrix Collection](https://sparse.tamu.edu/) | Fix a symmetric positive definite system and right-hand side. Compare relative residuals, setup and iteration times for the original and preconditioned systems. |
| [Contact](contact.md) | [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/), [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) | Test grazing vertex–face and edge–edge trajectories and degeneracies. Compare first impact times, misses and conservative lead times. |
| [Inverse problems](inverse.md) | [DiffPD](https://github.com/mit-gfx/diff_pd_public) trajectory fitting | Generate data at known stiffness, add noise, fit parameters and compare bias and held-out trajectory error |
| [Learned simulation](learning.md) | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) cloth or flow fields | Compare predictions from ground-truth states with recursive rollouts. Plot error against horizon. |

## Mathematics and mechanics

| Background | Computation | Core resources |
| --- | --- | --- |
| Linear algebra | Rotations, local coordinates, SVD and polar decomposition | [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab), [Chinese videos](https://www.bilibili.com/video/BV1ys411472E?spm_id_from=333.999.0.0), [Kavan’s scientific computing course](https://www.youtube.com/watch?v=Ikl1wnwIOmM&list=PL_a9tY9IhJuPDEDq97tq0uKXpsTZYBIXe) |
| Calculus and optimization | Forces, energy gradients, tangent stiffness and constraint Jacobians | [Boyd and Vandenberghe](https://web.stanford.edu/~boyd/cvxbook/), [Matrix differentiation notes](https://zhuanlan.zhihu.com/p/24709748) |
| Ordinary differential equations | Initial values, stability regions, local and global errors | [Differential equations and particle systems](https://www.cs.cmu.edu/~baraff/sigcourse/index.html), [Numerical analysis](https://www.bilibili.com/video/BV18741177td) |
| Rigid body mechanics | Pose, inertia tensors, generalized coordinates and joint constraints | [Rigid body survey for graphics](https://animation.rwth-aachen.de/publication/0525/), [Featherstone](https://link.springer.com/book/10.1007/978-1-4899-7560-7) |
| Continuum mechanics | Deformation gradients, stresses, conservation laws and constitutive models | [FEM tutorial](https://viterbi-web.usc.edu/~jbarbic/femdefo/), [MPM course](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| Fields and PDEs | Gradient, divergence, flux and pressure Poisson equation | [Fluid notes](https://www.cs.ubc.ca/~rbridson/fluidsimulation/), [Advanced numerical analysis](https://www.bilibili.com/video/BV1T4411D7x5) |
| Numerical linear algebra | Positive definiteness, conditioning, preconditioners and stopping rules | [Shewchuk](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf), [Saad](https://epubs.siam.org/doi/book/10.1137/1.9780898718003), [Multigrid tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505) |
| Geometry and surfaces | Discrete differential operators, curvature and tangent vector fields | [Crane · Discrete Differential Geometry](https://www.cs.cmu.edu/~kmcrane/Projects/DDG/) |
| Control and dynamics | State space, feedback and trajectory optimization | [Tedrake · Underactuated Robotics](https://underactuated.mit.edu/) |
| Probability and learning | Training distributions, loss, sampling and generalization | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/), [ADL4P](https://tum-pbs.github.io/ADL4P/) |

### Common structure after discretization

| Computation | Variables and assumptions | Independent checks |
| --- | --- | --- |
| Conservative internal forces | Configuration $q$, potential $E$ | $f=-\nabla E$. The force component along a direction is the negative directional derivative of energy. |
| Backward Euler | Constant mass matrix $M$, potential forces only, predicted position $y=q_n+h v_n$ | $M(q_{n+1}-y)/h^2+\nabla E(q_{n+1})=0$ |
| Equality constraints | $C(q)=0$, Jacobian $J$, no explicit time dependence | Continuous-time tangent velocities satisfy $Jv=0$ |
| Unilateral contact | Gap $g$, compressive normal force $\lambda$, ideal hard contact | $g\geq 0$, $\lambda\geq 0$, $g\lambda=0$ |
| Pressure projection | Predicted velocity, pressure and normal wall velocity | Check divergence and boundary flux after projection. For pure Neumann problems, check compatibility and the constant nullspace. |
| Implicit differentiation | Residual $R(u,p)=0$, smooth solution branch and invertible $R_u$ | Compare $R_u \,\mathrm{d}u/\mathrm{d}p=-R_p$ with perturbations of the converged solution |

Related topics  [Physical models and geometric representations](models.md#physical-models-and-geometric-representations) · [Time integration and stability](integration.md#time-integration-and-stability) · [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization) · [References](literature.md#mathematics-and-scientific-computing)

## Programming and reproducing papers

### Benchmark scenes

| Scene and reference | Controls | Measurements |
| --- | --- | --- |
| **Single-DOF spring**<br>[Discrete space and time](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html) | Mass, stiffness, step size and damping | Period error, amplitude decay and energy drift |
| **Tetrahedron in tension**<br>[Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) | Material parameters, boundaries and element quality | Strain energy, force and gradient check against finite differences |
| **Stacked cloth**<br>[IPC](https://github.com/ipc-sim/IPC), [PBD library](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) | Thickness, friction, time step and initial gap | Minimum gap, penetration, stretch error and runtime |
| **Collapsing water column**<br>[SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH), [Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) | Resolution, gravity and boundary conditions | Front position, density error and volume change |
| **Vortex transport**<br>[BiMocq²](https://github.com/ziyinq/Bimocq), [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) | Velocity field, grid and time step | Contour error, vorticity and kinetic energy decay |
| **Sliding rigid block**<br>[Box2D solver examples](https://box2d.org/posts/2024/02/solver2d/), [MuJoCo](https://mujoco.org/) | Slope angle, static friction and initial speed | Critical angle for sliding and tangential drift |
| **Single drop**<br>[Surface tension and wetting](fluids.md#surface-tension-and-wetting) | Sphere radius and surface tension | Pressure jump across a static drop and spurious velocities |
| **Fluid–structure interaction**<br>[Turek–Hron benchmark](https://doi.org/10.1007/3-540-34596-5_15) | Inflow, solid parameters and interface time step | Tip displacement and lift and drag curves |
| **Reference motion**<br>[AMASS](https://amass.is.tue.mpg.de/) | Frame rate, skeleton proportions and coordinate conventions | Joint angles, foot velocity and contact intervals |
| **Long-term flow prediction**<br>[PDEBench](https://github.com/pdebench/PDEBench) | Grid, boundaries, training and test trajectories | Error by frequency band and mass drift |

### Diagnosing errors

| Symptom | Isolation test | Check |
| --- | --- | --- |
| Free-fall trajectory drifts | Disable contact and internal forces. Keep the same physical end time. | Units, gravity direction, frame interval and substep size |
| Material stiffens under refinement | Fix dimensions, thickness, density and continuum parameters | Total mass, element quadrature weights and volumetric locking |
| Smaller steps give the same result | Tighten solver tolerances at fixed discretization, then refine time and space separately | Residual floor, error order and reference accuracy |
| Contact jitter or penetration | Replay the colliding pair and its relative trajectory alone | Initial feasibility, thickness conventions, contact normals and step clipping |
| Gradient mismatch | Choose a unit direction $d$ and sweep step sizes $\epsilon$ | Compare $\nabla L^\top d$ with $[L(p+\epsilon d)-L(p-\epsilon d)]/(2\epsilon)$ and flag contact-set changes |
| Prediction error spikes | Split train and test data by entire scene and fix the initial state | Leakage, rollout drift and out-of-range material parameters |

**Order of convergence**  With a reference solution and a fixed error norm, the observed order on halving $h$ is $\log_2(e_h/e_{h/2})$. Hold other error sources fixed and compare adjacent estimates at three or more resolutions.

### Reproduction log

- **Sources**  Paper, code version, data provenance, license, dependencies and build options.
- **Discretization**  Units, physical parameters, initial and boundary conditions, degrees of freedom, step size, tolerances and random seed.
- **Results**  Reference data, defined error metrics, trajectories or statistics and failure cases. Report numerical convergence, experimental agreement and visual quality separately.
- **Performance**  Wall time for a common simulated duration, peak memory, preprocessing and per-step cost. Synchronize GPU timing when needed and separate transfers from kernel execution.
- **Comparability**  Keep the discrete system fixed when comparing solvers whenever possible. Compare physical models through common observables. For learned methods, also report data, training and out-of-distribution errors.

[Code Replicability in Computer Graphics](https://github.com/GraphicsReplicability/replicability.graphics) · [Paper supplements and replication data](https://github.com/GraphicsReplicability/sig20-paper-supplementary-materials) · [Experimental data and examples](software.md#implementations-and-experimental-data)

Related directories  [Accuracy, stability and performance](models.md#accuracy-stability-and-performance) · [Code, engines and tools](software.md) · [Data-driven and learned simulation](learning.md)
