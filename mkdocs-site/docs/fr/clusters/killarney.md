---
title: "Killarney/fr"
slug: "killarney"
lang: "fr"

source_wiki_title: "Killarney/fr"
source_hash: "0bc494ba7945ee95db7e17f5f2963aa9"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:54:15.078627+00:00"

tags:
  []

keywords:
  - "géoblocage"
  - "intelligence artificielle"
  - "/scratch"
  - "stockage actif ou temporaire"
  - "stockage NVME VastData"
  - "ordonnancement"
  - "grand quota fixe par utilisateur"
  - "Slurm"
  - "Infiniband HDR100"
  - "Réseautique"
  - "sauvegarde quotidienne"
  - "Killarney"
  - "ECPIA"
  - "pile logicielle"
  - "grand quota ajustable par projet"

questions:
  - "Qui peut accéder à la grappe Killarney et quelles démarches sont requises pour obtenir les autorisations nécessaires ?"
  - "Quelles sont les spécifications matérielles des nœuds de calcul standard et de performance de Killarney (CPU, cœurs, mémoire, stockage et GPU) ?"
  - "Comment le système de stockage de Killarney est‑il structuré (capacités, types de stockage, quotas pour /home, /scratch et /project) et quelles sont les politiques de sauvegarde et de purge associées ?"
  - "Quels sont les types de nœuds de calcul et leurs débits réseau mentionnés dans le texte ?"
  - "Comment l’ordonnanceur Slurm gère‑t‑il les tâches soumises par les utilisateurs ?"
  - "Quelle est la composition de la pile logicielle proposée aux utilisateurs ?"
  - "Quelle est la fonction du répertoire /scratch et comment les données inactives y sont‑elles gérées ?"
  - "Comment les quotas sont‑ils attribués respectivement aux répertoires /scratch et /project ?"
  - "Quel dispositif de sauvegarde quotidienne est prévu pour les espaces de projet ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

*   **Date de disponibilité** : 2025-06-09
*   **Nœud de connexion** : `killarney.alliancecan.ca`
*   **Accès Open OnDemand** : [https://ondemand.killarney.vectorinstitute.ai](https://ondemand.killarney.vectorinstitute.ai)
*   **Collection Globus** : En préparation
*   **Page d'état du système** : [https://status.alliancecan.ca/system/Killarney](https://status.alliancecan.ca/system/Killarney)

**Killarney** est une grappe qui répond aux besoins de la communauté scientifique canadienne en intelligence artificielle. Elle est située à [l'Université de Toronto](https://www.utoronto.ca/) et gérée par [l'Institut Vecteur](https://vectorinstitute.ai/) et [SciNet](https://www.scinethpc.ca/). Son nom rappelle [le parc provincial Killarney](https://www.ontarioparks.ca/park/killarney/fr) qui se trouve près de la baie Georgienne, en Ontario.

Killarney fait partie de l'ECPIA, l'environnement de calcul pancanadien pour l'intelligence artificielle.

## Particularités

Killarney est présentement disponible pour les chercheuses principales et chercheurs principaux titulaires d'une chaire en intelligence artificielle (IACC) et affiliés à Vector, ainsi que celles et ceux qui sont dans un programme d'IA d'une université canadienne ou qui utilisent l'IA dans leurs travaux de recherche.

!!! note
    Les systèmes de fichiers distants de Killarney (`/home`, `/scratch`, etc.) sont montés via NFS v3, qui ne prend pas en charge les listes de contrôle d'accès (ACL); par conséquent, les commandes telles que `setfacl` ne sont pas prises en charge. Si vous devez partager des données avec des personnes qui ne font pas partie de votre groupe, veuillez envoyer un courriel à [ops-help@vectorinstitute.ai](mailto:ops-help@vectorinstitute.ai) pour demander la création d'un répertoire partagé.

Les chercheuses principales et chercheurs principaux doivent obtenir de la part de leur établissement un RAP (*Resource Allocation Project*) de type AIP (*Artificial Intelligence Project*) ou [demander l'accès à l'Environnement informatique pancanadien de l’IA (EIPIA)](https://ccdb.alliancecan.ca/paice/general_access_to_paice_systems).

!!! important
    Dans le cadre de ses mesures de cybersécurité, **Vector applique le géoblocage** sur Killarney afin d'assurer l'intégrité et la sécurité. Vector restreint l'accès aux pays identifiés dans [l'Évaluation des cybermenaces nationales 2025-2026](https://www.cyber.gc.ca/fr/orientation/evaluation-cybermenaces-nationales-2025-2026) publié par le gouvernement du Canada.

## Matériel

| Performance | Nœuds | Modèle | CPU | Cœurs | Mémoire système | Stockage | GPU par nœud | Total de GPU |
| :---------- | :---- | :----- | :-- | :---- | :-------------- | :------- | :----------- | :----------- |
| Calcul standard | 168 | Dell 750xa | 2 x Intel Xeon Gold 6338 | 64 | 512 GB | 350 GB SSD | 4 x NVIDIA L40S 48GB | 672 |
| Calcul de performance | 10 | Dell XE9680 | 2 x Intel Xeon Gold 6442Y | 48 | 2048 GB | 800 GB NVMe | 8 x NVIDIA H100 SXM 80GB | 80 |

## Stockage

Le système de stockage est une plateforme NVME VastData avec une capacité utilisable de 1.7 Po.

| Répertoire | Description |
| :--------- | :---------- |
| **`/home`** |
    *   Emplacement des répertoires /home
    *   [Quota fixe](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) pour chaque répertoire
    *   Les demandes pour plus d'espace sont dirigées vers `/project`
    *   Sauvegarde quotidienne |
| **`/scratch`** |
    *   Conçu pour le stockage actif ou temporaire
    *   [Grand quota fixe](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) par utilisateur
    *   Les données inactives sont [purgées](../storage-and-data/scratch_purging_policy.md) |
| **`/project`** |
    *   [Grand quota ajustable](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) par projet
    *   Sauvegarde quotidienne |

## Réseautique

*   Nœuds de calcul standard : Infiniband HDR100, débit de 100 Gbit/s
*   Nœuds de calcul de performance : 2 x HDR 200, débit agrégé de 400 Gbit/s

## Ordonnancement

L'ordonnanceur Slurm exécute les tâches soumises par les utilisateurs. Les commandes Slurm de base sont semblables à celles pour les autres systèmes nationaux.

## Logiciels

*   Pile logicielle de modules.
*   Pile logicielle standard de l'Alliance et logiciels particuliers à chaque grappe.