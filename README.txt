================================================================================
ENHANCED-SAMPLING INPUT FILES FOR THE SMP103-SORTASE A COMPLEX
================================================================================

Repository title:
Enhanced-Sampling Input Files for the SMP103-Sortase A Complex


--------------------------------------------------------------------------------
1. OVERVIEW
--------------------------------------------------------------------------------

This repository contains the principal input, molecular-topology, and
window-selection files used for replicated enhanced-sampling simulations of
the de novo-designed head-to-tail macrocyclic peptide SMP103 in complex with
Staphylococcus aureus Sortase A (SrtA).

The enhanced-sampling workflow consisted of steered molecular dynamics (SMD)
followed by umbrella sampling and potential of mean force (PMF) reconstruction.

Three independent enhanced-sampling calculations were performed. The common
molecular topology and simulation parameter files are provided once in the
Common_inputs directory, whereas the replica-specific files describing the
configurations selected along each SMD dissociation pathway are provided in
the corresponding Replica1, Replica2, and Replica3 directories.

The repository is intended to facilitate inspection and reproducibility of
the enhanced-sampling setup without duplicating large binary trajectory and
simulation-output files. The corresponding SMD and umbrella-sampling data are
deposited separately in Zenodo.


--------------------------------------------------------------------------------
2. DIRECTORY STRUCTURE
--------------------------------------------------------------------------------

