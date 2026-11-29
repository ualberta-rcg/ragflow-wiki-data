---
title: "SubatomicPhysics updated"
slug: "subatomicphysics_updated"
lang: "base"

source_wiki_title: "SubatomicPhysics updated"
source_hash: "ff18f7e27493b49cbba32907837c77bd"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:51:38.201773+00:00"

tags:
  - discipline-guides

keywords:
  - "Subatomic Physics National Team (SPNT)"
  - "WLCG/OSG grid computing"
  - "CVMFS repository access"
  - "Apptainer containers"
  - "ROOT file I/O optimization"

questions:
  - "What technical resources and workflow recommendations does the Subatomic Physics National Team (SPNT) offer for running subatomic physics workloads on Alliance clusters?"
  - "Which experiments and collaborations are currently supported by the SPNT, and how can other experiments request support for custom CVMFS repositories or software stacks?"
  - "How can users obtain technical assistance from the SPNT or contribute experiment‑specific notes and benchmarks to the documentation?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

# General

Subatomic and High Energy Physics (HEP) research relies heavily on large-scale simulation, detector modeling, event reconstruction, and statistical data analysis. Because experimental collaborations often maintain their own operating system dependencies, compilers, and software stacks, running subatomic physics workloads on Alliance clusters may require specific environment configurations.

The **Subatomic Physics National Team (SPNT)** coordinates technical support, CVMFS repository access, containerization workflows, and compute/storage optimization for Canadian researchers working in experimental nuclear, particle, and astroparticle physics. In particular, many of the supported software stacks and environments are provided through the Worldwide Large-Hadron Collider Computing Grid (WLCG) or the U.S. Open Science Grid (OSG).

# Technical Documentation

Detailed technical instructions and workflow recommendations are organized into the following subpages:

*   **Software and Environments** – Using pre-installed Alliance modules and Python wheels, sourcing CERN/OSG LCG views via CVMFS, and running collaboration software inside [Apptainer](../software/containers/apptainer.md) containers.
*   **Experiment-Specific Workflows** – Setup guides, Tier-3 configurations, and container instructions for supported collaborations (including ATLAS, Belle II, SNOLAB experiments, T2K/Hyper-K).
*   **Data Management and I/O Best Practices** – Optimizing ROOT file I/O using `$SLURM_TMPDIR`, managing file/inode quotas, and transferring datasets with [Globus](../getting-started/globus.md), Rucio, and XRootD.

# Supported Experiments

The SPNT provides active technical support for a wide range of domestic and international collaborations, including:

*   **Collider Physics:** ATLAS, Belle II, Electron-Ion Collider (EIC)
*   **Neutrino and Astroparticle Physics (SNOLAB & International):** SNO+, DEAP-3600, Darkside, PICO, SuperCDMS, T2K, Hyper-Kamiokande, DUNE, IceCube, Ricochet
*   **Nuclear and Precision Physics (International):** GlueX

!!! tip
    *If your collaboration or experiment is not listed above and requires specific CVMFS repositories, custom software stacks, or workflow optimization, please contact the team.*

# Subatomic Physics National Team (SPNT)

The SPNT brings together research computing specialists across Alliance regional partners and national facilities such as the [TRIUMF ATLAS Tier-1](https://www.lcg.triumf.ca/) as well as specialized members from the supported experiments.

| Name | Regional Partner / Institution | Areas of Expertise |
| :--- | :----------------------------- | :----------------- |
| *Leslie Groer (Team Lead)* | *SciNet/University of Toronto* | *Manager ATLAS CA-WATERLOO-T2 Site* |
| *Sergey Chelsky* | *WestDRI/Simon Fraser University* | *Manager ATLAS and other experiments CA-SFU-T2 Site* |
| *Ryan Taylor* | *WestDRI/University of Victoria* | *Manager ATLAS CA-VICTORIA-WESTGRID-T2 Site* |
| *Erming Pei* | *WestDRI/University of Alberta* | *Cloud/HPC Specialist, Grid Support* |
| *Simon Nderitu* | *Calcul Quebec/McGill University* | *Scientific Computing Analyst and Grid Specialist* |
| *Tristan Sullivan* | *HEPNet/University of Victoria* | *Network Specialist and Manager for HEPNet Canada* |

# Support and Contact

*   **Technical Support:** Submit a ticket via [Getting help](../support/technical_support.md) and include `[SPNT]` or **Subatomic Physics** in your subject line so your request is routed to the team.
*   **Contributing:** Members of the SPNT and the Canadian subatomic physics community are encouraged to contribute experiment-specific notes and benchmarks to the subpages above.

# References and Other Documents

*   Canadian Institute of Nuclear Physics and Institute of Particle Physics [Whitepapers](https://cinp.ca/cinp-white-papers)