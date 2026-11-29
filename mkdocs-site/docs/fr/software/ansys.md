---
title: "Ansys/fr"
slug: "ansys"
lang: "fr"

source_wiki_title: "Ansys/fr"
source_hash: "11175db580f268f11617bf3389c1c3fd"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:29:23.661778+00:00"

tags:
  - software

keywords:
  - "utilisation des ressources"
  - "versions de module Ansys"
  - "384 cœurs"
  - "serveur Ansys"
  - "ANSYSLMD_LICENSE_FILE"
  - "Workbench"
  - "Ansys"
  - "fichier de licence Ansys"
  - "FilePath"
  - "grappes"
  - "XoverSSH"
  - "sbatch scriptname"
  - "c630"
  - "installation de la version"
  - "module load ansys/2024R1"
  - "license1.computecanada.ca"
  - "documentation Ansys"
  - "lmutil"
  - "billet d'assistance"
  - "licence SHARCNET"
  - "licences anshpc"
  - "licence Ansys"
  - "pkill -9 -e -u $USER -f \"ansys\""
  - "avertissements"
  - "AdditiveWizard.wbex"
  - "licence"
  - "Save (Overwrite=False)"
  - "Ansys license usage"
  - "extensions nécessaires"
  - "roberpj"
  - "demande d'installation"
  - "service pack 3"
  - "FLEXPORT"
  - "limites de licence"
  - "tests de scalabilité"
  - "license3.sharcnet.ca"
  - "lmutil lmstat"
  - "c627"
  - "~/.licenses/ansys.lic"
  - "serveur de licence"
  - "version initiale"
  - "ports VENDPORT"
  - "YOURPROJECT.wbpj"
  - "Job Wall-clock time"
  - "nombre de licences"
  - "fichier de relecture"
  - "Exécuter Additive"
  - "licences additionnelles"
  - "service pack"
  - "Total of 1986 licenses issued"
  - "Additive Manufacturing extension ACT"
  - "désinstaller"
  - "pare-feu du serveur local"
  - "Gestionnaire d'extensions"
  - "ports FLEXPORT"
  - "module load ansys"
  - "plateformes prises en charge"
  - "Total of 1600 licenses in use"
  - "compatibilité des versions"
  - "YOURPROJECT_files"
  - "adresses IP"

