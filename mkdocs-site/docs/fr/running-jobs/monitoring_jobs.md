---
title: "Monitoring jobs/fr"
slug: "monitoring_jobs"
lang: "fr"

source_wiki_title: "Monitoring jobs/fr"
source_hash: "448be8b8ede1848b7bd5330cb6afb1cf"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:55:24.333671+00:00"

tags:
  []

keywords:
  - "core-walltime"
  - "tmux"
  - ".bat+"
  - "MaxRSS"
  - "Job Wall-clock time"
  - "notification par courriel"
  - "Slurm output logs"
  - "job efficiency"
  - "sbatch"
  - "ReqMem"
  - "Memory Utilized"
  - "squeue"
  - "reportseff"
  - "TimeEff"
  - "JobID"
  - ".ext+"
  - "Memory Efficiency"
  - "sacct"
  - "nvidia-smi"
  - "seff"

questions:
  - "Quels outils et commandes recommandez‑vous pour surveiller les tâches en cours tout en évitant de surcharger le planificateur ?"
  - "Comment configurer les notifications par courriel afin d’être informé des changements d’état d’une tâche soumise avec sbatch ?"
  - "Quelles méthodes sont proposées pour évaluer l’efficacité d’une tâche terminée, notamment l’utilisation de seff et sacct, et quelles informations ces outils fournissent‑ils ?"
  - "Quelle différence existe‑t‑il entre les étapes .bat+, .ext+ et .0 dans les enregistrements de sacct, et comment chacune impacte‑elle la consommation de ressources ?"
  - "Comment afficher l’ensemble des enregistrements relatifs à une tâche, y compris les duplications, à l’aide de sacct ?"
  - "Quelles sont les principales fonctions et options de reportseff pour surveiller l’efficacité (CPU, mémoire, temps d’exécution) des jobs Slurm ?"
  - "Quel est le temps d'exécution réel (wall‑clock) du job et combien de mémoire a-t-il réellement consommée ?"
  - "Quelle est l’efficacité mémoire du job par rapport à la capacité totale disponible (125 GB) ?"
  - "Comment utiliser la commande `sacct` pour obtenir des informations détaillées sur une tâche terminée, notamment avec l’option `--format` ?"
  - "What is the purpose of the `reportseff` command when run inside a project directory containing Slurm output logs?"
  - "How does `reportseff` automatically determine which job IDs to analyze from the files in the current directory?"
  - "Which efficiency metrics are displayed in the `reportseff` output table and what do they represent?"
  - "How can you use `reportseff` to list jobs from the last three days and include the requested memory (`ReqMem`) and peak memory usage (`MaxRSS`) columns?"
  - "What command sequence allows you to monitor GPU usage of a running job by executing `watch` with `nvidia‑smi` on the allocated node?"
  - "How can `tmux` be combined with `srun` to run multiple monitoring tools (e.g., `htop` and `nvidia‑smi`) in separate windows on the node of an active job without affecting the job’s resources?"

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

!!! avertissement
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

