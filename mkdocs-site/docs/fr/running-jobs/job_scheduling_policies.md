---
title: "Job scheduling policies/fr"
slug: "job_scheduling_policies"
lang: "fr"

source_wiki_title: "Job scheduling policies/fr"
source_hash: "b8f52d786a2e85144f90dd1d042f1b18"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:33:38.108788+00:00"

tags:
  - slurm

keywords:
  - "exemple plusieurs champs"
  - "durée maximale"
  - "nœuds disponibles"
  - "sous‑ensemble de nœuds"
  - "première ligne en rouge"
  - "partitionnement"
  - "nœuds inactifs"
  - "tâches en cours d'exécution"
  - "temps d'exécution"
  - "cible d'utilisation"
  - "priorité des tâches"
  - "192 cœurs"
  - "sshare2"
  - "limite de 1000 tâches"
  - "tâches sur nœuds entiers"
  - "64 cœurs"
  - "association"
  - "temps d'exécution de 3 heures"
  - "argument --account"
  - "projets qui utilisent la grappe"
  - "partition"
  - "NormShares / EffectvUsage"
  - "fair share"
  - "tâches en attente"
  - "nombre de cœurs utilisés"
  - "poupées russes"
  - "juste part"
  - "ordonnancement"
  - "algorithme Fair Tree"
  - "partition-stats"
  - "mémoire par cœur"
  - "RawShares"
  - "commande sshare"
  - "ressources"
  - "nœuds assignés"
  - "mises à jour de la politique d'ordonnancement"
  - "backfilling"
  - "partitions"
  - "LevelFS"
  - "NormShares"
  - "nombre de tâches exécutées"
  - "Priorisation selon la juste part"
  - "RecentUsage"
  - "statut du projet"
  - "GNU Parallel"
  - "nœuds entiers"
  - "Nœuds entiers"
  - "durée de moins de 12 heures"
  - "META-Farm"

