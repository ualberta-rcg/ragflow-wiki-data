---
title: "Gurobi/fr"
slug: "gurobi"
lang: "fr"

source_wiki_title: "Gurobi/fr"
source_hash: "a826447252f874ec60f6214e21ac8cb9"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:34:43.847242+00:00"

tags:
  - software

keywords:
  - "agent IA Gurobi"
  - "exécution parallèle"
  - "Params.Threads"
  - "installation Gurobi pour Python"
  - "pip install"
  - "ressources Gurobi"
  - "télécharger le fichier wheel"
  - "environnement virtuel Python"
  - "source .../activate"
  - "notebooks Jupyter"
  - "Jupyter"
  - "SBATCH"
  - "serveur de licences unique"
  - "squeue running jobs"
  - "pandas"
  - "4096 utilisations simultanées"
  - "argument --url"
  - "gurobipy"
  - "Jupyter Notebooks"
  - "optimize"
  - "cœurs physiques"
  - "StdEnv/2023"
  - "modèles multiples"
  - "Gurobi Python"
  - "environnement virtuel"
  - "license usage per job"
  - "java"
  - "script Slurm"
  - "copier le lien https"
  - "environnement Gurobi"
  - "module gurobi"
  - "jeton de licence unique"
  - "read"
  - "ordonnanceur"
  - "paramètre Threads"
  - "nombre de threads"
  - "licence partagée"
  - "ralentir la tâche"
  - "nouvelle version de Gurobi"
  - "soumission de tâche Slurm"
  - "versions Gurobi 10.0.3"
  - "pypi.org/project/gurobipy"
  - "sbatch --dependency=after"
  - "gurobi-java.sh"
  - "Gurobi"
  - "licence gratuite"
  - "Gurobi licenses"
  - "script gurobi_cl"
  - "Params.Method"
  - "installation"
  - "virtualenv"
  - "centre d'aide Gurobi"
  - "paramètres Gurobi"
  - "write"
  - "module load StdEnv"
  - "enregistrement des appels API"
  - "module load gurobi"
  - "Utiliser Gurobi avec des notebooks Jupyter"
  - "minimiser les demandes de licence"
  - "citer Gurobi"

