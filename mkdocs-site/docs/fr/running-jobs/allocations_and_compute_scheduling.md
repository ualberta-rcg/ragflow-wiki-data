---
title: "Allocations and compute scheduling/fr"
slug: "allocations_and_compute_scheduling"
lang: "fr"

source_wiki_title: "Allocations and compute scheduling/fr"
source_hash: "4ec15f547e31ed0ddf6f52a0582870e0"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:31:58.859959+00:00"

tags:
  - slurm

keywords:
  - "utilisation des ressources"
  - "Utilisation par un compte particulier"
  - "288GB"
  - "projection de l'utilisation"
  - "SLURM account"
  - "bundle GPU"
  - "équivalents-UGR"
  - "H100-80gb"
  - "modifier l'image"
  - "nom de l'utilisateur"
  - "intervalle de temps"
  - "ratios dans les bundles"
  - "utilisation cumulative"
  - "ordonnanceur"
  - "technologie GPU multi‑instances"
  - "CCDB"
  - "équivalent-cœur"
  - "priorité"
  - "tâches terminées"
  - "Select system and dates"
  - "parts brutes SLURM"
  - "portail Alliance"
  - "demande d'allocation"
  - "allocation CCDB"
  - "ratio de performance en FP32"
  - "Download plot as a png"
  - "demande supérieure"
  - "ratio mémoire:cœur"
  - "compte Slurm"
  - "icônes"
  - "bundles"
  - "cœurs par UGR"
  - "cœurs‑année"
  - "Bundle par GPU"
  - "GPU‑année"
  - "panneaux de gauche"
  - "Fir"
  - "mémoire par UGR"
  - "utilisation moyenne"
  - "GPU"
  - "valeurs UGR"
  - "surutilisation de ressources"
  - "instance MIG"
  - "Unité GPU de référence (UGR)"
  - "quantité de mémoire GPU"
  - "Modèles GPU"
  - "portail"
  - "quantité d'utilisation"
  - "utilisation cible"
  - "cible allouée"
  - "Recommendation par GPU"
  - "Include running jobs"
  - "tâches en file d'attente"
  - "priorisation des tâches"
  - "instance GPU"
  - "mémoire"
  - "allocation de ressources"
  - "Display allocation target by default"
  - "12 cœurs"
  - "utilisation brute SLURM"
  - "bundle"
  - "cœur simple"
  - "tâches en cours"
  - "période de décroissance"
  - "équivalent‑cœur (bundle)"
  - "Équivalents-cœurs"
  - "cœurs"
  - "allocation des ressources"
  - "part cible"
  - "grappe"
  - "Zoom"
  - "fraction du GPU"
  - "ratio de performance en FP16"

