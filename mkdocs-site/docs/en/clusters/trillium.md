---
title: "Trillium/en"
slug: "trillium"
lang: "en"

source_wiki_title: "Trillium/en"
source_hash: "b88c28e8f2b14a90d022e771ecb3a73a"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:34:52.516313+00:00"

tags:
  []

keywords:
  - "geographically separate libraries"
  - "dual-copy archive"
  - "Nvidia H100/H200 GPUs"
  - "Trillium site specifics"
  - "Open OnDemand"
  - "29 PB NVMe SSD storage"
  - "SSH Keys and MFA"
  - "GPU subcluster scheduling"
  - "$HOME quota 100 GB"
  - "$PROJECT space 1 TB"
  - "400 Gbit/s CPU network bandwidth"
  - "Trillium large parallel cluster"
  - "direct liquid cooling with PUE < 1.03"
  - "114 PB HPSS tape-based archive"
  - "Backup and archive storage"

questions:
  - "What are the specifications and differences between the CPU and GPU subclusters of Trillium, including node counts, processor types, memory, and GPU configurations?"
  - "How is Trillium’s storage system structured, encompassing the 29 PB NVMe‑backed VAST pool and the 114 PB HPSS tape archive, and what are their performance characteristics?"
  - "What cooling and energy‑efficiency technologies does Trillium employ, and how do they affect its Power Usage Effectiveness (PUE) and heat‑reuse capabilities?"
  - "How do I log in to Trillium, and what authentication methods (SSH keys, MFA) are required?"
  - "What are the storage quotas and write restrictions for $HOME, $PROJECT, scratch, and nearline spaces on Trillium?"
  - "How are jobs scheduled on the CPU and GPU subclusters, and what resource allocation rules apply?"
  - "What is the capacity and technology of the additional nearline archive mentioned in the backup and archive storage service?"
  - "How does the dual‑copy archive system ensure data safety across geographically separate libraries?"
  - "Why should users avoid assuming that storage operations on the Trillium cluster behave the same as on other clusters?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Availability: Aug/07 2025 |