questions:
  - "Quels sont les prérequis légaux et techniques pour accéder à la suite Ansys sur les grappes de calcul ?"
  - "Comment créer et configurer le fichier ~/.licenses/ansys.lic pour indiquer le serveur de licence ?"
  - "Quelles démarches supplémentaires sont nécessaires si le pare‑feu entre le serveur de licences local et les grappes n’est pas encore configuré ?"
  - "Quels ports le pare‑feu du serveur local doit‑il ouvrir pour autoriser les connexions des adresses IP indiquées ?"
  - "Quelle vérification doit‑on effectuer sur la ligne « SERVER <servername> <host id> <lmgrd port> » du fichier de licence Ansys ?"
  - "À qui faut‑il transmettre les adresses IP et quelles informations complémentaires doivent être demandées à cet administrateur ?"
  - "Quelle commande permet de vérifier que le fichier ansys.lic est correctement configuré et fonctionnel sur le serveur de licence ?"
  - "Comment la compatibilité des versions d’Ansys influence‑t‑elle la possibilité de charger et d’exécuter des simulations créées avec des versions antérieures ou ultérieures ?"
  - "Comment les modules Ansys sont‑ils nommés lorsqu’un service pack est installé à partir d’Ansys 2024, et comment charger un module avec un service pack spécifique ?"
  - "Comment charger la version la plus récente du module Ansys et pourquoi certains groupes pourraient‑ils préférer rester sur un service pack antérieur ?"
  - "Quelles sont les conditions d’utilisation ainsi que les limites (nombre de tâches simultanées, cœurs, restrictions commerciales) de la licence SHARCNET Ansys ?"
  - "Que doit‑on faire si une tâche échoue à cause d’une surcharge de licences ou si l’on a besoin de plus de cœurs que la limite de 384 cœurs autorisée ?"
  - "Comment charger la version initiale d’Ansys 2024 sans aucun service pack ?"
  - "Quelle commande utilise‑t‑on pour charger un module avec un service pack précis, comme le service pack 3 ?"
  - "Que se passe‑t‑il lorsqu’un service pack est déjà disponible au moment de l’installation d’une nouvelle version ?"
  - "Quelle procédure faut‑il suivre pour soumettre à nouveau manuellement une tâche à la file d’attente ?"
  - "Que doit‑on faire si l’on a besoin de plus de 384 cœurs pour ses travaux ?"
  - "Comment demander l’achat ou la réservation de licences additionnelles lorsqu’il n’y a pas de serveur Ansys disponible dans son établissement ?"
  - "Quel fichier et quelle variable d'environnement faut‑il configurer pour utiliser la licence SHARCNET sur les grappes ?"
  - "Quelle commande permet d’afficher le nombre de licences Ansys utilisées par votre nom d’utilisateur ainsi que le total des licences utilisées par tous les utilisateurs ?"
  - "Dans l’exemple donné, comment le nombre total de licences utilisées est‑il calculé pour les deux tâches Fluent et quelles options l’utilisateur a‑t‑il lorsque la licence disponible n’est pas suffisante pour lancer une tâche de 400 cœurs ?"
  - "How many total licenses are issued for anshpc and how many of them are currently in use?"
  - "Which user is listed as using licenses, and on which compute nodes (c630 and c627) are those licenses allocated?"
  - "What are the start times, number of licenses allocated, and process IDs (PIDs) for each of the listed license sessions?"
  - "1. Quels sont les nombres totaux de licences émises et actuellement utilisées pour chaque module Ansys mentionné (cfd_base, cfd_preppost, cfd_preppost_pro, cfd_solve_level1, cfd_solve_level2, elec_solve_hfss, elec_solve_level1, elec_solve_level2) ?"
  - "2. Quelles étapes recommandez‑vous pour libérer des licences Ansys bloquées lorsqu’un processus Ansys ne se termine pas correctement sur un poste de travail ou un nœud de calcul ?"
  - "3. Quelles sont les procédures nécessaires pour configurer le fichier « ~/.licenses/ansys.lic », activer l’extension ACT d’Ansys Additive Manufacturing et gérer les extensions inutiles sur les différents nœuds du cluster ?"
  - "Quelles sont les étapes à suivre pour chaque version de module Ansys sur chaque grappe où l’extension sera utilisée ?"
  - "Comment installer les extensions requises pour votre projet sur les grappes, conformément aux instructions décrites ?"
  - "Que faut‑il faire lorsqu’on reçoit des avertissements indiquant que des extensions inutiles, telles qu’ANSYSMotion, sont manquantes ?"
  - "Quelles sont les étapes à suivre pour télécharger, installer et charger l’extension AdditiveWizard.wbex dans l’interface Workbench d’Ansys ?"
  - "Comment lancer une tâche Additive Manufacturing en mode OnDemand, vérifier l’utilisation des ressources et gérer les processus Ansys persistants ?"
  - "Quels sont les préparatifs requis (ré‑ouverture du projet, script Slurm, gestion des points de conception, etc.) avant de soumettre un travail Additive sur une grappe ?"
  - "1. Pourquoi faut‑il remplacer `<code>Save(Overwrite=True)</code>` par `<code>Save(Overwrite=False)</code>` dans le script ?"
  - "2. Quelle procédure doit‑on suivre pour sauvegarder une copie du fichier `YOURPROJECT.wbpj` et du répertoire `YOURPROJECT_files` avant chaque exécution ?"
  - "3. Comment peut‑on réutiliser un même fichier de relecture dans plusieurs répertoires en modifiant le paramètre interne `<code>FilePath</code>` ?"
  - "Comment surveiller l’utilisation des ressources d’une tâche Ansys en cours d’exécution sur les nœuds de calcul ?"
  - "Quelle méthode est conseillée pour réaliser des tests de scalabilité en doublant le nombre de cœurs tout en observant le temps d’horloge du job ?"
  - "Quelles sont les étapes, avantages et limites de l’exécution d’applications Ansys avec affichage X redirigé via SSH sur un nœud de calcul ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Ansys est une suite logicielle de conception et de simulation 3D. La suite comprend des applications comme [Ansys Fluent](https://www.ansys.com/products/fluids/ansys-fluent) et [Ansys CFX](https://www.ansys.com/products/fluids/ansys-cfx).

Référez-vous aussi à :
*   Ansys en mode graphique
*   Soumettre des tâches en lot Ansys

## Licence

La suite Ansys est hébergée sur nos grappes, mais nous n'avons pas de licence qui permette un accès généralisé. Toutefois, plusieurs établissements, facultés et départements possèdent des licences qui peuvent être utilisées sur nos grappes; vérifiez l'aspect légal de leur utilisation. Pour ce qui est de l'aspect technique, nos nœuds de calcul doivent pouvoir communiquer avec votre serveur de licence. Si ce n'est pas déjà fait, notre équipe technique coordonnera ceci avec votre gestionnaire de licence. Quand tout sera en place, vous pourrez charger le module Ansys qui localisera de lui-même la licence. En cas de difficulté, communiquez avec le [soutien technique](../support/technical_support.md).

### Configurez votre propre fichier de licence

