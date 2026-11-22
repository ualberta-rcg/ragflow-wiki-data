---
title: "SubatomicPhysics"
slug: "subatomicphysics"
lang: "base"

source_wiki_title: "SubatomicPhysics"
source_hash: "fa1bc8f6308b0b1aff43e7d31bde673d"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:03:07.367819+00:00"

tags:
  []

keywords:
  - "ATLAS Tier-3 setup"
  - "CVMFS repositories"
  - "WLCG container images"
  - "graph driver plugin"
  - "ducc"
  - "Singularity containers"
  - "local storage performance"
  - "merge request"
  - "container image caching"
  - "Singularity"
  - "atlas-grid-centos7"
  - "Apptainer"
  - "CVMFS repository"
  - "HEP_OSLibs packages"
  - "CVMFS"

questions:
  - "What are the recommended setups for ATLAS users on Compute Canada Tier‑3 resources, and why should they avoid reinventing the described techniques?"
  - "How can Compute Canada users run HEP software despite the absence of HEP_OSLibs packages on the nodes, and what advantages do Singularity containers provide in this context?"
  - "Where are the main HEP‑related container image repositories located, and how are they accessed and managed through CVMFS?"
  - "Where are the container images stored for use with Apptainer on Trillium?"
  - "What is the relationship between the /usr/bin/singularity command and the apptainer executable on this system?"
  - "What are the two ways to invoke a container from a CVMFS repository, and how might each affect performance?"
  - "What is the role of the CVMFS graph driver plugin in accessing images directly from CVMFS?"
  - "Where can users find the additional documentation for this project?"
  - "How can a new image be added to the automatically published list of images?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Subatomic and High Energy Physics Software

There is a reference page for the [Astronomy and High Energy Physics Interactive Analysis Facility](../../getting-started/astronomy_and_high_energy_physics_interactive_analysis_facility.md).

Many of the subatomic experimental physics groups are relying on CVMFS repositories from CERN or the Open Science Grid and specific repositories for each experiment.

The CCenv that is set up for regular users can create conflicts with some of the setups from these repositories as standard libraries are provided from the Compute Canada `soft.computecanada.ca` CVMFS repository, which uses Nix and Easybuild to provide access rather than having the software installed on the base OS of the compute nodes.

For ATLAS users, there are pages housed on the TRIUMF twiki that should be helpful.

!!! note
    ATLAS users should use the recommended setups for Tier-3 use rather than reinventing techniques that are described below.

*   [https://twiki.atlas-canada.ca/bin/view/AtlasCanada/ComputeCanadaTier3s](https://twiki.atlas-canada.ca/bin/view/AtlasCanada/ComputeCanadaTier3s)
*   [https://twiki.atlas-canada.ca/bin/view/AtlasCanada/Containers](https://twiki.atlas-canada.ca/bin/view/AtlasCanada/Containers)

Many setups assume that the base nodes have the [HEP_OSLibs](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/master/README.md) packages/RPMs set up[1], which is **not** true on the CC computing nodes. One might be able to get away with some simple setups from the `sft.cern.ch` repository, but the suggested approach is to use Singularity containers which have the necessary RPMs installed, described in the next section below. This also allows use of different OS bases (e.g., SL6) on the CentOS7-based Compute Canada infrastructure.

To set up a CentOS7-based view from `sft.cern.ch` (e.g., with gcc8):

```bash
source /cvmfs/sft.cern.ch/lcg/views/setupViews.sh LCG_95 x86_64-centos7-gcc8-opt
```

Available setups for `arch-os-compiler` for LCG_95 are:

*   `x86_64-centos7-gcc7-dbg`
*   `x86_64-centos7-gcc7-opt`
*   `x86_64-centos7-gcc8-dbg`
*   `x86_64-centos7-gcc8-opt`
*   `x86_64-slc6-gcc62-opt`
*   `x86_64-slc6-gcc7-dbg`
*   `x86_64-slc6-gcc7-opt`
*   `x86_64-slc6-gcc8-dbg`
*   `x86_64-slc6-gcc8-opt`
*   `x86_64-ubuntu1804-gcc7-opt`
*   `x86_64-ubuntu1804-gcc8-dbg`
*   `x86_64-ubuntu1804-gcc8-opt`

[1] A list of all the RPMs installed via HEP_OSLibs for CentOS7 is available at [https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt).

### Running in containers

As of this writing, there are two main repositories for container images that we are aware of for HEP-related software, both distributed via CVMFS repositories: one from ATLAS and the other from WLCG.

*   **ATLAS** - The ATLAS distributions of `Singularity` images are well documented at [https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment](https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment).
    *   Single file packed images: `/cvmfs/atlas.cern.ch/repo/containers/images/singularity/`
    *   Unpacked images: `/cvmfs/atlas.cern.ch/repo/containers/fs/singularity/`

*   **WLCG unpacked repository** - This is a development project that uses [DUCC](https://cvmfs.readthedocs.io/en/stable/cpt-ducc.html) to automate publishing of container images from a Docker image registry to CVMFS. The images are published to CVMFS in a standard directory structure format that is used by `Singularity`, as well as the layered format used by Docker, allowing Docker to instantiate images directly from CVMFS using the [graph driver](https://cvmfs.readthedocs.io/en/stable/cpt-graphdriver.html) plugin. There is additional documentation for this project at [https://github.com/cvmfs/ducc](https://github.com/cvmfs/ducc). The list of images that are automatically published is [here](https://gitlab.cern.ch/unpacked/sync/blob/master/recipe.yaml) and includes the `atlas-grid-centos7` image. To add one to the list, you can submit a merge request.
    *   Images are under `/cvmfs/unpacked.cern.ch/`

## Invoking Singularity Image

On Trillium, containers are run with [Apptainer](../containers/apptainer.md). The `apptainer` command is available, and `/usr/bin/singularity` is a symbolic link to it.

Invoking a container from a CVMFS repository can either be done directly as the image will be cached or the image can be pulled and stored in your local area, which may give some performance benefits, depending on the system.