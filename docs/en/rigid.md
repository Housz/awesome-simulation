# Rigid body and multibody dynamics

[中文](../rigid.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Books and surveys](#books-and-surveys) · [Courses and implementations](#courses-and-implementations) · [Engine comparisons](#engine-comparisons) · [Researchers and groups](people.md)

[Models and algorithms](#models-and-algorithms) · [Multibody representations](#multibody-representations) · [Articulated dynamics and contact solvers](#articulated-dynamics-and-contact-solvers) · [Approximating rigidity and coupling](#approximating-rigidity-and-coupling) · [Motion editing and differentiable dynamics](#motion-editing-and-differentiable-dynamics) · [Benchmark scenes and computational cost](#benchmark-scenes-and-computational-cost) · [Rigid body surveys and implementations](#rigid-body-surveys-and-implementations)

## Problem index

| Systems and tasks | Methods |
| --- | --- |
| Free motion, mass properties, and orientation updates | [Mass, inertia and rotation](#mass-inertia-and-rotation) · [Rotation and integration](#rotation-and-integration) · [Geometric integration and orientation constraints](#geometric-integration-and-orientation-constraints) |
| Kinematic chains, closed loops, and mechanisms | [Coordinates and joints](#coordinates-and-joints) · [Forward and inverse dynamics](#forward-and-inverse-dynamics) · [Closed loops, joints and actuation](#closed-loops-joints-and-actuation) |
| Collisions, friction, stacking, and real-time iteration | [Impact and restitution](#impact-and-restitution) · [Contact forces and complementarity time stepping](#contact-forces-and-complementarity-time-stepping) · [Stacking and iterative solvers](#stacking-and-iterative-solvers) |
| Nonpenetration, quasi-rigid bodies, and fluid–structure interaction | [Rotational trajectories and nonpenetration](#rotational-trajectories-and-nonpenetration) · [Affine bodies and local deformation](#affine-bodies-and-local-deformation) · [Fluids, fields and fracture](#fluids-fields-and-fracture) |
| Target trajectories, parameter optimization, and inference | [Trajectory editing and inverse search](#trajectory-editing-and-inverse-search) · [Derivatives of dynamics](#derivatives-of-dynamics) |
| Conservation, constraints, experiments, and performance | [Multibody libraries and engines](#multibody-libraries-and-engines) · [Engine comparisons](#engine-comparisons) · [Conservation and cost](#conservation-and-cost) |
| References, courses, and software | [Books and surveys](#books-and-surveys) · [Courses and implementations](#courses-and-implementations) |

## Models and algorithms

### Mass, inertia and rotation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Center of mass and principal axes | Baraff (1997) · [Rigid Body Dynamics](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | Translation of the center of mass, rotation about it, body-frame inertia, and world-frame angular momentum |
| Polyhedral integration | Mirtich (1996) · [Fast and Accurate Computation of Polyhedral Mass Properties](https://doi.org/10.1080/10867651.1996.10487458) | Integrate over a closed polyhedral boundary to compute volume, center of mass, and inertia tensor |
| Inertia design | Bächer et al. (2014) · [Spin-it: optimizing moment of inertia for spinnable objects](https://doi.org/10.1145/2601097.2601157) | Optimize the internal mass distribution and spin axis while preserving the exterior shape |
| Stable support | Baktash et al. (2025) · [Putting Rigid Bodies to Rest](https://doi.org/10.1145/3731203) | Equilibrium orientations of convex bodies, supporting faces, and basins of attraction for resting poses |
| Reconstructing static equilibrium | Ma et al. (2026) · [REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image](https://arxiv.org/abs/2605.30338) | Reconstruct a 3D arrangement of objects in stable contact from a single image |

**Researchers**  [Moritz Bächer](people.md#p-baecher-moritz) · [Brian Mirtich](people.md#p-mirtich-brian)

### Rotation and integration

| State variable | Evolution and discretization | Errors to track separately |
| --- | --- | --- |
| Center of mass and linear momentum | The net external force changes linear momentum. Divide momentum by mass to recover velocity | Force integration, impulse timing, and center-of-mass offset |
| Orientation and angular momentum | The world-frame inertia tensor rotates with the body. Recover angular velocity from the current inertia tensor and angular momentum | Track quaternion norm, rotation orthogonality, angular momentum, and kinetic energy separately |
| Points on a rigid body | Point velocity equals the center-of-mass velocity plus the cross product of angular velocity and the moment arm | Local and world coordinates and the reference point for torques |
| Pose increments | Apply world-frame increments by left multiplication or body-frame increments by right multiplication | Order of finite rotations and branch choices for rotation vectors at large angles |

### Geometric integration and orientation constraints

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Discrete free top | Moser, Veselov (1991) · [Discrete Versions of Some Classical Integrable Systems and Factorization of Matrix Polynomials](https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-139/issue-2/Discrete-versions-of-some-classical-integrable-systems-and-factorization-of/cmp/1104203302.pdf) | Discrete rigid-body equations on the rotation group |
| Lie group variational integration | Lee et al. (2007) · [Lie Group Variational Integrators for the Full Body Problem](https://www.sciencedirect.com/science/article/pii/S0045782507000758) | Discrete action and coupled updates of rigid-body translation and rotation |
| Quaternion constraints | Maloisel et al. (2025) · [A Versatile Quaternion-Based Constrained Rigid Body Dynamics](https://doi.org/10.1145/3730872) | Represent rotations with quaternions and solve for poses and joint constraints together |
| Higher-dimensional rotations | ten Bosch (2020) · [N-Dimensional Rigid Body Dynamics](https://doi.org/10.1145/3386569.3392483) | Represent angular velocity with a skew-symmetric matrix and generalize the inertia operator |

**Researchers**  [Jan Bender](people.md#p-bender-jan) · [Kenny Erleben](people.md#p-erleben-kenny) · [Takahiro Harada](people.md#p-harada-takahiro) · [Ben Jones](people.md#p-jones-ben) · [Young J. Kim](people.md#p-kim-young) · [Zoran Popović](people.md#p-popovic-zoran) · [Tamar Shinar](people.md#p-shinar-tamar) · [Kui Wu](people.md#p-wu-kui)

**See also**  [Time integration and stability](integration.md#time-integration-and-stability) · [Physical models and geometric representations](models.md#physical-models-and-geometric-representations)

## Multibody representations

### Coordinates and joints

| Representation | Independent variables | Joints and contacts |
| --- | --- | --- |
| Maximal coordinates | Independent translation and rotation for each body | A hinge constrains all three relative translations and two rotations. Limits, motors, and friction can be added |
| Reduced coordinates | A fixed or floating base and independent joint coordinates | Kinematics enforces tree joints. Restore loop closure constraints after cutting closed chains |
| Hybrid representation | Separate blocks for reduced-coordinate trees and independent rigid bodies | Constraint Jacobians connect blocks through intertree joints, additional contacts, and coupling terms |
| Affine approximation | Three translation components and nine entries of a linear transformation | Enforce rigidity through orthogonality constraints or approximate it with an energy. Monitor shear, scale, and inversion separately |

### Forward and inverse dynamics

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Inverse dynamics (RNEA) | Luh et al. (1980) · [On-Line Computational Scheme for Mechanical Manipulators](https://doi.org/10.1115/1.3149599) | Propagate velocities and accelerations toward the leaves and accumulate forces and torques toward the root |
| Composite rigid body algorithm (CRBA) | Walker, Orin (1982) · [Efficient Dynamic Computer Simulation of Robotic Mechanisms](https://doi.org/10.1115/1.3139699) | Combine subtree inertias to assemble the generalized mass matrix, then solve for accelerations under prescribed forces |
| Articulated body algorithm (ABA) | Featherstone (1983) · [The Calculation of Robot Dynamics Using Articulated-Body Inertias](https://doi.org/10.1177/027836498300200102) | Eliminate joint accelerations from leaves to root and recover them in an outward pass |
| Character dynamics | Armstrong, Green (1985) · [The dynamics of articulated rigid bodies for purposes of animation](https://doi.org/10.1007/bf02021812) | Recursive dynamics on joint trees and animation control |
| Divide-and-conquer recursion | Featherstone (1999) · [A Divide-and-Conquer Articulated-Body Algorithm for Parallel O(log(n)) Calculation of Rigid-Body Dynamics. Part 1](https://doi.org/10.1177/02783649922066619) | Pairwise assembly and disassembly shorten the dependency chain for parallel execution |
| Adaptive articulation | Redon et al. (2005) · [Adaptive dynamics of articulated bodies](https://doi.org/10.1145/1073204.1073294) | Select active subtrees for recursion according to their influence on motion |

**Researchers**  [Scott L. Delp](people.md#p-delp-scott)

### Closed loops, joints and actuation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Drift correction | Baumgarte (1972) · [Stabilization of constraints and integrals of motion in dynamical systems](https://doi.org/10.1016/0045-7825%2872%2990018-7) | Feed position and velocity residuals back into acceleration-level constraints |
| Acyclic equality constraints | Baraff (1996) · [Linear-Time Dynamics Using Lagrange Multipliers](https://publications.ri.cmu.edu/linear-time-dynamics-using-lagrange-multipliers) | Eliminate multipliers using the acyclic joint graph and handle loop closure separately |
| Spline joints | Lee, Terzopoulos (2008) · [Spline joints for multibody dynamics](https://doi.org/10.1145/1360612.1360621) | Parameterize coupled translation and rotation along a curve |
| Geometric stiffness | Tournier et al. (2015) · [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | Retain the stiffness terms due to changes in constraint directions under tension |
| Hybrid coordinates | Wang et al. (2019) · [RedMax: efficient & flexible approach for articulated dynamics](https://doi.org/10.1145/3306346.3322952) | Assemble forces and derivatives in maximal coordinates, then map them to reduced coordinates for the solve |
| Stiff substructures | Peiret et al. (2019) · [Schur Complement-based Substructuring of Stiff Multibody Systems with Contact](https://doi.org/10.1145/3355621) | Partition the system by substructure and couple the blocks through a Schur complement |
| Implicit contact | Pan, Hauser (2020) · [Implicit Integration for Articulated Bodies with Contact via the Nonconvex Maximal Dissipation Principle](https://arxiv.org/abs/2010.14691) | Couple backward integration with nonlinear dynamics and maximum dissipation conditions |

**Researchers**  [Roy Featherstone](people.md#p-featherstone-roy) · [Zherong Pan](people.md#p-pan-zherong) · [Russ Tedrake](people.md#p-tedrake-russ)

**Research groups**  [MIT Robot Locomotion Group](people.md#g-mit-rlg)

**See also**  [Character dynamics and control](characters.md#dynamics-and-control) · [Constraints, projection and optimization](integration.md#constraints-projection-and-optimization)

## Articulated dynamics and contact solvers

### Impact and restitution

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Events and impulses | Mirtich (1996) · [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | Schedule impulses at collision times and approximate sustained contact |
| Impulse space | Chatterjee, Ruina (1998) · [A New Algebraic Rigid-Body Collision Law Based on Impulse Space Considerations](https://doi.org/10.1115/1.2791938) | Express admissible impacts and energy bounds in impulse space |
| Restitution maps | Wang et al. (2017) · [Bounce maps: an improved restitution model for real-time rigid-body impact](https://doi.org/10.1145/3072959.3073634) | Model rigid-body rebound as a mapping from incoming to outgoing states |
| Simultaneous impacts | Vouga et al. (2017) · [All's well that ends well: guaranteed resolution of simultaneous rigid body impact](https://doi.org/10.1145/3072959.3073689) | Termination of multibody impact iterations and final separation velocities |

### Contact forces and complementarity time stepping

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Resting contact | Baraff (1989) · [Analytical Methods for Dynamic Simulation of Non-Penetrating Rigid Bodies](https://publications.ri.cmu.edu/analytical-methods-for-dynamic-simulation-of-non-penetrating-rigid-bodies) | Compute contact forces from acceleration-level nonpenetration conditions |
| Solvability with friction | Baraff (1991) · [Coping with Friction for Non-penetrating Rigid Body Simulation](https://www.cs.cmu.edu/~baraff/papers/sig91.pdf) | Existence and selection of contact force solutions under Coulomb friction |
| Pivoting | Baraff (1994) · [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | Switch between contact and separation sets to update constraint forces |
| Friction cone discretization | Anitescu, Potra (1997) · [Formulating Dynamic Multi-Rigid-Body Contact Problems with Friction as Solvable Linear Complementarity Problems](https://doi.org/10.1023/a:1008292328909) | Polyhedral friction cones and linear complementarity problems |
| Implicit time stepping | Stewart, Trinkle (2000) · [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | Accumulate impulses over a time step to account for both impacts and sustained contact |
| Convex contact models | Todorov (2014) · [Convex and Analytically-Invertible Dynamics with Contacts and Constraints](https://homes.cs.washington.edu/~todorov/papers/TodorovICRA14.pdf) | A compliant contact model shared by forward and inverse dynamics |

**Researchers**  [David E. Stewart](people.md#p-stewart-david) · [Emanuel Todorov](people.md#p-todorov-emanuel)

### Stacking and iterative solvers

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Shock propagation | Guendelman et al. (2003) · [Nonconvex rigid bodies with stacking](https://www-graphics.stanford.edu/papers/rigid_bodies-sig03/) | Distance field sampling, collision handling, and layered stacking for nonconvex bodies |
| Projected Gauss–Seidel (PGS) | [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | Update velocities one row at a time and project multipliers onto their current admissible intervals |
| Sequential impulses | Catto (2005) · [Iterative Dynamics with Temporal Coherence](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf) | Iterate over constraint rows, clamp accumulated impulses, and warm-start across frames |
| Friction projection | Kaufman et al. (2005) · [Fast frictional dynamics for rigid bodies](https://doi.org/10.1145/1073204.1073295) | Contact impulses and friction-limited tangential motion |
| Velocity-level shock propagation | Erleben (2007) · [Velocity-based shock propagation for multibody dynamics animation](https://doi.org/10.1145/1243980.1243986) | Propagate velocity constraints along the support graph to handle large stacks |
| Alternating projections | Kaufman et al. (2008) · [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | Alternate updates of the feasible sets for normal contact and tangential friction |
| Parallel mass splitting | Tonge et al. (2012) · [Mass splitting for jitter-free parallel rigid body simulation](https://doi.org/10.1145/2185520.2185601) | Split mass among concurrent contacts to correct impulses computed in parallel |
| Accelerated first-order methods | Mazhar et al. (2015) · [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | Nesterov acceleration for frictional contact optimization |
| Nonsmooth Newton methods | Macklin et al. (2019) · [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | Unify joint, contact, and friction residuals with complementarity functions |
| Position-based rigid bodies | Müller et al. (2020) · [Detailed Rigid Body Simulation with Extended Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | Handle compliance, limits, and collisions in position and orientation updates |
| Adaptive merging | Coevoet et al. (2020) · [Adaptive merging for rigid body simulation](https://doi.org/10.1145/3386569.3392417) | Merge bodies with little relative motion and split them as interactions change |

**Researchers**  [Sheldon Andrews](people.md#p-andrews-sheldon) · [David Baraff](people.md#p-baraff-david) · [Erin Catto](people.md#p-catto-erin) · [Erwin Coumans](people.md#p-coumans-erwin) · [Jeff Trinkle](people.md#p-trinkle-jeff) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

**See also**  [Geometric queries](contact.md#geometric-queries) · [Response models](contact.md#response-models) · [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization)

## Approximating rigidity and coupling

### Rotational trajectories and nonpenetration

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Rigid-body CCD | Redon et al. (2002) · [Fast Continuous Collision Detection between Rigid Bodies](https://doi.org/10.1111/1467-8659.t01-1-00587) | Rigid motion interpolation and time of first contact |
| Articulated trajectories | Zhang et al. (2007) · [Continuous collision detection for articulated models using Taylor models and temporal culling](https://doi.org/10.1145/1276377.1276396) | Bound spatial trajectories under joint motion with Taylor models |
| Rigid IPC | Ferguson et al. (2021) · [Intersection-free rigid body dynamics](https://ipc-sim.github.io/rigid-ipc/) | Conservatively check curved trajectories due to rotation and constrain the path of the iterates |
| Multibody barriers | Chen et al. (2022) · [A unified newton barrier method for multibody dynamics](https://doi.org/10.1145/3528223.3530076) | Incorporate joints, rigid bodies, and contact into a Newton solve |
| Initial penetration | Dou et al. (2026) · [S4R: Scaling for Rigid-Body Interpenetration Resolution](https://frank-zy-dou.github.io/projects/S4R/index.html) | Start with a scaled-down, intersection-free configuration and gradually restore full size to repair a static layout |

**Researchers**  [Danny M. Kaufman](people.md#p-kaufman-danny) · [Minchen Li](people.md#p-li-minchen)

### Affine bodies and local deformation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Contact compliance | Pauly et al. (2004) · [Quasi-rigid objects in contact](https://doi.org/10.1145/1028523.1028539) | Solve for local contact deformation in addition to global rigid motion |
| Affine body dynamics (ABD) | Lan et al. (2022) · [Affine body dynamics: fast, stable and intersection-free simulation of stiff materials](https://research.adobe.com/publication/affine-body-dynamics-fast-stable-and-intersection-free-simulation-of-stiff-materials/) | Vertex positions depend linearly on affine parameters. An energy penalizes departures from rigidity |
| Multibody projection | Ye et al. (2026) · [Projective Affine Body Dynamics for Multibody Systems](https://doi.org/10.1111/cgf.70648) | Express affine body constraints as local projections and a global update |
| Large articulated systems | He et al. (2026) · [M-ABD: Scalable, Efficient, and Robust Multi-Affine-Body Dynamics](https://minsuglly.github.io/mabd/) | Organize a sparse solve for articulated systems of affine bodies |
| Vibration | Shi et al. (2026) · [Vibrational Affine Body Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1178&sess=sess124) | Add vibrational degrees of freedom to capture elastic responses omitted by rigid approximations |
| Distributed affine body dynamics | Liu et al. (2026) · [Distributed Affine Body Dynamics with Adaptive Consensus](https://doi.org/10.1145/3799902.3811106) | Simulate affine bodies in partitions and reconcile their states through adaptive consensus constraints |

**Researchers**  [Huamin Wang](people.md#p-wang-huamin)

### Fluids, fields and fracture

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Unified velocity field | Carlson et al. (2004) · [Rigid fluid: animating the interplay between rigid bodies and fluid](https://doi.org/10.1145/1015706.1015733) | Couple liquids and solids by projecting motion in rigid regions onto rigid-body modes |
| Pressure projection | Batty et al. (2007) · [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Update fluid and rigid-body velocities together in a variational pressure solve |
| Underwater motion | Weißmann, Pinkall (2012) · [Underwater rigid body dynamics](https://doi.org/10.1145/2185520.2185600) | Added inertia from the fluid and the motion of submerged rigid bodies |
| Particle boundaries | Akinci et al. (2012) · [Versatile Rigid-Fluid Coupling for Incompressible SPH](https://doi.org/10.1145/2185520.2185558) | Boundary particle sampling and two-way force transfer |
| Rigid-body fracture | Zhu et al. (2015) · [Simulating rigid body fracture with surface meshes](https://doi.org/10.1145/2766942) | Represent crack growth and fragments with surface meshes |
| Two-way pressure coupling | Aanjaneya (2018) · [An Efficient Solver for Two‐way Coupling Rigid Bodies with Incompressible Flow](https://doi.org/10.1111/cgf.13512) | Exploit the block structure formed by rigid-body degrees of freedom and incompressibility pressure unknowns |
| Fluid–solid friction | Probst, Teschner (2023) · [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | Solve fluid motion, rigid-body dynamics, contact, and friction in one system |
| Magnetic interactions | Westhofen et al. (2024) · [Strongly Coupled Simulation of Magnetic Rigid Bodies](https://doi.org/10.1111/cgf.15185) | Strong coupling of magnetic forces, torques, and rigid-body states |

**See also**  [Fluid–structure interaction](fluids.md#fluidstructure-interaction) · [SPH boundaries](sph.md#viscosity-boundaries-and-coupling) · [Fracture and cutting](solids.md#fracture-and-cutting) · [Interfaces and topology changes](coupling.md#interfaces-boundaries-and-topology-changes)

## Motion editing and differentiable dynamics

### Trajectory editing and inverse search

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Contact-implicit planning | Posa et al. (2014) · [A Direct Method for Trajectory Optimization of Rigid Bodies Through Contact](https://groups.csail.mit.edu/robotics-center/public_papers/Posa13.pdf) | Use complementarity constraints to plan contact timing, states, and actuation jointly |
| Interactive editing | Popović et al. (2000) · [Interactive Manipulation of Rigid Body Simulations](https://grail.cs.washington.edu/wp-content/uploads/2015/08/popovic-2000-imo.pdf) | Infer initial conditions from user-specified state constraints |
| Browsing alternative trajectories | Twigg, James (2007) · [Many-worlds browsing for control of multibody dynamics](https://doi.org/10.1145/1239451.1239465) | Sample collision branches and select motions that meet the target |
| Backward stepping | Twigg, James (2008) · [Backward steps in rigid body simulation](https://doi.org/10.1145/1360612.1360624) | Construct possible preceding collisions and states from a prescribed outcome |
| Fluid control | Ma et al. (2018) · [Fluid directed rigid body control using deep reinforcement learning](https://doi.org/10.1145/3197517.3201334) | Learn control actions that steer rigid bodies through a fluid |

**Researchers**  [Jovan Popović](people.md#p-popovic-jovan)

### Derivatives of dynamics

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Recursive analytical derivatives | Carpentier, Mansard (2018) · [Analytical Derivatives of Rigid Body Dynamics Algorithms](https://www.roboticsproceedings.org/rss14/p38.html) | Propagate derivatives of spatial quantities along the kinematic tree |
| Contact gradients | Werling et al. (2021) · [Fast and Feature-Complete Differentiable Physics for Articulated Rigid Bodies with Contact Constraints](https://www.roboticsproceedings.org/rss17/p034.html) | Differentiate active contact constraints and impulses |
| Maximal coordinates | Howell et al. (2022) · [Dojo: A Differentiable Physics Engine for Robotics](https://arxiv.org/abs/2203.00806) | Variational integration, interior-point contact solves, and implicit differentiation |
| Particles and rigid bodies | Li et al. (2023) · [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | Differentiate two-way interaction between the fluid and rigid boundaries |

**See also**  [Control and inverse problems](inverse.md#control-design-and-inverse-problems) · [Differentiable simulation](inverse.md#differentiable-simulation) · [Contact potentials and gradients](contact.md#contact-potentials-and-gradients) · [Differentiating contact](inverse.md#differentiating-rigid-motion-friction-and-contact) · [Character and robot control](learning.md#character-and-robot-control)

## Benchmark scenes and computational cost

### Multibody libraries and engines

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Biomechanics | Sherman et al. (2011) · [Simbody: Multibody Dynamics for Biomedical Research](https://doi.org/10.1016/j.piutam.2011.04.023) | Integrate constraints, multibody joints, force elements, and biomechanical models |
| Model-based control | Todorov et al. (2012) · [MuJoCo: A Physics Engine for Model-Based Control](https://doi.org/10.1109/IROS.2012.6386109) | Joint coordinates, actuators, contact, and forward and inverse dynamics for control |
| Recursive implementation | Felis (2017) · [RBDL: An Efficient Rigid-Body Dynamics Library Using Recursive Algorithms](https://doi.org/10.1007/s10514-016-9574-0) | Implementation and computational cost of RNEA, CRBA, and ABA |
| Analytical derivatives | Carpentier et al. (2019) · [The Pinocchio C++ Library: A Fast and Flexible Implementation of Rigid Body Dynamics Algorithms and Their Analytical Derivatives](https://doi.org/10.1109/SII.2019.8700380) | Reuse spatial algebra and tree traversals to compute states and dynamics derivatives |

### Engine comparisons

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Rigid-body engines | Erez et al. (2015) · [Simulation Tools for Model-Based Robotics: Comparison of Bullet, Havok, MuJoCo, ODE and PhysX](https://doi.org/10.1109/ICRA.2015.7139807) | Compare physics engines by motion type, error, and runtime |
| Contact models | Le Lidec et al. (2024) · [Contact Models in Robotics: A Comparative Analysis](https://doi.org/10.1109/TRO.2024.3434208) | Compare systematic errors arising from different complementarity, friction, and compliance assumptions |

**Benchmark data**  [SimBenchmark](https://leggedrobotics.github.io/SimBenchmark/) · [Scenes and scripts](https://github.com/leggedrobotics/SimBenchmark) · [ContactBench](https://github.com/Simple-Robotics/contactbench) · [Contact models preprint](https://arxiv.org/abs/2304.06372)

### Conservation and cost

| Scene | Controlled variables | Measurements |
| --- | --- | --- |
| Asymmetric top | Principal moments of inertia, initial angular velocity, and time step | Angular momentum drift, rotational kinetic energy, orthogonality residual, and time of the intermediate-axis flip |
| Open chains and floating bases | Chain length, branching factor, mass ratio, and base constraints | Acceleration error after passing inverse dynamics results back through forward dynamics. Time assembly and back substitution separately |
| Motorized four-bar linkage | Initial loop configuration, actuation limits, and joint clearance | Loop closure error, trajectory phase offset, and work by actuators and constraints |
| Collisions and stacks | Match collision proxies, inertia, restitution, friction, substeps, and iteration budgets | Time of first impact, rebound height, slip, residual speed at rest, and penetration depth |
| Affine body chains | Rigidity penalty, joint stiffness, and convergence tolerance | Deviations of the singular values of the linear transform from unity, volume ratio, and joint error |
| Real-world drop tests | [Validating Robotics Simulators on Real-World Impacts](https://arxiv.org/abs/2110.00541) (drop and landing data) | Pre- and post-impact velocities, landing position, and variation across trials |
| Parallel solvers | Independent scene count, island size, contact graph degree, hardware, and numerical precision | Step latency, throughput, worst-case frame time, memory use, and runtime at fixed error |

## Rigid body surveys and implementations

### Books and surveys

- Featherstone (2008) · [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7)
- Featherstone, Orin (2000) · [Robot Dynamics: Equations and Algorithms](https://royfeatherstone.org/papers/icra00.pdf)
- Bender, Erleben, Trinkle, Coumans (2012) · [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) · Eurographics STAR
- Bender, Erleben, Trinkle (2014) · [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0513/) · Computer Graphics Forum
- Bender et al. (2017) · [A Survey on Position Based Dynamics](https://www.animation.rwth-aachen.de/publication/0553/)

### Courses and implementations

| Topic | Resources |
| --- | --- |
| Derivations and examples | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [Constrained Dynamics](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) · [Interactive joint demo](https://matthias-research.github.io/pages/tenMinutePhysics/25-joints.html) · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/) |
| Multibody algorithms | [Pinocchio](https://github.com/stack-of-tasks/pinocchio) · [RBDL](https://github.com/rbdl/rbdl) · [RigidBodyDynamics.jl](https://github.com/JuliaRobotics/RigidBodyDynamics.jl) · [Simbody](https://github.com/simbody/simbody) · [DART](https://dartsim.github.io/index.html) |
| Collision handling and dynamics | [Box2D](https://box2d.org/) · [Bullet](https://github.com/bulletphysics/bullet3) · [ODE](https://ode.org/) · [ReactPhysics3D](https://www.reactphysics3d.com/) · [MuJoCo](https://mujoco.org/) · [Project Chrono](https://projectchrono.org/) |
| Parallel implementations | [Harada · GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-29-real-time-rigid-body-simulation-gpus) · [Coumans · GDC](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/bullet/GDC2013_ErwinCoumans_GPU_rigid_body_simulation.pdf) · [PhysX](https://github.com/NVIDIA-Omniverse/PhysX) · [Newton](https://github.com/newton-physics/newton) |
| Constraints and barriers | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [libuipc](https://github.com/spiriMirror/libuipc) |

**Research groups**  [Interactive Computer Graphics](people.md#g-icg) · [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia) · [Utah Graphics Lab](people.md#g-utah)

**Index**  [Rigid-body and multibody software](software.md#rigid-and-articulated-bodies) · [Specialized courses and talks](courses.md#specialized-courses-and-talks)

[Problem index](#problem-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
