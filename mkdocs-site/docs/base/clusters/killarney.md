---
title: "Killarney"
slug: "killarney"
lang: "base"

source_wiki_title: "Killarney"
source_hash: "61e7619ec83f9aa3a93496b0489ee07d"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:53:26.251061+00:00"

tags:
  []

keywords:
  - "Pan-Canadian AI Compute Environment (PAICE)"
  - "NVIDIA H100 GPUs"
  - "Killarney cluster"
  - "Vector Institute geo‑blocking"
  - "NVMe VastData storage 1.7 PB"

questions:
  - "Who is eligible to use the Killarney cluster and what access requirements must be met?"
  - "What are the hardware, storage, and network specifications of the Killarney cluster, including the types of compute nodes and their interconnects?"
  - "How are data sharing, backup, and security (e.g., filesystem limitations and geo‑blocking) managed on Killarney?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

|                           |                                                      |
| :------------------------ | :--------------------------------------------------- |
| **Availability:**         | June 9, 2025                                         |
| **Login node:**           | `killarney.alliancecan.ca`                           |
| **Open OnDemand:**        | [https://ondemand.killarney.vectorinstitute.ai](https://ondemand.killarney.vectorinstitute.ai) |
| **Globus collection:**    | TBA                                                  |
| **System Status Page:**   | [https://status.alliancecan.ca/system/Killarney](https://status.alliancecan.ca/system/Killarney) |

**Killarney** is a cluster dedicated to the needs of the Canadian scientific Artificial Intelligence community. **Killarney** is located at the [University of Toronto](https://www.utoronto.ca/) and is managed by the [Vector Institute](https://vectorinstitute.ai/) and [SciNet](https://www.scinethpc.ca/). It is named after the [Killarney Ontario Provincial Park](https://www.ontarioparks.ca/park/killarney), located near Georgian Bay.

This cluster is part of the Pan-Canadian AI Compute Environment (PAICE).

## Site-specific policies
Killarney is currently open to Vector affiliated PIs with CCAI Chairs, as well as researchers within an AI program at a Canadian university, or applying AI methods for their research.

!!! note "Filesystem Limitations"
    Killarney remote filesystems (`/home`, `/scratch`, etc.) are mounted using NFS v3, which does not support ACLs; as such, commands such as `setfacl` are not supported. If you need to share data with users outside of your group, please email `ops-help@vectorinstitute.ai` requesting a shared directory be created.

## Access
Principal Investigators must first be granted an AIP-type RAP (prefix `aip-`) by their AI Institution, or by applying for [General Access to PAICE Systems](https://ccdb.alliancecan.ca/paice/general_access_to_paice_systems). See [Accessing the PAICE clusters](../general/accessing_the_paice_clusters.md).

!!! note "Geo-blocking Policy"
    To ensure integrity and security, **Vector enforces geo-blocking** on Killarney as one of its cyber-security controls. Vector restricts access to and from countries identified in the [Government of Canada's Cyber Threat Assessment](https://www.cyber.gc.ca/en/guidance/national-cyber-threat-assessment-2025-2026).

## Killarney hardware specifications

| **Performance Tier** | **Nodes** | **Model**      | **CPU**                     | **Cores** | **System Memory** | **Storage**  | **GPUs per node**        | **Total GPUs** |
| :------------------- | :-------- | :------------- | :-------------------------- | :-------- | :---------------- | :----------- | :----------------------- | :------------- |
| Standard Compute     | 168       | Dell 750xa     | 2 x Intel Xeon Gold 6338    | 64        | 512 GB            | 350 GB SSD   | 4 x NVIDIA L40S 48GB     | 672            |
| Performance Compute  | 10        | Dell XE9680    | 2 x Intel Xeon Gold 6442Y   | 48        | 2048 GB           | 800 GB NVMe  | 8 x NVIDIA H100 SXM 80GB | 80             |

## Storage system

**Killarney**'s storage system is an all-NVMe VastData platform with a total usable capacity of 1.7 PB.

|                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Home space**            | * Location of `/home` directories.<br>* Each `/home` directory has a small fixed [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies).<br>* Larger requests go to the `/project` space.<br>* Has daily backup.                                                                                                                                                                                                                                                       |
| **Scratch space**         | * For active or temporary (scratch) storage.<br>* Large fixed [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies) per user.<br>* Inactive data will be [purged](../storage-and-data/scratch_purging_policy.md).                                                                                                                                                                                                                                                                   |
| **Project space**         | * Large adjustable [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies) per project.<br>* Has daily backup.                                                                                                                                                                                                                                                                                                                                                      |

## Network interconnects

Standard Compute nodes are interconnected with Infiniband HDR100 for 100Gbps throughput, while Performance Compute nodes are connected with 2 x HDR 200 for 400Gbps aggregate throughput.

## Scheduling
The **Killarney** cluster uses the Slurm scheduler to run user workloads. The basic scheduling commands are similar to the other national systems.

## Software
*   Module-based software stack.
*   Both the standard Alliance software stack as well as cluster-specific software.