questions:
  - "Comment la priorité des tâches est‑elle déterminée sur les grappes Compute Canada ?"
  - "Quelle différence existe‑t‑il entre les comptes « rrg‑ », « rpp‑ » et « def‑ », et comment choisir le bon code de compte lors de la soumission d’un job ?"
  - "Comment la commande sshare permet‑elle d’afficher le niveau d’utilisation cible et le partage des ressources d’un projet ?"
  - "Comment la valeur « LevelFS » est‑elle calculée et que signifie un résultat inférieur ou supérieur à 1 ?"
  - "Pourquoi les comptes inactifs « def‑ » reçoivent‑ils une seule part et comment cela impacte‑t‑il la mise à jour des valeurs « RawShares » et « LevelFS » ?"
  - "Dans l’exemple, comment les parts attribuées (RawShares/NormShares) et l’utilisation effective (EffectvUsage) déterminent‑elles la priorité des tâches pour les utilisateurs grad2, postdoc3 et prof1 ?"
  - "Quel rôle joue la première ligne en rouge dans l'ordonnancement des projets ?"
  - "Quels champs ont été retirés de l’exemple et pourquoi ne sont‑ils pas pertinents pour notre propos ?"
  - "Comment la première ligne décrit‑elle le statut du projet par rapport aux autres projets utilisant la même grappe ?"
  - "Quel est le rôle de la métrique « NormShares / EffectvUsage » dans le calcul de la juste part (FS) ?"
  - "Comment interpréter les valeurs de FS inférieures à 1, égales à 1 ou supérieures à 1 par rapport aux ressources allouées à une association ?"
  - "Pourquoi un compte inactif « def‑ » avec un RawShares de 1 obtient‑il une valeur de LevelFS très proche de 0,0001 ?"
  - "Comment le champ « Scaled_LevelFS » de sshare2 diffère-t-il du champ « LevelFS » de sshare, et que signifie une valeur de 1,0 ?"
  - "Quels critères déterminent la priorité des nouvelles tâches d’un projet selon que le LevelFS est inférieur, égal ou supérieur à 1,0 ?"
  - "Pourquoi est‑il déconseillé de demander un nombre de processeurs inefficace pour obtenir un nœud entier, et quelles alternatives sont proposées pour regrouper des tâches en série ?"
  - "Quelle est la durée maximale d’exécution autorisée pour les tâches sur les clusters Trillium, Fir, Narval, Nibi et Rorqual, et comment ces durées sont‑elles fixées ?"
  - "Comment le remplissage (backfilling) optimise‑t‑il l’utilisation des ressources et quels types de tâches en bénéficient le plus ?"
  - "Quels sont les différents types de nœuds (base, large, GPU base) et les critères de partitionnement (par nœud, par cœur) qui déterminent l’allocation des tâches selon leurs besoins en ressources et en temps d’exécution ?"
  - "Quel critère faut‑il utiliser pour choisir le nombre de cœurs à demander lorsqu’un programme s’exécute de façon similaire sur 192 cœurs et 64 cœurs ?"
  - "Quelles solutions (comme META‑Farm, GNU Parallel, GLOST ou d’autres techniques) permettent de regrouper de nombreuses tâches en série sur un seul nœud ?"
  - "Pourquoi est‑il recommandé de demander 64 cœurs plutôt que 192 cœurs dans le cas décrit ?"
  - "Que montre l'utilitaire <code>partition‑stats</code> pour chaque partition ?"
  - "Quelles informations sont affichées dans l’exemple de sortie de la commande <code>partition‑stats</code> ?"
  - "Comment interpréter les colonnes « Max walltime » (3 hr, 12 hr, 24 hr, 72 hr, 168 hr) dans le tableau présenté ?"
  - "Quels types de partitions (Regular, Large Mem, GPU) sont présentés et quelles sont leurs spécifications en termes de mémoire, de durée d’exécution et d’utilisation de GPU ?"
  - "Comment doit‑on lire les paires de nombres « X:Y » dans les sections « Number of Queued/Running/Idle jobs », notamment la signification de X et de Y ?"
  - "Quelle est la logique d’imbrication des partitions selon la durée d’exécution (3 h, 12 h, 24 h, etc.) et comment cela affecte la disponibilité des nœuds ?"
  - "Quelle est la durée maximale des tâches que les nœuds peuvent recevoir selon le texte ?"
  - "Comment les partitions de nœuds sont‑elles organisées, à l’image des poupées russes ?"
  - "Quelle est la relation entre la partition de 3 heures, celle de 12 heures et celle de 24 heures ?"
  - "Quel impact l’utilisation de l’utilitaire <code>partition‑stats</code> a‑t‑elle sur l’ordonnanceur et pourquoi doit‑on éviter des appels automatisés répétés dans les scripts ?"
  - "Quelle est la limite du nombre de tâches simultanées pour un compte normal sur les systèmes Narval, Nibi et Rorqual, et comment le paramètre Slurm <code>MaxSubmit</code> intervient‑il dans cette restriction ?"
  - "Où peut‑on consulter les modifications récentes des politiques d’ordonnancement susceptibles d’affecter le comportement des scripts ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: false
  qa_generated: false
---

*Page enfant de [Exécuter des tâches](running_jobs.md)*

Beaucoup de travail peut être accompli sur nos grappes en [soumettant des tâches](running_jobs.md) qui ne spécifient que le nombre de cœurs requis et la durée maximale d'exécution.
Si par contre vous voulez soumettre plusieurs tâches ou des tâches qui nécessitent une grande quantité de ressources, vous gagnerez sans doute en productivité avec une bonne connaissance de notre politique d'ordonnancement.

## Priorisation selon la juste part

Les tâches sont traitées en ordre de **priorité** déterminée par l'algorithme [Fair Tree](https://slurm.schedmd.com/fair_tree.html). Voir [cette page](https://slurm.schedmd.com/fair_tree.html) et [ce document](https://slurm.schedmd.com/SC14/BYU_Fair_Tree.pdf).

