---
title: "Monitoring jobs/fr"
slug: "monitoring_jobs"
lang: "fr"

source_wiki_title: "Monitoring jobs/fr"
source_hash: "00c62b2d347a0c66ac72f25b8a434ad8"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:36:54.902920+00:00"

tags:
  []

keywords:
  - "squeue"
  - "répertoire courant"
  - "MaxRSS"
  - "reportseff"
  - "Memory Utilized"
  - "mémoire tampon"
  - "sbatch --mail-type"
  - "nvidia-smi"
  - "seff"
  - "efficacité des tâches"
  - "Elapsed"
  - "--duplicates"
  - "ReqMem"
  - "srun"
  - "sacct"
  - "core-walltime"
  - "JobID"
  - "Memory Efficiency"
  - "étape .bat+"
  - "JobName"
  - "Slurm"
  - "job IDs"

questions:
  - "Quels outils et commandes sont recommandés pour surveiller les tâches en cours tout en évitant de surcharger le planificateur ?"
  - "Comment configurer les notifications par courriel lors de la soumission d’une tâche avec sbatch ?"
  - "Quelles méthodes permettent d’évaluer l’efficacité d’une tâche terminée et quelles sont les limites du tamponnage des résultats ?"
  - "Quels sont les différents types d’étapes (.bat+, .ext+, .0, .1, …) affichées par la commande <sacct> et quel rôle joue chacune d’elles dans l’utilisation des ressources ?"
  - "Comment peut‑on obtenir l’ensemble des enregistrements d’une tâche, y compris les réexécutions, à l’aide de <sacct> ?"
  - "De quelle manière l’outil <code>reportseff</code> permet‑il de surveiller l’efficacité de plusieurs jobs Slurm et quelles options principales offre‑t‑il pour filtrer ou personnaliser les résultats ?"
  - "Quel représente le pourcentage de 72 % indiqué dans le rapport du temps d'exécution du job ?"
  - "Comment interpréter l’efficacité mémoire de 0,17 % par rapport à la mémoire allouée de 125 GB ?"
  - "Quelle est la syntaxe exacte pour obtenir les informations détaillées d’un job terminé avec sacct, en affichant les champs JobID, JobName, MaxRSS et Elapsed ?"
  - "Comment la commande `reportseff` extrait‑elle automatiquement les identifiants de job à partir des noms de fichiers de logs ?"
  - "Quels sont les différents indicateurs d’efficacité (TimeEff, CPUEff, MemEff) présentés par `reportseff` et que mesurent‑ils ?"
  - "Dans l’exemple affiché, que signifie l’état « COMPLETED » et comment interpréter le pourcentage d’efficacité temporelle de 60,6 % ?"
  - "Comment ajouter les colonnes « ReqMem » et « MaxRSS » aux résultats de la commande `reportseff` pour interroger les tâches des trois derniers jours ?"
  - "Quelle procédure utiliser pour se connecter à un nœud où une tâche est en cours et surveiller l’utilisation du GPU avec `nvidia‑smi` (par exemple via `watch` ou `tmux`) ?"
  - "Pourquoi est‑il recommandé de ne pas lancer de processus gourmands en ressources avec `srun` lors du suivi d’une tâche, et quelles alternatives sont suggérées pour le suivi interactif ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Un aspect important de votre responsabilité est de vous assurer que vos tâches utilisent efficacement les ressources qui leur sont attribuées, surtout lorsque vous utilisez un nouveau programme ou que vous apportez des modifications substantielles à une tâche.

Le meilleur outil pour obtenir des données sur la performance des tâches est le service web (portail) Metric sur chacune de nos grappes. Pour plus d'information, voir notre [page wiki sur Metrix](../software/metrix.md).

Le contenu de *la présente page* décrit d'autres méthodes pour évaluer l'efficacité des tâches.

## Tâches en cours

