---
title: "Trillium/fr"
slug: "trillium"
lang: "fr"

source_wiki_title: "Trillium/fr"
source_hash: "d94f7fb5c454c33ed75e0abc94db0c32"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:34:58.251536+00:00"

tags:
  []

keywords:
  - "espace /project 1 To"
  - "circuit fermé"
  - "ressources de la sous-grappe de CPU"
  - "Trillium"
  - "VS Code"
  - "capacité 29 Po"
  - "sous-grappe de GPU"
  - "refroidisseurs à sec"
  - "nœuds entiers de 192 cœurs"
  - "Nœuds GPU Nvidia H100/H200 avec NVLink"
  - "accès Open OnDemand"
  - "Open OnDemand"
  - "Grappes Trillium"
  - "JupyterLab"
  - "RStudio"
  - "système de stockage VAST"
  - "ordonnancement"
  - "10 millions d’IOPS"
  - "PUE sous 1.03"
  - "Réseau InfiniBand Nvidia NDR 400 Gbit/s/800 Gbit/s"
  - "efficacité énergétique"
  - "Stockage parallèle 29 pétaoctets"
  - "excédent de chaleur réutilisé"
  - "Refroidissement eau 35‑40 °C (PUE < 1.03)"
  - "SciNet Chatbot"

questions:
  - "Quels sont les spécifications détaillées des nœuds CPU et GPU du cluster Trillium (nombre de cœurs, mémoire, processeurs et types de GPU) ?"
  - "Comment le système de refroidissement à eau du cluster Trillium assure‑il un indicateur PUE inférieur à 1,03 et la réutilisation de la chaleur excédentaire ?"
  - "Quels services d’accès (stockage parallèle, interfaces Open OnDemand, portails, nœuds de copie et d’automatisation) sont mis à disposition des utilisateurs du cluster ?"
  - "Quelles sont les caractéristiques principales du système de fichiers VAST (capacité, bande passante, IOPS, protocoles d’accès, etc.) ?"
  - "Comment la sauvegarde et l’archivage sont‑ils gérés sur Trillium, notamment l’utilisation du système HPSS et la politique de deux copies géographiquement distinctes ?"
  - "Quelles sont les exigences d’authentification et les restrictions d’accès (connexion sans mot de passe, impossibilité d’accès Internet depuis les nœuds de calcul, interdiction d’écriture dans $HOME et $PROJECT) pour les utilisateurs de Trillium ?"
  - "Quelle est la plage de température de l'eau mentionnée et quels avantages cette température apporte-t-elle au système ?"
  - "Comment le dispositif atteint‑il un indicateur d’efficacité énergétique (PUE) inférieur à 1,03 grâce aux refroidisseurs à sec en circuit fermé ?"
  - "De quelle manière l’excédent de chaleur est‑il réutilisé pour le chauffage d’installations voisines afin de réduire l’empreinte écologique ?"
  - "Quels environnements et outils (JupyterLab, VS Code, RStudio, MATLAB, ParaView, DDT) sont disponibles via Open OnDemand sur Trillium ?"
  - "En quoi Open OnDemand remplace-t-il JupyterHub dans la configuration de Trillium ?"
  - "Comment Open OnDemand permet‑il d’utiliser un terminal et de soumettre des tâches à l’ordonnanceur ?"
  - "Comment les ressources de la sous‑grappe de CPU sont‑elles allouées aux utilisateurs ?"
  - "Quelles sont les modalités d’allocation des ressources GPU et quelles restrictions s’appliquent aux instances MIG ?"
  - "Où les utilisateurs peuvent‑ils obtenir davantage d’informations ou de l’aide concernant l’ordonnancement sur SciNet ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

