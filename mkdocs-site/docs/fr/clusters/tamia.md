---
title: "TamIA/fr"
slug: "tamia"
lang: "fr"

source_wiki_title: "TamIA/fr"
source_hash: "23722f352a4254ea9bd4437505b504c1"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:42:08.371831+00:00"

tags:
  []

keywords:
  - "PROJECT)"
  - "GPU H200"
  - "suivi des tâches"
  - "Point de chute Globus"
  - "SCRATCH"
  - "tamIA"
  - "environnement de calcul pancanadien de l’IA (ECPIA)"
  - "Slurm"
  - "InfiniBand"
  - "adresse de connexion"
  - "GPU h100 et h200"
  - "politique d'absence d'accès internet"
  - "Nœud de copie"
  - "rsync"
  - "Nvidia ConnectX‑7"
  - "systèmes de fichiers Lustre (HOME"
  - "sauvegarde automatique"

questions:
  - "Quelles sont les étapes à suivre et les restrictions géographiques pour activer un accès au cluster tamIA ?"
  - "Quelles sont les limites imposées aux tâches (durée minimale et maximale, nombre maximal, utilisation obligatoire des GPUs) ainsi que les interdictions d’outils comme crontab et VSCode sur les nœuds frontaux ?"
  - "Comment les trois systèmes de fichiers (HOME, SCRATCH, PROJECT) diffèrent-ils en termes de capacité, de quotas, de sauvegarde et de politique de purge, et quel espace choisir selon ses besoins de stockage ?"
  - "Quelle architecture réseau (InfiniBand + NDR) relie les nœuds de la grappe et quelles sont ses spécifications principales (topologie, bande passante, non‑bloquant) ?"
  - "Quels sont les différents types de nœuds proposés (CPU, mémoire, stockage, GPU) et quelles configurations de GPU (H100 vs H200) sont disponibles ?"
  - "Comment soumettre une tâche GPU avec Slurm et suivre son exécution en temps réel via le portail tamIA ?"
  - "Quelle est la fréquence de la sauvegarde automatique mentionnée dans le texte ?"
  - "Quelle adresse doit-on utiliser pour les transferts de données via Globus ?"
  - "Quelle adresse doit-on employer pour les outils de transfert comme rsync ou scp ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Disponibilité : **31 mars 2025**