questions:
  - "Quelle est la différence entre une allocation maximale de stockage et une allocation moyenne pour les ressources partagées comme les cœurs‑année et GPU‑année ?"
  - "De quelle manière l’ordonnanceur calcule‑t‑il la priorité des tâches en fonction de la consommation récente et des cibles d’allocation des groupes de recherche ?"
  - "Quelles sont les conséquences pour un groupe qui dépasse sa cible d’allocation CPU ou GPU, notamment en termes de priorité des tâches futures ?"
  - "Quels critères d'évaluation et quels poids sont utilisés pour calculer les UGR des GPU ?"
  - "Comment les scores UGR sont-ils obtenus pour les GPU entiers et pour les instances MIG ?"
  - "Quels modèles de GPU ou quelles instances MIG peuvent être sélectionnés dans le formulaire d’allocation pour 2027 ?"
  - "Pourquoi la demande a‑t‑elle été refusée en raison d’une surutilisation de ressources ?"
  - "Quelle est la cible d’utilisation moyenne de ressources que vous devez respecter pendant la période d’allocation ?"
  - "Dans quelles situations pourriez‑vous dépasser votre allocation de ressources, et pourquoi ce scénario est‑il considéré comme peu probable ?"
  - "Qu’est‑ce qu’une instance GPU (ou instance MIG) et en quoi diffère‑t‑elle d’un GPU complet ?"
  - "Quels modèles de GPU ou d’instances peuvent être sélectionnés dans le formulaire CCDB pour une demande d’allocation en 2027 ?"
  - "Comment les valeurs UGR des instances sont‑elles estimées à partir des performances d’un GPU entier et de la fraction du GPU qu’elles occupent ?"
  - "Quel modèle de GPU et quelle fraction de GPU (en % du GPU entier) correspondent à chaque valeur d’UGR indiquée dans le tableau ?"
  - "Comment la quantité d’UGR est‑elle calculée à partir du nombre de GPU‑année demandés pour un modèle de GPU donné, comme illustré avec l’exemple du modèle A100‑40 gb ?"
  - "De quelle manière le nombre de cœurs et la mémoire demandés par une tâche influencent la priorité d’exécution selon le principe « ressources non disponibles aux autres utilisateurs » ?"
  - "Qu’est‑ce qu’un « équivalent‑cœur » tel que décrit dans le texte ?"
  - "Pourquoi le terme « bundle » est‑il employé pour désigner cet équivalent‑cœur ?"
  - "Quelle quantité de mémoire est considérée comme associée à chaque cœur dans le bundle ?"
  - "Comment le système calcule‑t‑il le nombre d’équivalents‑cœur requis par une tâche en fonction du ratio 1 cœur/4 Go de mémoire ?"
  - "En quoi l’utilisation de portions d’équivalents‑cœur complique‑t‑elle le pointage et la perception d’équité entre les groupes de recherche ?"
  - "Comment les équivalents‑UGR (GPU) sont‑ils intégrés dans le calcul de priorité et quels bundles (UGR, cœurs, mémoire) sont pris en compte pour déterminer la demande ?"
  - "Comment l’ordonnanceur calcule‑t‑il la priorité d’une tâche qui demande plusieurs types de ressources (GPU, cœurs, mémoire) ?"
  - "Pourquoi, dans l’exemple, la demande de 2 GPU requiert‑elle 2 bundles alors que les cœurs et la mémoire n’en nécessitent qu’un seul ?"
  - "Que désigne le terme « équivalent‑UGR » et comment est‑il illustré dans la Figure 5 ?"
  - "Comment l’ordonnanceur calcule‑t‑il le nombre d’équivalents‑UGR lorsqu’une requête utilise plus de cœurs ou de mémoire que le quota d’un bundle avec GPU ?"
  - "Quels sont les ratios de cœurs et de mémoire par UGR pour chaque grappe de l’Alliance (Fir, Narval, Nibi, Rorqual, Trillium) ?"
  - "Combien d’équivalents‑UGR correspondent aux bundles contenant respectivement un GPU V100‑32 GB et un GPU A100‑40 GB selon les exemples présentés ?"
  - "Quels sont les nombres de cœurs et la quantité de mémoire associés aux différentes configurations GPU (A100, H100, B200) sur les nœuds Narval, Nibi, Rorqual et Trillium ?"
  - "Comment le portail Slurm permet‑il de visualiser l’utilisation des ressources et quels paramètres peuvent être ajustés pour afficher les données souhaitées ?"
  - "Quelle remarque est faite concernant la priorité de l’ordonnanceur lorsqu’une demande implique plusieurs GPU sur le même nœud ?"
  - "Quels sont les caractéristiques (nombre de cœurs et capacité mémoire) du GPU H100‑80 GB dans la colonne « UGR par GPU » ?"
  - "En quoi les valeurs de la colonne « Bundle par GPU » diffèrent‑elles entre les modèles H100‑1g.10 GB et H100‑2g.20 GB ?"
  - "Quel modèle de GPU est indiqué comme recommandé dans la colonne « Recommendation par GPU », et quelles sont ses spécifications ?"
  - "Comment sélectionner les options dans les panneaux de gauche pour modifier l'image ?"
  - "Quelles sont les étapes pour choisir le système et les dates ainsi que les paramètres associés ?"
  - "Comment consulter l’utilisation d’un compte SLURM particulier à l’aide de l’interface présentée ?"
  - "Comment sélectionner un compte Slurm dans le menu déroulant et visualiser les détails d’utilisation correspondants ?"
  - "Quelles sont les différentes variables d’affichage proposées par la légende (usage brut, parts brutes, allocation CCDB, jobs en file d’attente, total quotidien) et comment les activer ou les désactiver ?"
  - "Quels outils et options graphiques Plotly sont disponibles pour interagir avec le graphique (zoom, pan, sélection, téléchargement, etc.) et à quoi servent‑ils ?"
  - "Comment les parts brutes SLURM d’un compte par défaut évoluent‑elles en fonction du nombre de comptes actifs sur une grappe ?"
  - "Quelle est la différence entre l’affichage « Total » et « Running total » dans le menu Summation, et comment cela influence la visualisation de l’utilisation cible ?"
  - "Comment la projection d’utilisation est‑elle calculée lorsqu’une date de fin future est renseignée, notamment pour les tâches en cours et les tâches en attente ?"
  - "Quels sont les rôles des icônes <i>Download plot as a png</i>, <i>Zoom</i>, <i>Pan</i>, <i>Box Select</i>, <i>Lasso Select</i>, <i>Zoom in</i>, <i>Zoom out</i>, <i>Autoscale</i> et <i>Reset axes</i> dans la modification de la sélection et de l’échelle du graphique ?"
  - "Comment le texte affiché lors du survol d’une partie de la barre indique‑t‑il le nom de l’utilisateur, la journée et la quantité d’utilisation ?"
  - "Pourquoi la quantité d’utilisation affichée correspond‑elle à l’utilisateur spécifique et non à la somme totale des utilisateurs pour cette journée ?"
  - "Quel est l’impact de l’option « Display allocation target by default » lorsqu’elle est réglée sur « Yes » ?"
  - "Comment le réglage de cette option ajuste‑t‑il l’affichage du total cumulé de l’utilisation cible ?"
  - "Quelle différence observe‑t‑on entre les choix « No » et « Yes » dans le menu « Include running jobs » concernant l’affichage de l’utilisation des tâches terminées ou en cours ?"
  - "Comment le graphique « Total cumulé » montre‑t‑il l’écart d’un compte par rapport à sa part cible sur la période sélectionnée ?"
  - "Pourquoi le scheduler utilise‑t‑il une période de décroissance et pourquoi les 30 derniers jours sont‑ils recommandés pour évaluer le respect de la juste part ?"
  - "Où peut‑on désormais consulter les informations d’utilisation des ressources depuis que CCDB ne propose plus cette fonctionnalité ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Allocations pour le calcul haute performance