| Disponibilité | 7 août 2025 |
| --- | --- |
| Nœuds de connexion | * sous-grappe de CPU, **trillium.alliancecan.ca**<br>* sous-grappe de GPU, **trillium-gpu.alliancecan.ca** |
| Collections Globus | **[alliancecan#trillium](https://app.globus.org/file-manager?origin_id=ad462f99-8436-42b4-adc6-3644e36c1b67)** (système de fichiers)<br>**[alliancecan#hpss](https://app.globus.org/file-manager?origin_id=c55ce750-19d6-4a42-9c30-6a58f06bec7a)** (archive/nearline) |
| Nœuds de copie (rsync, scp, sftp,...) | **tri-dm{1,2,3,4}.scinet.utoronto.ca** |
| Nœuds d'automatisation | * sous-grappe de CPU, **robot{1,2,3,4}.scinet.utoronto.ca**<br>* sous-grappe de GPU, **trig-robot1.scinet.utoronto.ca** |
| Open OnDemand | [ondemand.scinet.utoronto.ca](https://ondemand.scinet.utoronto.ca) (inclut JupyterLab) |
| Portail | [my.scinet.utoronto.ca](https://my.scinet.utoronto.ca) |

La grappe Trillium est conçue pour prendre en charge des tâches massivement parallèles. Construite par Lenovo Canada, elle est hébergée par SciNet à l'Université de Toronto.

L'utilisation de Trillium est semblable à celle des autres grappes nationales avec cependant certaines particularités. Pour les détails, voir Trillium : Guide de démarrage.

Si vous aviez accès à Niagara, nous vous encourageons fortement à prendre connaissance de la page Transition de Niagara vers Trillium.

## Stockage

Stockage parallèle : 29 pétaoctets, SSD NVMe de VAST Data.

## Réseau haute performance

* Réseautique Infiniband Nvidia NDR
    * 400 Gbit/s pour les nœuds CPU
    * 800 Gbit/s pour les nœuds GPU
    * réseau entièrement non bloquant; les nœuds peuvent communiquer entre eux simultanément sur toute la bande passante

## Caractéristiques des nœuds

| Nœud de connexion | Nœuds | Cœurs | Mémoire disponible | Processeurs / GPU |
| --- | --- | --- | --- | --- |
| trillium-**gpu**.alliancecan.ca | 1224 | 192 | 749G ou 767000M | 2 x AMD EPYC 9655 (Zen 5) @ 2.6 GHz, cache L3 de 384Mo |
| trillium-**gpu**.alliancecan.ca | 63 | 96 | 749G ou 767000M | 1 x AMD EPYC 9654 (Zen 4) @ 2.4 GHz, cache L3 de 384Mo<br>4 x NVidia H100 SXM (80Go de mémoire), connexion via NVLink |
| trillium-**gpu**.alliancecan.ca | 1 | 96 | 1498G ou 1534M | 2 x AMD EPYC 9455 (Zen 5) @ 3.15 GHz, cache L3 de 256Mo<br>4 x NVidia H200 SXM (141Go de mémoire), connexion via NVLink |
| trillium-**gpu**.alliancecan.ca | 52 | 96 | 2000G ou 2048000M | 2 x Intel 8558P @ 2.7 GHz, cache L3 de 260Mo<br>8 x NVidia B200 SXM (180Go de mémoire), connexion via NVLink |

## Données techniques

### Refroidissement et efficacité énergétique

Le refroidissement se fait par une eau de 35 à 40 °C, ce qui a les effets suivants :

* indicateur d'efficacité énergétique (PUE) sous 1.03; 
* refroidisseurs à sec en circuit fermé, sans tours d'évaporation et consommation de nouvelle eau;
* excédent de chaleur réutilisé pour le chauffage d'installations voisines afin de minimiser l'empreinte écologique.

### Système de stockage

Le système de fichiers VAST haute performance est composé d'un ensemble de stockage unifié de 29Po soutenu par NVMe avec les caractéristiques suivantes : 

* capacité effective de 29Po (dédupliquée via VAST);
* capacité de mémoire flash brute de 16,7 Po;
* bande passante de 714 Go/s en lecture et de 275 Go/s en écriture;
* 10 millions d'IOPS en lecture et 2 millions d'IOPS en écriture;
* protocoles d'accès POSIX et S3 avec un espace de noms unifié;
* 48 CBoxes et 14 DBoxes pour les services de données.

### Sauvegarde et archivage

L'archivage sur ruban /nearline HPSS dispose de 114Po additionnels.

* Archivage en deux copies dans des bibliothèques géographiquement distinctes;
* utilisé à des fins de sauvegarde et de rétention.

## Particularités

Il ne faut pas présumer que Trillium fonctionne comme les autres grappes. Bien que la conformité soit élevée, il y a certaines différences en matière de conception et de politiques parce que Trillium a été conçue pour le calcul à grande échelle.

La description donnée ici n'est pas complète; pour les détails, voir Trillium : Guide de démarrage.

### Se connecter

* Il n'est pas possible de se connecter avec un mot de passe; vous devez utiliser des clés SSH et l'authentification multifacteur.
* Les sous-grappes de CPU et de GPU n'ont pas les mêmes nœuds de connexion ni les mêmes nœuds d'automatisation.

### Accès à l'internet

* Il n'est pas possible de se connecter à l'internet à partir d'un nœud de calcul.
* Cependant, les applications interactives OnDemand ont accès à l'internet.

### Espace /home

* Votre répertoire `$HOME` peut contenir jusqu'à 100Go ou 1 million de fichiers.
* Les tâches de calcul ne peuvent pas écrire dans `$HOME`.
* Cependant, les applications interactives OnDemand peuvent écrire dans `HOME`.

### Espace /project

* Les liens vers vos espaces /project se trouvent dans le répertoire `$HOME/links`.
* Par défaut, un groupe dispose d'un espace /project de 1To et de 2 000 000 fichiers. Cependant, un groupe auquel des ressources sont allouées via le concours pourrait disposer de plus d'espace et proportionnellement plus de fichiers.
* Il n'est pas possible d'obtenir plus d'espace /project via le service d'accès rapide.
* Les tâches de calcul ne peuvent pas écrire dans `$PROJECT`.

### Espace /scratch

* Le quota est de 25To et 10 000 000 fichiers pour chaque utilisateur; cependant, vous devriez supprimer les données non utilisées.
* Aucune procédure de purge n'est établie; cependant, une politique de purge pourrait éventuellement être adoptée.

### Espace /nearline

* Sur Trillium, le stockage /nearline n'est pas monté sur les nœuds; pour y accéder, il faut soumettre une tâche sur la partition Slurm [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) ou encore via Globus.

### Espace disque local

* Les nœuds de Trillium n'offrent pas de stockage local.
* Dans certains cas vous pouvez utiliser le disque RAM; pour ce faire, la variable d'environnement `$SLURM_TMPDIR` pointe sur un répertoire du disque RAM.

### Accès via Open OnDemand (OOD)

* En remplacement de JupyterHub, Trillium est configurée avec OpenOnDemand qui prend en charge plusieurs applications utilisées dans votre navigateur, par exemple JupyterLab, VS Code, RStudio, MATLAB, ParaView et le débogueur DDT. Open OnDemand fournit aussi un terminal et peut être utilisé pour soumettre des tâches à l’ordonnanceur.

### Ordonnancement

* Les ressources de la sous-grappe de CPU sont allouées par nœuds entiers de 192 cœurs.
* Les ressources de la sous-grappe de GPU sont allouées par nœuds entiers ou par GPU entiers; les GPU multi-instances (MIG) ne sont pas possibles.

Pour plus d'information sur l'ordonnancement, voir Trillium : Guide de démarrage.

## Références

Vous pouvez aussi consulter l'agent conversationnel SciNet Chatbot qui peut faire des recherches dans vos informations et dans les wikis de documentation de SciNet et de l'Alliance. SciNet Chatbot est offert en lecture seule. Ce n'est pas un outil pour soumettre ou modifier des tâches.