!!! note
    Il existe des façons de réduire ou même d'éliminer ce temps d'attente, mais elles ne sont pas recommandées parce que l'utilisation de la mémoire tampon assure la bonne performance générale du système de fichiers. Si vous avez besoin de faire le suivi des résultats d'une tâche *en temps réel*, utilisez plutôt une [tâche interactive](#surveillance-dune-tache-en-cours), comme décrit ci-dessus.

## Tâches terminées

### Surveillance d'une tâche unique avec `seff`

Pour un sommaire de l'efficacité des CPU et de la mémoire, utilisez `seff`.

```bash
$ seff 12345678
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

Le résultat de `sacct` inclut généralement des enregistrements `.bat+` et `.ext+`, et possiblement aussi `.0, .1, .2, ...`.
L'étape *batch* (`.bat+`) est votre script de soumission; pour plusieurs tâches, c'est ici que s'effectue la plus grande part du travail et que les ressources sont consommées.
Si vous utilisez `srun` dans votre script de soumission, une étape `.0` serait créée, ce qui consommerait presque toutes les ressources.
L'étape externe (`.ext+`) est surtout en prologue et en épilogue et ne consomme habituellement pas une grande quantité de ressources.

S'il y a défaillance d'un nœud au cours de l'exécution d'une tâche, celle-ci peut être lancée à nouveau. `sacct` montre normalement le dernier enregistrement pour la dernière exécution (présumée réussie). Pour consulter tous les enregistrements relatifs à une tâche, ajoutez l'option `--duplicates`.

Le champ `MaxRSS` donne la quantité de mémoire utilisée par une tâche; il retourne la valeur du plus grand [resident set size](https://fr.wikipedia.org/wiki/Resident_set_size). Pour connaître la tâche et le nœud en cause, imprimez aussi les champs `MaxRSSTask` et `MaxRSSNode`.

La commande [sstat](https://slurm.schedmd.com/sstat.html) fournit des renseignements sur l'état d'une tâche en cours d'exécution et la commande [sacct](https://slurm.schedmd.com/sacct.html) est utilisée pour les tâches qui sont terminées.

### Surveillance de plusieurs tâches avec `reportseff`

[reportseff](https://github.com/troycomi/reportseff) est une enveloppe Python autour de `sacct` qui fournit un sommaire tabulaire et codé par couleur de l'efficacité des tâches Slurm. Alors que `seff` est limité à l'inspection d'une seule tâche à la fois, `reportseff` interroge les enregistrements de comptabilité dans un seul appel par lots pour évaluer l'utilisation du CPU, de la mémoire et du temps de mur (walltime) à travers des grappes de tâches, des répertoires de journaux de sortie, ou l'historique complet d'un utilisateur.

#### Utilisation

`reportseff` accepte les identifiants de tâche, les identifiants de grappe (array IDs), les chemins vers les fichiers de sortie Slurm, ou les filtres par utilisateur/temps :

*   **Balayage du répertoire actuel :** L'exécution de `reportseff` sans argument scanne le répertoire de travail pour les fichiers de sortie Slurm standards (p. ex., `slurm-%j.out` ou `%x_%A_%a.out`) et affiche les métriques des tâches correspondantes.
*   **Tâches ou grappes spécifiques :** Passez un ou plusieurs identifiants de tâche (`reportseff 123456`), des tâches de grappe (`123456_1`), ou des noms de fichiers journaux directement.
*   **Filtrage par utilisateur et par temps :** Utilisez `-u <username>` pour interroger les tâches récentes d'un utilisateur, et `--since` pour restreindre la fenêtre temporelle (accepte les formats de date `sacct` standards ou des raccourcis comme `d=4,h=2`).
*   **Colonnes personnalisées :** Ajoutez ou remplacez les champs `sacct` et d'efficacité en utilisant `--format` (p. ex., `--format +MaxRSS,ReqMem,GPUEff`).

#### Exemples

**Vérifier l'efficacité de toutes les tâches dans le répertoire actuel**

L'appel de `reportseff` à l'intérieur d'un répertoire de projet contenant des journaux de sortie Slurm analyse automatiquement les identifiants de tâche à partir des noms de fichiers :

```bash
$ reportseff
   JobID      State          Elapsed   TimeEff   CPUEff   MemEff
 39481020   COMPLETED       01:12:44    60.6%    98.2%    45.1%
 39481021_1 COMPLETED       00:45:10    37.6%    94.0%    12.3%
 39481021_2 COMPLETED       00:48:02    40.0%    95.1%    14.0%
 39481021_3 OUT_OF_MEMORY   00:19:55    16.6%    88.4%   100.0%
```

**Interroger les tâches des 3 derniers jours avec des colonnes de mémoire supplémentaires**

Pour auditer toutes les tâches exécutées par votre utilisateur au cours des trois derniers jours et ajouter la mémoire demandée (`ReqMem`) et l'empreinte mémoire maximale (`MaxRSS`) à la table par défaut :

```bash
$ reportseff -u $USER --since d=3 --format +ReqMem,MaxRSS
   JobID      State       Elapsed   TimeEff   CPUEff   MemEff   ReqMem   MaxRSS
 39500112   COMPLETED    04:15:22    85.1%    99.1%    78.4%     16G     12.5G
 39500489   TIMEOUT      12:00:10   100.0%    49.8%    22.0%     64G     14.1G
 39501004   COMPLETED    00:08:14     6.9%    12.5%     3.1%     32G      1.0G
```

## Surveillance d'une tâche en cours

Il est possible de se connecter à un nœud sur lequel une tâche est en cours et d'y exécuter de nouveaux processus. Ceci est utile en particulier pour les opérations de dépannage ou pour suivre le déroulement d'une tâche.

L'utilitaire [nvidia-smi](https://developer.nvidia.com/nvidia-system-management-interface) est employé pour surveiller l'utilisation d'un GPU sur un nœud où une tâche est en cours d'exécution. L'exemple suivant exécute `watch` sur le nœud qui à son tour lance `nvidia-smi` toutes les 30 secondes et affiche le résultat au terminal.

```bash
srun --jobid 123456 --overlap --pty watch -n 30 nvidia-smi
```

Plusieurs commandes peuvent être lancées avec [tmux](https://fr.wikipedia.org/wiki/Tmux). L'exemple suivant exécute `htop` et `nvidia-smi` dans des fenêtres distinctes pour faire le suivi de l'activité sur le nœud où la tâche est exécutée.

```bash
srun --jobid 123456 --overlap --pty tmux new-session -d 'htop -u $USER' \; split-window -h 'watch nvidia-smi' \; attach
```

Les processus lancés avec `srun` partagent les ressources utilisées par la tâche en question. Il faut donc éviter de lancer des processus qui utiliseraient les ressources au détriment de la tâche. Dans les cas où les processus utilisent trop de ressources, la tâche pourrait être arrêtée; le fait d'utiliser trop de cycles CPU ralentit une tâche.

!!! note
    Dans les exemples précédents, `srun` fonctionne uniquement sur des tâches soumises avec `sbatch`. Pour faire le suivi d'une tâche interactive, ouvrez plusieurs fenêtres avec `tmux` et démarrez les processus dans des fenêtres distinctes.

## Suivi des tâches qui utilisent un GPU

Voir [Utilisation de GPU](../programming/nvtop.md).