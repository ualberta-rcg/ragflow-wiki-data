---
title: "Nibi/fr"
slug: "nibi"
lang: "fr"

source_wiki_title: "Nibi/fr"
source_hash: "150c587c7d0e6061ce0d19ed883b3d5e"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:34:05.661592+00:00"

tags:
  []

keywords:
  - "jupyter-lab"
  - "CPU"
  - "288 GPU H100"
  - "GPU H100"
  - "nœuds de Nibi"
  - "Brine AI‑as‑a‑Service"
  - "sensitive data"
  - "Open OnDemand (OOD)"
  - "navigateur"
  - "status page"
  - "Slurm"
  - "instances GPU"
  - "Brine"
  - "confidential third‑party data"
  - "JupyterLab via OOD"
  - "nœuds AMD MI300A"
  - "NVLink"
  - "SHARCNET Brine"
  - "notebook-dir $HOME"
  - "Accès à l'internet"
  - "/project et /nearline"
  - "processed in Canada"
  - "GPU"
  - "instantané de sauvegarde"
  - "token usage monitoring"
  - "Nvidia H100 SXM"
  - "Intel 6972P"
  - "accès à l'internet"
  - "interconnexion 200/400 Gbit/s"
  - "API key creation"
  - "Nibi data centre"
  - "stockage parallèle 25 Po"
  - "pas d'autorisation de pare-feu"
  - "LiteLLM"
  - "quota souple 1 TB /scratch"
  - "ROCm"
  - "pip install --no-index jupyterlab"
  - "MIG"
  - "NAT (Network Address Translation)"
  - "134 400 CPU"
  - "environnement virtuel Python"
  - "Nibi"
  - "plage d'adresses 199.241.164.200/30"

questions:
  - "Quelle est la procédure à suivre pour obtenir un accès au système Nibi via le CCDB ?"
  - "Quels sont les quotas de stockage, notamment la limite souple de /scratch, le délai de grâce de 60 jours et la manière dont l’espace utilisé est comptabilisé ?"
  - "Quels sont les principaux composants matériels du cluster Nibi (CPU, GPU, mémoire, stockage local) ainsi que les caractéristiques de son interconnexion réseau ?"
  - "Quels processeurs sont indiqués et quelles sont leurs spécifications (fréquence, nombre de cœurs, taille du cache) ?"
  - "Quelle est la configuration GPU (nombre de cartes, modèle, capacité mémoire) et comment sont‑elles reliées (ex. NVLink) ?"
  - "Quelles sont les capacités de mémoire vive et de stockage local associées à chaque ligne de spécifications ?"
  - "Quels sont les différents modèles d’instances GPU (H100 complet et MIG) proposés sur les nœuds Nibi ainsi que leurs capacités de mémoire et de puissance de calcul ?"
  - "Comment formuler les options Slurm pour réserver un GPU H100 complet ou une instance MIG spécifique (1g.10 GB, 2g.20 GB, 3g.40 GB) ?"
  - "Quel est le mode d’accès à Internet des nœuds de calcul Nibi et quelles configurations réseau sont requises ?"
  - "Quel type d’accès à Internet est fourni à tous les nœuds de Nibi ?"
  - "Pourquoi aucune autorisation de pare‑feu spéciale ou de proxy n’est‑elle nécessaire pour ces nœuds ?"
  - "Comment les nœuds de calcul utilisent‑ils le NAT pour se connecter à Internet et quelles plages d’adresses IPv4 sont attribuées ?"
  - "Pourquoi les répertoires des utilisateurs ne sont plus créés automatiquement dans /project et /nearline, et comment les utilisateurs peuvent‑ils créer leurs propres répertoires ?"
  - "Quel est le fonctionnement du quota souple de 1 TB sur /scratch, et quelles sont les règles en cas de dépassement ?"
  - "Quelles sont les deux options proposées pour lancer JupyterLab via Open OnDemand sur la grappe Nibi, et quelles sont les étapes principales de chaque méthode ?"
  - "Comment accéder à un environnement de bureau à distance via le portail Open OnDemand (OOD) sur Nibi, et quelles améliorations cela apporte‑t‑il par rapport à l’ancien service VDI ?"
  - "Quelles sont les exigences pour exploiter les nœuds AMD MI300A (compilation ROCm, soumission de job, gestion des cœurs et de la mémoire) et comment configurer correctement un script de soumission ?"
  - "Comment utiliser la plateforme Brine AI‑as‑a‑Service, quelles fonctionnalités offre‑t‑elle, et quelles précautions de confidentialité doit‑on observer lors du traitement de données sensibles ?"
  - "Quelle commande permet d'installer JupyterLab dans votre environnement virtuel Python sans accéder à l'index PyPI ?"
  - "Comment lancer JupyterLab en spécifiant le répertoire de travail comme votre dossier $HOME ?"
  - "Que se passe-t-il une fois que JupyterLab est démarré depuis le terminal ?"
  - "Why does Brine run on hardware in the Nibi data centre and process data in Canada instead of using an external commercial provider?"
  - "What categories of information are classified as sensitive and prohibited from being submitted to Brine?"
  - "How should users handle Indigenous or community‑governed data when using Brine’s AI service?"
  - "How can I request access to the SHARCNET Brine service?"
  - "What are the required steps after receiving the invitation email to set up my account and API key?"
  - "Which features does the LiteLLM interface offer, and where can I find service status and outage updates?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