|---|
| Login nodes<br>* CPU subcluster: **trillium.alliancecan.ca**<br><br>* GPU subcluster: **trillium-gpu.alliancecan.ca** |
| Globus collections: **[alliancecan#trillium](https://app.globus.org/file-manager?origin_id=ad462f99-8436-42b4-adc6-3644e36c1b67)** (file system)<br>**[alliancecan#hpss](https://app.globus.org/file-manager?origin_id=c55ce750-19d6-4a42-9c30-6a58f06bec7a)** (archive/nearline) |
| Data transfer nodes (rsync, scp, sftp,...): **tri-dm{1,2,3,4}.scinet.utoronto.ca** |
| Automation nodes<br>* CPU subcluster: **robot{1,2,3,4}.scinet.utoronto.ca**<br><br>* GPU subcluster: **trig-robot1.scinet.utoronto.ca** |
| Open OnDemand: [ondemand.scinet.utoronto.ca](https://ondemand.scinet.utoronto.ca) (includes JupyterLab) |
| Portal: [my.scinet.utoronto.ca](https://my.scinet.utoronto.ca) |

Trillium is a large parallel cluster built by Lenovo Canada and hosted by SciNet at the University of Toronto.

The [Trillium Quickstart](trillium_quickstart.md) has specific instructions for Trillium, where the user experience is similar to that on the other national clusters, but still slightly different.

Current users transitioning from Niagara are strongly encouraged to peruse the documentation on the [Transition from Niagara to Trillium](transition_from_niagara_to_trillium.md).

## Storage

Parallel storage: 29 petabytes, NVMe SSD based storage from VAST Data.

## High-performance network

* Nvidia “NDR” Infiniband network 
    * 400 Gbit/s network bandwidth for CPU nodes
    * 800 Gbit/s network bandwidth for GPU nodes
    * Fully non-blocking, meaning every node can talk to every other node at full bandwidth simultaneously.

## Node characteristics

| Login Node | nodes | cores | available memory | CPU | GPU |
|---|---|---|---|---|---|
| trillium.alliancecan.ca | 1224 | 192 | 749G or 767000M | 2 x AMD EPYC 9655 (Zen 5) @ 2.6 GHz, 384MB cache L3 | |
| trillium-**gpu**.alliancecan.ca<br>(important: the B200s are not yet available) | 63 | 96 | 749G or 767000M | 1 x AMD EPYC 9654 (Zen 4) @ 2.4 GHz, 384MB cache L3 | 4 x NVidia H100 SXM (80 GB memory), connected via NVLink |
| | 1 | 96 | 1498G or 1534M | 2 x AMD EPYC 9455 (Zen 5) @ 3.15 GHz, 256MB cache L3 | 4 x NVidia H200 SXM (141GB memory), connected via NVLink |
| | 52 | 96 | 2000G or 2048000M | 2 x Intel 8558P @ 2.7 GHz, 260MB cache L3 | 8 x NVidia B200 SXM (180 GB memory), connected via NVLink |

## Technical details

### Cooling and energy efficiency

Trillium is fully direct liquid cooled using warm water (35–40 °C input), resulting in:

* PUE below 1.03 (high energy efficiency)
* Use of closed-loop dry fluid coolers, avoiding evaporative towers and new water usage
* Heat reuse: Trillium supplies excess heat to nearby facilities to minimize climate impact

### Storage system

The VAST high-performance file system is comprised of a unified 29 PB NVMe-backed storage pool, with: 

* 29 PB effective capacity (deduplicated via VAST)
* 16.7 PB raw flash capacity
* 714 GB/s read bandwidth, 275 GB/s write bandwidth
* 10 million read IOPS, 2 million write IOPS
* POSIX and S3 access protocols under a unified namespace
* 48 C-Boxes and 14 D-Boxes for data services

### Backup and archive storage

An additional 114 PB HPSS tape-based archive is available for nearline storage:

* Dual-copy archive across geographically separate libraries
* Used for archival purposes and long-term retention

## Site specifics

Do not assume that things work the same on Trillium as on the other
clusters. While there is a large degree of conformity, Trillium was
designed for large-scale computations and this has resulted in a few
different design and policy decisions.

The specifics of Trillium are described only briefly below; please read
the [Trillium Quickstart](trillium_quickstart.md) for details.

### Logging in

* Password access to the login nodes is disabled. You must use [SSH Keys](../getting-started/ssh_keys.md) and MFA.
* There are separate login and robot nodes for CPU and GPU subclusters.

### Internet access

* The internet cannot be reached from compute nodes.
* Interactive Apps on OnDemand, however, do have internet access.

### Home space

* You will have space for up to 100 GB or 1 million files in your `$HOME` directory.
* `$HOME` cannot be written to from compute jobs.
* Interactive Apps on OnDemand, however, do have write access to `HOME`.

### Project space

* You can find links to the project spaces to which you have access in the `$HOME/links` directory.
* By default, a group has access to a project space of 1 TB and 2,000,000 files. However, a larger amount of space and proportionally more files could be allocated to a group which holds a RAC award.
* It is not possible to request more project space on Trillium through RAS.
* `$PROJECT` cannot be written to from compute jobs.

### Scratch space

* Users have a nominal quota of 25 TB and 10,000,000 files per user, but are expected to clean up all unused data.
* There is no purging policy yet, but this is subject to change in the future.

### Nearline space

* The nearline storage on Trillium is not mounted on the nodes but needs to be accessed via jobs submitted to the [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) SLURM partition, or via [Globus](../getting-started/globus.md).

### Local disk space

* Trillium nodes have no local storage.
* For certain workflows, using the RAM disk can be a possibility. To reflect this, the `$SLURM_TMPDIR` environment variable points to a folder on the RAM disk.

### Access through Open OnDemand (OOD)

* Instead of JupyterHub, Trillium has [OpenOnDemand](../interactive/trillium_open_ondemand_quickstart.md). This supports a growing number of applications from your browser, such as JupyterLab, VS Code, RStudio, MATLAB, ParaView, the DDT debugger, as well as a terminal and job submissions.

### Job scheduling

* The resources in the CPU subcluster are scheduled by whole 192-core node.
* The resources in the GPU subcluster are scheduled by whole GPU (no "MIG"), or by whole node.
* For other scheduling specifics, please see the [Trillium Quickstart](trillium_quickstart.md).

## References

For quick questions about your Trillium jobs, quotas, storage, software, or documentation, the [SciNet Chatbot](../software/ai-ml/scinet_chatbot.md) can look up your own records and search the SciNet and Alliance documentation. It is read-only: it cannot submit or change jobs.