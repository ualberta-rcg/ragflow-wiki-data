---
title: "National systems"
slug: "national_systems"
lang: "base"

source_wiki_title: "National systems"
source_hash: "76c64c09c798c19adbb4fb71dfe479a3"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:58:01.998258+00:00"

tags:
  []

keywords:
  - "general-purpose cluster"
  - "OpenStack IaaS"
  - "large parallel cluster"
  - "PAICE AI clusters"
  - "GPU nodes"

questions:
  - "What are the main types of compute clusters described and how do they differ in architecture and scheduling?"
  - "Which compute clusters and cloud resources are listed as being in production, and what subsystems or services do they provide?"
  - "What is the purpose of the PAICE clusters and which institutes operate them?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Compute clusters

A **general-purpose** cluster is designed to support a wide variety of types of jobs, and is composed of a mixture of different nodes. We broadly classify the nodes as:
*   **base** nodes, containing typically about 4GB of memory per core;
*   **large-memory** nodes, containing typically more than 8GB memory per core;
*   **GPU** nodes, which contain [graphic processing units](https://en.wikipedia.org/wiki/Graphics_processing_unit).
A **large parallel** cluster is designed to support multi-node jobs better than a general-purpose cluster. It is more homogeneous in architecture and may have [different scheduling policies](trillium_quickstart.md#trillium-specific-restrictions).

All clusters have large, high-performance storage attached. For details about storage, memory, CPU model and count, GPU model and count, and the number of nodes at each site, please click on the cluster name in the table below.

### List of compute clusters

| Name and link | Type | Sub-systems | Status |
| :------------ | :--- | :---------- | :----- |
| [Fir](../software/fir.md) | General-purpose | * fir-compute<br>* fir-gpu<br>* fir-storage | In production |
| [Narval](narval.md) | General-purpose | * narval-compute<br>* narval-gpu<br>* narval-storage | In production |
| [Nibi](nibi.md) | General-purpose | * nibi-compute<br>* nibi-storage<br>* nibi-storage | In production |
| [Rorqual](rorqual.md) | General-purpose | * rorqual-compute<br>* rorqual-gpu<br>* rorqual-storage | In production |
| [Trillium](trillium.md) | Large parallel | * trillium-compute<br>* trillium-gpu<br>* trillium-storage | In production |

## Cloud - Infrastructure as a Service
Our cloud systems are offering an Infrastructure as a Service (IaaS) based on OpenStack.

| Name and link | Sub-systems | Description | Status |
| :------------ | :---------- | :---------- | :----- |
| [Arbutus cloud](../cloud/cloud_resources.md#arbutus-cloud) | * arbutus-compute-cloud<br>* arbutus-persistent-cloud<br>* arbutus-dcache | * VCPU, VGPU, RAM<br>* Local ephemeral disk<br>* Volume and snapshot storage<br>* Shared filesystem storage (backed up)<br>* Object storage<br>* Floating IPs<br>* dCache storage | In production |
| [Béluga cloud](../cloud/cloud_resources.md) | * beluga-compute-cloud<br>* beluga-persistent-cloud | * VCPU, RAM<br>* Local ephemeral disk<br>* Volume and snapshot storage<br>* Floating IPs | In production |
| [Cedar cloud](../cloud/cloud_resources.md#cedar-cloud) | * cedar-persistent-cloud<br>* cedar-compute-cloud | * VCPU, RAM<br>* Local ephemeral disk<br>* Volume and snapshot storage<br>* Floating IPs | In production |
| [Graham cloud](../cloud/cloud_resources.md) | * graham-persistent-cloud | * VCPU, RAM<br>* Local ephemeral disk<br>* Volume and snapshot storage<br>* Floating IPs | In production |

## PAICE clusters

[Pan-Canadian AI Compute Environment (PAICE)](https://alliancecan.ca/en/services/advanced-research-computing/pan-canadian-ai-compute-environment-paice) clusters are systems dedicated to the current and emerging AI needs of Canada’s research community.

| Name and link | Institute | Status |
| :------------ | :-------- | :----- |
| [TamIA](tamia.md) | [Mila](https://mila.quebec/) | In production |
| [Killarney](killarney.md) | [Vector Institute](https://vectorinstitute.ai/) | In production |
| [Vulcan](vulcan.md) | [Amii](https://www.amii.ca/) | In production |