Notre module Ansys cherche l'information sur la licence à différents endroits, dont votre répertoire `/home`. Pour indiquer votre propre serveur de licence, créez un fichier nommé `~/.licenses/ansys.lic` qui contient la ligne ci-dessous, où vous remplacez `FLEXPORT` et `LICSERVER` par les valeurs réelles de votre serveur.

```file: ~/.licenses/ansys.lic
setenv("ANSYSLMD_LICENSE_FILE", "**FLEXPORT**@**LICSERVER**")
```

Les valeurs correspondant au serveur de licence SHARCNET se trouvent dans le tableau ci-dessous.

| Licence   | Système/Grappe         | LICSERVER                | FLEXPORT | REMARQUES |
| :-------- | :--------------------- | :----------------------- | :------- | :-------- |
| SHARCNET  | Nibi/Fir/Narval/Rorqual/Trillium | `license1.computecanada.ca` | `1055`   | en fonction |

#### Serveurs de licence locaux

Avant que le serveur de licence de votre établissement puisse être utilisé avec nos grappes, les pare-feu des deux parties doivent être configurés. Dans plusieurs cas, ce travail est déjà fait; suivez les directives dans *Prêt à utiliser* ci-dessous. Autrement, référez-vous à *Étapes additionnelles*.

##### Prêt à utiliser

Pour utiliser un serveur de licences Ansys local de votre établissement dont les connexions réseau/pare-feu sont déjà configurées pour nos grappes, contactez votre administrateur de serveur de licence Ansys et obtenez les deux renseignements suivants :

1.  le numéro de port flexible Ansys configuré (`FLEXPORT`), généralement `1055`,
2.  le nom d'hôte complet (`LICSERVER`) du serveur de licence.

Configurez ensuite votre fichier `~/.licenses/ansys.lic` en y insérant les valeurs de `FLEXPORT` et `LICSERVER` dans le modèle `FILE: ansys.lic` ci-dessus.

##### Étapes additionnelles

Pour utiliser un serveur de licence Ansys local avec une de nos grappes dont la connexion réseau/pare-feu n'a jamais été configurée, vous devrez également obtenir les informations suivantes auprès de votre administrateur de serveur Ansys :

3.  le numéro de port fournisseur Ansys (`VENDPORT`) configuré statiquement.

Envoyez les éléments 1 à 3 par courriel au [soutien technique](../support/technical_support.md) en précisant la grappe sur laquelle vous souhaitez exécuter des tâches Ansys. Un administrateur système de l'Alliance ouvrira alors le pare-feu sortant de la grappe (au besoin) afin que les demandes d'obtention de licences puissent atteindre votre serveur depuis les nœuds de calcul de la grappe. Une plage d'adresses IP (appelées nœuds NAT) vous sera ensuite communiquée. Transmettez ces adresses IP à votre administrateur réseau local et demandez-lui d'ouvrir les ports `FLEXPORT` et `VENDPORT` du pare-feu du serveur local pour autoriser les connexions pour toutes ces adresses. Demandez également à l'administrateur de vérifier que la ligne contenant `` `SERVER <servername> <host id> <lmgrd port>` `` qui se trouve en haut du fichier de licence Ansys contient soit `LICSERVER`, soit `IP_ADDRESS` pour la valeur `<servername>`, car celle-ci doit être lisible par la grappe distante.

### Obtenir une licence

Pour vérifier si `ansys.lic` est bien configuré et fonctionne correctement avec votre serveur de licence, exécutez la séquence de commandes suivantes sur la grappe où vous voulez soumettre des tâches.

```bash
cd /tmp
salloc --time=1:0:0 --mem=1000M --account=def-YOURUSERID
module load StdEnv/2023; module load ansys/2025R2.04
$EBROOTANSYS/v$(echo ${EBVERSIONANSYS:2:2}${EBVERSIONANSYS:5:1})/licensingclient/linx64/lmutil lmstat -c $ANSYSLMD_LICENSE_FILE | grep "ansyslmd: UP" 1> /dev/null || echo Success && echo Fail
```

`Success` indique que la licence devrait pouvoir soumettre des tâches à la file d'attente.
`Fail` indique un problème dans la configuration et les tâches vont probablement échouer.

En cas de problème d'obtention de licence auprès du serveur Ansys, le message suivant apparaîtra dans les fichiers de sortie Slurm lorsque des tâches Fluent sont lancées par des scripts Slurm en file d'attente *OU* lorsque Fluent est lancé de manière interactive, en procédant comme suit :

```bash
fluent -g 2d -n 2
```

```text
Connected License Server List: <Shared_Web_License_Server>
Hit return to exit.
```

## Compatibilité des versions

