---
title: "Accessing the PAICE clusters/fr"
slug: "accessing_the_paice_clusters"
lang: "fr"

source_wiki_title: "Accessing the PAICE clusters/fr"
source_hash: "a46b69a4cedcbe2deebfa20e13671a01"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:16:42.677970+00:00"

tags:
  []

keywords:
  - "Faculty members within an AI program"
  - "Allocations and compute scheduling"
  - "scheduler job priority management"
  - "Tier allocation percentage"
  - "FairShare allocation"
  - "principal investigator (PI)"
  - "Faculty members applying AI to other domains"
  - "tier assignment"
  - "PAION clusters"
  - "AI Institute Faculty Affiliates"
  - "CIFAR AI Chairs"
  - "PAICE clusters"
  - "PAICE Tiering Allocations"
  - "AI project (AIP)"
  - "FairShare value"

questions:
  - "What steps must a principal investigator (PI) follow to create an AI project (AIP) and obtain a tier for accessing PAICE clusters?"
  - "How does a user obtain access to PAICE clusters, and what additional requirements (such as SSH key registration) might be needed?"
  - "How are the four PAICE user tiers distributed in terms of fair‑share percentages of total cluster resources?"
  - "How is a Tier’s allocation percentage divided among the Projects assigned to that Tier?"
  - "What does the FairShare value represent within the scheduler’s Project/Account?"
  - "Which scheduler job‑priority management methodology is applied to the PAICE clusters?"
  - "What are the four tiers listed in the PAICE Tiering Allocations and the percentage of total shares assigned to each?"
  - "Which tier receives the highest share of the total allocation, and what is that percentage?"
  - "What percentage of the total shares is allocated to faculty members applying AI to domains other than AI programs?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Pour exécuter des tâches ou obtenir d'importantes allocations de stockage (c'est-à-dire pour les projets et le *scratch*) sur n'importe quel cluster PAICE ([Killarney](../clusters/killarney.md), [tamIA](../clusters/tamia.md), [Vulcan](../clusters/vulcan.md)), un utilisateur doit faire partie d'un projet d'IA (PIA), et ce PIA doit se voir attribuer un palier.

## Pour les chercheurs principaux (CP)

Un PIA appartient à un chercheur principal (CP). **Si le CP est affilié à l'un des trois instituts d'IA** ([AMII](https://www.amii.ca/), [MILA](https://mila.quebec/fr/), [Vector](https://vectorinstitute.ai/)), alors son institut d'attache devrait créer le PIA et lui attribuer un palier.

**Si le CP n'est pas affilié à un institut d'IA** mais qu'il fait de la recherche en IA ou utilise l'IA dans sa recherche, alors le CP devrait visiter [CCDB -> Ressources -> Accès général aux systèmes PAICE](https://ccdb.alliancecan.ca/paice/general_access_to_paice_systems) et cocher la case appropriée. Cela créera un PIA et lui attribuera un palier.

Pour parrainer des chercheurs au sein de leur PIA, le CP doit :

1.  Dans le tableau *Projets d'allocation de ressources* sur la [page d'accueil du CCDB](https://ccdb.alliancecan.ca/), cliquez sur le RAPI pour accéder à la page de gestion des PAR.
2.  En haut de la page de gestion des PAR, cliquez sur *Gérer les adhésions aux PAR*.
3.  Dans la section *Ajouter des membres*, entrez le CCRI des utilisateurs que vous souhaitez ajouter.

## Pour les utilisateurs

Une fois que votre CP vous a ajouté à son PIA, vous devez [demander l'accès](https://ccdb.alliancecan.ca/me/access_services) à des clusters spécifiques.

!!! note
    Les clusters PAICE peuvent imposer des exigences supplémentaires pour l'accès, comme l'enregistrement d'une paire de clés SSH à [CCDB -> Mon compte -> Clés SSH](https://ccdb.alliancecan.ca/ssh_authorized_keys).

## Soumission de tâches

Les sites PAICE ne participent pas à la Compétition d'allocation de ressources (CAR) et dérivent plutôt les allocations de calcul des clusters en regroupant les Projets en quatre catégories, auxquelles des ressources sont ensuite attribuées sur les trois clusters.

### Identification et regroupement

Quatre paliers d'utilisateurs sont identifiés :

*   Chaires de recherche en IA Canada CIFAR et équivalents et leurs équipes de recherche
*   Professeurs affiliés aux instituts d'IA
*   Professeurs titulaires ou en voie de permanence dans une université canadienne et œuvrant dans un programme d'IA
*   Professeurs titulaires ou en voie de permanence dans une université canadienne et appliquant l'IA à d'autres domaines

Les utilisateurs sont assignés à un compte Slurm et un groupe POSIX spécifiques à l'IA avec le préfixe « `aip-` », par opposition aux préfixes plus familiers « `rrg-` » ou « `rpp-` » utilisés sur les sites non-PAICE. Les utilisateurs doivent utiliser cette structure de nommage dans leurs soumissions de tâches et [allocations de stockage](../storage-and-data/storage_and_file_management.md) lorsqu'ils utilisent les clusters PAICE.

### Calculs d'ordonnancement

Chacun des paliers ci-dessus se voit attribuer une valeur FairShare proportionnelle aux parts globales du cluster, tel qu'indiqué dans le tableau suivant :

Allocations des paliers PAICE

| Palier                                                          | % des parts totales |
| :-------------------------------------------------------------- | :-----------------: |
| Chaires de recherche en IA CIFAR                                | 45%                 |
| Professeurs affiliés aux instituts d'IA                         | 40%                 |
| Professeurs, dans un programme d'IA                             | 10%                 |
| Professeurs, appliquant l'IA à d'autres domaines                | 5%                  |

Le pourcentage d'allocation d'un palier sera ensuite également divisé entre les projets attribués à ce palier et est exprimé comme la valeur FairShare dans le projet/compte de l'ordonnanceur.

Outre cette méthode d'attribution de parts à un compte, la même méthodologie de gestion de la priorité des tâches de l'ordonnanceur décrite dans [Allocations et ordonnancement des calculs](../running-jobs/allocations_and_compute_scheduling.md) est en vigueur sur les clusters PAICE.