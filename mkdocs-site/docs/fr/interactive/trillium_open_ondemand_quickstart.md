---
title: "Trillium Open OnDemand Quickstart/fr"
slug: "trillium_open_ondemand_quickstart"
lang: "fr"

source_wiki_title: "Trillium Open OnDemand Quickstart/fr"
source_hash: "a1d25cc857a4d51710fea6d57ab0df58"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:35:36.023600+00:00"

tags:
  []

keywords:
  - "scripts modèles"
  - "Open Composer"
  - "modules logiciels"
  - "Modules logiciels"
  - "noyau par défaut"
  - "Slurm"
  - "Trillium"
  - "Sessions interactives"
  - "session VS Code interactive"
  - "octave --gui"
  - "Applications prises en charge"
  - "connexion"
  - "Accès via terminal"
  - "run commands"
  - "terminal de commande"
  - "MATLAB"
  - "maximum de mémoire"
  - "sandbox files"
  - "versions de code-server avant novembre 2026"
  - "CODESERVER_EXTENSIONS_DIR"
  - "JupyterLab/Notebook"
  - "Applications interactives"
  - "modules requis"
  - "Ovito"
  - "scripts de tâches"
  - "ordonnanceur Slurm"
  - "LibreChat"
  - "nom d'utilisateur et mot de passe"
  - "Stata"
  - "output.log"
  - "Open OnDemand"
  - "JupyterLab"
  - "bouton Globus"
  - "installer extensions"
  - "SciNet AI inference"
  - "Globus"
  - "onglet Clusters"
  - "Support Ticket"
  - "GPU h100_1.10"
  - "notification des problèmes de système"
  - "~/.bashrc"
  - "Connect to Trillium Desktop"
  - "soumission de tâche"
  - "maximum de cœurs"
  - "SAS"
  - "Suivi des tâches"
  - "Tâches interactives"
  - "Terminal"
  - "Trillium Shell Access"
  - "Soumettre des tâches avec Open Composer"
  - "module load StdEnv/2023"
  - "tutoriel vidéo"
  - "extensions VS Code"
  - "interface graphique Octave"
  - "terminal web"
  - "Bureau"
  - "état de session indéterminé"
  - "interface ligne de commande"
  - "authentification multifacteur"
  - "Trillium Desktop"
  - "environnement de bureau distant"
  - "environnement virtuel Python"
  - "Module Browser"
  - "interface graphique d'Octave"