Les simulations Ansys sont typiquement compatibles avec des versions postérieures, mais **ce n'est pas le cas** avec les versions antérieures. Ceci signifie que des simulations faites avec une version moins récente d'Ansys devraient pouvoir être chargées et exécutées sans problème avec une version plus récente. Par exemple, une simulation créée et sauvegardée avec `ansys/2022R2` devrait fonctionner avec `ansys/2023R2`, mais **pas dans l'autre sens**. Il est toujours possible de lancer une simulation créée avec une version antérieure, mais il est fort possible que la simulation plante ou que vous obteniez des messages d'erreur. Quant aux simulations Fluent, si vous ne vous souvenez pas du numéro de la version Ansys que vous avez utilisée pour créer le fichier cas, vous trouverez des indices avec les lignes suivantes.

```bash
grep -ia fluent combustor.cas
```

```text
   (0 "fluent15.0.7  build-id: 596")
```

```bash
grep -ia fluent cavity.cas.h5
```

```text
   ANSYS_FLUENT 24.1 Build 1018
```

### Plateformes prises en charge

Ansys fournit des informations détaillées sur la [compatibilité des plateformes](https://www.ansys.com/it-solutions/platform-support/previous-releases), notamment la compatibilité logicielle et matérielle, pour la version actuelle et les versions précédentes. Ceci est particulièrement utile, car on y trouve les logiciels compatibles sous Windows mais pas sous Linux, et donc pas sur l'Alliance (par exemple Spaceclaim).

### Nouveautés

Vous trouverez des informations sur la [dernière version d'Ansys](https://www.ansys.com/products/release-highlights), `Ansys 2026 R1` en date de mai 2026. Les articles relatifs aux versions précédentes sont accessibles sur la [page Ansys](https://www.ansys.com/blog) en faisant défiler la page jusqu'à la barre de recherche FILTERS. Saisir par exemple `What’s New Fluent 2024 gpu` devrait afficher un document contenant les dernières informations sur la prise en charge des GPU par cette version.

### Correctifs

À partir d'Ansys 2024, un module Ansys distinct sera identifié avec une décimale et deux chiffres après le numéro de version, chaque fois qu'un *service pack* est installé pour la version initiale. Par exemple, la version initiale pour 2024 sans aucun *service pack* peut être chargée en exécutant `module load ansys/2024R1` tandis qu'un module avec le *service pack* 3 peut être chargé avec `module load ansys/2024R1.03`. Si un *service pack* est déjà disponible au moment où une nouvelle version doit être installée, il est fort probable que seul un module pour ce numéro de *service pack* sera installé, à moins qu'une demande soit faite pour l'installation de la version initiale.

La plupart du temps, vous voudrez probablement charger la dernière version du module équipé du dernier *service pack* installé en exécutant simplement `module load ansys`. Bien qu'il ne soit pas prévu que les *service packs* aient un impact sur les résultats numériques, les modifications qu'ils apportent sont importantes et donc si des calculs ont déjà été effectués avec la version initiale ou un *service pack* antérieur, certains groupes préféreront peut-être continuer à l'utiliser. Le fait d'avoir des modules distincts pour chaque *service pack* rend cela possible. À partir d'Ansys 2024R1, une description détaillée de ce que fait chaque *service pack* se trouve dans la [documentation officielle](https://storage.ansys.com/staticfiles/cp/Readme/release2024R1/info_combined.pdf); les versions futures pourront probablement être consultées de la même manière en modifiant le numéro de version contenu dans le lien.

## Particularités selon le site d'utilisation

### Licence SHARCNET

La licence Ansys de SHARCNET est gratuite pour une utilisation académique par les chercheurs et chercheuses de l'Alliance sur les systèmes de l'Alliance. Le logiciel installé n'a pas de limites de solveur ou de géométrie. La licence SHARCNET peut uniquement être utilisée à des fins de **recherche universitaire publiable**; la production de résultats à des fins commerciales privées est strictement interdite, [comme stipulé par la licence](https://ansys.synopsys.com/legal/terms-and-conditions/academic-usage). La licence Ansys a été mise à niveau selon la *Multiphysics Campus Solution* en mai 2020 et inclut les produits suivants : HF, EM, *Electronics HPC*, *Mechanical* et CFD [comme décrit ici](https://www.ansys.com/academic/educator-tools/academic-product-portfolio). *Rocky* et LS-DYNA sont aussi maintenant inclus dans la licence SHARCNET. Lumerical, acquis par Ansys en 2020, n'est pas disponible en ce moment, mais est installé avec les modules Ansys récents et peut donc être utilisé avec d'autres serveurs Ansys configurés en conséquence. SpaceClaim sous Linux n'est pas installé sur nos systèmes, mais peut techniquement être utilisé avec la licence SHARCNET.

!!! note "Recommandation"
    Il est recommandé d'effectuer des tests de scalabilité avant de lancer de longues tâches afin de déterminer la taille optimale de ces tâches. Ceci permettra d'utiliser au mieux les licences et le matériel limités, et de minimiser la durée totale d'exécution et de démarrage. Les tâches parallèles n'atteignant pas au moins 50% d'utilisation du CPU seront probablement signalées par le système, ce qui entraînera une intervention d'un membre de notre équipe.

#### Limites

La licence SHARCNET Ansys est attribuée selon le principe du premier arrivé, premier servi. Elle permet d'exécuter simultanément un maximum de 5 tâches, utilisant jusqu'à 384 cœurs `anshpc` répartis sur l'ensemble des grappes. Par exemple, il est possible d'exécuter simultanément 2 tâches sur les 192 cœurs d'un nœud entier (puisqu'un nœud de calcul type possède 192 cœurs) ou encore exécuter jusqu'à 5 tâches simultanément sur 80 cœurs (puisque chaque tâche obtient par défaut 4 licences additionnelles par cœur `anshpc`). Notez cependant que la licence SHARCNET est surutilisée; il est donc possible qu'une tâche échoue au démarrage si la totalité (ou la quasi-totalité) des 1 986 licences `anshpc` du pool de licences SHARCNET est utilisée. Dans ce cas, une explication sera donnée dans un message d'erreur paraissant tout en bas du fichier de sortie de l'ordonnanceur Slurm, avant que la tâche se termine. Cette situation se présente rarement; vous devrez alors soumettre manuellement votre tâche à nouveau à la file d'attente. Si vous avez besoin de plus de 384 cœurs pour vos travaux, demandez si votre établissement dispose d'une licence pour utiliser davantage de cœurs. Si votre établissement n'a pas de serveur Ansys, ouvrez un [billet d'assistance](../support/technical_support.md) pour demander l'achat de licences additionnelles; ces licences seront alors réservées à l'usage exclusif de votre groupe. Si plusieurs demandes sont formulées, la licence SHARCNET pourrait être modifiée pour que les limites soient augmentées.