**Une *allocation* est l’attribution d’une quantité de ressources à un groupe de recherche pour une période donnée, habituellement un an.** Il s'agit soit d'un maximum comme dans le cas du stockage, soit d'une moyenne d'utilisation sur une période donnée comme c'est le cas pour les ressources partagées que sont les cœurs de calcul.

L’allocation des ressources de stockage attribue un maximum déterminé d’espace réservé à l’usage exclusif d’un groupe de recherche. Pour sa part, l’allocation des ressources partagées que sont les cœurs-année et les GPU-année est plus complexe puisque ces ressources sont partagées par l’ensemble des groupes et que l’allocation tient compte de l’utilisation moyenne de chaque groupe.

La durée de l’allocation est une valeur de référence utilisée pour calculer la moyenne de la consommation des ressources au cours de la période pendant laquelle celles-ci sont disponibles. Par exemple, si les grappes ne sont pas disponibles pour une semaine dû à des opérations de maintenance, les groupes de recherche touchés n’obtiennent pas une semaine additionnelle en compensation à la fin de la période. De la même manière, si la période d’allocation est allongée, les groupes n’y perdent pas en utilisation.

Notons qu’une allocation de cœurs-année et de GPU-année en ressources partagées considère la moyenne d’utilisation cible dans le temps; un groupe est donc plus susceptible d’atteindre et même de dépasser ses cibles en utilisant ses ressources de façon régulière sur la période qu’en soumettant des tâches en rafale (*burst*) ou en les reportant à plus tard.

## De l'allocation à l'ordonnancement par priorité

Les ressources de calcul par cœurs-année et par GPU-année reçoivent des tâches qui sont immédiatement prises en charge par l’ordonnanceur. Rappelons qu’une tâche se compose d’une application logicielle et de la liste des ressources pour l’exécuter. L’ordonnanceur est aussi une application logicielle dont le rôle est de calculer la priorité de chaque tâche et de lui attribuer les ressources nécessaires selon leur disponibilité et en accord avec les règles de priorisation.

À l’aide d’algorithmes spécialisés, l’ordonnanceur tient compte des cibles de chaque groupe et compare la consommation récente du groupe à l’utilisation qui lui était allouée. Un des facteurs déterminants est la consommation à l’intérieur de la période. Le facteur qui possède cependant le plus de poids est la consommation (ou la non-consommation) récente, ceci en vue d’offrir une opération plus stable aux groupes dont l’utilisation réelle se rapproche des ressources qui leur étaient allouées. Cette façon de procéder assure une meilleure répartition du parc de ressources pour l’ensemble des groupes et fait en sorte qu’il est théoriquement possible pour tous les groupes d’atteindre leurs cibles.

## Conséquences d'une surutilisation d'une allocation CPU ou GPU

Si vous avez des tâches en attente et qu’à ce moment la demande en ressources de calcul est basse, l’ordonnanceur pourrait faire exécuter vos tâches même si vous dépassez la quantité cible de votre allocation. Tout ce qui peut se produire alors serait que les prochaines tâches que vous soumettrez se voient attribuer un plus bas niveau de priorité que celles soumises par des groupes qui n’ont pas encore atteint leur niveau cible d’utilisation. Aucune tâche soumise à l’ordonnanceur n’est refusée en raison d’une surutilisation de ressources et votre utilisation moyenne de ressources sur la période d’allocation devrait se situer proche de la cible qui vous a été allouée.

