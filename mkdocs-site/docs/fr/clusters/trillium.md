---
title: "Trillium/fr"
slug: "trillium"
lang: "fr"

source_wiki_title: "Trillium/fr"
source_hash: "54b2a9b8983d500feec537294cbdbf03"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:05:46.875020+00:00"

tags:
  []

keywords:
  - "sous-grappe de CPU"
  - "Globus"
  - "réseau Infiniband Nvidia NDR 400 Gbit/s"
  - "indicateur d'efficacité énergétique (PUE) sous 1.03"
  - "JupyterLab"
  - "refroidisseurs à sec en circuit fermé"
  - "Open OnDemand"
  - "PUE < 1.03"
  - "HPSS"
  - "$SLURM_TMPDIR"
  - "espace disque local"
  - "partition Slurm"
  - "GPU Nvidia H100/H200"
  - "sous-grappe de GPU"
  - "stockage parallèle 29 pétaoctets"
  - "refroidissement eau 35‑40 °C"
  - "capacité effective de 29Po"
  - "ordonnancement"
  - "excédent de chaleur réutilisé"
  - "système de fichiers VAST"
  - "quota /home 100 Go"
  - "authentification multifacteur"
  - "grappe Trillium"
  - "empreinte écologique"
  - "eau de 35 à 40°C"
  - "quota /scratch 25 To"

questions:
  - "Quelles sont les caractéristiques techniques des nœuds GPU du cluster Trillium, notamment le processeur, la mémoire et les cartes graphiques ?"
  - "Comment le système de refroidissement du cluster Trillium fonctionne-t‑il et quels indicateurs d’efficacité énergétique (PUE) il atteint ?"
  - "Quels services d’accès à distance (Open OnDemand, portails, nœuds de copie, etc.) sont mis à disposition des utilisateurs du cluster Trillium ?"
  - "Quels sont les capacités et performances du système de fichiers VAST utilisé sur Trillium (capacité, bande passante, IOPS, protocoles) ?"
  - "Comment les espaces de stockage (/home, /project, /scratch, /nearline) sont-ils configurés en termes de quotas et de possibilités d’écriture pour les tâches de calcul et les applications interactives ?"
  - "Quelles sont les exigences d’authentification pour se connecter à Trillium et quelles restrictions s’appliquent concernant l’accès à Internet depuis les nœuds de calcul ?"
  - "Quel est le rôle de la température de l'eau (35 à 40 °C) dans le fonctionnement du système décrit ?"
  - "Comment le dispositif maintient‑il un indicateur d’efficacité énergétique (PUE) inférieur à 1,03 ?"
  - "De quelle manière l’excédent de chaleur est‑il réutilisé pour le chauffage d’installations voisines afin de réduire l’empreinte écologique ?"
  - "Comment soumettre une tâche pour accéder à la partition Slurm HPSS ou via Globus ?"
  - "Quel type de stockage local est disponible sur les nœuds de Trillium ?"
  - "Comment utiliser le disque RAM en se référant à la variable d’environnement $SLURM_TMPDIR ?"
  - "Comment Open OnDemand remplace-t-il JupyterHub et quelles applications interactives sont disponibles via cette interface ?"
  - "De quelle manière les ressources du sous‑grappe CPU sont‑elles allouées lors de l’ordonnancement des tâches ?"
  - "Quelles sont les règles d’allocation des ressources GPU, et pourquoi les instances multi‑GPU (MIG) ne sont‑pas prises en charge ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

**Disponibilité** : 7 août 2025

**Nœuds de connexion**
*   Sous-grappe de CPU : `trillium.alliancecan.ca`
*   Sous-grappe de GPU : `trillium-gpu.alliancecan.ca`

