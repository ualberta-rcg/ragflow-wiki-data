---
title: "Trillium/fr"
slug: "trillium"
lang: "fr"

source_wiki_title: "Trillium/fr"
source_hash: "7305cb9d3d835be9afc9e3cdffc247fc"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:43:42.654978+00:00"

tags:
  []

keywords:
  - "RStudio"
  - "système de fichiers VAST haute performance"
  - "excédent de chaleur réutilisé"
  - "Open OnDemand avec JupyterLab"
  - "PUE sous 1.03"
  - "capacité effective de 29Po"
  - "grappe Trillium"
  - "GPU multi‑instances (MIG)"
  - "Trillium"
  - "VS Code"
  - "refroidisseurs à sec"
  - "nœuds entiers"
  - "10 millions d'IOPS en lecture"
  - "refroidissement eau 35‑40 °C PUE < 1.03"
  - "nœuds GPU NVidia H100/H200 SXM"
  - "circuit fermé"
  - "sous-grappe de CPU"
  - "Open OnDemand"
  - "authentification multifacteur et clés SSH"
  - "réseau Infiniband Nvidia NDR 400 Gbit/s"
  - "ordonnancement"
  - "JupyterLab"
  - "efficacité énergétique"
  - "sous-grappe de GPU"
  - "stockage parallèle 29 pétaoctets"

questions:
  - "Quels types de nœuds (CPU et GPU) sont proposés sur la grappe Trillium et quelles sont leurs spécifications principales (nombre de cœurs, mémoire, processeurs et cartes graphiques) ?"
  - "Comment le système de refroidissement à eau de 35‑40 °C assure‑t‑il une efficacité énergétique élevée (PUE < 1,03) et la réutilisation de la chaleur excédentaire ?"
  - "Quels services de stockage et d’accès aux données (stockage parallèle, collections Globus, nœuds de copie, Open OnDemand) sont disponibles pour les utilisateurs de Trillium ?"
  - "Quels sont les capacités, la bande passante et les performances (IOPS) du système de fichiers VAST utilisé sur Trillium ?"
  - "Comment les sauvegardes et l’archivage sont‑ils gérés sur Trillium, notamment en termes de capacité, de redondance et de logiciel utilisé ?"
  - "Quelles sont les règles d’accès, les quotas et les méthodes d’utilisation des différents espaces de stockage utilisateur (/home, /project, /scratch, /nearline) ainsi que les exigences d’authentification pour se connecter au système ?"
  - "Quel est l’indicateur d’efficacité énergétique (PUE) atteint avec de l’eau à 35‑40 °C ?"
  - "Comment les refroidisseurs à sec en circuit fermé fonctionnent‑ils sans tours d’évaporation ni consommation d’eau supplémentaire ?"
  - "De quelle façon l’excédent de chaleur est‑il réutilisé pour le chauffage des installations voisines afin de réduire l’empreinte écologique ?"
  - "Quels types d’applications peuvent être lancées via Open OnDemand sur Trillium ?"
  - "En quoi Open OnDemand remplace-t-il JupyterHub dans la configuration de Trillium ?"
  - "Comment Open OnDemand permet‑il de soumettre des tâches à l’ordonnanceur ?"
  - "Comment les ressources de la sous‑grappe CPU sont‑elles allouées sur le système ?"
  - "Quelles sont les modalités d’allocation des ressources GPU et pourquoi les instances MIG ne sont‑pas disponibles ?"
  - "Où peut‑on trouver des informations complémentaires sur l’ordonnancement et quels outils d’assistance sont proposés ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Caractéristique | Détails |
