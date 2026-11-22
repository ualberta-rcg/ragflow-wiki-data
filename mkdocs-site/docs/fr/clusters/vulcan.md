---
title: "Vulcan/fr"
slug: "vulcan"
lang: "fr"

source_wiki_title: "Vulcan/fr"
source_hash: "8796295cc33af407debcf8e74d89f63f"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:14:21.144668+00:00"

tags:
  []

keywords:
  - "grappe de calcul en intelligence artificielle"
  - "interconnexion Ethernet 100 Gbps"
  - "Dell R760xa avec GPU NVIDIA L40S"
  - "Vulcan"
  - "stockage PowerScale 5 PB"

questions:
  - "Quelles sont les caractéristiques matérielles de la grappe Vulcan, notamment le nombre de nœuds, les processeurs, la mémoire et les GPU disponibles ?"
  - "Quelles sont les politiques d’accès et d’utilisation de Vulcan, incluant les conditions d’éligibilité, la disponibilité d’Internet, la durée maximale des tâches et les procédures de demande d’accès ?"
  - "Comment le système de stockage de Vulcan est‑il structuré (capacité totale, répertoires /home, /scratch, /project et leurs quotas ou politiques de gestion) ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Clé | Valeur |
| :---------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| Disponibilité | 15 avril 2025 |
| Nœud de connexion | **vulcan.alliancecan.ca** |
| Collection Globus | [Vulcan Globus v5](https://app.globus.org/file-manager?origin_id=97bda3da-a723-4dc0-ba7e-728f35183b43) |
| État du système | [https://status.alliancecan.ca/system/Vulcan](https://status.alliancecan.ca/system/Vulcan) |
| Portail | [https://metrix.vulcan.alliancecan.ca](https://metrix.vulcan.alliancecan.ca) |

Vulcan est une grappe au service de la communauté scientifique canadienne en intelligence artificielle. Elle est située à l'Université de l'Alberta et est gérée par l'Université de l'Alberta et [Amii](https://fr.amii.ca/). La grappe porte le nom de la ville de Vulcan située dans le sud de l'Alberta.

Vulcan fait partie de ECPIA, l'environnement de calcul pancanadien pour l'intelligence artificielle.

## Politiques spécifiques au site
L'accès à Internet n'est généralement pas disponible à partir des nœuds de calcul. Un proxy Squid, disponible mondialement, est activé par défaut avec certains domaines sur la liste blanche. Contactez le [soutien technique](../support/technical_support.md) si vous ne parvenez pas à vous connecter à un domaine et nous évaluerons son ajout à la liste blanche.

La durée maximale d'une tâche est de sept jours.

Vulcan est présentement disponible à tous les chercheurs et chercheuses dont la recherche porte sur l'intelligence artificielle ou comporte des méthodes d'IA.

## Accès
Pour vous connecter à Vulcan, [demandez l'accès dans le portail CCDB](https://ccdb.alliancecan.ca/me/access_services).

## Matériel

| Nœuds | Modèle | CPU | Cœurs | Mémoire système | GPU par nœud | Total de GPU |
| :---- | :----- | :---------------------- | :---- | :-------------- | :--------------- | :----------- |
| 252 | Dell R760xa | 2 x Intel Xeon Gold 6448Y | 64 | 512 GB | 4 x NVIDIA L40S 48GB | 1800 |

## Système de stockage

Le système de stockage est une combinaison de flash NVMe et HDD sur la plateforme Dell PowerScale, avec une capacité utilisable de 5PB. Les espaces /home, /scratch et /project sont sur le même système PowerScale.

| Répertoire | Description |
| :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **/home** | *   emplacement des répertoires /home<br/>*   [quota fixe](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) pour chaque répertoire<br/>*   n'est pas alloué par l'entremise du [service d'accès rapide](https://alliancecan.ca/fr/services/calcul-informatique-de-pointe/acces-aux-ressources/service-dacces-rapide) ou du [concours pour l'allocation de ressources](https://alliancecan.ca/fr/services/calcul-informatique-de-pointe/acces-aux-ressources/concours-pour-lallocation-de-ressources); les demandes pour plus d'espace sont dirigées vers /project<br/>*   sauvegarde quotidienne |
| **/scratch** | *   stockage actif ou temporaire (/scratch)<br/>*   n'est pas alloué<br/>*   grand [quota](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) fixe par utilisateur<br/>*   les données inactives sont [purgées](../storage-and-data/scratch_purging_policy.md) |
| **/project** | *   grand [quota](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) ajustable, par projet<br/>*   sauvegarde quotidienne |

## Réseautique

Les nœuds sont interconnectés via Ethernet 100Gbps avec le protocole RoCE (RDMA over Converged Ethernet) activé.

## Ordonnancement
L'ordonnanceur Slurm exécute les tâches soumises à Vulcan. Les commandes Slurm de base sont semblables à celles pour les autres systèmes nationaux.

## Logiciel
*   Pile logicielle de modules.
*   Pile logicielle standard de l'Alliance et logiciels particuliers à la grappe.