# Collision, contact and friction

[中文](../contact.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Books, courses and surveys](#books-courses-and-surveys) · [Implementations and datasets](#implementations-and-datasets) · [Evaluation](#evaluation) · [Researchers and groups](people.md)

[Collision detection and contact response](#collision-detection-and-contact-response) · [Continuous collision detection](#continuous-collision-detection) · [Response models](#response-models) · [Multiple contacts and initial intersections](#multiple-contacts-and-initial-intersections) · [Incremental potential contact (IPC)](#incremental-potential-contact-ipc) · [Contact across media](#contact-across-media) · [Friction and validation](#friction-and-validation) · [Surveys, implementations and benchmarks](#surveys-implementations-and-benchmarks)

## Problem index

| Systems and tasks | Methods |
| --- | --- |
| Intersection, proximity, penetration, and time of impact | [Geometric queries](#geometric-queries) · [Broad phase and bounding volume hierarchies](#broad-phase-and-bounding-volume-hierarchies) · [Narrow phase, distance and penetration depth](#narrow-phase-distance-and-penetration-depth) · [Self-collision and contact manifolds](#self-collision-and-contact-manifolds) |
| High-speed tunneling, rotation, degeneracy, and finite precision | [Trajectories and primitives](#trajectories-and-primitives) · [Rigid bodies and nonlinear trajectories](#rigid-bodies-and-nonlinear-trajectories) · [Deformable meshes and exact predicates](#deformable-meshes-and-exact-predicates) |
| Impacts, sustained contact, compliance, and friction | [Normal and tangential conditions](#normal-and-tangential-conditions) · [Rigid impacts and constraint forces](#rigid-impacts-and-constraint-forces) · [Compliance and contact patches](#compliance-and-contact-patches) · [Friction cones and nonsmooth solvers](#friction-cones-and-nonsmooth-solvers) |
| Impact chains, stacking, embedded objects, and untangling | [Simultaneous impacts and dense contact](#simultaneous-impacts-and-dense-contact) · [Intersection curves, sidedness and untangling](#intersection-curves-sidedness-and-untangling) |
| Feasible trajectories, friction potentials, optimization, and derivatives | [Computational steps](#computational-steps) · [Literature and implementations](#literature-and-implementations) · [Parallel optimization and barrier-free methods](#parallel-optimization-and-barrier-free-methods) · [Contact potentials and gradients](#contact-potentials-and-gradients) |
| Material points, grids, fluid–solid coupling, and sound | [Contact across media](#contact-across-media) |
| Geometric queries, dynamics, and gradient errors | [Evaluation](#evaluation) |
| References, implementations, and data | [Books, courses and surveys](#books-courses-and-surveys) · [Implementations and datasets](#implementations-and-datasets) |

## Collision detection and contact response

### Geometric queries

| Input | Queries and outputs | Simulation applications |
| --- | --- | --- |
| Separated convex bodies | Support mappings, separating axes, closest point pairs, and distances | Broad-phase culling, conservative advancement, and contact normals |
| Intersecting convex bodies | Translational penetration depth, separation direction, and witness points | Contact manifold construction, position correction, and recovery |
| Nonconvex meshes | Bounding volume hierarchies, triangle intersections, and local distances | Contact on deforming surfaces, self-collision, and global intersection curves |
| Implicit fields | Distance samples, gradients, and zero level sets | Rigid-body proxies, point–solid contact, and embedded surfaces |
| Sheets and curves with thickness | Distance between midsurfaces or centerlines minus the two surface offsets | Contact between cloth layers, hair strands, and bundled rods |
| Continuous trajectories | Time of first contact, a conservative collision-free step size, or an intersection test | Event-driven impulses, line searches, and motion planning |

### Broad phase and bounding volume hierarchies

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Sweep and prune (SAP) | Cohen et al. (1995) · [I-COLLIDE: An Interactive and Exact Collision Detection System for Large-Scale Environments](https://www.cs.princeton.edu/courses/archive/spring2001/cs598b/papers/cohen95.pdf) | Maintain bounding box endpoint order along each coordinate axis to exploit temporal coherence |
| Sphere hierarchies | Hubbard (1996) · [Approximating polyhedra with spheres for time-critical collision detection](https://doi.org/10.1145/231731.231732) | Refine sphere approximations level by level to fit detection accuracy to the available time |
| Oriented bounding boxes (OBBs) and SAT | Gottschalk et al. (1996) · [OBBTree: a hierarchical structure for rapid interference detection](https://doi.org/10.1145/237170.237244) | Use the separating axis theorem to test 3D boxes along face normals and cross products of nonparallel edge directions |
| Axis-aligned bounding boxes (AABBs) | van den Bergen (1997) · [Efficient Collision Detection of Complex Deformable Models Using AABB Trees](https://doi.org/10.1080/10867651.1997.10487480) | Bound deforming triangles along world axes and refit the box hierarchy from the bottom up |
| Discrete orientation polytopes | Klosowski et al. (1998) · [Efficient collision detection using bounding volume hierarchies of k-DOPs](https://doi.org/10.1109/2945.675649) | Build a k-DOP hierarchy using fixed projection directions |
| Spatial hashing | Teschner et al. (2003) · [Optimized Spatial Hashing for Collision Detection of Deformable Objects](https://cgl.ethz.ch/Downloads/Publications/Papers/2003/Tes03/Tes03.pdf) | Hash deforming mesh vertices and tetrahedra to generate local candidate pairs |
| Reduced-order deformation | James, Pai (2004) · [BD-tree: output-sensitive collision detection for reduced deformable models](https://doi.org/10.1145/1015706.1015735) | Update hierarchical bounds from modal coordinates |
| Parallel culling | Liu et al. (2010) · [Real-time collision culling of a million bodies on graphics processing units](https://doi.org/10.1145/1882261.1866180) | Filter batches of rigid-body bounding boxes on the GPU |
| Tree reordering | Wang et al. (2018) · [Efficient BVH‐based Collision Detection Scheme with Ordering and Restructuring](https://doi.org/10.1111/cgf.13356) | Reduce traversal cost by ordering queries and restructuring the hierarchy |
| Implicit storage | Chitalu et al. (2020) · [Binary Ostensibly‐Implicit Trees for Fast Collision Detection](https://doi.org/10.1111/cgf.13948) | Organize binary tree nodes for parallel queries |

### Narrow phase, distance and penetration depth

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Convex distance (GJK) | Gilbert et al. (1988) · [A Fast Procedure for Computing the Distance Between Complex Objects in Three-Dimensional Space](https://graphics.stanford.edu/courses/cs164-09-spring/Handouts/paper_GJKoriginal.pdf) | Iteratively update the simplex feature nearest the origin in the Minkowski difference |
| Feature tracking | Lin, Canny (1991) · [A Fast Algorithm for Incremental Distance Calculation](https://doi.org/10.1109/ROBOT.1991.131723) | Start a local search from the closest features in the previous frame |
| Triangle intersection | Möller (1997) · [A Fast Triangle-Triangle Intersection Test](https://doi.org/10.1080/10867651.1997.10487472) | Test which side of a plane each vertex lies on and check interval overlap along the intersection line |
| Voronoi regions | Mirtich (1997) · [V-Clip: Fast and Robust Polyhedral Collision Detection](https://www.merl.com/publications/TR97-05) | Switch closest features using the Voronoi regions of vertices, edges, and faces |
| Distance fields | Fisher, Lin (2001) · [Deformed Distance Fields for Simulation of Non-Penetrating Flexible Bodies](https://doi.org/10.1007/978-3-7091-6240-8_10) | Represent proximity between nonpenetrating objects in a deforming field |
| Penetration depth | Kim et al. (2002) · [Fast penetration depth computation for physically-based animation](https://doi.org/10.1145/545261.545266) | Estimate the minimum translation separating intersecting polyhedra |
| Expanding polytope algorithm (EPA) | van den Bergen (2003) · [Collision Detection in Interactive 3D Environments](https://www.sciencedirect.com/book/9781558608016/collision-detection-in-interactive-3d-environments) | Expand a polytope enclosing the origin to approximate penetration direction and depth |
| Point clouds | Klein, Zachmann (2004) · [Point Cloud Collision Detection](https://doi.org/10.1111/j.1467-8659.2004.00788.x) | Query contact without explicitly reconstructing a triangle mesh |
| Local optimization | Je et al. (2012) · [PolyDepth: Real-time penetration depth computation using iterative contact-space projection](https://doi.org/10.1145/2077341.2077346) | Repeatedly project collision-free configurations onto contact space to estimate nonconvex penetration depth |
| Generalized penetration depth | Tang, Kim (2014) · [Interactive generalized penetration depth computation for rigid and articulated models using object norm](https://doi.org/10.1145/2517108) | Include rotational and joint degrees of freedom in separating motions |
| Penetration volume | Nirel, Lischinski (2018) · [Fast Penetration Volume for Rigid Bodies](https://doi.org/10.1111/cgf.13357) | Quantify rigid-body overlap from the volume of intersection |
| Convex decomposition | Wei et al. (2022) · [Approximate convex decomposition for 3D meshes with collision-aware concavity and tree search](https://doi.org/10.1145/3528223.3530103) | Bound collision query error when decomposing nonconvex geometry into convex pieces |

**Researchers**  [Gino van den Bergen](people.md#p-van-den-bergen-gino)

### Self-collision and contact manifolds

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Normal coherence | Volino, Magnenat-Thalmann (1994) · [Efficient Self-Collision Detection on Smoothly Discretized Surface Animations Using Geometrical Shape Regularity](https://doi.org/10.1111/1467-8659.1330155) | Cull surface patches with locally regular geometry |
| Mesh partitioning | Govindaraju et al. (2005) · [Interactive collision detection between deformable models using chromatic decomposition](https://doi.org/10.1145/1073204.1073301) | Organize self-collision detection for deformable models using a coloring decomposition |
| Contour tests | Schvartzman et al. (2010) · [Star-contours for efficient hierarchical self-collision detection](https://doi.org/10.1145/1778765.1778817) | Prune self-collision candidates using hierarchical contour tests |
| Energy bounds | Zheng, James (2012) · [Energy-based self-collision culling for arbitrary mesh deformations](https://doi.org/10.1145/2185520.2185594) | Exclude regions that cannot intersect within the admissible deformation range |
| View-based culling | Wong et al. (2013) · [Radial view based culling for continuous self-collision detection of skeletal models](https://doi.org/10.1145/2461912.2461951) | Reduce continuous self-collision candidates using radial views |
| Normal cones | Wang et al. (2017) · [Efficient and Reliable Self‐Collision Culling Using Unprojected Normal Cones](https://doi.org/10.1111/cgf.13095) | Use unprojected normal cones for culling and reliability checks |
| Contact point quality | Erleben (2018) · [Methodology for Assessing Mesh-Based Contact Point Methods](https://doi.org/10.1145/3096239) | Compare mesh contact points, normals, and the stability of contact sets during motion |
| Triangle primitives | Kikuchi, Kanai (2025) · [A Unified Discrete Collision Framework for Triangle Primitives](https://doi.org/10.1111/cgf.70029) | Unify primitive classification and processing for discrete triangle contact |

**Researchers**  [Zachary Ferguson](people.md#p-ferguson-zachary) · [Young J. Kim](people.md#p-kim-young) · [Ming C. Lin](people.md#p-lin-ming) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [Min Tang](people.md#p-tang-min) · [Matthias Teschner](people.md#p-teschner-matthias)

## Continuous collision detection

### Trajectories and primitives

| Motion model | Narrow-phase processing | Degeneracies and boundary cases |
| --- | --- | --- |
| Linearly moving triangles | Find vertex–face and edge–edge coplanarity times, then test barycentric coordinates or segment parameter intervals | Persistent coplanarity, parallel edges, repeated roots, and exact endpoint contact |
| Finite separation | Test distance thresholds over time and primitive parameter domains, or advance using a closing speed bound | Initial separations below threshold and double counting of clearance and safety margins |
| Rigid and articulated bodies | Bound rotational trajectories, use conservative advancement, or subdivide time intervals | Deviation of vertex chords from true arcs and bounds on angular velocity |
| Curves and parametric surfaces | Bound time and surface parameters jointly | Parameter domain degeneracy, curvature, and floating-point roundoff |

### Rigid bodies and nonlinear trajectories

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Rigid-body CCD | Redon et al. (2002) · [Fast Continuous Collision Detection between Rigid Bodies](https://doi.org/10.1111/1467-8659.t01-1-00587) | Cull separated time intervals using interval bounds on continuous rigid motion |
| Screw motion | Kim, Rossignac (2003) · [Collision prediction for polyhedra under screw motions](https://doi.org/10.1145/781606.781612) | Predict collisions of polyhedra along screw trajectories |
| Conservative advancement | Zhang et al. (2006) · [Interactive Continuous Collision Detection for Non-Convex Polyhedra](https://graphics.ewha.ac.kr/projects/details/fast/FAST.pdf) | Estimate a safe time increment from geometry distances and motion bounds |
| Articulated models | Zhang et al. (2007) · [Continuous collision detection for articulated models using Taylor models and temporal culling](https://doi.org/10.1145/1239451.1239466) | Bound compositions of joint transformations using Taylor models and temporal culling |
| Rotating rigid bodies | [Rigid IPC](#literature-and-implementations) | Nonlinear CCD and feasible paths in rigid-body pose optimization |
| Swept volumes | Wang et al. (2024) · [Implicit Swept Volume SDF: Enabling Continuous Collision-Free Trajectory Generation for Arbitrary Shapes](https://doi.org/10.1145/3658181) | Constrain continuous trajectories to remain collision-free using an implicit swept volume distance field |
| Continuous convex collision detection | Yuan et al. (2025) · [C⁵D: Sequential Continuous Convex Collision Detection Using Cone Casting](https://doi.org/10.1145/3731151) | Use cone casting for continuous queries between convex bodies |
| Signed distance fields | Nielsen, Erleben (2026) · [Alternating Spatial-Temporal Optimization for Continuous Collision Detection of Signed Distance Fields](https://doi.org/10.1111/cgf.70570) | Alternate between optimizing the spatial contact point and the time of impact for two moving distance fields |

### Deformable meshes and exact predicates

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Bounding volume hierarchies | Tang et al. (2011) · [VolCCD: Fast continuous collision culling between deforming volume meshes](https://doi.org/10.1145/2019627.2019630) | Cull moving bounding volumes continuously |
| Root parity | Brochu et al. (2012) · [Efficient geometrically exact continuous collision detection](https://doi.org/10.1145/2185520.2185592) | Use spacetime geometric predicates to determine the parity of intersection roots |
| Roundoff | Wang (2014) · [Defending continuous collision detection against errors](https://doi.org/10.1145/2601097.2601114) | Analyze floating-point errors in polynomial root finding and geometric predicates |
| Bernstein signs | Tang et al. (2014) · [Fast and exact continuous collision detection with Bernstein sign classification](https://doi.org/10.1145/2661229.2661237) | Classify continuous collision conditions by the signs of Bernstein coefficients |
| Minimum separation | [Codimensional IPC (C-IPC)](#literature-and-implementations) | Accumulate conservative displacement increments with additive CCD to preserve thickness in codimensional models |
| Interval inclusion | Wang et al. (2021) · [A Large-scale Benchmark and an Inclusion-based Algorithm for Continuous Collision Detection](https://continuous-collision-detection.github.io/tight_inclusion/) | Tight Inclusion subdivides time and barycentric parameter domains and provides queries with ground truth |
| Exact parity tests | Wang et al. (2022) · [Fast and Exact Root Parity for Continuous Collision Detection](https://doi.org/10.1111/cgf.14479) | Accelerate root parity tests with exact predicates |
| Parallel pipeline | Belgrod et al. (2023) · [Time of Impact Dataset for Continuous Collision Detection and a Scalable Conservative Algorithm](https://continuous-collision-detection.github.io/scalable_ccd/) | Combine broad and narrow phases with a time-of-impact benchmark |
| Surface inclusion | Chen et al. (2024) · [A Time-Dependent Inclusion-Based Method for Continuous Collision Detection between Parametric Surfaces](https://doi.org/10.1145/3687960) | Tighten inclusion bounds over time for parametric surfaces |
| Curved fibers | Crespel et al. (2024) · [Contact detection between curved fibres: high order makes a difference](https://doi.org/10.1145/3658191) | Effect of higher-order geometry on fiber contact points |
| Floating-point robustness | Chen et al. (2026) · [Floating-Point Robustness in Parametric Surface Continuous Collision Detection: From Algorithm to Benchmarking](https://doi.org/10.1145/3811310) | Construct conservative error bounds and test cases for parametric surface CCD |

**See also**  [Rotational trajectories and nonpenetration](rigid.md#rotational-trajectories-and-nonpenetration) · [Thickness of thin structures](cloth.md#contact-thickness-and-untangling) · [Meshes and discrete geometry](models.md#mesh-generation-and-discrete-geometry) · [Collisions and time stepping](integration.md#collisions-and-time-stepping) · [Geometric query tools](software.md#geometric-queries-and-contact-solvers)

## Response models

### Normal and tangential conditions

| Model | Conditions | Discretization choices |
| --- | --- | --- |
| Unilateral Signorini contact | Normal gap and contact pressure are nonnegative, with zero product | Position-level nonpenetration, velocity-level complementarity, or acceleration conditions for sustained contact |
| Impact | A short-duration interaction changes velocity through an impulse | Coefficient of restitution, impact ordering, coupled impulses, or separate compression and restitution phases |
| Compliance | Contact deformation produces normal forces and dissipation | Pointwise force laws, volume overlap, distributed pressure, or element-based contact |
| Coulomb friction | The tangential force magnitude cannot exceed the friction coefficient times the normal load. During sliding it reaches this bound and opposes slip | Circular cones, polyhedral cones, or regularized dissipation potentials |
| Rolling and torsion | Tangential tractions across a contact patch can generate resisting torques | Contact patch integration, multipoint manifolds, or explicit torque constraints |

### Rigid impacts and constraint forces

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Time-varying contact | Lötstedt (1984) · [Numerical Simulation of Time-Dependent Contact and Friction Problems in Rigid Body Mechanics](https://doi.org/10.1137/0905028) | Time stepping for dynamic complementarity conditions with friction |
| Resting support | Baraff (1989) · [Analytical methods for dynamic simulation of non-penetrating rigid bodies](https://doi.org/10.1145/74333.74356) | Use acceleration conditions to distinguish sustained support from impending separation |
| Contact forces | Baraff (1994) · [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | Use pivoting to update the contact set and normal constraint forces |
| Event-driven impulses | Mirtich (1996) · [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | Collision time scheduling and local impulses |
| Linear complementarity | Anitescu, Potra (1997) · [Formulating Dynamic Multi-Rigid-Body Contact Problems with Friction as Solvable Linear Complementarity Problems](https://doi.org/10.1023/a:1008292328909) | Construct an LCP for rigid-body contact with discretized friction cones |
| Algebraic impact laws | Chatterjee, Ruina (1998) · [A New Algebraic Rigid-Body Collision Law Based on Impulse Space Considerations](https://doi.org/10.1115/1.2791938) | Constrain pre- and post-impact velocities and energy in impulse space |
| Nonsmooth contact dynamics | Jean (1999) · [The non-smooth contact dynamics method](https://doi.org/10.1016/s0045-7825%2898%2900383-1) | Handle unilateral constraints and contact impulses over time intervals |
| Implicit time stepping | Stewart, Trinkle (2000) · [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | Handle simultaneous contacts with a complementarity system for each time step |

**Researchers**  [Brian Mirtich](people.md#p-mirtich-brian)

### Compliance and contact patches

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Hertzian contact | Hertz (1882) · [Ueber die Berührung fester elastischer Körper](https://doi.org/10.1515/9783112342404-004) | For smooth, nonadhesive elastic spheres at small deformation, normal force scales with indentation to the 3/2 power |
| Tangential history | Cundall, Strack (1979) · [A Discrete Numerical Model for Granular Assemblies](https://doi.org/10.1680/geot.1979.29.1.47) | Accumulate tangential contact displacement and clamp the tangential spring force at the friction limit |
| Variational inequalities | Kikuchi, Oden (1988) · [Contact Problems in Elasticity](https://doi.org/10.1137/1.9781611970845) | Admissible displacements, weak formulation, and finite element approximation for the frictionless Signorini problem |
| Nonlinear damping | Hunt, Crossley (1975) · [Coefficient of Restitution Interpreted as Damping in Vibroimpact](https://doi.org/10.1115/1.3423596) | Couple elastic indentation with indentation-dependent velocity damping |
| Smooth surfaces | Kry, Pai (2003) · [Continuous contact simulation for smooth surfaces](https://doi.org/10.1145/588272.588280) | Track contact locations and relative motion on smooth surfaces |
| Local deformation | Pauly et al. (2004) · [Quasi-rigid objects in contact](https://doi.org/10.1145/1028523.1028539) | Superimpose local elastic deformation in contact regions on bulk quasi-rigid motion |
| Volume constraints | Allard et al. (2010) · [Volume contact constraints at arbitrary resolution](https://doi.org/10.1145/1778765.1778819) | Constrain the overlap volume and its change |
| Physical contact measurements | Pai et al. (2018) · [The human touch: measuring contact with real human soft tissues](https://doi.org/10.1145/3197517.3201296) | Measure soft tissue responses to local normal and tangential loads |
| Pressure fields | Elandt et al. (2019) · [A Pressure Field Model for Fast, Robust Approximation of Net Contact Force and Moment Between Nominally Rigid Objects](https://arxiv.org/abs/1904.11433) | Integrate the pressure distribution over the contact patch to compute net force and torque |
| Smooth elastic solids | Larionov et al. (2021) · [Frictional Contact on Smooth Elastic Solids](https://elrnv.com/projects/frictional-contact-on-smooth-elastic-solids/) | Resolve normal and frictional responses on continuous surfaces |
| Smooth surface discretization | Du et al. (2024) · [Robust and Artefact‐Free Deformable Contact with Smooth Surface Representations](https://doi.org/10.1111/cgf.15187) | Reduce contact artifacts from piecewise geometry and discontinuous normals |

**Researchers**  [Emanuel Todorov](people.md#p-todorov-emanuel)

### Friction cones and nonsmooth solvers

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Sequential impulses | Catto (2005) · [Iterative Dynamics with Temporal Coherence](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf) | Update one contact at a time, project accumulated impulses, and warm-start the solve |
| Alternating projections | Kaufman et al. (2008) · [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | Alternate between normal impact and tangential friction solves |
| Nonsmooth Newton methods | Bertails-Descoubes et al. (2011) · [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | Handle the exact Coulomb cone directly in fiber contact |
| Hybrid iteration | Daviet et al. (2011) · [A hybrid iterative solver for robustly capturing coulomb friction in hair dynamics](https://doi.org/10.1145/2070781.2024173) | Switch between local and global iterations for dense hair contacts |
| Accelerated gradient methods | Mazhar et al. (2015) · [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | Accelerate projected iterations for multibody dynamics with friction |
| Implicit friction | Li et al. (2018) · [An implicit frictional contact solver for adaptive cloth simulation](https://doi.org/10.1145/3197517.3201308) | Handle friction and collisions on adaptive cloth meshes |
| Directional dependence | Erleben et al. (2019) · [The Matchstick Model for Anisotropic Friction Cones](https://doi.org/10.1111/cgf.13885) | Construct anisotropic friction cones from the orientation distribution of microscopic contacts |
| Nonsmooth multibody systems | Macklin et al. (2019) · [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | Use generalized derivatives to handle rigid, compliant, unilateral, and frictional constraints |
| Dry friction projection | Ly et al. (2020) · [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | Incorporate stick–slip transitions into projective dynamics |
| Convex compliant contact | Castro et al. (2021) · [An Unconstrained Convex Formulation of Compliant Contact](https://arxiv.org/abs/2110.10107) | Eliminate local contact quantities analytically to obtain an unconstrained convex problem in velocities |
| Unified rigid and compliant contact | Le Lidec et al. (2024) · [From Compliant to Rigid Contact Simulation: A Unified and Efficient Approach](https://arxiv.org/abs/2405.17020) | Use proximal iterations for both rigid and compliant contacts |
| Reduced-order friction | Song et al. (2026) · [A Splitting Architecture for Exact Reduced Coulomb Friction](https://doi.org/10.1111/cgf.70576) | Split the low-dimensional dynamics solve from local Coulomb conditions |

**Researchers**  [Sheldon Andrews](people.md#p-andrews-sheldon) · [Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Kenny Erleben](people.md#p-erleben-kenny) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Egor Larionov](people.md#p-larionov-egor) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Jeff Trinkle](people.md#p-trinkle-jeff) · [Stephanie Wang](people.md#p-wang-stephanie) · [Jan Bender](people.md#p-bender-jan) · [Erin Catto](people.md#p-catto-erin) · [Miles Macklin](people.md#p-macklin-miles) · [David E. Stewart](people.md#p-stewart-david)

**Research groups**  [ELAN · Inria](people.md#g-inria-elan)

**See also**  [Stacking and iterative solvers](rigid.md#stacking-and-iterative-solvers) · [Constraints, projections, and optimization](integration.md#constraints-projection-and-optimization) · [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization)

## Multiple contacts and initial intersections

### Simultaneous impacts and dense contact

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Impact zones | Bridson et al. (2002) · [Robust treatment of collisions, contact and friction for cloth animation](https://graphics.stanford.edu/papers/cloth-sig02/) | Combine short-range repulsion, continuous collision handling, and an impact-zone fallback |
| Stacking | Guendelman et al. (2003) · [Nonconvex rigid bodies with stacking](https://www-graphics.stanford.edu/papers/rigid_bodies-sig03/) | Propagate rigid-body collision responses in support order |
| Multipoint impacts | Harmon et al. (2008) · [Robust treatment of simultaneous collisions](https://www.cs.columbia.edu/cg/RTSC/) | Resolve repeated impacts and velocity constraints in coupled collisions |
| Asynchronous updates | Harmon et al. (2009) · [Asynchronous contact mechanics](https://www.cs.columbia.edu/cg/ACM/) | Schedule events according to the timescales of contact potentials |
| Parallel asynchronous updates | Ainsley et al. (2012) · [Speculative parallel asynchronous contact mechanics](https://doi.org/10.1145/2366145.2366170) | Process local contact events with speculative parallelism |
| Air meshes | Müller et al. (2015) · [Air meshes for robust collision handling](https://doi.org/10.1145/2766907) | Build compressible auxiliary elements in gaps between bodies |
| Termination of rigid-body impact resolution | Vouga et al. (2017) · [All's well that ends well: guaranteed resolution of simultaneous rigid body impact](https://doi.org/10.1145/3072959.3073689) | Guarantee termination when resolving simultaneous impacts among multiple rigid bodies |
| Incremental GPU updates | Tang et al. (2018) · [I-cloth: incremental collision handling for GPU-based interactive cloth simulation](https://min-tang.github.io/ICloth/index.html) | Reuse local contact information across successive iterations |
| Nodal structures | Daviet (2020) · [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | Handle large numbers of friction constraints among ropes, rods, and cloth |
| Continuous two-way response | Wang et al. (2023) · [Fast GPU-based Two-way Continuous Collision Handling](https://doi.org/10.1145/3604551) | Update both colliding bodies jointly on the GPU |

**Researchers**  [Rook Bridson](people.md#p-bridson-rook) · [Eitan Grinspun](people.md#p-grinspun-eitan)

### Intersection curves, sidedness and untangling

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Global intersections | Baraff et al. (2003) · [Untangling cloth](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf) | Use intersection curves and interior cloth regions to determine separation directions |
| Contour analysis | Volino, Magnenat-Thalmann (2006) · [Resolving surface collisions through intersection contour minimization](https://doi.org/10.1145/1141911.1142007) | Track intersection contours and shrink intersecting regions |
| Discrete untangling | Ye et al. (2017) · [A Unified Cloth Untangling Framework Through Discrete Collision Detection](https://doi.org/10.1111/cgf.13287) | Use discrete queries to handle different types of cloth tangles uniformly |
| Implicit layering | Buffet et al. (2019) · [Implicit untangling: a robust solution for modeling layered clothing](https://doi.org/10.1145/3306346.3323010) | Recover the inside-to-outside order of garment layers |
| Convergence criteria | Cha, Ko (2022) · [Tanglement Resolution in Clothing Simulation with Explicit Convergence](https://doi.org/10.1109/TVCG.2020.3039566) | Resolve residual intersections using an explicit measure of progress |
| Interior paths | Chen et al. (2023) · [Shortest Path to Boundary for Self-Intersecting Meshes](https://doi.org/10.1145/3592136) | Compute shortest paths to the boundary inside self-intersecting solids |
| Mesh repair | Jang et al. (2025) · [Instant Self-Intersection Repair for 3D Meshes](https://doi.org/10.1145/3731427) | Repair existing self-intersections in 3D meshes |
| Surface repulsion | Minarčík et al. (2026) · [Untangling Surfaces via Shape and Mesh Repulsion](https://doi.org/10.1145/3811382) | Combine shape and mesh repulsion to resolve intersections |
| Rigid-body layout | Dou et al. (2026) · [S4R: Scaling for Rigid-Body Interpenetration Resolution](https://frank-zy-dou.github.io/projects/S4R/index.html) | Gradually restore body sizes from a scaled-down feasible configuration |
| Global intersection analysis | He et al. (2026) · [Type-Free Global Intersection Analysis with Linear Displacement Fields](https://chengzhuuwu.github.io/publication/siggraph-asia-2026-untangling/) | Use a linear displacement field to select support points along intersections and construct an untangling response |

**Researchers**  [Hyeong-Seok Ko](people.md#p-ko-hyeong-seok)

**See also**  [Contact, thickness and untangling](cloth.md#contact-thickness-and-untangling) · [Articulated systems](rigid.md#articulated-dynamics-and-contact-solvers)

## Incremental potential contact (IPC)

### Computational steps

| Stage | Key quantities | Checks |
| --- | --- | --- |
| Initialization | Object separation, shell thickness, and signed element volumes | Classical logarithmic barriers require a strictly feasible start. For initial intersections, first apply [configuration repair](#intersection-curves-sidedness-and-untangling) |
| Incremental potential | Inertial prediction, internal energy, external forces, normal barriers, and frictional dissipation | Scaling for the chosen time discretization, activation distance, and minimum feasible distance |
| Candidates and derivatives | Point–triangle and edge–edge pairs, including degenerate point–edge and point–point cases | Feature switches, mollification of nearly parallel edges, and double counting |
| Search direction | Newton or approximate second-order system | Distinguish derivatives of the original potential from positive definite approximations used to compute search directions |
| Safe step size | Trajectory CCD, element volume bounds, and energy line search | Check surface intersections, volume inversion, step feasibility, and sufficient decrease separately |
| Friction updates | Normal load, tangent plane basis, and relative displacement | Refresh rate of lagged quantities, regularization speed, and creep at rest |

**Research groups**  [NYU Geometric Computing Lab](people.md#g-nyu-gcl)

### Literature and implementations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| IPC | Li et al. (2020) · [Incremental potential contact: intersection-and inversion-free, large-deformation dynamics](https://ipc-sim.github.io/) | Incorporate contact barriers and feasible line search into large-deformation time stepping |
| Codimensional IPC (C-IPC) | Li et al. (2021) · [Codimensional incremental potential contact](https://ipc-sim.github.io/C-IPC/) | Thickness, strain limiting, and mixed contact between curves and sheets |
| Rigid IPC | Ferguson et al. (2021) · [Intersection-free rigid body dynamics](https://ipc-sim.github.io/rigid-ipc/) | Account for nonlinear rotations and contact feasibility |
| Medial axis proxies | Lan et al. (2021) · [Medial IPC: accelerated incremental potential contact with medial elastics](https://doi.org/10.1145/3450626.3459753) | Reduce the number of contact primitives with a medial axis approximation |
| Affine bodies | Lan et al. (2022) · [Affine body dynamics: fast, stable and intersection-free simulation of stiff materials](https://research.adobe.com/publication/affine-body-dynamics-fast-stable-and-intersection-free-simulation-of-stiff-materials/) | Use low-dimensional affine parameters to retain a linear relationship between vertex trajectories and state |
| Remeshing | Ferguson et al. (2023) · [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | Adapt the discretization and contact representation during the nonlinear solve |
| Convergent discretization | Li et al. (2023) · [Convergent Incremental Potential Contact](https://arxiv.org/abs/2307.15908) | Relate the continuous contact potential and its quadrature to mesh refinement |
| Geometric potentials | Huang et al. (2025) · [Geometric Contact Potential](https://doi.org/10.1145/3731142) | Construct contact potentials from local geometry and contact directions |
| Offset surfaces | Chen et al. (2025) · [Offset Geometric Contact](https://doi.org/10.1145/3731205) | Incorporate offset surfaces into geometric contact |
| Extremum sums | Sichetti et al. (2026) · [Extremum Sum Proximity Potential](https://courant.nyu.edu/gcl/papers/2026-esp.pdf) | Construct a proximity potential from critical values of the distance function and handle feature transitions |

### Parallel optimization and barrier-free methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Projective dynamics | Lan et al. (2022) · [Penetration-free projective dynamics on the GPU](https://doi.org/10.1145/3528223.3530069) | Local–global GPU updates with nonpenetration constraints |
| Local second-order methods | Lan et al. (2023) · [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | Update hyperelasticity and contact over vertex neighborhoods |
| Gauss–Newton | Huang et al. (2024) · [GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy](https://hku-cg.github.io/publication/gipc-2024/) | Approximate second-order barrier terms to reduce local matrix computations on the GPU |
| Non-distance barriers | Lan et al. (2024) · [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://arxiv.org/abs/2403.19272) | Barrier functions and subspace reuse for cloth contact |
| Augmented Lagrangian | Guo et al. (2024) · [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | Coordinate multiplier and barrier updates on the GPU |
| Cubic barriers | Ando (2024) · [A Cubic Barrier with Elasticity-Inclusive Dynamic Stiffness](https://doi.org/10.1145/3687908) | Account for local elasticity when adjusting contact stiffness |
| Rigid–deformable contact | Huang et al. (2025) · [StiffGIPC: Advancing GPU IPC for Stiff Affine-Deformable Simulation](https://doi.org/10.1145/3735126) | GPU contact solves for stiff affine and deformable bodies |
| Projection error | Longva et al. (2026) · [Pitfalls of Projection: A study of Newton-type solvers for incremental potentials](https://doi.org/10.1145/3829351) | Compare curvature corrections in Newton iterations for incremental potentials |
| Barrier-free methods | Zheng et al. (2026) · [Robust and Efficient Penetration-Free Elastodynamics without Barriers](https://simulation-intelligence.github.io/barrier-free/) | Update multipliers adaptively to enforce nonpenetration. See also the [erratum](https://doi.org/10.1145/3839111) |
| Partitioning and displacement clipping | Chen et al. (2026) · [Divide and Truncate: A Penetration and Inversion Free Framework for Coupled Multi-physics System](https://doi.org/10.1145/3799902.3811143) | Clip displacements within mutually exclusive regions to limit both penetration and element inversion |
| GPU algebraic coarsening | Wang et al. (2026) · [AGIPC: Adaptive In-Solve Algebraic Coarsening for GPU IPC](https://doi.org/10.1145/3799902.3811199) | Adapt coarse regions to Green strain increments and build a reduced linear system through affine embedding |
| Compiling contact energies | Tang et al. (2026) · [YASPS: A Symbolic Framework for Extensible, High-Performance IPC Simulation](https://doi.org/10.1145/3811327) | Generate derivatives and evaluation code for contact terms from symbolic energy definitions |

**Researchers**  [Anka He Chen](people.md#p-chen-anka)

### Contact potentials and gradients

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Multibody inverse problems | Geilinger et al. (2020) · [ADD: analytically differentiable dynamics for multi-body systems with frictional contact](https://doi.org/10.1145/3414685.3417766) | Analytically differentiate multibody dynamics, deformation, and frictional contact |
| Dry friction in cloth | Li et al. (2022) · [DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | Backpropagate through sticking, sliding, and separation branches |
| Time of impact | Zhong et al. (2023) · [Improving Gradient Computation for Differentiable Physics Simulation with Contacts](https://proceedings.mlr.press/v211/zhong23a.html) | Analyze gradient errors from changes in first impact time and contact normals |
| Time-varying contact | Huang et al. (2024) · [Differentiable solver for time-dependent deformation problems with contact](https://huangzizhou.github.io/research/diffipc.html) | Apply adjoint differentiation across time steps to deformation problems with contact |

**Researchers**  [Zachary Ferguson](people.md#p-ferguson-zachary) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Timothy Langlois](people.md#p-langlois-timothy) · [Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Denis Zorin](people.md#p-zorin-denis)

**Research groups**  [Carnegie Mellon Graphics](people.md#g-cmu)

**See also**  [Differentiable simulation](inverse.md#differentiable-simulation) · [Finite elements](solids.md#finite-element-method-fem) · [Time integration and stability](integration.md#time-integration-and-stability)

## Contact across media

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Eulerian solids | Levin et al. (2011) · [Eulerian solid simulation with contact](https://doi.org/10.1145/2010324.1964931) | Solid velocities, reference maps, and contact on a background grid |
| Material points for thin structures | Jiang et al. (2017) · [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | Use anisotropic elastoplasticity to model friction among cloth, knits, and hair |
| Material points for shells | Guo et al. (2018) · [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | Transfer shell motion to a background grid and resolve friction |
| Hybrid material points | Han et al. (2019) · [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://stephaniewang.page/files/hybrid_mpm_paper.pdf) | Compute internal forces on a Lagrangian mesh and handle self-contact and cross-material interactions on an Eulerian grid |
| Monolithic fluid–solid coupling | Takahashi, Batty (2020) · [Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling](https://doi.org/10.1145/3414685.3417798) | Solve pressure, viscosity, and contact in a single system |
| Granular friction | Takahashi, Batty (2021) · [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | Incorporate friction between granular media and other materials into a joint optimization |
| Fluid–solid contact proxies | Xie et al. (2023) · [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | Use proxy variables to separate internal fluid and solid solves from interface interactions |
| SPH and rigid bodies | Probst, Teschner (2023) · [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | Solve for fluid motion, rigid bodies, contact, and friction jointly |
| Impact sound | Zheng, James (2011) · [Toward high-quality modal contact sound](https://doi.org/10.1145/2010324.1964933) | Excite structural modes through contact to reconstruct impact responses |

**Researchers**  [Doug L. James](people.md#p-james-doug)

**See also**  [Material point method](mpm.md#material-point-method-mpm) · [Boundaries and coupling](sph.md#viscosity-boundaries-and-coupling) · [Interfaces and topology changes](coupling.md#interfaces-boundaries-and-topology-changes) · [From motion to sound](sound.md#from-motion-to-sound)

## Friction and validation

### Evaluation

| Test case | Controlled variables | Measurements |
| --- | --- | --- |
| Broad-phase stress test | Size distribution, motion coherence, object density, and update method | Counts of missed true pairs and candidate pairs, tree construction and traversal times, and peak memory |
| Continuous collision detection | Coplanarity, near tangency, parallel edges, high speeds, and nonzero thickness | Missed collisions, conservative false positives, first impact time error, and shortest feasible step |
| Single-ball rebound and oblique impact | Incidence angle, coefficient of restitution, time step, and mass ratio | Normal restitution, angular momentum, impulse, and energy change |
| Inclined plane and cylinder wrap | Static and kinetic friction, slope, wrap angle, and mesh orientation | Slip threshold, drift while sticking, tangential force, and sliding dissipation |
| Impact chains and multilayer stacks | Contact order, object count, warm start, and iteration limit | Complementarity residual, velocity jitter, impulse distribution, and penetration |
| Elastic indenter | Curvature, mesh, load, and contact parameters | Contact patch area, pressure distribution, net force error, and mesh convergence |
| Folding thin sheets | Physical thickness, activation distance, time step, and barrier stiffness | Minimum separation, intersection curve length, frictional dissipation, and time spent on CCD and solving |
| Derivatives | Test perturbations within a fixed contact branch and across branches separately | Directional differences, one-sided differences, first contact time error, and adjoint residual |

## Surveys, implementations and benchmarks

### Books, courses and surveys

- Johnson (1985) · [Contact Mechanics](https://www.cambridge.org/core/books/contact-mechanics/E3707F77C2EBCE727C3911AFBD2E4AC2)
- Jiménez et al. (2001) · [3D Collision Detection: A Survey](https://www.sciencedirect.com/science/article/pii/S0097849300001308)
- Ericson (2005) · [Real-Time Collision Detection](https://realtimecollisiondetection.net/)
- Teschner et al. (2005) · [Collision Detection for Deformable Objects](https://diglib.eg.org/items/120c9eda-8557-4563-b6df-5e3fa976a3e1)
- Andrews et al. (2022) · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/)
- Le Lidec et al. (2024) · [Contact Models in Robotics: A Comparative Analysis](https://arxiv.org/abs/2304.06372)

### Implementations and datasets

| Topic | Resources |
| --- | --- |
| Distances and primitives | [OpenGJK](https://www.mattiamontanari.com/opengjk/) · [FCL](https://github.com/flexible-collision-library/fcl) · [libccd](https://github.com/danfis/libccd) |
| Broad phase and CCD | [Broadmark](https://github.com/ppgia-unifor/Broadmark) · [Paper](https://doi.org/10.1111/cgf.13884) · [Tight Inclusion and query data](https://continuous-collision-detection.github.io/tight_inclusion/) · [Scalable CCD and time-of-impact data](https://continuous-collision-detection.github.io/scalable_ccd/) |
| Response models | [ContactBench](https://github.com/Simple-Robotics/contactbench) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) · [Drake Hydroelastic Contact](https://drake.mit.edu/doxygen_cxx/group__hydroelastic__user__guide.html) · [MuJoCo](https://mujoco.org/) · [Bullet](https://github.com/bulletphysics/bullet3) |
| Feasible contact | [IPC](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [C-IPC](https://github.com/ipc-sim/Codim-IPC) · [GPU IPC](https://github.com/KemengHuang/GPU_IPC) · [GCP Toolkit](https://github.com/geometryprocessing/GCP-toolkit) |
| Measurements and perception | [Thin structures and frictional contact experiments](https://doi.org/10.1145/3450626.3459931) · [Collision perception experiments](https://www.cs.cmu.edu/~psar/info/apgv08_scenario.pdf) |

**Index**  [Deformable body and contact software](software.md#deformables-and-contact) · [Topic-specific courses](courses.md#specialized-courses-and-talks)

[Problem index](#problem-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