**Collections Globus**
*   Système de fichiers : [alliancecan#trillium](https://app.globus.org/file-manager?origin_id=ad462f99-8436-42b4-adc6-3644e36c1b67)
*   Archive/Nearline : [alliancecan#hpss](https://app.globus.org/file-manager?origin_id=c55ce750-19d6-4a42-9c30-6a58f06bec7a)

**Nœuds de copie** (rsync, scp, sftp,...) : `tri-dm{1,2,3,4}.scinet.utoronto.ca`

**Nœuds d'automatisation**
*   Sous-grappe de CPU : `robot{1,2,3,4}.scinet.utoronto.ca`
*   Sous-grappe de GPU : `trig-robot1.scinet.utoronto.ca`

**Open OnDemand** : [ondemand.scinet.utoronto.ca](https://ondemand.scinet.utoronto.ca) (inclut JupyterLab)

**Portail** : [my.scinet.utoronto.ca](https://my.scinet.utoronto.ca)

La grappe Trillium est conçue pour prendre en charge des tâches massivement parallèles. Construite par Lenovo Canada, elle est hébergée par SciNet à l'Université de Toronto.

L'utilisation de Trillium est semblable à celle des autres grappes nationales, avec cependant certaines particularités. Pour les détails, voir [Trillium : Guide de démarrage](trillium_quickstart.md).

Si vous aviez accès à Niagara, nous vous encourageons fortement à prendre connaissance de la page [Transition de Niagara vers Trillium](transition_from_niagara_to_trillium.md).

## Stockage
Stockage parallèle : 29 pétaoctets, SSD NVMe de VAST Data.

## Réseau haute performance
*   Réseautique Infiniband Nvidia NDR
    *   400 Gbit/s pour les nœuds CPU
    *   800 Gbit/s pour les nœuds GPU
    *   Réseau entièrement non bloquant; les nœuds peuvent communiquer entre eux simultanément sur toute la bande passante

## Caractéristiques des nœuds

| Nœud de connexion                 | Nœuds | Cœurs | Mémoire disponible      | CPU                                                           | GPU                                                           |
| :-------------------------------- | :---- | :---- | :---------------------- | :------------------------------------------------------------ | :------------------------------------------------------------ |
| trillium-**gpu**.alliancecan.ca | 1224  | 192   | 749 Go ou 767000 Mo     | 2 x AMD EPYC 9655 (Zen 5) @ 2,6 GHz, cache L3 de 384 Mo       |                                                               |
| trillium-**gpu**.alliancecan.ca | 63    | 96    | 749 Go ou 767000 Mo     | 1 x AMD EPYC 9654 (Zen 4) @ 2,4 GHz, cache L3 de 384 Mo       | 4 x NVidia H100 SXM (80 Go de mémoire), connexion via NVLink  |
| trillium-**gpu**.alliancecan.ca | 1     | 96    | 1498 Go ou 1534 Mo      | 2 x AMD EPYC 9455 (Zen 5) @ 3,15 GHz, 256 Mo de cache L3      | 4 x NVidia H200 SXM (141 Go de mémoire), connexion via NVLink |
| trillium-**gpu**.alliancecan.ca | 52    | 96    | 2000 Go ou 2048000 Mo   | 2 x Intel 8558P @ 2,7 GHz, 260 Mo de cache L3                 | 8 x NVidia B200 SXM (180 Go de mémoire), connexion via NVLink |

## Données techniques

### Refroidissement et efficacité énergétique

Le refroidissement se fait par une eau de 35 à 40 °C, ce qui a les effets suivants :

*   Indicateur d'efficacité énergétique (PUE) sous 1,03;
*   Refroidisseurs à sec en circuit fermé, sans tours d'évaporation et consommation de nouvelle eau;
*   Excédent de chaleur réutilisé pour le chauffage d'installations voisines afin de minimiser l'empreinte écologique.

### Système de stockage

Le système de fichiers VAST haute performance est composé d'un ensemble de stockage unifié de 29 Po soutenu par NVMe avec les caractéristiques suivantes :

*   Capacité effective de 29 Po (dédupliquée via VAST);
*   Capacité de mémoire flash brute de 16,7 Po;
*   Bande passante de 714 Go/s en lecture et de 275 Go/s en écriture;
*   10 millions d'IOPS en lecture et 2 millions d'IOPS en écriture;
*   Protocoles d'accès POSIX et S3 avec un espace de noms unifié;
*   48 CBoxes et 14 DBoxes pour les services de données.

### Sauvegarde et archivage

L'archivage sur ruban /nearline HPSS dispose de 114 Po additionnels.

*   Archivage en deux copies dans des bibliothèques géographiquement distinctes;
*   Utilisé à des fins de sauvegarde et d'archivage;
*   Sauvegardes gérées par le logiciel Atempo.

## Particularités

Il ne faut pas présumer que Trillium fonctionne comme les autres grappes. Bien que la conformité soit élevée, il y a certaines différences en matière de conception et de politiques parce que Trillium a été conçue pour le calcul à grande échelle.

La description donnée ici n'est pas complète; pour les détails, voir [Trillium : Guide de démarrage](trillium_quickstart.md).

!!! note "Assistant virtuel SciNet pour l'aide"
    Pour des questions rapides concernant vos tâches Trillium, quotas, stockage, logiciels ou documentation, l'Assistant virtuel SciNet peut consulter vos propres dossiers et rechercher dans la documentation de SciNet et de l'Alliance. Il est en lecture seule : il ne peut pas soumettre ou modifier des tâches.

### Se connecter

*   Il n'est pas possible de se connecter avec un mot de passe; vous devez utiliser [des clés SSH](../getting-started/ssh_keys.md) et [l'authentification multifacteur](../getting-started/multifactor_authentication.md).
*   Les sous-grappes de CPU et de GPU n'ont pas les mêmes nœuds de connexion ni les mêmes nœuds d'automatisation.

### Accès à l'internet
*   Il n'est pas possible de se connecter à l'internet à partir d'un nœud de calcul.
*   Cependant, les applications interactives OnDemand ont accès à l'internet.

### Espace /home

*   Votre répertoire `$HOME` peut contenir jusqu'à 100 Go ou 1 million de fichiers.
*   Les tâches de calcul ne peuvent pas écrire dans `$HOME`.
*   Cependant, les applications interactives OnDemand peuvent écrire dans `$HOME`.

### Espace /project

*   Les liens vers vos espaces `/project` se trouvent dans le répertoire `$HOME/links`.
*   Par défaut, votre compte fournit un espace `/project` de 1 To pour votre groupe.
*   Il n'est pas possible d'obtenir plus d'espace `/project` via le service d'accès rapide.
*   Les tâches de calcul ne peuvent pas écrire dans `$PROJECT`.

### Espace /scratch

*   Le quota est de 25 To pour chaque utilisateur; cependant, vous devriez supprimer les données non utilisées.
*   Aucune procédure de purge n'est établie; cependant, une politique de purge pourrait éventuellement être adoptée.

### Espace /nearline

*   Sur Trillium, le stockage `/nearline` n'est pas monté sur les nœuds; pour y accéder, il faut soumettre une tâche sur la partition Slurm [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) ou encore via [Globus](../getting-started/globus.md).

### Espace disque local

*   Les nœuds de Trillium n'offrent pas de stockage local.
*   Dans certains cas, vous pouvez utiliser le disque RAM; pour ce faire, la variable d'environnement `$SLURM_TMPDIR` pointe sur un répertoire du disque RAM.

### Accès via Open OnDemand (OOD)

*   En remplacement de JupyterHub, Trillium est configurée avec [OpenOnDemand](../interactive/trillium_open_ondemand_quickstart.md) qui prend en charge plusieurs applications utilisées dans votre navigateur, par exemple JupyterLab, VS Code, RStudio, MATLAB, ParaView et le débogueur DDT. Open OnDemand fournit aussi un terminal et peut être utilisé pour soumettre des tâches à l’ordonnanceur.

### Ordonnancement

*   Les ressources de la sous-grappe de CPU sont allouées par nœuds entiers de 192 cœurs.
*   Les ressources de la sous-grappe de GPU sont allouées par nœuds entiers ou par GPU entiers; les GPU multi-instances (MIG) ne sont pas possibles.

Pour plus d'information sur l'ordonnancement, voir [Trillium : Guide de démarrage](trillium_quickstart.md).