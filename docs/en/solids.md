# Deformable bodies and finite elements

[中文](../solids.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Foundations and surveys](#foundations-and-surveys) · [Courses, code and benchmarks](#courses-code-and-benchmarks) · [Evaluation and implementations](#evaluation-and-implementations) · [Researchers and groups](people.md)

[Deformable solids, fracture and cutting](#deformable-solids-fracture-and-cutting) · [Finite element method (FEM)](#finite-element-method-fem) · [History-dependent materials and coupling](#history-dependent-materials-and-coupling) · [Simulation scale and solvers](#simulation-scale-and-solvers) · [Fracture and cutting](#fracture-and-cutting) · [Inverse problems, design and validation](#inverse-problems-design-and-validation) · [Literature, courses and implementations](#literature-courses-and-implementations)

## Problem index

| Systems and tasks | Methods |
| --- | --- |
| Volumetric deformation, shape control, and spatial representations | [Deformation models](#deformation-models) · [Choosing materials and representations](#choosing-materials-and-representations) · [Meshfree, Eulerian and boundary methods](#meshfree-eulerian-and-boundary-methods) |
| Continuum mechanics, constitutive models, elements, and integration | [From continuum models to discrete computation](#from-continuum-models-to-discrete-computation) · [Selected papers](#selected-papers) · [Elements and numerical integration](#elements-and-numerical-integration) · [Volume meshes and complex boundaries](#volume-meshes-and-complex-boundaries) · [Near incompressibility and locking](#near-incompressibility-and-locking) |
| Permanent deformation, relaxation, actuation, and exchange between media | [Viscoelasticity, plasticity and flow](#viscoelasticity-plasticity-and-flow) · [Active materials and fluid–structure interaction](#active-materials-and-fluidstructure-interaction) |
| High stiffness, online updates, model reduction, and multiscale methods | [Elastic time steps and nonlinear iterations](#elastic-time-steps-and-nonlinear-iterations) · [Modes, subspaces and hyper-reduction](#modes-subspaces-and-hyper-reduction) · [Rigidification, coarsening and homogenization](#rigidification-coarsening-and-homogenization) |
| Crack initiation and propagation, fragments, cutting tools, and topology | [Cracks and damage](#cracks-and-damage) · [Fragments and fracture control](#fragments-and-fracture-control) · [Tool cutting and topology updates](#tool-cutting-and-topology-updates) |
| Material calibration, actuator design, contact, and benchmarks | [Measurements and material design](#measurements-and-material-design) · [Differentiable deformation and self-contact](#differentiable-deformation-and-self-contact) · [Evaluation and implementations](#evaluation-and-implementations) |
| References, software, and reproducible experiments | [Foundations and surveys](#foundations-and-surveys) · [Courses, code and benchmarks](#courses-code-and-benchmarks) |

## Deformable solids, fracture and cutting

### Deformation models

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Elastic solids | Terzopoulos et al. (1987) · [Elastically deformable models](https://authors.library.caltech.edu/records/xreq5-2e928) | Model deformation of curves, surfaces, and volumes through metric changes and bending energy |
| Rigid–elastic decomposition | Terzopoulos, Witkin (1988) · [Physically based models with rigid and deformable components](https://doi.org/10.1109/38.20317) | Evolve global motion and relative deformation separately |
| Layered characters | Chadwick et al. (1989) · [Layered construction for deformable animated characters](https://doi.org/10.1145/74333.74358) | Separate layers for the skeleton, deformable volume, and outer surface |
| Interactive elasticity | James, Pai (1999) · [ArtDefo: accurate real time deformable objects](https://doi.org/10.1145/311535.311542) | Precompute boundary responses to update surface displacements and contact forces |
| Multiresolution models | Debunne et al. (1999) · [Interactive multiresolution animation of deformable models](https://doi.org/10.1007/978-3-7091-6423-5_13) | Refine and update deforming regions interactively |
| Directional spring response | Bourguignon, Cani (2000) · [Controlling Anisotropy in Mass-Spring Systems](https://doi.org/10.1007/978-3-7091-6344-3_9) | Control the directional response and material anisotropy of a spring network |
| Shape matching | Müller et al. (2005) · [Meshless deformations based on shape matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | Fit a transformation from the rest to the current configuration of a particle cluster to generate target positions |
| Lattice shape matching | Rivers, James (2007) · [FastLSM: fast lattice shape matching for robust real-time deformation](https://doi.org/10.1145/1276377.1276480) | Reuse statistics for overlapping clusters on a regular lattice |
| Oriented particles | Müller, Chentanez (2011) · [Solid simulation with oriented particles](https://doi.org/10.1145/2010324.1964987) | Represent local deformation through particle positions and orientations |
| Elastic frames | Gilles et al. (2011) · [Frame-based elastic models](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | Blend sparse frames into a continuous spatial transformation |
| Shape matching elements | Trusty et al. (2021) · [The shape matching element method: direct animation of curved surface models](https://doi.org/10.1145/3450626.3459772) | Drive a surface mesh directly with local shape matching elements |
| Physical parameters | Müller et al. (2022) · [Physically Based Shape Matching](https://doi.org/10.1111/cgf.14618) | Relate shape matching to material properties, geometry, and element energies |
| Texturing under large deformation | Kalinov et al. (2026) · [Physics-Inspired Procedural Texturing of Extremely Deformable Surfaces](https://doi.org/10.1145/3811353) | Adapt procedural texture scale to surface deformation to preserve detail |

**Researchers**  [Adam Bargteil](people.md#p-bargteil-adam) · [Marie-Paule Cani](people.md#p-cani-marie-paule) · [Jin Huang](people.md#p-huang-jin) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [Egor Larionov](people.md#p-larionov-egor) · [David I. W. Levin](people.md#p-levin-david) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri)

**Research groups**  [Toronto Dynamic Graphics Project](people.md#g-toronto)

**Researchers**  [Marie-Paule Cani](people.md#p-cani-marie-paule) · [Alec Jacobson](people.md#p-jacobson-alec) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

### Choosing materials and representations

| Response | Material state and unknowns | Discretization and validation |
| --- | --- | --- |
| Small strains and large rotations | Local rotation and strain in a corotated frame | Check for spurious internal forces under pure rotation and compare the response after stretching |
| Large elastic strains and near-incompressibility | Deformation gradient, volume ratio, deviatoric strain, and pressure | Use volume elements or mixed formulations. Distinguish element inversion, locking, and volume drift |
| Plastic indentation and viscoelastic recovery | History variables for plastic deformation, hardening, and relaxation | Use Lagrangian elements, material points, or reference maps. Compare residual deformation after unloading and rate dependence |
| Muscles and fibers | Rest fiber orientation, activation, and passive matrix | Use anisotropic volume elements and compare stretches parallel and transverse to the fibers |
| Thin shells and slender rods | Midsurface metric and curvature, centerline, and cross-sectional frames | Validate bending, twist, shear, and thickness changes separately |
| Cracking and cutting | Damage fields, crack tips, broken bonds, or explicit cut surfaces | Distinguish load-driven crack initiation from separation along a prescribed tool path |

### Meshfree, Eulerian and boundary methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Point-sampled solids | Müller et al. (2004) · [Point Based Animation of Elastic, Plastic and Melting Objects](https://doi.org/10.1145/1028523.1028542) | Fit deformation gradients over neighborhoods and update elastic, plastic, and melting states |
| Sparse meshless models | Faure et al. (2011) · [Sparse meshless models of complex deformable solids](https://doi.org/10.1145/2010324.1964968) | Represent complex volumes with sparse controls and samples |
| Eulerian solids | Levin et al. (2011) · [Eulerian solid simulation with contact](https://doi.org/10.1145/2010324.1964931) | Advect reference positions on a fixed grid and resolve solid contact |
| Point-based embedding | Jones et al. (2014) · [Deformation embedding for point-based elastoplastic simulation](https://doi.org/10.1145/2560795) | Reconstruct dense surface deformation from a point-based elastoplastic simulation |
| Analytical elasticity kernels | De Goes, James (2017) · [Regularized kelvinlets: sculpting brushes based on fundamental solutions of elasticity](https://doi.org/10.1145/3072959.3073595) | Construct local sculpting operations from regularized Kelvin fundamental solutions |
| Dynamic elasticity kernels | De Goes, James (2018) · [Dynamic kelvinlets: secondary motions based on fundamental solutions of elastodynamics](https://doi.org/10.1145/3197517.3201280) | Generate secondary deformation with time-dependent fundamental solutions |
| SPH for solids | Peer et al. (2018) · [An Implicit SPH Formulation for Incompressible Linearly Elastic Solids](https://doi.org/10.1111/cgf.13317) | Update linear elasticity and incompressibility constraints implicitly over particle neighborhoods |
| Dynamic boundary elements | Sugimoto et al. (2022) · [Surface‐Only Dynamic Deformables using a Boundary Element Method](https://doi.org/10.1111/cgf.14625) | Express volumetric elastodynamics in terms of boundary unknowns |
| Hyperelastic SPH | Kee et al. (2023) · [An Optimization‐based SPH Solver for Simulation of Hyperelastic Solids](https://doi.org/10.1111/cgf.14756) | Formulate time stepping for particle-based hyperelasticity as an optimization problem |
| Implicit geometry | Modi et al. (2024) · [Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation](https://doi.org/10.1145/3658184) | Learn deformation bases for different geometric representations without first meshing the volume |

**See also**  [Cloth and thin shells](cloth.md#cloth-and-thin-shells) · [Material point method](mpm.md#material-point-method-mpm) · [SPH particle discretization](sph.md#scope-of-particle-discretization) · [Soft tissue and biomimetics](characters.md#soft-tissue-and-biomimetics)

## Finite element method (FEM)

### From continuum models to discrete computation

| Quantity | Discrete relationship | Checks |
| --- | --- | --- |
| Reference configuration and displacement | Displacements map reference nodes to their current positions. Shape functions interpolate within each element | Reference volume, node ordering, Jacobian determinant sign, and units |
| Deformation gradient F | For linear tetrahedra, multiply the current edge matrix by the inverse reference edge matrix. The volume ratio is J = det F | Rigid rotation, uniform scaling, degeneracy, and inversion |
| Stored energy and stress | Differentiating hyperelastic energy per unit reference volume with respect to F gives the first Piola–Kirchhoff stress | Material frame indifference, stress in the rest configuration, and principal directions |
| Internal forces and tangent stiffness | Integrate the contraction of shape function gradients with stress. Internal forces equal the negative gradient of discrete potential energy | Check forces and tangent stiffness with central differences. Report any tangent projection separately |
| Mass and external loads | Use a consistent or lumped mass matrix. Integrate body forces over volume and tractions over boundary area | Total mass, resultant gravitational force, moments, and unit system |
| Boundary conditions | Eliminate or constrain prescribed displacements, add prescribed tractions to external loads, and enforce gap bounds at unilateral contacts | Reaction forces, constraint work, and rigid-body null modes |
| Equilibrium and dynamics | Solve for quasistatic equilibrium at each load step. Include inertia, damping, and external forcing in dynamics | Equilibrium residual, temporal error, mechanical energy, and dissipation |

**Researchers**  [Jernej Barbič](people.md#p-barbic-jernej) · [David I. W. Levin](people.md#p-levin-david) · [Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Teseo Schneider](people.md#p-schneider-teseo) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Joseph Teran](people.md#p-teran-joseph) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Geoffrey Irving](people.md#p-irving-geoffrey)

### Selected papers

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Corotational decomposition | Müller et al. (2002) · [Stable Deformations Using Stiffness Warping](https://csbio.unc.edu/mcmillan/pubs/SSCA02_muller.pdf) | Use local rotations to correct spurious forces from linear stiffness under large rotations |
| Finite volume discretization | Teran et al. (2003) · [Finite Volume Methods for the Simulation of Skeletal Muscle](https://graphics.stanford.edu/papers/fvm_sig03/) | Map tetrahedral stresses to nodal forces and include contributions from muscle fibers |
| Inverted elements | Irving et al. (2004) · [Invertible finite elements for robust simulation of large deformation](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | Extend stress evaluation to inverted states using a signed singular value decomposition |
| Quasistatic tissue simulation | Teran et al. (2005) · [Robust Quasistatic Finite Elements and Flesh Simulation](https://diglib.eg.org/items/4298110a-8085-4d14-a925-b683cc125b9e) | Modify directions of negative curvature in the tangent stiffness and iteratively solve for large-deformation equilibrium |
| StVK | Kikuuwe et al. (2009) · [An edge-based computationally efficient formulation of Saint Venant-Kirchhoff tetrahedral finite elements](https://doi.org/10.1145/1477926.1477934) | Organize elastic force evaluation for Saint Venant–Kirchhoff elements by edge |
| Distance-to-rotation energy | Chao et al. (2010) · [A simple geometric model for elastic deformations](https://doi.org/10.1145/1778765.1778775) | Model elasticity through the distance from the deformation gradient to the rotation group |
| Degenerate configurations | Civit‐Flores, Susín (2014) · [Robust Treatment of Degenerate Elements in Interactive Corotational FEM Simulations](https://doi.org/10.1111/cgf.12351) | Handle collapse of corotational elements and discontinuities in local rotation |
| Stable Neo-Hookean model | Smith et al. (2018) · [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | Combine volumetric and distortional terms in an energy that remains evaluable under severe compression |
| Spectral decomposition | Smith et al. (2019) · [Analytic Eigensystems for Isotropic Distortion Energies](https://doi.org/10.1145/3241041) | Derive analytical eigenvalues and eigendirections of the Hessian of an isotropic energy |
| Fiber inversion | Kim et al. (2019) · [Anisotropic elasticity for inversion-safety and element rehabilitation](https://doi.org/10.1145/3306346.3323014) | Response of anisotropic fiber energies during element collapse and recovery |
| Rotation invariance | Lin et al. (2024) · [Analytic rotation-invariant modelling of anisotropic finite elements](https://doi.org/10.1145/3666086) | Rotational invariants and their derivatives for anisotropic finite elements |

**Researchers**  [Theodore Kim](people.md#p-kim-theodore) · [Breannan Smith](people.md#p-smith-breannan) · [Joseph Teran](people.md#p-teran-joseph)

**Research groups**  [Pixar Research](people.md#g-pixar)

### Elements and numerical integration

| Approximation space | Quadrature and degrees of freedom | Sources of error |
| --- | --- | --- |
| Linear tetrahedra | F is constant within each element, so one quadrature point suffices for a homogeneous hyperelastic energy | Ill-conditioning of flat elements and locking near incompressibility. Integrate the mass matrix separately |
| Trilinear hexahedra | Isoparametric mapping and multipoint Gaussian quadrature, with optional stabilization for reduced integration | Distortion, volumetric locking, and zero-energy modes from underintegration |
| Higher-order tetrahedra and splines | Edge, face, or control-point degrees of freedom raise the approximation order for curved boundaries and displacements | Order of the geometry mapping, nonlinear quadrature, and checks for interior inversion |
| Mixed elements | Interpolate displacement and pressure separately, then solve jointly or condense variables locally | Discrete stability, pressure oscillations, and volume error |
| Embedded and cut elements | Decouple the background mesh from the physical boundary and integrate over the physical domain | Thin connections, small volume fractions, and basis functions spanning interfaces |

### Volume meshes and complex boundaries

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Tetrahedral quality | Alliez et al. (2005) · [Variational tetrahedral meshing](https://doi.org/10.1145/1073204.1073238) | Improve node positions and element quality by variational optimization |
| Implicit domains | Labelle, Shewchuk (2007) · [Isosurface stuffing: fast tetrahedral meshes with good dihedral angles](https://doi.org/10.1145/1276377.1276448) | Generate tetrahedra using regular lattice stencils and isosurface cuts |
| Polyhedra | Wicke et al. (2007) · [A Finite Element Method on Convex Polyhedra](https://doi.org/10.1111/j.1467-8659.2007.01058.x) | Construct a finite element discretization on convex polyhedra |
| Harmonic bases | Martin et al. (2008) · [Polyhedral Finite Elements Using Harmonic Basis Functions](https://doi.org/10.1111/j.1467-8659.2008.01293.x) | Solve local harmonic problems to construct polyhedral shape functions |
| Embedded meshes | Nesme et al. (2009) · [Preserving topology and elasticity for embedded deformable models](https://doi.org/10.1145/1531326.1531358) | Preserve the topology and elasticity of disconnected components on a coarse grid |
| Quadratic elements | Bargteil, Cohen (2014) · [Animation of Deformable Bodies with Quadratic Bézier Finite Elements](https://doi.org/10.1145/2567943) | Use a Bézier basis for higher-order deformation within tetrahedra |
| Complex inputs | Hu et al. (2018) · [Tetrahedral meshing in the wild](https://doi.org/10.1145/3197517.3201353) | Tetrahedralize defective triangle meshes within a prescribed geometric tolerance |
| Fast volume meshing | Hu et al. (2020) · [Fast tetrahedral meshing in the wild](https://doi.org/10.1145/3386569.3392385) | Accelerate tetrahedralization of complex surfaces through local insertion and optimization |
| Higher-order meshes | Jiang et al. (2021) · [Bijective and coarse high-order tetrahedral meshes](https://doi.org/10.1145/3450626.3459840) | Control boundary error and ensure bijective mappings for curved tetrahedra |
| Spline shells | Meng et al. (2026) · [Efficient B-Spline Finite Elements for Cloth Simulation](https://simulation-intelligence.github.io/BS-Cloth/) | Discretize curvature and membrane strain with continuous basis functions |
| Polytopal discretizations | Liu et al. (2026) · [Polytopal Discretizations for Elliptic PDEs](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | Compare elliptic PDE discretizations on general polygonal and polyhedral meshes |
| Surface chamfering | Diazzi et al. (2026) · [Surface chamfering for robust tetrahedral meshing](https://doi.org/10.1145/3811395) | Chamfer surfaces to handle difficult geometric configurations in tetrahedral meshing |

**Researchers**  [Mario Botsch](people.md#p-botsch-mario) · [Jiong Chen](people.md#p-chen-jiong) · [Xifeng Gao](people.md#p-gao-xifeng) · [Christian Hafner](people.md#p-hafner-christian) · [Yin Yang](people.md#p-yang-yin) · [Hang Si](people.md#p-si-hang)

**Research groups**  [NYU Geometric Computing Lab](people.md#g-nyu-gcl)

**See also**  [Mesh generation and discrete geometry](models.md#mesh-generation-and-discrete-geometry) · [Embedded and unfitted discretizations](models.md#embedded-and-unfitted-discretizations)

### Near incompressibility and locking

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Volume preservation | Irving et al. (2007) · [Volume conserving finite element simulations of deformable models](https://doi.org/10.1145/1276377.1276394) | Discretize volume changes to handle nearly incompressible materials |
| Multilevel hexahedral methods | Dick et al. (2011) · [A real-time multigrid finite hexahedra method for elasticity simulation using CUDA](https://doi.org/10.1016/j.simpat.2010.11.005) | Regular hexahedral hierarchies and parallel elasticity updates |
| Displacement and pressure | [Mixed finite elements](#elements-and-numerical-integration) | Treat pressure as an independent variable and test the displacement and pressure spaces for inf-sup stability |
| Locking-resistant tetrahedra | Frâncu et al. (2021) · [Locking-Proof Tetrahedra](https://doi.org/10.1145/3444949) | Modify the discretization of local volume constraints to alleviate volumetric locking |
| Element comparison | Schneider et al. (2022) · [A Large-Scale Comparison of Tetrahedral and Hexahedral Elements for Solving Elliptic PDEs with the Finite Element Method](https://doi.org/10.1145/3508372) | Compare tetrahedra and hexahedra across polynomial orders and computational costs under comparable boundary conditions |
| Mixed multigrid | Ruan et al. (2024) · [MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics](https://asia.siggraph.org/2024/presentation/?id=papers_148&sess=sess141) | Solve jointly for displacement and pressure in nonlinear, nearly incompressible materials |

**See also**  [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization) · [Time integration and stability](integration.md#time-integration-and-stability) · [Incremental potential contact](contact.md#incremental-potential-contact-ipc)

## History-dependent materials and coupling

### Viscoelasticity, plasticity and flow

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Inelastic models | Terzopoulos, Fleischer (1988) · [Modeling Inelastic Deformation: Viscoelasticity, Plasticity, Fracture](https://doi.org/10.1145/54852.378522) | Use material history to describe permanent deformation, delayed response, and failure |
| Virtual clay | Dewaele, Cani (2004) · [Interactive Global and Local Deformations for Virtual Clay](https://www.sciencedirect.com/science/article/pii/S1524070304000505) | Control local deformation and global volume in interactive sculpting |
| Large plastic flow | Bargteil et al. (2007) · [A finite element method for animating large viscoplastic flow](https://doi.org/10.1145/1276377.1276397) | Remesh tetrahedra at large strains and transfer plastic state |
| Thin features | Wojtan, Turk (2008) · [Fast viscoelastic behavior with thin features](https://doi.org/10.1145/1360612.1360646) | Separate the surface that tracks fine detail from the computational volume in viscoelastic flow |
| Local remeshing | Wicke et al. (2010) · [Dynamic local remeshing for elastoplastic simulation](https://doi.org/10.1145/1833351.1778786) | Assess distortion and update elastoplastic state in affected regions |
| Yielding in sand | Klár et al. (2016) · [Drucker-prager elastoplasticity for sand animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | Apply pressure-dependent Drucker–Prager plasticity at material points |
| Nonequilibrium elasticity | Fang et al. (2019) · [Silly rubber: an implicit material point method for simulating non-equilibrated viscoelastic and elastoplastic solids](https://doi.org/10.1145/3306346.3322968) | Track internal state at material points and time-dependent elastic relaxation |
| Directional yielding | Schreck, Wojtan (2020) · [A Practical Method for Animating Anisotropic Elastoplastic Materials](https://doi.org/10.1111/cgf.13914) | Control elasticity and plasticity separately along material directions |
| Energy consistency | Li et al. (2022) · [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | Include history variables and inelastic dissipation in optimization-based time integration |
| Mixed discretization | Daviet (2026) · [Mixed Material Point Methods for Stiff Elastoplasticity](https://doi.org/10.1145/3811345) | Use mixed material point methods for stiff elastoplastic materials |

### Active materials and fluid–structure interaction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Liquids and shells | Robinson-Mosher et al. (2008) · [Two-way coupling of fluids to rigid and deformable solids and shells](https://doi.org/10.1145/1360612.1360645) | Use pressure and boundary velocities to update rigid bodies, thin shells, and volume elements together |
| Meshless coupling | He et al. (2012) · [Staggered meshless solid-fluid coupling](https://doi.org/10.1145/2366145.2366168) | Couple solid and fluid samples through staggered updates |
| Self-propelled soft bodies | Tan et al. (2012) · [Soft body locomotion](https://doi.org/10.1145/2185520.2185522) | Deformation-based actuation, ground contact, and motion control |
| Character design | Skouras et al. (2013) · [Computational design of actuated deformable characters](https://studios.disneyresearch.com/2013/07/21/computational-design-of-actuated-deformable-characters/) | Infer soft-body geometry and actuator placement from target poses |
| Magnetoelastic shells | Chen et al. (2022) · [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | Joint design of magnetic moments, external fields, and shell bending |
| Contact proxies | Xie et al. (2023) · [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | Split the interface contact solve in Lagrangian fluid–solid systems |

**See also**  [Sand, snow and granular materials](mpm.md#sand-snow-and-granular-materials) · [Fluid–structure interaction](fluids.md#fluidstructure-interaction) · [Interfaces, boundaries and topology changes](coupling.md#interfaces-boundaries-and-topology-changes)

## Simulation scale and solvers

### Elastic time steps and nonlinear iterations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Multigrid | Zhu et al. (2010) · [An efficient multigrid method for the simulation of high-resolution elastic solids](https://doi.org/10.1145/1731047.1731054) | Reduce errors at multiple spatial scales in high-resolution elasticity systems |
| Sparse updates | Hecht et al. (2012) · [Updated sparse cholesky factors for corotational elastodynamics](https://doi.org/10.1145/2231816.2231821) | Reuse and locally update the Cholesky factorization for corotational elasticity |
| Local–global projection | Bouaziz et al. (2014) · [Projective dynamics: fusing constraint projections for fast simulation](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html) | Find deformations satisfying local material constraints, then balance inertia and elasticity globally |
| Quasi-Newton methods | Liu et al. (2017) · [Quasi-newton methods for real-time simulation of hyperelastic materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | Minimize hyperelastic energy using a reusable Hessian approximation and iteration history |
| Variable splitting | Narain et al. (2016) · [ADMM ⊇ Projective Dynamics: Fast Simulation of General Constitutive Models](https://www.cse.iitd.ac.in/~narain/admm-pd/) | Separate element constitutive updates from global kinematic compatibility |
| Corotational operator splitting | Kugelstadt et al. (2018) · [Fast Corotated FEM using Operator Splitting](https://doi.org/10.1111/cgf.13520) | Update the contributions to corotational elasticity separately |
| Domain decomposition | Li et al. (2019) · [Decomposed optimization time integrator for large-step elastodynamics](https://doi.org/10.1145/3306346.3322951) | Partition the incremental potential for large elastic time steps among subdomains and reconcile interface states |
| Local second-order methods | Lan et al. (2023) · [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | Update elastic and contact potentials over local blocks of degrees of freedom |
| Vertex blocks | Chen et al. (2024) · [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | Apply block coordinate descent to 3D vertex positions and update independent sets in parallel |
| Augmented constraints | Giles et al. (2025) · [Augmented Vertex Block Descent](https://doi.org/10.1145/3731195) | Combine multiplier corrections and vertex updates for stiff constraints |
| Parallel iteration | Lan et al. (2025) · [JGS2: Near Second-order Converging Jacobi/Gauss-Seidel for GPU Elastodynamics](https://doi.org/10.1145/3731183) | Combine Jacobi and Gauss–Seidel iterations to accelerate GPU elasticity solves |
| Local Schur relaxation | Qin et al. (2026) · [SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation](https://doi.org/10.1145/3872759) | Approximate the response of neighboring degrees of freedom to reduce artificial stiffness in local vertex updates |
| Nonlocal pairwise descent | Luo et al. (2026) · [Semi-Implicit Pairwise Descent for Nonlocal Continuum Mechanics](https://arxiv.org/abs/2609.09834) | Rewrite finite element internal forces as pairwise interactions and treat hyperelasticity, contact, and friction semi-implicitly |

**Researchers**  [Tiantian Liu](people.md#p-liu-tiantian)

### Modes, subspaces and hyper-reduction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Linear modes | Pentland, Williams (1989) · [Good Vibrations: Modal Dynamics for Graphics and Animation](https://doi.org/10.1145/74333.74355) | Project small-amplitude dynamics onto mass-orthogonal modes |
| Dynamic textures | James, Pai (2002) · [DyRT: dynamic response textures for real time deformation simulation with graphics hardware](https://doi.org/10.1145/566654.566621) | Precompute modal responses for real-time secondary surface motion |
| Modal warping | Choi, Ko (2005) · [Modal Warping: Real-Time Simulation of Large Rotational Deformation and Manipulation](https://doi.org/10.1109/TVCG.2005.13) | Correct large-rotation errors in linear displacement modes with local rotation fields |
| Nonlinear model reduction | Barbič, James (2005) · [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://doi.org/10.1145/1073204.1073300) | Precompute polynomial coefficients for StVK internal forces in a reduced space |
| Sparse cubature | An et al. (2008) · [Optimizing cubature for efficient integration of subspace deformations](https://doi.org/10.1145/1409060.1409118) | Select representative elements and weights to approximate reduced internal forces |
| Online learning | Kim, James (2009) · [Skipping steps in deformable simulation with online model reduction](https://doi.org/10.1145/1618452.1618469) | Enrich the subspace incrementally from simulation snapshots and switch solvers based on error |
| Local deformation | Harmon, Zorin (2013) · [Subspace integration with local deformations](https://doi.org/10.1145/2461912.2461922) | Allow local high-frequency responses outside the global basis |
| Articulated self-contact | Teng et al. (2014) · [Simulating articulated subspace self-contact](https://doi.org/10.1145/2601097.2601181) | Approximate contact deformation in articulated subdomains |
| Local full-space simulation | Teng et al. (2015) · [Subspace condensation: full space adaptivity for subspace deformations](https://doi.org/10.1145/2766904) | Use condensation to couple local full-space degrees of freedom to distant reduced regions |
| Hyper-reduced projection | Brandt et al. (2018) · [Hyper-reduced projective dynamics](https://doi.org/10.1145/3197517.3201387) | Reduce the number of local projections and global degrees of freedom |
| Latent space | Fulton et al. (2019) · [Latent‐space Dynamics for Reduced Deformable Simulation](https://doi.org/10.1111/cgf.13645) | Represent deformable motion in a nonlinear latent space |
| Contact adaptivity | Trusty et al. (2024) · [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | Adapt the time integration subspace to contact |

**Researchers**  [Doug L. James](people.md#p-james-doug)

### Rigidification, coarsening and homogenization

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Heterogeneous materials | Kharevych et al. (2009) · [Numerical coarsening of inhomogeneous elastic materials](https://doi.org/10.1145/1531326.1531357) | Fit effective elasticity for coarse elements to fine-scale boundary responses |
| Data-driven elements | Chen et al. (2015) · [Data-driven finite elements for geometry and material design](https://doi.org/10.1145/2766889) | Fit a coarse constitutive model to fine-scale training data |
| Dynamic coarsening | Chen et al. (2017) · [Dynamics-aware numerical coarsening for fabrication design](https://doi.org/10.1145/3072959.3073669) | Account for inertia and dynamic response during coarsening |
| Discontinuous shape functions | Chen et al. (2018) · [Numerical coarsening using discontinuous shape functions](https://doi.org/10.1145/3197517.3201386) | Preserve the effects of material or geometric discontinuities on coarse element responses |
| Material adaptivity | Chen et al. (2019) · [Material-adapted refinable basis functions for elasticity simulation](https://jiongchen.github.io/files/rbf-paper.pdf) | Build hierarchically refinable elasticity bases from the material distribution |
| Local rigidification | Mercier-Aubin et al. (2022) · [Adaptive rigidification of elastic solids](https://doi.org/10.1145/3528223.3530124) | Temporarily merge regions undergoing little deformation into rigid bodies |
| Higher-order interpolation | Chan‐Lock et al. (2022) · [High‐Order Elasticity Interpolants for Microstructure Simulation](https://doi.org/10.1111/cgf.14624) | Construct higher-order approximations to the elastic response of repeating microstructures |
| Adaptive affine approximation | Mercier‐Aubin et al. (2026) · [Affinification: A Fine Approximation of Deformations](https://www.alexandremercieraubin.com/Work/papers/Affinification/) | Approximate local fine-grid degrees of freedom with affine motion |
| Shellular unit cells | Cen, Wang (2026) · [GPU-Accelerated Reissner--Mindlin Homogenization for Shellular Unit Cells from Implicit Geometry](https://sa2026.conference-schedule.org/presentation/?id=papers_1344&sess=sess116) | Perform Reissner–Mindlin homogenization of shellular microstructures on the GPU |
| Progressive refinement for volumetric elasticity | Zhang et al. (2026) · [Progressing Level-of-Detail Animation for Volumetric Elastodynamics](https://doi.org/10.1145/3811383) | Preview volumetric FEM animations at coarse resolution and preserve motion features through successive refinements |

**Researchers**  [François Faure](people.md#p-faure-francois) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Dinesh K. Pai](people.md#p-pai-dinesh) · [Sören Pirk](people.md#p-pirk-soren) · [Melina Skouras](people.md#p-skouras-melina) · [Weiwei Xu](people.md#p-xu-weiwei)

**See also**  [Reduction, adaptivity and parallel computing](solvers.md#reduction-adaptivity-and-parallel-computing) · [Affine bodies and local deformation](rigid.md#affine-bodies-and-local-deformation) · [Modes and acoustic radiation](sound.md#modes-propagation-and-reconstruction)

## Fracture and cutting

### Cracks and damage

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Brittle fracture | O’Brien, Hodgins (1999) · [Graphical Modeling and Animation of Brittle Fracture](https://jamesobrien.com/papers/Obrien-GMA-1999-08/index.html) | Determine initial crack direction using a nodal separation criterion and split tetrahedra locally |
| Stiff materials | Müller et al. (2001) · [Real-Time Simulation of Deformation and Fracture of Stiff Materials](https://doi.org/10.1007/978-3-7091-6240-8_11) | Simulate stress and fracture in solids undergoing small deformations in real time |
| Ductile fracture | O'Brien et al. (2002) · [Graphical modeling and animation of ductile fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | Incorporate plastic flow and fracture after irreversible deformation accumulates |
| Meshless fracture | Pauly et al. (2005) · [Meshless animation of fracturing solids](https://graphics.cs.kuleuven.be/publications/MAOFS2005/index.html) | Adapt neighborhood visibility and point support as cracks evolve |
| Multilayer thin plates | Busaryev et al. (2013) · [Adaptive fracture simulation of multi-layered thin plates](https://doi.org/10.1145/2461912.2461920) | Adaptively propagate cracks in layered materials |
| Implicit cracks | Hegemann et al. (2013) · [A level set method for ductile fracture](https://doi.org/10.1145/2485895.2485908) | Represent fracture surfaces in ductile materials with level sets |
| Tearing of thin sheets | Pfaff et al. (2014) · [Adaptive tearing and cracking of thin sheets](https://doi.org/10.1145/2601097.2601132) | Rebuild the local triangle mesh along a crack path |
| Boundary elements | Hahn, Wojtan (2015) · [High-resolution brittle fracture simulation with boundary elements](https://research-explorer.ista.ac.at/record/1633) | Discretize only the exterior and crack surfaces and update propagation direction from crack-tip fields |
| Peridynamics | Chen et al. (2017) · [Peridynamics‐Based Fracture Animation for Elastoplastic Solids](https://doi.org/10.1111/cgf.13236) | Represent cracks through nonlocal particle bonds and their failure |
| Continuum damage | Wolper et al. (2019) · [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | Couple damage evolution to material point dynamics |
| Nonlocal hyperelasticity | Xu et al. (2018) · [Reformulating Hyperelastic Materials with Peridynamic Modeling](https://doi.org/10.1111/cgf.13553) | Derive peridynamic interactions from continuum hyperelastic models |
| Plasticity and phase fields | Zhao et al. (2020) · [A Novel Plastic Phase‐Field Method for Ductile Fracture with GPU Optimization](https://doi.org/10.1111/cgf.14130) | Update plasticity and a continuous fracture phase field on the GPU |
| Extended finite elements | Chitalu et al. (2020) · [Displacement‐Correlated XFEM for Simulating Brittle Fracture](https://doi.org/10.1111/cgf.13953) | Enrich the approximation space with degrees of freedom for displacement jumps across cracks |
| Explicit cracks in MPM | Fan et al. (2022) · [Simulating Brittle Fracture with Material Points](https://doi.org/10.1145/3522573) | Couple material points with an explicit crack representation for brittle fracture |
| Graph-based finite elements | Mandal et al. (2022) · [Remeshing‐free Graph‐based Finite Element Method for Fracture Simulation](https://doi.org/10.1111/cgf.14725) | Change discrete connectivity to reduce remeshing during fracture |
| Shell fracture | Fan et al. (2025) · [A Hybrid Lagrangian–Eulerian Formulation of Thin‐Shell Fracture](https://doi.org/10.1111/cgf.15273) | Track cracks in thin shells with a hybrid Lagrangian–Eulerian representation |
| Elastoplastic particles | Probst, Teschner (2026) · [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | Simulate fracture in SPH using StVK elasticity and evolving plastic deformation |

**Researchers**  [Xiaowei He](people.md#p-he-xiaowei)

### Fragments and fracture control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Volumetric approximation | Müller et al. (2013) · [Real time dynamic fracture with volumetric approximate convex decompositions](https://doi.org/10.1145/2461912.2461934) | Subdivide geometry dynamically in response to impacts and generate rigid fragments |
| Local refinement | Chen et al. (2014) · [Physics-inspired adaptive fracture refinement](https://doi.org/10.1145/2601097.2601115) | Increase local geometric resolution where fracture requires it |
| Surface-based fracture | Zhu et al. (2015) · [Simulating rigid body fracture with surface meshes](https://doi.org/10.1145/2766942) | Update rigid fragments using surface meshes |
| Boundary element acceleration | Hahn, Wojtan (2016) · [Fast approximations for boundary element based brittle fracture simulation](https://doi.org/10.1145/2897824.2925902) | Update the boundary element solution approximately to reduce the cost of system changes as cracks grow |
| Fracture energy release | Li et al. (2018) · [Energized Rigid Body Fracture](https://cal.cs.umbc.edu/Papers/Li-2018-ERB/) | Account for stored energy released when breakable constraints are removed |
| Directional control | Cao et al. (2020) · [Fracture Patterns Design for Anisotropic Models with the Material Point Method](https://doi.org/10.1111/cgf.14129) | Use material anisotropy to steer crack paths in MPM |
| Fracture modes | Sellán et al. (2023) · [Breaking Good: Fracture Modes for Realtime Destruction](https://doi.org/10.1145/3549540) | Precompute likely fracture modes and combine them at runtime to determine fragment layouts under impact |

### Tool cutting and topology updates

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Soft-body incisions | Bielser et al. (1999) · [Interactive Cuts through 3‐Dimensional Soft Tissue](https://doi.org/10.1111/1467-8659.00325) | Split a volume mesh along the surface swept by a tool and update the boundary |
| Local and global models | Cotin et al. (2000) · [A hybrid elastic model for real-time cutting, deformations, and force feedback for surgery training and simulation: ](https://doi.org/10.1007/pl00007215) | Combine a locally cuttable region with a precomputed elastic model |
| State machines | Bielser et al. (2004) · [A state machine for real-time cutting of tetrahedral meshes](https://doi.org/10.1016/j.gmod.2004.05.009) | Select local changes to tetrahedral connectivity according to the cut state |
| Virtual nodes | Molino et al. (2004) · [A virtual node algorithm for changing mesh topology during simulation](https://doi.org/10.1145/1015706.1015734) | Duplicate cut elements and nodes to separate displacement fields across material subdomains |
| Thin-shell detail | Kaufmann et al. (2009) · [Enrichment textures for detailed cutting of shells](https://doi.org/10.1145/1531326.1531356) | Use enrichment textures to represent cuts finer than the mesh |
| Hexahedra | Dick et al. (2011) · [A Hexahedral Multigrid Approach for Simulating Cuts in Deformable Objects](https://doi.org/10.1109/tvcg.2010.268) | Propagate the elastic response to cutting using multigrid |
| Coupled contact | Courtecuisse et al. (2014) · [Real-time simulation of contact and cutting of heterogeneous soft-tissues](https://doi.org/10.1016/j.media.2013.11.001) | Resolve cuts and contact jointly in heterogeneous materials |
| XFEM | Koschier et al. (2017) · [Robust eXtended finite elements for complex cutting of deformables](https://doi.org/10.1145/3072959.3073666) | Enrich the original elements with additional degrees of freedom for complex cut surfaces |
| Projective dynamics | Li et al. (2021) · [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | Update a sparse factorization progressively after topology changes |
| Boolean cutting | Ton‐That et al. (2024) · [Generalized eXtended Finite Element Method for Deformable Cutting via Boolean Operations](https://doi.org/10.1111/cgf.15184) | Use Boolean operations to partition material in generalized extended finite elements |
| Mesh quality control | Zeng, Courtecuisse (2025) · [Dynamic Cutting Simulation Using Elastic Snapping for Mesh Quality Optimization](https://doi.org/10.1111/cgf.70005) | Snap nearby nodes elastically to improve element quality around cuts |
| Cutting with cage deformation | Saeed et al. (2026) · [Fast Cutting of Cage Based Deformation with Walk on Spheres](https://doi.org/10.1145/3799902.3811051) | Compute harmonic weights with walk on spheres and update only paths invalidated by a local cut |

**Researchers**  [Jessica Hodgins](people.md#p-hodgins-jessica) · [Ben Jones](people.md#p-jones-ben) · [Jia-Ming Lu](people.md#p-lu-jia-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Mark Pauly](people.md#p-pauly-mark) · [Chris Wojtan](people.md#p-wojtan-chris)

**Research groups**  [Berkeley Graphics](people.md#g-berkeley) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [ISTA Visual Computing](people.md#g-ista)

**Further reading**  [Fracture and visual effects projects · Ben Jones](https://users.cs.utah.edu/~benjones/) · [Fragment stacking](rigid.md#stacking-and-iterative-solvers) · [Folding and failure](cloth.md#wrinkles-folds-and-failure)

## Inverse problems, design and validation

### Measurements and material design

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Tissue capture | Bickel et al. (2009) · [Capture and modeling of non-linear heterogeneous soft tissue](https://doi.org/10.1145/1531326.1531395) | Estimate nonlinear, heterogeneous responses from multiple loads and surface observations |
| Example-based materials | Martin et al. (2011) · [Example-based elastic materials](https://doi.org/10.1145/2010324.1964967) | Encode target shapes in an elastic model |
| Principal stretch design | Xu et al. (2015) · [Nonlinear material design using principal stretches](https://doi.org/10.1145/2766917) | Construct and edit nonlinear material responses in terms of principal stretches |
| Microstructures | Schumacher et al. (2015) · [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | Achieve a target effective stiffness with manufacturable unit cells |
| Hyperelastic calibration | Miguel et al. (2016) · [Modeling and Estimation of Energy‐Based Hyperelastic Objects](https://doi.org/10.1111/cgf.12840) | Estimate the strain energy function from observed loading sequences |
| Dynamic identification | Hahn et al. (2019) · [Real2Sim: visco-elastic parameter estimation from dynamic motion](https://doi.org/10.1145/3355089.3356548) | Estimate viscoelastic parameters from motion over time |
| Sag-free initialization | Hsu et al. (2022) · [A general two-stage initialization for sag-free deformable simulations](https://doi.org/10.1145/3528223.3530165) | Adjust the reference shape to compensate for equilibrium deformation under gravity |
| Neural materials | Li et al. (2023) · [Neural Metamaterial Networks for Nonlinear Material Design](https://doi.org/10.1145/3618325) | Learn a mapping from microstructure to nonlinear mechanical response |

**Researchers**  [Bernd Bickel](people.md#p-bickel-bernd)

**Research groups**  [ISTA · Bickel Group](people.md#g-ista-bickel)

### Differentiable deformation and self-contact

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Reduced-order control | Barbič et al. (2009) · [Deformable object animation using reduced optimal control](https://doi.org/10.1145/1531326.1531359) | Infer external force trajectories using subspace dynamics |
| Inverse elasticity | Chen et al. (2014) · [An asymptotic numerical method for inverse elastic shape design](https://doi.org/10.1145/2601097.2601189) | Recover the reference configuration along a loading path |
| Differentiable projection | Du et al. (2021) · [DiffPD: Differentiable Projective Dynamics](https://github.com/mit-gfx/diff_pd_public) | Reuse the local–global structure of projective dynamics to compute gradients |
| Smooth contact | Larionov et al. (2021) · [Frictional Contact on Smooth Elastic Solids](https://elrnv.com/projects/frictional-contact-on-smooth-elastic-solids/) | Model frictional contact on smooth elastic surfaces |
| Remeshing under contact | Ferguson et al. (2023) · [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | Adapt the discretization within a time step while preserving contact conditions |
| Differentiable quadrature | Daviet et al. (2025) · [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | Learn finite element quadrature on evolving domains and propagate gradients |
| Moving meshes | Wen et al. (2025) · [Optimal r-Adaptive In-Timestep Remeshing for Elastodynamics](https://doi.org/10.1145/3731204) | Relocate nodes within a time step to adapt to local elastic deformation |

**Researchers**  [Tao Du](people.md#p-du-tao)

**Research groups**  [MIT Computational Design and Fabrication Group](people.md#g-mit-cdfg)

### Evaluation and implementations

| Test | Parameters to vary | Measurements |
| --- | --- | --- |
| Element patch test | Rigid rotation, affine stretch, and pure shear | Stress, resultant internal force and moment, and error in the directional derivative of energy |
| Beam bending and Cook’s membrane | Mesh size, element order, Poisson’s ratio, and quadrature rule | Tip deflection, energy norm, pressure oscillations, and signs of locking |
| Compression and torsion | Progressively increase compression and twist angle, then unload | min J, count of negative-volume elements, reaction force curve, and recovery |
| Decay and plasticity | Vary the loading rate at fixed time step and mesh resolution | Vibration frequency, logarithmic decrement, residual deformation after unloading, and energy balance |
| Contact and subspaces | Move the load beyond the training locations and vary local accuracy | Contact area, minimum gap, peak stress, and offline cost |
| Notched specimens | Mesh orientation, initial crack length, fracture energy, and phase-field length scale | Crack initiation load, path, branching, fracture surface area, and dissipation |
| Tool paths | Repeated cuts, intersections with existing cuts, and near-vertex passes | Volume and mass balance, connected components, penetration across cut surfaces, and worst element quality |

**See also**  [Control and inverse problems](inverse.md#control-design-and-inverse-problems) · [Learning material models](learning.md#materials-and-constitutive-laws) · [Contact validation](contact.md#friction-and-validation)

## Literature, courses and implementations

### Foundations and surveys

- Nealen et al. (2006) · [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x)
- Muguercia et al. (2014) · [Fracture modeling in computer graphics](https://doi.org/10.1016/j.cag.2014.08.006)
- Wu et al. (2015) · [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528)
- Bender et al. (2017) · [A Survey on Position Based Dynamics](https://www.animation.rwth-aachen.de/publication/0553/)
- Romero et al. (2021) · [Physical validation of simulators in computer graphics: a new framework dedicated to slender elastic structures and frictional contact](https://doi.org/10.1145/3450626.3459931)

### Courses, code and benchmarks

| Topic | Resources |
| --- | --- |
| Mechanics and finite elements | [FEM Simulation of 3D Deformable Solids](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) · [Teaching code](https://github.com/phys-sim-book/solid-sim-tutorial) |
| Lectures in Chinese | [Fast physics-based simulation of elastic deformation (in Chinese)](https://www.bilibili.com/video/BV1gf4y1G7CZ?p=5) · [Linearization and model reduction in elasticity simulation (in Chinese)](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) |
| Model reduction and parallelism | [Barbič · Model Reduction](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [Parallel Iterative Solvers for Real-Time Elastic Deformations](https://mfratarcangeli.github.io/publication/sa2018course/) |
| Elasticity solvers | [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark) · [SOFA](https://www.sofa-framework.org/) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) |
| Contact and gradients | [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [Differentiable deformation with contact](https://huangzizhou.github.io/research/diffipc.html) |
| Meshes and benchmarks | [TetWild](https://github.com/Yixin-Hu/TetWild) · [fTetWild](https://github.com/wildmeshing/fTetWild) · [Data and scripts for comparing tetrahedra and hexahedra](https://github.com/polyfem/tet-vs-hex) |

**Index**  [Deformable body and contact software](software.md#deformables-and-contact) · [Books and surveys](literature.md#books-and-surveys)

[Problem index](#problem-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
