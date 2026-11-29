---
title: "TamIA/en"
slug: "tamia"
lang: "en"

source_wiki_title: "TamIA/en"
source_hash: "42f5c0fb6c88cdb55e681154c7eae02d"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:41:46.628765+00:00"

tags:
  []

keywords:
  - "GPU H100/H200"
  - "PROJECT)"
  - "Lustre storage (HOME"
  - "NVIDIA HGX H200"
  - "InfiniBand NVIDIA NDR network"
  - "--gpus=h100:4"
  - "Intel Xeon Gold 6448Y"
  - "64 cores"
  - "SCRATCH"
  - "Pan-Canadian AI Compute Environment (PAICE)"
  - "compute nodes"
  - "tamIA AI cluster"
  - "StdEnv/2023"
  - "fat-tree topology"
  - "NVIDIA HGX H100"
  - "Intel Xeon Gold"
  - "400Gb/s connections"

questions:
  - "What are the job scheduling constraints on tamIA, including minimum and maximum job duration, required GPU usage, and the limit on concurrent jobs?"
  - "Which software tools and services are prohibited on the login nodes, and what methods are recommended for transferring data to and from the cluster?"
  - "How is storage structured across HOME, SCRATCH, and PROJECT filesystems, and what are the backup and automatic purge policies for each space?"
  - "What are the GPU allocation flags to request a whole node with H100 or H200 GPUs?"
  - "Which Intel Xeon Gold processors are paired with the H100 and H200 configurations, and how many CPU cores do they provide?"
  - "How can users monitor their CPU, memory, and GPU usage on tamIA, and why should they adjust their resource requests accordingly?"
  - "How many levels of switches are implemented in the described fat‑tree topology?"
  - "What type and number of 400 Gb/s connections link the storage and compute nodes to the network core?"
  - "What are the core count, available memory, and CPU model specifications for the nodes shown in the table?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Key | Value |
