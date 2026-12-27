# Numerical solvers and large-scale computing

[中文](../solvers.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Problem index

| System or scene | Main problems | Computational approaches |
| --- | --- | --- |
| Incompressible flow and viscous diffusion | [Pressure and diffusion](#pressure-and-diffusion) · [Linear systems and preconditioning](#linear-systems-and-preconditioning) | [Multilevel solvers and domain decomposition](#multilevel-solvers-and-domain-decomposition) · [Fluid and spectral reduction](#fluid-and-spectral-reduction) |
| Soft bodies, muscles, and thin shells | [Nonlinear and block iterations](#nonlinear-and-block-iterations) · [Curvature and Newton directions](#curvature-and-newton-directions) | [Sparse direct methods](#sparse-direct-methods) · [Geometric and algebraic multigrid](#geometric-and-algebraic-multigrid) |
| Granular packing, robots, and joints | [Saddle-point and constrained systems](#saddle-point-and-constrained-systems) · [Contact iterations](#contact-iterations) | [Acceleration and splitting](#acceleration-and-splitting) · [Parallelism and load balancing](#parallelism-and-load-balancing) |
| Real-time deformation and interaction | [Model reduction and adaptivity](#model-reduction-and-adaptivity) · [Bases and sampling](#bases-and-sampling) | [Contact and nonlinear reduction](#contact-and-nonlinear-reduction) · [Adaptive discretization](#adaptive-discretization) |
| High resolution and large scenes | [Computer architecture](#computer-architecture) · [Sparse storage and assembly](#sparse-storage-and-assembly) | [Convergence and stopping criteria](#convergence-and-stopping-criteria) · [Data and benchmarks](#data-and-benchmarks) |

## Method index

| Computational task | Topics |
| --- | --- |
| [Numerical solvers and optimization](#numerical-solvers-and-optimization) | [Linear systems and preconditioning](#linear-systems-and-preconditioning) · [Sparse direct methods](#sparse-direct-methods) · [Krylov subspace methods](#krylov-subspace-methods) · [Preconditioning and smoothing](#preconditioning-and-smoothing) · [Pressure and diffusion](#pressure-and-diffusion) · [Saddle-point and constrained systems](#saddle-point-and-constrained-systems) · [Nonlinear and block iterations](#nonlinear-and-block-iterations) · [Curvature and Newton directions](#curvature-and-newton-directions) · [Acceleration and splitting](#acceleration-and-splitting) · [Contact iterations](#contact-iterations) · [Convergence and stopping criteria](#convergence-and-stopping-criteria) |
| [Reduction, adaptivity and parallel computing](#reduction-adaptivity-and-parallel-computing) | [Model reduction and adaptivity](#model-reduction-and-adaptivity) · [Bases and sampling](#bases-and-sampling) · [Contact and nonlinear reduction](#contact-and-nonlinear-reduction) · [Fluid and spectral reduction](#fluid-and-spectral-reduction) · [Adaptive discretization](#adaptive-discretization) · [Multilevel solvers and domain decomposition](#multilevel-solvers-and-domain-decomposition) · [Geometric and algebraic multigrid](#geometric-and-algebraic-multigrid) · [Computer architecture](#computer-architecture) · [Matrix-free operators and partial assembly](#matrix-free-operators-and-partial-assembly) · [Multicore processors, vectorization and GPUs](#multicore-processors-vectorization-and-gpus) · [Sparse storage and assembly](#sparse-storage-and-assembly) · [Parallelism and load balancing](#parallelism-and-load-balancing) |
| [References and experiments](#references-and-experiments) | [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) |

## Numerical solvers and optimization

**Researchers**  [Erin Catto](people.md#p-catto-erin) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [Minchen Li](people.md#p-li-minchen) · [Tiantian Liu](people.md#p-liu-tiantian) · [Yin Yang](people.md#p-yang-yin) · [Denis Zorin](people.md#p-zorin-denis)

### Linear systems and preconditioning

| System | Typical sources | Methods and limitations |
| --- | --- | --- |
| Symmetric positive definite (SPD) | Diffusion operators with suitable boundary conditions and positive-definite tangent matrices | Cholesky or PCG. Standard PCG requires an SPD preconditioner |
| Symmetric positive semidefinite | Pressure problems with pure Neumann conditions and unconstrained elastic bodies | Project out the nullspace in a compatible system or impose a gauge condition before solving |
| Symmetric indefinite | Mixed finite elements, KKT systems, and Hessians of nonconvex elastic energies | Pivoted LDLᵀ, MINRES, and block preconditioners |
| Nonsymmetric | Upwind advection, asymmetric coupling, and certain friction linearizations | LU, GMRES, or BiCGStab. The GMRES restart length affects memory use and convergence |
| Rectangular least squares | Geometry fitting, inversion of measurements, and reduced-order projection | QR, SVD, or LSQR. Explicit normal equations can worsen conditioning |
| Variable preconditioning | Variable inner tolerances and adaptive multilevel corrections | Use flexible Krylov methods and time outer iterations and preconditioner applications separately |

### Sparse direct methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Factorization updates | Hecht et al. (2012) · [Updated sparse cholesky factors for corotational elastodynamics](https://doi.org/10.1145/2231816.2231821) | Update sparse Cholesky factors during corotational elasticity time stepping |
| Fixed structure | Liu et al. (2013) · [Fast simulation of mass-spring systems](https://doi.org/10.1145/2508363.2508406) | Separate spring directions from positions and reuse the global system factorization |
| Projective dynamics | Bouaziz et al. (2014) · [Projective Dynamics](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html "Projective dynamics: fusing constraint projections for fast simulation") | Prefactor the global matrix for fixed discretization, weights, and time step |
| Augmented systems | Yeung et al. (2016) · [Interactively Cutting and Constraining Vertices in Meshes Using Augmented Matrices](https://doi.org/10.1145/2856317) | Apply low-dimensional matrix corrections after cuts or new geometric constraints |
| Topology changes | Li et al. (2021) · [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | Update the solver structure to account for local changes after cutting or tearing |
| Multiscale factorization | Chen et al. (2021) · [Multiscale Cholesky preconditioning for ill-conditioned problems](https://doi.org/10.1145/3450626.3459851) | Use hierarchical Cholesky factors to precondition ill-conditioned systems |
| Mesh-based matrix ordering | Zarebavani et al. (2026) · [Fast Sparse Matrix Permutation for Mesh-Based Direct Solvers](https://doi.org/10.1145/3799902.3811189) | Use mesh connectivity to compute matrix permutations for sparse direct solvers |

| Stage | Choices and costs |
| --- | --- |
| Reordering | Compare approximate minimum degree and nested dissection by fill-in and elimination tree depth |
| Symbolic analysis | Reuse analysis when the sparsity pattern, elimination order, and pivoting strategy are fixed |
| Numerical factorization | Refactor or update locally when coefficients change and record factor storage and workspace size |
| Back substitution | Reuse factors for fixed coefficients, multiple right-hand sides, or adjoint solves |

**Researchers**  [Timothy A. Davis](people.md#p-davis-timothy)

### Krylov subspace methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| CG | Hestenes, Stiefel (1952) · [Methods of Conjugate Gradients for Solving Linear Systems](https://doi.org/10.6028/jres.049.044) | Minimize the energy norm of the error over a Krylov subspace for an SPD system |
| MINRES | Paige, Saunders (1975) · [Solution of Sparse Indefinite Systems of Linear Equations](https://doi.org/10.1137/0712047) | Use a Lanczos recurrence for symmetric indefinite systems |
| LSQR | Paige, Saunders (1982) · [LSQR: An Algorithm for Sparse Linear Equations and Sparse Least Squares](https://doi.org/10.1145/355984.355989) | Bidiagonalization requiring only products with the matrix and its transpose |
| GMRES | Saad, Schultz (1986) · [GMRES: A Generalized Minimal Residual Algorithm for Solving Nonsymmetric Linear Systems](https://doi.org/10.1137/0907058) | Arnoldi orthogonalization and residual minimization with optional periodic restarts |
| BiCGStab | van der Vorst (1992) · [Bi-CGSTAB](https://doi.org/10.1137/0913035) | Use a stabilizing polynomial to smooth BiCG residual histories |
| FGMRES | Saad (1993) · [A Flexible Inner-Outer Preconditioned GMRES Algorithm](https://doi.org/10.1137/0914028) | Store the orthogonal basis and variably preconditioned search directions separately |

**Resources**  [Shewchuk’s notes](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf) · [Saad’s textbook](https://epubs.siam.org/doi/book/10.1137/1.9780898718003) · [Linear systems notes](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html)

**Researchers**  [Yousef Saad](people.md#p-saad-yousef)

### Preconditioning and smoothing

| Method | Main operations | Cost and applicability |
| --- | --- | --- |
| Jacobi and block Jacobi | Diagonal scaling or inversion of small nodal blocks | Fine-grained parallelism with slow decay of long-wavelength errors |
| Gauss–Seidel, SSOR | Read the latest neighboring values in sequence or by color | Combine forward and backward sweeps to construct a symmetric preconditioner |
| Incomplete factorizations | IC, MIC, and ILU with fill limits or drop tolerances | Zero pivots, positive definiteness, and parallelism in triangular solves |
| Multigrid | Fine-grid smoothing, residual restriction, coarse-grid correction, and prolongation | Hierarchy construction, near-nullspace modes, and coarse-grid complexity |
| Schwarz | Local solves on overlapping or nonoverlapping subdomains | Block size, overlap width, and global coarse space |
| Deflation and low-rank corrections | Deflate a few difficult modes or add direct solves for strongly coupled blocks | Costs of subspace construction, updates, and projection |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Chebyshev | Wang (2015) · [A chebyshev semi-iterative approach for accelerating projective and position-based dynamics](https://doi.org/10.1145/2816795.2818063) | Tune fixed-point updates using estimated spectral bounds |
| Multicolor Gauss–Seidel | Fratarcangeli et al. (2016) · [Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/ "Vivace: a practical gauss-seidel method for stable soft body dynamics") | Perform local updates in parallel without write conflicts |
| Multilevel additive Schwarz | Wu et al. (2022) · [A GPU-based multilevel additive schwarz preconditioner for cloth and deformable body simulation](https://wanghmin.github.io/publication/wu-2022-gbm/) | Assemble and solve local blocks in parallel on the GPU |
| Local stiffness | Paik et al. (2026) · [A Purely Algebraic Solver for Locally Stiff Linear Systems](https://courant.nyu.edu/gcl/papers/2026-stiff-solver.pdf) | Identify ill-conditioned subspaces automatically and combine local direct factorizations with global preconditioning |

### Pressure and diffusion

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Variational pressure formulation | Batty et al. (2007) · [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Construct the pressure system from the velocity mass matrix and boundary geometry |
| Cut cells | Weber et al. (2015) · [A Cut‐Cell Geometric Multigrid Poisson Solver for Fluid Simulation](https://doi.org/10.1111/cgf.12577) | Construct geometric multigrid hierarchies for irregular boundaries |
| Viscous free-surface flow | Larionov et al. (2017) · [Variational stokes](https://doi.org/10.1145/3072959.3073628) | Treat velocity, pressure, and viscosity in a unified Stokes system |
| Viscous flow | Aanjaneya et al. (2019) · [An Efficient Geometric Multigrid Solver for Viscous Liquids](https://cs.uwaterloo.ca/~c2batty/papers/Aanjaneya2019/Aanjaneya2019.pdf) | Viscous coupling on faces and edges with geometric multilevel smoothing |
| Separating boundaries | Lai et al. (2020) · [Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions](https://doi.org/10.1111/cgf.13909) | Handle unilateral constraints as liquid separates from a solid boundary |
| Large-scale pressure solves | Shao et al. (2022) · [A Fast Unsmoothed Aggregation Algebraic Multigrid Framework](https://doi.org/10.1145/3528223.3530109 "A fast unsmoothed aggregation algebraic multigrid framework for the large-scale simulation of incompressible flow") | Build algebraic multigrid hierarchies for incompressible flow by unsmoothed aggregation |
| Open boundaries | Ni et al. (2026) · [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | Treat pressure boundary conditions on open computational domains |

**Researchers**  [Christopher Batty](people.md#p-batty-christopher)

**See also**  [Pressure projection and boundaries](fluids.md#pressure-projection-and-boundaries) · [Smoothed particle hydrodynamics](sph.md) · [Spatial discretization](models.md#grid-and-mesh-discretization)

### Saddle-point and constrained systems

| Component | Block equations |
| --- | --- |
| Primal variables | $A x+B^\mathsf{T}\lambda=f$, where $A$ may be a mass or tangent matrix |
| Constraint variables | $Bx-C\lambda=g$, where $C$ may represent compliance or stabilization |
| Elimination | For invertible $A$, $(BA^{-1}B^\mathsf{T}+C)\lambda=BA^{-1}f-g$ |
| Matrix-free application | Apply $B^\mathsf{T}$, an approximate or exact $A^{-1}$, and $B$ in sequence, then add the $C$ term |
| Rank and nullspace | Redundant joints, constant pressure modes, free rigid-body modes, and mixed finite element stability |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Articulated trees | Featherstone (2008) · [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | Articulated-body recursion and implicit elimination in the generalized mass matrix |
| Compliant constraints | Tournier et al. (2015) · [Stable constrained dynamics](https://doi.org/10.1145/2766969) | Treat rigid and compliant constraints in a unified system |
| Stiff multibody systems | Peiret et al. (2019) · [Schur Complement-based Substructuring of Stiff Multibody Systems with Contact](https://doi.org/10.1145/3355621) | Eliminate internal substructure variables while retaining interface coupling |
| Hybrid coordinates | Wang et al. (2019) · [RedMax](https://doi.org/10.1145/3306346.3322952 "RedMax: efficient & flexible approach for articulated dynamics") | Transfer motion and constraints between reduced and maximal coordinates |
| Mixed finite elements | Ruan et al. (2024) · [MiNNIE](https://doi.org/10.1145/3687758 "MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics") | Joint multigrid solve for displacement and auxiliary fields |

**See also**  [Rigid and articulated bodies](rigid.md) · [Constraint formulations](integration.md#constraint-formulations) · [Multiphysics coupling](coupling.md)

### Nonlinear and block iterations

| Method | Direction or subproblem | Control parameters |
| --- | --- | --- |
| Gradient descent and nonlinear CG | Gradient or conjugate direction | Scaling, restarts, and line search |
| Newton and inexact Newton methods | Solve $H p=-g$ or meet a prescribed relative linear residual tolerance | Descent, inner tolerance, line search, or trust region |
| Gauss–Newton, LM | Normal matrix from the least-squares Jacobian, with optional damping | Local linear fit, residuals, and regularization |
| Quasi-Newton methods and L-BFGS | Update curvature approximations using displacements and gradient differences | Curvature condition, history length, and initial scaling |
| Block descent | Minimize energy over local variables with all other blocks fixed | Partitioning, update order, and propagation across blocks |
| SQP, interior-point methods, and augmented Lagrangians | Linearized constraints, barriers, or penalties with multiplier updates | Feasibility, complementarity, and dual residuals |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Inexact Newton methods | Dembo et al. (1982) · [Inexact Newton Methods](https://doi.org/10.1137/0719025) | Control the relative error of the linear solve at each iteration |
| L-BFGS | Liu, Nocedal (1989) · [On the Limited Memory BFGS Method for Large Scale Optimization](https://doi.org/10.1007/BF01589116) | Construct limited-memory quasi-Newton directions from a short history |
| Quasi-Newton elasticity | Liu et al. (2017) · [Quasi-Newton Methods for Real-Time Simulation of Hyperelastic Materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | Approximate the Hessian with the projective dynamics matrix |
| Local stencils | Lan et al. (2023) · [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | Use local second-order directions in interior-point solves for hyperelasticity |
| VBD | Chen et al. (2024) · [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | Minimize the local incremental potential per vertex and parallelize by color |
| AVBD | Giles et al. (2025) · [Augmented Vertex Block Descent](https://graphics.cs.utah.edu/research/projects/avbd/) | Include constraint multipliers and penalty parameters in vertex updates |
| Hybrid iterations | Lan et al. (2025) · [JGS2](https://doi.org/10.1145/3731183 "JGS2: Near Second-order Converging Jacobi/Gauss-Seidel for GPU Elastodynamics") | Combine Jacobi and Gauss–Seidel updates with curvature approximations |
| Spurious stiffness | Qin et al. (2026) · [SchurVBD](https://doi.org/10.1145/3872759 "SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation") | Improve vertex descent directions with local Schur complements |
| Element blocks | Mohammadian et al. (2026) · [MeshFEM](https://doi.org/10.1145/3811386 "MeshFEM: A Block-accelerated Solver for Nonlinear Finite Elements") | Accelerate nonlinear finite element solves with block updates |

**Researchers**  [Anka He Chen](people.md#p-chen-anka) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [Miles Macklin](people.md#p-macklin-miles) · [Sofien Bouaziz](people.md#p-bouaziz-sofien) · [Fabian Löschner](people.md#p-loeschner-fabian)

**Research groups**  [Utah Graphics Lab](people.md#g-utah)

### Curvature and Newton directions

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Quasistatics | Teran et al. (2005) · [Robust Quasistatic Finite Elements and Flesh Simulation](https://graphics.cs.wisc.edu/Papers/2005/TSIF05/) | Correct directions of negative curvature in local tangent matrices |
| Material eigensystems | Smith et al. (2018) · [Stable Neo-Hookean Flesh Simulation](https://doi.org/10.1145/3180491) | Stable Neo-Hookean energy and local Hessian treatment |
| Analytic eigensystems | Smith et al. (2019) · [Analytic Eigensystems for Isotropic Distortion Energies](https://doi.org/10.1145/3241041) | Separate eigendirections and curvatures of isotropic distortion energies |
| Thin-shell bending | Wang et al. (2023) · [Stable Discrete Bending by Analytic Eigensystem and Adaptive Orthotropic Geometric Stiffness](https://doi.org/10.1145/3618372) | Stabilize discrete bending with analytic eigendecomposition and adaptive corrections |
| Eigenvalue blending | Cheng et al. (2025) · [Eigenvalue Blending for Projected Newton](https://doi.org/10.1111/cgf.70027) | Combine curvature correction rules in projected Newton methods |
| Progressive projection | Fernández‐Fernández et al. (2026) · [Progressively Projected Newton's Method](https://diglib.eg.org/items/a05f8dfd-4f78-4be0-b1d5-f63bf11cd307) | Adjust local curvature projection as the solve progresses |
| Incremental potentials | Longva et al. (2026) · [Pitfalls of Projection](https://doi.org/10.1145/3829351 "Pitfalls of Projection: A study of Newton-type solvers for incremental potentials") | Compare Hessian projection and convergence in Newton-type methods |

**Feasibility**  Step size bounds for element inversion · Continuous collision detection · Descent directions and Armijo backtracking · [Projected Newton methods](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) · [Incremental potential contact](contact.md#incremental-potential-contact-ipc)

**Researchers**  [Jorge Nocedal](people.md#p-nocedal-jorge)

### Acceleration and splitting

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| ADMM | Boyd et al. (2011) · [Distributed Optimization and Statistical Learning via the Alternating Direction Method of Multipliers](https://doi.org/10.1561/2200000016) | Alternate local and consensus solves with dual variable updates |
| Splitting for elasticity | Overby et al. (2017) · [ADMM ⊇ Projective Dynamics](https://mattoverby.net/pages/admmpd_abstract.html) | Extend the local–global framework to general hyperelastic materials and dynamic constraints |
| Fixed-point acceleration | Zhang et al. (2019) · [Accelerating ADMM for efficient simulation and optimization](https://doi.org/10.1145/3355089.3356491) | Extrapolate ADMM iterates using the residual history |
| Anderson acceleration | Ouyang et al. (2020) · [Anderson Acceleration for Nonconvex ADMM Based on Douglas-Rachford Splitting](https://doi.org/10.1111/cgf.14081) | Accelerate nonconvex ADMM in the variables of Douglas–Rachford splitting |
| Weights and rotations | Brown, Narain (2021) · [WRAPD](https://doi.org/10.1145/3450626.3459942 "WRAPD: weighted rotation-aware ADMM for parameterization and deformation") | Use weighted, rotation-aware splitting for deformation and parameterization |
| Barrier augmentation | Guo et al. (2024) · [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | Separate local contact constraint handling from the global elasticity solve |
| Domain-decomposed PD | Lu et al. (2025) · [High-performance CPU Cloth Simulation Using Domain-decomposed Projective Dynamics](https://doi.org/10.1145/3731182) | Partition cloth into subdomains and coordinate projections across interfaces |
| Multilevel quadrature | Guo et al. (2026) · [Multi-level Quadrature for Projective Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124) | Organize quadrature and global updates hierarchically in projective dynamics |

**Researchers**  [Stephen Boyd](people.md#p-boyd-stephen)

**See also**  [Projective dynamics and extensions](integration.md#projective-dynamics-and-extensions) · [Differentiable simulation](inverse.md#differentiable-simulation)

### Contact iterations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Active sets | Baraff (1994) · [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | Switch between contact and separation while enforcing nonnegative contact forces |
| Projected Gauss–Seidel | Catto (2006) · [Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf) | Apply impulses one contact at a time, clamp accumulated impulses, and warm-start the solve |
| Alternating projections | Kaufman et al. (2008) · [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | Handle normal and tangential contact separately |
| Fiber friction | Bertails-Descoubes et al. (2011) · [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | Solve Coulomb friction equations using a nonsmooth Newton method |
| Parallel rigid-body simulation | Tonge et al. (2012) · [Mass splitting for jitter-free parallel rigid body simulation](https://doi.org/10.1145/2185520.2185601) | Distribute effective mass among contacts to reduce jitter in parallel updates |
| Accelerated gradient methods | Mazhar et al. (2015) · [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | Use Nesterov acceleration in contact and friction iterations |
| Nonsmooth Newton methods | Macklin et al. (2019) · [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | Linearize the complementarity functions and deformable multibody system together |
| Thin structures | Daviet (2020) · [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | Organize frictional contact updates by node for scalability |
| Interior-point methods | Li et al. (2020) · [Incremental Potential Contact](https://doi.org/10.1145/3386569.3392425 "Incremental potential contact: intersection-and inversion-free, large-deformation dynamics") | Define a barrier on the gap and maintain feasibility throughout the iterations |
| Gauss–Newton | Huang et al. (2024) · [GIPC](https://doi.org/10.1145/3643028 "GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy") | Approximate contact curvature and solve on the GPU |
| Friction splitting | Song et al. (2026) · [A Splitting Architecture for Exact Reduced Coulomb Friction](https://www.cs.ubc.ca/research/fbf-friction/) | Solve exact Coulomb friction in reduced variables |

**See also**  [Collision and contact](contact.md) · [Collisions and time stepping](integration.md#collisions-and-time-stepping) · [Differentiating contact](inverse.md#residuals-trajectories-and-events)

### Convergence and stopping criteria

| System | Quantities to report together |
| --- | --- |
| Linear systems | Norm of the true residual $r=b-Ax$, absolute and relative thresholds, preconditioned residual, and iteration count |
| Least squares | Fit residual and $A^\mathsf{T}r$, with a rank or condition number estimate |
| Unconstrained nonlinear optimization | Scaled gradient, step size, objective change, backtracking count, and reason for termination |
| Equalities and inequalities | Primal feasibility, dual stationarity residual, and complementarity gap |
| Contact | Minimum gap, penetration, friction cone violations, stick–slip state, and constraint impulses |
| Fixed frame budget | Plot error against wall-clock time and count over-budget frames and failures |

## Reduction, adaptivity and parallel computing

### Model reduction and adaptivity

| Level | Construction | Sources of error |
| --- | --- | --- |
| Modal reduction | Solve the generalized eigenproblem $K\phi_i=\omega_i^2M\phi_i$ and remove rigid-body modes | Linearization point and frequency cutoff |
| Snapshots and POD | Apply SVD in the mass-weighted inner product to obtain $x\approx x_0+Uq$ | Training trajectories and components outside the basis span |
| Projection | Galerkin residual $U^\mathsf{T}r=0$. Petrov–Galerkin uses a separate test space | Projection, discretization, and time integration errors |
| Hyper-reduction | Approximate nonlinear forces and tangent operators with a small subset of elements or samples | Sampling error, stability, and extrapolation |
| Online adaptation | Update local bases, revert to full space, or change the mesh | Transfer error and update cost |

**Researchers**  [Ryoichi Ando](people.md#p-ando-ryoichi) · [Jernej Barbič](people.md#p-barbic-jernej) · [Jiong Chen](people.md#p-chen-jiong) · [Peter Yichen Chen](people.md#p-chen-peter) · [François Faure](people.md#p-faure-francois) · [Jin Huang](people.md#p-huang-jin) · [Doug L. James](people.md#p-james-doug) · [Takashi Kanai](people.md#p-kanai-takashi) · [John Keyser](people.md#p-keyser-john) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Rahul Narain](people.md#p-narain-rahul) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek) · [Yiying Tong](people.md#p-tong-yiying) · [Ye Zhao](people.md#p-zhao-ye)

### Bases and sampling

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Modal animation | Pentland, Williams (1989) · [Good Vibrations: Modal Dynamics for Graphics and Animation](https://www.cs.toronto.edu/~jacobson/seminar/pentland-and-williams-1989.pdf) | Represent deformation with a small set of vibration modes |
| Subspace integration | Barbič, James (2005) · [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://publications.ri.cmu.edu/real-time-subspace-integration-for-st-venant-kirchhoff-deformable-models) | Precompute internal force polynomials for St. Venant–Kirchhoff materials |
| Optimized cubature | An et al. (2008) · [Optimizing cubature for efficient integration of subspace deformations](https://graphics.stanford.edu/~djames/publication/optimizing-cubature-for-efficient-integration-of-subspace-deformations/) | Select weighted quadrature points from training samples to approximate subspace internal forces |
| Online updates | Kim, James (2009) · [Skipping steps in deformable simulation with online model reduction](https://doi.org/10.1145/1618452.1618469) | Alternate full simulation with a reduced model updated online |
| DEIM | Chaturantabut, Sorensen (2010) · [Nonlinear Model Reduction via Discrete Empirical Interpolation](https://doi.org/10.1137/090766498) | Interpolate a few nonlinear components to reconstruct the projected residual |
| Precomputation | von Tycowicz et al. (2013) · [An efficient construction of reduced deformable objects](https://doi.org/10.1145/2508363.2508392) | Accelerate the construction of reduced deformable models |
| Cloth | Hahn et al. (2014) · [Subspace clothing simulation using adaptive bases](https://doi.org/10.1145/2601097.2601160) | Adapt the subspace basis to pose and local deformation |
| Rotation and strain | Pan et al. (2015) · [Subspace dynamic simulation using rotation-strain coordinates](https://doi.org/10.1145/2816795.2818090) | Represent large rotations with nonlinear deformation coordinates |
| Local linear models | Tao et al. (2026) · [Interpolated Adaptive Linear Reduced Order Modeling for Deformation Dynamics](https://doi.org/10.1111/cgf.70371) | Interpolate adaptive reduced spaces and dynamics |
| Boundary conditions and model reduction | Liao et al. (2026) · [Boundary-aware Neural Model Reduction for PDEs](https://doi.org/10.1145/3799902.3811153) | Use boundary configurations as inputs to learn eigenbases across shapes under Dirichlet, Robin, and mixed conditions |

**Researchers**  [Karen E. Willcox](people.md#p-willcox-karen)

### Contact and nonlinear reduction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Collision queries | James, Pai (2004) · [BD-Tree](https://doi.org/10.1145/1015706.1015735 "BD-tree: output-sensitive collision detection for reduced deformable models") | Update bounding volume hierarchies using bounds on the deformation basis |
| Local detail | Harmon, Zorin (2013) · [Subspace integration with local deformations](https://doi.org/10.1145/2461912.2461922) | Superimpose local deformations on global reduced motion |
| Self-contact | Teng et al. (2014) · [Simulating articulated subspace self-contact](https://doi.org/10.1145/2601097.2601181) | Handle body self-contact in articulated subspaces |
| Local full-space simulation | Teng et al. (2015) · [Subspace condensation: full space adaptivity for subspace deformations](https://doi.org/10.1145/2766904) | Introduce full degrees of freedom through subspace condensation |
| Latent space | Fulton et al. (2019) · [Latent-space Dynamics for Reduced Deformable Simulation](https://doi.org/10.1111/cgf.13645) | Represent nonlinear deformation manifolds with autoencoders |
| Higher derivatives | Shen et al. (2021) · [High-order differentiable autoencoder for nonlinear model reduction](https://doi.org/10.1145/3450626.3459754) | Construct decoders with higher-order derivatives for nonlinear model reduction |
| Dynamic contact regions | Trusty et al. (2024) · [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | Switch integration between subspaces |
| Neural subspaces | Lyu et al. (2024) · [Accelerate Neural Subspace-Based Reduced-Order Solver of Deformable Simulation by Lipschitz Optimization](https://doi.org/10.1145/3687961) | Accelerate online solves in neural reduced-order models |
| Algebraic coarsening on the GPU | Wang et al. (2026) · [AGIPC: Adaptive In-Solve Algebraic Coarsening for GPU IPC](https://doi.org/10.1145/3799902.3811199) | Adapt coarsened regions to Green strain increments and construct reduced linear systems by affine embedding |

**See also**  [Representations and model reduction](learning.md#representations-reduction-and-rollouts) · [Elasticity and finite elements](solids.md)

### Fluid and spectral reduction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Snapshot projection | Treuille et al. (2006) · [Model reduction for real-time fluids](https://doi.org/10.1145/1141911.1141962) | Restrict flow evolution to a precomputed velocity basis |
| Laplacian eigenfields | De Witt et al. (2012) · [Fluid simulation using Laplacian eigenfunctions](https://doi.org/10.1145/2077341.2077351) | Divergence-free eigenbases and modal interactions |
| Resimulation | Kim, Delaney (2013) · [Subspace fluid re-simulation](https://doi.org/10.1145/2461912.2461987) | Rapidly recompute edits near an existing flow trajectory |
| Variational models | Liu et al. (2015) · [Model-reduced variational fluid simulation](https://doi.org/10.1145/2816795.2818130) | Construct a reduced variational fluid system |
| Spectral acceleration | Cui et al. (2018) · [Scalable laplacian eigenfluids](https://doi.org/10.1145/3197517.3201352) | Exploit sparsity in modal interactions to scale to higher resolutions |
| Local bases | Mercier, Nowrouzezahrai (2020) · [Local Bases for Model-reduced Smoke Simulations](https://doi.org/10.1111/cgf.13908) | Construct smoke velocity bases over local regions |
| Local spectra | Cui et al. (2021) · [Spiral-spectral fluid simulation](https://doi.org/10.1145/3478513.3480536) | Represent vortical motion in a spiral spectral basis |
| Viscous flow | Panuelos et al. (2023) · [PolyStokes](https://doi.org/10.1145/3592146 "PolyStokes: A Polynomial Model Reduction Method for Viscous Fluid Simulation") | Approximate Stokes flow with polynomial models in smooth regions |
| Time-varying subspaces | Chen et al. (2025) · [Fast Subspace Fluid Simulation with a Temporally-Aware Basis](https://doi.org/10.1145/3730826) | Exploit temporal correlations to update the flow basis |

### Adaptive discretization

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Hierarchical bases | Grinspun et al. (2002) · [CHARMS](https://doi.org/10.1145/566654.566578 "CHARMS: a simple framework for adaptive simulation") | Refine basis functions where needed |
| Particles | Adams et al. (2007) · [Adaptively sampled particle fluids](https://doi.org/10.1145/1276377.1276437) | Adapt particle resolution to local flow conditions |
| Volume meshes | Wicke et al. (2010) · [Dynamic local remeshing for elastoplastic simulation](https://doi.org/10.1145/1833351.1778786) | Remesh locally during elastoplastic deformation |
| Anisotropy | Narain et al. (2012) · [Adaptive anisotropic remeshing for cloth simulation](https://escholarship.org/uc/item/5s1775xd) | Adapt cloth triangles to bending, velocity, and contact |
| Continuous resolution adaptation | Winchenbach et al. (2017) · [Infinite continuous adaptivity for incompressible SPH](https://doi.org/10.1145/3072959.3073713) | Adjust SPH particle sizes and neighborhoods |
| Rigidification | Mercier-Aubin et al. (2022) · [Adaptive rigidification of elastic solids](https://doi.org/10.1145/3528223.3530124) | Temporarily merge regions undergoing nearly rigid motion |
| In-step remeshing | Ferguson et al. (2023) · [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | Adapt the contact region mesh within an elastic time step |
| Progressive dynamics | Zhang et al. (2024) · [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | Progressively refine cloth and thin shells as motion requires |
| Vertex relocation | Wen et al. (2025) · [Optimal r-Adaptive In-Timestep Remeshing for Elastodynamics](https://doi.org/10.1145/3731204) | Optimize vertex positions within a time step at fixed connectivity |

**See also**  [Mesh generation](models.md#mesh-generation-and-discrete-geometry) · [Material point method](mpm.md) · [Cloth and thin structures](cloth.md)

### Multilevel solvers and domain decomposition

| Process | Object | Main choices |
| --- | --- | --- |
| Restriction and prolongation | $r_c=R(b-Ax)$, $x\leftarrow x+Pe_c$ | Geometric interpolation, aggregate bases, and near-nullspace fitting |
| Coarse operator | Galerkin product $A_c=RAP$ or rediscretization on the coarse level | Sparsity, coefficient jumps, and boundary consistency |
| Cycles | V-cycles, W-cycles, and full multigrid | Pre- and post-smoothing, recursion count, and coarse solver |
| Domain decomposition | Local subdomains, interfaces, and a global coarse problem | Synchronization, overlap width, and Schur complement or Schwarz methods |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Large-domain flows | Golas et al. (2012) · [Large-scale fluid simulation using velocity-vorticity domain decomposition](https://doi.org/10.1145/2366145.2366167) | Organize subdomains using velocity and vorticity |
| Heterogeneous platforms | Liu et al. (2016) · [A scalable schur-complement fluids solver for heterogeneous compute platforms](https://doi.org/10.1145/2980179.2982430) | Distribute the fluid solve between subdomain interiors and interfaces |
| Parallel fluid simulation | Chu et al. (2017) · [A Schur Complement Preconditioner for Scalable Parallel Fluid Simulation](https://doi.org/10.1145/3092818) | Precondition the interface Schur complement |
| Heterogeneous corrections | Guo et al. (2026) · [Heterogeneous Subspace Corrections for GPU Deformable Multibody Dynamics](https://wanghmin.github.io/publication/guo-2026-hsc/) | Combine corrections from different subspaces for GPU multibody dynamics |

**Researchers**  [Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan) · [Huamin Wang](people.md#p-wang-huamin) · [Xinxin Zhang](people.md#p-zhang-xinxin) · [Denis Zorin](people.md#p-zorin-denis)

### Geometric and algebraic multigrid

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Elastic solids | Zhu et al. (2010) · [An efficient multigrid method for the simulation of high-resolution elastic solids](https://doi.org/10.1145/1731047.1731054) | Construct multigrid hierarchies for high-resolution elasticity |
| Cloth constraints | Jeon et al. (2013) · [Constrainable Multigrid for Cloth](https://doi.org/10.1111/cgf.12209) | Maintain cloth constraints across grid levels |
| Smoothed aggregation | Tamstorf et al. (2015) · [Smoothed aggregation multigrid for cloth simulation](https://doi.org/10.1145/2816795.2818081) | Construct coarse spaces for cloth through aggregation and smoothing of the prolongation operator |
| Nonlinear cloth simulation | Wang et al. (2018) · [Parallel Multigrid for Nonlinear Cloth Simulation](https://doi.org/10.1111/cgf.13554) | Apply nonlinear corrections in parallel across a cloth hierarchy |
| Galerkin | Xian et al. (2019) · [A scalable galerkin multigrid method for real-time simulation of deformable objects](https://doi.org/10.1145/3355089.3356486) | Construct a Galerkin hierarchy for real-time simulation |
| Surfaces | Liu et al. (2021) · [Surface multigrid via intrinsic prolongation](https://doi.org/10.1145/3450626.3459768) | Prolong solutions on surfaces using intrinsic geometry |
| Unstructured meshes | Lu et al. (2025) · [Fast Galerkin Multigrid Method for Unstructured Meshes](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-Fast-Galerkin.pdf) | Accelerate the construction of coarse Galerkin operators |

**Resources**  [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505) · [Domain decomposition](https://doi.org/10.1007/b137868)

**Researchers**  [Jinchao Xu](people.md#p-xu-jinchao)

### Computer architecture

| Computational kernel | Parallelism and memory access | Performance measurements |
| --- | --- | --- |
| Sparse matrix multiplication | CSR, block CSR, structured stencils, or matrix-free operators | Effective bandwidth, indexing overhead, and block utilization |
| Element forces and tangent matrices | Compute in parallel over elements and scatter-add, or gather contributions per node | Atomic contention, coloring, register use, and recomputation |
| Particle–grid transfers | Spatial sorting, neighborhood tiling, and local reductions | Active grid nodes, fraction of empty blocks, and distribution of particle workloads |
| Iterative solves | Dot-product reductions, sparse triangular solves, and synchronization between levels | Synchronization count, kernel launches, communication, and coarse-level bottlenecks |
| Multiple devices | Exchange subdomain boundary data, repartition, and overlap communication with computation | Strong scaling fixes total problem size. Weak scaling fixes problem size per device |

**Researchers**  [Anka He Chen](people.md#p-chen-anka) · [Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Erwin Coumans](people.md#p-coumans-erwin) · [Ming Gao](people.md#p-gao-ming) · [Takahiro Harada](people.md#p-harada-takahiro) · [Xiaowei He](people.md#p-he-xiaowei) · [Yuanming Hu](people.md#p-hu-yuanming) · [Andreas Kolb](people.md#p-kolb-andreas) · [Lei Lan](people.md#p-lan-lei) · [Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [Min Tang](people.md#p-tang-min)

### Matrix-free operators and partial assembly

| Implementation | Stored quantities | One operator application |
| --- | --- | --- |
| Full assembly | Global sparse matrix and row and column indices | Sparse matrix–vector multiplication with direct access to nonzero coefficients |
| Element assembly | Element matrices and local-to-global index maps | Gather nodal data, multiply by dense element matrices, and scatter-add the results |
| Partial assembly | Geometry, materials, and weights at quadrature points and shape functions on the reference element | Interpolate within elements, evaluate at quadrature points, apply transposed interpolation, and accumulate |
| Matrix-free Newton–Krylov | Residual routine, current state, and material constants | Compute Jacobian–vector products via directional derivatives or automatic differentiation, or approximate them by residual difference quotients |
| Tensor-product sum factorization | One-dimensional basis and derivative tables along each coordinate axis | Contract one axis at a time to avoid forming dense high-order element operators |
| Hybrid preconditioning | High-order matrix-free action and a low-order assembled matrix | Solve the low-order subproblem or apply a multilevel approximate inverse |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Element operators | Kronbichler, Kormann (2012) · [A Generic Interface for Parallel Cell-Based Finite Element Operator Application](https://doi.org/10.1016/j.compfluid.2012.04.012) | Process element batches in parallel using vectorization and tensor-product structure |
| High-order finite elements | Brown et al. (2021) · [LibCEED: Fast Algebra for High-Order Element-Based Discretizations](https://doi.org/10.21105/joss.02945) | Compose degree-of-freedom restriction, basis transformations, and quadrature-point functions into backend-independent operators |
| High-order GPU discretizations | Abdelfattah et al. (2021) · [GPU Algorithms for Efficient Exascale Discretizations](https://doi.org/10.1016/j.parco.2021.102841) | Compare tensor-product evaluation, partial assembly, and memory access on accelerators |

**See also**  [Volumetric discretization](models.md#volume-discretization-and-locking) · [Differentiation and adjoints](inverse.md#derivative-quantities) · [Learned iterative solvers](learning.md#learned-iterative-solvers)

### Multicore processors, vectorization and GPUs

| Technique | Implementation | Bottlenecks and comparisons |
| --- | --- | --- |
| Multicore CPUs | Distribute elements or spatial blocks among threads, reduce thread-local buffers, and favor local memory within partitions | Thread load imbalance, cache misses, false sharing, and cross-node NUMA traffic |
| SIMD | Group the same component across like elements or particles and process vector-width batches | Structure-of-arrays versus array-of-structures layouts, alignment, noncontiguous access, and tail utilization |
| Conflict graph coloring | Connect constraints or elements that write to shared degrees of freedom. Process each color in parallel and different colors in sequence | Number of colors, work per color, and recoloring cost after contact changes |
| CUDA thread mapping | Assign threads to particles, elements, or nodes, use warp-level reductions, and cache neighborhood data within blocks | Coalescing, branch divergence, register pressure, shared memory, and occupancy |
| Particle scatter | Sort particles by grid block and accumulate in shared memory before writing to the global grid | Atomic contention, redundant work at block boundaries, and floating-point reduction order |
| Linear solves | Fuse vector updates, dot products, and residual evaluation. Overlap boundary exchanges with interior computation | Synchronization latency, global reduction count, data transfer time, and computation time |
| Mixed precision | Compute approximate corrections in low precision and recompute residuals in high precision for iterative refinement | Condition number, attainable accuracy, stagnation, and fallback to higher precision |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Constraint graphs | Fratarcangeli, Pellacini (2015) · [Scalable Partitioning for Parallel Position Based Dynamics](https://doi.org/10.1111/cgf.12570) | Partition position constraints for parallel processing |
| Relational data | Bernstein et al. (2016) · [Ebb](https://doi.org/10.1145/2892632 "Ebb: A DSL for Physical Simulation on CPUs and GPUs") | Represent physical relations and field operations uniformly across CPUs and GPUs |
| Graphs and tensors | Kjolstad et al. (2016) · [Simit](https://doi.org/10.1145/2866569 "Simit: A Language for Physical Simulation") | Compile topological adjacency and local tensor operations into physics simulation programs |
| Simplicial finite elements | Mueller‐Roemer, Stork (2018) · [GPU-based Polynomial Finite Element Matrix Assembly for Simplex Meshes](https://doi.org/10.1111/cgf.13581) | Organize polynomial finite element matrix assembly on the GPU |
| Parallel iterations | Cetinaslan (2019) · [Position-Based Simulation of Elastic Models on the GPU with Energy Aware Gauss-Seidel Algorithm](https://doi.org/10.1111/cgf.13759) | Use energy-aware Gauss–Seidel updates for elastic models on the GPU |
| High-resolution cloth | Wang (2021) · [GPU-based simulation of cloth wrinkles at submillimeter levels](https://doi.org/10.1145/3450626.3459787) | Simulate submillimeter garment wrinkles on the GPU |
| Cloth contact on the GPU | Lan et al. (2024) · [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://doi.org/10.1145/3687760) | Combine non-distance barriers with subspace reuse to reduce contact solve costs |

### Sparse storage and assembly

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| GPU iterations | Bolz et al. (2003) · [Sparse matrix solvers on the GPU: conjugate gradients and multigrid](https://doi.org/10.1145/882262.882364) | Implement conjugate gradients and multigrid on graphics hardware |
| Sparse systems on the GPU | Weber et al. (2012) · [Efficient GPU Data Structures and Methods to Solve Sparse Linear Systems in Dynamics Applications](https://doi.org/10.1111/j.1467-8659.2012.03227.x) | Organize data and solver kernels around the sparsity pattern |
| Sparse voxels | Museth (2013) · [VDB](https://ken.museth.org/Publications_files/Museth_TOG13.pdf "VDB: High-resolution sparse volumes with dynamic topology") | Tree-based indexing and dynamic topology |
| Paged grids | Setaluri et al. (2014) · [SPGrid](https://graphics.cs.wisc.edu/Papers/2014/SABS14/ "SPGrid: a sparse paged grid structure applied to adaptive smoke simulation") | Use virtual addresses to organize sparse regular grids |
| Contact assembly | Tang et al. (2016) · [CAMA](https://wanghmin.github.io/publication/tang-2016-cam/ "CAMA: Contact-Aware Matrix Assembly with Unified Collision Handling for GPU-based Cloth Simulation") | Matrix assembly for dynamic contact and GPU collision handling |
| Sparse computation languages | Hu et al. (2019) · [Taichi](https://doi.org/10.1145/3355089.3356506 "Taichi: a language for high-performance computation on spatially sparse data structures") | Separate spatial data structures from simulation kernels |
| Particle neighborhoods | Winchenbach, Kolb (2020) · [Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics](https://doi.org/10.1111/cgf.14090) | Organize SPH neighborhoods and memory by scale |
| Quantization | Hu et al. (2021) · [QuanTaichi](https://doi.org/10.1145/3450626.3459671 "QuanTaichi: a compiler for quantized simulations") | Compress simulation state using custom data types |
| Mesh compilation | Yu et al. (2022) · [MeshTaichi](https://doi.org/10.1145/3550454.3555430 "MeshTaichi: A Compiler for Efficient Mesh-Based Operations") | Schedule adjacency access and parallel kernels by mesh partition |
| Symbolic computation | Fernández-Fernández et al. (2025) · [SymX](https://vci.rwth-aachen.de/publication/0596/ "SymX: Energy-based Simulation from Symbolic Expressions") | Generate gradient and Hessian evaluations from energy expressions |
| Dynamic voxels | Sifakis et al. (2026) · [Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/) | Update NanoVDB on the GPU and process data voxel by voxel |
| Machine learning operators | Lee, Sifakis (2026) · [Machine Learning Operator Lexicon for Partial Differential Equation Solvers on Irregular and Sparse Domains](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/) | Express PDE solvers on irregular and sparse domains using machine learning primitives |
| Compiling contact energies | Tang et al. (2026) · [YASPS: A Symbolic Framework for Extensible, High-Performance IPC Simulation](https://doi.org/10.1145/3811327) | Generate derivatives and evaluation code for contact terms from symbolic energy definitions |

### Parallelism and load balancing

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Streaming computation | Tang et al. (2013) · [A GPU-based Streaming Algorithm for High-Resolution Cloth Simulation](https://doi.org/10.1111/cgf.12208) | Decompose high-resolution cloth simulation into GPU data streams |
| Time parallelism | Liang, Lin (2018) · [Time-Domain Parallelization for Accelerating Cloth Simulation](https://doi.org/10.1111/cgf.13509) | Process cloth updates for different time intervals in parallel |
| Material points | Gao et al. (2018) · [GPU Optimization of Material Point Methods](https://mingg13.github.io/papers/2018_GPU_MPM.pdf) | Optimize blocking and reduce write conflicts during particle–grid transfers |
| Distributed Eulerian grids | Mashayekhi et al. (2018) · [Automatically Distributing Eulerian and Hybrid Fluid Simulations in the Cloud](https://doi.org/10.1145/3173551) | Automatically partition fluid simulation tasks and coordinate data exchange between regions |
| Sparse fluid simulation | Shah et al. (2018) · [Distributing and Load Balancing Sparse Fluid Simulations](https://doi.org/10.1111/cgf.13510) | Dynamically distribute work over the active domain |
| Multi-GPU material point methods | Wang et al. (2020) · [A massively parallel and scalable multi-GPU material point method](https://doi.org/10.1145/3386569.3392442) | Distribute particles and a sparse background grid across devices |
| Multi-GPU cloth simulation | Li et al. (2020) · [P-Cloth](https://doi.org/10.1145/3414685.3417763 "P-cloth: interactive complex cloth simulation on multi-GPU systems using dynamic matrix assembly and pipelined implicit integrators") | Dynamically partition cloth simulation and collision tasks |
| Dynamic sparse domains | Wretborn et al. (2026) · [A practical partitioner for distributed simulations on sparse dynamic domains using optimal transport](https://doi.org/10.1145/3787521) | Construct spatial partitions for distributed simulation using optimal transport |
| Distributed affine body dynamics | Liu et al. (2026) · [Distributed Affine Body Dynamics with Adaptive Consensus](https://doi.org/10.1145/3799902.3811106) | Simulate affine bodies by partition and coordinate states across partitions with adaptive consensus constraints |

**Researchers**  [Martin Berzins](people.md#p-berzins-martin)

**See also**  [Hybrid solvers](learning.md#hybrid-solvers) · [Sparse fluid simulation](fluids.md#adaptive-and-parallel-computation) · [Linear algebra and parallel tools](software.md#linear-algebra-and-parallel-tools)

## References and experiments

### Books and surveys

| Area | Resources |
| --- | --- |
| Direct methods | Davis et al. · [A Survey of Direct Methods for Sparse Linear Systems](https://doi.org/10.1017/S0962492916000076) |
| Iterative methods and preconditioning | Saad · [Iterative Methods for Sparse Linear Systems](https://epubs.siam.org/doi/book/10.1137/1.9780898718003) · Benzi · [Preconditioning Techniques for Large Linear Systems: A Survey](https://doi.org/10.1006/jcph.2002.7176) |
| Saddle points and contact | Benzi et al. · [Numerical Solution of Saddle Point Problems](https://doi.org/10.1017/S0962492904000212) · Erleben · [Numerical Methods for Linear Complementarity Problems in Physics-Based Animation](https://doi.org/10.1007/978-3-031-79564-0) |
| Multigrid | [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505) · Xu, Zikatanov · [Algebraic Multigrid Methods](https://doi.org/10.1017/S0962492917000083) |
| Optimization | Nocedal, Wright · [Numerical Optimization](https://doi.org/10.1007/978-0-387-40065-5) · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) |
| Model reduction | Benner et al. · [A Survey of Projection-Based Model Reduction Methods for Parametric Dynamical Systems](https://doi.org/10.1137/130932715) · [Barbič’s notes](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) |

### Courses and notes

| Area | Resources |
| --- | --- |
| Linear systems | [An Introduction to the Conjugate Gradient Method Without the Agonizing Pain](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf) · [Linear systems notes](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html) |
| Solvers for graphics | [Parallel Iterative Solvers](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) · [Contact and friction course](https://siggraphcontact.github.io/) · [Model reduction for elasticity](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) |
| Parallel computing | [GAMES401](https://games-cn.org/games401/) · [Real-time cloth simulation on the GPU](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) |

### Implementations and tools

| Area | Implementation |
| --- | --- |
| Sparse linear algebra | [Eigen](https://libeigen.gitlab.io/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) · [PARDISO](https://www.pardiso-project.org/) · [SuperLU](https://portal.nersc.gov/project/sparse/superlu/) |
| Iterative and multilevel methods | [PETSc](https://petsc.org/) · [hypre](https://hypre.readthedocs.io/) · [AMGCL](https://github.com/ddemidov/amgcl) · [AmgX](https://github.com/NVIDIA/AMGX) · [Bridson’s PCG solver](https://www.cs.ubc.ca/~rbridson/fluidsimulation/pcgsolver.tar.gz) |
| Optimization and contact | [Ipopt](https://github.com/coin-or/Ipopt) · [Ceres](https://ceres-solver.org/) · [num4lcp](https://github.com/erleben/num4lcp) · [SymX](https://github.com/InteractiveComputerGraphics/SymX) |
| Model reduction and discretization of physical systems | [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [libROM](https://github.com/LLNL/libROM) · [MFEM](https://mfem.org/) |
| Parallel computing and sparse voxels | [Taichi](https://www.taichi-lang.org/) · [Warp](https://nvidia.github.io/warp/) · [Kokkos](https://github.com/kokkos/kokkos) · [OpenVDB](https://www.openvdb.org/) |
| Operators and parallel backends | [libCEED](https://github.com/CEED/libCEED) · [deal.II](https://www.dealii.org/) · [OpenMP](https://www.openmp.org/) · [CUDA C++](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [cuSPARSE](https://docs.nvidia.com/cuda/cusparse/) |

### Data and benchmarks

| Benchmark | Scene | Metrics |
| --- | --- | --- |
| [SuiteSparse Matrix Collection](https://sparse.tamu.edu/) | Matrices with different dimensions, symmetries, and sparsity patterns | Residual, fill-in, iteration count, and peak memory |
| [HPCG](https://www.hpcg-benchmark.org/) | Sparse multiplication, preconditioned conjugate gradients, and global reductions | Parallel efficiency, bandwidth, and synchronization cost |
| [IPC](https://github.com/ipc-sim/IPC) · [Elastic body examples](https://github.com/phys-sim-book/solid-sim-tutorial) | Large deformation, changing contact sets, and a wide range of stiffnesses | Outer iterations, line searches, contact time, and feasibility |
| [Fluid data](fluids.md#data-and-benchmarks) · [Material points](https://github.com/yuanming-hu/taichi_mpm) | Dynamic active domains, particle transfers, and pressure solves | Cost per unit of simulated time at fixed error and fractions of time spent partitioning and communicating |
| [Model reduction examples](https://viterbi-web.usc.edu/~jbarbic/vega/) | Unseen loads, collisions, and local deformations | Projection error, trajectory error, offline cost, and online speedup |

[Problem index](#problem-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Books and surveys](literature.md) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