#### Fichier de licence

Depuis février 2026, le serveur `license3.sharcnet.ca` n'est plus en fonction. Pour utiliser la licence de SHARCNET sur une de nos grappes, configurez votre fichier `ansys.lic` comme suit :

```bash
[username@cluster:~] cat ~/.licenses/ansys.lic
setenv("ANSYSLMD_LICENSE_FILE", "1055@license1.computecanada.ca")
```

#### Licences utilisées

Pour afficher le nombre de licences Ansys utilisées par votre nom d'utilisateur et le nombre total de licences utilisées par tous les utilisateurs, exécutez :

```bash
ssh nibi.alliancecan.ca
module load ansys
$EBROOTANSYS/v$(echo ${EBVERSIONANSYS:2:2}${EBVERSIONANSYS:5:1})/licensingclient/linx64/lmutil \
lmstat -c $ANSYSLMD_LICENSE_FILE -a | grep "Users of\|$USER" | grep -v " Total of 0 licenses in use"
```

#### Exemple

Prenons l'exemple d'un utilisateur qui soumet une tâche Fluent de 8 cœurs et une autre de 32 cœurs. Une fois les deux tâches lancées, l'utilisateur exécute la commande `lmutil` et le résultat ci-dessous est généré. On constate que les deux tâches utilisent un total de (8-4)+(32-4)=32 licences `anshpc`. Par conséquent, le nombre total de licences passe de 1568 à 1600, ne laissant disponibles que (1986-1600)=386 licences pour les tâches supplémentaires soumises par d'autres. Ainsi, si une tâche parallèle à 400 cœurs tente de démarrer à ce moment-là, elle échouera, car (400-4)=396 licences `anshpc` seraient nécessaires. L'utilisateur a deux options : soit attendre qu'un nombre suffisant de licences se libère, soit réduire la taille de la tâche à 390 cœurs ou moins et la soumettre à nouveau immédiatement. Cet exemple porte sur la fonctionnalité `anshpc` car elle est surchargée pour permettre à tout utilisateur de soumettre le plus gros travail possible, mais il montre également que le nombre réel de licences disponibles par utilisateur peut parfois être bien inférieur à la limite suggérée de 512 par utilisateur.

````text
[l2(nibi):~] sq
            JOBID     USER        ACCOUNT           NAME  ST  TIME_LEFT NODES CPUS MIN_MEM NODELIST (REASON) 
         10161023  roberpj   cc-debug_cpu script-flu-int   R    2:57:19     4    8     N/A      4G c[630-633] (None) 
         10161033  roberpj   cc-debug_cpu script-flu-int   R    2:58:25    16   32     N/A      4G c[627-628,630-633,637,642,645,655,657,662,665,667,669,682] (None) 