| :---------- | :---------- |
| Availability | **March 31, 2025** |
| Login node | **tamia.alliancecan.ca** |
| Automation node | [robot.tamia.ecpia.ca](../getting-started/automation_in_the_context_of_multifactor_authentication.md) |
| Globus collection | [TamIA's Globus v5 Server](https://app.globus.org/file-manager?origin_id=72c3bca0-9281-4742-b066-333ba0fdef72) |
| Data transfer node (rsync, scp, sftp,...) | **tamia.alliancecan.ca** |
| Portal | [https://portail.tamia.ecpia.ca/](https://portail.tamia.ecpia.ca/) |

tamIA is a cluster dedicated to artificial intelligence for the Canadian scientific community. Located at [Université Laval](http://www.ulaval.ca/), tamIA is co-managed with [Mila](https://mila.quebec/) and [Calcul Québec](https://calculquebec.ca/). The cluster is named for the [eastern chipmunk](https://en.wikipedia.org/wiki/Tamias), a common species found in eastern North America.

tamIA is part of [the Pan-Canadian AI Compute Environment (PAICE)](https://www.alliancecan.ca/en/our-services/advanced-research-computing/pan-canadian-ai-compute-environment-paice).

## Site-specific Policies

*   By policy, tamIA's compute nodes cannot access the internet. If you need an exception to this rule, contact [technical support](../support/technical_support.md) explaining what you need and why.
*   `crontab` is not offered on tamIA.
*   Please note that the **[VSCode IDE](https://code.visualstudio.com/)** is **forbidden** on the **login nodes** due to its heavy footprint. It is still authorized on the compute nodes.
*   Each job should be at least one hour long (at least five minutes for test jobs) and you can't have more than 1000 jobs (running and pending) at the same time.
*   The maximum duration of a job is one day (24 hours).
*   Each job must use all 4 GPUs of the servers allocated, i.e., 4 with H100 and 8 with H200.

## Access

To access the cluster, see [Accessing the PAICE clusters](../general/accessing_the_paice_clusters.md).

The cluster can only be reached from Canada.

## Storage

| Filesystem | Description |
| :--------- | :---------- |
| HOME <br> Lustre file system | *   Location of home directories, each of which has a small fixed quota. <br> *   You should use the `project` space for larger storage needs. <br> *   Small per user [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies). <br> *   There is currently no backup of the home directories. (ETA Spring 2026) |
| SCRATCH <br> Lustre file system | *   Large space for storing temporary files during computations <br> *   No backup system in place <br> *   Large [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies) per user <br> *   There is an [automated purge](../storage-and-data/scratch_purging_policy.md) of older files in this space. |
| PROJECT <br> Lustre file system | *   This space is designed for sharing data among the members of a research group and for storing large amounts of data. <br> *   Large and adjustable per group [quota](../storage-and-data/storage_and_file_management.md#filesystem-quotas-and-policies). <br> *   There is currently no backup of the home directories. (ETA Summer 2025) |

For transferring data via [Globus](../getting-started/globus.md), you should use the endpoint specified at the top of this page, while for tools like [rsync](../getting-started/transferring_data.md#rsync) and [scp](../getting-started/transferring_data.md#scp) you can use a login node.

## High-Performance Interconnect

The [InfiniBand](https://fr.wikipedia.org/wiki/Bus_InfiniBand) [NVIDIA NDR](https://www.nvidia.com/en-us/networking/quantum2/) network links together all of the nodes of the cluster. Each GPU is connected to a single NDR200 port through an NVIDIA ConnectX-7 HCA. Each GPU server has 4 or 8 NDR200 ports connected to the InfiniBand fabric.

The InfiniBand network is non-blocking for compute servers and is composed of two levels of switches in a fat-tree topology. Storage and compute nodes are connected via 4 or 8 400Gb/s connections to the network core.

## Node Characteristics

| Nodes | Cores | Available Memory | CPU | Storage | GPU |
| :---- | :---- | :--------------- | :-- | :------ | :-- |
| 12 | 64 | 1024GB | 2 x [Intel Xeon Gold 6448Y 2.1 GHz, 32C](https://www.intel.com/content/www/us/en/products/sku/232384/intel-xeon-gold-6448y-processor-60m-cache-2-10-ghz/specifications.html) | 1 x 7.68TB SSD | 8 x [NVIDIA HGX H200](https://www.nvidia.com/en-us/data-center/h200/) SXM 141GB HBM3 700W, connected via NVLink |
| 53 | 48 | 512GB | 2 x [Intel Xeon Gold 6442Y 2.6 GHz, 24C](https://www.intel.com/content/www/us/en/products/sku/232380/intel-xeon-gold-6442y-processor-60m-cache-2-60-ghz/specifications.html) | 1 x 7.68TB SSD | 4 x [NVIDIA HGX H100](https://www.nvidia.com/en-us/data-center/h100/) SXM 80GB HBM3 700W, connected via NVLink |
| 8 | 64 | 512GB | 2 x [Intel Xeon Gold 6438M 2.2G, 32C/64T](https://www.intel.com/content/www/us/en/products/sku/232398/intel-xeon-gold-6438m-processor-60m-cache-2-20-ghz/specifications.html) | 1 x 7.68TB SSD | none |

### Software Environments

[StdEnv/2023](../programming/standard_software_environments.md) is the standard environment on tamIA.

### GPU Jobs

Jobs are assigned on whole nodes with one of the following options:

For jobs on a node with an H100 GPU:
```bash
--gpus=h100:4
```

For jobs on a node with an H200 GPU:
```bash
--gpus=h200:8
```

For jobs using several GPUs, options are `--gpus-per-nodes=h100:4` or `--gpus-per-nodes=h200:8`.

## Monitoring Jobs

From the tamIA [portal](https://portail.tamia.ecpia.ca/), you can monitor your jobs using CPUs and GPUs **in real time** or examine jobs that have run in the past. This can help you to optimize resource usage and shorten wait time in the queue.

You can monitor your usage of
*   compute nodes,
*   memory,
*   GPU.

It is important that you use the allocated resources and to correct your requests when compute resources are less used or not used at all. For example, if you request 4 cores (CPUs) but use only one, you should adjust the script file accordingly.