questions:
  - "Quelles sont les étapes pour se connecter au portail Open OnDemand, y compris l’authentification multifacteur via Duo ou YubiKey ?"
  - "Comment gérer ses fichiers et répertoires (navigation, création, suppression, modification), consulter les quotas de stockage et téléverser des fichiers, notamment ceux dépassant 10 Go, via l’interface Open OnDemand ?"
  - "Comment activer un environnement virtuel Python existant sur Open OnDemand après le changement de système d’exploitation, et quelle commande utiliser pour le rendre fonctionnel ?"
  - "Comment accéder à l'interface web de Globus depuis Open OnDemand ?"
  - "Où se trouve le bouton Globus dans l'interface d'Open OnDemand ?"
  - "Quel est le lien entre le chemin d'accès affiché dans le navigateur Open OnDemand et celui ouvert dans Globus ?"
  - "Comment sélectionner et configurer les paramètres d’une application interactive (durée, nombre de cœurs, mémoire, GPU) dans l’onglet « Interactive Apps » d’Open OnDemand ?"
  - "Quelle est la procédure pour lancer, suivre l’état (en file d’attente, en cours, terminée) et éventuellement annuler une session interactive via la page « My Interactive Sessions » ?"
  - "Quelles applications sont déjà installées sur SciNet et comment demander l’ajout d’une nouvelle application ?"
  - "Quels sont les deux modes d'exécution de JupyterLab présentés et comment basculer entre eux ?"
  - "Comment créer un environnement virtuel Python, y installer des paquets et le transformer en noyau JupyterLab ?"
  - "Quelles sont les étapes à suivre pour installer des extensions personnalisées dans les versions de code‑server antérieures à novembre 2026 ?"
  - "Quels logiciels sont mentionnés comme disponibles sur le serveur ?"
  - "Comment peut‑on demander l’installation d’applications supplémentaires ?"
  - "Où trouver le tutoriel vidéo en anglais pour JupyterLab ?"
  - "Quel rôle joue la variable `CODESERVER_EXTENSIONS_DIR` définie dans le fichier `~/.bashrc` pour code‑server ?"
  - "Comment installer ses propres extensions dans une session interactive de VS Code via code‑server ?"
  - "Pour quelles versions de code‑server (avant quelle date) ces étapes d’installation d’extensions sont‑elles nécessaires ?"
  - "What capabilities does LibreChat offer for reading, writing, and executing files within its private sandbox?"
  - "Which command-line tools are permitted for use in LibreChat, and which interpreters or commands are deliberately blocked?"
  - "How can a user launch a graphical application such as Octave using the Trillium Desktop interactive app?"
  - "Comment accéder à l'environnement de bureau distant de Trillium depuis le navigateur ?"
  - "Quels modules doivent être chargés dans le terminal avant de lancer Octave, et quelle commande utilise‑t‑on ?"
  - "Quelle commande permet d'ouvrir l'interface graphique d'Octave après le chargement des modules ?"
  - "Comment charger les modules requis avant de lancer une application graphique comme Octave dans l’environnement de bureau distant d’Open OnDemand ?"
  - "Quels paramètres peuvent être configurés dans l’interface Open Composer avant de soumettre une tâche à l’ordonnanceur Slurm, et comment ces paramètres se reflètent‑ils automatiquement dans le script ?"
  - "Comment sélectionner le cluster (Trillium ou Trillium‑GPU) dans Open Composer et quelles options supplémentaires s’ajoutent lorsqu’on choisit le cluster GPU ?"
  - "Comment accéder à la liste détaillée de ses tâches et quelles informations peut‑on obtenir via l’onglet « History » d’Open Composer ?"
  - "Quelles applications sont actuellement prises en charge par Open Composer pour l’ordonnancement avec Slurm ?"
  - "Comment ouvrir un terminal web pour interagir directement avec la grappe depuis Open Composer et où se trouve cette fonctionnalité ?"
  - "Quel rôle jouent les scripts modèles mentionnés dans le texte et pourquoi doivent‑ils être adaptés ?"
  - "Quels éléments spécifiques (modules, fichiers d’entrée/sortie, etc.) faut‑il modifier dans un script avant de l’utiliser ?"
  - "Quelles sont les limites imposées par l’ordonnanceur Slurm que le script doit respecter, et où trouver davantage d’informations à ce sujet ?"
  - "Comment accéder au terminal web d’OnDemand depuis l’onglet « Clusters » ?"
  - "Quelle option devez‑vous sélectionner pour ouvrir une session « Trillium Shell Access » ?"
  - "Quel type d’opérations peut‑on exécuter dans la fenêtre de terminal qui s’ouvre dans le navigateur ?"
  - "Comment consulter les modules disponibles et charger un module spécifique via le « Module Browser » ou la ligne de commande ?"
  - "Quelle procédure suivre lorsqu’une session affiche l’erreur « Your session has entered a bad state », notamment l’utilisation du fichier output.log et la soumission d’un ticket de support ?"
  - "Où accéder aux vidéos de tutoriels SciNet en anglais pour les différentes fonctionnalités d’Open OnDemand (tableau de bord, navigateur, tâches interactives, JupyterLab, etc.) ?"
  - "Quelles sont les différences d’authentification entre JupyterHub et Open OnDemand ?"
  - "Quels sont les plafonds de ressources (cœurs, mémoire, durée) proposés par Open OnDemand comparés à ceux de JupyterHub ?"
  - "Quels environnements et logiciels supplémentaires Open OnDemand prend‑en charge par rapport à JupyterHub ?"
  - "Quels outils interactifs sont présentés dans la vidéo et à quels moments les découvrir ?"
  - "Comment fonctionne la soumission de tâches avec Open Composer selon la démonstration ?"
  - "De quelle manière le terminal et le suivi des tâches sont‑ils intégrés dans le flux de travail présenté ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Cette page décrit le service Open OnDemand sur Trillium. Pour l'information générale sur les instances Open OnDemand sur nos grappes, voir [Open OnDemand](open_ondemand.md).
 
## Porter un environnement virtuel sur Open OnDemand