Par défaut, [squeue](https://slurm.schedmd.com/squeue.html) affiche toutes les tâches gérées par l'ordonnanceur à ce moment. L'exécution sera beaucoup plus rapide si vous n'incluez que vos propres tâches.

```bash
squeue -u $USER
```

L'utilitaire `sq` fait la même chose, mais vous permet d'entrer moins de texte.

Vous pouvez faire afficher uniquement les tâches en cours ou les tâches en attente.

```bash
squeue -u <username> -t RUNNING
squeue -u <username> -t PENDING
```

Pour l'information détaillée sur une tâche en particulier, utilisez [scontrol](https://slurm.schedmd.com/scontrol.html).

```bash
scontrol show job -dd <jobid>
```

!!! attention "Attention"
    N'exécutez pas `squeue` à partir d'un script ou d'un programme à une fréquence élevée (par exemple, toutes les quelques secondes). Répondre à `squeue` augmente la charge de l'ordonnanceur et peut interférer avec sa performance ou son bon fonctionnement.

## Notification par courriel

Il est possible de recevoir une notification par courriel en rapport avec certaines conditions d'une tâche en ajoutant des options à `sbatch`.

```bash
#SBATCH --mail-user=your.email@example.com
#SBATCH --mail-type=ALL
```

Pour la liste complète des options, voir [la documentation de SchedMD](https://slurm.schedmd.com/sbatch.html#OPT_mail-type).

## Résultats en mémoire tampon

Normalement, les résultats d'une tâche non interactive sont mis en mémoire tampon (*buffered*), ce qui veut dire qu'il y a habituellement un temps d'attente entre le moment où les données de la tâche sont enregistrées et celui où vous pouvez voir les résultats dans un nœud de connexion. Ce temps d'attente dépend de l'application que vous utilisez et de la charge exercée sur le système de fichiers; il peut varier de moins d'une seconde à jusqu'à ce que la tâche se termine.

Il existe des façons de réduire ou même d'éliminer ce temps d'attente, mais elles ne sont pas recommandées parce que l'utilisation de la mémoire tampon assure la bonne performance générale du système de fichiers. Si vous avez besoin de faire le suivi des résultats d'une tâche *en temps réel*, utilisez plutôt une [tâche interactive](#suivi-dune-tache-en-cours), comme décrit ci-dessous.

## Tâches terminées

### Suivre une tâche avec `seff`

Pour un sommaire de l'efficacité des CPU et de la mémoire, utilisez `seff`.

```bash
seff 12345678
```

```text
 Job ID: 12345678
 Cluster: cedar
 User/Group: jsmith/jsmith
 State: COMPLETED (exit code 0)
 Cores: 1
 CPU Utilized: 02:48:58
 CPU Efficiency: 99.72% of 02:49:26 core-walltime
 Job Wall-clock time: 02:49:26
 Memory Utilized: 213.85 MB
 Memory Efficiency: 0.17% of 125.00 GB
```

Pour l'information détaillée sur une tâche qui est terminée, utilisez [sacct](https://slurm.schedmd.com/sacct.html); en option, il est possible de déterminer le contenu affiché avec `--format`.

```bash
sacct -j <jobid>
sacct -j <jobid> --format=JobID,JobName,MaxRSS,Elapsed
```

Le résultat de `sacct` inclut généralement des enregistrements `.bat+` et `.ext+`, et possiblement aussi `.0`, `.1`, `.2`, ...
L'étape *batch* (`.bat+`) est votre script de soumission; pour plusieurs tâches, c'est ici que s'effectue la plus grande part du travail et que les ressources sont consommées.
Si vous utilisez `srun` dans votre script de soumission, une étape `.0` serait créée, ce qui consommerait presque toutes les ressources.
L'étape externe (`.ext+`) est surtout en prologue et en épilogue et ne consomme habituellement pas une grande quantité de ressources.

S'il y a défaillance d'un nœud au cours de l'exécution d'une tâche, celle-ci peut être lancée à nouveau. `sacct` montre normalement le dernier enregistrement pour la dernière exécution (présumée réussie). Pour consulter tous les enregistrements relatifs à une tâche, ajoutez l'option `--duplicates`.

Le champ MaxRSS donne la quantité de mémoire utilisée par une tâche; il retourne la valeur du plus grand [*resident set size*](https://fr.wikipedia.org/wiki/Resident_set_size). Pour connaître la tâche et le nœud en cause, imprimez aussi les champs MaxRSSTask et MaxRSSNode.

La commande [sstat](https://slurm.schedmd.com/sstat.html) fournit des renseignements sur l'état d'une tâche en cours d'exécution et la commande [sacct](https://slurm.schedmd.com/sacct.html) est utilisée pour les tâches qui sont terminées.

### Suivi de plusieurs tâches avec `reportseff`

[`reportseff`](https://github.com/troycomi/reportseff) est un utilitaire Python basé sur `sacct` qui fournit un sommaire tabulaire et coloré de l'efficacité des tâches Slurm. Alors que `seff` se limite à l'examen d'une seule tâche à la fois, `reportseff` interroge les enregistrements de comptabilité en un seul appel par lot pour évaluer l'utilisation du CPU, de la mémoire et du temps d'exécution (walltime) à travers des grappes de tâches, des répertoires de journaux de sortie, ou l'historique complet d'un utilisateur.

#### Utilisation

`reportseff` accepte les identifiants de tâches, les identifiants de grappes, les chemins vers les fichiers de sortie Slurm, ou des filtres par utilisateur/temps :

*   **Analyse du répertoire courant :** L'exécution de `reportseff` sans argument analyse le répertoire de travail à la recherche de fichiers de sortie Slurm standard (par exemple, `slurm-%j.out` ou `%x_%A_%a.out`) et affiche les métriques des tâches correspondantes.
*   **Tâches ou grappes spécifiques :** Indiquez un ou plusieurs identifiants de tâches (`reportseff 123456`), de tâches de grappe (`123456_1`), ou de noms de fichiers de journal directement.
*   **Filtrage par utilisateur et par temps :** Utilisez `-u <username>` pour interroger les tâches récentes d'un utilisateur, et `--since` pour limiter la fenêtre temporelle (accepte les formats de date `sacct` standard ou des abréviations comme `d=4,h=2`).
*   **Colonnes personnalisées :** Ajoutez ou remplacez les champs `sacct` et d'efficacité à l'aide de `--format` (par exemple, `--format +MaxRSS,ReqMem,GPUEff`).

#### Exemples

**Vérifier l'efficacité de toutes les tâches dans le répertoire courant**

L'appel de `reportseff` dans un répertoire de projet contenant des journaux de sortie Slurm analyse automatiquement les identifiants des tâches à partir des noms de fichiers :

```text
$ reportseff
   JobID      State          Elapsed   TimeEff   CPUEff   MemEff  
 39481020   COMPLETED       01:12:44    60.6%    98.2%    45.1%   
 39481021_1 COMPLETED       00:45:10    37.6%    94.0%    12.3%   
 39481021_2 COMPLETED       00:48:02    40.0%    95.1%    14.0%   
 39481021_3 OUT_OF_MEMORY   00:19:55    16.6%    88.4%   100.0%   
```

**Interroger les tâches des trois derniers jours, avec des colonnes supplémentaires pour la mémoire**

Pour vérifier toutes les tâches exécutées par votre utilisateur au cours des trois derniers jours et ajouter la mémoire requise (`ReqMem`) et l'empreinte mémoire maximale (`MaxRSS`) au tableau par défaut :

```text
$ reportseff -u $USER --since d=3 --format +ReqMem,MaxRSS
   JobID      State       Elapsed   TimeEff   CPUEff   MemEff   ReqMem   MaxRSS 
 39500112   COMPLETED    04:15:22    85.1%    99.1%    78.4%     16G     12.5G  
 39500489   TIMEOUT      12:00:10   100.0%    49.8%    22.0%     64G     14.1G  
 39501004   COMPLETED    00:08:14     6.9%    12.5%     3.1%     32G      1.0G  
```

## Suivi d'une tâche en cours

Il est possible de se connecter à un nœud sur lequel une tâche est en cours et d'y exécuter de nouveaux processus. Ceci est utile en particulier pour les opérations de dépannage ou pour suivre le déroulement d'une tâche.

L'utilitaire [`nvidia-smi`](https://developer.nvidia.com/nvidia-system-management-interface) est employé pour surveiller l'utilisation d'un GPU sur un nœud où une tâche est en cours d'exécution. L'exemple suivant exécute `watch` sur le nœud qui à son tour lance `nvidia-smi` toutes les 30 secondes et affiche le résultat au terminal.

```bash
srun --jobid 123456 --overlap --pty watch -n 30 nvidia-smi
```

Plusieurs commandes peuvent être lancées avec [`tmux`](https://fr.wikipedia.org/wiki/Tmux). L'exemple suivant exécute `htop` et `nvidia-smi` dans des fenêtres distinctes pour faire le suivi de l'activité sur le nœud où la tâche est exécutée.

```bash
srun --jobid 123456 --overlap --pty tmux new-session -d 'htop -u $USER' \; split-window -h 'watch nvidia-smi' \; attach
```

Les processus lancés avec `srun` partagent les ressources utilisées par la tâche en question. Il faut donc éviter de lancer des processus qui utiliseraient les ressources au détriment de la tâche. Dans les cas où les processus utilisent trop de ressources, la tâche pourrait être arrêtée; le fait d'utiliser trop de cycles CPU ralentit une tâche.

!!! note "Note :"
    Dans les exemples précédents, `srun` fonctionne uniquement sur des tâches soumises avec `sbatch`. Pour faire le suivi d'une tâche interactive, ouvrez plusieurs fenêtres avec `tmux` et démarrez les processus dans des fenêtres distinctes.

## Suivi des tâches qui utilisent un GPU

Voir [Utilisation de GPU](../programming/nvtop.md).