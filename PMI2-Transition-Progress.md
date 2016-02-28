Motivation for PMI2:

- Speed. The speedups are mainly possible by using more built-in tools from IMP like `Selection` and `Representation` (instead of PMI1's naming system for storing resolutions). 
- Modularity. Separate the intimidating PMI1 `representation` class (which handles all system setup and movers, plus some restraints and constraints) into distinct classes like `Topology` and `DegreesOfFreedom`. We also want these classes to produce native IMP hierarchies instead of PMI objects (though we use PMI objects like `Molecule` for shorter scripts).
- Ease of use. We would like the user to have to write less code that looks better!

Tasks:
- [x] System setup with `Topology`, `DegreesOfFreedom`
- [x] Support for `IMP.atom.DENSITIES`
- [ ] Support for ideal helices
- [ ] Create nuisance movers from xl restraints (`add_nuisances_to_dof()`)
- [x] Macro to create PMI2 System: `macros.BuildSystem()`
- [x] PDB and RMF writing
- [x] Replica exchange
- [ ] Resume from RMF files - perhaps even setup PMI objects from them
- [ ] Incorporate coloring system for RMFs
- [ ] Make restraints compatible with PMI2. 
 - [ ] Basic
 - [x] Crosslinking
 - [X] EM
 - [ ] EM2D
 - [x] Stereochemistry
    - [x] Connectivity
    - [x] Excluded volume
    - [x] Elastic nets
    - [ ] Coarse grain backbone restraints like `ResidueAngleRestraint`
- [ ] Support full analysis pipeline with `AnalysisReplicaExchange0`
 - [x] Clustering
 - [ ] Precision/Accuracy
 - [ ] Model densities
 - [ ] XLTable and other plotting
`ReplicaExchange` into `IMP.pmi.Samplers`, `output` into `IMP.pmi.io`
- [ ] Examples
 - [x] multiscale
 - [x] atomistic 
 - [x] crosslink ambiguity
 - [ ] automatic model building with BuildSystem macro
 - [ ] analysis: clustering, precision, densities
- [ ] Applications
 - [ ] Re-write imp tutorial (rnapolii)
 - [ ] Literally every other PMI application
- [ ] Reorganization
 - [ ] Create `Restraint` base class
 - [ ] Move `DegreesOfFreedom` to `IMP.pmi.topology` module
 - [ ] Remove `macros` and incorporate them into individual modules. `BuildSystem` into `IMP.pmi.topology`, 