!!! important
    En raison du changement de système d’exploitation et de pile logicielle, vos noyaux d’environnement virtuel Python existants risquent de ne pas fonctionner immédiatement sur le site OnDemand. Vous devriez pouvoir activer vos environnements Python dans un terminal Trillium (voir [Accès via terminal](#acces-via-terminal) ci-dessous), avec tous les modules Trillium requis chargés, puis exécuter la commande `venv2jup` pour les rendre fonctionnels. Pour toutes les instructions, voir [Configurer JupyterLab](#configurer-jupyterlab).

## Introduction

Ce guide décrit les étapes de base pour démarrer avec le portail Open OnDemand de SciNet.

Open OnDemand (OOD) est une plateforme web qui donne accès à un large éventail d'applications scientifiques et de ressources informatiques, telles que JupyterLab, R Studio et Visual Studio Code. Elle vous permet d'interagir avec Trillium via un navigateur web, sans avoir à installer de logiciel sur votre ordinateur. Vous pourrez gérer des fichiers, soumettre et suivre des tâches, et exécuter des applications de manière interactive. Pour plus d'information, consultez [https://openondemand.org](https://openondemand.org).

## Se connecter au portail Open OnDemand

Pour accéder au portail Open OnDemand, ouvrez un navigateur web et allez à la page https://ondemand.scinet.utoronto.ca. Saisissez votre nom d'utilisateur et votre mot de passe avec l'Alliance, puis effectuez l'authentification multifacteur via Duo ou YubiKey. La connexion étant établie, le tableau de bord Open OnDemand sera affiché. Vous pourrez alors accéder aux différents outils et applications disponibles.

* [Tableau de bord, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=fmks5--qaAfm6Zat&t=1316)

## Gestion des fichiers

La plateforme Open OnDemand propose un navigateur qui permet de gérer vos fichiers et répertoires dans le système de fichiers. Pour y accéder, cliquez sur l'onglet *Files* et sélectionnez le répertoire à gérer dans le menu déroulant (`HOME`, `SCRATCH` ou `PROJECT`). Le navigateur sera affiché et vous pourrez

* Naviguer dans vos répertoires
* Téléverser et télécharger des fichiers
* Créer des fichiers et répertoires
* Supprimer des fichiers et répertoires
* Modifier des fichiers existants

Vous pouvez aussi faire afficher les quotas de stockage en cliquant sur le lien *Storage Quotas* sous l'onglet *Files*.

### Téléverser des fichiers

La taille maximale des fichiers que vous pouvez téléverser est présentement de 10 Go. Pour téléverser un fichier plus volumineux ou si vous rencontrez des problèmes de téléversement (par exemple, en raison d'une mauvaise connexion Internet), utilisez [Globus](../getting-started/globus.md). Un bouton Globus se trouve en haut à droite de l'interface. Cliquez sur ce bouton pour faire afficher l'interface web de Globus où vous pourrez vous connecter avec votre nom d'utilisateur et votre mot de passe pour votre compte. Le chemin d'accès affiché dans le navigateur Open OnDemand sera identique à celui ouvert dans Globus.

* [Navigateur, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=e6Z2PvHRsCVmTKAQ&t=1510)

## Applications interactives

Open OnDemand offre aussi des applications interactives exécutables directement depuis votre navigateur web. Sous l'onglet *Interactive Apps*, sélectionnez l'application voulue dans le menu déroulant. Ceci affiche la page de soumission des tâches, où vous pouvez choisir les paramètres de votre tâche, par exemple

* durée de la tâche (en heures)
* nombre de cœurs demandé
* quantité de mémoire allouée (en Go)
* ressources GPU (Le seul profil MIG disponible présentement est **h100_1.10** qui offre 10 Go de mémoire et 1/8<sup>e</sup> de la puissance d'un GPU NVIDIA H100 entier.)
[Demander un GPU, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=64jipPoV-5ZzQpky&t=3025)
* courriel indiquant le début de la tâche

Après avoir sélectionné les paramètres de votre tâche, cliquez sur le bouton *Launch* pour l'ajouter à la file d'attente. La page *My Interactive Sessions* sera affichée où vous pouvez consulter l'état de votre tâche (en file d'attente, en cours d'exécution ou terminée). Une fois la tâche affectée à un nœud et en cours d'exécution, cliquez sur le bouton *Connect to ...* pour lancer l'application. Celle-ci s'ouvre dans un nouvel onglet où vous pouvez travailler avec la tâche comme si elle était exécutée localement.

Pour accéder au terminal du nœud sur lequel l'application s'exécute, par exemple pour en surveiller les performances, cliquez sur le bouton situé à côté de *Host* commençant par `>_`. Une fenêtre de terminal s'ouvrira alors dans votre navigateur où vous pouvez exécuter directement des commandes sur le nœud.

Si vous souhaitez mettre fin à la tâche pour une quelconque raison, vous pouvez le faire en cliquant sur le bouton rouge *Cancel* dans le panneau de la tâche, sur la page *My Interactive Sessions*.

* [Applications interactives, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=9Fapd_d6jiNT6QqA&t=2118)

### Applications installées

Les applications suivantes sont prises en charge :

* [JupyterLab/Notebook](https://jupyter.org)
* [Rstudio](https://posit.co/products/open-source/rstudio/?sid=1)
* [VSCode](https://code.visualstudio.com)
* Trillium Desktop
* [ParaView](https://www.paraview.org)
* [Forge DDT/MAP](https://www.linaroforge.com)
* [MATLAB](https://www.mathworks.com/products/matlab.html)
* [Ovito](https://www.ovito.org)
* [SAS](https://www.sas.com/en_ca/home.html)<sup>4</sup>
* [Stata](https://www.stata.com)<sup>4</sup>
* [Open Composer](https://github.com/RIKEN-RCCS/OpenComposer)

Pour faire installer d'autres applications, écrivez à [support@scinet.utoronto.ca](mailto:support@scinet.utoronto.ca).

* [JupyterLab, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=Xxvu96XYVMNHocq8&t=2469)
* [Bureau, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

## Configurer JupyterLab

Il y a deux façons d'exécuter JupyterLab.

**Option 1** : Utiliser Python 3 par défaut (ipykernel)

Le noyau par défaut inclut les paquets Python préinstallés suivants : `numpy`, `redis`, `jwcrypto`, `jupyterlmod`, `matplotlib`, `h5py`, `cython`, `pandas`, `ipympl`, `jupyterlab_favorites` et `jupyter-resource-usage`. Vous pouvez démarrer une session JupyterLab avec ce noyau et utiliser ces paquets sans configuration supplémentaire. Si vous souhaitez utiliser d'autres paquets, vous pouvez charger les modules requis avant de démarrer votre noyau via l'onglet *Software Modules*, situé à l'extrême gauche de l'interface. Si votre noyau est déjà en cours d'exécution, vous devrez l'arrêter puis le redémarrer pour que les modifications soient prises en compte. Pour ce faire, cliquez sur *Kernel > Shut Down Kernel* dans le menu du haut.

Pour utiliser un paquet Python qui n'est pas installé par défaut ou qui n'est pas inclus en tant que module logiciel, vous pouvez créer un environnement virtuel Python avec les paquets requis installés et l'exécuter en tant que noyau JupyterLab (voir l'option 2 ci-dessous).

**Option 2** : Travailler dans un environnement virtuel Python que vous avez créé.

À partir d'un terminal (lancé soit dans JupyterLab, soit en cliquant sur *Cluster → Accès à l'interface Trillium* dans la barre de navigation OnDemand), vous pouvez créer votre propre environnement virtuel Python et installer les paquets nécessaires. Par exemple, pour créer un environnement virtuel nommé *myenv* et installer le paquet numpy, exécutez

```bash
[username@tri-login01]$ module load python/3.14.2
[username@tri-login01]$ virtualenv --no-download ~/.virtualenvs/myenv
[username@tri-login01]$ source ~/.virtualenvs/myenv/bin/activate
```

```bash
(myenv)[username@tri-login01]$ pip install numpy
```

Pour convertir cela en noyau JupyterLab, exécutez la commande suivante à partir de l'environnement virtuel activé.

```bash
(myenv)[username@tri-login01]$ venv2jup
```

Au lancement d'une session JupyterLab, votre environnement virtuel *myenv* apparaîtra comme option du noyau.

## Extensions de VS Code

Par défaut, VS Code offre environ 40 extensions. Vous pouvez aussi installer vos propres extensions.  

Pour les versions de code-server d'avant novembre 2026, suivez ces étapes :

* Dans un terminal, créez des liens symboliques vers les extensions code-serveur qui se trouvent dans votre répertoire `HOME`.

```bash
module load code-server
export CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions
mkdir -p $CODESERVER_EXTENSIONS_DIR
cp $MODULE_CODESERVER_EXTENSIONS_DIR/extensions.json $CODESERVER_EXTENSIONS_DIR
for f in $MODULE_CODESERVER_EXTENSIONS_DIR/*-*; do ln -s $f $CODESERVER_EXTENSIONS_DIR; done
```

* Ajoutez la commande suivante à votre fichier `~/.bashrc` : `CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions`
* Lancez une nouvelle session VS Code interactive et vous pourrez installer vos extensions.

### LibreChat

LibreChat est un assistant IA basé sur le web qui utilise le service d'inférence IA de SciNet. La documentation officielle de LibreChat se trouve [ici](https://www.librechat.ai/docs).

Chaque session dispose d'un espace isolé (sandbox) privé situé à `/scratch/<username>/librechat-workspace`, également affiché sur la carte de session. Placez tous les fichiers que vous souhaitez que l'assistant lise ou modifie dans ce répertoire ; vos fichiers situés à l'extérieur ne sont pas exposés à l'assistant.

Deux outils sont activés par défaut et peuvent être désactivés (ou activés) à partir du menu **+** dans la boîte de clavardage :
* **Sandbox files** — lire et écrire des fichiers dans l'espace isolé.
* **Run commands** — exécuter des commandes dans l'espace isolé. Les compilateurs (`gcc`, `g++`), `make`, `git` et les utilitaires courants sont disponibles ; les noms d'interpréteurs et de coquilles (Python, bash) sont rejetés. Utilisez les compilateurs pour compiler et exécuter du code.

**LibreChat peut :**
* Clavarder avec l'IA de SciNet dans votre navigateur. L'inférence s'exécute sur le service IA de SciNet, la session ne nécessite donc ni GPU ni modèle local.
* Lire et écrire des fichiers dans l'espace isolé de la session.
* Compiler et exécuter du code dans l'espace isolé : par exemple, `gcc`, `g++`, `make`, `git` et les outils de ligne de commande courants sont disponibles.
* Lire la pile logicielle sous `/cvmfs/`.

**LibreChat ne peut pas :**
* Exécuter Python, des coquilles ou d'autres interpréteurs via l'outil de commande ; ces noms sont rejetés par conception.
* Voir ou modifier vos autres fichiers à l'extérieur de l'espace isolé, y compris le reste de l'espace scratch, home et project.
* Soumettre ou gérer des tâches Slurm. Il peut vous suggérer des commandes à exécuter, mais il ne peut pas appeler `sbatch`, `srun` ou `squeue`.
* Rechercher sur le Web avec un outil intégré : il n'y a pas d'intégration de recherche ou de navigation sur le Web pour le moment.

### Permissions

L'assistant agit avec vos permissions. Ses outils sont limités à votre compte et il ne peut rien faire que vous ne puissiez faire vous-même.

Les instructions (prompts) et tous les fichiers de l'espace isolé que l'assistant lit sont envoyés au service IA de SciNet. Ne mettez pas de données sensibles dans le clavardage ou dans l'espace isolé.

## Interfaces graphiques

Si vous souhaitez exécuter un logiciel doté d'une interface graphique et qui n'est pas installé comme application interactive, par exemple Octave, vous pouvez utiliser l'application *Trillium Desktop*. Cette application fournit un environnement de bureau à distance accessible via votre navigateur web. Dans l'exemple suivant, nous exécutons l'interface graphique d'Octave.

1. Sous l'onglet *Interactive Apps*, sélectionnez *Trillium Desktop* dans le menu déroulant.
2. Dans la page de soumission des tâches qui s'affiche, choisissez le nombre de cœurs et la quantité de mémoire à allouer à votre session, ainsi que la durée de la tâche (en heures). Cliquez ensuite sur le bouton *Launch* pour ajouter votre tâche à la file d'attente.
3. La page *My Interactive Sessions* sera affichée. Une fois votre tâche en cours d'exécution, vous pourrez améliorer la qualité et la compression de l'image de la session de bureau. Dépendant de la vitesse de votre connexion Internet, vous pouvez réduire ces paramètres pour améliorer les performances et la réactivité du bureau. Cliquez sur le bouton *Connect to Trillium Desktop* pour lancer l'environnement de bureau distant dans un nouvel onglet.
* Une fois que l'environnement de bureau est chargé, ouvrez une fenêtre de terminal à l'aide du raccourci sur le bureau et chargez les modules nécessaires à Octave.
```bash
$ module load StdEnv/2023 gcc/12.3 openmpi/4.1.5 octave/7.2.0
```
* Lancez ensuite l'interface graphique d'Octave en saisissant `octave --gui` dans la fenêtre de terminal.

L'interface graphique d'Octave devrait maintenant apparaître dans l'environnement de bureau distant. Vous pouvez utiliser cette méthode pour exécuter d'autres applications graphiques ; assurez-vous simplement de charger les modules appropriés avant de lancer l'application. Les applications peuvent avoir différentes méthodes pour lancer leur interface graphique ; veuillez consulter la documentation pour chacune des applications. Pour voir la liste des binaires installés pour une application particulière en consultant sa variable d'environnement, ici pour la liste des binaires Octave, lancez :
`ls $EBROOTOCTAVE/bin`

* [Interface Octave, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

## Soumettre une tâche

Open OnDemand offre également une interface qui permet de soumettre des tâches en lots à Trillium. Ceci peut s'avérer utile lorsque vous avez besoin de plus de ressources que celles fournies par les tâches interactives, par exemple un accès exclusif à 192 cœurs et 755 Go de mémoire sur un nœud de calcul de Trillium.

L'application [Open Composer](https://github.com/RIKEN-RCCS/OpenComposer) offre plusieurs scripts modèles que vous pouvez soumettre directement à l'ordonnanceur. Elle offre aussi sous l'onglet *History*, une interface pour faire le suivi des tâches que vous avez soumises.  
Vous avez accès à Open Composer sous le menu déroulant *Jobs* ou en cliquant sur un modèle de script.

Une fois le modèle sélectionné, la page de soumission de tâche est affichée. Celle-ci est en deux parties : les paramètres de la tâche à gauche et le script à droite. Les paramètres vous permettent de contrôler les ressources utilisées, comme le nombre de nœuds, le nombre de tâches par nœud, la durée d'exécution et le nom du fichier de sortie. Le script affiche le texte qui sera soumis à l'ordonnanceur. Toute modification apportée aux paramètres se reflète automatiquement dans le script. Vous pouvez également modifier le script directement.

Les champs dans le haut de la page servent à modifier la manière dont la tâche sera soumise.

* *Script Location* indique le répertoire dans lequel le script sera sauvegardé et la tâche sera exécutée.
* *Script Name* indique le nom du fichier qui contient le script pour la tâche.
* *Job Name* indique le nom de la tâche tel qu'il sera dans la queue.
* *Cluster* permet de choisir la grappe sur laquelle la tâche sera soumise, par exemple Trillium (par défaut) ou Trillium-GPU. En sélectionnant Trillium-GPU, un paramètre s'ajoutera pour demander des ressources GPU.

Une fois que votre script est bien défini, cliquez sur le bouton *Submit* pour soumettre la tâche à l'ordonnanceur et enregistrer le script dans *Script Location*. Si tout se passe bien, un message de confirmation sera affiché, avec l'identifiant de la tâche.

Remarque : Les scripts modèles sont des exemples de base que vous devrez adapter à vos besoins spécifiques, notamment en chargeant les modules requis et en spécifiant les fichiers d’entrée/sortie. Le script doit également respecter les limites imposées par l'ordonnanceur Slurm. Voir [Restrictions particulières à Trillium](../clusters/trillium_quickstart.md) pour plus d’information sur la rédaction des scripts.

Pour des instructions détaillées sur Open Composer, voir [le manuel d'utilisation](https://riken-rccs.github.io/OpenComposer/docs/manual.html).

* [Open Composer, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=r5vcEw-lgM7xSJ6_&t=4263)

### Suivi des tâches dans Open Composer

Sous l'onglet *History* se trouve la liste de toutes vos tâches, avec leur état (en attente, en cours d'exécution, terminée, échec). Pour raffiner une recherche, utilisez le champ *Filter* ou cliquez dans les cases à cocher ci-dessous. En cliquant sur les différentes colonnes, des informations spécifiques à chaque tâche seront affichées.

* *Job ID* affiche la tâche dans [my.SciNet](https://my.scinet.utoronto.ca/) avec les statistiques de performance et des détails au sujet de Slurm. Le message *Not found or not permitted* paraît si la tâche est encore en attente ou si elle a été supprimée. 
* *Application* affiche une fenêtre pour modifier le script du modèle utilisé.
* *Script Location* ouvre une fenêtre de l'endroit où se trouve le script. Cliquez sur la petite icône de terminal pour ouvrir un terminal au même endroit.
* *Script Name* affiche le script soumis à l'ordonnanceur.

Pour modifier ou soumettre de nouveau une tâche déjà soumise, cliquez sur le script dans la colonne *Script Name* puis sur *Load Parameters*. La page de soumission de la tâche sera affichée et vous pourrez faire les modifications voulues.

### Applications prises en charge

Présentement, Open Composer prend en charge les applications suivantes pour l'ordonnanceur Slurm :

* [MPI](../software/mpi.md)
* [OpenMP](../programming/openmp.md)
* Hybrid MPI/OpenMP
* [Python](../software/python.md)
* [R](../software/r.md)
* [VASP](../software/vasp.md)

## Suivi des tâches

Pour obtenir un aperçu de toutes vos tâches en attente, utilisez l'interface de suivi des tâches. Sous l'onglet *Jobs*, sélectionnez *Active Jobs*. Vous pouvez utiliser le champ de texte *Filter* en haut à droite. Pour trier une colonne, cliquez sur son en-tête, par exemple par statut (en cours, terminée, échec, etc.). Cliquez sur le bouton à gauche d'une tâche pour obtenir des informations supplémentaires, telles que l'heure de début et de fin, la liste des nœuds et le compte auquel se rapporte l'utilisation des ressources. Pour afficher toutes les tâches en attente, cliquez sur le menu déroulant en haut à droite et sélectionnez *All Jobs*. Une vue plus détaillée de vos tâches est disponible sur [le portail myscinet](https://my.scinet.utoronto.ca).

* [Tâches actives, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=rf_JMYBFz9ytpkR_&t=1818)

## Accès via terminal

Si vous préférez utiliser un terminal pour interagir avec la grappe, Open OnDemand met à votre disposition un terminal web pour accéder à l'interface ligne de commande. Pour ce faire, rendez-vous dans l'onglet *Clusters* et sélectionnez *Trillium Shell Access*. Une nouvelle fenêtre de terminal s'ouvrira alors dans votre navigateur, où vous pouvez exécuter des commandes comme dans une session de terminal classique.

* [Terminal, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=REh17mvUn8q50iys&t=1904)

## Modules logiciels

Trillium offre plusieurs logiciels accessibles via des modules. Ces modules peuvent être chargés dans vos sessions interactives, votre terminal ou vos scripts de tâches dans Open Composer. Vous pouvez consulter les modules disponibles et leurs versions grâce à l'application *Module Browser*, sous l'onglet *Clusters* de la barre de navigation. Le navigateur de modules fournit également une commande à exécuter dans le terminal pour charger un module spécifique, ce qui peut s'avérer utile lors de la rédaction de scripts de tâches.

## Debogage

Si vous rencontrez des erreurs lors de l'utilisation d'une tâche interactive, vous pouvez consulter les fichiers de journalisation. Pour y accéder, rendez-vous sous l'onglet *My Interactive Sessions* et sélectionnez votre session active. Cliquez sur le lien `output.log` pour ouvrir un nouvel onglet affichant la sortie de votre tâche. Ce fichier contient la sortie standard et les messages d'erreur générés par la tâche, ce qui peut vous aider à identifier les problèmes qui seraient survenus pendant la session. Si vous avez besoin d'assistance, cliquez sur le bouton d'assistance qui se trouve dans la carte de la session. Veuillez inclure le fichier `output.log` et toute autre information pertinente afin de nous permettre de vous aider plus efficacement.

## Dépannage

### État de session indéterminé, erreur *Your session has entered a bad state.*

Cette erreur survient quand le processus de calcul perd la trace de la session Open OnDemand, par exemple pendant des travaux de maintenance lorsque les nœuds de calcul et l'ordonnanceur sont relancés.

**Solution**

Cette procédure peut échouer si l'ordonnanceur n'est pas en fonction. 
1. Cliquez sur le bouton *Cancel*.
2. Consultez le fichier *output.log* pour lire les messages d'erreur ou les avis de maintenance, s'il y a lieu.
3. Soumettez votre session de nouveau.

Si ceci ne fonctionne pas, cliquez sur le bouton *Submit Support Ticket* et joignez le fichier *output.log* ; notre équipe technique examinera le problème.

## Tutoriels

Vidéos de SciNet (en anglais) :
* [Tableau de bord](https://youtu.be/XRozBBKwA8c?si=fmks5--qaAfm6Zat&t=1316)
* [Navigateur](https://youtu.be/XRozBBKwA8c?si=e6Z2PvHRsCVmTKAQ&t=1510)
* [Tâches interactives](https://youtu.be/XRozBBKwA8c?si=9Fapd_d6jiNT6QqA&t=2118)
* [JupyterLab](https://youtu.be/XRozBBKwA8c?si=Xxvu96XYVMNHocq8&t=2469)
* [Bureau](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)
* [Soumettre des tâches avec Open Composer](https://youtu.be/XRozBBKwA8c?si=r5vcEw-lgM7xSJ6_&t=4263)
* [Terminal](https://youtu.be/XRozBBKwA8c?si=REh17mvUn8q50iys&t=1904)
* [Suivi des tâches](https://youtu.be/XRozBBKwA8c?si=rf_JMYBFz9ytpkR_&t=1818)

## Comparaison avec JupyterHub

| Fonctionnalité | JupyterHub (hors service définitivement) | Open OnDemand |
| --- | --- | --- |
| Authentification | mot de passe | mot de passe et authentification multifacteur |
| Première installation | 2017 | 2025 |
| Plus récente mise à jour | 2021 | 2025 |
| Supporte | Jupyter Notebook, JupyterLab (R, Python, Julia) | Jupyter Notebook, JupyterLab (R, Python), Rstudio, VSCode, Desktop, SAS<sup>4</sup>, Stata<sup>4</sup>, ParaView, Forge DDT/MAP, MATLAB |
| Arrêt et reprise plus tard | oui | oui<sup>1</sup> |
| Terminal de commande | non | oui |
| Gestion des fichiers | oui (limitée) | oui |
| Suivi des tâches | non | oui |
| Soumission des tâches | non | oui |
| Maximum de cœurs | 8 cœurs<sup>2</sup> | 20 cœurs (8 pour mémoire forte)<sup>3</sup> |
| Maximum de mémoire | 48 Go<sup>2</sup> | 85 Go (500 Go pour mémoire forte)<sup>3</sup> |
| Maximum de durée | 3 jours<sup>2</sup> | 3 jours<sup>3</sup> |
| Système d'exploitation | CentOS 7 | RockyLinux 9 |
| Piles logicielles | NiaEnv, CCEnv | CCEnv |
| Notification des problèmes de système | non | oui |
| Notification des quotas de l'utilisateur | non | oui |
| Journalisation des erreurs | non | oui |
| Matériel | 1 x CPU de 40 Intel "CascadeLake" cœurs à 2.5 GHz, 1 To de RAM | 62 x CPU de 40 cœurs Intel CascadeLake à 2.5 GHz, 180 Go de RAM (par défaut)<br>3 x CPU de 40 cœurs Intel CascadeLake à 2.5 GHz, 1 To de RAM (mémoire forte)<br>4 x GPU NVIDIA H100 80GB<br>1 x CPU9 de 6 cœurs AMD EPYC 9654 CPU à 2.4 GHz, 810 Go de RAM |

<sup>1</sup> À l'intérieur des limites demandées.

<sup>2</sup> Parce que les limites pour JupyterHub n'ont pas été implémentées très strictement, elles peuvent temporairement être surpassées.

<sup>3</sup> Demander les limites avant de lancer une application.

<sup>4</sup> Vous devez détenir une licence.