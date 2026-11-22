---
title: "SubatomicPhysics/en"
slug: "subatomicphysics"
lang: "en"

source_wiki_title: "SubatomicPhysics/en"
source_hash: "1d7aadee56b8a3649024da03b1bef690"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:03:29.374687+00:00"

tags:
  []

keywords:
  - "singularity symbolic link"
  - "CVMFS repositories"
  - "Singularity containers"
  - "performance benefits"
  - "merge request"
  - "container"
  - "pull and store locally"
  - "atlas-grid-centos7 image"
  - "Apptainer"
  - "Compute Canada infrastructure"
  - "CVMFS repository"
  - "image cached"
  - "HEP_OSLibs packages"
  - "/cvmfs/unpacked.cern.ch"
  - "ATLAS Tier-3 setups"

questions:
  - "What are the recommended steps for ATLAS users to configure a Tier‑3 environment on Compute Canada, and why should they avoid custom setups described in the document?"
  - "How can a user set up a CentOS 7 view from the sft.cern.ch repository, and which <arch‑os‑compiler> combinations are available for LCG_95?"
  - "Where are the HEP‑related Singularity container images stored, and which tools (e.g., DUCC, Apptainer) are used to publish and run these containers on the Compute Canada infrastructure?"
  - "What are the two methods for invoking a container from a CVMFS repository?"
  - "How does caching influence the direct invocation of a container from CVMFS?"
  - "When might pulling the image and storing it locally provide performance benefits?"
  - "Where can the automatically published `recipe.yaml` be accessed and which image does it currently include?"
  - "What steps are required to add a new container image to the list?"
  - "On the Trillium system, which command is used to run containers and how does `/usr/bin/singularity` relate to `apptainer`?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Subatomic and High Energy Physics Software

There is a reference page for the Astronomy and High Energy Physics Interactive Analysis Facility.

Many of the subatomic experimental physics groups are relying on CVMFS repositories from CERN or the Open Science Grid and specific repositories for each experiment.

The CCenv that is set up for regular users can create conflicts with some of the setups from these repositories, as standard libraries are provided from the Compute Canada `soft.computecanada.ca` CVMFS repository, which uses Nix and Easybuild to provide access rather than having the software installed on the base OS of the compute nodes.

For ATLAS users, there are pages housed on the TRIUMF TWiki that should be helpful.

!!! warning "ATLAS Users"
    ATLAS users should use the recommended setups for Tier-3 use rather than reinventing techniques that are described below.

*   <https://twiki.atlas-canada.ca/bin/view/AtlasCanada/ComputeCanadaTier3s>
*   <https://twiki.atlas-canada.ca/bin/view/AtlasCanada/Containers>

Many setups assume that the base nodes have the [HEP_OSLibs](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/master/README.md) packages/RPMs configured, which is **not** true on Compute Canada computing nodes. A list of all RPMs installed via HEPOS_Libs for CentOS 7 is available at [https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt). One might be able to get away with some simple setups from the `sft.cern.ch` repository, but the suggested approach is to use Singularity containers which have the necessary RPMs installed, as described in the next section. This also allows use of different OS bases (e.g., SL6) on the CentOS 7-based Compute Canada infrastructure.

To set up a CentOS 7-based view from `sft.cern.ch` (e.g., with gcc8):

```bash
source /cvmfs/sft.cern.ch/lcg/views/setupViews.sh LCG_95 x86_64-centos7-gcc8-opt
```

This will include the necessary paths to compilers, Geant4, ROOT, etc.

Available setups for `<arch-os-compiler>` for LCG_95 are:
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

### Running in containers

As of this writing, there are two main repositories for container images that we are aware of for HEP-related software, both distributed via CVMFS repositories. One from ATLAS and the other from WLCG.

*   **ATLAS** - The ATLAS distributions of Singularity images are documented well at <https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment>
    *   Single file packed images: `/cvmfs/atlas.cern.ch/repo/containers/images/singularity/`
    *   Unpacked images: `/cvmfs/atlas.cern.ch/repo/containers/fs/singularity/`

*   **WLCG unpacked repository** - This is a development project that uses [DUCC](https://cvmfs.readthedocs.io/en/stable/cpt-ducc.html) to automate publishing of container images from a Docker image registry to CVMFS. The images are published to CVMFS in a standard directory structure format that is used by Singularity, as well as the layered format used by Docker, allowing Docker to instantiate images directly from CVMFS using the [graph driver](https://cvmfs.readthedocs.io/en/stable/cpt-graphdriver.html) plugin. There is additional documentation for this project at <https://github.com/cvmfs/ducc>. The list of images that are automatically published is [here](https://gitlab.cern.ch/unpacked/sync/blob/master/recipe.yaml) and includes the `atlas-grid-centos7` image. To add one to the list you can submit a merge request.
    *   Images are under `/cvmfs/unpacked.cern.ch/`

## Invoking Singularity Image

On Trillium, containers are run with [Apptainer](../containers/apptainer.md). The `apptainer` command is available, and `/usr/bin/singularity` is a symbolic link to it.

Invoking a container from a CVMFS repository can be done either directly (as the image will be cached) or the image can be pulled and stored in your local area, which may give some performance benefits, depending on the system.