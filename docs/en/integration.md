# Time integration and constrained dynamics

[中文](../integration.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Problem index

| Phenomenon or task | Integration and stability | Constraints and solvers |
| --- | --- | --- |
| Oscillators, double pendulums, and gyroscopes | [Method comparison](#method-comparison) · [Geometric and variational integration](#geometric-and-variational-integration) | [Constraint formulations](#constraint-formulations) · [Drift and consistent initialization](#drift-and-consistent-initialization) |
| Rigid-body stacks, joints, and bouncing | [Collisions and time stepping](#collisions-and-time-stepping) · [Multirate and asynchronous updates](#multirate-and-asynchronous-updates) | [Friction and contact](#friction-and-contact) · [PBD and XPBD](#pbd-and-xpbd) |
| Rubber, muscle, and soft bodies | [Stiffness and numerical dissipation](#stiffness-and-numerical-dissipation) · [From time stepping to optimization](#from-time-stepping-to-optimization) | [Incremental potentials and geometric feasibility](#incremental-potentials-and-geometric-feasibility) · [Block and primal–dual updates](#block-and-primaldual-updates) |
| Cloth, hair, and thin shells | [Time-step and iteration errors](#time-step-and-iteration-errors) · [Discrete material constraints](#discrete-material-constraints) | [Projective dynamics and extensions](#projective-dynamics-and-extensions) · [Local and global updates](#local-and-global-updates) |
| Smoke, liquids, and granular media | [Operator splitting](#operator-splitting) · [Pressure and density constraints](#pressure-and-density-constraints) | [Multirate and asynchronous updates](#multirate-and-asynchronous-updates) · [Coupled time stepping](#coupled-time-stepping) |

## Method index

| Computational task | Topics |
| --- | --- |
| [Time integration and stability](#time-integration-and-stability) | [Method comparison](#method-comparison) · [One-step and multistep methods and stability regions](#one-step-and-multistep-methods-and-stability-regions) · [Stiffness and numerical dissipation](#stiffness-and-numerical-dissipation) · [Geometric and variational integration](#geometric-and-variational-integration) · [From time stepping to optimization](#from-time-stepping-to-optimization) · [Time-step and iteration errors](#time-step-and-iteration-errors) · [Foundations and further reading](#foundations-and-further-reading) |
| [Splitting, projection and multiscale time stepping](#splitting-projection-and-multiscale-time-stepping) | [Operator splitting](#operator-splitting) · [Pressure and density constraints](#pressure-and-density-constraints) · [Multirate and asynchronous updates](#multirate-and-asynchronous-updates) · [Coupled time stepping](#coupled-time-stepping) |
| [Constraints, projection and optimization](#constraints-projection-and-optimization) | [Constraint formulations](#constraint-formulations) · [Drift and consistent initialization](#drift-and-consistent-initialization) · [PBD and XPBD](#pbd-and-xpbd) · [Discrete material constraints](#discrete-material-constraints) · [Projective dynamics and extensions](#projective-dynamics-and-extensions) · [Local and global updates](#local-and-global-updates) · [Block and primal–dual updates](#block-and-primaldual-updates) |
| [Nonsmooth events and contact](#nonsmooth-events-and-contact) | [Collisions and time stepping](#collisions-and-time-stepping) · [Friction and contact](#friction-and-contact) · [Incremental potentials and geometric feasibility](#incremental-potentials-and-geometric-feasibility) |
| [References and experiments](#references-and-experiments) | [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) |

## Time integration and stability

**Researchers**  [David Baraff](people.md#p-baraff-david) · [Zherong Pan](people.md#p-pan-zherong) · [Jos Stam](people.md#p-stam-jos) · [Andrew Witkin](people.md#p-witkin-andrew) · [Stefan Bilbao](people.md#p-bilbao-stefan)

### Method comparison

| Method | One-step update or discrete condition | Accuracy and stability |
| --- | --- | --- |
| Forward Euler | $x_{n+1}=x_n+h v_n$, $v_{n+1}=v_n+h a_n$ | First order. Amplifies undamped harmonic oscillations at any positive step size |
| Symplectic Euler | Update velocity at the old position, then advance position using the new velocity | First-order symplectic scheme for separable Hamiltonian systems, stable for oscillators when $0<h\omega<2$ |
| Central differences and Verlet | $x_{n+1}=2x_n-x_{n-1}+h^2a_n$ | Second order for position-dependent forces at constant step size, with a step limit set by the highest frequency |
| Explicit Runge–Kutta | Form a weighted sum of derivatives from multiple trial stages | Classical RK4 is fourth order. Embedded pairs estimate local error |
| Backward Euler | $v_{n+1}=v_n+h a_{n+1}$, $x_{n+1}=x_n+h v_{n+1}$ | First order, L-stable, with high-frequency damping |
| Implicit midpoint | Evaluate the derivative at the arithmetic mean of the old and new states | Second order, symmetric, symplectic, and preserves quadratic invariants |
| Trapezoidal rule | Average the derivatives at the old and new times | Second order and A-stable, with weak damping of stiff high-frequency modes |
| BDF2 | $3y_{n+1}-4y_n+y_{n-1}=2h f_{n+1}$ | Second order and A-stable for a constant step size. Requires a starting step |
| Newmark family | Weight old and new accelerations using $\beta,\gamma$ | The average acceleration scheme with $\beta=1/4,\gamma=1/2$ is unconditionally stable for linear systems |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Structural dynamics | Newmark (1959) · [A Method of Computation for Structural Dynamics](https://doi.org/10.1061/JMCEA3.0000098) | Update displacement, velocity, and acceleration in a unified scheme |
| Molecular dynamics | Verlet (1967) · [Computer “Experiments” on Classical Fluids I](https://doi.org/10.1103/PhysRev.159.98) | Advance from positions at successive time levels and the current forces |
| Step size control | Dormand, Prince (1980) · [A Family of Embedded Runge-Kutta Formulae](https://doi.org/10.1016/0771-050X(80)90013-3) | Embedded Runge–Kutta formulas with shared stages |
| Solid animation | Löschner et al. (2020) · [Higher-Order Time Integration for Deformable Solids](https://doi.org/10.1111/cgf.14110) | Compare accuracy, damping, and solution cost across higher-order schemes |
| Material points | Su et al. (2021) · [A Unified Second-Order Accurate in Time MPM Formulation](https://doi.org/10.1145/3450626.3459820 "A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change") | Apply second-order time discretization to viscoelastic liquids and phase changes |

### One-step and multistep methods and stability regions

| Method or condition | Coefficients and test equation | Computational implications |
| --- | --- | --- |
| Butcher tableau | Stage coefficients $A=(a_{ij})$, weights $b$, and nodes $c$, typically with $c=A\mathbf 1$ | A strictly lower triangular matrix gives an explicit method. Diagonally implicit methods solve stage by stage, while fully implicit methods couple all stages |
| Runge–Kutta stages | $k_i=f(t_n+c_i h,y_n+h\sum_j a_{ij}k_j)$ | State at the end of the step $y_{n+1}=y_n+h\sum_i b_i k_i$ |
| Stability function | For $y'=\lambda y$, set $z=h\lambda$ to obtain $R(z)=1+zb^\mathsf{T}(I-zA)^{-1}\mathbf 1$ | The region of absolute stability satisfies $\lvert R(z)\rvert\le1$ |
| Explicit RK4 | $R(z)=1+z+z^2/2+z^3/6+z^4/24$ | Finite stability intervals on both the negative real axis and the imaginary axis |
| A-stability and L-stability | A-stability requires the stability region to contain the left half-plane. L-stability also requires $R(z)\to0$ at infinity | The trapezoidal rule and backward Euler are A-stable. Backward Euler is also L-stable |
| Adams–Bashforth | Second-order prediction at constant step size $y_{n+1}=y_n+h(3f_n-f_{n-1})/2$ | Explicit and reuses previous derivatives. Requires a starting step |
| Adams–Moulton | Third-order correction $y_{n+1}=y_n+h(5f_{n+1}+8f_n-f_{n-1})/12$ | The endpoint derivative depends on the unknown state. A finite number of corrections changes stability |
| BDF and variable step sizes | Interpolate the solution history and match the derivative at the latest time level | Recompute coefficients when the step size changes and rebuild history after impact resets or model switches |
| Zero-stability | All roots of the first characteristic polynomial lie in the closed unit disk, and all roots on the unit circle are simple | Convergence of fixed-step linear multistep methods also requires consistency |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Multistep stability | Dahlquist (1963) · [A Special Stability Problem for Linear Multistep Methods](https://doi.org/10.1007/BF01963532) | Order bound and error constants for A-stable linear multistep methods |
| Higher-order RK | Butcher (1964) · [On Runge-Kutta Processes of High Order](https://doi.org/10.1017/S1446788700023387) | Analyze stage counts, coefficients, and higher-order conditions |
| Adaptive integrators | Hindmarsh et al. (2005) · [SUNDIALS](https://doi.org/10.1145/1089014.1089020) | Variable-order Adams and BDF methods in CVODE and differential-algebraic solvers in IDA |

### Stiffness and numerical dissipation

| Limiting factor | Scale or criterion | Treatment |
| --- | --- | --- |
| Explicit wave propagation | The step size scales with the smallest element size divided by wave speed | Local substepping, implicit elasticity, or rigid constraints |
| Explicit advection and diffusion | Typical scales $\Delta x/u_{\max}$ and $\Delta x^2/\nu$ | Semi-Lagrangian transport and implicit viscosity |
| Stiff contact penalties | The characteristic normal frequency grows with $\sqrt{k/m_{\mathrm{eff}}}$ | Contact substeps, compliance, multipliers, or implicit contact |
| Underconverged nonlinear iterations | Discrete equation residuals and local truncation error both contribute | Vary the step size and residual tolerance independently |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Generalized-α method | Chung, Hulbert (1993) · [A Time Integration Algorithm for Structural Dynamics with Improved Numerical Dissipation](https://doi.org/10.1115/1.2900803) | Tune algorithmic dissipation through the high-frequency spectral radius |
| Implicit cloth simulation | Baraff, Witkin (1998) · [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | Linearize forces at the end of the step and solve for velocity increments in the constrained subspace |
| Exponential integration | Michels et al. (2014) · [Exponential integrators for stiff elastodynamic problems](https://doi.org/10.1145/2508462) | Propagate stiff linear components using the matrix exponential |
| Stiff accuracy | Michels et al. (2017) · [A stiffly accurate integrator for elastodynamic problems](https://doi.org/10.1145/3072959.3073706) | Handle widely separated time scales in elastodynamics |
| Hybrid exponential methods | Chen et al. (2020) · [SIERE](https://doi.org/10.1145/3410527 "SIERE: A Hybrid Semi-Implicit Exponential Integrator for Efficiently Simulating Stiff Deformable Objects") | Split exponential and semi-implicit updates between a subspace and its complement |
| Explicit MPM | Sun et al. (2020) · [Effective time step restrictions for explicit MPM simulation](https://doi.org/10.1111/cgf.14101) | Analyze step size limits due to the grid, material wave speeds, and particle motion |
| Elastic contact | You et al. (2026) · [Energy-Controllable Time Integration for Elastodynamic Contact](https://doi.org/10.1145/3840297) | Incorporate a target energy change into time integration |

**See also**  [Spatial discretization and materials](models.md#motion-and-materials) · [Cloth and thin shells](cloth.md) · [Sound and vibration](sound.md)

### Geometric and variational integration

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Energy and momentum | Simo et al. (1992) · [Exact Energy-Momentum Conserving Algorithms and Symplectic Schemes for Nonlinear Dynamics](https://doi.org/10.1016/0045-7825(92)90115-Z) | Construct discrete updates that conserve energy and momentum and compare them with symplectic schemes |
| Discrete action | Marsden, West (2001) · [Discrete Mechanics and Variational Integrators](https://doi.org/10.1017/S096249290100006X) | Derive discrete Euler–Lagrange equations and momentum maps from a discrete variational principle |
| Asynchronous variational integration | Lew et al. (2003) · [Asynchronous Variational Integrators](https://doi.org/10.1007/s00205-002-0212-y) | Accumulate local impulses on independent element time grids |
| Geometric integration | Kharevych et al. (2006) · [Geometric, Variational Integrators for Computer Animation](https://doi.org/10.2312/SCA/SCA06/043-051) | Build structure-preserving time steps for animation using a discrete Lagrangian |
| Lie group integration | Kobilarov et al. (2009) · [Lie group integrators for animation and control of vehicles](https://doi.org/10.1145/1516522.1516527) | Discretize vehicle motion directly on the configuration group |
| Discrete fluids | Mullen et al. (2009) · [Energy-Preserving Integrators for Fluid Animation](https://geometry.caltech.edu/pubs/MCPTD09.pdf) | Use discrete fields and energy-consistent time updates to reduce kinetic energy drift |
| Constrained PD | Kee et al. (2021) · [Constrained Projective Dynamics](https://doi.org/10.1145/3450626.3459878 "Constrained projective dynamics: real-time simulation of deformable objects with energy-momentum conservation") | Enforce energy and momentum conservation |

### From time stepping to optimization

| Quantity | Backward Euler with constant mass matrix $M$, position-dependent potential $E$, and no other forces |
| --- | --- |
| Inertial prediction | $\hat x=x_n+h v_n$ |
| Incremental potential | $\Phi(x)=(x-\hat x)^\mathsf{T}M(x-\hat x)/(2h^2)+E(x)$ |
| Discrete residual | $\nabla\Phi=M(x-\hat x)/h^2+\nabla E(x)$. Stationary points satisfy the discrete equations |
| Tangent matrix | $\nabla^2\Phi=M/h^2+\nabla^2 E(x)$. The matrix may be indefinite for nonconvex energies |
| Velocity recovery | $v_{n+1}=(x_{n+1}-x_n)/h$ |
| Applicability | Nonconservative forces, velocity-dependent forces, and time-varying constraints require separate discretizations. Variational integrators seek stationary points of the discrete action over paths |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Mass–spring systems | Liu et al. (2013) · [Fast simulation of mass-spring systems](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html) | Separate spring directions from global positions and minimize over each in turn |
| Decomposed integration | Li et al. (2019) · [Decomposed optimization time integrator for large-step elastodynamics](https://doi.org/10.1145/3306346.3322951) | Split large-step elastic optimization into local subproblems |
| Hierarchical integration | Wang et al. (2020) · [Hierarchical Optimization Time Integration for CFL-Rate MPM Stepping](https://doi.org/10.1145/3386760) | Solve the nonlinear incremental potential problem hierarchically within an MPM time step |
| Inelasticity | Li et al. (2022) · [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | Include history variables and plastic dissipation in time-step optimization |
| Contact subspaces | Trusty et al. (2024) · [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | Adapt the deformation space used for integration as contacts change |

**See also**  [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization) · [Implicit differentiation](inverse.md#residuals-trajectories-and-events)

### Time-step and iteration errors

| Comparison | Held fixed | Quantities to check |
| --- | --- | --- |
| Halve the step size | Model, spatial discretization, and tightly converged iterations | Endpoint error, phase, amplitude, energy, and impact time |
| Increase the iteration count | Step size, predicted state, and contact set | Primal and dual residuals, maximum constraint error, and final displacement |
| One large step versus multiple substeps | Simulated duration and total solver budget | Frequency of load and geometry updates, policy for refreshing contact candidates, jitter, and dissipation |
| Different damping models | Mass, stiffness, and initial conditions | Separate contributions of material damping, Rayleigh damping, and time discretization to modal decay |

**Experiments**  [Small Steps in Physics Simulation (2019)](https://mmacklin.com/smallsteps.pdf) · [Stable constrained dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) · [Explicit and implicit examples](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) · [Error decomposition](models.md#error-decomposition)

### Foundations and further reading

| Problem | Resources |
| --- | --- |
| Initial-value problems | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [Space and time discretization](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html) · [Stability and error](models.md#accuracy-stability-and-performance) |
| Action and incremental potentials | [SIGGRAPH course on discrete differential geometry](https://geometry.caltech.edu/pubs/GSD06.pdf) · [Optimization-based time integration](https://phys-sim-book.github.io/simulation-with-optimization/optimization-framework/opt_time_integration.html) · [Projected Newton methods](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) |
| Constraints and impulses | [Notes on constraints](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) · [Contact and friction course](https://siggraphcontact.github.io/) · [Collision detection and contact response](contact.md#collision-detection-and-contact-response) |

## Splitting, projection and multiscale time stepping

### Operator splitting

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Symmetric splitting | Strang (1968) · [On the Construction and Comparison of Difference Schemes](https://doi.org/10.1137/0705041) | Compose evolution operators in a half-step, full-step, half-step sequence |
| IMEX | Ascher et al. (1995) · [Implicit-Explicit Methods for Time-Dependent Partial Differential Equations](https://doi.org/10.1137/0732037) | Treat stiff and nonstiff terms separately on shared time levels |
| Smoke | Stam (1999) · [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | Backtraced advection, implicit diffusion, and divergence-free projection |
| Transport correction | Selle et al. (2008) · [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | Estimate the error of first-order transport by advecting backward |
| Corotational finite elements | Kugelstadt et al. (2018) · [Fast Corotated FEM using Operator Splitting](https://doi.org/10.1111/cgf.13520) | Split rotation and elasticity updates |
| Advection and reflection | Zehnder et al. (2018) · [An advection-reflection solver for detail-preserving fluid simulation](https://doi.org/10.1145/3197517.3201324) | Combine advection with pressure reflection to reduce kinetic energy loss |
| Flow maps | Sun et al. (2025) · [Leapfrog Flow Maps for Real-Time Fluid Simulation](https://yuchen-sun-cg.github.io/projects/lfm/) | Stagger updates of flow maps and particle states |

### Pressure and density constraints

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Divergence-free projection | Chorin (1968) · [Numerical solution of the Navier-Stokes equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | Solve the pressure equation to remove velocity components that violate incompressibility |
| PCISPH | Solenthaler, Pajarola (2009) · [Predictive-corrective incompressible SPH](https://doi.org/10.1145/1531326.1531346) | Iteratively correct pressure after predicting density |
| PBF | Macklin, Müller (2013) · [Position based fluids](https://blog.mmacklin.com/position-based-fluids/) | Correct particle positions directly to satisfy density constraints |
| IISPH | Ihmsen et al. (2014) · [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | Form an implicit system from the response of predicted density to pressure |
| DFSPH | Bender, Koschier (2015) · [Divergence-Free SPH (DFSPH)](https://animation.rwth-aachen.de/publication/054/) | Control density error and velocity divergence separately |
| Stokes | Larionov et al. (2017) · [Variational stokes](https://doi.org/10.1145/3072959.3073628) | Solve jointly for pressure and viscous effects subject to boundary conditions |
| Velocity projection | Kee et al. (2026) · [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | Enforce SPH incompressibility through an implicit velocity correction |

**See also**  [Pressure projection and boundaries](fluids.md#pressure-projection-and-boundaries) · [Smoothed particle hydrodynamics](sph.md)

### Multirate and asynchronous updates

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Asynchronous contact | Harmon et al. (2009) · [Asynchronous contact mechanics](https://www.cs.columbia.edu/cg/ACM/) | Update elasticity and different levels of contact potentials on local clocks |
| Asynchronous implicit updates | Schroeder et al. (2011) · [Asynchronous Evolution for Fully-Implicit and Semi-Implicit Time Integration](https://doi.org/10.1111/j.1467-8659.2011.02046.x) | Use fully implicit or semi-implicit integration on local time grids |
| Parallel asynchronous contact | Ainsley et al. (2012) · [Speculative parallel asynchronous contact mechanics](https://doi.org/10.1145/2366145.2366170) | Speculatively process independent local events in parallel |
| Regional time stepping | Fang et al. (2018) · [A Temporally Adaptive Material Point Method with Regional Time Stepping](https://doi.org/10.1111/cgf.13524) | Assign different update frequencies to material points in different regions |
| Substeps and iterations | Macklin et al. (2019) · [Small Steps in Physics Simulation](https://mmacklin.com/smallsteps.pdf) | Compare substep and iteration counts at a fixed number of constraint sweeps |
| Eulerian liquids | Koike et al. (2020) · [Asynchronous Eulerian Liquid Simulation](https://doi.org/10.1111/cgf.13907) | Advance subdomains separately and synchronize local velocities and free surfaces |

**Researchers**  [Eitan Grinspun](people.md#p-grinspun-eitan)

### Coupled time stepping

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Fluid–solid interaction | Batty et al. (2007) · [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Solve for pressure and solid motion using a single variational objective |
| Two-way exchange | Robinson-Mosher et al. (2008) · [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | Update fluid, rigid-body, and deformable-body velocities simultaneously |
| Unified pressure solve | Takahashi, Batty (2020) · [Monolith](https://doi.org/10.1145/3414685.3417798 "Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling") | Treat fluid pressure, viscosity, and solid response together |
| Friction | Takahashi, Batty (2021) · [FrictionalMonolith](https://doi.org/10.1145/3478513.3480539 "FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling") | Include contact friction in fluid–solid coupling optimization |
| Elasticity | Takahashi, Batty (2022) · [ElastoMonolith](https://doi.org/10.1145/3550454.3555474 "ElastoMonolith: A Monolithic Optimization-Based Liquid Solver for Contact-Aware Elastic-Solid Coupling") | Solve the coupled dynamics of liquids and deformable bodies |
| Hybrid spatial discretization | Li et al. (2024) · [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | Combine finite element and material point discretizations in a single time step |

**Synchronization quantities**  Interface velocity · Equal and opposite impulses · Work at the interface · Partitioned iteration residuals · [Multiphysics coupling](coupling.md) · [Material point method](mpm.md)

## Constraints, projection and optimization

### Constraint formulations

| Type | Discrete condition | Unknowns |
| --- | --- | --- |
| Holonomic constraints | $C(q,t)=0$, with velocity-level condition $Jv+\partial_t C=0$ | Generalized positions, velocities, and multipliers |
| Nonholonomic constraints | $A(q,t)v=b(q,t)$, which need not integrate to a position constraint | Velocities and constraint impulses |
| Compliant constraints | The compliance matrix and multipliers jointly determine the permitted constraint deviations | Position corrections and accumulated multipliers |
| Unilateral contact | Position-level gap $g\ge0$, normal force $\lambda_n\ge0$, and $g\lambda_n=0$ | Contact state, normal force, or discrete impulse |
| Coulomb friction | Tangential force has magnitude at most $\mu\lambda_n$ and opposes the direction of sliding during slip | Sticking, sliding, and tangential impulses |
| Penalties and barriers | A finite-stiffness penalty energy or a potential that diverges at the boundary of the feasible set | Primal variables, minimum separation, and feasible step size |

### Drift and consistent initialization

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Feedback stabilization | Baumgarte (1972) · [Stabilization of Constraints and Integrals of Motion in Dynamical Systems](https://doi.org/10.1016/0045-7825(72)90018-7) | Add feedback from position and velocity errors to acceleration constraints |
| SHAKE | Ryckaert et al. (1977) · [Numerical Integration of the Cartesian Equations of Motion of a System with Constraints](https://doi.org/10.1016/0021-9991(77)90098-5) | Iteratively apply multiplier corrections to enforce position constraints in Verlet integration |
| RATTLE | Andersen (1983) · [RATTLE: A “Velocity” Version of the SHAKE Algorithm](https://doi.org/10.1016/0021-9991(83)90014-1) | Enforce endpoint position constraints and tangent-space velocity constraints together |
| Stiffness and compliance | Tournier et al. (2015) · [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | Treat geometric nonlinearity and compliance within a unified constraint framework |
| Quaternions | Maloisel et al. (2025) · [A Versatile Quaternion-Based Constrained Rigid Body Dynamics](https://doi.org/10.1145/3730872) | Formulate rigid-body dynamics and constraints in quaternion coordinates |

**Initial condition checks**  Positions lie on the constraint manifold · Velocities satisfy tangent-space conditions · Rank and consistency of redundant constraints · [Joints and multibody systems](rigid.md)

### PBD and XPBD

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| PBD | Müller et al. (2007) · [Position Based Dynamics](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | Predict positions, project one constraint at a time, and recover velocities from displacements |
| Hierarchical PBD | Müller (2008) · [Hierarchical Position Based Dynamics](https://matthias-research.github.io/pages/publications/hpbd.pdf) | Propagate long-range corrections through coarse constraints |
| Unified particles | Macklin et al. (2014) · [Unified particle physics for real-time applications](https://doi.org/10.1145/2601097.2601152) | Couple fluids, rigid bodies, and deformable objects through position constraints |
| XPBD | Macklin et al. (2016) · [XPBD: Position-Based Simulation of Compliant Constrained Dynamics](https://mmacklin.com/xpbd.pdf) | Control constraint response using time-step-scaled compliance and accumulated multipliers |
| Rigid-body XPBD | Müller et al. (2020) · [Detailed Rigid Body Simulation with Extended Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | Handle rotations, hinges, collisions, and friction |
| Multilevel XPBD | Mercier‐Aubin, Kry (2024) · [A Multi-layer Solver for XPBD](https://doi.org/10.1111/cgf.15186) | Update compliant constraints at multiple resolutions |

| Scalar XPBD constraint | One undamped update with $J=\partial C/\partial x$ |
| --- | --- |
| Scaled compliance | $\tilde\alpha=\alpha/h^2$, with accumulated multiplier $\lambda$ for the current step |
| Multiplier increment | $\Delta\lambda=(-C-\tilde\alpha\lambda)/(JM^{-1}J^\mathsf{T}+\tilde\alpha)$ |
| State update | $\Delta x=M^{-1}J^\mathsf{T}\Delta\lambda$, $\lambda\leftarrow\lambda+\Delta\lambda$ |
| Finite iterations | Updating one constraint can violate others again. Error depends on update order, step size, and iteration budget |

**Researchers**  [Jan Bender](people.md#p-bender-jan) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

**Research groups**  [Interactive Computer Graphics](people.md#g-icg)

### Discrete material constraints

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Stretch limiting | Provot (1995) · [Deformation Constraints in a Mass-Spring Model](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | Prevent excessive stretching of spring networks |
| Continuum strain | Thomaszewski et al. (2009) · [Continuum-based Strain Limiting](https://doi.org/10.1111/j.1467-8659.2009.01397.x) | Limit local deformation using material strain |
| Multilevel strain | Wang et al. (2010) · [Multi-resolution isotropic strain limiting](https://doi.org/10.1145/1882261.1866182) | Propagate strain constraints across scales |
| Strain components | Müller et al. (2014) · [Strain Based Dynamics](https://diglib.eg.org/items/cc63570f-a032-410b-9d71-cebca83a936c) | Separate the stretch and shear constraints derived from the deformation gradient |
| Continuum materials | Bender et al. (2014) · [Position-Based Simulation of Continuous Materials](https://doi.org/10.1016/j.cag.2014.07.004) | Convert continuum strain energy into position constraints |
| Cosserat rods | Kugelstadt, Schömer (2016) · [Position and Orientation Based Cosserat Rods](https://diglib.eg.org/items/eb5dd4ac-529c-4d6b-86ab-454cec714272) | Project positions and cross-sectional orientations together |
| Stiff rods | Deul et al. (2018) · [Direct Position-Based Solver for Stiff Rods](https://doi.org/10.1111/cgf.13326) | Exploit a tree of constraints for a direct solve |
| Muscle tissue | Romeo et al. (2019) · [Muscle and Fascia Simulation with Extended Position Based Dynamics](https://doi.org/10.1111/cgf.13734) | Model muscles and fascia with XPBD |
| Quasistatics | Chen et al. (2024) · [Position-Based Nonlinear Gauss-Seidel for Quasistatic Hyperelasticity](https://doi.org/10.1145/3658154) | Apply nonlinear Gauss–Seidel position updates to hyperelasticity |

### Projective dynamics and extensions

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Projective dynamics (PD) | Bouaziz et al. (2014) · [Projective Dynamics](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html "Projective dynamics: fusing constraint projections for fast simulation") | Alternate local projections onto constraint sets with global minimization over positions |
| Semi-iterative acceleration | Wang (2015) · [A chebyshev semi-iterative approach for accelerating projective and position-based dynamics](https://doi.org/10.1145/2816795.2818063) | Accelerate projection and position-based methods with a Chebyshev recurrence |
| Quasi-Newton methods | Liu et al. (2017) · [Quasi-Newton Methods for Real-Time Simulation of Hyperelastic Materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | Interpret the fixed PD matrix as an approximation to the energy Hessian |
| ADMM | Overby et al. (2017) · [ADMM ⊇ Projective Dynamics](https://mattoverby.net/pages/admmpd_abstract.html) | Introduce dual variables for general hyperelasticity and dynamic constraints |
| Rods | Soler et al. (2018) · [Cosserat Rods with Projective Dynamics](https://doi.org/10.1111/cgf.13519) | Project positions and frames together |
| Iteration acceleration | Zhang et al. (2019) · [Accelerating ADMM for efficient simulation and optimization](https://doi.org/10.1145/3355089.3356491) | Use the history of iterates to accelerate ADMM fixed-point iterations |
| Dry friction | Ly et al. (2020) · [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | Combine contact impulses with local–global iterations |
| Cutting and tearing | Li et al. (2021) · [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | Update the global solver structure when topology changes |
| Rotation | Brown, Narain (2021) · [WRAPD](https://doi.org/10.1145/3450626.3459942 "WRAPD: weighted rotation-aware ADMM for parameterization and deformation") | Weighted, rotation-aware ADMM updates |
| Nonpenetration | Lan et al. (2022) · [Penetration-free projective dynamics on the GPU](https://doi.org/10.1145/3528223.3530069) | Combine projective dynamics with feasibility constraints on the GPU |
| Strain and orientation | Zhang, Ren (2026) · [Recovering Projective Dynamics: Strain-Based ADMM for Cosserat Rod Simulation](https://doi.org/10.1111/cgf.70641) | Relate ADMM to PD through rod strain variables |
| Multilevel quadrature | Guo et al. (2026) · [Multi-level Quadrature for Projective Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124) | Organize quadrature at multiple scales in projective dynamics |

**Researchers**  [Tiantian Liu](people.md#p-liu-tiantian) · [Weiwei Xu](people.md#p-xu-weiwei) · [Sofien Bouaziz](people.md#p-bouaziz-sofien) · [Tao Du](people.md#p-du-tao) · [Rahul Narain](people.md#p-narain-rahul)

### Local and global updates

| Step | Squared-distance formulation of PD with fixed linear maps $A_i$ |
| --- | --- |
| Local projection | Project $A_i x$ onto the constraint set to obtain target $p_i$ |
| Global matrix | $H=M/h^2+\sum_i w_i A_i^\mathsf{T}A_i$ |
| Global right-hand side | $b=M\hat x/h^2+\sum_i w_i A_i^\mathsf{T}p_i$, then solve $Hx=b$ |
| Factorization reuse | Reuse the matrix when the step size, masses, weights, topology, and constraint operators are fixed. Update projection targets at each iteration |
| Parallel execution | Jacobi reads the previous iterate, Gauss–Seidel uses corrections immediately, and graph coloring enables parallel updates of nonconflicting blocks |

### Block and primal–dual updates

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Constraint partitioning | Fratarcangeli, Pellacini (2015) · [Scalable Partitioning for Parallel Position Based Dynamics](https://doi.org/10.1111/cgf.12570) | Schedule parallel position updates based on constraint dependencies |
| Multicolor iteration | Fratarcangeli et al. (2016) · [Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/) | Parallelize Gauss–Seidel on the GPU using graph coloring |
| Primal and dual variables | Macklin et al. (2020) · [Primal/Dual Descent Methods for Dynamics](https://doi.org/10.1111/cgf.14104) | Compare descent directions in position space and multiplier space |
| Vertex block descent | Chen et al. (2024) · [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | Minimize the incremental potential locally, one vertex at a time |
| Augmented constraints | Giles et al. (2025) · [Augmented Vertex Block Descent](https://graphics.cs.utah.edu/research/projects/avbd/) | Include multipliers and adaptive penalties in vertex block updates |
| Schur complement | Qin et al. (2026) · [SchurVBD](https://doi.org/10.1145/3872759 "SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation") | Eliminate local coupling to mitigate spurious stiffness in vertex updates |

**Researchers**  [Stephen Boyd](people.md#p-boyd-stephen)

**See also**  [Nonlinear and block iterations](solvers.md#nonlinear-and-block-iterations) · [Differentiable simulation](inverse.md#differentiable-simulation)

## Nonsmooth events and contact

### Collisions and time stepping

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Persistent contact | Baraff (1994) · [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | Compute contact forces satisfying nonpenetration and nonnegative normal force conditions |
| Event-driven simulation | Mirtich (1996) · [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | Track impact times and apply local impulses |
| Fixed time stepping | Stewart, Trinkle (2000) · [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | Use impulses within each step to handle collisions, contact, and Coulomb friction |
| Cloth | Bridson et al. (2002) · [Robust Treatment of Collisions, Contact and Friction for Cloth Animation](https://graphics.stanford.edu/papers/cloth-sig02/) | Combine short-range repulsion with geometric collision handling |
| Simultaneous collisions | Harmon et al. (2008) · [Robust Treatment of Simultaneous Collisions](https://www.cs.columbia.edu/cg/RTSC/) | Distinguish impacts from persistent contact and handle impulse propagation across contacts |
| Coefficient of restitution | Wang et al. (2017) · [Bounce Maps](https://doi.org/10.1145/3072959.3073634 "Bounce maps: an improved restitution model for real-time rigid-body impact") | Use bounce maps to describe post-contact velocity changes |

**Researchers**  [David E. Stewart](people.md#p-stewart-david)

### Friction and contact

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Sequential impulses | Catto (2006) · [Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf) | Accumulate normal and tangential impulses iteratively and warm-start subsequent steps |
| Alternating projections | Kaufman et al. (2008) · [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | Alternate normal contact and tangential friction solves |
| Implicit contact | Otaduy et al. (2009) · [Implicit Contact Handling for Deformable Objects](https://doi.org/10.1111/j.1467-8659.2009.01396.x) | Couple contact response to deformable-body dynamics |
| Nonsmooth equations | Bertails-Descoubes et al. (2011) · [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | Solve Coulomb friction problems with a nonsmooth Newton method |
| Deformable multibody dynamics | Macklin et al. (2019) · [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | Unify contact, friction, and compliant constraints using complementarity functions |
| Splitting methods | Song et al. (2026) · [A Splitting Architecture for Exact Reduced Coulomb Friction](https://doi.org/10.1111/cgf.70576) | Solve the reduced Coulomb friction problem |

**Researchers**  [Erin Catto](people.md#p-catto-erin) · [Stephanie Wang](people.md#p-wang-stephanie)

### Incremental potentials and geometric feasibility

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| IPC | Li et al. (2020) · [Incremental Potential Contact](https://ipc-sim.github.io/ "Incremental potential contact: intersection-and inversion-free, large-deformation dynamics") | Prevent penetration with distance barriers, continuous collision detection, and a feasible line search |
| Mixed dimensions | Li et al. (2021) · [Codimensional incremental potential contact](https://doi.org/10.1145/3450626.3459767) | Handle points, curves, surfaces, and volumes with thickness and strain limits |
| Rigid and deformable multibody systems | Chen et al. (2022) · [A unified newton barrier method for multibody dynamics](https://doi.org/10.1145/3528223.3530076) | Handle multibody contact with a unified Newton barrier method |
| Augmented Lagrangian | Guo et al. (2024) · [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | Separate local barrier updates from global elasticity updates |
| Barrier stiffness | Ando (2024) · [A Cubic Barrier with Elasticity-Inclusive Dynamic Stiffness](https://doi.org/10.1145/3687908) | Adapt a cubic barrier to the elastic stiffness scale |
| GPU contact | Huang et al. (2024) · [GIPC](https://doi.org/10.1145/3643028 "GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy") | Exploit Gauss–Newton structure to accelerate the barrier solve |

**Researchers**  [Danny M. Kaufman](people.md#p-kaufman-danny) · [Minchen Li](people.md#p-li-minchen)

**See also**  [Incremental potential contact (IPC)](contact.md#incremental-potential-contact-ipc) · [Contact iterations](solvers.md#contact-iterations) · [Event gradients](inverse.md#residuals-trajectories-and-events)

## References and experiments

### Books and surveys

| Area | Resources |
| --- | --- |
| ODEs and DAEs | Hairer, Nørsett, Wanner · [Solving Ordinary Differential Equations I](https://doi.org/10.1007/978-3-540-78862-1) · Hairer, Wanner · [II](https://doi.org/10.1007/978-3-642-05221-7) |
| Geometric integration | Hairer, Lubich, Wanner · [Geometric Numerical Integration](https://doi.org/10.1007/3-540-30666-8) · [Discrete Mechanics and Variational Integrators](https://doi.org/10.1017/S096249290100006X) |
| Structural dynamics | [A Survey of Direct Time-Integration Methods in Computational Structural Dynamics I](https://www.sciencedirect.com/science/article/pii/0045794989903143) · [II](https://www.sciencedirect.com/science/article/pii/0045794989903155) |
| Position-based methods | [A Survey on Position-Based Simulation Methods in Computer Graphics](https://www.animation.rwth-aachen.de/publication/0512/) · [A Survey on Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDTutorial2017-CourseNotes.pdf) |
| Multibody systems and coupling | [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) · [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) · [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |

### Courses and notes

| Area | Course |
| --- | --- |
| Integration and constraints | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [PBD tutorial](https://www.animation.rwth-aachen.de/publication/0553/) · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/) |
| Elasticity and optimization | [Finite element tutorial](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) · [Interactive experiments](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) |

### Implementations and tools

| Area | Implementation |
| --- | --- |
| General-purpose integration | [SUNDIALS](https://sundials.readthedocs.io/) · [PETSc TS](https://petsc.org/release/manual/ts/) · [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl) |
| Position constraints and projection | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) |
| Incremental potentials and collisions | [Solid simulation tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) · [IPC](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) |

### Data and benchmarks

| Scene | Reference | Metrics |
| --- | --- | --- |
| Undamped oscillator | Analytical period $2\pi\sqrt{m/k}$ | Phase, amplitude, long-term energy change, and convergence order |
| Double pendulum and free rigid-body rotation | High-accuracy, constraint-consistent short-time solutions and conserved quantities | Rod length error, angular momentum, and quaternion norm |
| Cloth and stiff rods | [Position constraint examples](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Physical experiments on slender structures](https://doi.org/10.1145/3450626.3459931) | Extension, sag, bending response, and per-frame projection budget |
| Collisions and stacking | [CCD benchmark](https://continuous-collision-detection.github.io/tight_inclusion/) · [Contact model comparison](https://arxiv.org/abs/2304.06372) | Time of impact, minimum gap, rebound height, and drift at rest |
| Incompressible flow | Taylor–Green vortex · [Fluid benchmarks](fluids.md#data-and-benchmarks) | Velocity divergence, pressure residual, and changes in volume and kinetic energy |

[Problem index](#problem-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Books and surveys](literature.md) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