| :-------------- | :------ |
| Disponibilité   | 7 août 2025 |
| Nœuds de connexion | * sous-grappe de CPU, **trillium.alliancecan.ca**<br>* sous-grappe de GPU, **trillium-gpu.alliancecan.ca** |
| Collections Globus | [alliancecan#trillium](https://app.globus.org/file-manager?origin_id=ad462f99-8436-42b4-adc6-3644e36c1b67) (système de fichiers)<br>[alliancecan#hpss](https://app.globus.org/file-manager?origin_id=c55ce750-19d6-4a42-9c30-6a58f06bec7a) (archive/nearline) |
| Nœuds de copie (rsync, scp, sftp,...) | **tri-dm{1,2,3,4}.scinet.utoronto.ca** |
| Nœuds d'automatisation | * sous-grappe de CPU, **robot{1,2,3,4}.scinet.utoronto.ca**<br>* sous-grappe de GPU, **trig-robot1.scinet.utoronto.ca** |
| Open OnDemand | [ondemand.scinet.utoronto.ca](https://ondemand.scinet.utoronto.ca) (inclut JupyterLab) |
| Portail | [my.scinet.utoronto.ca](https://my.scinet.utoronto.ca) |

La grappe Trillium est conçue pour prendre en charge des tâches massivement parallèles. Construite par Lenovo Canada, elle est hébergée par SciNet à l'Université de Toronto.

L'utilisation de Trillium est semblable à celle des autres grappes nationales avec cependant certaines particularités. Pour les détails, voir [Trillium : Guide de démarrage](trillium_quickstart.md).

Si vous aviez accès à Niagara, nous vous encourageons fortement à prendre connaissance de la page [Transition de Niagara vers Trillium](transition_from_niagara_to_trillium.md).

# Stockage
Stockage parallèle : 29 pétaoctets, SSD NVMe de VAST Data.

# Réseau haute performance
*   Réseautique Infiniband Nvidia NDR
    *   400 Gbit/s pour les nœuds CPU
    *   800 Gbit/s pour les nœuds GPU
    *   réseau entièrement non bloquant; les nœuds peuvent communiquer entre eux simultanément sur toute la bande passante

# Caractéristiques des nœuds
| Nœud de connexion | Nœuds | Cœurs | Mémoire disponible | CPU | GPU |
| :---------------- | :---- | :---- | :----------------- | :-- | :-- |
| trillium-**gpu**.alliancecan.ca | 1224 | 192 | 749G ou 767000M | 2 x AMD EPYC 9655 (Zen 5) @ 2.6 GHz, cache L3 de 384Mo | |
| trillium-**gpu**.alliancecan.ca | 63 | 96 | 749G ou 767000M | 1 x AMD EPYC 9654 (Zen 4) @ 2.4 GHz, cache L3 de 384Mo | 4 x NVidia H100 SXM (80Go de mémoire), connexion via NVLink |
| trillium-**gpu**.alliancecan.ca | 1 | 96 | 1498G ou 1534M | 2 x AMD EPYC 9455 (Zen 5) @ 3.15 GHz, 256MB cache L3 | 4 x NVidia H200 SXM (141GB memory), connected via NVLink |
| | 52 | 96 | 2000G ou 2048000M | 2 x Intel 8558P @ 2.7 GHz, 260MB cache L3 | 8 x NVidia B200 SXM (180 GB memory), connected via NVLink |

# Données techniques

## Refroidissement et efficacité énergétique

Le refroidissement se fait par une eau de 35 à 40 °C, ce qui a les effets suivants :

*   indicateur d'efficacité énergétique (PUE) sous 1.03;
*   refroidisseurs à sec en circuit fermé, sans tours d'évaporation et consommation de nouvelle eau;
*   excédent de chaleur réutilisé pour le chauffage d'installations voisines afin de minimiser l'empreinte écologique.

## Système de stockage

Le système de fichiers VAST haute performance est composé d'un ensemble de stockage unifié de 29Po soutenu par NVMe avec les caractéristiques suivantes :

*   capacité effective de 29Po (dédupliquée via VAST);
*   capacité de mémoire flash brute de 16.7PB;
*   bande passante de 714Go/s en lecture et de 275Go/s en écriture;
*   10 millions d'IOPS en lecture et 2 millions d'IOPS en écriture;
*   protocoles d'accès POSIX et S3 avec un espace de noms unifié;
*   48 CBoxes et 14 DBoxes pour les services de données.

## Sauvegarde et archivage

L'archivage sur ruban /nearline HPSS dispose de 114Po additionnels.

*   Archivage en deux copies dans des bibliothèques géographiquement distinctes;
*   utilisé à des fins de sauvegarde et d'archivage;
*   sauvegardes gérées par le logiciel Atempo.

# Particularités

Il ne faut pas présumer que Trillium fonctionne comme les autres grappes. Bien que la conformité soit élevée, il y a certaines différences en matière de conception et de politiques parce que Trillium a été conçue pour le calcul à grande échelle.

La description donnée ici n'est pas complète; pour les détails, voir [Trillium : Guide de démarrage](trillium_quickstart.md).

## Se connecter

*   Il n'est pas possible de se connecter avec un mot de passe; vous devez utiliser [des clés SSH](../getting-started/ssh_keys.md) et [l'authentification multifacteur](../getting-started/multifactor_authentication.md).
*   Les sous-grappes de CPU et de GPU n'ont pas les mêmes nœuds de connexion ni les mêmes nœuds d'automatisation.

## Accès à l'internet
*   Il n'est pas possible de se connecter à l'internet à partir d'un nœud de calcul.
*   Cependant, les applications interactives OnDemand ont accès à l'internet.

## Espace /home

*   Votre répertoire `$HOME` peut contenir jusqu'à 100Go ou 1 million de fichiers.
*   Les tâches de calcul ne peuvent pas écrire dans `$HOME`.
*   Cependant, les applications interactives OnDemand peuvent écrire dans `HOME`.

## Espace /project

*   Les liens vers vos espaces /project se trouvent dans le répertoire `$HOME/links`.
*   Par défaut, votre compte fournit un espace /project de 1To pour votre groupe.
*   Il n'est pas possible d'obtenir plus d'espace /project via le service d'accès rapide.
*   les tâches de calcul ne peuvent pas écrire dans `$PROJECT`

## Espace /scratch

*   Le quota est de 25To pour chaque utilisateur; cependant, vous devriez supprimer les données non utilisées.
*   Aucune procédure de purge n'est établie; cependant, une politique de purge pourrait éventuellement être adoptée.

## Espace /nearline

*   Sur Trillium, le stockage /nearline n'est pas monté sur les nœuds; pour y accéder, il faut soumettre une tâche sur la partition Slurm [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) ou encore via [Globus](../getting-started/globus.md).

## Espace disque local

*   Les nœuds de Trillium n'offrent pas de stockage local.
*   Dans certains cas vous pouvez utiliser le disque RAM; pour ce faire, la variable d'environnement `$SLURM_TMPDIR` pointe sur un répertoire du disque RAM.

## Accès via Open OnDemand (OOD)

En remplacement de JupyterHub, Trillium est configurée avec [OpenOnDemand](../interactive/trillium_open_ondemand_quickstart.md) qui prend en charge plusieurs applications utilisées dans votre navigateur, par exemple JupyterLab, VS Code, RStudio, MATLAB, ParaView et le débogueur DDT. Open OnDemand fournit aussi un terminal et peut être utilisé pour soumettre des tâches à l’ordonnanceur.

## Ordonnancement

*   Les ressources de la sous-grappe de CPU sont allouées par nœuds entiers de 192 cœurs.
*   Les ressources de la sous-grappe de GPU sont allouées par nœuds entiers ou par GPU entiers; les GPU multi-instances (MIG) ne sont pas possibles.

Pour plus d'information sur l'ordonnancement, voir [Trillium : Guide de démarrage](trillium_quickstart.md).

# Références

Vous pouvez aussi consulter l'agent conversationnel [SciNet Chatbot](../software/ai-ml/scinet_chatbot.md) qui peut faire des recherches dans vos informations et dans les wikis de documentation de SciNet et de l'Alliance. SciNet Chatbox est offert en lecture seule. Ce n'est pas un outil pour soumettre ou modifier des tâches.