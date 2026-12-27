# Books, surveys and literature search

[中文](../literature.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Resources](../../README_EN.md#resources) · [Researchers and groups](people.md)

- **[Books and surveys](#books-and-surveys)**  [General textbooks](#general-textbooks) · [Specialized textbooks](#specialized-textbooks) · [Surveys and tutorials](#surveys-and-tutorials) · [Natural phenomena, sound and computing](#natural-phenomena-sound-and-computing) · [Mathematics and scientific computing](#mathematics-and-scientific-computing)
- **[Conferences, journals and search](#conferences-journals-and-search)**  [Conferences and specialist venues](#conferences-and-specialist-venues) · [Journals and proceedings](#journals-and-proceedings) · [Literature and code search](#literature-and-code-search) · [Chinese-language communities and archives](#chinese-language-communities-and-archives)

**Find surveys by topic**  [Rigid bodies and contact](#rigid-bodies-and-contact) · [Deformables and slender structures](#deformables-and-slender-structures) · [Fluids and multiphysics](#fluids-and-multiphysics) · [Natural phenomena and characters](#natural-phenomena-and-characters) · [Modeling and solvers](#modeling-and-solvers) · [Inverse problems and learning](#inverse-problems-and-learning)

## Books and surveys

### General textbooks

| Reference | Contents and editions |
| --- | --- |
| Erleben, Sporring, Henriksen, Dohlmann · [Physics-Based Animation](https://iphys.wordpress.com/2020/01/12/free-textbook-physics-based-animation/) | 2005 textbook on rigid bodies, collisions, constraints, and deformation. The authors provide access to an electronic edition |
| House, Keyser · [Foundations of Physically Based Modeling and Animation](https://www.routledge.com/Foundations-of-Physically-Based-Modeling-and-Animation/House-Keyser/p/book/9781315373140) | Fundamentals of physical modeling, particles, and animation. [Chinese edition contents](https://book.douban.com/subject/35287308/) · [Book overview in Chinese](https://zhuanlan.zhihu.com/p/342390945) |
| Li, Jiang, Luo et al. · [Physics-Based Simulation](https://phys-sim-book.github.io/) | Open textbook on optimization-based simulation, contact, finite elements, and the material point method, with example programs |
| Parent · [Computer Animation, 3rd edition](https://www.sciencedirect.com/book/9780124158429/computer-animation) | Computer animation. [Chinese translation](https://book.douban.com/subject/30369027/) · Parent, Hogue · [4th edition](https://www.sciencedirect.com/book/9780443135125/computer-animation) |

### Specialized textbooks

| Topic | Reference | Topics covered |
| --- | --- | --- |
| Multibody systems | Featherstone · [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | Spatial vectors, recursive algorithms, and articulated systems |
| Cloth | Stuyck · [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6) | Models, numerical methods, and implementation for thin structures |
| Fluids | Bridson · [Fluid Simulation for Computer Graphics, 2nd edition](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | Incompressible flow, free surfaces, and numerical methods |
| Fluids | Stam · [The Art of Fluid Animation](https://www.routledge.com/The-Art-of-Fluid-Animation/Stam/p/book/9781498700207) · [Chinese translation](https://book.douban.com/subject/30269335/) | Fluid animation and interactive computation |
| Fluid engines | Kim · [Companion documentation for Fluid Engine Development](https://fluidenginedevelopment.org/documentation/) · [Jet source code](https://github.com/doyubkim/fluid-engine-dev) · [Introduction in Chinese](https://zhuanlan.zhihu.com/p/697111404) | From data structures to fluid simulators |
| Physics and learning | Thuerey et al. · [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) | Differentiable solvers, training, and physical constraints |
| Joints and control | Lynch, Park · [Modern Robotics](https://modernrobotics.northwestern.edu/) | Rigid-body motion, kinematics, dynamics, and trajectory control |
| Geometric queries | Ericson · [Real-Time Collision Detection](https://realtimecollisiondetection.net/) | Bounding volumes, geometric predicates, and spatial partitioning |
| Continua | Bonet, Wood · [Nonlinear Continuum Mechanics for Finite Element Analysis](https://doi.org/10.1017/CBO9780511755446) | Kinematics, finite strain, and consistent linearization |
| Curves and shells | Audoly, Pomeau · *Elasticity and Geometry*, Oxford University Press, 2010 | Rods, plates, shells, wrinkles, and instabilities |
| Moving interfaces | Osher, Fedkiw · [Level Set Methods and Dynamic Implicit Surfaces](https://doi.org/10.1007/b98879) | Implicit surfaces, front propagation, and multiphase interfaces |
| Hyperbolic equations | LeVeque · [Finite Volume Methods for Hyperbolic Problems](https://depts.washington.edu/clawpack/book2/book.html) | Fluxes, discontinuities, conservation laws, and finite volumes |
| Vegetation | Prusinkiewicz, Lindenmayer · [The Algorithmic Beauty of Plants](https://algorithmicbotany.org/papers/abop/abop.pdf) | Rewriting rules, organ growth, and branching geometry |
| Acoustics | Bilbao · [Numerical Sound Synthesis](https://www2.ph.ed.ac.uk/~sbilbao/nsstop.html), Wiley, 2009 | Time-domain discretization of strings, membranes, plates, and sound waves |
| Sound propagation | Vorländer · [Auralization](https://doi.org/10.1007/978-3-030-51202-6) | Computational acoustics, room acoustics, binaural reproduction, and auralization |
| Inversion and estimation | Tarantola · [Inverse Problem Theory and Methods for Model Parameter Estimation](https://doi.org/10.1137/1.9780898717921) | Priors, observation errors, posteriors, and parameter estimation |
| Musculoskeletal motion | Uchida, Delp · [Biomechanics of Movement](https://biomech.stanford.edu/) | Joints, muscles, gait, and movement experiments |
| Dynamics and control | Tedrake · [Underactuated Robotics](https://underactuated.mit.edu/) | Nonlinear dynamics, stability, feedback, and planning |

### Surveys and tutorials

#### Rigid bodies and contact

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Rigid bodies](rigid.md) | Bender et al. · [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) · [Journal version](https://animation.rwth-aachen.de/publication/0513/) | Eurographics STAR, 2012 · Computer Graphics Forum, 2014 |
| [Geometric queries](contact.md#geometric-queries) | Teschner et al. · [Collision Detection for Deformable Objects](https://doi.org/10.1111/j.1467-8659.2005.00829.x) | Computer Graphics Forum, 2005 |
| [Frictional contact](contact.md#response-models) | Andrews, Erleben, Ferguson · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/) | SIGGRAPH 2022 course |
| [Contact models](rigid.md#articulated-dynamics-and-contact-solvers) | Le Lidec et al. · [Contact Models in Robotics: A Comparative Analysis](https://doi.org/10.1109/TRO.2024.3434208) | IEEE Transactions on Robotics, 2024 |

#### Deformables and slender structures

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Deformable bodies](solids.md) | Nealen et al. · [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) | Computer Graphics Forum, 2006 |
| [Finite elements](solids.md#finite-element-method-fem) | Sifakis, Barbič · [FEM Simulation of 3D Deformable Solids](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | SIGGRAPH 2012 course |
| [Materials and numerical implementation](solids.md#deformation-models) | Kim, Eberle · [Dynamic Deformables: Implementation and Production Practicalities](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | SIGGRAPH 2020 and 2022 courses |
| [Fracture](solids.md#fracture-and-cutting) | Muguercia et al. · [Fracture Modeling in Computer Graphics](https://doi.org/10.1016/j.cag.2014.08.006) | Computers & Graphics, 2014 |
| [Cutting and topology](coupling.md#interfaces-boundaries-and-topology-changes) | Wu, Westermann, Dick · [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528) | Computer Graphics Forum, 2015 |
| [Yarn and textiles](cloth.md#yarn-and-textiles) | Hu et al. · [Knitted Fabric Simulation: A Survey](https://doi.org/10.1002/cav.2262) | Computer Animation and Virtual Worlds, 2024 |
| [Rods and hair](cloth.md#rods-and-hair) | Ward et al. · [A Survey on Hair Modeling: Styling, Simulation, and Rendering](https://pubmed.ncbi.nlm.nih.gov/17218740/) | IEEE TVCG, 2007 |

#### Fluids and multiphysics

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Fluid animation](fluids.md) | Wang et al. · [Physics-Based Fluid Simulation in Computer Graphics: Survey, Research Trends, and Challenges](https://link.springer.com/article/10.1007/s41095-023-0368-y) | Computational Visual Media, 2024 |
| [Ocean waves](fluids.md#ocean-waves-and-shallow-water) | Darles et al. · [A Survey of Ocean Simulation and Rendering Techniques in Computer Graphics](https://diglib.eg.org/items/13496d23-2351-443a-bbc9-f07c1510b574) | Computer Graphics Forum, 2011 |
| [Multifluid simulation](fluids.md#multiphase-flow-and-miscibility) | Ren et al. · [Visual Simulation of Multiple Fluids in Computer Graphics: A State-of-the-Art Report](https://cg.informatik.uni-freiburg.de/publications/2018_JCST_multipleFluids.pdf) | Journal of Computer Science and Technology, 2018 |
| [SPH fluids](sph.md) | Ihmsen et al. · [SPH Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2014_EG_SPH_STAR.pdf) | Eurographics STAR, 2014 |
| [Numerical schemes for SPH](sph.md#pressure-and-incompressibility) | Vacondio et al. · [Grand Challenges for Smoothed Particle Hydrodynamics Numerical Schemes](https://doi.org/10.1007/s40571-020-00354-1) | Computational Particle Mechanics, 2021 |
| [SPH methods](sph.md#surveys-and-code) | Koschier et al. · [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) | Computer Graphics Forum, 2022 |
| [Material point method](mpm.md#material-point-method-mpm) | Jiang et al. · [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | SIGGRAPH 2016 course |
| [Discretization and transfers](mpm.md#transfer-and-material-errors) | de Vaucorbeil et al. · [Material Point Method after 25 Years: Theory, Implementation, and Applications](https://doi.org/10.1016/bs.aams.2019.11.001) | Advances in Applied Mechanics, 2020 |
| [MPM and contact](mpm.md) | Sołowski et al. · [Material Point Method: Overview and Challenges Ahead](https://doi.org/10.1016/bs.aams.2020.12.002) | Advances in Applied Mechanics, 2021 |
| [Coupling](coupling.md) | Holz et al. · [Multiphysics Simulation Methods in Computer Graphics](https://multi.physics-simulation.org/) · [Paper](https://doi.org/10.1111/cgf.70082) | Computer Graphics Forum, 2025 |
| [Electromagnetism and mechanics](coupling.md#electromagnetic-fields-and-mechanics) | Ni et al. · [Magnetic Modeling and Simulation for Computer Graphics](https://doi.org/10.1111/cgf.70418) | Computer Graphics Forum, 2026 |
| [Learning for fluids](fluids.md#learned-solvers-and-detail-synthesis) | Chen et al. · [Data-Driven Simulation in Fluids Animation: A Survey](https://doi.org/10.1016/j.vrih.2021.02.002) | Virtual Reality & Intelligent Hardware, 2021 |

### Natural phenomena, sound and computing

#### Natural phenomena and characters

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Landforms](terrain.md#landform-evolution) | Galin et al. · [A Review of Digital Terrain Modeling](https://diglib.eg.org/items/47f03175-46e8-44e8-94ef-663bef354d1c) | Computer Graphics Forum, 2019 |
| [Terrain metrics](terrain.md#drainage-extraction-and-terrain-metrics) | Argudo et al. · [Terrain Descriptors for Landscape Synthesis, Analysis and Simulation](https://doi.org/10.1111/cgf.70080) | Computer Graphics Forum, 2025 |
| [Vegetation](terrain.md#growth-and-wind-driven-motion) | Okura · [3D Modeling and Reconstruction of Plants and Trees: A Cross-Cutting Review across Computer Graphics, Vision, and Plant Phenotyping](https://doi.org/10.1270/jsbbs.21074) | Breeding Science, 2022 |
| [Tree skeletons](terrain.md) | Cárdenas et al. · [Modeling of the 3D Tree Skeleton Using Real-World Data: A Survey](https://doi.org/10.1109/TVCG.2022.3193018) | IEEE TVCG, 2023 |
| [Sound sources](sound.md) | James et al. · [Physically Based Sound for Computer Animation and Virtual Environments](https://graphics.stanford.edu/courses/sound/) | SIGGRAPH 2016 course |
| [Sound propagation](sound.md#modes-propagation-and-reconstruction) | Liu, Manocha · [Sound Synthesis, Propagation, and Rendering: A Survey](https://arxiv.org/abs/2011.05538) | arXiv, 2020 |
| [Motion control](characters.md) | Geijtenbeek, Pronost · [Interactive Character Animation Using Simulated Physics: A State-of-the-Art Review](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x) | Computer Graphics Forum, 2012 |
| [Muscles](characters.md#soft-tissue-and-biomimetics) | Lee et al. · [Modeling and Simulation of Skeletal Muscle for Computer Graphics: A Survey](https://doi.org/10.1561/9781601985538) | now Publishers, 2011 |
| [Muscle-based control](characters.md#muscles-and-tendons) | Cruz Ruiz et al. · [Muscle-Based Control for Character Animation](https://doi.org/10.1111/cgf.12863) | Computer Graphics Forum, 2016 |
| [Crowds](characters.md#crowds-and-collision-avoidance) | van Toll, Pettré · [Algorithms for Microscopic Crowd Simulation: Advancements in the 2010s](https://doi.org/10.1111/cgf.142664) | Computer Graphics Forum, 2021 |
| [Policy learning](characters.md#reinforcement-learning-and-motion-tracking) | Kwiatkowski et al. · [A Survey on Reinforcement Learning Methods in Character Animation](https://doi.org/10.1111/cgf.14504) | Computer Graphics Forum, 2022 |
| [Human motion](characters.md#dynamics-and-control) | Llobera, Charbonnier · [Physics-Based Character Animation and Human Motor Control](https://doi.org/10.1016/j.plrev.2023.06.012) | Physics of Life Reviews, 2023 |

#### Modeling and solvers

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Surface discretization](models.md#mesh-generation-and-discrete-geometry) | Bommes et al. · [Quad-Mesh Generation and Processing: A Survey](https://cgg.unibe.ch/publications/quad-survey/QuadMeshingSurveyCGF.pdf) | Computer Graphics Forum, 2013 |
| [Volume meshes](models.md#volume-discretization-and-locking) | Pietroni et al. · [Hex-Mesh Generation and Processing: A Survey](https://doi.org/10.1145/3554920) | ACM Transactions on Graphics, 42(2) |
| [Mesh quality](models.md) | Sorgente et al. · [A Survey of Indicators for Mesh Quality Assessment](https://doi.org/10.1111/cgf.14779) | Computer Graphics Forum, 2023 |
| [Variational integration](integration.md#time-integration-and-stability) | Marsden, West · [Discrete Mechanics and Variational Integrators](https://doi.org/10.1017/S096249290100006X) | Acta Numerica, 2001 |
| [Rotation and integration](rigid.md#rotation-and-integration) | Iserles et al. · [Lie-Group Methods](https://doi.org/10.1017/S0962492900002154) | Acta Numerica, 2000 |
| [Position-based simulation](integration.md#constraints-projection-and-optimization) | Bender et al. · [A Survey on Position-Based Simulation Methods in Computer Graphics](https://www.animation.rwth-aachen.de/publication/0512/) | Computer Graphics Forum, 2014 |
| [Parallel solvers](solvers.md#computer-architecture) | Fratarcangeli, Wang, Yang · [Parallel Iterative Solvers](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) | SIGGRAPH Asia 2018 course |
| [Multigrid](solvers.md#multilevel-solvers-and-domain-decomposition) | Xu, Zikatanov · [Algebraic Multigrid Methods](https://doi.org/10.1017/S0962492917000083) | Acta Numerica, 2017 |
| [Model reduction](solvers.md#model-reduction-and-adaptivity) | Benner, Gugercin, Willcox · [A Survey of Projection-Based Model Reduction Methods for Parametric Dynamical Systems](https://doi.org/10.1137/130932715) | SIAM Review, 2015 |
| [Computational validation](models.md#error-decomposition) | Oberkampf, Trucano · [Verification and Validation in Computational Fluid Dynamics](https://doi.org/10.1016/S0376-0421(02)00005-2) | Progress in Aerospace Sciences, 2002 |

#### Inverse problems and learning

| Topic | Authors and references | Publication details |
| --- | --- | --- |
| [Inverse problems](inverse.md) | Stuart · [Inverse Problems: A Bayesian Perspective](https://doi.org/10.1017/S0962492910000061) | Acta Numerica, 2010 |
| [Computational design](inverse.md#control-design-and-inverse-problems) | Bermano et al. · [State of the Art in Methods and Representations for Fabrication-Aware Design](https://doi.org/10.1111/cgf.13146) | Computer Graphics Forum, 2017 |
| [Data-driven inversion](learning.md#reconstruction-and-control) | Arridge et al. · [Solving Inverse Problems Using Data-Driven Models](https://doi.org/10.1017/S0962492919000059) | Acta Numerica, 2019 |
| [Derivative computation](inverse.md#differentiable-simulation) | Schroeder · [Practical Course on Computing Derivatives in Code](https://doi.org/10.1145/3305366.3328073) | SIGGRAPH 2019 course |
| [Differentiable engines](inverse.md#gradient-checks) | Newbury et al. · [A Review of Differentiable Simulators](https://doi.org/10.1109/ACCESS.2024.3425448) · [Preprint](https://arxiv.org/abs/2407.05560) | IEEE Access, 2024 |
| [Automatic differentiation](inverse.md#derivative-quantities) | Baydin et al. · [Automatic Differentiation in Machine Learning: A Survey](https://jmlr.org/papers/v18/17-468.html) | JMLR, 2018 |
| [Differentiable visual computing](inverse.md#images-and-volume-data) | Spielberg et al. · [Differentiable Visual Computing for Inverse Problems and Machine Learning](https://doi.org/10.1038/s42256-023-00743-0) | Nature Machine Intelligence, 2023 |
| [Learning material models](learning.md#measurements-and-constitutive-modeling) | Dornheim et al. · [Neural Networks for Constitutive Modeling: From Universal Function Approximators to Advanced Models and the Integration of Physics](https://doi.org/10.1007/s11831-023-10009-y) | Archives of Computational Methods in Engineering, 2024 |
| [Learning for fluids](learning.md#grids-and-fluid-fields) | Brunton et al. · [Machine Learning for Fluid Mechanics](https://doi.org/10.1146/annurev-fluid-010719-060214) | Annual Review of Fluid Mechanics, 2020 |
| [Physical constraints](learning.md#hybrid-solvers) | Karniadakis et al. · [Physics-Informed Machine Learning](https://doi.org/10.1038/s42254-021-00314-5) | Nature Reviews Physics, 2021 |
| [Operator learning](learning.md#state-representation-and-evolution) | Kovachki et al. · [Neural Operator: Learning Maps Between Function Spaces with Applications to PDEs](https://jmlr.org/papers/v24/21-1524.html) | JMLR, 2023 |

### Mathematics and scientific computing

- **Numerical linear algebra**  Trefethen, Bau · [Numerical Linear Algebra](https://doi.org/10.1137/1.9780898719574) · Davis · [Direct Methods for Sparse Linear Systems](https://doi.org/10.1137/1.9780898718881).
- **Time discretization**  Hairer, Lubich, Wanner · *Geometric Numerical Integration*, 2nd edition, Springer, 2006 · Hairer, Wanner · *Solving Ordinary Differential Equations II*, 2nd edition, Springer, 1996.
- **Numerical computing**  Heath · *Scientific Computing: An Introductory Survey*, Golub, Van Loan · *Matrix Computations*, Press et al. · [Numerical Recipes](https://www.numerical.recipes/).
- **Sparse linear systems**  Shewchuk · [Lecture notes on the conjugate gradient method](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf), Saad · [Iterative Methods for Sparse Linear Systems](https://epubs.siam.org/doi/book/10.1137/1.9780898718003), Briggs, Henson, McCormick · [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505).
- **Optimization**  Nocedal, Wright · [Numerical Optimization, 2nd edition](https://doi.org/10.1007/978-0-387-40065-5), Boyd, Vandenberghe · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/).

## Conferences, journals and search

### Conferences and specialist venues

[ACM SIGGRAPH](https://www.siggraph.org/) · [Eurographics](https://www.eg.org/wp/)

| Conference | Main topics | Materials |
| --- | --- | --- |
| [SIGGRAPH and SIGGRAPH Asia](https://www.siggraph.org/siggraph-events/conferences/) | Computer graphics, physical simulation, animation, and production | Technical papers, courses, and production talks |
| [Eurographics](https://www.eg.org/wp/eg-events/eurographics-annual-conference/) | Graphics methods and systems | Technical papers, state-of-the-art reports (STARs), and tutorials |
| [Symposium on Computer Animation (SCA)](https://computeranimation.org/) | Computer animation, simulation, and control | Papers and topical presentations |
| [Pacific Graphics](https://www.asiagraphics.org/PacificGraphics) | Graphics and interactive techniques | Papers and topical presentations |
| [I3D](https://i3dsymposium.org/2026/index.html) | Interactive graphics and games | Real-time algorithms and systems |
| [MIG](https://mig.siggraph.org/2026/), [IEEE VR](https://ieeevr.org/) | Motion, interaction, and virtual reality | Physical interaction, characters, and perception |
| [Robotics: Science and Systems](https://www.roboticsproceedings.org/) · [CoRL](https://www.corl.org/) | Rigid bodies, multibody systems, control, and differentiable physics | Papers, experiments, and projects |
| [NeurIPS](https://proceedings.neurips.cc/) · [ICML](https://proceedings.mlr.press/) · [ICLR](https://openreview.net/) | Learned dynamics, neural operators, and datasets | Proceedings, papers, and evaluations |
| [Open access papers from CVPR and ICCV](https://openaccess.thecvf.com/) | Reconstruction from observations, material estimation, and motion estimation | Papers and supplementary material |
| [SPHERIC](https://www.spheric-sph.org/) · [ECCOMAS](https://www.eccomas.org/) | Particle methods, computational mechanics, and fluid–structure interaction | Specialized conferences, workshops, and benchmarks |

### Journals and proceedings

| Topic | Publication links |
| --- | --- |
| Graphics and interactive techniques | [ACM Transactions on Graphics](https://dl.acm.org/journal/tog) · [Computer Graphics Forum](https://onlinelibrary.wiley.com/journal/14678659) · [Proceedings of the ACM on Computer Graphics and Interactive Techniques](https://dl.acm.org/journal/pacmcgit) |
| Animation and graphics algorithms | [Computers & Graphics](https://www.journals.elsevier.com/computers-and-graphics) · [The Visual Computer](https://www.springer.com/journal/371) · [Computer Animation and Virtual Worlds](https://onlinelibrary.wiley.com/journal/1546427x) · [Graphical Models](https://www.sciencedirect.com/science/journal/15240703) |
| Visualization and applications | [IEEE TVCG](https://www.computer.org/csdl/journal/tg) · [IEEE Computer Graphics and Applications](https://www.computer.org/csdl/magazine/cg) · [Computational Visual Media](https://www.springer.com/journal/41095/) |
| Numerical analysis and computing | [Acta Numerica](https://www.cambridge.org/core/journals/acta-numerica) · [SIAM Review](https://epubs.siam.org/journal/siread) · [SIAM Journal on Scientific Computing](https://epubs.siam.org/journal/sjoce3) |
| Continuum and computational mechanics | [Journal of Computational Physics](https://www.sciencedirect.com/journal/journal-of-computational-physics) · [Computer Methods in Applied Mechanics and Engineering](https://www.sciencedirect.com/journal/computer-methods-in-applied-mechanics-and-engineering) |
| Machine learning and control | [Journal of Machine Learning Research](https://jmlr.org/) · [Proceedings of Machine Learning Research](https://proceedings.mlr.press/) · [IEEE Transactions on Robotics](https://www.ieee-ras.org/publications/t-ro) |

### Literature and code search

| Search target | Resources | Fields to record |
| --- | --- | --- |
| Graphics papers | [ACM Digital Library](https://dl.acm.org/) · [Eurographics Digital Library](https://diglib.eg.org/) · [IEEE Xplore](https://ieeexplore.ieee.org/) | Published title, authors, article number, volume, issue, and DOI |
| Authors and conferences | [DBLP](https://dblp.org/) · [OpenAlex](https://openalex.org/) · [ORCID](https://orcid.org/) | Author identifiers, name disambiguation, coauthors, and past proceedings |
| Versions and citations | [Crossref](https://search.crossref.org/) · [arXiv](https://arxiv.org/) · [Semantic Scholar](https://www.semanticscholar.org/) | Preprint versions, publication of record, references, and citing works |
| Software and data | [Zenodo](https://zenodo.org/) · [Software Heritage](https://archive.softwareheritage.org/) · [Data and benchmarks](software.md#implementations-and-experimental-data) | Releases, archive identifiers, data licenses, original papers, and supplements |

- [Physics-Based Animation](https://www.physicsbasedanimation.com/) · Christopher Batty’s index of physics-based animation papers by topic and conference.
- [Ke-Sen Huang’s graphics paper index](https://kesen.realtimerendering.com/) · Links to papers, videos, and projects from past conferences.
- [Computer Graphics and Simulation](https://iphys.wordpress.com/) · Kenny Erleben’s research and teaching materials.
- [Self Shadow](https://blog.selfshadow.com/) · Courses in computer graphics and resources on production and rendering.
- [Graphics Replicability](https://replicability.graphics/) · [Project repository](https://github.com/GraphicsReplicability/replicability.graphics) · Build and execution records for research code · [Replication data](https://github.com/GraphicsReplicability/sig20-paper-supplementary-materials).

[Physics-Based Animation conference paper archive](https://www.physicsbasedanimation.com/collections/) · 2026 conference index  [Eurographics](https://www.physicsbasedanimation.com/2026/05/29/eurographics-2026/) · [SIGGRAPH](https://www.physicsbasedanimation.com/2026/05/29/siggraph-2026/) · [SCA](https://www.physicsbasedanimation.com/2026/07/01/sca-2026/) · [SIGGRAPH Asia](https://www.physicsbasedanimation.com/2026/09/08/siggraph-asia-2026/)

### Chinese-language communities and archives

[GAMES](https://games-cn.org/) · [USTC summer course recordings (in Chinese)](https://space.bilibili.com/1598639097) · [GraphiCon (in Chinese)](https://zhuanlan.zhihu.com/graphicon) · [Chenfanfu Jiang’s research retrospective (in Chinese)](https://zhuanlan.zhihu.com/p/560415998) · [Yuanming Hu’s walkthrough of a compact MPM implementation (in Chinese)](https://zhuanlan.zhihu.com/p/97700605)


**Resources**  [Courses by topic](courses.md#courses-by-topic) · [Reproduction log](guide.md#reproduction-log) · [Research groups](people.md#research-groups)