questions:
  - "Quelles sont les limites d’utilisation (nombre d’utilisations simultanées et nombre de nœuds) de la licence gratuite Gurobi sur les grappes du Digital Research Alliance of Canada ?"
  - "Comment tester que votre compte est correctement ajouté à la licence Gurobi et que le module fonctionne sur une grappe ?"
  - "Pourquoi est‑il important de limiter le nombre de demandes de licence Gurobi dans un programme et comment mettre en place un jeton de licence unique pour plusieurs modèles ?"
  - "Comment libérer une licence partagée Gurobi afin de permettre son utilisation par plusieurs modèles simultanément ?"
  - "Quel est le principe de l’environnement unique et du jeton de licence unique mentionné pour les programmes Python utilisant Gurobi ?"
  - "Quels autres langages ou programmes, comme R, peuvent rencontrer des problèmes de licence lorsqu’ils exécutent de nombreuses tâches parallèles avec Gurobi ?"
  - "What are the two conditions that must be satisfied to prevent overloading the Gurobi license server?"
  - "How can you check that the total number of Gurobi licenses used across all Alliance clusters remains below 1000 and that each running job uses at most one (or two) licenses?"
  - "Which script example is suggested for submitting many Gurobi jobs gradually, and how does it ensure the license usage limit of 10 000 uses per cluster per 24 hours is respected?"
  - "Comment enregistrer des appels API Gurobi et les rejouer à l’aide du fichier d’enregistrement ?"
  - "Quelles sont les commandes Slurm à utiliser pour soumettre, vérifier et gérer une tâche Gurobi sur une grappe ?"
  - "Comment paramétrer correctement le nombre de threads dans un script Python Gurobi sous Slurm afin d’utiliser uniquement les cœurs alloués à la tâche ?"
  - "What effect does setting `m.Params.Method = 2` have on the way Gurobi solves the model?"
  - "How many CPU threads will Gurobi use for this optimization, and where are the solution and log files stored?"
  - "What is the purpose of the command `m.write('glass4.lp')` after the optimization has finished?"
  - "Pourquoi faut‑il définir explicitement le paramètre Threads pour chaque tâche soumise à Gurobi ?"
  - "Quelles conséquences peut‑on observer si Gurobi utilise par défaut le nombre total de cœurs physiques du nœud ?"
  - "Comment le nombre de cœurs physiques alloués par l’ordonnanceur influence‑t‑il les performances des tâches concurrentes sur le même nœud ?"
  - "Quels paramètres SLURM sont définis dans le script `script-facility.sh` et quelle est leur fonction ?"
  - "Comment créer et configurer un environnement virtuel Python afin d’utiliser Gurobi conjointement avec des bibliothèques tierces comme pandas ou numpy ?"
  - "Quelles sont les procédures d’installation de Gurobi pour Python selon que l’on utilise une version antérieure à 11.0.0 ou la version 11.0.0 (et suivantes) ?"
  - "Quels modules faut‑il charger avant de créer l’environnement virtuel avec StdEnv2023 ?"
  - "Quelle commande permet d’activer l’environnement virtuel créé dans le répertoire ~/env_gurobi ?"
  - "Comment installer le paquet pandas dans l’environnement virtuel activé ?"
  - "Pourquoi la commande `python setup.py build … install` échoue‑t‑elle dans `$EBROOTGUROBI` sous StdEnv/2023 ?"
  - "Quelle est la procédure recommandée pour installer gurobipy dans un environnement virtuel avec Gurobi 11.0.1 sur les systèmes Linux au préfixe Gentoo ?"
  - "Comment récupérer le fichier wheel de gurobipy et quel argument doit‑on fournir à la commande `pip install` pour l’utiliser ?"
  - "Quelles sont les étapes à suivre sur le site PyPI pour récupérer le lien URL du fichier wheel d’une nouvelle version de Gurobi ?"
  - "Où se trouve le menu « Download files » permettant d’accéder aux fichiers de la version souhaitée de Gurobi ?"
  - "Quel est le nom exact du fichier wheel à copier pour Gurobi 11.0.1 (architecture et version Python incluses) ?"
  - "Comment activer l’environnement virtuel Gurobi et le module scipy‑stack pour exécuter les exemples fournis par Gurobi ?"
  - "Quels éléments doivent figurer dans un script Slurm afin de soumettre correctement un script Python utilisant Gurobi depuis l’environnement virtuel ?"
  - "Quelles commandes et options sont nécessaires pour lancer un programme Java avec Gurobi, notamment le chargement du module Java et la définition du chemin des bibliothèques ?"
  - "Quels sont les paramètres SLURM définis dans le script Bash et à quoi servent-ils ?"
  - "Comment le module Gurobi est‑il chargé et utilisé dans la commande Java présentée ?"
  - "Quelle est la finalité du titre « Utiliser Gurobi avec des notebooks Jupyter » dans le contexte de ce script ?"
  - "Où puis‑je accéder aux ressources et exemples de modélisation Gurobi pour Jupyter Notebook ?"
  - "Comment citer le logiciel Gurobi dans une publication académique ?"
  - "Quels services d’assistance (centre d’aide, IA, documentation, support technique) sont proposés par Gurobi ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[Gurobi](http://www.gurobi.com/) est une suite logicielle commerciale qui permet de résoudre des problèmes complexes d'optimisation. Nous abordons ici son utilisation sur nos grappes.

## Limites de la licence

Nous dispensons le soutien technique pour la licence gratuite disponible sur [Nibi](../clusters/nibi.md), [Fir](fir.md), Rorqual et [Trillium](../clusters/trillium.md). Cette licence permet 4096 utilisations simultanées (avec jetons) et l'optimisation distribuée sur un maximum de 100 nœuds. Plusieurs tâches peuvent être exécutées en simultané.
Vous devez cependant accepter certaines conditions. Faites parvenir un courriel au [soutien technique](../support/technical_support.md) avec l'entente (*Academic Usage Agreement*) dûment complétée; vous pourrez ensuite utiliser les applications après un délai de quelques jours.