Chaque tâche est facturée à un projet d'allocation de ressources. Le projet est défini par l'argument `--account` passé à `sbatch`.
* Pour un projet auquel du temps CPU ou GPU a été alloué dans le cadre du [concours d'allocation de ressources](https://www.computecanada.ca/page-daccueil-du-portail-de-recherche/acces-aux-ressources/concours-dallocation-des-ressources/?lang=fr), le code du compte commence généralement par `rrg-` ou `rpp-`.
* Pour un projet utilisant le service d'accès rapide, le nom du compte commence généralement par `def-`.

Pour savoir quel code utiliser, consultez la section *Comptes et projets* de la page [Exécuter des tâches](running_jobs.md).

À chaque projet est attribuée une cible d'utilisation (*target usage level*).
* Les projets auxquels des ressources sont allouées via le concours ont une cible d'utilisation qui dépend de la quantité de CPU-années ou de GPU-années qui a été allouée.
* Les projets qui n'ont pas de ressources allouées (c.-à-d. les comptes `def-`) ont tous la même cible d'utilisation; elle est ajustée à quelques minutes d'intervalle en fonction du nombre de projets qui sont actifs dans la grappe.

**Voir aussi** [Allocation et ordonnancement des tâches de calcul](allocations_and_compute_scheduling.md).

### Target and recent usage with `sshare`

Comme exemple, déterminons les renseignements sur l'utilisation et le partage pour un groupe fictif ayant le code de compte `def-prof1`. Les noms d'utilisateurs pour les membres de ce groupe sont `prof1`, `grad2` et `postdoc3`. Nous pouvons voir l'information sur l'utilisation et le partage avec la commande `sshare`. Notez qu'il faut ajouter `_cpu` ou `_gpu` à la fin du code de compte puisque les deux sont comptabilisés individuellement.

```bash
[prof1@login1 ~]$ sshare -l -A def-prof1_cpu -u prof1,grad2,postdoc3
        Account      User  RawShares  NormShares     RawUsage ...  EffectvUsage ...    LevelFS ...
 -------------- --------- ---------- ----------- ------------ ... ------------- ... ---------- ...
 def-prof1_cpu                106677    0.000495 420830929919 ...      0.003531       0.140102 ...
  def-prof1_cpu     prof1          1    0.111111            0 ...      0.000000 ...        inf ...   
  def-prof1_cpu     grad2          1    0.111111 419393441764 ...      0.996584 ...   0.111492 ...
  def-prof1_cpu  postdoc3          1    0.111111   1437488154 ...      0.003416 ...  32.528263 ...
```

Nous avons retiré de l'exemple plusieurs champs qui ne concernent pas notre propos.
La première ligne est la plus importante pour l'ordonnancement; elle décrit le statut du projet par rapport aux autres projets qui utilisent la grappe. 
Dans notre exemple, la part allouée au projet est 0.0495%, alors que l'utilisation des ressources de la grappe se situe à 0.3531%.
À 0.14, la valeur de *LevelFS* est assez basse car le groupe a utilisé une plus grande part des ressources que celles qui lui sont allouées. On peut s'attendre à ce que les tâches soumises par ce groupe aient une priorité plutôt basse.

Les lignes du tableau montrent les valeurs pour chaque utilisateur par rapport aux autres utilisateurs **du même projet**. Sur la 3e ligne, on voit que `grad2` possède 1 part, ce qui représente 11% des ressources allouées au groupe; son utilisation compte pour 99.66% de l’utilisation récente par le groupe et la valeur de *LevelFS* pour cet utilisateur est la plus basse. Les tâches soumises par `grad2` devraient donc avoir une priorité légèrement inférieure à celle pour `postdoc3` qui serait elle-même inférieure à celle pour `prof1`. Le niveau de priorité pour les tâches du groupe `def-prof1` par rapport à celle pour les autres groupes de recherche est uniquement déterminé par la valeur de *LevelFS* pour le groupe et non par celle des utilisateurs qui forment le groupe.

La documentation Slurm nomme *association* le projet par lui-même ou l'utilisateur dans un projet.
* La colonne *Account* contient le nom du projet avec le suffixe `_cpu` ou `_gpu`.
* Dans la colonne *User*, la première ligne n'a pas de nom d'utilisateur.
* Le contenu de la colonne *RawShares* est proportionnel au nombre de CPU-années ou GPU-années de la grappe alloué au projet dans le cadre du concours d'allocation de ressources. Les comptes qui n'ont pas de ressources allouées par concours ont un petit nombre égal de parts.
    * Pour des raisons numériques, les comptes `def-` inactifs (ceux qui n'ont pas de tâche en cours ou en attente) reçoivent une seule part. L'activité fait l'objet d'un suivi périodique; si vous soumettez une tâche avec un compte inactif, il peut y avoir un délai allant jusqu'à 15 minutes avant que les valeurs de *RawShares* et *LevelFS* soient mises à jour.
* Le contenu de la colonne *NormShares* montre le nombre de parts assignées à l'utilisateur ou au compte, divisé par le nombre total des parts assignées pour ce niveau. Sur la première ligne, la valeur 0.000495 est la fraction des parts détenues par le projet par rapport à tous les projets. Sur les autres lignes, la valeur 0.111111 est la fraction des parts détenue par chacun des membres du projet, par rapport aux autres membres; il y a neuf membres, mais nous avons seulement demandé l'information pour trois d'entre eux.
* Le contenu de la colonne *RawUsage* représente une pondération du nombre total de secondes-ressources (c'est-à-dire temps CPU, temps GPU et mémoire) facturées au compte. L'usage passé est diminué d'une demi-vie d'une semaine (voir [demi-vie](https://fr.wikipedia.org/wiki/Demi-vie)); l'utilisation datant de plus de quelques semaines n'aura donc qu'un effet minime sur la priorisation.
* La colonne *EffectvUsage* montre l'utilisation de l'association par rapport à son parent, soit l'utilisation du projet par rapport aux autres projets et l'utilisation de chacun des utilisateurs par rapport à l'ensemble des utilisateurs. Dans cet exemple, l'utilisation de `grad2` est de 99.66% et celle de `postdoc3` est de 0.34%.
* La colonne *LevelFS* montre la valeur de la juste part (FS pour *fair share*) exprimée par *NormShares / EffectvUsage*.
    * Un résultat entre 0 et 1 signale une association qui reçoit de l'ordonnanceur plus de ressources que mérité.
    * Un résultat plus grand que 1 signale une association qui reçoit de l'ordonnanceur moins de ressources que mérité.
    * Pour un compte `def-` inactif ayant une valeur de *RawShares* à un, la valeur de *LevelFS* est un nombre infime près de 0.0001.

Un projet pour lequel la cible est utilisée de façon régulière verra sa valeur pour LevelFS proche de 1.0. Si la cible est dépassée, LevelFS sera sous 1.0. et les nouvelles tâches pour le projet recevront aussi une basse priorité. Si l'utilisation est inférieure à la cible, LevelFS sera plus grand que 1.0 et les nouvelles tâches bénéficieront d'une priorité élevée.

In practice, the normalization factors used for `NormShares` and `EffectvUsage` are not the same. Consequently, `LevelFS` is not exactly equal to 1.0 when the usage matches the target. The `sshare2` utility can correct this discrepancy.

### Target and recent usage with `sshare2`

The `sshare2` utility receives a reduced set of arguments and prints only the most relevant fields. Here is an example with the same account used in the previous section.

```bash
[prof1@login1 ~]$ sshare2 -A def-prof1_cpu
 Account               RawShares  RecentUsage   PercentUse   Scaled_LevelFS
 -------------------- ---------- ------------ ------------ ----------------
 def-prof1_cpu            106677       482222      452.04%         0.221220
```

The different fields are:

* `RawShares`: same value as that reported by `sshare`.
* `RecentUsage`: this is the `sshare`'s `RawUsage` value downscaled by a factor that removes its time component (in seconds), which makes the result in the same units and scale as the `RawShares`.
    * Note: the `RecentUsage` behaves like a weighted average where the most recent usage has the most value. That is why the recent usage can look different than the average usage displayed on the [Alliance Slurm portal](https://portal.alliancecan.ca/slurm/), especially when the usage is not constant over time.
* `PercentUse`: equivalent to `RecentUsage / RawShares`, as a percentage.
    * When `RawShares` is 0 or 1, the result is `NA` because the account has expired or is inactive, respectively.
* `Scaled_LevelFS`: equivalent to `RawShares / RecentUsage` and similar to `sshare`'s `LevelFS`, but a value of 1.0 really means a recent usage equivalent to the target.

For convenience, when no account is specified on the command line, `sshare2` displays the information for all accounts associated to the current user. Optionally, the `-n` flag can be specified to remove the table header.

```bash
[prof1@login1 ~]$ sshare2 -n
 def-prof1_cpu            106677       482222      452.04%         0.221220
 def-prof1_gpu                 1            0           NA    872691.969325
```

## Nœuds entiers ou cœurs

Les applications pouvant utiliser de façon efficace plus de cœurs qu'on trouve dans un nœud simple pourraient être mieux servies avec des nœuds entiers. Certaines grappes réservent des nœuds pour les tâches nécessitant plus qu'un nœud complet. Pour plus d'information et des exemples de scripts, voyez la section [Nœuds entiers](advanced_mpi_scheduling.md) de la page [Contrôle de l'ordonnancement avec MPI](advanced_mpi_scheduling.md).

Prenez note que le fait de demander un nombre inefficace de processeurs dans le simple but de profiter de tout avantage conféré par l'ordonnancement pour un nœud entier sera interprété comme étant un abus injustifié des ressources. Par exemple, pour un programme ayant un temps d'exécution semblable sur 192 cœurs et 64 cœurs, la requête devrait être de 64 cœurs et non de 192 cœurs. 

Si vous avez une grande quantité de tâches en série et que vous pouvez bien utiliser [META-Farm](meta-farm.md), [GNU Parallel](gnu_parallel.md), [GLOST](glost.md) ou [d'autres techniques](https://docs.scinet.utoronto.ca/index.php/Running_Serial_Jobs_on_Niagara) pour rassembler ces tâches pour un seul nœud, nous vous invitons à le faire.

## Durée maximale

[Trillium](../clusters/trillium.md) peut accommoder des tâches avec des temps d'exécution pouvant aller jusqu'à 24 heures. La durée maximale avec [Fir](../software/fir.md), [Narval](../clusters/narval.md), [Nibi](../clusters/nibi.md) et [Rorqual](../clusters/rorqual.md) est de 7 jours. Ces durées sont à la discrétion des administrateurs de systèmes et elles sont sujettes à changement.

Avec les grappes d'usage général, les tâches de longue durée ne peuvent utiliser qu'une portion de la grappe par partitionnement. Il y a des partitions pour des tâches ayant des temps d'exécution de :
* 3 heures ou moins,
* 12 heures ou moins,
* 24 heures ou moins,
* 72 heures ou moins,
* 7 jours ou moins.

Un temps d'exécution de 3 heures étant plus court que 12 heures ou plus, les tâches aux durées plus courtes peuvent toujours être exécutées dans les partitions ayant les durées maximales plus grandes. Une tâche plus courte sera donc susceptible d'être ordonnancée plus rapidement qu'une tâche plus longue dont les autres caractéristiques sont identiques.

### Remplissage (*backfilling*)

L'ordonnanceur optimise l'utilisation des ressources avec le [backfilling](https://slurm.schedmd.com/sched_config.html).

Sans remplissage, chaque partition est ordonnancée strictement par priorité, ce qui minimise généralement l'utilisation et le temps de réponse des ressources. Le remplissage fait en sorte que les tâches de basse priorité sont lancées pourvu que les tâches de plus haute priorité ne soient pas retardées. Puisque le moment prévu pour le lancement des tâches en attente dépend de la complétion des tâches courantes, le bon fonctionnement de la technique de remplissage nécessite des durées d'exécution maximales raisonnablement exactes.

Le remplissage avantage les tâches dont la durée maximale est plus courte, soit moins de 3 heures.

## Pourcentages des nœuds disponibles

Nous présentons ici une description du partitionnement des grappes d'usage général (Fir, Narval, Nibi et Rorqual). 

D'abord, il y a quatre catégories de nœuds :
* les nœuds de type *base* (4 à 8 Go de mémoire par cœur)
* les nœuds de type *large* (16 à 96 Go de mémoire par cœur)
* les nœuds de type *GPU base*

Les tâches soumises sont dirigées vers la catégorie appropriée selon les ressources requises. 

Ensuite, parmi les nœuds d'une même catégorie, certains sont réservés aux tâches qui peuvent utiliser des nœuds entiers, soit celles qui font usage de toutes les ressources disponibles sur les nœuds alloués. Si une tâche utilise peu de cœurs ou même un seul cœur sur un même nœud, seul un sous-ensemble des nœuds lui sera alloué. On appelle ces partitions "par nœud" (*by-node*) et "par cœur" (*by-core*).

Enfin, le temps réel d'exécution joue aussi un rôle. Les tâches plus courtes ont accès à plus de ressources. Par exemple, une tâche requérant un temps réel d'exécution de moins de 3 heures peut se retrouver sur n'importe lequel nœud qui permet des temps réels de 12 heures, mais certains nœuds qui acceptent des tâches de 3 heures **n'accepteront pas** des tâches de 12 heures.

L'utilitaire `partition-stats` montre :
* dans chaque partition, combien de tâches sont en attente dans une queue d'exécution, 
* combien de tâches sont en cours d'exécution,
* combien de nœuds sont inactifs,
* combien de nœuds sont assignés à chacune des partitions.

Voici un exemple :

```text
[user@login1 ~]$ partition-stats

Node type |                     Max walltime
          |     3 hr   |   12 hr   |   24 hr   |   72 hr   |   168 hr  |
----------|-------------------------------------------------------------
       Number of Queued Jobs by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |    12:170  |   69:7066 |   70:7335 |  386:961  |   59:509  |
Large Mem |     0:0    |    0:0    |    0:0    |    0:15   |    0:1    |
GPU       |     5:14   |    3:8    |   21:1    |  177:110  |    1:5    |
----------|-------------------------------------------------------------
      Number of Running Jobs by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |     8:32   |   10:854  |   84:10   |   15:65   |    0:674  |
Large Mem |     0:0    |    0:0    |    0:0    |    0:1    |    0:0    |
GPU       |     5:0    |    2:13   |   47:20   |   19:18   |    0:3    |
----------|-------------------------------------------------------------
        Number of Idle nodes by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |    16:9    |   15:8    |   15:8    |    7:0    |    2:0    |
Large Mem |     3:1    |    3:1    |    0:0    |    0:0    |    0:0    |
GPU       |     0:0    |    0:0    |    0:0    |    0:0    |    0:0    |
----------|-------------------------------------------------------------
       Total Number of nodes by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |   871:431  |  851:411  |  821:391  |  636:276  |  281:164  |
Large Mem |    27:12   |   27:12   |   24:11   |   20:3    |    4:3    |
GPU       |   156:78   |  156:78   |  144:72   |  104:52   |   13:12   |
----------|-------------------------------------------------------------
```

Dans le haut du tableau, les valeurs `12:170`, `0:0` et `5:14` signifient que :
* 12 tâches sont en attente; ces tâches ont demandé :
    * des nœuds entiers,
    * moins de 8 Go de mémoire par cœur et
    * un temps d'exécution de 3 heures ou moins. 
* 170 tâches sont en attente; ces tâches ont demandé :
    * moins que des nœuds entiers et sont donc en attente pour des cœurs individuels,
    * moins de 8 Go de mémoire par cœur et
    * un temps d'exécution de 3 heures ou moins. 
* 5 tâches sont en attente; ces tâches ont demandé :
    * un nœud entier avec GPU,
    * un temps d'exécution de 3 heures ou moins.
* 14 tâches sont en attente; ces tâches ont demandé :
    * des GPU uniques,
    * un temps d'exécution de 3 heures ou moins.

Aucune tâche en attente ou en exécution ne demande un nœud de type *large* et 3 heures d'exécution.

Au bas du tableau se trouve la répartition des ressources par politique; ceci ne tient pas compte des tâches en cours. Il y a donc 871 nœuds de type *base* appelés ici *regular*, soit des nœuds ayant de 4 à 8 Go par cœur qui peuvent recevoir des tâches sur nœuds entiers d'une durée de moins de 3 heures. De ces 871 :
* 431 peuvent aussi recevoir des tâches *par cœur* de moins de 3 heures,
* 851 peuvent recevoir des tâches sur nœuds entiers d'une durée de moins de 12 heures,
* ainsi de suite.

Les partitions sont organisées un peu comme des [poupées russes](https://fr.wikipedia.org/wiki/Poup%C3%A9e_russe). La partition pour 3 heures contient un sous-ensemble de nœuds pour la partition pour 12 heures; la partition pour 12 heures contient un sous-ensemble de nœuds pour la partition pour 24 heures; et ainsi de suite.

L'utilitaire `partition-stats` ne donne aucun renseignement sur le nombre de cœurs utilisés par les tâches en cours ou en attente; le nombre de cœurs libres dans les partitions par cœur des nœuds partiellement assignés; et la mémoire disponible associée avec les cœurs libres dans les partitions *par cœur*. 

Le fait d'exécuter `partition-stats` exige beaucoup de l'ordonnanceur. Évitez donc de faire des appels automatiques de façon répétitive dans vos scripts. Si vous croyez qu'il serait avantageux d'utiliser `partition-stats`, contactez le [soutien technique](../support/technical_support.md) pour savoir comment procéder.

## Nombre de tâches

Il est possible qu'une limite soit imposée au nombre de tâches exécutées au même moment.  

Pour [Narval](../clusters/narval.md), [Nibi](../clusters/nibi.md) et [Rorqual](../clusters/rorqual.md), un compte normal ne peut avoir plus de 1000 tâches en exécution ou en attente au même moment. Dans [un vecteur de tâches](job_arrays.md), chacune compte pour une tâche. Le paramètre Slurm [MaxSubmit](https://slurm.schedmd.com/sacctmgr.html) en fixe la limite.

## Changements à nos politiques d'ordonnancement

La page [Mise à jour de nos politiques d'ordonnancement](scheduling_policy_updates.md) liste des changements susceptibles de modifier le résultat de vos scripts.