| Nœud de connexion : **tamia.alliancecan.ca**
| [Nœud d'automatisation](../getting-started/automation_in_the_context_of_multifactor_authentication.md) : robot.tamia.ecpia.ca
| Collection Globus : [Serveur Globus v5 de TamIA](https://app.globus.org/file-manager?origin_id=72c3bca0-9281-4742-b066-333ba0fdef72)
| Nœud de copie (rsync, scp, sftp,...) : **tamia.alliancecan.ca**
| Portail : <https://portail.tamia.ecpia.ca/>

tamIA est une grappe dédiée aux besoins de la communauté scientifique canadienne en matière d'intelligence artificielle. tamIA est située à [l'Université Laval](http://www.ulaval.ca/) et est cogérée avec [Mila](https://mila.quebec/) et [Calcul Québec](https://calculquebec.ca/). Son nom rappelle le [tamia](https://fr.wikipedia.org/wiki/Tamia), un mammifère rongeur présent en Amérique du Nord.

Cette grappe fait partie de [l'environnement de calcul pancanadien de l’IA (ECPIA)](https://www.alliancecan.ca/fr/nos-services/calcul-informatique-de-pointe/environnement-de-calcul-pan-canadien-pour-lintelligence-artificielle-ecpia).

## Particularités

!!! note "Politique d'accès internet"
    Notre politique veut que les nœuds de calcul de tamIA n'aient pas accès à l'internet. Pour y faire exception, veuillez joindre le [soutien technique](../support/technical_support.md) en expliquant ce dont vous avez besoin et pourquoi.

!!! warning "Restrictions sur les nœuds de connexion"
    *   L'outil `crontab` n'est pas offert.
    *   L'environnement de développement intégré [VSCode](https://code.visualstudio.com/) est **interdit** sur les nœuds **frontaux** (ou *nœuds de connexion*) en raison de sa lourde charge. Il est encore autorisé sur les nœuds de calcul.

!!! note "Limites des tâches"
    *   Chaque tâche devrait être d'une durée d’au moins une heure (au moins cinq minutes pour les tâches de test).
    *   Vous ne pouvez pas avoir plus de 1000 tâches (en exécution et en attente) à la fois.
    *   La durée maximale d'une tâche est d'une journée (24 heures).
    *   Chaque tâche doit utiliser tous les GPUs des serveurs alloués, soit 4 pour les H100 et 8 pour les H200.

## Accès

Pour activer votre accès, la procédure est décrite à la page [EIPIA : Accès aux grappes d'IA](../general/accessing_the_paice_clusters.md).

La grappe de calcul est accessible uniquement à partir du Canada.

## Stockage

| Espace de stockage | Description |
| :----------------- | :---------- |
| **HOME** <br> Système de fichiers Lustre | * Cet espace est petit et ne peut pas être agrandi : vous devrez utiliser votre espace `PROJECT` pour les grands besoins en stockage.<br> * Petits [quotas](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) fixes par utilisateur.<br> * Il n'y a actuellement aucune sauvegarde automatique. (Planifié pour le printemps 2026) |
| **SCRATCH** <br> Système de fichiers Lustre | * Grand espace pour stocker les fichiers temporaires pendant les calculs.<br> * Pas de système de sauvegarde automatique.<br> * Grands [quotas](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) fixes par utilisateur.<br> * Il y a une [purge automatique](../storage-and-data/scratch_purging_policy.md) des vieux fichiers dans cet espace. |
| **PROJECT** <br> Système de fichiers Lustre | * Cet espace est conçu pour le partage de données entre membres d'un groupe et pour le stockage de beaucoup de données.<br> * Grands [quotas](../storage-and-data/storage_and_file_management.md#quotas-et-politiques) ajustables par projet.<br> * Il y a une sauvegarde automatique une fois par jour. |

Au tout début de la présente page, un tableau indique plusieurs adresses de connexion. Pour les transferts de données par [Globus](../getting-started/globus.md), il faut utiliser le **Point de chute Globus**. Par contre, pour les outils comme [rsync](../getting-started/transferring_data.md#rsync) et [scp](../getting-started/transferring_data.md#scp), il faut utiliser l'adresse du **Nœud de copie**.

## Réseautique haute performance

Le réseau [InfiniBand](https://fr.wikipedia.org/wiki/Bus_InfiniBand) [NDR de Nvidia](https://www.nvidia.com/en-us/networking/quantum2/) relie tous les nœuds de la grappe. Chaque GPU est connecté à un port NDR200 via une carte Nvidia ConnectX-7. Chaque serveur a donc 4 ou 8 ports NDR200 de connectés sur la fabrique Infiniband.

Le réseau Infiniband est non bloquant pour les serveurs de calculs et est composé de 2 étages de commutateurs disposés dans une topologie "fat-tree". Le stockage et les nœuds de calcul sont reliés via 4 ou 8 connexions à 400Gb/s au cœur du réseau.

## Caractéristiques des nœuds

| Nœuds | Cœurs | Mémoire disponible | CPU | Stockage | GPU |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 12 | 64 | 1024GB | 2 x [Intel Xeon Gold 6448Y 2,1 GHz, 32C](https://www.intel.com/content/www/us/en/products/sku/232384/intel-xeon-gold-6448y-processor-60m-cache-2-10-ghz/specifications.html) | 1 x SSD de 7.68TB | 8 x [NVIDIA HGX H200](https://www.nvidia.com/en-us/data-center/h200/) SXM 141GB HBM3 700W, connectés via NVLink |
| 53 | 48 | 512GB | 2 x [Intel Xeon Gold 6442Y 2,6 GHz, 24C](https://www.intel.com/content/www/us/en/products/sku/232380/intel-xeon-gold-6442y-processor-60m-cache-2-60-ghz/specifications.html) | 1 x SSD de 7.68TB | 4 x [NVIDIA HGX H100](https://www.nvidia.com/en-us/data-center/h100/) SXM 80GB HBM3 700W, connectés via NVLink |
| 8 | 64 | 512GB | 2 x [Intel Xeon Gold 6438M 2.2G, 32C/64T](https://www.intel.com/content/www/us/en/products/sku/232398/intel-xeon-gold-6438m-processor-60m-cache-2-20-ghz/specifications.html) | 1 x SSD de 7.68TB | Aucun |

### Environnements logiciels disponibles

[L'environnement logiciel standard `StdEnv/2023`](../programming/standard_software_environments.md) est l'environnement par défaut sur tamIA.

### Tâches GPU

Les tâches sont assignées sur les nœuds complets. Utilisez une des options Slurm suivantes :

Pour une tâche sur un nœud avec GPU H100 :

```bash
--gpus=h100:4
```

Pour une tâche sur un nœud avec GPU H200 :

```bash
--gpus=h200:8
```

Pour les tâches avec plusieurs nœuds, utiliser `--gpus-per-nodes=h100:4` ou `--gpus-per-nodes=h200:8`.

## Suivi de vos tâches

Depuis le [portail](https://portail.tamia.ecpia.ca/), vous pourrez suivre vos tâches de calcul GPU comme CPU **en temps réel** ou celles passées afin de maximiser l'utilisation des ressources et diminuer vos temps d'attente dans la file.

Vous pourrez notamment visualiser pour une tâche :
*   l'utilisation des cœurs de calcul;
*   la mémoire utilisée;
*   l'utilisation de GPU.

!!! tip "Optimisation de l'utilisation des ressources"
    Il est important d'utiliser les ressources allouées et de rectifier vos demandes lorsque les ressources de calcul sont peu ou pas utilisées. Par exemple, si vous demandez quatre cœurs (CPU) mais n'en utilisez qu'un seul, vous devez ajuster votre fichier de soumission en conséquence.