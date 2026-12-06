---
title: "Data management at Trillium/fr"
slug: "data_management_at_trillium"
lang: "fr"

source_wiki_title: "Data management at Trillium/fr"
source_hash: "c294cb99529dba362279efadb9be2c1d"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:32:53.780908+00:00"

tags:
  []

keywords:
  - "/project"
  - "$ARCHIVE"
  - "/archive (nearline)"
  - "ACL POSIX"
  - "nia-datamover1"
  - "Trillium"
  - "taille de bloc de 16 Mo"
  - "group"
  - "quota VAST"
  - "rsync"
  - "/scratch"
  - "$PROJECT"
  - "GPFS"
  - "ACL"
  - "mmeditacl"
  - "hard limit 1.1"
  - "quotas et purge"
  - "mmgetacl"
  - "allocation de groupe"
  - "$SLURM_TMPDIR (RAM)"
  - "backup policy"
  - "système de fichiers"
  - "Globus"
  - "groupes de 60 utilisateurs"
  - "nœuds de connexion"
  - "conventions de nommage"
  - "MPI‑IO"
  - "ressources allouées"
  - "groupes de plus de 60 utilisateurs"
  - "scp/rsync"
  - "HPSS"
  - "chmod g+rwx"
  - "SciNet"
  - "inherit"
  - "oops snapshot recovery"
  - "/dev/shm (RAM)"
  - "scp"
  - "déplacer moins de 10 Go"
  - "scratch purging"
  - "owner"
  - "script récursif ACL"
  - "supervisor.acl"
  - "mmputacl"

questions:
  - "Quels sont les impacts de la taille des fichiers sur les performances du système de fichiers GPFS de SciNet, et quelles stratégies recommandez‑vous pour optimiser les opérations I/O ?"
  - "Pourquoi l’écriture simultanée de plusieurs processus dans des fichiers distincts peut‑elle ralentir les tâches multiprocessus, et quelles alternatives (MPI‑IO, processus I/O dédié) sont proposées ?"
  - "Quels sont les usages recommandés et les restrictions d’accès pour les systèmes de fichiers /home, /scratch et /project sur Trillium, notamment en ce qui concerne les quotas, la persistance des données et les sauvegardes ?"
  - "Pourquoi faut‑il respecter scrupuleusement les conventions de nommage des répertoires ?"
  - "Quelles sont les conséquences d’un usage abusif du répertoire /project comme s’il s’agissait d’un /scratch ?"
  - "Qui est autorisé à accéder au répertoire /project sur le système Trillium ?"
  - "À quoi sert le répertoire /archive et quelles sont les conditions d’utilisation ainsi que la durée de conservation des données qui y sont stockées ?"
  - "Quelle différence y a‑t‑il entre l’utilisation de /dev/shm et de $SLURM_TMPDIR sur les nœuds de Trillium, et quelles précautions doit‑on prendre concernant la suppression des fichiers ?"
  - "Quels sont les quotas et les durées de rétention associés aux systèmes de fichiers $HOME, $SCRATCH, $PROJECT, $ARCHIVE et $BBUFFER, et comment ces limites varient selon la taille du groupe ?"
  - "Quels sont les quotas de stockage (en To) prévus pour les groupes de 60 utilisateurs ou moins et pour les groupes de plus de 60 utilisateurs ?"
  - "Quelle allocation de groupe (en Mo) est prévue pour le projet $PROJECT et quelles options (oui/non) sont activées ?"
  - "Quelles sont les spécifications de l’allocation $BBUFFER, notamment la taille par utilisateur, la durée et les options associées ?"
  - "Quels sont les quotas souples et les limites dures appliquées aux répertoires $HOME, $SCRATCH et $PROJECT sur le système VAST ?"
  - "Comment peut‑on récupérer un fichier supprimé accidentellement en utilisant les snapshots du système de fichiers VAST ?"
  - "Quelles sont les recommandations et les limites pour transférer des données (moins de 10 Go) vers ou depuis les nœuds de connexion de Trillium ?"
  - "Quels sont les moyens recommandés pour transférer plus de 10 Go entre Trillium et d’autres clusters, et quelles sont les limites de connexion à respecter ?"
  - "Comment configurer et utiliser Globus pour déplacer des données vers les points de chute « alliancecan#trillium » ou « alliancecan#hpss » ?"
  - "Quelles commandes et quel fichier de configuration faut‑il utiliser pour attribuer des ACL afin de permettre à un superviseur ou à d’autres utilisateurs de gérer vos fichiers sur SciNet ?"
  - "Quels sont les critères pour choisir d’utiliser rsync ou scp afin de déplacer moins de 10 Go vers Trillium ?"
  - "Pourquoi les nœuds de connexion et de copie doivent-ils être visibles de l’extérieur de SciNet ?"
  - "Quelle est la limite de taille de transfert avant qu’une interruption ne survienne, et comment cela impacte le déplacement de plus d’environ 10 Go ?"
  - "Quel est le rôle et la signification de chaque champ dans la chaîne d’ACL : `user::rwxcgroup::----other::----mask::rwxcuser:[owner]:rwxcuser:[supervisor]:rwxcgroup:[othegroup]:r-xc` ?"
  - "Quelle différence fonctionnelle y a‑t‑il entre les deux commandes `mmputacl -i /tmp/supervisor.acl /project/g/group/[owner]` et `mmputacl -d -i /tmp/supervisor.acl /project/g/group/[owner]` ?"
  - "Comment l’option `-d` influence l’héritage des droits d’accès pour les nouveaux fichiers et répertoires créés dans le répertoire `[owner]` ?"
  - "Quelle commande doit‑on utiliser pour créer ou modifier une ACL GPFS et quelle variable d’environnement doit‑elle être définie au préalable ?"
  - "Pourquoi ne peut‑on pas ajouter ou supprimer récursivement des attributs ACL avec une commande native de GPFS, et comment contourner cette limitation ?"
  - "Quelles sont les recommandations de sécurité concernant l’octroi de permissions d’écriture dans le répertoire personnel et l’utilisation de l’authentification par clé SSH ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Pour travailler de façon optimale et faire bon usage des ressources, il faut bien connaître les divers systèmes de fichiers. Nous donnons ici des renseignements sur comment les utiliser correctement.