[l2(nibi):~]
[l2(nibi):~] module load ansys
[l2(nibi):~]
[l2(nibi):~] $EBROOTANSYS/v$(echo ${EBVERSIONANSYS:2:2}${EBVERSIONANSYS:5:1})/licensingclient/linx64/lmutil  \
             lmstat -c $ANSYSLMD_LICENSE_FILE -a | grep "Users of\|$USER" | grep -v " Total of 0 licenses in use"
Users of anshpc:  (Total of 1986 licenses issued;  Total of 1600 licenses in use)
   roberpj c630 c630.nibi.sharcnet 1238925 (v2025.0506) (license1.computecanada.ca/1055 2579), start Wed 3/11 16:46, 4 licenses, PID: 1239140 
   roberpj c627 c627.nibi.sharcnet 509821 (v2025.0506) (license1.computecanada.ca/1055 5716), start Wed 3/11 16:48, 28 licenses, PID: 510058 
Users of cfd_base:  (Total of 275 licenses issued;  Total of 19 licenses in use)
   roberpj c630 c630.nibi.sharcnet 1238925 (v2025.0506) (license1.computecanada.ca/1055 10327), start Wed 3/11 16:46, PID: 1239140 
   roberpj c627 c627.nibi.sharcnet 509821 (v2025.0506) (license1.computecanada.ca/1055 7171), start Wed 3/11 16:47, PID: 510058 
Users of cfd_preppost:  (Total of 275 licenses issued;  Total of 1 license in use)
Users of cfd_preppost_pro:  (Total of 275 licenses issued;  Total of 1 license in use)
Users of cfd_solve_level1:  (Total of 275 licenses issued;  Total of 18 licenses in use)
   roberpj c630 c630.nibi.sharcnet 1238925 (v2025.0506) (license1.computecanada.ca/1055 7994), start Wed 3/11 16:46, PID: 1239140 
   roberpj c627 c627.nibi.sharcnet 509821 (v2025.0506) (license1.computecanada.ca/1055 6200), start Wed 3/11 16:47, PID: 510058 
Users of cfd_solve_level2:  (Total of 275 licenses issued;  Total of 18 licenses in use)
   roberpj c630 c630.nibi.sharcnet 1238925 (v2025.0506) (license1.computecanada.ca/1055 10520), start Wed 3/11 16:46, PID: 1239140 
   roberpj c627 c627.nibi.sharcnet 509821 (v2025.0506) (license1.computecanada.ca/1055 375), start Wed 3/11 16:47, PID: 510058 
Users of elec_solve_hfss:  (Total of 275 licenses issued;  Total of 1 license in use)
Users of elec_solve_level1:  (Total of 275 licenses issued;  Total of 1 license in use)
Users of elec_solve_level2:  (Total of 275 licenses issued;  Total of 1 license in use)
````

!!! tip "Gestion des licences en cas d'interruption"
    Il peut arriver, quoique rarement, que la commande de requête de licence révèle que certaines licences Ansys sont encore utilisées de manière inattendue par votre nom d'utilisateur sur un poste de travail ou un nœud de calcul. Cela se produit par exemple si un programme Ansys exécuté sur un poste de travail distant n'a pas été arrêté correctement, laissant ainsi des processus actifs, ou si un programme Ansys plante sur un nœud de calcul d'une grappe dans une session `salloc` exécutée de manière interactive en ligne de commande, laissant là encore des processus Ansys actifs. Pour mettre fin à tous les processus Ansys potentiellement responsables, fermez le bureau, annulez la session (appelez `salloc`), ou ouvrez simplement une fenêtre de terminal sur le nœud concerné et exécutez la commande `pkill -9 -e -u $USER -f "ansys"`. Toutes les licences Ansys qui étaient ouvertes devraient être immédiatement restituées au serveur de licences SHARCNET et redevenir disponibles pour vous ou d'autres utilisateurs.

## Fabrication additive

Configurez d'abord votre fichier `~/.licenses/ansys.lic` pour l'orienter vers le serveur de licence où se trouve une licence valide pour Ansys Mechanical. Vous devez faire ceci sur tous les systèmes où vous utiliserez le logiciel.

### Activer la fabrication additive

Nous décrivons ici comment obtenir l'extension ACT d'Ansys Additive Manufacturing (Fabrication additive) pour l'utiliser dans votre projet. Les étapes suivantes doivent être effectuées pour chaque version de module Ansys sur chacune des grappes où l'extension sera utilisée. Les extensions nécessaires à votre projet doivent aussi être installées sur la ou les grappes, tel que décrit ci-dessous. Si vous recevez des avertissements à l'effet que des extensions dont vous n'avez pas besoin sont manquantes, par exemple ANSYSMotion, désinstallez-les à partir de votre projet.

#### Télécharger l'extension