Il se pourrait qu’au cours d’un mois ou d’une année vous puissiez accomplir plus de travail que votre allocation ne semblerait le permettre, mais ce scénario est peu probable puisque la demande est plus élevée que la quantité de ressources dont nous disposons.

# Unités GPU de référence (UGR)

La performance des GPU a considérablement augmenté ces dernières années et continue sa progression. Par le passé et jusqu'au concours de 2023, nous considérions tous les GPU comme étant équivalents les uns aux autres. Ceci posait des problèmes à la fois dans le processus d'attribution et lors de l'exécution des tâches. Pour contrer ceci, nous avons créé pour l'année 2024 l'unité GPU de référence (UGR) qui permet de classer tous les modèles de GPU en production. Depuis la période d'allocation de 2025-2026, nous devons aussi tenir compte de [la technologie des GPU multi-instances](../programming/multi-instance_gpu.md) qui rend la situation un peu plus complexe.

Parce qu'environ la moitié des tâches utilisent principalement des opérations à virgule flottante simple précision ([FP32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)), que les autres utilisent des opérations à virgule flottante demi-précision ([FP16](https://en.wikipedia.org/wiki/Half-precision_floating-point_format)), et que la plupart des utilisateurs sont limités par la quantité de mémoire des GPU, nous classons les modèles de GPU selon les critères d'évaluation avec leur poids correspondant :