{| class="wikitable"
|-
| Disponibilité : 31 juillet 2025
|-
| Nœud de connexion SSH : nibi.alliancecan.ca
|-
| Nœud d'automatisation : *robot.nibi.alliancecan.ca*
|-
| Interface web : [ondemand.sharcnet.ca](https://ondemand.sharcnet.ca)
|-
| Collection Globus : [alliancecan#nibi](https://app.globus.org/file-manager?origin_id=07baf15f-d7fd-4b6a-bf8a-5b5ef2e229d3) 
|-
| Nœud de copie (rsync, scp, sftp, etc.) : utiliser les nœuds de connexion
|-
| Portail : [portal.nibi.sharcnet.ca](https://portal.nibi.sharcnet.ca)
|-
| Plateforme IA : brine.sharcnet.ca/ui/
|}

Dans la langue anishinaabe, Nibi est un terme qui désigne l'eau. Cette nouvelle grappe offre 134 400 CPU et 288 GPU H100 de NVIDIA. Conçue par [Hypertec](https://www.hypertec.com/), Nibi est hébergée et exploitée par [SHARCNET](https://www.sharcnet.ca/) à l'Université de Waterloo.

## Accès

Vous devez [demander l'accès dans CCDB](https://ccdb.alliancecan.ca/me/access_systems) en sélectionnant *Ressources -> Accès aux systèmes*.

* Dans la liste des systèmes, sélectionnez Nibi.
* Cliquez sur le bouton *Je demande l'accès*.

L'activation de votre accès pourrait prendre environ une heure.

## Stockage

Stockage parallèle : 25 Po, [SSD (Solid-State Drive)](https://fr.wikipedia.org/wiki/SSD) de [VAST Data](https://www.vastdata.com/) pour `/home`, `/project` et `/scratch`.

Notez que Vast comptabilise différemment l'espace utilisé pour calculer les quotas. La taille apparente de vos fichiers est prise en compte alors que certaines configurations de Lustre compressent les fichiers de manière transparente et comptabilisent l'espace utilisé après compression.

Notez également que Nibi utilise un nouveau mécanisme expérimental pour gérer `/scratch`. Comme sur tous les systèmes, vous disposez d'une limite souple et d'une limite stricte, mais sur Nibi, la limite souple est basse (1 TB) et vous disposez d'un délai de grâce de 60 jours. Après l'expiration de ce délai, la limite souple est imposée (plus aucune création ni extension de fichier). Pour corriger ceci, votre utilisation doit revenir sous la limite souple.

## Interconnexion

* Ethernet Nokia, 200/400G 
    * Bande passante pour nœuds CPU : 200 Gbit/s
    * Bande passante non bloquante pour tous les nœuds GPU Nvidia : 200 Gbit/s
    * Bande passante pour tous les nœuds GPU AMD : 200 Gbit/s
    * Connexion aux nœuds de stockage VAST : 24x100 Gbit/s
    * Liaisons montantes (*uplinks*) pour tous les nœuds : 400 Gbit/s; blocage 2:1

La topologie du réseau est décrite dans le fichier :

```text
/etc/slurm/topology.conf
```

Pour améliorer la performance des tâches multi-nœuds fortement couplées, vous pouvez forcer l'utilisation d'un seul commutateur (*network switch*) en ajoutant l'option suivante au script de la tâche :

```bash
#SBATCH --switches=1
```

## Caractéristiques des nœuds

| Nœuds | Cœurs | Mémoire disponible | Stockage local | CPU | GPU |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 700 | 192 | 748G ou 766000M | 3T | 2 x Intel 6972P @ 2.4 GHz, 384MB cache L3 | |
| 10 | 192 | 6000G ou 6144000M | 3T | 2 x Intel 6972P @ 2.4 GHz, 384MB cache L3 | |
| 36 | 112 | 2000G ou 2048000M | 11T | 2 x Intel 8570 @ 2.1 GHz, 300MB cache L3 | 8 x Nvidia H100 SXM (80 GB), connecté via NVLink |
| 6 | 96 | 495G ou 507000M | 3T | 4 x AMD MI300A @ 2.1GHz (Zen4+CDNA3) | Les cœurs CPU et les GPU CDNA3 sont dans le même socket, avec une mémoire unifiée. Voir les instructions ci-dessous. |

### Instances GPU

**Noms des instances GPU**

| Modèle ou instance | Nom court | Sans unité | Par sa mémoire | Nom complet |
| :--- | :--- | :--- | :--- | :--- |
| **GPU H100-80gb** | `h100` | `h100` | `h100_80gb` | `nvidia_h100_80gb_hbm3` |
| **MIG H100-1g.10gb** | `h100_1g.10gb` | `h100_1.10` | `h100_10gb` | `nvidia_h100_80gb_hbm3_1g.10gb` |
| **MIG H100-2g.20gb** | `h100_2g.20gb` | `h100_2.20` | `h100_20gb` | `nvidia_h100_80gb_hbm3_2g.20gb` |
| **MIG H100-3g.40gb** | `h100_3g.40gb` | `h100_3.40` | `h100_40gb` | `nvidia_h100_80gb_hbm3_3g.40gb` |

Pour demander un ou plusieurs GPU H100 complets, utilisez une des options Slurm suivantes :

* **Un H100-80gb** : `--gpus=h100:1` ou `--gpus=h100_80gb:1`
* **Plusieurs H100-80gb** par nœud :
    * `--gpus-per-node=h100:2`
    * `--gpus-per-node=h100:3`
    * `--gpus-per-node=h100:4`
* **Plusieurs GPU H100 complets** distribués arbitrairement : `--gpus=h100:n` (remplacer n par le nombre de GPUs que vous voulez)

Environ la moitié des nœuds GPU utilisent la technologie MIG. Trois tailles d'instances sont disponibles :

* **H100-1g.10gb** : 1/8<sup>e</sup> de la puissance de calcul, mémoire GPU de 10 Go
* **H100-2g.20gb** : 2/8<sup>e</sup> de la puissance de calcul, mémoire GPU de 20 Go
* **H100-3g.40gb** : 3/8<sup>e</sup> de la puissance de calcul, mémoire GPU de 40 Go

Pour demander **une et une seule instance GPU** pour une tâche de calcul, utilisez l'option correspondante :

* **H100-1g.10gb** : `--gpus=h100_1g.10gb:1`
* **H100-2g.20gb** : `--gpus=h100_2g.20gb:1`
* **H100-3g.40gb** : `--gpus=h100_3g.40gb:1`

Pour le nombre maximum de cœurs CPU et le maximum de mémoire recommandés par instance GPU, voir Ratios dans les bundles.

## Particularités

### Accès à l'internet

Tous les nœuds de Nibi ont accès à l'internet; aucune autorisation de pare-feu spéciale ou proxy n'est nécessaire. Les nœuds de calcul utilisent le NAT (*Network Address Translation*) pour se connecter à l'internet et aux réseaux sur la recherche et les convertir en adresses dans la plage `199.241.164.200/30`. 

### `/project` et `/nearline`

Les répertoires des utilisateurs ne sont plus créés par défaut dans `/project` et `/nearline`. Vous pouvez toujours créer vos propres répertoires dans les espaces `/project` et `/nearline` du groupe à l'aide de `mkdir`. Ceci permet aux groupes de décider de l'organisation de leurs espaces `/project` et `/nearline` pour le partage de données entre les membres.

Sur `/nearline`, les fichiers d'index et les autres petits fichiers ne sont pas sauvegardés ni archivés sur ruban.

### Quota pour `/scratch`

Un quota souple de 1 TB sur `/scratch` s'applique à chaque utilisateur. Ce quota souple peut être dépassé pendant 60 jours maximum, après quoi aucun fichier supplémentaire ne peut être écrit sur `/scratch`. Les fichiers peuvent être réécrits une fois que l'utilisateur a supprimé suffisamment de fichiers pour ramener son utilisation totale de `/scratch` sous 1 TB. Pour plus d'information, voir Stockage et gestion de fichiers.

### Accès via Open OnDemand (OOD)

Il est possible d'accéder à la grappe Nibi simplement via un navigateur web. Nibi utilise Open OnDemand (OOD), une plateforme web qui simplifie l'accès en fournissant une interface web aux nœuds de connexion et un environnement de bureau à distance. Pour vous connecter à Nibi, rendez-vous sur [ondemand.sharcnet.ca](https://ondemand.sharcnet.ca/) et connectez-vous avec l'authentification multifacteur. Une interface conviviale s'affichera, proposant des options pour ouvrir un terminal Bash ou lancer une session de bureau à distance.

### Utilisation de JupyterLab via OOD

Vous pouvez exécuter JupyterLab de manière interactive via le [portail Nibi Open OnDemand](https://ondemand.sharcnet.ca).

**Option 1** : Travailler dans un environnement préconfiguré (même que JupyterHub)

Quand la connexion au [portail Nibi Open OnDemand](https://ondemand.sharcnet.ca) est établie, cliquez sur *Compute Node* dans le menu du haut et sélectionnez *Nibi JupyterLab*. Une page sera affichée dans laquelle un formulaire vous permet de demander une nouvelle session Nibi JupyterLab.

Après avoir rempli le formulaire avec les détails, cliquez sur *Launch* pour soumettre votre demande. Quand l'état des modifications pour Nibi JupyterLab passe à *Running*, cliquez sur *Connect to Jupyter* pour ouvrir JupyterLab dans le navigateur web. 

Pour les détails sur la préconfiguration, voir Interface JupyterLab. 

**Option 2** : Travailler dans un environnement virtuel Python que vous avez créé 

Quand la connexion au [portail Nibi Open OnDemand](https://ondemand.sharcnet.ca) est établie, cliquez sur *Compute Node* dans le menu du haut et sélectionnez *Compute Desktop*. Une page sera affichée dans laquelle un formulaire vous permet de demander une nouvelle session Compute Desktop.

Après avoir rempli le formulaire avec les détails, cliquez sur *Launch* pour soumettre votre demande. Quand le bureau Compute passe à *Running*, cliquez sur *Launch Compute Desktop* pour vous connecter au bureau. Un bureau Linux sera affiché.

Sur le bureau Compute, faites un clic droit dans une zone vide; un menu contextuel apparaît. Sélectionnez *Open in Terminal* pour ouvrir une fenêtre de terminal où vous pouvez créer ou activer votre environnement virtuel Python dans lequel JupyterLab est installé.

Si JupyterLab n'est pas installé dans l'environnement virtuel Python que vous souhaitez utiliser, vous pouvez l'installer avec la commande :

```bash
(your_python_ENV) [username@node.nibi]$ pip install --no-index jupyterlab
```

Vous pouvez ensuite lancer JupyterLab à partir de votre environnement virtuel Python avec :

```bash
(your_python_ENV) [username@node.nibi]$ jupyter-lab --notebook-dir $HOME
```
 
JupyterLab s'ouvre dans le navigateur sur le bureau et le contenu de votre espace `$HOME` est listé dans le panneau de gauche.

### Prise en charge de VDI via OOD

Nibi n'offre plus d'infrastructure de bureau virtuel (VDI), mais fournit un environnement de bureau à distance via le [portail Open OnDemand (OOD)](https://ondemand.sharcnet.ca/) avec des performances matérielles et une prise en charge logicielle améliorées.

### Nœuds AMD MI300A

Il faut présentement demander les MI300A comme des nœuds entiers. Vous avez la responsabilité de vous assurer que les processus de votre tâche sont exécutés avec les liaisons correctes des cœurs et de la mémoire. Dans l'exemple ci-dessous, le script utilise quatre processus.

!!! note
    Pour une bonne utilisation des nœuds MI300A, compilez votre code avec ROCm. La compilation avec CUDA ne fonctionne pas parce que les GPU AMD ne sont pas pris en charge.

En date de mai 2026, notre pile logicielle ne prend pas en charge les nœuds MI300A et aucun module ne permet la compilation avec ROCm. Vous pouvez installer vous-même des logiciels avec la suite d'outils ROCm qui se trouve dans le répertoire `/opt/rocm`. Si vous avez besoin d'assistance, écrivez au soutien technique.

```sh title="simple_job.sh"
#!/bin/bash
#SBATCH --account=def-someuser
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=24
#SBATCH --gpus=mi300a:4
#SBATCH --mem=100g
#SBATCH --time=00:02:00

# verify GPUS are available (optional)

rocm-smi

# run program compiled with ROCm support for MI300A
```

### Récupérer des fichiers supprimés

Nibi dispose d'un système de sauvegarde qui crée un instantané de vos fichiers dans `/home` et `/project` toutes les 30 minutes; ces instantanés sont sauvegardés pour une période de deux semaines. Si vous supprimez accidentellement un fichier, vous pourrez peut-être le récupérer à partir de ces instantanés, à condition qu'il ait été supprimé il y a moins de deux semaines. Cependant, si vous modifiez un fichier après la dernière sauvegarde, pour ensuite le supprimer, il ne pourra pas être récupéré.

Pour localiser un fichier supprimé, utilisez la commande `oops` pour vérifier le répertoire courant, ou spécifiez un autre répertoire où faire la recherche. Pour récupérer un fichier, copiez-le depuis le chemin retourné par la commande `oops` à l'aide d'un outil standard comme `cp`. Les instantanés sont en lecture seule; vous ne pouvez donc ni supprimer ni modifier les fichiers qu'ils contiennent, vous devez d'abord les copier. Ne faites pas référence aux fichiers des instantanés dans vos scripts de soumission de tâches.

```bash
[username@node.nibi]$ ls
dont_delete_me.txt
[username@node.nibi]$ rm dont_delete_me.txt
[username@node.nibi]$ ls
[username@node.nibi]$ oops
Deleted files found in snapshots:
./.snapshot/backup_2026-04-01_18_00_00_UTC/dont_delete_me.txt
Files created less than 9 min ago (2026-04-01 14:00:00-04:00) are not yet backed up
Files deleted more than 0 days ago (2026-04-01 13:30:00-04:00) please submit a help ticket
[username@node.nibi]$ cp ./.snapshot/backup_2026-04-01_18_00_00_UTC/dont_delete_me.txt .
[username@node.nibi]$ ls
dont_delete_me.txt
```

## Brine: AI-as-a-Service platform

As part of a new effort, SHARCNET has launched an AI-as-a-Service platform hosted from within the Nibi datacenter. This service gives Canadian researchers access to hosted AI models on SHARCNET infrastructure, without the usual HPC queue wait.

Brine provides an always-on, OpenAI-compatible API for hosted models that support chat, tool calling, and audio transcription. Model availability and parameters are outlined [here](https://github.com/sharcnet/brine-examples/tree/main/model-cards).

Brine runs on hardware in the Nibi data centre, so data is processed in Canada rather than sent to a commercial provider outside the country. Even so, users should not submit sensitive data. This includes personal or health information, student or financial records, credentials, confidential third-party data, export-controlled data, Indigenous or community-governed data, and anything you are not authorized to send to a centrally hosted AI service.

To request access, email help@sharcnet.ca and mention SHARCNET Brine.

### Receiving access

After accepting the terms of service, you will receive an email invitation to your mailbox prompting you to register for a new account with LiteLLM. This is a new account for only this service.

!!! note "Note"
    We have received alerts that some mailboxes report the invitation as spam. Please check your junk mail.

Upon logging in, you should be presented with an interface that prompts you to create a new key. Create the key for yourself, name it, and do not share it with others.

This key is what is required to access the service as an API outlined in the [brine examples](https://github.com/sharcnet/brine-examples) repository. This includes Python, Javascript, and Curl examples.

### LiteLLM interface

The back end of this service is powered by [LiteLLM](https://www.litellm.ai/) and offers several interesting features outside of API key creation and model service.

* Monitor your own token usage and key activity
* Compare the outputs of models in the playground feature
* Add Vector stores
* Manage MCP connections

### Service status

To keep up to date with changes to this service, an invitation to a slack channel is available upon request.

For outage alerts and updates, please see the status page [here](https://status.alliancecan.ca/system/Nibi%20AIaaS:%20Brine).