### Entente d'utilisation académique

My Alliance username is "_______" and I am a member of the academic institution "_____________________." This message confirms that I will only use the Gurobi license provided on Digital Research Alliance of Canada systems for the purpose of non-commercial research project(s) to be published in publicly available article(s).

### Configurer votre compte

Il n'est pas nécessaire de créer le fichier `~/.licenses/gurobi.lic`. Les paramètres pour l'utilisation de notre licence Gurobi sont configurés par défaut quand un module Gurobi est chargé sur une grappe.

### Tester votre licence

Pour vous assurer que votre nom d'utilisateur a bien été ajouté à la licence Gurobi, lancez la commande suivante :

```bash
module load gurobi
gurobi_cl 1> /dev/null && echo Success || echo Fail
```

Si vous obtenez **Success**, vous pouvez utiliser Gurobi immédiatement. Si vous obtenez **Fail**, vérifiez s'il existe un fichier nommé *~/.license/gurobi*; si c'est le cas, supprimez ce fichier, chargez le module Gurobi de nouveau et refaites le test.
Si vous obtenez encore **Fail**, vérifiez si une variable d'environnement définit GUROBI dans vos fichiers *~/.bashrc* ou *~/.bash_profile*; si c'est le cas, supprimez la ou les lignes correspondantes ou mettez-les en commentaire, déconnectez-vous et connectez-vous de nouveau, chargez le module Gurobi de nouveau et refaites le test.
Si vous obtenez toujours **Fail**, contactez le [soutien technique](../support/technical_support.md) pour de l'assistance.

### Utilisation actuelle de la licence

En supposant que le test de licence ci-dessus fonctionne pour votre nom d'utilisateur, exécutez la commande suivante sur n'importe quelle grappe. Elle affichera le nombre total de licences « actuelles » utilisées par tous les utilisateurs sur toutes les grappes. L'exemple de sortie suivant indique 500 licences utilisées et donc 3596 disponibles pour les tâches :

```bash
module load gurobi
gurobi_cl --tokens | grep Max
```

```text
Maximum allowed uses: 4096, current: 500
```

### Utiliser un minimum de licences

Veuillez noter que toutes les demandes de licence Gurobi sont gérées par un serveur de licences unique situé en Ontario. Il est donc important de limiter au maximum les tentatives de demande de licence. Plutôt que de demander une licence à chaque invocation de Gurobi dans une tâche (ce qui peut se produire des dizaines, voire des centaines de fois), assurez-vous que votre programme, quel que soit le langage ou l'environnement utilisé, n'effectue qu'une seule demande de licence et réutilise ensuite ce jeton de licence pendant toute la vie de la tâche. Cela améliorera les performances de votre tâche, car contacter un serveur de licence distant est très coûteux en temps. De plus, la réactivité de notre serveur sera également améliorée.

!!! warning
    Une utilisation incorrecte de Gurobi à cet égard peut entraîner des échecs aléatoires et intermittents. Si cela se produit, nous vous contacterons pour vous inviter à interrompre toutes vos tâches jusqu'à ce que votre programme soit corrigé et testé afin de garantir la résolution du problème.

