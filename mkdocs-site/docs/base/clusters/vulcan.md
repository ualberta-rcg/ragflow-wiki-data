---
title: "Vulcan"
slug: "vulcan"
lang: "base"

source_wiki_title: "Vulcan"
source_hash: "974b5e8a84e21d37e10b68ef183c8644"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:13:41.748485+00:00"

tags:
  []

keywords:
  - "100 Gbps Ethernet interconnect"
  - "Pan-Canadian AI Compute Environment (PAICE)"
  - "Vulcan cluster"
  - "Slurm scheduler"
  - "Dell PowerScale storage (5 PB)"

questions:
  - "What are the hardware specifications of the Vulcan cluster, including node models, CPU cores, memory, and GPU resources?"
  - "How can researchers request access to Vulcan, and what site‑specific policies (e.g., internet access, maximum job duration) must they follow?"
  - "What storage spaces does Vulcan provide (home, scratch, project), and what are the quotas, backup, and purging policies for each?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Key | Value |
| :---------------- | :--------------------------------------------------------------------------------------------- |
| Availability | April 15, 2025 |
| Login node | **vulcan.alliancecan.ca** |
| Globus collection | [Vulcan Globus v5](https://app.globus.org/file-manager?origin_id=97bda3da-a723-4dc0-ba7e-728f35183b43) |
| System Status Page | [https://status.alliancecan.ca/system/Vulcan](https://status.alliancecan.ca/system/Vulcan) |
| Portal | [https://metrix.vulcan.alliancecan.ca](https://metrix.vulcan.alliancecan.ca) |

**Vulcan** is a cluster dedicated to the needs of the Canadian scientific Artificial Intelligence community. **Vulcan** is located at the [University of Alberta](https://www.ualberta.ca/) and is managed by the University of Alberta and [Amii](https://amii.ca/). It is named after the town [Vulcan, AB](https://en.wikipedia.org/wiki/Vulcan,_Alberta), located in southern Alberta.

This cluster is part of the Pan-Canadian AI Compute Environment (PAICE).

## Site-specific policies

!!! warning "Internet Access"
    Internet access is not generally available from the compute nodes. A globally available Squid proxy is enabled by default with certain domains whitelisted. Contact [technical support](../support/technical_support.md) if you are not able to connect to a domain and we will evaluate whether it belongs on the whitelist.

!!! note "Maximum Job Duration"
    The maximum duration for jobs is 7 days.

Vulcan is currently open to all researchers doing research on AI or applying AI methods in their research.

## Access
To be able to log in to Vulcan, you must [request access in CCDB](https://ccdb.alliancecan.ca/me/access_services).
See [Accessing the PAICE clusters](../general/accessing_the_paice_clusters.md) for more information.

## Vulcan hardware specifications

| Nodes | Model | CPU | Cores | System Memory | GPUs per node | Total GPUs |
| :---- | :---------- | :------------------------ | :---- | :------------ | :------------------ | :--------- |
| 252 | Dell R760xa | 2 x Intel Xeon Gold 6448Y | 64 | 512 GB | 4 x NVIDIA L40s 48GB | 1008 |

## Storage system

**Vulcan**'s storage system uses a combination of NVMe flash and HDD storage running on the Dell PowerScale platform with a total usable capacity of approximately 5PB. Home, Scratch, and Project are on the same Dell PowerScale system.

| Space | Details |
| :---------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Home space** | * Location of `/home` directories.<br>* Each `/home` directory has a small fixed [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies).<br>* Not allocated via [RAS](https://alliancecan.ca/en/services/advanced-research-computing/accessing-resources/rapid-access-service) or [RAC](https://alliancecan.ca/en/services/advanced-research-computing/accessing-resources/resource-allocation-competition). Larger requests go to the `/project` space.<br>* Has daily backup |
| **Scratch space** | * For active or temporary (scratch) storage.<br>* Not allocated.<br>* Large fixed [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies) per user.<br>* Inactive data will be [purged](../storage-and-data/scratch_purging_policy.md). |
| **Project space** | * Large adjustable [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies) per project.<br>* Has daily backup. |

## Network interconnects

Nodes are interconnected with 100Gbps Ethernet with RoCE (RDMA over Converged Ethernet) enabled.

## Scheduling
The **Vulcan** cluster uses the Slurm scheduler to run user workloads. The basic scheduling commands are similar to the other national systems.

## Software
*   Module-based software stack.
*   Both the standard Alliance software stack as well as cluster-specific software.