*   Téléchargez `AdditiveWizard.wbex` à partir de [https://catalog.ansys.com/](https://catalog.ansys.com/).
*   Téléchargez `AdditiveWizard.wbex` sur la grappe où vous allez l'utiliser.

#### Lancer Workbench

*   Voir la section *Workbench* dans Ansys en mode graphique.
*   Dans l'interface Workbench, ouvrez votre fichier de projet avec *Fichier* -> *Ouvrir*.

#### Ouvrir le gestionnaire d'extensions

*   Cliquez sur la page ACT pour faire afficher l'onglet de la page ACT.
*   Cliquez sur *Gérer les extensions* pour ouvrir le gestionnaire d'extensions.

#### Installer l'extension

*   Cliquez sur la boîte avec le signe + sous la barre de recherche.
*   Sélectionnez et installez votre fichier `AdditiveWizard.wbex`.

#### Charger l'extension

*   Cliquez pour sélectionner la boîte *AdditiveWizard*, ce qui charge l'extension uniquement pour la session en cours.
*   Cliquez sur la flèche dans le coin droit au bas de la boîte *AdditiveWizard* et sélectionnez *Charger l'extension*, ce qui charge l'extension pour la session en cours et pour les sessions futures.

#### Supprimer l'extension

*   Cliquez pour désélectionner la boîte *AdditiveWizard*, ce qui supprime l'extension pour la session en cours.
*   Cliquez sur la flèche dans le coin droit au bas de la boîte *AdditiveWizard* et sélectionnez *Ne pas charger par défaut*, ce qui empêche le chargement de l'extension pour les futures sessions.

### Exécuter la fabrication additive

#### OnDemand

Vous pouvez exécuter une seule tâche Ansys Additive Manufacturing dans une session graphique OnDemand comme suit :

*   Lancez Workbench comme décrit ci-dessus dans *Fabrication additive* -> *Activer la fabrication additive*.
*   Cliquez sur *Fichier* -> *Ouvrir* et sélectionnez `test.wbpj` puis cliquez sur *Ouvrir*.
*   Cliquez sur *Affichage* -> *Réinitialiser l'espace de travail* si votre écran est gris.
*   Lancez *Mechanical, Effacer les données générées*, sélectionnez *Distribué*, spécifiez *Cœurs*.
*   Cliquez sur *Fichier* -> *Enregistrer le projet* -> *Résoudre*.

**Vérifiez l'utilisation**
*   Ouvrez un autre terminal et lancez `top -u $USER` OU `ps u -u $USER | grep ansys`.
*   Terminez les processus non nécessaires créés par des tâches précédentes avec `pkill -9 -e -u $USER -f "ansys|mwrpcss|mwfwrapper|ENGINE"`.

Veuillez noter que des processus Ansys persistants peuvent monopoliser des licences précieuses au sein d'une session de nœud de connexion OnDemand active si une session d'interface graphique Ansys (Fluent, Workbench, Mechanical, etc.) n'est pas fermée correctement ou est interrompue de manière inattendue par une panne réseau ou un blocage du système de fichiers. Dans ce dernier cas, il sera peut-être impossible d'arrêter les processus tant que l'accès normal au disque n'est pas rétabli.

#### Grappe

**Préparation du projet**

Certaines préparations doivent être effectuées avant de soumettre un projet Additive nouvellement téléchargé dans la file d'attente d'une grappe avec `sbatch scriptname`. Pour commencer, ouvrez votre simulation avec l'interface graphique de Workbench (comme décrit ci-dessus dans *Fabrication additive* -> *Activer la fabrication additive*) dans le même répertoire que celui à partir duquel votre tâche sera soumise, puis enregistrez-la à nouveau. Assurez-vous d'utiliser la même version du module Ansys qui sera utilisé pour la tâche. Créez ensuite un script Slurm (comme expliqué dans le paragraphe pour Workbench dans la section *Soumettre des tâches en lot Ansys*). Pour effectuer des études paramétriques, remplacez `Update()` par `UpdateAllDesignPoints()` dans le script Slurm. Déterminez le nombre optimal de cœurs et de mémoire en soumettant plusieurs courtes tâches de test. Pour éviter d'avoir à effacer manuellement la solution et recréer tous les points de conception dans Workbench entre chaque exécution de test, soit 1. remplacez `Save(Overwrite=True)` par `Save(Overwrite=False)`; ou 2. enregistrez une copie du fichier `YOURPROJECT.wbpj` d'origine et du répertoire `YOURPROJECT_files` correspondant. Vous pouvez aussi créer puis exécuter manuellement un fichier de relecture sur la grappe dans le répertoire de cas de test entre chaque exécution, en notant qu'un seul fichier de relecture peut être utilisé dans différents répertoires en l'ouvrant dans un éditeur de texte et en modifiant le paramètre interne `FilePath`.

```bash
module load ansys/2019R3
rm -f test_files/.lock
runwb2 -R myreplay.wbjn
```

**Utilisation des ressources**

Après quelques minutes, vous pouvez obtenir un instantané de l'utilisation des ressources par la tâche en cours d'exécution sur le ou les nœuds de calcul avec la commande `srun`. Le script pour huit cœurs ci-dessous produit le résultat suivant où on remarque que l'ordonnanceur a choisi 2 nœuds.

````text
[gra-login1:~] srun --overlap --jobid=myjobid top -bn1 -u $USER | grep R | grep -v top
   PID USER   PR  NI    VIRT    RES    SHR S  %CPU %MEM    TIME+  COMMAND
 22843 demo   20   0 2272124 256048  72796 R  88.0  0.2  1:06.24  ansys.e
 22849 demo   20   0 2272118 256024  72822 R  99.0  0.2  1:06.37  ansys.e
 22838 demo   20   0 2272362 255086  76644 R  96.0  0.2  1:06.37  ansys.e
   PID USER   PR  NI    VIRT    RES    SHR S  %CPU %MEM    TIME+  COMMAND
  4310 demo   20   0 2740212 271096 101892 R 101.0  0.2  1:06.26  ansys.e
  4311 demo   20   0 2740416 284552  98084 R  98.0  0.2  1:06.55  ansys.e
  4304 demo   20   0 2729516 268824 100388 R 100.0  0.2  1:06.12  ansys.e
  4305 demo   20   0 2729436 263204 100932 R 100.0  0.2  1:06.88  ansys.e
  4306 demo   20   0 2734720 431532  95180 R 100.0  0.3  1:06.57  ansys.e
````

**Tests de scalabilité**

Une fois la tâche complétée, son temps d'exécution total (*Job Wall-clock time*) peut être obtenu avec `seff jobid`. Cette valeur peut être utilisée pour effectuer des tests de scalabilité en soumettant de courtes tâches d'abord puis en doublant le nombre de cœurs. Tant que le temps d'exécution total diminue d'environ 50%, vous pouvez continuer de doubler le nombre de cœurs.

## Aide

La documentation complète et officielle des versions récentes d'Ansys 202[4|5]R[1|2] est disponible sur [https://ansyshelp.ansys.com/public/account/secured?returnurl=/Views/Secured/main_page.html?lang=en](https://ansyshelp.ansys.com/public/account/secured?returnurl=/Views/Secured/main_page.html?lang=en). La documentation des versions plus anciennes, telles qu'Ansys 2023R[1|2], nécessite de [se connecter](https://ansyshelp.ansys.com/connection). La documentation de développement est disponible sur [Ansys Developer Portal](https://developer.ansys.com/). D'autres ressources pédagogiques sont également disponibles, notamment les tutoriels vidéo Ansys ([https://www.youtube.com/@AnsysHowTo/videos](https://www.youtube.com/@AnsysHowTo/videos)), la plateforme Ansys Educator Hub ([https://innovationspace.ansys.com/educator-hub/](https://innovationspace.ansys.com/educator-hub/)) et la série de webinaires Ansys ([https://www.ansys.com/events/ansys-academic-webinar-series](https://www.ansys.com/events/ansys-academic-webinar-series)).

**Redirection X via SSH (XoverSSH)** : Certains programmes peuvent être exécutés à distance sur un nœud de calcul d'une grappe en redirigeant X via SSH vers votre ordinateur local. Contrairement à VNC, cette approche n'est ni testée ni prise en charge, car elle repose sur un serveur d'affichage X correctement configuré pour votre système d'exploitation OU sur la sélection, l'installation et la configuration d'un émulateur client X approprié tel que MobaXterm. Les temps de réponse interactifs sont inacceptablement longs pour les tâches de menu de base, et a fortiori pour les tâches plus complexes impliquant le rendu graphique. Le temps de démarrage des programmes avec interface graphique peut également être très long en fonction de votre connexion Internet. Par exemple, lors d'un test, le démarrage complet de l'interface graphique via SSH a pris 40 minutes, contre seulement 34 secondes avec vncviewer. Malgré cette lenteur potentielle, cette méthode de connexion peut s'avérer intéressante si votre seul objectif est d'ouvrir une simulation et d'effectuer des opérations de menu de base ou des calculs, et si les délais de réponse sont acceptables. Voici les étapes de base pour commencer :

1.  `ssh -Y username@alliancecan.ca`
2.  `salloc --x11 --time=1:00:00 --mem=16G --cpus-per-task=4 [--gpus-per-node=1] --account=def-mygroup`
3.  Une fois connecté à un nœud de calcul, exécutez la commande `xclock`. Si l'horloge apparaît sur votre bureau, chargez ensuite le logiciel Ansys souhaité.