Voyez [la documentation pour les programmes en C++](https://support.gurobi.com/hc/en-us/articles/360013417731-How-do-I-release-a-shared-license). Cette documentation explique comment créer un environnement Gurobi unique utilisable pour tous vos modèles. [Pour Python, consultez cette page](https://support.gurobi.com/hc/en-us/articles/360013417731-How-do-I-release-a-shared-license) qui explique comment mettre en œuvre ce même principe d'environnement unique, et donc d'un jeton de licence unique, pour plusieurs modèles. D'autres programmes utilisant Gurobi, comme R, peuvent également facilement déclencher ce problème lors d'une exécution lorsque de nombreuses tâches parallèles sont soumises et/ou exécutées simultanément.

Deux autres conditions doivent être respectées par vos tâches pour éviter de surcharger le serveur de licences. La première est que l'ensemble de vos tâches exécutées sur toutes les grappes de l'Alliance ne consomment pas plus de 1000 licences, sachant que la limite est de 4096 licences. Cela peut être vérifié en se connectant à n'importe quelle grappe et en exécutant :

```bash
module load gurobi
gurobi_cl --tokens | grep $USER | wc -l # devrait être < 1000
```

La deuxième condition est que chaque tâche Gurobi en cours d'exécution ne devrait utiliser qu'une seule licence (plus rarement deux). En supposant que toutes vos tâches Gurobi s'exécutent sur la grappe sur laquelle vous êtes connecté, l'utilisation moyenne de la licence par tâche peut être vérifiée en exécutant :

```bash
module load gurobi
echo "$(gurobi_cl --tokens | grep $USER | wc -l) / $(squeue -h -r -u $USER -t running | wc -l)" | bc -l # devrait être <= 2
```

Si, par contre, vous exécutez des tâches sur plusieurs grappes, la forme modifiée suivante de la commande précédente (qui est beaucoup plus lente) devrait être utilisée :

```bash
module load gurobi
echo $(for n in $(gurobi_cl --tokens | grep $USER | awk "{print $1}"); do host $n; done | grep address | wc -l) / $(squeue -u $USER -h -t running -r | wc -l) | bc -l # devrait être <= 2
```

Notez que si vous exécutez l'une ou l'autre de ces commandes sur une grappe où aucune tâche Gurobi n'est en cours, un message « Runtime error Divide by zero error » (Erreur d'exécution : division par zéro) s'affichera.