SMP103_SrtA_Enhanced_Sampling_Inputs/
|
|-- Common_inputs/
|   |-- index.ndx
|   |-- md_pull.mdp
|   |-- npt_umbrella.mdp
|   |-- md_umbrella.mdp
|   |-- topol.top
|   |-- topol_Protein_chain_A.itp
|   |-- topol_Protein_chain_B.itp
|   |-- posre_Protein_chain_A.itp
|   |-- posre_Protein_chain_B.itp
|   `-- SMP103_solv_ions.gro
|
|-- Replica1/
|   |-- configuratns_list.txt
|   `-- distances_summary.txt
|
|-- Replica2/
|   |-- configuratns_list.txt
|   `-- distances_summary.txt
|
`-- Replica3/
    |-- configuratns_list.txt
    `-- distances_summary.txt


--------------------------------------------------------------------------------
3. SYSTEM DESCRIPTION
--------------------------------------------------------------------------------

The simulated system consists of Staphylococcus aureus Sortase A in complex
with the de novo-designed macrocyclic peptide SMP103.

Within the GROMACS molecular topology:

    Protein chain A = Sortase A
    Protein chain B = SMP103

SMP103 was simulated as a head-to-tail macrocyclic peptide. Its cyclic
connectivity is explicitly encoded in topol_Protein_chain_B.itp through a
covalent bond between the backbone nitrogen of the first peptide residue
(Met207:N; atom 1) and the backbone carbonyl carbon of the final peptide
residue (Val219:C; atom 189).

The corresponding [ bonds ] entry is:

    1  189  1

The topology additionally contains bonded terms spanning the cyclization
junction.


--------------------------------------------------------------------------------
4. ENHANCED-SAMPLING WORKFLOW
--------------------------------------------------------------------------------

The enhanced-sampling calculations were performed using a center-of-mass
pulling strategy.

Steered molecular dynamics was first used to generate a dissociation pathway
for SMP103 from SrtA. Configurations sampled along this pathway were
subsequently selected to define umbrella-sampling windows distributed along
the reaction coordinate. Because configuration selection was performed
independently from each replica-specific SMD pathway, the exact number and
trajectory-frame identities of the resulting umbrella windows may differ
among replicas.

Each selected umbrella window was equilibrated before production umbrella
sampling. Only successfully completed production umbrella windows were
included in the corresponding WHAM analysis. The resulting biased simulations
were subsequently combined using the weighted histogram analysis method
(WHAM) to reconstruct the potential of mean force (PMF) along the peptide
dissociation coordinate.

Three independent enhanced-sampling calculations were performed to assess
the reproducibility of the resulting dissociation free-energy profiles.

The common molecular-system preparation and enhanced-sampling parameter
definitions are provided in the Common_inputs directory. Replica-specific
configuration-selection information is provided separately for each
independent calculation.


--------------------------------------------------------------------------------
5. DESCRIPTION OF COMMON INPUT FILES
--------------------------------------------------------------------------------

A. Molecular system and topology
--------------------------------

SMP103_solv_ions.gro

    Solvated and ionized coordinate structure of the SrtA-SMP103 complex
    used for preparation of the enhanced-sampling simulations.


topol.top

    Master GROMACS molecular topology for the SrtA-SMP103 system.


topol_Protein_chain_A.itp

    Molecular topology of Sortase A (protein chain A).


topol_Protein_chain_B.itp

    Molecular topology of SMP103 (protein chain B).

    This file contains the bonded molecular connectivity defining the
    head-to-tail macrocyclic peptide, including the explicit terminal
    N-to-C ring-closing bond.


posre_Protein_chain_A.itp

    Position-restraint topology associated with Sortase A.


posre_Protein_chain_B.itp

    Position-restraint topology associated with SMP103.


B. Index file
-------------

index.ndx

    GROMACS index file containing the atom groups used during system
    preparation and enhanced-sampling calculations, including the groups
    required for the center-of-mass pulling protocol.


C. Enhanced-sampling parameter files
------------------------------------

md_pull.mdp

    GROMACS molecular dynamics parameter file used to define the steered
    molecular dynamics pulling simulation and its reaction coordinate.


npt_umbrella.mdp

    GROMACS parameter file used for NPT equilibration of the selected
    umbrella-sampling windows.


md_umbrella.mdp

    GROMACS parameter file used for production umbrella-sampling simulations.


--------------------------------------------------------------------------------
6. REPLICA-SPECIFIC FILES
--------------------------------------------------------------------------------

Three independent enhanced-sampling calculations were performed and are
represented by the Replica1, Replica2, and Replica3 directories.

Each replica contains:

configuratns_list.txt

    Records the configurations identified along the corresponding
    replica-specific SMD dissociation pathway for construction of the
    umbrella-sampling windows.

    Because each replica originates from an independent SMD trajectory,
    both the number and trajectory-frame identifiers of the configurations
    selected along the reaction coordinate may differ among replicas.


distances_summary.txt

    Provides the reaction-coordinate distances associated with the selected
    SMD configurations used to construct the umbrella-sampling windows.

    This file documents the spatial distribution of the selected
    configurations along the peptide dissociation coordinate.


--------------------------------------------------------------------------------
7. REPLICA INDEPENDENCE
--------------------------------------------------------------------------------

The three enhanced-sampling replicas employ the same molecular system,
force field, topology definitions, pulling protocol, equilibration settings,
umbrella-sampling parameters, and general analysis procedure.

The replicas become independent at the production steered molecular dynamics
stage. Consequently, each replica generates its own SMD dissociation
trajectory from which configurations are selected for subsequent umbrella
sampling.

The configuration identifiers associated with individual umbrella windows
therefore need not be identical among Replica1, Replica2, and Replica3.

The replica-specific configuration-selection files are retained separately
in this repository to document these independent sampling pathways.


--------------------------------------------------------------------------------
8. FORCE FIELD AND SIMULATION SOFTWARE
--------------------------------------------------------------------------------

The enhanced-sampling simulations were performed using GROMACS with the
CHARMM36 force field.

The specific force-field distribution employed was:

    charmm36-jul2021.ff

The same force field and molecular topology were used for the preceding
all-atom molecular dynamics simulations and for all three enhanced-sampling
replicas.

The CHARMM36 force-field distribution is not duplicated in this repository.
It is publicly available together with the molecular dynamics input files
for the associated peptide-SrtA systems at:

https://github.com/Olanrewaju-Durojaye/Molecular-Dynamics-Input-Files-for-De-Novo-Macrocyclic-Peptide-Sortase-A-Complexes


--------------------------------------------------------------------------------
9. ENHANCED-SAMPLING TRAJECTORY AND PMF DATA
--------------------------------------------------------------------------------

The larger SMD and umbrella-sampling simulation-output files are deposited
separately in Zenodo.

The Zenodo dataset contains, for each of the three independent enhanced-
sampling replicas:

    - SMD trajectory (pull.xtc)
    - SMD production run-input file (pull.tpr)
    - production run-input files for successfully completed umbrella windows
      included in PMF reconstruction (umbrella_win*.tpr)
    - corresponding umbrella-window restraint-force data
      (umbrella_win*_pullf.xvg)
    - corresponding umbrella-window reaction-coordinate data
      (umbrella_win*_pullx.xvg)
    - PMF/WHAM analysis outputs

The number of umbrella windows may differ among replicas because window
configurations were selected independently from each replica-specific SMD
dissociation pathway. Only successfully completed production windows included
in the corresponding WHAM analysis are retained in the deposited
replica-specific datasets.


--------------------------------------------------------------------------------
10. RELATED DATA AND ANALYSIS RESOURCES
--------------------------------------------------------------------------------

Molecular dynamics input files
------------------------------

Starting structures, GROMACS topology files, run-parameter files, and the
CHARMM36 force-field distribution used for the preceding unbiased molecular
dynamics simulations are available at:

https://github.com/Olanrewaju-Durojaye/Molecular-Dynamics-Input-Files-for-De-Novo-Macrocyclic-Peptide-Sortase-A-Complexes


Replicated molecular dynamics trajectory data
---------------------------------------------

The three independent 2-microsecond molecular dynamics replicas for each of
the SrtA-SMP01, SrtA-SMP41, and SrtA-SMP103 complexes are deposited in
Zenodo:

https://doi.org/10.5281/zenodo.21888186


Analysis scripts
----------------

Python scripts used for structural, cross-predictor, molecular dynamics,
contact-occupancy, and enhanced-sampling analyses are publicly available at:

https://github.com/Olanrewaju-Durojaye/Scripts_for_SMP_Project_analyses


--------------------------------------------------------------------------------
11. REPRODUCIBILITY
--------------------------------------------------------------------------------

Together, the files provided in this repository and the associated Zenodo
dataset enable inspection of:

    1. the molecular topology of the SrtA-SMP103 complex;
    2. the head-to-tail covalent topology of SMP103;
    3. the atom groups used for center-of-mass pulling;
    4. the steered molecular dynamics parameters;
    5. the umbrella-window equilibration parameters;
    6. the production umbrella-sampling parameters;
    7. the configurations and reaction-coordinate positions selected for
       individual umbrella windows;
    8. the independent configuration-selection pathways used for the three
       enhanced-sampling replicas; and
    9. the numerical data underlying PMF reconstruction.

Large binary simulation-output files are maintained separately in Zenodo to
keep this GitHub repository compact and focused on the human-readable inputs
required to understand and reproduce the computational setup.


--------------------------------------------------------------------------------
12. ASSOCIATED PUBLICATION
--------------------------------------------------------------------------------

These files accompany the manuscript:

SMP103: a de novo-engineered macrocyclic peptide binder candidate targeting
the virulence-associated transpeptidase Sortase A

Authors:

Olanrewaju Ayodeji Durojaye, Soukayna Baammi, Mohamed Moussaoui,
Salaheddine EL HADAD, Loubna ALIMOUSSA, Rachid BENHIDA, Rachid Daoud

Journal:

    Results in Engineering

DOI:

    To be added following publication


--------------------------------------------------------------------------------
13. CITATION
--------------------------------------------------------------------------------

If these enhanced-sampling input files or associated simulation data are used
in subsequent work, please cite the associated publication and corresponding
Zenodo dataset.

Publication citation:

    To be added following publication

Enhanced-sampling Zenodo dataset:

    DOI: https://doi.org/10.5281/zenodo.22108761


--------------------------------------------------------------------------------
14. CONTACT
--------------------------------------------------------------------------------

For questions concerning the enhanced-sampling setup, deposited data, or
associated computational workflow, please contact the corresponding authors:

Corresponding authors:
    Olanrewaju Ayodeji Durojaye
    Rachid Daoud

Institution:
    Chemical and Biochemical Sciences, Green Process Engineering,
    University Mohammed VI Polytechnic,
    43150 Ben Guerir, Morocco

Email:
    olanrewaju.ayodeji-durojaye-ext@um6p.ma
    rachid.daoud@um6p.ma


--------------------------------------------------------------------------------
15. DATA AVAILABILITY
--------------------------------------------------------------------------------

The enhanced-sampling input files required to inspect the molecular topology,
center-of-mass pulling setup, umbrella-sampling parameters, and
replica-specific window-selection procedure are publicly available in this
repository.

The corresponding SMD trajectories, umbrella-sampling run inputs,
restraint-force and reaction-coordinate data, and PMF/WHAM outputs are
deposited separately in Zenodo.
================================================================================
