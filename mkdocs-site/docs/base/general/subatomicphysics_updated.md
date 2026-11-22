---
title: "SubatomicPhysics updated"
slug: "subatomicphysics_updated"
lang: "base"

source_wiki_title: "SubatomicPhysics updated"
source_hash: "3c7b9b192c67a58b9d68f60f3a6d3a80"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:18:49.811516+00:00"

tags:
  - discipline-guides

keywords:
  - "SNOLAB experiments"
  - "ATLAS"
  - "Subatomic Physics National Team"
  - "ROOT file I/O"
  - "Belle II"
  - "Apptainer containers"
  - "CVMFS"

questions:
  - "What technical support and resources does the Subatomic Physics National Team (SPNT) offer for running subatomic physics workloads on Alliance clusters?"
  - "Which experiments and collaborations are currently supported by the SPNT, and how can unlisted projects request assistance?"
  - "Where can users access the detailed documentation for software environments, experiment‑specific workflows, and data‑management best practices?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## General

Subatomic and High Energy Physics (HEP) research relies heavily on large-scale simulation, detector modelling, event reconstruction, and statistical data analysis. Because experimental collaborations often maintain their own operating system dependencies, compilers, and software stacks, running subatomic physics workloads on Alliance clusters may require specific environment configurations.

The **Subatomic Physics National Team (SPNT)** coordinates technical support, CVMFS repository access, containerization workflows, and compute/storage optimization for Canadian researchers working in experimental nuclear, particle, and astroparticle physics.

## Technical Documentation (Subpages)

Detailed technical instructions and workflow recommendations are organised into the following subpages:

*   **Software and Environments** – Using pre-installed Alliance modules and Python wheels, sourcing CERN/OSG LCG views via CVMFS, and running collaboration software inside [Apptainer](../software/containers/apptainer.md) containers.
*   **Experiment-Specific Workflows** – Setup guides, Tier-3 configurations, and container instructions for supported collaborations (including ATLAS, Belle II, SNOLAB experiments, T2K/Hyper-K).
*   **Data Management and I/O Best Practices** – Optimizing ROOT file I/O using `$SLURM_TMPDIR`, managing file/inode quotas, and transferring datasets with [Globus](../getting-started/globus.md), Rucio, and XRootD.

## Supported Experiments

The SPNT provides active technical support and CVMFS/container integration for a wide range of domestic and international collaborations, including:

*   **Collider Physics:** ATLAS, Belle II, Electron-Ion Collider (EIC)
*   **Neutrino and Astroparticle Physics (SNOLAB & International):** SNO+, DEAP-3600, PICO, SuperCDMS, T2K, Hyper-Kamiokande, DUNE, IceCube
*   **Nuclear and Precision Physics (International):** GlueX

!!! note
    If your collaboration or experiment is not listed above and requires specific CVMFS repositories, custom software stacks, or workflow optimization, please contact the team.

## Subatomic Physics National Team (SPNT)

The SPNT brings together research computing specialists across Alliance regional partners and national facilities.

| Name | Institution / Regional Partner | Areas of Expertise |
| --- | --- | --- |
| *[Member Name]* | *[Institution / Partner]* | *[e.g., CVMFS, Apptainer, ATLAS Tier-3]* |
| *[Member Name]* | *[Institution / Partner]* | *[e.g., ROOT/Geant4, GPU workflows, SNOLAB]* |
| *[Member Name]* | *[Institution / Partner]* | *[e.g., Data management, Globus, Parallel I/O]* |

## Support and Contact

*   **Technical Support:** Submit a ticket via Getting help and include `[SPNT]` or **Subatomic Physics** in your subject line so your request is routed to the team.
*   **Interactive Analysis:** See the [Astronomy and High Energy Physics Interactive Analysis Facility](../getting-started/astronomy_and_high_energy_physics_interactive_analysis_facility.md) page for details on interactive computing resources.
*   **Contributing:** Members of the SPNT and the Canadian subatomic physics community are encouraged to contribute experiment-specific notes and benchmarks to the subpages above.