## Performance

À l'exception d'`/archive`, les systèmes de fichiers hautement performants de SciNet sont de type [GPFS](http://en.wikipedia.org/wiki/IBM_General_Parallel_File_System); ils permettent des opérations parallèles de lecture et d'écriture rapides avec de grands ensembles de données, à partir de plusieurs nœuds. Par contre, de par sa conception, sa performance laisse beaucoup à désirer quand il s'agit d'accéder à des ensembles de données composés de plusieurs petits fichiers. En effet, il est beaucoup plus rapide de lire un fichier de 16 Mo que 400 fichiers de 40 Ko. Rappelons que dans ce dernier cas, autant de petits fichiers n'est pas une utilisation efficace de l'espace puisque la [capacité des blocs](https://en.wikipedia.org/wiki/Block_(data_storage)) est de 16 Mo pour les systèmes `scratch` et `project`. Tenez compte de ceci dans votre stratégie de lecture/écriture.

Par exemple, pour exécuter une tâche multiprocessus, le fait que chaque processus écrive dans son propre fichier n'est pas une solution I/O flexible; le répertoire est bloqué par le premier processus qui l'accède et les suivants doivent attendre. Non seulement cette solution rend-elle le code considérablement moins parallèle, mais le système de fichiers sera arrêté en attendant le prochain processus et votre programme se terminera mystérieusement.

Utilisez plutôt MPI-IO (partie du standard MPI-2) qui permet à des processus différents d'ouvrir simultanément des fichiers, ou encore un processus I/O dédié qui écrit dans un seul fichier toutes les données envoyées par les autres processus.

## Utilisation des systèmes de fichiers

Trillium donne accès à plusieurs systèmes de fichiers différents, mais ils ne sont pas tous disponibles à tous les utilisateurs.

### /home ($HOME)

* Utilisé d'abord pour les fichiers d'un utilisateur, les logiciels communs ou les petits ensembles de données partagés par le groupe d'utilisateurs, pourvu que le quota de l'utilisateur ne soit pas dépassé; dans le cas contraire utilisez plutôt /scratch ou /project.
* En lecture seulement sur les nœuds de calcul.

### /scratch ($SCRATCH)

* Utilisé d'abord pour les fichiers temporaires, les résultats de calcul et de simulations, et le matériel qui peut être obtenu ou recréé facilement. Peut aussi être utilisé pour une étape intermédiaire dans votre travail pourvu que cela ne cause pas trop d'opérations I/O ou trop de petits fichiers pour cette solution de stockage sur disque, auquel cas vous devriez utiliser `/bb` (*burst buffer*). Une fois que vous avez obtenu les résultats que vous voulez conserver à long terme, vous pouvez les transférer à `/project` ou `/archive`.
* Purgé régulièrement; aucune copie de sauvegarde n'est faite.

### /project ($PROJECT)

`/project` est destiné aux logiciels de groupe courants, aux grands ensembles de données statiques ou à tout contenu très coûteux à acquérir ou à régénérer par le groupe. <span style="color:red">Le contenu de /project est censé rester relativement immuable au fil du temps.</span> Les fichiers temporaires ou transitoires doivent être conservés sur `/scratch` plutôt que sur `/project`. Les mouvements fréquents de données engendrent une surcharge et une consommation inutile des bandes sur le système de sauvegarde TSM, longtemps après leur suppression, et ceci en raison des politiques de conservation des sauvegardes et des versions supplémentaires conservées du même fichier. Le simple fait de renommer les répertoires principaux suffit à tromper le système et à lui faire croire qu'une arborescence de répertoires entièrement nouvelle a été créée et que l'ancienne a été supprimée. Réfléchissez donc soigneusement à vos conventions de nommage et respectez-les. Si vous abusez du système de fichiers `/project` et l'utilisez comme `/scratch`, nous vous demanderons de procéder autrement. Notez que sur Trillium, `/project` est uniquement accessible aux groupes disposant de ressources allouées par concours.

### /archive ($ARCHIVE)

* Espace de stockage *nearline* pour une copie temporaire de matériel semi-actif du contenu des systèmes de fichiers décrits plus haut. En pratique, les utilisateurs déchargent et rappellent du matériel dans le cours de leur travail ou quand les quotas sont atteints sur `/scratch` ou `/project`. Ce matériel peut demeurer sur HPSS de quelques mois jusqu'à quelques années.
* Réservé aux groupes qui ont obtenu une allocation par suite des concours.

### /dev/shm (RAM)

* Les nœuds ont un [ramdisk](https://docs.scinet.utoronto.ca/index.php/User_Ramdisk) plus rapide qu'un disque réel et que *burst buffer*. Jusqu'à 70 % du RAM du nœud (202 Go) peut être utilisé comme système de fichiers **local** temporaire. Ceci est très utile dans les premières étapes de migration d'un ordinateur personnel vers une plateforme de CHP comme Trillium, particulièrement quand le code utilise beaucoup d'opérations I/O. Dans ce cas, un goulot d'étranglement se forme, surtout avec les systèmes de fichiers parallèles comme GPFS (utilisé sur Trillium), puisque les fichiers sont synchronisés sur l'ensemble du réseau.

Files you create directly in `/dev/shm` are not removed when your job ends; delete them yourself. Prefer `$SLURM_TMPDIR`, whose contents Slurm deletes at job end. See [Using node-local storage](using_node-local_storage.md) for how to stage data in and out.

### $SLURM_TMPDIR (RAM)

* Comme c'est le cas avec les grappes d'usage général, la variable d'environnement `$SLURM_TMPDIR` sera utilisée sur Trillium pour les tâches de calcul. Elle pointera sur RAMdisk et non sur les disques durs locaux. Le répertoire `$SLURM_TMPDIR` est vide lorsque la tâche commence et son contenu est supprimé après que la tâche est complétée.

Les nœuds de calcul de Trillium n'ont pas de disques locaux; `$SLURM_TMPDIR` est en mémoire (ramdisk), contrairement aux grappes généralistes comme Fir et Nibi où cette variable pointe vers un répertoire sur le SSD d'un nœud local.

## Quotas et purge

Familiarisez-vous avec les différents systèmes de fichiers, leur utilité et leur utilisation correcte. Ce tableau récapitule les points principaux.

| Système de fichiers | Quota | Taille des blocs | Durée | Sauvegarde | Sur nœuds de connexion | Sur nœuds de calcul |
| --- | --- | --: | --- | --- | --- | --- |
| `$HOME` | 100 Go par utilisateur | 1 Mo | | oui | oui | lecture seule |
| `$SCRATCH` | 25 To par utilisateur pourvu que le quota du groupe ne soit pas atteint<br><br>Groupes de 4 utilisateurs ou moins : 50 To pour le groupe<br>Groupes de 11 utilisateurs ou moins : 125 To pour le groupe<br>Groupes de 28 utilisateurs ou moins : 250 To pour le groupe<br>Groupes de 60 utilisateurs ou moins : 400 To pour le groupe<br>Groupes de plus de 60 utilisateurs : 500 To pour le groupe | 16 Mo | 2 mois | non | oui | oui |
| `$PROJECT` | Allocation de groupe | 16 Mo | | oui | oui | oui |
| `$ARCHIVE` | Allocation de groupe | | | 2 copies | non | non |
| `$BBUFFER` | 10 To par utilisateur | 1 Mo | très court | non | oui | oui |

The VAST quotas in the table are soft quotas. A hard limit of 1.1 times the soft quota applies after a 12-hour grace period; for the default allocations, the hard limits are 110 GB on $HOME, 27.5 TB on $SCRATCH, and 1.1 TB on $PROJECT.

* [Voir **Inode vs. Space quota** (PROJECT et SCRATCH)](https://docs.scinet.utoronto.ca/images/9/9a/Inode_vs._Space_quota_-_v2x.pdf)
* [Voir **dynamic quota per group** (SCRATCH)](https://docs.scinet.utoronto.ca/images/0/0e/Scratch-quota.pdf)
* Les nœuds de calcul ne disposent pas de stockage local.
* L'espace d'archivage se trouve sur [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) et n'est pas accessible sur les nœuds de connexion, de calcul ou de copie de Trillium.
* La sauvegarde est un instantané récent, et non une archive de toutes les données existantes.
* L'espace tampon pour utilisation intensive [`$BBUFFER`](https://docs.scinet.utoronto.ca/index.php/Burst_Buffer) est un niveau de stockage parallèle plus rapide pour les données temporaires.

## Espace disque disponible

Disponible sur les nœuds de connexion et les nœuds de copie, la commande `diskUsage` fournit beaucoup d'information sur les systèmes de fichiers. Par exemple, vous pouvez connaître combien d'espace disque est utilisé par vous-même ou par votre groupe, voir comment votre utilisation évolue au cours d'une période, ou encore générer divers graphiques. Voir ci-dessous pour plus d'information.

```text
Usage: diskUsage [-h|-?| [-a] [-u <user>]
       -h|-?: help
       -a: list usages of all members on the group
       -u <user>: as another user on your group
```

## Scratch purging

There is currently no automatic purging policy for `/scratch` on Trillium. Scratch is still not a long-term storage location and has no backups: move anything you need to keep to `/project` or `/archive`. A purging policy may be introduced in the future; this page will be updated if that happens.

## Backup policy

Trillium does not currently provide version-based backups. The VAST file systems keep native snapshots, which can be used to recover recently deleted or modified files with `oops`; see [Recovering deleted files](#recovering-deleted-files) below. Snapshots are not a replica of all data and are retained only for a limited time. Keep important files in `/project` or `/archive`, and copy anything you cannot recreate off the system.

### Recovering deleted files

The VAST file system keeps snapshots of your files. If you delete a file by accident, run `oops` in the directory where it lived, or pass a directory name, to see whether a recent snapshot contains a copy. Copy the file back from the snapshot path with `cp`; snapshots are read-only. Files can only be recovered while the snapshot is retained.

## Handling large collections of files

Formats that encapsulate and compact very large numbers of small files can be more performant and convenient than handling those small files directly in the file system. They also reduce stress on the archive system, since tape is not designed for many small files, and help you stay within your inode quota. See [Handling large collections of files](handling_large_collections_of_files.md) for details.

## Déplacer des données

Les données pour l'analyse et les résultats finaux doivent être déplacées de et vers Trillium. There are several ways to accomplish this.

### Avec rsync/scp

***Déplacer moins de 10 Go par les nœuds de connexion***

* Les nœuds de connexion et de copie sont visibles de l'extérieur de SciNet.
* Utilisez scp ou rsync pour vous connecter à un des sites parmi `tri-dm{2,3,4}.scinet.utoronto.ca`.
* Il y aura interruption dans le cas de plus d'environ 10 Go.

***Déplacer plus de 10 Go par les nœuds de copie***

* À partir d'un nœud de connexion, utilisez ssh vers `nia-datamover1` ou `nia-datamover2`; de là, vous pouvez transférer de ou vers Trillium.
* Vous pouvez aussi aller aux nœuds de copie de l'extérieur en utilisant login/scp/rsync :
  `nia-datamover1.scinet.utoronto.ca`
  `nia-datamover2.scinet.utoronto.ca`
* Si vous faites souvent ceci, considérez utiliser Globus, un outil web pour le transfert de données.

You can make at most 4 connections in a 2-minute window to the login or datamover nodes, so bundle your transfers: pass several files to `scp` or `rsync`, copy whole directories, or create a tar archive, transfer it, and extract it at the other end.

To transfer smaller files between Trillium and other Digital Research Alliance of Canada clusters, use the SSH agent forwarding flag `-A` when logging in to the other cluster. For example, to copy files to Trillium from Nibi use:

```bash
ssh -A USERNAME@nibi.alliancecan.ca
```

then perform the copy:

```bash
[USERNAME@l1.nibi ~]$ scp file USERNAME@trillium.alliancecan.ca:/scratch/USERNAME/
```

### Utiliser Globus

Pour la documentation, consultez la page wiki de Calcul Canada et la [page wiki de SciNet](https://docs.scinet.utoronto.ca/index.php/Globus).

Le point de chute Globus est :
* `alliancecan#trillium` pour Trillium
* `alliancecan#hpss` pour HPSS

### Déplacer des données vers HPSS/Archive/Nearline

HPSS est conçu pour le stockage de longue durée.

* [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS) est une solution de stockage sur bandes employée comme espace *nearline* par SciNet.
* L'espace de stockage sur HPSS est alloué dans le cadre du concours d'allocation de ressources.

## Propriété des fichiers et listes de contrôle d'accès

* Sur SciNet, les utilisateurs d'un même groupe ont par défaut l'autorisation de lecture pour les fichiers des autres, mais pas celle d'écriture.
* Vous pouvez utiliser une liste de contrôle d'accès (ACL) pour permettre à votre superviseur (ou à un autre utilisateur de votre groupe) de gérer vos fichiers (créer, déplacer, renommer, supprimer), tout en conservant vos droits d'accès et d'autorisation en tant que propriétaire initial des fichiers et répertoires. Vous pouvez également autoriser des utilisateurs d'autres groupes, voire des groupes entiers, à accéder à vos fichiers (lecture, exécution) grâce à ce même mécanisme.

### Commandes `mmputacl` et `mmgetacl`

* Ces commandes de GPFS vous permettent de configurer le contrôle des permissions et [les ACL POSIX ou NFS v4](http://publib.boulder.ibm.com/infocenter/clresctr/vxrx/index.jsp?topic=%2Fcom.ibm.cluster.gpfs.doc%2Fgpfs31%2Fbl1adm1160.html) sont prises en charge. Vous devez d'abord créer un fichier `/tmp/supervisor.acl` avec le contenu suivant :

```text
user::rwxc
group::----
other::----
mask::rwxc
user:[owner]:rwxc
user:[supervisor]:rwxc
group:[othegroup]:r-xc
```

Lancez ensuite les deux commandes :

```bash
1) $ mmputacl -i /tmp/supervisor.acl /project/g/group/[owner]
2) $ mmputacl -d -i /tmp/supervisor.acl /project/g/group/[owner]
   (every *new* file/directory inside [owner] will inherit [supervisor] ownership by default as well as 
   [owner] ownership, ie, ownership of both by default, for files/directories created by [supervisor])
```

```bash
$ mmgetacl /project/g/group/[owner]
   (to determine the current ACL attributes)
```

```bash
$ mmdelacl -d /project/g/group/[owner]
   (to remove any previously set ACL)
```

```bash
$ mmeditacl /project/g/group/[owner]
   (to create or change a GPFS access control list)
   (for this command to work set the EDITOR environment variable: export EDITOR=/usr/bin/vi)
```

Remarque :
* Il n'est pas possible d'ajouter ou de supprimer récursivement des attributs ACL à des fichiers existants à l'aide d'une commande intégrée à GPFS. Vous devrez utiliser l'option `-i` comme indiqué ci-dessus pour chaque fichier ou répertoire individuellement. [Voici un exemple de script bash que vous pouvez utiliser à cette fin.](https://docs.scinet.utoronto.ca/index.php/Recursive_ACL_script)

* To give all members of your group read, write, and execute permission, you can also use the plain Unix `chmod g+rwx` command.

* Dans le cas de PROJECT, la personne responsable de votre groupe devra définir l'ACL appropriée au niveau `/project/G/GROUP` afin de permettre aux utilisateurs d'autres groupes d'accéder à vos fichiers.

* ACL ne vous permet pas d'accorder des permissions pour des fichiers ou des répertoires qui ne vous appartiennent pas.

* Nous vous recommandons vivement de ne jamais accorder d'autorisation d'écriture à d'autres personnes au niveau supérieur de votre répertoire personnel (`/home/G/GROUP/[owner]`), car cela compromettrait gravement votre confidentialité, et de désactiver l'authentification par clé SSH, entre autres. Si nécessaire, créez des sous-répertoires spécifiques sous votre répertoire personnel afin que d'autres puissent y accéder et manipuler les fichiers.

Pour plus d'information, consultez [`mmputacl`](https://www.ibm.com/support/knowledgecenter/SSFKCN_4.1.0/com.ibm.cluster.gpfs.v4r1.gpfs100.doc/bl1adm_mmputacl.htm) et [`mmgetacl`](https://www.ibm.com/support/knowledgecenter/SSFKCN_4.1.0/com.ibm.cluster.gpfs.v4r1.gpfs100.doc/bl1adm_mmgetacl.htm).