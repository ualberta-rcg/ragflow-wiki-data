---
title: "TamIA"
slug: "tamia"
lang: "base"

source_wiki_title: "TamIA"
source_hash: "13d3210d5bac359852147479ff66b369"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:41:13.215648+00:00"

tags:
  []

keywords:
  - "utilisation des ressources"
  - "PROJECT)"
  - "cœurs de calcul"
  - "CPU"
  - "Point de chute Globus"
  - "nœuds de calcul sans accès à Internet"
  - "ajuster"
  - "Nœud de copie"
  - "quotas ajustables"
  - "SCRATCH"
  - "tamIA"
  - "utilisation de GPU"
  - "partage de données"
  - "quatre cœurs"
  - "sauvegarde automatique"
  - "GPU H100/H200"
  - "quotas Lustre (HOME"
  - "environnement de calcul pancanadien de l’IA (ECPIA)"
  - "options Slurm"
  - "stockage de beaucoup de données"
  - "mémoire utilisée"
  - "temps d'attente"
  - "un seul"
  - "Système de fichiers Lustre"
  - "GPU h100 et h200"
  - "Réseau InfiniBand"
  - "fichier de soumission"

questions:
  - "Quelles sont les restrictions d’accès à Internet et l’interdiction d’utiliser VSCode sur les nœuds frontaux de la grappe tamIA ?"
  - "Quels sont les critères de durée minimale, de durée maximale, de nombre simultané de tâches et d’allocation GPU imposés pour les travaux sur tamIA ?"
  - "Quels systèmes de fichiers (HOME, SCRATCH, PROJECT) sont proposés, et quelles sont leurs politiques respectives de quota, de sauvegarde et de purge ?"
  - "Quels adresses de connexion faut‑il utiliser pour les transferts de données avec Globus comparé à rsync ou scp sur le cluster ?"
  - "Comment le réseau haute performance du cluster est‑il organisé (technologie InfiniBand/NDR, topologie « fat‑tree », débit) et comment les GPU y sont connectés ?"
  - "Quelles options Slurm doit‑on spécifier pour lancer des tâches GPU sur les nœuds équipés de H100 ou H200, et comment suivre en temps réel l’utilisation des cœurs, de la mémoire et des GPU via le portail ?"
  - "Quel est le but principal du système de fichiers Lustre présenté dans cet espace ?"
  - "Comment les quotas de stockage sont-ils configurés et ajustables par projet ?"
  - "À quelle fréquence les données de cet espace bénéficient‑elles d’une sauvegarde automatique ?"
  - "Comment optimiser l'utilisation des ressources pour réduire les temps d'attente dans la file ?"
  - "Quelles sont les métriques que vous pouvez visualiser pour chaque tâche (cœurs de calcul, mémoire, GPU) ?"
  - "Pourquoi est‑il crucial d’ajuster vos demandes de ressources lorsque celles‑ci sont peu ou pas utilisées ?"
  - "Pourquoi faut‑il ajuster le fichier de soumission lorsqu’on demande plus de cœurs CPU que ceux réellement utilisés ?"
  - "Quelles conséquences peut entraîner la demande de quatre cœurs alors qu’on n’en utilise qu’un seul ?"
  - "Comment déterminer le nombre de cœurs CPU à demander pour éviter un sur‑dimensionnement dans le fichier de soumission ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Availability: **March 31, 2025** |