Si vous soumettez de nombreuses tâches Gurobi en boucle à l'ordonnanceur, utilisez l'exemple de script suivant (ou un équivalent) pour assurer un démarrage progressif. Cela permettra de minimiser la fréquence d'utilisation des licences et, par conséquent, la charge sur notre serveur de licences Gurobi. Le script utilise l'option de dépendance `after` de [l'ordonnanceur Slurm](https://slurm.schedmd.com/sbatch.html) qui est décrite dans [Soumettre une tâche : Fonctions avancées](../running-jobs/advanced_job_submission.md). Nous limitons à 10 000 le nombre d'utilisations de licences Gurobi par grappe, sur une période de 24 heures. Si votre programme Gurobi utilise un algorithme nécessitant l'utilisation de deux licences par tâche, cela correspond à un maximum de 5 000 tâches soumises par jour.

````bash title="submit.sh"
i=1; jobid=$(sbatch --parsable --output=slurm-%j-$i.out script.sh)
for i in {2..1000}; do
 jobid=$(sbatch --parsable --dependency=after:$jobid --output=slurm-%j-$i.out script.sh)
 [ "$?" -ne 0 ] && exit 1
done
````

## Allocations interactives

### Ligne de commande

```bash
salloc --time=1:00:0 --cpus-per-task=8 --mem=1G --account=def-xyz
module load gurobi
gurobi_cl Record=1 Threads=8 Method=2 ResultFile=p0033.sol LogFile=p0033.log $GUROBI_HOME/examples/data/p0033.mps
gurobi_cl --help
```

### Interpréteur interactif

```bash
salloc --time=1:00:0 --cpus-per-task=8 --mem=1G --account=def-xyz
module load gurobi
echo "Record 1" > gurobi.env # voir *
gurobi.sh
```

```text
gurobi> m = read('/cvmfs/restricted.computecanada.ca/easybuild/software/2017/Core/gurobi/8.1.1/examples/data/glass4.mps')
gurobi> m.Params.Threads = 8               # voir **
gurobi> m.Params.Method = 2
gurobi> m.Params.ResultFile = "glass4.sol"
gurobi> m.Params.LogFile = "glass4.log"
gurobi> m.optimize()
gurobi> m.write('glass4.lp')
gurobi> m.status                           # voir ***
gurobi> m.runtime                          # voir ****
gurobi> help()
```

où
*   [enregistrement des appels API](https://www.gurobi.com/documentation/8.1/refman/recording_api_calls.html)
**  [descriptions des paramètres](https://www.gurobi.com/documentation/8.1/refman/parameter_descriptions.html)
*** [codes d'état d'optimisation](https://www.gurobi.com/documentation/8.1/refman/optimization_status_codes.html)
**** [attributs](https://www.gurobi.com/documentation/8.1/refman/attributes.html)

### Répéter des appels API

Il est possible d'enregistrer des appels API et de rejouer l'enregistrement avec

```bash
gurobi_cl recording000.grbr
```

Référence : [https://www.gurobi.com/documentation/8.1/refman/recording_api_calls.html](https://www.gurobi.com/documentation/8.1/refman/recording_api_calls.html)

## Soumettre une tâche en lots sur une grappe

Une fois que votre script Slurm est prêt, vous pouvez le soumettre à la file d'attente avec la commande `sbatch script-name.sh`. Vous pouvez vérifier l'état de vos tâches dans la file d'attente avec la commande `sq`. Les scripts suivants solutionnent deux problèmes qui se trouvent dans le répertoire `examples` de chaque module Gurobi.

### Exemple de données

Le script Slurm suivant utilise l'[interface ligne de commande](https://www.gurobi.com/documentation/9.5/quickstart_linux/solving_the_model_using_th.html) pour résoudre un [modèle simple pour produire des pièces de monnaie](https://www.gurobi.com/documentation/9.5/quickstart_linux/solving_a_simple_model_the.html) écrit en [format LP](https://www.gurobi.com/documentation/9.5/refman/lp_format.html). La dernière ligne montre comment des [paramètres](https://www.gurobi.com/documentation/9.5/refman/parameters.html) peuvent être passés directement à l'outil ligne de commande `gurobi_cl` avec des arguments simples. Pour sélectionner les meilleurs [paramètres](https://www.gurobi.com/documentation/9.5/refman/parameters.html) pour un problème particulier et pour choisir les valeurs optimales, voyez les sections *Performance and Parameters* et *Algorithms and Search* dans la [Base de connaissances](https://support.gurobi.com/hc/en-us/categories/360000840331-Knowledge-Base) et dans la [documentation Gurobi](https://www.gurobi.com/documentation/).

````sh title="script-lp_coins.sh"
#!/bin/bash
#SBATCH --account=def-group   # some account
#SBATCH --time=0-00:30        # specify time limit (D-HH:MM)
#SBATCH --cpus-per-task=8     # specify number threads
#SBATCH --mem=4G              # specify total memory
#SBATCH --nodes=1             # do not change

#module load StdEnv/2016      # pour les versions < 9.0.3
module load StdEnv/2020       # pour les versions > 9.0.2

module load gurobi/9.5.0

rm -f coins.sol
gurobi_cl Threads=$SLURM_CPUS_ON_NODE Method=2 ResultFile=coins.sol ${GUROBI_HOME}/examples/data/coins.lp
````

### Exemple avec Python

Le script Slurm suivant solutionne un [modèle simple de l'emplacement de divers sites](https://www.gurobi.com/documentation/9.5/examples/a_list_of_the_grb_examples.html) avec [Gurobi Python](https://www.gurobi.com/documentation/9.5/examples/facility_py.html). L'exemple montre comment [paramétrer les fils](https://www.gurobi.com/documentation/9.5/refman/parameters.html#sec:Parameters) en nombre égal à celui des cœurs alloués à la tâche en générant un [fichier `gurobi.env`](https://www.gurobi.com/documentation/9.5/quickstart_linux/using_a_grb_env_file.html) dans le répertoire de travail quand vous utilisez [l'interface Gurobi Python](https://www.gurobi.com/documentation/9.5/refman/python_parameter_examples.html).
Ceci doit être fait pour chaque tâche soumise, autrement Gurobi lancera par défaut autant de [fils d'exécution](https://www.gurobi.com/documentation/9.5/refman/threads.html#parameter:Threads) qu'il y a de cœurs physiques dans le nœud de calcul plutôt que d'utiliser le nombre de cœurs physiques alloués à la tâche par l'ordonnanceur, ce qui risque de ralentir la tâche et nuire aux tâches exécutées sur le même nœud par les autres utilisateurs.

````sh title="script-facility.sh"
#!/bin/bash
#SBATCH --account=def-group   # indiquez le nom du compte
#SBATCH --time=0-00:30        # indiquez la limite de temps (jj-hh:mm)
#SBATCH --cpus-per-task=4     # indiquez le nombre de fils
#SBATCH --mem=4G              # demandez toute la mémoire
#SBATCH --nodes=1             # ne pas modifier

#module load StdEnv/2020      # pour les versions < 10.0.3
module load StdEnv/2023       # pour les versions > 10.0.3

module load gurobi/11.0.1

echo "Threads ${SLURM_CPUS_ON_NODE:-1}" > gurobi.env

gurobi.sh ${GUROBI_HOME}/examples/python/facility.py
````

## Environnements virtuels Python

Gurobi a sa propre version de Python qui ne contient aucun autre paquet de tiers autre que Gurobi. Pour utiliser Gurobi avec d'autres paquets Python comme NumPy, Matplotlib, Pandas et autres, il faut [créer un environnement virtuel Python](python.md) dans lequel seront installés `gurobipy` et par exemple `pandas`.
Avant de commencer, il faut décider quelle combinaison des versions Gurobi et Python nous voulons utiliser. La liste suivante montre les versions de Python supportées par les versions principales de Gurobi dans les environnements standards (StdEnv).

```bash
# StdEnv/2016 avec gurobi/8.1.1
module load StdEnv/2016
module load gurobi/8.1.1
cd $EBROOTGUROBI/lib
ls -d python*
```

```text
python2.7  python2.7_utf16  python2.7_utf32  python3.5_utf32  python3.6_utf32  python3.7_utf32
```

```bash
# StdEnv/2020 avec gurobi/9.5.2
module load StdEnv/2020
module load gurobi/9.5.2
cd $EBROOTGUROBI/lib
ls -d python*
```

```text
python2.7_utf16  python2.7_utf32  python3.10_utf32  python3.7  python3.7_utf32  python3.8_utf32  python3.9_utf32
```

```bash
# StdEnv/2023 avec gurobi/10.0.3
module load StdEnv/2023
module load gurobi/10.0.3
cd $EBROOTGUROBI/lib
ls -d python*
```

```text
python3.10_utf32  python3.11_utf32  python3.7  python3.7_utf32  python3.8_utf32  python3.9_utf32
```

```bash
# StdEnv/2023 avec gurobi/11.0.1
module load StdEnv/2023
module load gurobi/11.0.1
cd $EBROOTGUROBI/lib
ls -d python*
```

```text
python3.11
```

### Installer Gurobi pour Python

Tel que mentionné vers la fin de [Comment installer Gurobi pour Python?](http://support.gurobi.com/hc/en-us/articles/360044290292-How-do-I-install-Gurobi-for-Python), la méthode précédemment recommandée pour installer Gurobi pour Python avec `setup.py` est désormais obsolète et ne peut être utilisée qu'avec les versions Gurobi 10 (et plus anciennes). La section *Versions Gurobi 11.0.0 (et plus récentes)* montre comment télécharger simultanément une roue binaire compatible à partir de [pypi.org](https://pypi.org/project/gurobipy/) et la convertir dans un format utilisable avec la nouvelle commande recommandée.

### Versions Gurobi 10.0.3 et moins récentes

Il faut suivre les étapes suivantes une fois sur chaque système avec StdEnv2023 et moins récents. Chargez d'abord les modules pour [créer l'environnement virtuel](python.md), puis activez cet environnement.

```bash
module load gurobi/10.0.3 python
virtualenv --no-download  ~/env_gurobi
source ~/env_gurobi/bin/activate
```

Installez les paquets que vous voulez utiliser, ici `pandas`. Par exemple :

```bash
pip install --no-index  pandas
```

Installez maintenant gurobipy dans l'environnement. À partir de StdEnv/2023, il n'est plus possible de l'installer dans `$EBROOTGUROBI` avec la commande `python setup.py build --build-base /tmp/${USER} install`, ce qui causerait une erreur fatale et le message `error: could not create 'gurobipy.egg-info': Read-only file system`. Copiez les fichiers ailleurs (par exemple dans /tmp/$USER) où l'installation sera faite, comme ci-dessous :

```bash
mkdir /tmp/$USER
cp -r $EBROOTGUROBI/{lib,setup.py} /tmp/$USER
cd /tmp/$USER
python setup.py install
```

```text
/home/roberpj/env_gurobi/lib/python3.11/site-packages/setuptools/_core_metadata.py:158: SetuptoolsDeprecationWarning: Invalid config.
!!

        ********************************************************************************
        newlines are not allowed in `summary` and will break in the future
        ********************************************************************************

!!
  write_field('Summary', single_line(summary))
removing /tmp/roberpj/build
```

```bash
deactivate
```

### Versions Gurobi 11.0.0 (et plus récentes)

Encore une fois, les étapes suivantes doivent être effectuées une fois pour chaque système sous StdEnv/2023 et les versions antérieures. Chargez d'abord les modules dans [Créer et utiliser un environnement virtuel](python.md), puis activez-le. La version 11.0.0 est ignorée car il a été observé qu'elle produit une erreur de segmentation dans au moins un exemple, comparé à la version 11.0.1 qui fonctionne sans problème.

```bash
module load gurobi/11.0.1 python
virtualenv --no-download  ~/env_gurobi
source ~/env_gurobi/bin/activate
```

Comme précédemment, installez tous les paquets Python nécessaires. Étant donné que l'exemple suivant nécessite NumPy, nous installons le paquet Pandas.

```bash
pip install --no-index  pandas
```

Installez ensuite `gurobipy` dans l'environnement. Comme mentionné ci-dessus et dans [cet article](https://support.gurobi.com/hc/en-us/articles/360044290292-How-do-I-install-Gurobi-for-Python), l'utilisation de `setup.py` pour installer Gurobi pour Python est déconseillée à partir de Gurobi 11. `pip` et `conda` sont tous deux proposés comme alternatives; cependant, comme `conda` ne doit pas être utilisé sur nos systèmes, l'approche avec `pip` sera démontrée ici. L'installation de `gurobipy` est légèrement compliquée car nos systèmes Linux sont configurés avec le préfixe Gentoo. En conséquence, ni A) la commande recommandée pour télécharger et installer l'extension `gurobipy` depuis le serveur public PyPI `pip install gurobipy==11.0.1` mentionnée dans l'article, ni B) la commande hors ligne pour installer la roue avec `python -m pip install --find-links <wheel-dir> --no-index gurobipy` ne fonctionneront. Au lieu de cela, nous avons préparé un script pour télécharger et convertir simultanément la roue existante dans un format utilisable avec un nouveau nom. Il y a une mise en garde; pour chaque nouvelle version de Gurobi, vous devez vous rendre sur [https://pypi.org/project/gurobipy/11.0.1/#history](https://pypi.org/project/gurobipy/11.0.1/#history), cliquer sur la version souhaitée et cliquer sur le bouton *Download files* situé dans le menu de gauche. Enfin, cliquez pour copier le lien HTTPS du fichier wheel (nommé `gurobipy-11.0.1-cp311-cp311-manylinux2014_x86_64.manylinux_2_17_x86_64.whl` dans le cas de Gurobi 11.0.1) et collez-le comme `argument --url` comme ci-dessous.

```bash
wget https://raw.githubusercontent.com/ComputeCanada/wheels_builder/main/unmanylinuxize.sh
chmod u+rx unmanylinuxize.sh
./unmanylinuxize.sh --package gurobipy --version 11.0.1 --url https://files.pythonhosted.org/packages/1c/96/4c800e7cda4a1688d101a279087646912cf432b0f61ff5c816f0bc8503e0/gurobipy-11.0.1-cp311-cp311-manylinux2014_x86_64.manylinux_2_17_x86_64.whl
ls
```

```text
gurobipy-11.0.1-cp311-cp311-linux_x86_64.whl  unmanylinuxize.sh
```

```bash
python -m pip install --find-links $PWD --no-index gurobipy
deactivate
```

### Travailler dans l'environnement avec Gurobi

Une fois créé, notre environnement Gurobi peut être activé et utilisé à tout moment. Pour démontrer cela, nous chargeons également Gurobi (donc `$EBROOTGUROBI` est défini) et `scipy-stack` (donc SciPy est disponible). Les deux sont nécessaires pour exécuter l'exemple de matrice (avec NumPy qui était déjà installé dans notre environnement via Pandas avec `pip` dans une étape précédente).

```bash
module load gurobi/11.0.1 scipy-stack
source ~/env_gurobi/bin/activate
```

Les scripts Python comme les exemples fournis avec le module gurobi peuvent alors être exécutés dans l'environnement virtuel avec Python.

```bash
python $EBROOTGUROBI/examples/python/matrix1.py
```

De même, des scripts Python personnalisés tels que les suivants peuvent être soumis en tant que tâches à la file d'attente en écrivant des scripts Slurm qui chargent votre environnement virtuel.

```text
cat my_gurobi_script.py
```

```python
import pandas as pd
import numpy as np
import gurobipy as gurobi
from gurobipy import *
# etc
```

Soumettez le script dans la file d'attente avec `sbatch my_slurm_script.sh`.

````sh title="my_slurm_script.sh"
#!/bin/bash
#SBATCH --account=def-somegrp  # indiques le nom du compte
#SBATCH --time=0-00:30         # indiquez la limite de temps (jj-hh:mm)
#SBATCH --nodes=1              # utiliser un (1) nœud
#SBATCH --cpus-per-task=4      # indiquez le nombre de CPU
#SBATCH --mem=4000M            # demandez toute la mémoire

module load StdEnv/2023
module load gurobi/11.0.1
# module load scipy-stack      # décommenter si nécessaire

echo "Threads ${SLURM_CPUS_ON_NODE:-1}" > gurobi.env

source ~/env_gurobi/bin/activate
python my_gurobi_script.py
````

Pour plus d'information sur la création et l'utilisation des environnements virtuels Python, voir [Créer un environnement virtuel dans vos tâches](python.md).

## Utiliser Gurobi avec Java

Vous devez aussi charger un module Java et ajouter une option à la commande Java pour permettre à l'environnement virtuel Java de localiser les bibliothèques Gurobi, comme dans l'exemple suivant.

````sh title="gurobi-java.sh"
#!/bin/bash
#SBATCH --time=0-00:30        # time limit (D-HH:MM)
#SBATCH --cpus-per-task=1     # number of CPUs (threads) to use	
#SBATCH --mem=4096M           # memory per CPU (in MB)

module load java/14.0.2
module load gurobi/9.1.2

java -Djava.library.path=$EBROOTGUROBI/lib -Xmx4g -jar my_java_file.jar
````

## Utiliser Gurobi avec des notebooks Jupyter

Vous trouverez de l'information sur les [Ressources](https://www.gurobi.com/resources/), les [Exemples de code et de modélisation](https://www.gurobi.com/resources/?category-filter=code-example) et l'[Optimisation avec Python – Exemples de modélisation de notebooks Jupyter](https://www.gurobi.com/resource/modeling-examples-using-the-gurobi-python-api-in-jupyter-notebook/). Sur le site [support.gurobi.com](https://support.gurobi.com/) faites une recherche avec *Jupyter Notebooks*.

Voir aussi cette [démonstration, à 38min 28sec de la vidéo](https://youtu.be/Qk3Le5HBxeg?t=2310).

## Comment citer Gurobi

Voir [Comment citer le logiciel Gurobi pour une publication académique?](https://support.gurobi.com/hc/en-us/articles/360013195592-How-do-I-cite-Gurobi-software-for-an-academic-publication/).

## Obtenir de l'aide

Le centre d'aide général de Gurobi se trouve [ici](https://support.gurobi.com/hc/en-us).
Gurobot, un nouvel agent IA de Gurobi, est disponible [ici](https://portal.gurobi.com/iam/chat).
La documentation officielle en ligne de Gurobi est [ici](https://docs.gurobi.com/13.0/).
Pour obtenir de l'aide concernant l'utilisation de Gurobi sur l'Alliance, [soumettez un billet](../support/technical_support.md).