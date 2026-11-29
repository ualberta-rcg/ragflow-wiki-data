---
title: "SubatomicPhysics/Experiment Workflows"
slug: "subatomicphysics_experiment_workflows"
lang: "base"

source_wiki_title: "SubatomicPhysics/Experiment Workflows"
source_hash: "0a1ba78df006d1133df7fa9ab158240b"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:51:06.703912+00:00"

tags:
  - subatomicphysics

keywords:
  - "CVMFS repositories"
  - "GPU acceleration for neutrino experiments"
  - "ATLAS Canada Tier-3"
  - "Belle II basf2 setup"
  - "Apptainer containers"

questions:
  - "How should ATLAS Canada members configure their analysis environment on Alliance Tier‑3 resources according to the official documentation?"
  - "Which steps must Belle II users follow to run the basf2 software inside an Apptainer container, including required bind mounts and initialization?"
  - "What are the recommended practices for SNOLAB (and similar underground) experiments regarding containerized software builds and CVMFS repository usage?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[Subatomic Physics](../software/chemistry/subatomicphysics.md)

# ATLAS

ATLAS researchers using Alliance resources as a Tier-3 facility or for local analysis should follow the official ATLAS Canada setup instructions rather than building custom environments from scratch. These documents are hosted at CERN:

*   [ATLAS Canada Tier-3 Documentation](https://atlas-canada.docs.cern.ch/software-and-computing/DigitalAlliance-Tier3/)
*   [ATLAS Software Documentation](https://atlas-software.docs.cern.ch/)
    *   [ATLAS Container Guide](https://atlas-software.docs.cern.ch/software-infrastructure/containers/)
    *   [Basic Account setups (grid certificates and Tier-3 user configurations)](https://atlas-software.docs.cern.ch/analysis/analysis_tutorial/basicSetup/)
    *   [ATLASLocalRootBase setup](https://atlas-software.docs.cern.ch/analysis/analysis_tutorial/basicSetup/alrb/)
    *   [Tier3 requirements / installation instructions](https://atlas-software.docs.cern.ch/software-infrastructure/platforms-compilers/)
*   [ATLAS Docs Search](https://atlas-search.docs.cern.ch) (requires CERN login)

# Belle II

Belle II software (`basf2`) and externals are distributed via CVMFS under `/cvmfs/belle.cern.ch/`.
*   Use an [Apptainer](../software/containers/apptainer.md) container matching the target Enterprise Linux version required by your `basf2` release.
*   Bind `/cvmfs`, `/project`, and `/scratch` when launching your container, then initialize the Belle II environment using the standard `b2setup` scripts.

# SNOLAB and Underground Experiments

Experiments based at SNOLAB (such as SNO+, DEAP-3600, PICO, SuperCDMS, nEXO, and NEWS-G) commonly rely on experiment-specific builds of ROOT, Geant4, and custom simulation frameworks (such as RAT):

*   **Containerized Builds:** Package experiment software stacks inside [Apptainer](../software/containers/apptainer.md) `.sif` images stored in `/project` so all team members share a reproducible environment across clusters.
*   **CVMFS Access:** Check whether your collaboration maintains a dedicated CVMFS repository (e.g., under `oasis.opensciencegrid.org` or `computecanada.ca`) and contact the SPNT if it needs to be mounted on a specific cluster.

# T2K, Hyper-Kamiokande, and TRIUMF Experiments

*   **CVMFS & Containers:** Neutrino and nuclear physics frameworks (including ND280 software, WCSim, and Geant4-based detector simulations) run cleanly inside EL8/EL9 [Apptainer](../software/containers/apptainer.md) containers with `/cvmfs` mounted.
*   **GPU Acceleration:** Photon-tracking simulations (such as Chroma or GPU-accelerated Geant4/Opticks workflows) can leverage GPU nodes on [Narval](../clusters/narval.md), [Fir](../software/fir.md), [Nibi](../clusters/nibi.md), [Rorqual](../clusters/rorqual.md), or PAICE clusters ([Killarney](../clusters/killarney.md), [tamIA](../clusters/tamia.md), [Vulcan](../clusters/vulcan.md)) using Apptainer's `--nv` flag.

# Adding Your Experiment

If you are a member of a Canadian subatomic physics group and would like to document recommended setup steps for your collaboration here, please edit this page or submit a ticket with `[SPNT]` in the subject line.