| :--------------------------------- |
| Login Node: **tamia.alliancecan.ca** |
| [Automation node](../getting-started/automation_in_the_context_of_multifactor_authentication.md): robot.tamia.ecpia.ca |
| Globus Collection: [TamIA's Globus v5 Server](https://app.globus.org/file-manager?origin_id=72c3bca0-9281-4742-b066-333ba0fdef72) |
| Copy Node (rsync, scp, sftp,...): **tamia.alliancecan.ca** |
| Portal: https://portail.tamia.ecpia.ca/ |

TamIA is a cluster dedicated to the needs of the Canadian scientific community in artificial intelligence. TamIA is located at [Université Laval](http://www.ulaval.ca/) and is co-managed with [Mila](https://mila.quebec/) and [Calcul Québec](https://calculquebec.ca/). Its name evokes the [tamia](https://fr.wikipedia.org/wiki/Tamia), a rodent mammal found in North America.

This cluster is part of [the Pan-Canadian AI Computing Environment (PAICE)](https://www.alliancecan.ca/en/our-services/advanced-research-computing/pan-canadian-artificial-intelligence-computing-environment-paice).

## Specifics
*   Our policy dictates that TamIA compute nodes do not have internet access. To request an exception, please contact [technical support](../support/technical_support.md) explaining your needs and reasons.
*   Note that the `crontab` tool is not available.

!!! warning "VSCode on Login Nodes"
    The integrated development environment `[VSCode](https://code.visualstudio.com/)` is **forbidden** on **login** nodes (*login nodes*) due to its heavy load. It is still permitted on compute nodes.

*   Each job should run for at least one hour (at least five minutes for test jobs), and you cannot have more than 1000 jobs (running and waiting) at a time.
*   The maximum duration of a job is one day (24 hours).
*   Each job must use all GPUs of the allocated servers, i.e., 4 for H100 and 8 for H200.

## Access
To activate your access, the procedure is described on the page [PAICE: Access to AI Clusters](../general/accessing_the_paice_clusters.md).

The computing cluster is accessible only from Canada.

## Storage

| | |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HOME <br> Lustre File System | *   This space is small and cannot be expanded; you will need to use your `project` space for large storage needs.<br>*   Small fixed [quotas](../storage-and-data/storage_and_file_management.md) per user<br>*   There is currently no automatic backup. (Planned for spring 2026) |
| SCRATCH <br> Lustre File System | *   Large space for storing temporary files during computations<br>*   No automatic backup system<br>*   Large fixed [quotas](../storage-and-data/storage_and_file_management.md) per user<br>*   There is [automatic purging](../storage-and-data/scratch_purging_policy.md) of old files in this space. |
| PROJECT <br> Lustre File System | *   This space is designed for data sharing among group members and for storing a lot of data.<br>*   Large adjustable [quotas](../storage-and-data/storage_and_file_management.md) per project<br>*   There is an automatic backup once a day. |

At the very beginning of this page, a table lists several connection addresses. For data transfers via [Globus](../getting-started/globus.md), you must use the **Globus Endpoint**. However, for tools like [rsync](../getting-started/transferring_data.md#rsync) and [scp](../getting-started/transferring_data.md#scp), you must use the **Copy Node** address.

## High-Performance Networking
The [Nvidia NDR](https://www.nvidia.com/en-us/networking/quantum2/) [InfiniBand](https://fr.wikipedia.org/wiki/Bus_InfiniBand) network connects all nodes in the cluster. Each GPU is connected to an NDR200 port via an Nvidia ConnectX-7 card. Each server therefore has 4 or 8 NDR200 ports connected to the InfiniBand fabric.

The InfiniBand network is non-blocking for compute servers and consists of 2 stages of switches arranged in a "fat-tree" topology. Storage and compute nodes are connected via 4 or 8 connections at 400Gb/s to the network core.

## Node Characteristics

| Nodes | Cores | Available Memory | CPU | Storage | GPU |
| :---- | :---- | :--------------- | :-- | :------ | :-- |
| 12 | 64 | 1024GB | 2 x [Intel Xeon Gold 6448Y 2.1 GHz, 32C](https://www.intel.com/content/www/us/en/products/sku/232384/intel-xeon-gold-6448y-processor-60m-cache-2-10-ghz/specifications.html) | 1 x 7.68TB SSD | 8 x [NVIDIA HGX H200](https://www.nvidia.com/en-us/data-center/h200/) SXM 141GB HBM3 700W, connected via NVLink |
| 53 | 48 | 512GB | 2 x [Intel Xeon Gold 6442Y 2.6 GHz, 24C](https://www.intel.com/content/www/us/en/products/sku/232380/intel-xeon-gold-6442y-processor-60m-cache-2-60-ghz/specifications.html) | 1 x 7.68TB SSD | 4 x [NVIDIA HGX H100](https://www.nvidia.com/en-us/data-center/h100/) SXM 80GB HBM3 700W, connected via NVLink |
| 8 | 64 | 512GB | 2 x [Intel Xeon Gold 6438M 2.2G, 32C/64T](https://www.intel.com/content/www/us/en/products/sku/232398/intel-xeon-gold-6438m-processor-60m-cache-2-20-ghz/specifications.html) | 1 x 7.68TB SSD | None |

### Available Software Environments
[The standard software environment `StdEnv/2023`](../programming/standard_software_environments.md) is the default environment on TamIA.

### GPU Jobs
Jobs are assigned to full nodes. Use one of the following Slurm options:

For a job on a node with H100 GPUs:
```bash
--gpus=h100:4
```

For a job on a node with H200 GPUs:
```bash
--gpus=h200:8
```

For multi-node jobs, use `--gpus-per-nodes=h100:4` or `--gpus-per-nodes=h200:8`.

## Monitoring Your Jobs

From the [portal](https://portail.tamia.ecpia.ca/), you can monitor your GPU and CPU computing jobs **in real time** or past jobs to maximize resource utilization and reduce your wait times in the queue.

You can particularly visualize for a job:
*   compute core utilization;
*   memory usage;
*   GPU utilization.

It is important to use the allocated resources and to adjust your requests when computing resources are underutilized or not utilized at all. For example, if you request four cores (CPU) but only use one, you must adjust your submission file accordingly.