| Critère d'évaluation | Poids |
| :--- | :--- |
| ratio de performance en FP32 <small>(matrices denses sur les cœurs GPU réguliers)</small> | 40% |
| ratio de performance en FP16 <small>(matrices denses sur les *[cœurs Tensor](https://www.techspot.com/article/2049-what-are-tensor-cores/)*)</small> | 40% |
| ratio de quantité de mémoire GPU | 20% |

Nous utilisons le GPU **A100-40gb** de NVidia comme modèle de référence, auquel nous assignons une valeur 4 UGR (pour des raisons historiques). Ses ratios de quantité de mémoire et de performance FP32 et FP16 sont fixés à 1.0. En multipliant les pourcentages dans le tableau précédent par 4, nous obtenons les coefficients nécessaires pour calculer le score de chaque composante (FP32, FP16, mémoire). Ainsi, les UGR des modèles disponibles sont:

| Scores UGR pour les GPU entiers, par modèle | score, FP32 | score, FP16 | score, mémoire | score combiné | alloué par concours |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A100-40gb** | **1.60** | **1.60** | **0.80** | **4.0** | oui |
| A100-80gb | 1.60 | 1.60 | 1.60 | 4.8 | non |
| H100-80gb | 5.48 | 5.08 | 1.60 | 12.2 | oui |
| B200-180gb | 6.16 | 11.28 | 3.60 | 21.0 | oui |

Le [renouvellement de l'infrastructure](../clusters/infrastructure_renewal.md) en 2025 a permis de planifier une fraction d'un GPU à l'aide de la [technologie GPU multi-instances](../programming/multi-instance_gpu.md). Différents travaux, appartenant potentiellement à différents utilisateurs, pourront s'exécuter sur le même GPU en même temps. Selon la terminologie de NVidia, une fraction d'un GPU allouée à un seul travail est appelée une *instance GPU*, (parfois *instance MIG*).  

Le tableau suivant montre les modèles de GPU ou instances que vous pouvez sélectionner sur le formulaire dans CCDB pour votre demande d'allocation pour 2027. Les valeurs UGR des instances sont estimées à partir des valeurs de performance d'un GPU entier et de la fraction du GPU qu'occupe l'instance.

| Modèles et instances disponibles pour le concours de 2027 | | |
| :--- | :--- | :--- |
| Modèle / Instance | Fraction du GPU | UGR |
| **A100-40gb** | GPU entier ⇒ 100% | 4.0 |
| **A100-1g.5gb** | max(1g/7g, 5GB/40GB) ⇒ 14% | 0.6 |
| **A100-2g.10gb** | max(2g/7g, 10GB/40GB) ⇒ 28% | 1.1 |
| **A100-3g.20gb** | max(3g/7g, 20GB/40GB) ⇒ 50% | 2.0 |
| **H100-80gb** | GPU entier ⇒ 100% | 12.2 |
| **H100-1g.10gb** | max(1g/7g, 40GB/80GB) ⇒ 14% | 1.7 |
| **H100-2g.20gb** | max(2g/7g, 40GB/80GB) ⇒ 28% | 3.5 |
| **H100-3g.40gb** | max(3g/7g, 40GB/80GB) ⇒ 50% | 6.1 |
| **B200-180gb** | Whole GPU ⇒ 100% | 21.0 |

Remarque : Une instance GPU ayant le profil **1g** vaut un septième (1/7) d'un GPU A100 ou H100. Le profil **3g** tient compte de la quantité de mémoire additionnelle par **g**. Les profils **4g** ne sont pas disponibles sur nos grappes.

## Constance des allocations en UGR

* Dans le cadre du concours pour l'allocation de ressources, toute demande de GPU doit spécifier le modèle de GPU préféré pour le projet. Ensuite, dans le formulaire CCDB, la quantité d'unités GPU de référence (UGR) sera automatiquement calculée à partir de la quantité demandée de GPU-année par année de projet.
* Par exemple, si vous sélectionnez la ressource *narval-gpu* et demandez 13 GPU-année du modèle A100-40gb, la quantité correspondante en UGR serait de 13 * 4,0 = 52. Le comité d’allocation des ressources attribuerait alors jusqu'à 52 UGR en fonction du score de la proposition. Si votre allocation doit être déplacée vers une autre grappe, le comité attribuera des GPU-année à cette autre ressource tout en conservant la même quantité en UGR.

## Effet détaillé de l'utilisation des ressources sur la priorité

Le principe gouverneur dans notre façon de déterminer la priorité des tâches de calcul se base sur les ressources qu’une tâche rend **non disponibles aux autres utilisateurs** plutôt que sur les ressources effectivement utilisées.

Le cas de cœurs non utilisés qui influent sur le calcul des priorités se produit souvent lorsqu’une tâche est soumise en demandant plusieurs cœurs, mais n’en consomme effectivement qu’une partie à l’exécution. C’est le nombre de cœurs demandés par une tâche qui a une incidence sur la priorisation des prochaines tâches puisque la tâche bloque les cœurs non utilisés pendant son exécution.

Un autre cas fréquent de cœurs non utilisés se pose lorsqu’une tâche exige plus de mémoire que celle demandée pour un cœur. Sur une grappe où chaque cœur serait doté de 4Go de mémoire, une tâche qui demanderait un seul cœur et 8Go de mémoire bloquerait donc 2 cœurs et le deuxième cœur ne serait pas disponible pour les tâches des autres groupes de recherche

## Équivalents-cœurs utilisés par l'ordonnanceur

Un équivalent-cœur se compose d’**un cœur simple et d’une certaine quantité de mémoire**; pour le nommer, nous utilisons le terme *bundle*. En plus du cœur, le bundle contient aussi la mémoire considérée comme étant associée à ce cœur. 

Présentement, nos grappes offrent surtout des cœurs de 4Go puisque ceci est le ratio mémoire:cœur pour le type de noeuds le plus commun. L’utilisation des ressources par une tâche est comptabilisée à raison de 4Go par cœur, comme mentionné ci-dessus.

Le suivi des cibles s’avère relativement simple quand les ressources demandées sont des cœurs et des quantités de mémoire qui correspondent à un équivalent-cœur entier, plutôt qu’à une portion d’équivalent-cœur. Les choses se compliquent parce que l’utilisation de portions d’équivalents-cœur risque d’augmenter le pointage servant au calcul de la juste part du groupe de recherche. En pratique, la méthode appliquée résout le problème d'équité ou de perception d'équité, mais cette méthode n’est pas intuitive au début.

Dans les exemples qui suivent, la mémoire est de 4Go.

**Comptabilisation par équivalents-cœur**

Examinons le cas où nous avons un bundle composé de 1 cœur et 4Go de mémoire.

* Les cœurs sont comptabilisés si un groupe utilise plus de cœurs que de mémoire, c’est-à-dire plus que le ratio 1cœur/4Go.
  Dans l'exemple où l'on demande 2 cœurs et 2Go par cœur pour une mémoire totale de 4Go, la tâche exige 2 équivalents-cœur pour les cœurs, mais un seul bundle pour la mémoire. Pour calculer la priorité, l’ordonnanceur évalue la demande à 2 équivalents-cœurs.

* La mémoire est comptabilisée si un groupe utilise plus de mémoire que le ratio de 1 cœur/4Go.
  Dans l'exemple où l'on demande 2 cœurs et 5Go par cœur pour une mémoire totale de 10Go, la tâche exige 2.5 bundles pour les cœurs. Pour calculer la priorité, l’ordonnanceur évalue la demande à 2.5 équivalents-cœurs.

## Équivalents-UGR utilisés par l'ordonnanceur

L’utilisation des GPU et leurs ressources associées suit les mêmes principes que ceux décrits pour les équivalents-cœurs, sauf qu’une UGR est ajoutée au bundle avec de la mémoire et plusieurs cœurs. Ceci signifie que la comptabilisation de l’utilisation de la cible pour l’allocation de GPU doit inclure l’UGR. Tout comme le système de points utilisé dans l’expression de l’utilisation de la ressource en équivalents-cœurs, nous utilisons aussi un système de points pour les équivalents-UGR.

Le calcul de priorité se fait en fonction du nombre maximum de bundles UGR-coeurs-mémoire demandés. Examinons le cas où nous avons un bundle de 1 UGR, 3 cœurs et 4Go de mémoire.

* Les UGR sont comptabilisés si un groupe utilise plus de UGR que de cœurs OU de mémoire par bundle. Prenons l'exemple d'un usager demandant 2 GPU (de 1 UGR chacun), 3 cœurs et 4Go de mémoire. La tâche exige donc l'équivalent de 2 bundles pour les GPU, mais un seul pour les cœurs et la mémoire. Pour calculer la priorité, l’ordonnanceur évalue la demande à 2 équivalents-UGR. 

* Les cœurs sont comptabilisés si un groupe utilise plus de cœurs que de UGR OU plus de mémoire par bundle avec GPU. Si l'on demande 1 GPU de 1 UGR, 5 cœurs et 5Go, la requête exige donc 1.66 bundles avec GPU pour les cœurs, mais un seul bundle pour le GPU et 1.25 bundle pour la mémoire. Pour calculer la priorité, l’ordonnanceur évalue donc la demande à 1.66 équivalents-UGR.

* La mémoire est comptabilisée si un groupe utilise plus de mémoire que de UGR OU de cœurs par bundle avec GPU. Si l'on demande 1 GPU de 1 UGR, 2 cœurs et 6Go, la requête exige donc 1.5 bundle avec GPU pour la mémoire, mais un seul bundle pour les GPU et 0.66 pour les cœurs. Pour calculer la priorité, l’ordonnanceur évalue la demande à 1.5 équivalents-GPU.

* Sur la même grappe fictive, un bundle comprenant un GPU V100-32gb, 7.8 cœurs et 10.4 Go de mémoire vive vaudrait 2.6 équivalents-UGR.
* Sur la même grappe fictive, un bundle comprenant un GPU A100-40gb, 12 cœurs et 16 Go de mémoire vive vaudrait 4.0 équivalents-UGR.

### Ratios dans les bundles

Les différents bundles UGR-coeur-mémoire et GPU-coeur-mémoire des systèmes de l'Alliance ont les caractéristiques suivantes (un seul ratio par grappe) :

| Grappe | Cœurs par UGR | Mémoire par UGR (en GB) |
| :--- | :--- | :--- |
| [Fir](../software/fir.md) | 0.98 | 23.6 |
| [Narval](../clusters/narval.md) | 3.00 | 31.1 |
| [Nibi](../clusters/nibi.md) | 1.15 | 20.5 |
| [Rorqual](../clusters/rorqual.md) | 1.31 | 10.2 |
| [Trillium](../clusters/trillium.md) | 1.97 | 15.4 |

Caractéristiques des bundles

| Grappe | Modèle ou instance | UGR par GPU | Bundle par GPU | Recommendation par GPU |
| :--- | :--- | :--- | :--- | :--- |
| [Fir](../software/fir.md) | **H100-80gb** | **12.2** | **12 cœurs, 288GB** | **12 cœurs, 280GB** |
| | H100-1g.10gb | 1.74 | 1.7 cœurs, 41GB | 1 cœurs, 35GB |
| | H100-2g.20gb | 3.48 | 3.4 cœurs, 82GB | 3 cœurs, 70GB |
| | H100-3g.40gb | 6.1 | 6 cœurs, 144GB | 6 cœurs, 140GB |
| [Narval](../clusters/narval.md) | **A100-40gb** | **4.0** | **12 cœurs, 124.5GB** | **12 cœurs, 124GB** |
| | A100-1g.5gb | 0.57 | 1.7 cœurs, 17.7GB | 1 cœur, 15GB |
| | A100-2g.10gb | 1.14 | 3.4 cœurs, 35.4GB | 3 cœurs, 31GB |
| | A100-3g.20gb | 2.0 | 6.0 cœurs, 62.2GB | 6 cœurs, 62GB |
| [Nibi](../clusters/nibi.md) | **H100-80gb** | **12.2** | **14 cœurs, 250GB** | **14 cœurs, 250GB** |
| | H100-1g.10gb | 1.74 | 2 cœurs, 35.7GB | 2 cœurs, 31GB |
| | H100-2g.20gb | 3.48 | 4 cœurs, 71.4GB | 4 cœurs, 62GB |
| | H100-3g.40gb | 6.1 | 7 cœurs, 125GB | 6 cœurs, 124GB |
| [Rorqual](../clusters/rorqual.md) | **H100-80gb** | **12.2** | **16 cœurs, 124.5GB** | **16 cœurs, 124GB** |
| | H100-1g.10gb | 1.74 | 2.3 cœurs, 17.7GB | 2 cœurs, 15GB |
| | H100-2g.20gb | 3.48 | 4.5 cœurs, 35.4GB | 4 cœurs, 31GB |
| | H100-3g.40gb | 6.1 | 8 cœurs, 62.2GB | 8 cœurs, 62GB |
| [Trillium](../clusters/trillium.md) | **H100-80gb** | **12.2** | **24 cœurs, 188GB** | **24 cœurs, 188GB** |
| | **B200-180gb** | **21.0** | **12 cœurs, 250GB** | **12 cœurs, 250GB** |

**Remarque :** Si l'ordonnanceur établit la priorité sur la base de l'utilisation calculée avec les bundles, une demande de plusieurs GPU sur un même nœud doit aussi tenir compte des ratios physiques.

## Visionner l'utilisation des ressources dans le portail

Le portail [portal.alliancecan.ca/slurm](https://portal.alliancecan.ca/slurm) offre une interface qui montre l'utilisation des ressources par les tâches soumises sur nos grappes nationales. Par défaut, la vue initiale affiche les jours CPU utilisés par tous vos projets sur une grappe quelconque. Si vous n'utilisez pas cette grappe, le message *No Data or usage too small to have a meaningful plot* est affiché. Pour modifier les données affichées, sélectionnez des options dans les panneaux de gauche :
* Select system and dates
* Parameters
* SLURM account 

## Utilisation par un compte particulier

Si vous avez accès à plusieurs [comptes Slurm](running_jobs.md#comptes-et-projets), sélectionnez celui qui vous intéresse dans la liste sous *SLURM account--->Select user’s account*. Si *Select user’s account* est vide, la vue montre l'utilisation faite par tous vos comptes sur la grappe sélectionnée et au cours de la période spécifiée. Le menu déroulant *Select user’s account* liste tous les comptes pour lesquels des tâches ont été exécutées au cours de la période. Les autres comptes auxquels vous avez accès mais qui n'ont pas utilisé la grappe sélectionnée au cours de la période spécifiée sont aussi listés; cependant, puisque ces comptes ne généreront pas de graphique, ils sont grisés et ne peuvent pas être sélectionnés. Lorsque vous sélectionnez un seul compte de projet, le graphique est mis à jour et les détails du compte sont affichés dans le panneau *Allocation Information*. La hauteur de chaque barre correspond à la mesure de ce jour (par exemple, les jours pour les équivalents CPU) pour tous les utilisateurs du compte dans le système sélectionné. L'utilisation par les sept principaux utilisateurs est représentée par une couleur spécifique à chacun. La couleur grise sur laquelle les autres couleurs sont empilées représente l'utilisation par tous les autres utilisateurs. Vous pouvez parcourir le graphique avec les outils [Plotly](https://plotly.com/graphing-libraries/) (zoom, panorama, etc.) dont les icônes apparaissent en haut à droite quand votre souris survole le graphique. Vous pouvez également utiliser la légende sur le côté droit pour manipuler l'affichage. Cliquez sur un des éléments pour le cacher ou le montrer de nouveau. Double-cliquer sur un élément cache ou montre tous les autres éléments.

## Options de la légende

La légende propose des options d'affichage, plus précisément, des variables supplémentaires qui peuvent être activées ou désactivées. Outre l'affichage de la couleur de chaque utilisateur, la légende permet d'afficher l'utilisation brute SLURM, les parts brutes SLURM, l'allocation CCDB, les ressources en attente pour les tâches en file d'attente et le total quotidien. L'utilisation brute SLURM (*SLURM Raw Usage*) et les parts brutes SLURM (*SLURM Raw Shares*) sont obtenues à partir des parts pour chaque compte sur les grappes. L'allocation (*CCDB allocation*) correspond à la représentation des parts brutes SLURM dans le profil du compte dans CCDB. Les fines barres grises des colonnes des ressources en attente pour les tâches en file d'attente (*Queued jobs*) représentent la quantité de ressources pour les tâches dans la file d'attente, par jour. Le texte en haut de chaque barre indique le total quotidien par tous les utilisateurs pour la journée. Un simple clic sur un élément de la légende permet de l'activer ou le désactiver. Un double-clic permet d'activer ou de désactiver tous les autres éléments.

## Cible d'allocation et ressources en attente

Lorsqu'un seul compte a été sélectionné, les parts brutes Slurm sont affichées sous forme d'une ligne rouge horizontale. Elles peuvent être cachées ou montrées de nouveau en cliquant sur *Display allocation target by default* dans le panneau *Parameters*, ou sur *SLURM Raw Shares* dans la légende à droite de l'image. 

Pour faire afficher l'utilisation des ressources demandées pour les tâches en attente, cliquez sur *Queued jobs* dans la légende en haut à droite.

## Options graphiques

Les options natives de Plotly apparaissent en haut à droite lorsque le pointeur de la souris survole le graphique. Les icônes *Download plot as a png*, *Zoom*, *Pan*, *Box Select*, *Lasso Select*, *Zoom in*, *Zoom out*, *Autoscale* et *Reset axes* permettent de modifier la sélection et l'échelle. Lorsque vous survolez une partie de la barre, un texte indique le nom de l'utilisateur, la journée et la quantité d'utilisation de l'élément pointé (notez que cela montre la quantité d'utilisation pour l'utilisateur spécifique et non la somme pour les utilisateurs pour cette journée).

## Parts brutes et utilisation brute par défaut

Les parts brutes SLURM d'un compte d'allocation rrg-* ou rpp-* sont une ligne droite correspondant à l'allocation de ressources du compte sur la grappe. Pour les comptes par défaut, les parts brutes SLURM évoluent dans le temps en fonction du nombre de comptes actifs sur la grappe. Tracer les parts brutes SLURM d'un compte par défaut sur une grappe spécifique permet de déterminer facilement l'utilisation attendue d'un compte par défaut sur cette grappe.

L'utilisation brute SLURM est une mesure utilisée par l'ordonnanceur pour déterminer la priorité des comptes. inflationary. Elle correspond à la somme cumulée de l'utilisation des comptes en unités de facturation, plus une période de décroissance. Tracer l'utilisation brute SLURM d'un compte permet d'évaluer l'influence de l'utilisation passée sur la priorité du compte au fil du temps. En règle générale, si l'utilisation brute SLURM est 10 fois supérieure aux parts brutes SLURM, l'utilisation du compte est équivalente à sa part cible (par exemple, le taux d'utilisation que la planification vise à maintenir pour le compte).

## Grappe et dates de début et de fin

Le menu déroulant *Système* montre les grappes actives qui utilisent l'ordonnanceur Slurm. Vous pouvez utiliser les champs *Start date (incl.)* et *End date (incl.)* pour indiquer un intervalle de temps; l'entrée d'une date de fin dans le futur fera afficher une projection de l'utilisation. Le résultat montrera les tâches en cours d'exécution (R pour *running*) et en attente (PD pour *pending*), pour la durée demandée.

## Projection de l'utilisation

L'entrée d'une date de fin dans le futur fait afficher une bande rouge verticale qui délimite les résultats de la projection. Nous supposons ici que chacune des tâches en cours sera exécutée à l'intérieur de la limite de temps demandée. Dans le cas des tâches en attente, nous supposons que chacune commencera à la date de fin demandée (c'est-à-dire maintenant) et se poursuivra pour la durée demandée. Le résultat n'est aucunement une prévision des événements qui pourraient se produire.

## Métriques, sommation et tâches en cours d'exécution

Dans le menu déroulant *Metric* vous pouvez sélectionner parmi les indicateurs suivants : CPU, équivalent-CPU, UGR, équivalent-UGR, mémoire, comptabilisation, GPU et tous les modèles de GPU disponibles sur la grappe sélectionnée. 

Le menu déroulant *Summation* permet de basculer entre *Total* et *Running total*. Si vous sélectionnez *Total*, chaque barre représente l'utilisation totale pour cette journée. Si vous sélectionnez *Running total*, chaque barre représente la somme de l'utilisation pour cette journée plus tous les jours précédents jusqu'au début de la période spécifiée. Si la case *Display allocation target by default* est réglée à *Yes*, elle est ajustée de la même manière pour afficher le total cumulé de l'utilisation cible.

Dans le menu *Include running jobs*, cliquez sur *No* pour faire afficher l'utilisation par les tâches terminées et sur *Yes* pour inclure l'utilisation par les tâches en cours.

## Total cumulé

Le graphique montre comment un compte s'écarte de sa part cible dans la période sélectionnée. Les valeurs utilisées sont la somme cumulée sur plusieurs jours à partir de la vue de sommation totale de l'utilisation et la cible d'allocation. Lorsqu'une tâche soumise demande plus que la part cible du compte, on s'attend que la somme cumulée de l'utilisation oscille au-dessus et en dessous de la part cible si l'ordonnanceur gère correctement le principe de la juste part. Étant donné que l'ordonnanceur utilise une période de décroissance pour l'utilisation passée, un bon intervalle pour déterminer sa performance dans le maintien de la juste part est de faire afficher les 30 derniers jours.

## Visionner l'utilisation des ressources dans CCDB

CCDB n'offre plus cette fonctionnalité; vous pouvez toutefois trouver l'information dans [ce portail de l'Alliance](https://portal.alliancecan.ca/slurm) (voir [ci-dessus](#visionner-lutilisation-des-ressources-dans-le-portail)).