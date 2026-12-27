# Cloth, shells, rods and hair

[中文](../cloth.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Books and surveys](#books-and-surveys) · [Courses and software](#courses-and-software) · [Multiscale representations and material validation](#multiscale-representations-and-material-validation) · [Researchers and groups](people.md)

[Cloth and thin shells](#cloth-and-thin-shells) · [Integration, strain limiting and detail](#integration-strain-limiting-and-detail) · [Contact, thickness and untangling](#contact-thickness-and-untangling) · [Yarn and textiles](#yarn-and-textiles) · [Rods and hair](#rods-and-hair) · [Garments, calibration and learning](#garments-calibration-and-learning) · [Multiscale representations and material validation](#multiscale-representations-and-material-validation) · [Literature, code and data](#literature-code-and-data)

## Problem index

| Systems and tasks | Methods |
| --- | --- |
| Drape, stretch, shear, and bending | [Particles, springs and membranes](#particles-springs-and-membranes) · [Shell energies and curvature](#shell-energies-and-curvature) |
| Stiff materials, large time steps, fine wrinkles, and tearing | [Implicit updates and projection](#implicit-updates-and-projection) · [Mesh adaptation and solver scalability](#mesh-adaptation-and-solver-scalability) · [Wrinkles, folds and failure](#wrinkles-folds-and-failure) |
| Multilayer tangles, friction, self-collision, and liquids | [Preventing penetration and resolving initial intersections](#preventing-penetration-and-resolving-initial-intersections) · [Friction and parallel collision handling](#friction-and-parallel-collision-handling) · [Sheets coupled to other media](#sheets-coupled-to-other-media) |
| Knitting, weaving, loop topology, and homogenization | [Yarn dynamics](#yarn-dynamics) · [Stitches and fabrication](#stitches-and-fabrication) · [Homogenization and geometric reconstruction](#homogenization-and-geometric-reconstruction) |
| Twist, curl, sliding, clumping, and wet hair | [Centerlines, cross sections and material frames](#centerlines-cross-sections-and-material-frames) · [Hair geometry and rest shapes](#hair-geometry-and-rest-shapes) · [Hair bundles, friction and liquids](#hair-bundles-friction-and-liquids) |
| Pattern design, parameter identification, and dressing characters | [Patterns and seams](#patterns-and-seams) · [Capture, materials and inverse problems](#capture-materials-and-inverse-problems) · [Reduction, detail transfer and prediction](#reduction-detail-transfer-and-prediction) |
| Measurement scales, benchmarks, and errors | [Multiscale representations and material validation](#multiscale-representations-and-material-validation) |
| References, courses, implementations, and measurements | [Books and surveys](#books-and-surveys) · [Courses and software](#courses-and-software) |

## Cloth and thin shells

### Particles, springs and membranes

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Geometric draping | Weil (1986) · [The Synthesis of Cloth Objects](https://www.cs.drexel.edu/~deb39/Classes/Papers/p49-weil.pdf) | Construct cloth surfaces from suspension points and catenaries |
| Continuum elasticity | Terzopoulos et al. (1987) · [Elastically deformable models](https://authors.library.caltech.edu/records/xreq5-2e928) | Stretching and bending energies on parametric surfaces |
| Woven cloth drape | Breen et al. (1994) · [Predicting the drape of woven cloth using interacting particles](https://doi.org/10.1145/192161.192259) | Particle interactions and measurements of fabric bending |
| Spring strain limiting | Provot (1995) · [Deformation Constraints in a Mass-Spring Model to Describe Rigid Cloth Behaviour](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | Correct the lengths of overstretched springs |
| Warp and weft | Bourguignon, Cani (2000) · [Controlling Anisotropy in Mass-Spring Systems](https://doi.org/10.1007/978-3-7091-6344-3_9) | Control directional material stiffness in a spring network |
| Buckling | Choi, Ko (2002) · [Stable but responsive cloth](https://doi.org/10.1145/566654.566624) | Distinguish tensile and compressive responses to handle buckling under compression |
| Nonlinear stretch | Volino et al. (2009) · [A simple approach to nonlinear tensile stiffness for accurate cloth simulation](https://doi.org/10.1145/1559755.1559762) | Incorporate measured tensile curves into internal cloth forces |
| Finite element reformulation | Kim (2020) · [A Finite Element Formulation of Baraff‐Witkin Cloth](https://doi.org/10.1111/cgf.14111) | Compute derivatives of warp and weft stretch and shear energies from the deformation gradient |

### Shell energies and curvature

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Discrete shells | Grinspun et al. (2003) · [Discrete Shells](https://authors.library.caltech.edu/records/nagsj-q9097) | Rest dihedral angles, bending, and in-plane deformation on triangle meshes |
| Folds and wrinkles | Bridson et al. (2003) · [Simulation of Clothing with Folds and Wrinkles](https://graphics.stanford.edu/papers/cloth2003/) | Shape garment folds through relative bending between adjacent triangles |
| Isometric bending | Bergou et al. (2006) · [A Quadratic Bending Model for Inextensible Surfaces](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf) | Precompute a quadratic bending operator under an approximate isometry assumption |
| Unified treatment across dimensions | Martin et al. (2010) · [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | Use a common elasticity formulation for rods, shells, and solids |
| Bending stability | Wang et al. (2023) · [Stable Discrete Bending by Analytic Eigensystem and Adaptive Orthotropic Geometric Stiffness](https://doi.org/10.1145/3618372) | Analyze the eigensystem of the bending energy Hessian and correct directions of negative curvature |
| Kirchhoff–Love shells | Wen, Barbič (2023) · [Kirchhoff-Love Shells with Arbitrary Hyperelastic Materials](https://doi.org/10.1145/3618405) | Derive thin-shell response from three-dimensional hyperelastic constitutive laws |
| Independent director fields | Löschner et al. (2024) · [Curved Three‐Director Cosserat Shells with Strong Coupling](https://doi.org/10.1111/cgf.15183) | Strongly coupled three-director Cosserat representation for curved shells |
| Higher-order continuity | Meng et al. (2026) · [Efficient B-Spline Finite Elements for Cloth Simulation](https://simulation-intelligence.github.io/BS-Cloth/) | Compute in-plane deformation and curvature using B-spline basis functions |
| Discrete bending tests | Chen et al. (2026) · [Better Bending: Analysis, Construction and Verification of Discrete Bending Models for Kirchhoff-Love Shells](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) | Compare curvature discretizations, model construction, and convergence behavior |
| Through-thickness response | Chen et al. (2026) · [Beyond Kirchhoff-Love: A Volumetric Approach to Thin-Shell Mechanics](https://doi.org/10.1145/3842535) | Use a volumetric model to capture deformations beyond conventional Kirchhoff–Love assumptions |

**Researchers**  [David Baraff](people.md#p-baraff-david) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Rahul Narain](people.md#p-narain-rahul) · [Camille Schreck](people.md#p-schreck-camille) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Bin Wang](people.md#p-wang-bin) · [Andrew Witkin](people.md#p-witkin-andrew) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**Research groups**  [Pixar Research](people.md#g-pixar)

**See also**  [Elements and numerical integration](solids.md#elements-and-numerical-integration) · [Physical models and geometric representations](models.md#physical-models-and-geometric-representations)

## Integration, strain limiting and detail

### Implicit updates and projection

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Implicit integration | Baraff, Witkin (1998) · [Large steps in cloth simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | Linearize internal forces and modify conjugate gradient iterations to preserve prescribed vertex constraints |
| Inextensibility | Goldenthal et al. (2007) · [Efficient simulation of inextensible cloth](https://doi.org/10.1145/1276377.1276438) | Project onto nonlinear constraints after the velocity update |
| Position projection | Müller et al. (2007) · [Position Based Dynamics](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | Correct positions using distance, bending, and collision constraints |
| Multiresolution strain limiting | Wang et al. (2010) · [Multi-resolution isotropic strain limiting](https://doi.org/10.1145/1882261.1866182) | Bound in-plane principal stretches using singular values and propagate corrections across levels |
| Local–global spring solvers | Liu et al. (2013) · [Fast simulation of mass-spring systems](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html) | Update spring directions locally and solve for positions globally |
| Projective dynamics | Bouaziz et al. (2014) · [Projective dynamics: fusing constraint projections for fast simulation](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html) | Combine constraint projections with inertial energy in a single update |
| Directional strain limiting | Ma et al. (2015) · [Anisotropic Strain Limiting for Quadrilateral and Triangular Cloth Meshes](https://doi.org/10.1111/cgf.12689) | Bound warp and weft strains separately on triangles and quadrilaterals |
| Compliance | Macklin et al. (2016) · [XPBD: Position-Based Simulation of Compliant Constrained Dynamics](https://mmacklin.com/xpbd.pdf) | Accumulate multipliers and scale compliance with the time step |

**Researchers**  [Sofien Bouaziz](people.md#p-bouaziz-sofien) · [Tiantian Liu](people.md#p-liu-tiantian) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

### Mesh adaptation and solver scalability

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Anisotropic refinement | Narain et al. (2012) · [Adaptive anisotropic remeshing for cloth simulation](https://escholarship.org/uc/item/5s1775xd) | Refine or coarsen triangles based on curvature, velocity, and contact |
| Multigrid | Tamstorf et al. (2015) · [Smoothed aggregation multigrid for cloth simulation](https://doi.org/10.1145/2816795.2818081) | Aggregate fine-grid degrees of freedom and smooth interpolation operators to solve cloth stiffness systems |
| Moving parameterizations | Weidner et al. (2018) · [Eulerian-on-lagrangian cloth simulation](https://doi.org/10.1145/3197517.3201281) | Allow local coordinates to move relative to the material on a Lagrangian cloth surface |
| Submillimeter wrinkles | Wang (2021) · [GPU-based simulation of cloth wrinkles at submillimeter levels](https://doi.org/10.1145/3450626.3459787) | Solve high-resolution cloth dynamics in parallel on the GPU |
| Multilevel preconditioning | Wu et al. (2022) · [A GPU-based multilevel additive schwarz preconditioner for cloth and deformable body simulation](https://doi.org/10.1145/3528223.3530085) | Apply additive Schwarz updates to local subdomains on the GPU |
| Progressive statics | Zhang et al. (2022) · [Progressive Simulation for Cloth Quasistatics](https://doi.org/10.1145/3550454.3555510) | Solve for equilibrium configurations from coarse to fine |
| Progressive dynamics | Zhang et al. (2024) · [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | Change resolution during simulation and transfer motion states across levels |
| CPU domain decomposition | Lu et al. (2025) · [High-performance CPU Cloth Simulation Using Domain-decomposed Projective Dynamics](https://doi.org/10.1145/3731182) | Run projective dynamics solves in parallel across subdomains |

### Wrinkles, folds and failure

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Detail synthesis | Rohmer et al. (2010) · [Animation wrinkling: augmenting coarse cloth simulations with realistic-looking wrinkles](https://doi.org/10.1145/1882261.1866183) | Generate local wrinkles from coarse mesh deformation |
| Embedded thin shells | Rémillard, Kry (2013) · [Embedded thin shells for wrinkle simulation](https://doi.org/10.1145/2461912.2462018) | Bind fine-scale bending to low-resolution motion |
| Folding and crumpling | Narain et al. (2013) · [Folding and crumpling adaptive sheets](https://doi.org/10.1145/2461912.2462010) | Represent concentrated curvature and plastic creases adaptively |
| Tearing | Pfaff et al. (2014) · [Adaptive tearing and cracking of thin sheets](https://doi.org/10.1145/2601097.2601132) | Remesh near the crack tip and separate the sheet along the propagation path |
| Developable paper | Schreck et al. (2015) · [Nonsmooth Developable Geometry for Interactively Animating Paper Crumpling](https://doi.org/10.1145/2829948) | Represent wrinkles and fold lines with nonsmooth developable geometry |
| Fine wrinkles on coarse shells | Chen et al. (2021) · [Fine Wrinkling on Coarsely Meshed Thin Shells](https://doi.org/10.1145/3462758) | Represent subgrid wrinkles separately from the base mesh |
| Wrinkle fields | Chen et al. (2023) · [Complex Wrinkle Field Evolution](https://doi.org/10.1145/3592397) | Track the spatial evolution of complex wrinkles with field variables |
| Persistent wrinkles | Gong et al. (2025) · [Cloth Animation with Time‐dependent Persistent Wrinkles](https://doi.org/10.1111/cgf.70031) | Use loading history to model wrinkles forming and fading over time |
| Dynamic wrinkling | Kumar et al. (2026) · [Dynamic Wrinkling on Coarsely Meshed Cloth](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70564) | Update a coarse base surface and a time-varying wrinkle distribution together |

**See also**  [Constraints, projections, and optimization](integration.md#constraints-projection-and-optimization) · [Fracture and cutting](solids.md#fracture-and-cutting) · [Multilevel and parallel computing](solvers.md#reduction-adaptivity-and-parallel-computing)

## Contact, thickness and untangling

### Preventing penetration and resolving initial intersections

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Self-collision | Bridson et al. (2002) · [Robust treatment of collisions, contact and friction for cloth animation](https://graphics.stanford.edu/papers/cloth-sig02/) | Short-range repulsion, continuous collision detection, and an impact-zone fallback |
| Intersection contours | Baraff et al. (2003) · [Untangling cloth](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf) | Use global intersection curves and region information to distinguish inside from outside after surfaces cross |
| Discrete detection | Ye et al. (2017) · [A Unified Cloth Untangling Framework Through Discrete Collision Detection](https://doi.org/10.1111/cgf.13287) | Use discrete collision queries to organize several types of untangling operations |
| Layered dressing | Buffet et al. (2019) · [Implicit untangling: a robust solution for modeling layered clothing](https://doi.org/10.1145/3306346.3323010) | Represent layer relationships implicitly to resolve initial intersections between garments |
| Explicit convergence | Cha, Ko (2022) · [Tanglement Resolution in Clothing Simulation with Explicit Convergence](https://doi.org/10.1109/TVCG.2020.3039566) | Track progress and termination criteria when resolving existing tangles |
| Codimensional contact | Li et al. (2021) · [Codimensional incremental potential contact](https://ipc-sim.github.io/C-IPC/) | Prescribe minimum separation for sheets, curves, and points and combine strain limiting with additive CCD |
| Global intersection analysis | He et al. (2026) · [Type-Free Global Intersection Analysis with Linear Displacement Fields](https://chengzhuuwu.github.io/publication/siggraph-asia-2026-untangling/) | Use a linear displacement field to select support points along intersections and construct an untangling response |

### Friction and parallel collision handling

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Body–cloth interaction | Chen et al. (2013) · [Modeling friction and air effects between cloth and deformable bodies](https://doi.org/10.1145/2461912.2461941) | Friction and trapped air between garments and a deformable body |
| Adaptive meshes | Li et al. (2018) · [An implicit frictional contact solver for adaptive cloth simulation](https://doi.org/10.1145/3197517.3201308) | Solve frictional contact implicitly on adaptive cloth meshes |
| Incremental collision handling | Tang et al. (2018) · [I-cloth: incremental collision handling for GPU-based interactive cloth simulation](https://min-tang.github.io/ICloth/index.html) | Update collision candidates using motion coherence across successive iterations |
| Multi-GPU simulation | Li et al. (2020) · [P-cloth: interactive complex cloth simulation on multi-GPU systems using dynamic matrix assembly and pipelined implicit integrators](https://doi.org/10.1145/3414685.3417763) | Distribute collision handling and numerical solves across cloth subdomains |
| Dry friction projection | Ly et al. (2020) · [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | Incorporate contact velocities and Coulomb friction into local–global iterations |
| Contact in thin structures | Daviet (2020) · [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | Handle large numbers of local friction constraints for slender nodal structures |
| Barriers and subspaces | Lan et al. (2024) · [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://arxiv.org/abs/2403.19272) | Reduce GPU iteration cost with non-distance barriers and subspace reuse |

### Sheets coupled to other media

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Two-way pressure coupling | Guendelman et al. (2005) · [Coupling water and smoke to thin deformable and rigid shells](https://doi.org/10.1145/1073204.1073299) | Handle deformable thin boundaries and reaction forces on water and smoke grids |
| Viscous sheets | Batty et al. (2012) · [Discrete viscous sheets](https://doi.org/10.1145/2185520.2185609) | Relate sheet stretching and bending rates to viscous dissipation |
| Material point contact | Jiang et al. (2017) · [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | Use anisotropic elastoplasticity to model friction among cloth, knits, and hair |
| Material points for shells | Guo et al. (2018) · [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | Transfer thin-shell motion and contact interactions through a background grid |
| Acoustic radiation from shells | Chadwick et al. (2009) · [Harmonic shells: a practical nonlinear sound model for near-rigid thin shells](https://doi.org/10.1145/1618452.1618465) | Use nonlinear shell vibrations to capture frequency coupling after impact |
| Cloth sound | An et al. (2012) · [Motion-driven concatenative synthesis of cloth sounds](https://doi.org/10.1145/2185520.2185598) | Retrieve and concatenate cloth sound clips from motion signals |
| Wet cloth | Fei et al. (2018) · [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | Couple absorption into fabric, surface liquid, and free liquid |
| Magnetic actuation | Chen et al. (2022) · [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | Drive thin-shell deformation through a magnetization distribution and an external field |

**Researchers**  [Rook Bridson](people.md#p-bridson-rook) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Hyeong-Seok Ko](people.md#p-ko-hyeong-seok) · [Lei Lan](people.md#p-lan-lei) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [Min Tang](people.md#p-tang-min)

**See also**  [Continuous collision detection](contact.md#geometric-queries) · [Incremental potential contact](contact.md#incremental-potential-contact-ipc) · [Hair, fabric and porous media](fluids.md#hair-fabric-and-porous-media) · [Material point method](mpm.md#material-point-method-mpm) · [Wet fibers and porous media](coupling.md#wet-fibers-and-porous-media) · [Particle boundaries for thin shells](sph.md#walls-and-open-boundaries)

## Yarn and textiles

### Yarn dynamics

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Knitted fabrics | Kaldor et al. (2008) · [Simulating knitted cloth at the yarn level](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html) | Discretize bending, stretch, friction, and self-contact along yarn paths |
| Contact linearization | Kaldor et al. (2010) · [Efficient yarn-based cloth with adaptive contact linearization](https://doi.org/10.1145/1778765.1778842) | Adapt linearization and update frequency to the contact state |
| Woven fabrics | Cirio et al. (2014) · [Yarn-level simulation of woven cloth](https://doi.org/10.1145/2661229.2661279) | Model yarn bending and relative slip at warp–weft crossings |
| Periodic cells | Leaf et al. (2018) · [Interactive design of periodic yarn-level cloth patterns](https://doi.org/10.1145/3272127.3275105) | Edit repeating yarn patterns and relax them under periodic boundary conditions |
| Nodal bending | Pizana et al. (2020) · [A Bending Model for Nodal Discretizations of Yarn‐Level Cloth](https://doi.org/10.1111/cgf.14112) | Construct bending forces for nodal yarn models |
| Mixed resolution | Casafranca et al. (2020) · [Mixing Yarns and Triangles in Cloth Simulation](https://doi.org/10.1111/cgf.13915) | Connect local regions of explicit yarns to triangular shells |
| Calibration against physical samples | Sperl et al. (2022) · [Estimation of yarn-level simulation models for production fabrics](https://doi.org/10.1145/3528223.3530167) | Estimate yarn models from commercial fabric samples |
| Interactive knitting | Yuan et al. (2026) · [Interactive Yarn-level Knitwear with Nested Douglas-Rachford Splitting](https://doi.org/10.1145/3811277) | Use nested Douglas–Rachford splitting to handle coupled yarn constraints |

### Stitches and fabrication

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Stitch meshes | Yuksel et al. (2012) · [Stitch meshes for modeling knitted clothing with yarn-level detail](https://research.cs.cornell.edu/stitchmeshes/) | Generate loop connectivity from mesh faces and stitch templates |
| Machine knitting compilers | McCann et al. (2016) · [A compiler for 3D machine knitting](https://doi.org/10.1145/2897824.2925940) | Compile high-level knitting operations into machine instructions |
| Stitch layout | Wu et al. (2018) · [Stitch meshing](https://doi.org/10.1145/3197517.3201360) | Generate a stitch mesh aligned with a target surface |
| Knittability | Wu et al. (2019) · [Knittable Stitch Meshes](https://kuiwuchn.github.io/stitchmodeling) | Construct machine-knittable connections at row transitions, seams, and short rows |
| Elasticity distribution | Liu et al. (2021) · [Knitting 4D garments with elasticity controlled for body motion](https://doi.org/10.1145/3450626.3459868) | Distribute local knit elasticity according to body motion |
| Nonlocal knitting | Sperl, Kim (2026) · [Stitch Graphs for Interactive Modeling of Non-Local Knit Topologies](https://doi.org/10.1145/3842556) | Edit loop connections across neighborhoods using a stitch graph |

### Homogenization and geometric reconstruction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| From yarns to shells | Sperl et al. (2020) · [Homogenized yarn-level cloth](https://doi.org/10.1145/3386569.3392412) | Fit a macroscopic fabric energy to the deformation response of a yarn unit cell |
| Mesoscale geometry | Sperl et al. (2021) · [Mechanics-aware deformation of yarn pattern geometry](https://doi.org/10.1145/3450626.3459816) | Reconstruct yarn patterns that satisfy mechanical constraints from macroscopic deformation |
| Neural homogenization | Feng et al. (2024) · [Neural-Assisted Homogenization of Yarn-Level Cloth](https://wanghmin.github.io/publication/feng-2024-nah/) | Use a surrogate model to map yarn unit cells to effective constitutive laws |
| Volumetric homogenization | Yuan et al. (2024) · [Volumetric Homogenization for Knitwear Simulation](https://doi.org/10.1145/3687911) | Convert the mesoscale response of thick knits into a volumetric material model |
| Real-time reconstruction | Huang et al. (2025) · [Real-Time Knit Deformation and Rendering](https://kuiwuchn.github.io/rtstitch.html) | Generate yarn geometry for rendering from stitch-level deformation |

**Researchers**  [Kui Wu](people.md#p-wu-kui) · [Cem Yuksel](people.md#p-yuksel-cem)

**See also**  [Materials and constitutive laws](learning.md#materials-and-constitutive-laws) · [Choosing materials and representations](solids.md#choosing-materials-and-representations)

## Rods and hair

### Centerlines, cross sections and material frames

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Discrete elastic rods | Bergou et al. (2008) · [Discrete elastic rods](https://www.cs.columbia.edu/cg/rods/) | Separate bending and twist with parallel transport frames and material twist angles |
| Viscous threads | Bergou et al. (2010) · [Discrete viscous threads](https://www.cs.columbia.edu/cg/threads/) | Update the cross section as the thread stretches and discretize dissipation from stretching, bending, and twisting |
| Continuous curvature | Casati, Bertails-Descoubes (2013) · [Super space clothoids](https://doi.org/10.1145/2461912.2461962) | Represent curvature and torsion along arc length with spatial clothoids |
| Cosserat projection | Soler et al. (2018) · [Cosserat Rods with Projective Dynamics](https://doi.org/10.1111/cgf.13519) | Constrain stretch, shear, bending, and twist through centerline positions and cross-section orientations |
| Rod vibrations | Schweickart et al. (2017) · [Animating elastic rods with sound](https://doi.org/10.1145/3072959.3073680) | Generate synchronized sound from nonlinear rod vibrations while accounting for large displacements and dispersion |
| Stiff chains | Deul et al. (2018) · [Direct Position‐Based Solver for Stiff Rods](https://doi.org/10.1111/cgf.13326) | Exploit the chain structure of a rod to solve position constraints directly |
| Sliding contact | Sánchez-Banderas et al. (2020) · [Robust eulerian-on-lagrangian rods](https://doi.org/10.1145/3386569.3392489) | Move discrete points along material coordinates to track sliding contact locations |
| Inextensible rods | Zhao et al. (2022) · [Efficient and Stable Simulation of Inextensible Cosserat Rods by a Compact Representation](https://doi.org/10.1111/cgf.14701) | Compact discretization and length constraints |
| Kirchhoff rods | Hafner, Bickel (2023) · [The Design Space of Kirchhoff Rods](https://doi.org/10.1145/3606033) | Design equilibrium rod shapes using the centerline and material frames |
| Nonlinear materials | Chen et al. (2025) · [ANIME-Rod: Adjustable Nonlinear Isotropic Materials for Elastic Rods](https://doi.org/10.1145/3731208) | Tunable nonlinear isotropic constitutive laws for rods |
| Orientation optimization | Hsu et al. (2025) · [Stable Cosserat Rods](https://jerryhsu.io/projects/StableCosseratRods/) | Separate position and quaternion updates to handle high stiffness and large time steps |
| Strain splitting | Zhang, Ren (2026) · [Recovering Projective Dynamics: Strain‐Based ADMM for Cosserat Rod Simulation](https://doi.org/10.1111/cgf.70641) | Use strain as an auxiliary variable in an ADMM solver for Cosserat rods |

**Researchers**  [Basile Audoly](people.md#p-audoly-basile) · [Miklós Bergou](people.md#p-bergou-miklos)

### Hair geometry and rest shapes

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Hair curves | Bertails et al. (2006) · [Super-helices for predicting the dynamics of natural hair](https://www-evasion.imag.fr/Publications/2006/BACQLL06/) | Represent natural curls and bending–twisting response with piecewise helices |
| Hair volume | Yuksel et al. (2009) · [Hair meshes](https://doi.org/10.1145/1618452.1618512) | Use hair meshes to organize large-scale styling and strand interpolation |
| Inverse styling | Derouet-Jourdan et al. (2013) · [Inverse dynamic hair modeling with frictional contact](https://doi.org/10.1145/2508363.2508398) | Infer rest shapes from a target hairstyle in equilibrium under gravity and friction |
| Dynamic capture | Xu et al. (2014) · [Dynamic hair capture using spacetime optimization](https://doi.org/10.1145/2661229.2661284) | Reconstruct strand motion through spacetime optimization |
| Sag-free initialization | Hsu et al. (2023) · [Sag-Free Initialization for Strand-Based Hybrid Hair Simulation](https://doi.org/10.1145/3592143) | Compensate for initial relaxation under gravity to preserve a target hairstyle |
| Rod rest shape optimization | Takahashi, Batty (2025) · [Rest Shape Optimization for Sag‐Free Discrete Elastic Rods](https://doi.org/10.1111/cgf.70019) | Infer the reference configuration that lets a discrete rod hold a prescribed shape under load |
| Curly hair | Shi et al. (2026) · [Curvature Space Editing of Highly-Coiled Hair](https://doi.org/10.1145/3799902.3811115) | Edit tightly curled strands in the material curvature space of super-helices |

### Hair bundles, friction and liquids

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Continuum models | Hadap, Magnenat-Thalmann (2001) · [Modeling Dynamic Hair as a Continuum](https://onlinelibrary.wiley.com/doi/pdf/10.1111/1467-8659.00525) | Approximate interactions among dense strands with continuum velocity and density fields |
| Mass–spring hair | Selle et al. (2008) · [A mass spring model for hair simulation](https://doi.org/10.1145/1360612.1360663) | Stretch and bending springs with interstrand collisions |
| Hybrid representation | McAdams et al. (2009) · [Detail preserving continuum simulation of straight hair](https://doi.org/10.1145/1531326.1531368) | Use grid fields for bulk hair motion while preserving individual strand detail |
| Nonsmooth solvers | Bertails-Descoubes et al. (2011) · [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | Handle Coulomb cones and stick–slip transitions directly for assemblies of fibers |
| Hybrid iteration | Daviet et al. (2011) · [A hybrid iterative solver for robustly capturing coulomb friction in hair dynamics](https://doi.org/10.1145/2070781.2024173) | Combine local and global iterations for large numbers of hair contacts |
| Collisions in rod assemblies | Kaufman et al. (2014) · [Adaptive nonlinearity for collisions in complex rod assemblies](https://doi.org/10.1145/2601097.2601100) | Adapt the accuracy of nonlinear response solves to collision regions |
| Liquid–hair interaction | Fei et al. (2017) · [A multi-scale model for simulating liquid-hair interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | Exchange liquid among films on strands, bridges between bundles, and free liquid |
| Non-Newtonian liquids | Fei et al. (2019) · [A multi-scale model for coupling strands with shear-dependent liquid](https://doi.org/10.1145/3355089.3356532) | Shear-dependent rheology and the motion of multiple strands |
| GPU iteration | Daviet (2023) · [Interactive Hair Simulation on the GPU Using ADMM](https://research.nvidia.com/labs/prl/admm_hair/) | Local–global splitting for discrete elastic rods with dry friction |
| Guide hair interpolation | Hsu et al. (2024) · [Real-time Physically Guided Hair Interpolation](https://doi.org/10.1145/3658176) | Drive dense strands with sparse guide hairs and local physical constraints |

**Researchers**  [Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Gilles Daviet](people.md#p-daviet-gilles) · [Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Sunil Hadap](people.md#p-hadap-sunil) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Etienne Vouga](people.md#p-vouga-etienne) · [Max Wardetzky](people.md#p-wardetzky-max)

**Research groups**  [Columbia Computer Graphics Group](people.md#g-columbia) · [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia) · [Utah Graphics Lab](people.md#g-utah) · [ELAN · Inria](people.md#g-inria-elan)

**See also**  [Filaments, sheets and liquid films](fluids.md#filaments-sheets-and-liquid-films) · [Friction and validation](contact.md#friction-and-validation) · [Modes and propagation](sound.md#modes-propagation-and-reconstruction)

## Garments, calibration and learning

### Patterns and seams

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Interactive pattern editing | Umetani et al. (2011) · [Sensitive couture for interactive garment modeling and editing](https://www.cs.columbia.edu/cg/SC/) | Predict the equilibrium shape of a 3D garment while editing its 2D pattern |
| Pattern parsing | Berthouzoz et al. (2013) · [Parsing sewing patterns into 3D garments](https://doi.org/10.1145/2461912.2461975) | Extract sewing relationships from pattern diagrams and assemble garments |
| Pattern adjustment | Bartle et al. (2016) · [Physics-driven pattern adjustment for direct 3D garment editing](https://doi.org/10.1145/2897824.2925896) | Infer 2D panels that satisfy mechanical constraints from 3D edits |
| Seams | Rodríguez, Cirio (2022) · [True seams: modeling seams in digital garments](https://doi.org/10.1145/3528223.3530128) | Explicitly discretize seam allowances and local thickness |
| Pattern flattening | Pietroni et al. (2022) · [Computational pattern making from 3D garment models](https://doi.org/10.1145/3528223.3530145) | Partition 3D garments into panels while controlling material directions and panel distortion |
| Parametric patterns | Korosteleva, Sorkine-Hornung (2023) · [GarmentCode: Programming Parametric Sewing Patterns](https://doi.org/10.1145/3618351) | Specify dimensions, panels, and sewing relationships programmatically |
| Initialization | Liu et al. (2024) · [Automatic Digital Garment Initialization from Sewing Patterns](https://doi.org/10.1145/3658128) | Position pattern panels around the body before sewing |

### Capture, materials and inverse problems

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Dynamic capture | White et al. (2007) · [Capturing and animating occluded cloth](https://doi.org/10.1145/1276377.1276420) | Track cloth surfaces under occlusion and reconstruct unobserved regions |
| Material measurements | Wang et al. (2011) · [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | Measure nonlinear, anisotropic stretch and bending responses separately |
| Parameter fitting | Miguel et al. (2012) · [Data‐Driven Estimation of Cloth Simulation Models](https://doi.org/10.1111/j.1467-8659.2012.03031.x) | Estimate cloth simulation parameters from observed deformation |
| Internal friction | Miguel et al. (2013) · [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | Fit history-dependent dissipation during loading and unloading |
| Garment layering | Pons-Moll et al. (2017) · [ClothCap: seamless 4D clothing capture and retargeting](https://doi.org/10.1145/3072959.3073711) | Separate clothing from dynamic body scans and transfer it to other bodies |
| Differentiable simulation | Li et al. (2022) · [DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | Backpropagate through dry frictional contact and time integration |
| Inverse pattern design | Yu et al. (2024) · [Inverse Garment and Pattern Modeling with a Differentiable Simulator](https://doi.org/10.1111/cgf.15249) | Jointly estimate garments and sewing patterns using a differentiable solver |
| Bending moment measurements | Xie et al. (2026) · [Taking a Moment to Characterize the Bending Response of Thin Sheet Materials](https://doi.org/10.1111/cgf.70513) | Measure bending moment response in thin sheets to characterize the bending law |

### Reduction, detail transfer and prediction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Low-dimensional states | de Aguiar et al. (2010) · [Stable spaces for real-time clothing](https://doi.org/10.1145/1778765.1778843) | Update motion in a learned garment state space |
| Upsampling | Kavan et al. (2011) · [Physics-inspired upsampling for cloth simulation in games](https://users.cs.utah.edu/~ladislav/kavan11physics/kavan11physics.pdf) | Recover a detailed cloth surface from a low-resolution simulation |
| Precomputation | Kim et al. (2013) · [Near-exhaustive precomputation of secondary cloth effects](https://doi.org/10.1145/2461912.2462020) | Sample character motions and the resulting secondary cloth motion |
| Adaptive bases | Hahn et al. (2014) · [Subspace clothing simulation using adaptive bases](https://doi.org/10.1145/2601097.2601160) | Adapt the garment subspace basis to the current motion |
| Virtual try-on | Santesteban et al. (2019) · [Learning‐Based Animation of Clothing for Virtual Try‐On](https://dancasas.github.io/projects/LearningBasedVirtualTryOn/) | Learn how body shape and pose map to dynamic garment folds |
| Unsupervised garment posing | Bertiche et al. (2021) · [PBNS: physically based neural simulation for unsupervised garment pose space deformation](https://doi.org/10.1145/3478513.3480479) | Train a garment pose predictor using physical energies |
| Dynamics networks | Bertiche et al. (2022) · [Neural Cloth Simulation](https://doi.org/10.1145/3550454.3555491) | Constrain motion predictions with inertia and cloth energy |
| Hierarchical graphs | Grigorev et al. (2023) · [HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | Pass mesh messages across scales to handle different shapes and topologies |
| Continuous deformation fields | Kairanda et al. (2024) · [NeuralClothSim: Neural Deformation Fields Meet the Thin Shell Theory](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) | Differentiate a continuous neural field to compute shell strain and curvature |
| Multiple input formats | Gaur et al. (2026) · [NeuralGarSim: Geometry-Agnostic Garment Simulation with Neural Fields](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/) | Solve for quasistatic deformation directly on a 3D garment surface |

**Researchers**  [Dan Casas](people.md#p-casas-dan) · [Navami Kairanda](people.md#p-kairanda-navami) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [Yifei Li](people.md#p-li-yifei) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [Huamin Wang](people.md#p-wang-huamin)

**See also**  [Control, design and inverse problems](inverse.md#control-design-and-inverse-problems) · [State representation and evolution](learning.md#state-representation-and-evolution) · [Characters and biological motion](characters.md#soft-tissue-and-biomimetics)

## Multiscale representations and material validation

| Experiment | Controlled variables | Measurements |
| --- | --- | --- |
| Uniaxial, off-axis, and biaxial tension | Specimen length and width, warp and weft directions, grip slippage, and loading rate | Force–strain curves, transverse contraction, shear angle, and cyclic hysteresis |
| Cantilever, cylinder, and drape disk | Areal density, thickness, clamped length, and mesh orientation | Tip deflection, moment–curvature response, projected area, and lobe count |
| Tangential sliding and multilayer folding | Geometric thickness, barrier activation distance, friction, and time step | Minimum layer separation, stick–slip transitions, intersection curve length, and untangling residual |
| Yarns and equivalent shells | Vary periodic cell size at fixed physical dimensions and stitch density | Energy per unit area, warp and weft stiffnesses, yarn contact count, and strain range of the effective parameters |
| Rod twisting and coiling | Number of rod segments, cross section, end poses, and applied end torque | Torque–angle response, buckling load, coil radius, and contact slip |
| Wet hair and cloth | Liquid supply rate, absorption capacity, and fluid viscosity | Liquid mass balance, bundle count, saturation front, and droplet release times |
| Character motion | Test unseen body shapes, motions, materials, and sewing patterns at a common sampling rate | Temporal drift, area penetrating the body, and wrinkle amplitude and spectrum. Report simulation and rendering mesh sizes separately |

## Literature, code and data

### Books and surveys

- Choi, Ko (2005) · [Research Problems in Clothing Simulation](https://www.sciencedirect.com/science/article/pii/S0010448504002192)
- Ward et al. (2007) · [A Survey on Hair Modeling: Styling, Simulation, and Rendering](https://pubmed.ncbi.nlm.nih.gov/17218740/)
- Stuyck (2018) · [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6)
- Hu et al. (2024) · [Knitted Fabric Simulation: A Survey](https://doi.org/10.1002/cav.2262)

### Courses and software

| Topic | Resources |
| --- | --- |
| Courses and paper collections | [Yarn-based Cloth Simulation](https://research.cs.cornell.edu/YarnCloth/) · [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) · [Contact and Friction](https://siggraphcontact.github.io/) |
| Cloth and thin shells | [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) · [OpenCloth](https://github.com/mmmovania/opencloth) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) |
| Rods and liquids | [DisMech](https://github.com/structurescomp/dismech-rods) · [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| Inverse problems and learning | [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) · [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) |
| Garment datasets and measurement benchmarks | [Validation of slender rods and frictional contact](https://doi.org/10.1145/3450626.3459931) · [CLOTH3D](https://github.com/hbertiche/CLOTH3D) · [ClothCap](https://doi.org/10.1145/3072959.3073711) · [Benchmarking the Sim-to-Real Gap in Cloth Manipulation](https://arxiv.org/abs/2310.09543) |

**Index**  [Deformables and contact](software.md#deformables-and-contact) · [Specialized courses and talks](courses.md#specialized-courses-and-talks)

[Problem index](#problem-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
