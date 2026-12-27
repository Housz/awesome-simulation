# Physical modeling, spatial discretization and validation

[中文](../models.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Problem index

| Object or phenomenon | State and material | Discretization and verification |
| --- | --- | --- |
| Rigid bodies, joints, and springs | [Motion and materials](#motion-and-materials) · Mass, inertia, and generalized coordinates | [Constraint formulations](integration.md#constraint-formulations) · [Error decomposition](#error-decomposition) |
| Rubber, muscle, plasticity, and fracture | [Strain and constitutive laws](#strain-and-constitutive-laws) · [Volume discretization and locking](#volume-discretization-and-locking) | [Embedded and unfitted discretizations](#embedded-and-unfitted-discretizations) · [Numerical correctness and perception](#numerical-correctness-and-perception) |
| Cloth, shells, and hair | [Curves and shells](#curves-and-shells) · [Geometry and state representations](#geometry-and-state-representations) | [Discrete geometric operators](#discrete-geometric-operators) · [Data and benchmarks](#data-and-benchmarks) |
| Smoke, free surfaces, waves, and foam | [Grid and mesh discretization](#grid-and-mesh-discretization) · [Pressure projection and transport](#pressure-projection-and-transport) | [Moving boundaries and interfaces](#moving-boundaries-and-interfaces) · [Trade-offs](#trade-offs) |
| Granular media, snow, and wet sand | [Kernel approximation and meshfree methods](#kernel-approximation-and-meshfree-methods) · [Particles and background grids](#particles-and-background-grids) | [Exchange between materials](#exchange-between-materials) · [Reproducible experiments](#reproducible-experiments) |
| Scale models, measurements, and simulation discrepancies | [Dimensions and similarity](#dimensions-and-similarity) · [Calibration and uncertainty](#calibration-and-uncertainty) | [Error decomposition](#error-decomposition) · [Data and benchmarks](#data-and-benchmarks) |

## Method index

| Computational task | Topics |
| --- | --- |
| [Physical models and geometric representations](#physical-models-and-geometric-representations) | [Motion and materials](#motion-and-materials) · [Dimensions and similarity](#dimensions-and-similarity) · [Strain and constitutive laws](#strain-and-constitutive-laws) · [Curves and shells](#curves-and-shells) · [Geometry and state representations](#geometry-and-state-representations) |
| [Meshes and spatial operators](#meshes-and-spatial-operators) | [Mesh generation and discrete geometry](#mesh-generation-and-discrete-geometry) · [Discrete geometric operators](#discrete-geometric-operators) · [Grid and mesh discretization](#grid-and-mesh-discretization) · [Volume discretization and locking](#volume-discretization-and-locking) · [Embedded and unfitted discretizations](#embedded-and-unfitted-discretizations) |
| [Particles, fields and interfaces](#particles-fields-and-interfaces) | [Kernel approximation and meshfree methods](#kernel-approximation-and-meshfree-methods) · [Particles and background grids](#particles-and-background-grids) · [Pressure projection and transport](#pressure-projection-and-transport) · [Moving boundaries and interfaces](#moving-boundaries-and-interfaces) · [Exchange between materials](#exchange-between-materials) |
| [Accuracy, stability and performance](#accuracy-stability-and-performance) | [Error decomposition](#error-decomposition) · [Calibration and uncertainty](#calibration-and-uncertainty) · [Trade-offs](#trade-offs) · [Numerical correctness and perception](#numerical-correctness-and-perception) · [Data and benchmarks](#data-and-benchmarks) · [Reproducible experiments](#reproducible-experiments) |
| [Learning resources and implementations](#learning-resources-and-implementations) | [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) |

## Physical models and geometric representations

**Researchers**  [Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri) · [Andrew Witkin](people.md#p-witkin-andrew)

### Motion and materials

| Model | Degrees of freedom and governing equations | Boundaries, loads, and constraints |
| --- | --- | --- |
| Particles and springs | Positions, velocities, nodal masses, and spring forces | Fixed points, damping, external forces, and length limits |
| Rigid and articulated bodies | Center of mass and orientation or joint coordinates, with Newton–Euler equations | Joints, actuation, impulses, and contact |
| Solids | Reference point $X$ at current position $x$, with deformation gradient $F=\partial x/\partial X$ | Prescribed displacements, tractions, or mixed boundary conditions |
| Thin structures | Midsurfaces, centerlines, and cross-sectional frames with stretching, bending, and twisting | Clamped, hinged, or free edges and contact |
| Fluids | Density, velocity, and pressure with conservation of mass and momentum | Walls, free surfaces, inflow, and outflow |
| Heat transfer and diffusion | Temperature or concentration, changes in stored quantities, and net flux | Prescribed field values, fluxes, or heat transfer coefficients |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Continuum deformation | Terzopoulos et al. (1987) · [Elastically Deformable Models](https://doi.org/10.1145/37402.37427) | Changes in metric and curvature generate restoring forces |
| Spring networks | Provot (1995) · [Deformation Constraints in a Mass-Spring Model](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | Limit excessive stretching of cloth springs |
| Recursive multibody dynamics | Featherstone (2008) · [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | Joint motion subspaces, spatial inertia, and the articulated-body algorithm |
| Incompressible flow | Chorin (1968) · [Numerical solution of the Navier-Stokes equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | Advance velocity and project onto divergence-free fields in separate steps |

**See also**  [Rigid and articulated bodies](rigid.md) · [Collision and contact](contact.md) · [Heat transport](fluids.md#phase-change-and-heat-transport) · [Physics-based sound](sound.md)

### Dimensions and similarity

| Scale or dimensionless number | Definition | Applications |
| --- | --- | --- |
| Length $L$, speed $U$, and density $\rho$ | Time scale $L/U$ and inertial stress scale $\rho U^2$ | Converting geometry units, frame rates, masses, and forces |
| Reynolds number | $Re=\rho UL/\mu$, where $\mu$ is the dynamic viscosity | Inertia relative to viscosity in pipe flow and boundary layers |
| Froude number | $Fr=U/\sqrt{gL}$ | Gravity waves, shallow water, and scale models of ships |
| Weber number | $We=\rho U^2 L/\sigma$, where $\sigma$ is the surface tension coefficient | Inertia relative to capillarity in droplet collisions and breakup |
| Bond number | $Bo=\Delta\rho\,gL^2/\sigma$ | Gravity relative to capillarity in droplet shapes and wetting |
| Mach number | $Ma=U/c$, where $c$ is the speed of sound | Compressibility and propagation time |
| Péclet number | $Pe=UL/\kappa$, where $\kappa$ is the diffusivity | Advection relative to diffusion in heat and solute transport |
| Elasticity and inertia | $\rho U^2/E$, where $E$ is Young’s modulus | Elastic wave speed scales, large deformation, and impact |
| Relative thickness and slenderness | Shell thickness relative to span, or rod length relative to cross-sectional dimensions | Shear deformation, the bending-dominated limit, and locking |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Similarity criteria | Buckingham (1914) · [On Physically Similar Systems](https://doi.org/10.1103/PhysRev.4.345) | Construct independent dimensionless groups from the dimensional matrix of the physical quantities |

| Scaling comparison | For the same fluid under the same gravity, multiply all lengths by $s$ and hold $Fr$ fixed |
| --- | --- |
| Motion and time | Multiply both velocity and characteristic time by $\sqrt{s}$ |
| Viscous and capillary effects | $Re$ scales by $s^{3/2}$ and $We$ by $s^2$. Check similarity separately for small splashes and boundary layers |

**See also**  [Dimensional analysis](https://www.mechref.org/fluid/dimensional_analysis/) · [Ocean waves and shallow water](fluids.md#ocean-waves-and-shallow-water) · [Surface tension and wetting](fluids.md#surface-tension-and-wetting)

### Strain and constitutive laws

| Material | Energy or internal variables | Numerical issues |
| --- | --- | --- |
| Small-strain linear elasticity | Symmetric part of the displacement gradient and Lamé parameters | Rigid rotations introduce spurious strain |
| Corotational elasticity | Extract the local rotation and evaluate strain in the rotating frame | Continuity of the decomposition and consistency of the tangent operator |
| Hyperelasticity | Stored energy per unit reference volume $\Psi(F)$ and first Piola–Kirchhoff stress $P=\partial\Psi/\partial F$ | Objectivity, volume ratio $J=\det F$, inversion, and the incompressible limit |
| Viscoelasticity | Stored elastic energy, strain rate, and relaxation variables | Loading rate, relaxation spectrum, and history updates |
| Elastoplasticity | Multiplicative decomposition $F=F_e F_p$, yield surface, and hardening variables | Return mapping, plastic dissipation, and grid transfers |
| Damage and fracture | Damage variables, crack surfaces, cohesive forces, or phase fields | Irreversibility, fracture energy, crack paths, and length scales |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Ductile fracture | O’Brien et al. (2002) · [Graphical Modeling and Animation of Ductile Fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | Plastic flow and crack propagation |
| Element inversion | Irving et al. (2004) · [Invertible Finite Elements for Robust Simulation of Large Deformation](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | Extend element stresses using signed singular values |
| Viscoplasticity | Bargteil et al. (2007) · [A finite element method for animating large viscoplastic flow](https://doi.org/10.1145/1276377.1276397) | Plastic deformation, mesh quality, and remeshing |
| Geometric elasticity | Chao et al. (2010) · [A simple geometric model for elastic deformations](https://doi.org/10.1145/1778765.1778775) | Define energy by the distance from the deformation gradient to the rotation group |
| Frictional plasticity | Klár et al. (2016) · [Drucker-Prager Elastoplasticity for Sand Animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | Model sand flow with the Drucker–Prager yield criterion |
| Nearly incompressible materials | Smith et al. (2018) · [Stable Neo-Hookean Flesh Simulation](https://doi.org/10.1145/3180491) | Stable Neo-Hookean energy and curvature treatment |
| Continuum damage | Wolper et al. (2019) · [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | Damage, cracking, and separation at material points |
| Inelastic evolution | Li et al. (2022) · [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | Combine history-variable updates with incremental energy minimization |
| Phase fields | Tu et al. (2024) · [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | Discretize phase fields and mechanical variables in a material point framework |

**See also**  [Elasticity, fracture, and cutting](solids.md#deformable-solids-fracture-and-cutting) · [Material identification](inverse.md#identification-and-validation) · [Data-driven constitutive modeling](learning.md#materials-and-constitutive-laws)

### Curves and shells

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Discrete shells | Grinspun et al. (2003) · [Discrete Shells](https://multires-1.cms.caltech.edu/pubs/ds.pdf) | In-plane strain in triangles and changes in dihedral angles across edges |
| Elastic rods | Bergou et al. (2008) · [Discrete elastic rods](https://doi.org/10.1145/1360612.1360662) | Use parallel-transport frames to separate centerline bending from cross-sectional twist |
| Mixed dimensions | Martin et al. (2010) · [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | Combine rod, shell, and volume elements in a unified discretization |
| Fabric | Wang et al. (2011) · [Data-driven elastic models for cloth: modeling and measurement](https://doi.org/10.1145/2010324.1964966) | Construct anisotropic models from stretching and bending measurements |
| Viscous threads | Bergou et al. (2010) · [Discrete Viscous Threads](https://www.cs.columbia.edu/cg/threads/) | Define viscous dissipation in terms of stretching, twisting, and bending rates |
| Viscous sheets | Batty et al. (2012) · [Discrete viscous sheets](https://doi.org/10.1145/2185520.2185609) | In-plane flow and bending dissipation on surface meshes |
| Thin-shell reduction | Wen, Barbič (2023) · [Kirchhoff-Love Shells with Arbitrary Hyperelastic Materials](https://doi.org/10.1145/3618405) | Derive the Kirchhoff–Love shell response from a bulk material model |
| High-continuity basis functions | Meng et al. (2026) · [Efficient B-Spline Finite Elements for Cloth Simulation](https://doi.org/10.1145/3811278) | Discretize fabric with B-spline finite elements |
| Discrete bending | Chen et al. (2026) · [Better Bending](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102 "Better Bending: Analysis, Construction and Verification of Discrete Bending Models for Kirchhoff-Love Shells") | Compare bending models and their consistency on flat plates and curved shells |

**Researchers**  [Miklós Bergou](people.md#p-bergou-miklos)

**See also**  [Cloth, thin shells, and rods](cloth.md) · [Liquid films and filaments](fluids.md#filaments-sheets-and-liquid-films)

### Geometry and state representations

| Representation | Quantities updated over time | Mappings and consistency |
| --- | --- | --- |
| Lagrangian | Meshes or particles carrying mass, deformation, and history | Element distortion, changing neighborhoods, and post-fracture topology |
| Eulerian | Velocity, density, temperature, and material labels on spatial cells | Advection, interface reconstruction, and boundary fluxes |
| Arbitrary Lagrangian–Eulerian (ALE) | Independent mesh and material velocities | Relative advection velocity and the geometric conservation law |
| Hybrid particle–grid methods | Particles store material quantities while an auxiliary grid handles momentum or pressure | Weight moments, affine consistency, and changes in momentum and energy |
| Embedded surfaces | A volume mesh or set of frames drives separate contact and rendering surfaces | Local linearization $\delta x=J\,\delta q$ and force transfer $J^\mathsf{T}f$ consistent with virtual work |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Deformation graphs | Sumner et al. (2007) · [Embedded deformation for shape manipulation](https://doi.org/10.1145/1276377.1276478) | Drive dense surfaces with local affine transformations at sparse nodes |
| Control weights | Jacobson et al. (2011) · [Bounded Biharmonic Weights for Real-Time Deformation](https://www.research-collection.ethz.ch/entities/publication/dca89378-4fa3-40ff-9e58-5b9dd3c240a0) | Bounded biharmonic optimization for point, bone, and cage handles |
| Frames | Gilles et al. (2011) · [Frame-based elastic models](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | Interpolate a continuous deformation field from a small set of local frames |
| Curved elements | Trusty et al. (2021) · [The shape matching element method: direct animation of curved surface models](https://doi.org/10.1145/3450626.3459772) | Construct the elastic response of curved elements by shape matching |
| Implicit geometry | Modi et al. (2024) · [Simplicits](https://doi.org/10.1145/3658184 "Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation") | Learn a deformation basis from geometry samples and integrate without a volume mesh |

**Researchers**  [Fernando de Goes](people.md#p-de-goes-fernando) · [Alec Jacobson](people.md#p-jacobson-alec) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Camille Schreck](people.md#p-schreck-camille)

## Meshes and spatial operators

### Mesh generation and discrete geometry

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Geometric predicates | Shewchuk (1997) · [Adaptive Precision Floating-Point Arithmetic and Fast Robust Geometric Predicates](https://doi.org/10.1007/PL00009321) | Adaptive precision for orientation and in-sphere tests |
| Implicit boundaries | Labelle, Shewchuk (2007) · [Isosurface Stuffing](https://people.eecs.berkeley.edu/~sequin/CS285/PAPERS/SIGGRAPH_07/057-labelle_IsoSurfStuffing.pdf "Isosurface stuffing: fast tetrahedral meshes with good dihedral angles") | Construct tetrahedra with guaranteed dihedral angle bounds on a background lattice |
| Delaunay optimization | Tournois et al. (2009) · [Interleaving Delaunay refinement and optimization for practical isotropic tetrahedron mesh generation](https://doi.org/10.1145/1531326.1531381) | Alternate refinement with vertex optimization |
| Hexahedra | Li et al. (2012) · [All-hex meshing using singularity-restricted field](https://doi.org/10.1145/2366145.2366196) | Generate all-hexahedral meshes from frame fields with constrained singularity structure |
| Constrained meshing | Si (2015) · [TetGen, a Delaunay-Based Quality Tetrahedral Mesh Generator](https://doi.org/10.1145/2629697) | Delaunay tetrahedralization and quality control |
| Imperfect input | Hu et al. (2018) · [Tetrahedral Meshing in the Wild](https://www.cs.toronto.edu/~jacobson/images/tetrahedral-meshing-in-the-wild-siggraph-2018-compressed-hu-et-al.pdf) | Handle triangle meshes with defects within a geometric tolerance |
| Fast tetrahedralization | Hu et al. (2020) · [Fast Tetrahedral Meshing in the Wild](https://doi.org/10.1145/3386569.3392385) | Incrementally insert input triangles and optimize the mesh |
| High-order volume meshes | Jiang et al. (2021) · [Bijective and coarse high-order tetrahedral meshes](https://doi.org/10.1145/3450626.3459840) | Fit curved boundaries while maintaining local invertibility |
| Constrained Delaunay triangulation | Diazzi et al. (2023) · [Constrained Delaunay Tetrahedrization: A Robust and Practical Approach](https://doi.org/10.1145/3618352) | Preserve prescribed boundaries and interior constraints |
| Steiner points | Wang et al. (2026) · [Robust Constrained Tetrahedralization with Steiner-point-free Boundaries](https://doi.org/10.1145/3829358) | Additional vertices and boundary recovery in constrained tetrahedralization |
| High-order element validity | Sichetti et al. (2025) · [High-Order Continuous Geometrical Validity](https://doi.org/10.1145/3745763) | Check the geometric validity of high-order elements throughout continuous motion |

**Researchers**  [Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Mario Botsch](people.md#p-botsch-mario) · [Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Keenan Crane](people.md#p-crane-keenan) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Xifeng Gao](people.md#p-gao-xifeng) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Ligang Liu](people.md#p-liu-ligang) · [Éric Paquette](people.md#p-paquette-eric) · [Mark Pauly](people.md#p-pauly-mark) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Peter Schröder](people.md#p-schroder-peter) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan) · [Hang Si](people.md#p-si-hang)

**Research groups**  [Columbia Computer Graphics Group](people.md#g-columbia) · [Toronto Dynamic Graphics Project](people.md#g-toronto) · [NYU Geometric Computing Lab](people.md#g-nyu-gcl)

### Discrete geometric operators

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Triangulated surfaces | Meyer et al. (2003) · [Discrete Differential-Geometry Operators for Triangulated 2-Manifolds](https://doi.org/10.1007/978-3-662-05105-4_2) | Cotangent weights, mixed areas, and curvature |
| Discrete Laplace operators | Wardetzky et al. (2007) · [Discrete Laplace Operators: No Free Lunch](https://doi.org/10.2312/SGP/SGP07/033-037) | Compatibility of locality, symmetry, positive weights, and linear precision |
| Finite element exterior calculus | Arnold et al. (2010) · [Finite Element Exterior Calculus: From Hodge Theory to Numerical Stability](https://sites.math.rutgers.edu/~falk/papers/bull1278.pdf) | Discrete complexes, commuting projections, and stability |
| Weighted triangulations | de Goes et al. (2014) · [Weighted Triangulations for Geometry Processing](https://doi.org/10.1145/2602143) | Optimize vertices and weights together to construct primal and dual meshes |
| Tangent vector fields | Azencot et al. (2014) · [Functional Fluids on Surfaces](https://ddg.num.math.uni-goettingen.de/pdf/ff-surf.pdf) | Represent surface flows by their action on functions |
| Dual volumes | Jacobson (2024) · [Optimized Dual-Volumes for Tetrahedral Meshes](https://doi.org/10.1111/cgf.15133) | Construct and optimize dual volumes on tetrahedral meshes |
| Nontrivial topology | Abt et al. (2026) · [Adaptive Fluid Cohomology on Surfaces](https://arxiv.org/abs/2607.12001) | Circulation degrees of freedom and cohomology in surface flows |

**Researchers**  [Max Wardetzky](people.md#p-wardetzky-max) · [Albert Chern](people.md#p-chern-albert) · [Yiying Tong](people.md#p-tong-yiying)

**Research groups**  [Caltech Geometry Group](people.md#g-caltech-geom)

### Grid and mesh discretization

| Discretization | Governing formulation | Local structure |
| --- | --- | --- |
| Finite differences (FDM) | Approximate derivatives with stencils | Node, cell-center, or face samples and boundary stencils |
| Finite volumes (FVM) | Integral conservation over control volumes | Face fluxes, reconstruction, and limiters with cancellation of internal fluxes between adjacent cells |
| Continuous finite elements (FEM) | Weak form or first variation of a discrete energy | Shared shape functions, element quadrature, and mass and stiffness assembly |
| Discontinuous Galerkin (DG) | Elementwise weak forms and numerical fluxes | Element-local polynomials, interface traces, and penalty terms |
| Virtual elements (VEM) | Polynomial projection and stabilization | Degrees of freedom and moments on polygons and polyhedra |
| Spectral methods | Expansion coefficients and modal equations | Basis orthogonality, truncation, and aliasing |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Staggered finite differences | Harlow, Welch (1965) · [Marker-and-Cell (MAC)](https://doi.org/10.1063/1.1761178 "Numerical Calculation of Time-Dependent Viscous Incompressible Flow of Fluid with Free Surface") | Cell-centered pressure and face-normal velocities |
| Hyperbolic conservation laws | LeVeque (2002) · [Finite Volume Methods for Hyperbolic Problems](https://doi.org/10.1017/CBO9780511791253) | Riemann problems, flux limiting, and high-resolution finite volume methods |
| Elliptic equations | Arnold et al. (2002) · [Unified Analysis of Discontinuous Galerkin Methods for Elliptic Problems](https://doi.org/10.1137/S0036142901384162) | Compare discontinuous Galerkin fluxes and stabilization terms in a unified framework |
| Spectral expansion | De Witt et al. (2012) · [Fluid simulation using Laplacian eigenfunctions](https://doi.org/10.1145/2077341.2077351) | Project velocity onto divergence-free eigenfields of the Laplacian |
| High-order transport | Edwards, Bridson (2014) · [Detailed water with coarse grids](https://doi.org/10.1145/2601097.2601167) | Discontinuous Galerkin discretization with an explicit liquid surface mesh |
| Polyhedra | Tao et al. (2022) · [VEMPIC](https://doi.org/10.1145/3528223.3530138 "VEMPIC: particle-in-polyhedron fluid simulation for intricate solid boundaries") | Discretize fluids near complex solid boundaries with virtual elements |
| Polygons and polyhedra | Liu et al. (2026) · [Polytopal Discretizations for Elliptic PDEs](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | Compare errors and computational costs for diffusion and elasticity |
| Kinetic flux reconstruction | Xu, Zhang, Liu (2026) · [Kinetic Predicted-Moment Flux Reconstruction for High-Order High-Performance Fluid Simulation](https://kpm-fr.zike.graphics/) | Reconstruct high-order fluxes from predicted moments to reduce memory use in kinetic fluid simulation |

**Researchers**  [Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Takashi Kanai](people.md#p-kanai-takashi) · [Doyub Kim](people.md#p-kim-doyub) · [Chenfeng Li](people.md#p-li-chenfeng) · [Wei Li](people.md#p-li-wei) · [Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Ye Zhao](people.md#p-zhao-ye)

### Volume discretization and locking

| Pathology | Cause and diagnostic signs | Discretization and comparison |
| --- | --- | --- |
| Volumetric locking | As the bulk modulus rises, low-order displacement spaces struggle to satisfy near-incompressibility | Mixed displacement–pressure elements, volumetric strain projection, and selective reduced integration |
| Shear locking | The discrete transverse shear strain fails to approach zero as thin plates and slender beams bend | Compare normalized deflection as thickness decreases with mixed interpolation or assumed shear strains |
| Membrane locking | Nearly isometric bending of thin shells induces spurious in-plane strain | Use mixed strains or high-order interpolation and track the ratio of membrane to bending energy |
| Hourglass modes | Underintegrated elements exhibit nonrigid zero-energy deformations | Quadrature order, nullity, stabilization energy, and mesh sensitivity |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Thin-plate bending | Bathe, Dvorkin (1985) · [A Four-Node Plate Bending Element Based on Mindlin/Reissner Plate Theory and a Mixed Interpolation](https://doi.org/10.1002/nme.1620210213) | Mitigate shear locking in four-node Mindlin–Reissner plate elements using mixed interpolation |
| Volume constraints | Irving et al. (2007) · [Volume conserving finite element simulations of deformable models](https://doi.org/10.1145/1276377.1276394) | Use mixed variables for nearly incompressible materials |
| Quadratic elements | Bargteil, Cohen (2014) · [Animation of Deformable Bodies with Quadratic Bézier Finite Elements](https://doi.org/10.1145/2567943) | Represent volumetric deformation in a Bézier basis |
| Volumetric locking | Frâncu et al. (2021) · [Locking-Proof Tetrahedra](https://doi.org/10.1145/3444949) | Modify tetrahedral discretizations to reduce excessive stiffness in the incompressible limit |
| Element comparison | Schneider et al. (2022) · [A Large-Scale Comparison of Tetrahedral and Hexahedral Elements](https://doi.org/10.1145/3508372 "A Large-Scale Comparison of Tetrahedral and Hexahedral Elements for Solving Elliptic PDEs with the Finite Element Method") | Effects of tetrahedra, hexahedra, and basis order on accuracy and cost |
| Mixed finite elements | Ruan et al. (2024) · [MiNNIE](https://doi.org/10.1145/3687758 "MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics") | Multilevel solution of coupled displacements and auxiliary variables |
| Numerical integration | Daviet et al. (2025) · [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | Neural quadrature rules for differentiable elasticity |

**Discretization checks**  Rigid motion and constant-strain patch tests · Consistent or lumped mass · Volumetric locking · Zero-energy modes from underintegration · Inf-sup stability of displacement and pressure spaces

**See also**  [Finite element methods](solids.md#finite-element-method-fem) · [Multilevel solvers](solvers.md#multilevel-solvers-and-domain-decomposition)

### Embedded and unfitted discretizations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Topological embedding | Nesme et al. (2009) · [Preserving topology and elasticity for embedded deformable models](https://doi.org/10.1145/1531326.1531358) | Distinguish disconnected material regions within a background cell |
| Heterogeneous media | Kharevych et al. (2009) · [Numerical coarsening of inhomogeneous elastic materials](https://doi.org/10.1145/1531326.1531357) | Transfer heterogeneous fine-scale stiffness to coarse elements |
| Boundary elements | Hahn, Wojtan (2015) · [High-resolution brittle fracture simulation with boundary elements](https://doi.org/10.1145/2766896) | Compute fracture in brittle materials using boundary integrals |
| High-order embedding | Longva et al. (2020) · [Higher-order finite elements for embedded simulation](https://doi.org/10.1145/3414685.3417853) | Perform high-order quadrature over intersections of the body with background elements |
| Dynamic boundary elements | Sugimoto et al. (2022) · [Surface-Only Dynamic Deformables using a Boundary Element Method](https://doi.org/10.1111/cgf.14625) | Represent dynamic deformation with surface degrees of freedom |
| Extended finite elements | Ton‐That et al. (2024) · [Generalized eXtended Finite Element Method for Deformable Cutting via Boolean Operations](https://doi.org/10.1111/cgf.15184) | Represent discontinuous deformation in enriched spaces |
| FEM and MPM | Li et al. (2024) · [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | Combine finite element nodes with material points |

## Particles, fields and interfaces

### Kernel approximation and meshfree methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Kernel estimation | Lucy (1977) · [A numerical approach to the testing of the fission hypothesis](https://doi.org/10.1086/112164) | Reconstruct field values from moving particles and smoothing kernels |
| SPH | Gingold, Monaghan (1977) · [Smoothed particle hydrodynamics: theory and application to non-spherical stars](https://doi.org/10.1093/mnras/181.3.375) | Discretize fluid equations using particle masses, densities, and kernel gradients |
| MPS | Koshizuka, Oka (1996) · [Moving-Particle Semi-Implicit Method for Fragmentation of Incompressible Fluid](https://doi.org/10.13182/nse96-a24205) | Particle neighborhood operators and a semi-implicit pressure update |
| SPH in graphics | Müller et al. (2003) · [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | Particle discretizations of pressure, viscosity, and surface forces |
| Shape matching | Müller et al. (2005) · [Meshless Deformations Based on Shape Matching](https://doi.org/10.1145/1073204.1073216) | Fit rigid transformations and target positions to point sets |
| Meshless elasticity | Faure et al. (2011) · [Sparse meshless models of complex deformable solids](https://doi.org/10.1145/2010324.1964968) | Describe complex solids with sparse control points |
| Moving control volumes | de Goes et al. (2015) · [Power Particles](https://www.geometry.caltech.edu/pubs/dGWH%2B15.pdf) | Constrain particle motion through weighted Voronoi cell volumes |
| Stochastic discretization | Sawhney, Crane (2020) · [Monte Carlo Geometry Processing](https://doi.org/10.1145/3386569.3392374 "Monte Carlo geometry processing: a grid-free approach to PDE-based methods on volumetric domains") | Estimate PDE solutions on geometric domains using random paths |
| Stochastic fluid simulation | Rioux-Lavoie et al. (2022) · [A Monte Carlo Method for Fluid Simulation](https://cs.uwaterloo.ca/~thachisu/mcfluid.pdf) | Estimate flow fields by random sampling and compare sampling errors and variance |
| Particle fracture | Probst, Teschner (2026) · [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | Elastoplastic stresses and fracture between particles |

**Researchers**  [Dan Koschier](people.md#p-koschier-dan)

**See also**  [Smoothed particle hydrodynamics](sph.md) · [Granular media and material points](mpm.md#material-point-method-mpm)

### Particles and background grids

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| PIC | Harlow (1962) · [The particle-in-cell method for numerical solution of problems in fluid dynamics](https://doi.org/10.2172/4769185) | Accumulate particle mass and momentum on the grid and interpolate grid velocities |
| FLIP | Brackbill, Ruppel (1986) · [FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions](https://doi.org/10.1016/0021-9991%2886%2990211-1) | Transfer grid velocity increments back to particles to preserve velocity detail |
| MPM | Sulsky et al. (1994) · [A Particle Method for History-Dependent Materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | Material points carry history while a background grid enforces momentum balance |
| Sand | Zhu, Bridson (2005) · [Animating sand as a fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | Simulate granular media with a hybrid particle–grid method |
| APIC | Jiang et al. (2015) · [The affine particle-in-cell method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | Transfer local affine velocity fields and angular momentum |
| PolyPIC | Fu et al. (2017) · [A polynomial particle-in-cell method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf) | Improve velocity transfer accuracy with higher-order local polynomials |
| MLS-MPM | Hu et al. (2018) · [MLS-MPM](https://yuanming.taichi.graphics/publication/2018-mlsmpm/ "A moving least squares material point method with displacement discontinuity and two-way rigid body coupling") | Derive transfers and internal forces from moving least squares approximations |
| Interface quadrature | Fang et al. (2020) · [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | Use separate quadrature samples on material interfaces |
| Spacetime transfers | Braun et al. (2026) · [Spatiotemporal FLIP for Fast Free-Surface and Two-Phase Simulation with Very Large Time Steps](https://ge.in.tum.de/publications/spatiotemporal-flip/) | Organize FLIP velocity transfers in space and time |

**Researchers**  [Yuanming Hu](people.md#p-hu-yuanming) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Deborah Sulsky](people.md#p-sulsky-deborah)

### Pressure projection and transport

| Step | Constant-density incompressible flow | Checks |
| --- | --- | --- |
| Prediction | Advection, body forces, and viscosity yield a predicted velocity $u^*$ | Trajectory integration, numerical diffusion, and sampling outside the domain |
| Pressure | Given discrete divergence $D$ and gradient $G$, solve $DGp=(\rho/\Delta t)Du^*$ | Boundary flux compatibility and constant null modes on connected components with pure Neumann conditions |
| Projection | $u^{n+1}=u^*-\Delta t\,Gp/\rho$ | Divergence, wall-normal velocity, and changes in kinetic energy |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Semi-Lagrangian methods | Stam (1999) · [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | Backtrace trajectories, interpolate, and apply pressure projection |
| Transport correction | Kim et al. (2005) · [FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0) | Estimate and compensate for errors with forward and backward transport |
| MacCormack | Selle et al. (2008) · [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | Predictor–corrector steps and treatment of extrema |
| Conservative transport | Lentine et al. (2011) · [Mass and momentum conservation for fluid simulation](https://doi.org/10.1145/2019406.2019419) | Control mass and momentum losses from interpolation |
| Variational pressure projection | Batty et al. (2007) · [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Minimize the kinetic energy of the velocity correction subject to constraints |
| Covectors | Nabizadeh et al. (2022) · [Covector fluids](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | Transport covectors using the flow map Jacobian |
| Neural flow maps | Deng et al. (2023) · [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | Reconstruct long trajectories from a spacetime velocity representation |
| Flow map composition | Sun et al. (2025) · [Leapfrog Flow Maps for Real-Time Fluid Simulation](https://yuchen-sun-cg.github.io/projects/lfm/) | Stagger map updates to reduce the cost of long backtraces |

**See also**  [Advection and numerical dissipation](fluids.md#advection-and-numerical-dissipation) · [Pressure projection and boundaries](fluids.md#pressure-projection-and-boundaries) · [Flow maps](fluids.md#flow-maps)

**Researchers**  [Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Andrew Selle](people.md#p-selle-andrew)

### Moving boundaries and interfaces

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Volume fractions | Hirt, Nichols (1981) · [Volume of Fluid (VOF)](https://doi.org/10.1016/0021-9991%2881%2990145-5 "Volume of fluid (VOF) method for the dynamics of free boundaries") | Represent and advect free surfaces using cell volume fractions |
| Level sets | Osher, Sethian (1988) · [Level Set](https://doi.org/10.1016/0021-9991%2888%2990002-2 "Fronts propagating with curvature-dependent speed: Algorithms based on Hamilton-Jacobi formulations") | Track a moving interface as the zero level set of an implicit function |
| Jump conditions | Fedkiw et al. (1999) · [Ghost Fluid Method](https://doi.org/10.1006/jcph.1999.6236 "A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)") | Use ghost states to handle jumps in equation data across interfaces |
| Particle level sets | Enright et al. (2002) · [A Hybrid Particle Level Set Method for Improved Interface Capturing](https://doi.org/10.1006/jcph.2002.7166) | Use escaped particles to correct interface errors caused by numerical dissipation |
| Explicit triangle meshes | Brochu, Bridson (2009) · [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) | Local topological operations and intersection-free surface evolution |
| Narrow passages | Azevedo et al. (2016) · [Preserving geometry and topology for fluid flows with thin obstacles and narrow gaps](https://cs.uwaterloo.ca/~c2batty/papers/Azevedo2016.pdf) | Preserve local connectivity around thin obstacles and in narrow gaps |
| Particle surfaces | Dagenais et al. (2017) · [Detail-Preserving Explicit Mesh Projection and Topology Matching for Particle-Based Fluids](https://profs.etsmtl.ca/epaquette/research/Papers/Dagenais.2017/) | Explicitly project a mesh and match the interface topology of a particle-based liquid |
| Multiple materials | Heiss-Synak et al. (2024) · [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | Explicitly maintain multiphase junctions and surface topology |

**Researchers**  [Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

### Exchange between materials

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Fluid–solid momentum exchange | Robinson-Mosher et al. (2008) · [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | Couple pressure to rigid and deformable body velocities |
| Particles and rigid bodies | Akinci et al. (2012) · [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | Sample boundary volumes and exchange pairwise forces |
| Cut cells | Zarifi, Batty (2017) · [A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies](https://doi.org/10.1145/3099564.3099572) | Build a positive-definite two-way coupling system on cells intersected by moving boundaries |
| Wet fabric | Fei et al. (2018) · [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | Distinguish liquid uptake between yarns, surface water, and external bulk water |
| Porous media | Tampubolon et al. (2017) · [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | Multicomponent material points, pore space, and interphase interactions |
| Lattice Boltzmann methods | Xiao et al. (2026) · [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | Couple collision and streaming of discrete velocity distributions to material point volumes |

**See also**  [Interfaces and topology changes](coupling.md#interfaces-boundaries-and-topology-changes) · [Lattice Boltzmann methods](fluids.md#lattice-boltzmann-methods) · [Locally refined LBM](https://researchconnect.stonybrook.edu/en/publications/flow-simulation-with-locally-refined-lbm/)

## Accuracy, stability and performance

**Researchers**  [Mario Botsch](people.md#p-botsch-mario) · [Teseo Schneider](people.md#p-schneider-teseo)

### Error decomposition

| Source | Controlled experiments | Quantitative metrics |
| --- | --- | --- |
| Models and boundaries | Test on independent loads, different specimens, or different scales | Displacement, load curves, relaxation, and buckling thresholds |
| Spatial discretization | Refine the mesh or raise the approximation order at a fixed time step with a well-converged solver | Field error in $L^2$, energy norm, stress errors, and flux errors |
| Time discretization | Keep the spatial model fixed and successively halve the time step | Phase, amplitude, conserved quantities, and observed order $\log_2(e_h/e_{h/2})$ |
| Iterative error | Tighten linear and nonlinear tolerances for the same discrete system | Residuals, constraint violations, and changes in the solution |
| Sampling and geometry | Repeat independent trials and compare against analytical or high-precision reference geometry | Variance, confidence intervals, volume, normals, and minimum gap |

### Calibration and uncertainty

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Bayesian calibration | Kennedy, O’Hagan (2001) · [Bayesian Calibration of Computer Models](https://doi.org/10.1111/1467-9868.00294) | Jointly account for simulation parameters, model discrepancy, and observation error |
| Measurement error | JCGM (2008) · [Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement](https://doi.org/10.59161/JCGM100-2008E) | Distinguish repeated observations from other information sources and propagate standard uncertainties |

| Stage | Factors | Quantities to report |
| --- | --- | --- |
| Instrument calibration | Scale, sensor offsets, coordinate alignment, and time synchronization | Calibration coefficients, resolution, and the mean and covariance of repeated observations |
| Material calibration | Independent tensile, compression, bending, and relaxation tests | Parameter intervals, loading rate, and history dependence |
| Propagation | For small perturbations, use the sensitivity matrix $J$ to estimate $\Sigma_y\approx J\Sigma_xJ^\mathsf{T}$. For strong nonlinearities, compare against sample-based propagation | Prediction intervals, output correlations, and sensitivity rankings |
| Independent validation | Vary specimens, loads, geometry, and boundary conditions. Report discretization error and experimental scatter separately | Prediction residuals, interval coverage, systematic bias, and failure conditions |

**See also**  [Identification and validation](inverse.md#identification-and-validation) · [Data splits and extrapolation](learning.md#data-splits-and-extrapolation)

### Trade-offs

| Choice | Quantities to record together |
| --- | --- |
| Fine meshes and high-order elements | Geometric error, degrees of freedom, quadrature points, assembly time, and solution time |
| Explicit and [implicit time integration](integration.md#time-integration-and-stability) | Stable step size, phase and damping, and cost per unit of simulated time |
| Full-order models and [model reduction](solvers.md#reduction-adaptivity-and-parallel-computing) | Offline training, projection error, online residual evaluation, and contact overhead |
| Global and local refinement | Error distribution, transfer losses, load imbalance, and peak memory |

### Numerical correctness and perception

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Verification and validation | Oberkampf, Trucano (2002) · [Verification and Validation in Computational Fluid Dynamics](https://doi.org/10.1016/S0376-0421(02)00005-2) | Discretization error estimation, code verification, and independent physical experiments |
| Collision perception | Reitsma, O’Sullivan (2008) · [Effect of Scenario on Perceptual Sensitivity to Errors in Animation](https://www.cs.cmu.edu/~psar/info/apgv08_scenario.pdf) | Compare observer sensitivity to errors across scenes and tasks |
| Perception of liquids | Um et al. (2017) · [Perceptual Evaluation of Liquid Simulation Methods](https://www.cs.cit.tum.de/fileadmin/w00cfj/cg/Research/Publications/2017/um2017sig.pdf) | Compare liquid simulations under controlled rendering conditions |
| Slender structures | Romero et al. (2021) · [Physical Validation of Simulators in Computer Graphics](https://doi.org/10.1145/3450626.3459931 "Physical validation of simulators in computer graphics: a new framework dedicated to slender elastic structures and frictional contact") | Validate large deformation and frictional contact with reproducible experiments |

**Researchers**  [Kiwon Um](people.md#p-um-kiwon)

### Data and benchmarks

| Problem | Analytical solution, experiment, or test set | Observables |
| --- | --- | --- |
| Linear elasticity and diffusion | Constant-strain patch test · Manufactured solutions · [Polytopal benchmark](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | Linear precision, spatial convergence order, and boundary fluxes |
| Slender structures | [Rod and friction experiments](https://doi.org/10.1145/3450626.3459931) · [Shell bending](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) | Equilibrium shapes, curvature, critical loads, and mesh dependence |
| Fluids | Taylor–Green vortex · Poiseuille flow · [Free-surface experiments](fluids.md#data-and-benchmarks) | Analytical decay, velocity profiles, pressure drop, and free-surface drift |
| Contact geometry | [CCD benchmark](https://continuous-collision-detection.github.io/tight_inclusion/) · [Contact models](https://arxiv.org/abs/2304.06372) | False negatives, false positives, time of impact, and penetration depth |

### Reproducible experiments

| Record | Factors |
| --- | --- |
| Scene | Geometry and mesh versions, units, materials and loads, initial state, and boundary data |
| Algorithm | Discretization order, quadrature rules, step size, stopping criteria, contact thickness, and random seed |
| Cost | Numerical precision, hardware, thread count, preprocessing and per-step timings, and peak memory |
| Reference and outputs | Manufactured solutions or independent measurements, error norms, convergence plots, raw trajectories, and camera settings |

**Records and examples**  [Graphics Replicability Stamp Initiative](https://github.com/GraphicsReplicability/replicability.graphics) · [Programming and reproducing papers](guide.md#programming-and-reproducing-papers)

## Learning resources and implementations

### Books and surveys

| Topic | Resources |
| --- | --- |
| Classical mechanics and animation | [Foundations of Physically Based Modeling and Animation](https://www.routledge.com/Foundations-of-Physically-Based-Modeling-and-Animation/House-Keyser/p/book/9781315373140) · [Physics-Based Animation](https://iphys.wordpress.com/2020/01/12/free-textbook-physics-based-animation/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) |
| Nonlinear finite elements | Bonet, Wood · [Nonlinear Continuum Mechanics for Finite Element Analysis](https://doi.org/10.1017/CBO9780511755446) |
| Deformation and fracture | [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) · [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528) |
| Mesh generation | [Quad-Mesh Generation and Processing: A Survey](https://cgg.unibe.ch/publications/quad-survey/QuadMeshingSurveyCGF.pdf) · [Hex-Mesh Generation and Processing: A Survey](https://arxiv.org/abs/2202.12670) |
| Mesh quality | [A Survey of Indicators for Mesh Quality Assessment](https://doi.org/10.1111/cgf.14779) |
| Fluids and particles | [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) · [Physics-Based Fluid Simulation in Computer Graphics: Survey, Research Trends, and Challenges](https://doi.org/10.1007/s41095-023-0368-y) · [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) |
| Multiphysics | [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |

### Courses and notes

| Course | Resources |
| --- | --- |
| Physically Based Modeling | [Witkin and Baraff](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [Notes on constraints](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) |
| Discrete differential geometry | [Discrete differential geometry](https://www.cs.cmu.edu/~kmcrane/Projects/DGPDEC/index.html) · [SIGGRAPH course on discrete differential geometry](https://geometry.caltech.edu/pubs/GSD06.pdf) |
| Continuum mechanics | [3D solid simulation tutorial](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Grid-based fluid simulation tutorial](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) · [Material point method notes](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| Particles and dynamics | [SPH tutorial](https://sph-tutorial.physics-simulation.org/) · [LBM course (2026)](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) · [Multiphysics course](https://multi.physics-simulation.org/) |

### Implementations and tools

| Area | Implementation |
| --- | --- |
| Mesh generation | [Triangle](https://www.cs.cmu.edu/~quake/triangle.html) · [TetGen](https://wias-berlin.de/software/index.jsp?id=TetGen) · [fTetWild](https://github.com/wildmeshing/fTetWild) · [Gmsh](https://gmsh.info/) |
| Discrete geometry | [libigl](https://libigl.github.io/) · [geometry-central](https://geometry-central.net/) · [CGAL](https://www.cgal.org/) |
| Finite elements | [PolyFEM](https://github.com/polyfem/polyfem) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [MFEM](https://mfem.org/) · [FEniCSx](https://fenicsproject.org/) |
| Particle- and grid-based fluids | [Jet](https://github.com/doyubkim/fluid-engine-dev) · [Mantaflow](https://github.com/thunil/mantaflow) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) |

[Problem index](#problem-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Books and surveys](literature.md) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
