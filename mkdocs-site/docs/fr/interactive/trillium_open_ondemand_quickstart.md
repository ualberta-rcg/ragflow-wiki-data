---
title: "Trillium Open OnDemand Quickstart/fr"
slug: "trillium_open_ondemand_quickstart"
lang: "fr"

source_wiki_title: "Trillium Open OnDemand Quickstart/fr"
source_hash: "8037cdc896f4061d968d4391e97bb4a9"
last_synced: "2026-12-13T09:55:38.276954+00:00"
last_processed: "2026-12-13T10:18:31.544331+00:00"

tags:
  []

keywords:
  - "LibreChat"
  - "GPU h100_1.10"
  - "session indéterminée"
  - "environnement virtuel Python"
  - "liste des binaires Octave"
  - "Restrictions particulières à Trillium"
  - "ER_EXTENSIONS_DIR"
  - "tutoriel vidéo"
  - "extensions VS Code"
  - "nom d'utilisateur"
  - "manuel d'utilisation"
  - "bouton Globus"
  - "modules"
  - "notification des problèmes de système"
  - "gcc g++ make git"
  - "sessions interactives"
  - "maximum de cœurs"
  - "maximum de mémoire"
  - "/scratch/<username>/librechat-workspace"
  - "système d’exploitation"
  - "cluster Trillium‑GPU"
  - "Trillium Desktop"
  - "authentification multifacteur"
  - "LibreChat (disponible bientôt)"
  - "sandbox files"
  - "Slurm"
  - "run commands"
  - "Applications prises en charge"
  - "documentation officielle LibreChat"
  - "Jupyter Notebook"
  - "modules logiciels"
  - "chargement d'un module"
  - "SciNet"
  - "chemin d'accès"
  - "installer extensions"
  - "ordonnanceur Slurm"
  - "Tutoriels vidéo"
  - "authentification"
  - "installer d'autres applications"
  - "mot de passe"
  - "Gestion des fichiers"
  - "Open Composer"
  - "Terminal web"
  - "Trillium"
  - "Open OnDemand"
  - "support@scinet.utoronto.ca"
  - "paramètres de la tâche"
  - "support ticket"
  - "modules appropriés"
  - "session VS Code interactive"
  - "soumission de tâche"
  - "documentation"
  - "Module Browser"
  - "environnement de bureau distant"
  - "output.log"
  - "Applications interactives"
  - "My Interactive Sessions"
  - "Globus"
  - "applications graphiques"
  - "JupyterLab"
  - "History"
  - "interface web"

questions:
  - "Comment activer et rendre fonctionnels les environnements virtuels Python existants sur Open OnDemand après le changement de système d’exploitation ?"
  - "Quelles sont les étapes pour se connecter au portail Open OnDemand et accéder au tableau de bord ?"
  - "Comment gérer les fichiers (navigation, création, suppression) et téléverser des fichiers volumineux, notamment en utilisant Globus et en respectant la limite de 10 Go ?"
  - "Comment accéder à l'interface web de Globus depuis Open OnDemand ?"
  - "Où se trouve le bouton Globus dans l'interface d'Open OnDemand ?"
  - "Quel est le lien entre le chemin d'accès affiché dans le navigateur Open OnDemand et celui affiché dans Globus ?"
  - "Quels paramètres peut‑on configurer lors de la soumission d’une application interactive via Open OnDemand ?"
  - "Comment accéder au terminal du nœud où l’application s’exécute et comment annuler une session interactive en cours ?"
  - "Quelles applications sont déjà installées sur la plateforme et comment demander l’ajout d’une nouvelle application ?"
  - "Comment utiliser le noyau Python 3 par défaut de JupyterLab et quels paquets Python sont déjà préinstallés ?"
  - "Quelle est la procédure complète pour créer un environnement virtuel Python, y installer des paquets, puis le convertir en noyau JupyterLab ?"
  - "Quelles étapes suivre pour installer des extensions personnalisées dans VS Code (code‑server) avant novembre 2026, et où consulter la documentation de LibreChat qui sera disponible prochainement ?"
  - "Quels logiciels et plateformes sont mentionnés dans le texte ?"
  - "Comment peut‑on demander l’installation d’applications supplémentaires ?"
  - "Où trouver le tutoriel vidéo en anglais sur JupyterLab proposé par SciNet ?"
  - "Quel rôle joue la variable `ER_EXTENSIONS_DIR` dans la configuration de code‑server ?"
  - "Comment installer des extensions après avoir lancé une nouvelle session interactive de VS Code ?"
  - "Quand LibreChat sera‑t‑il disponible et quelle technologie d’inférence IA utilise‑t‑il ?"
  - "Where is the private sandbox for each LibreChat session located, and what files can the assistant read or modify there?"
  - "Which tools are enabled by default in LibreChat, and which commands or interpreters are deliberately blocked?"
  - "What are the primary capabilities and limitations of LibreChat concerning code compilation, file operations, and interaction with external services such as Slurm or web search?"
  - "Quelle méthode faut‑il utiliser pour exécuter des applications graphiques dans un environnement de bureau distant ?"
  - "Pourquoi est‑il nécessaire de charger les modules appropriés avant de lancer une application graphique ?"
  - "Comment obtenir la liste des binaires installés pour une application particulière, par exemple Octave, en consultant sa variable d’environnement ?"
  - "Comment soumettre une tâche en lot avec Open Composer sur Trillium et quels paramètres (nombre de nœuds, tâches par nœud, durée, etc.) peut‑on configurer ?"
  - "Quels sont les champs « Script Location », « Script Name », « Job Name » et « Cluster », et comment influencent‑ils l’exécution et le suivi de la tâche ?"
  - "Quelles adaptations sont nécessaires aux scripts modèles pour respecter les exigences du chargeur de travaux Slurm et les limites spécifiques de Trillium ?"
  - "Comment filtrer et afficher les détails d’une tâche spécifique dans l’onglet « History » d’Open Composer ?"
  - "Quelles sont les applications actuellement prises en charge par Open Composer pour l’ordonnanceur Slurm ?"
  - "Comment accéder à un terminal web et charger des modules logiciels pour exécuter des commandes ou des scripts sur le cluster ?"
  - "Quelles sont les restrictions particulières à Trillium mentionnées dans le texte ?"
  - "Où peut‑on accéder au manuel d’utilisation détaillé d’Open Composer ?"
  - "Quel lien vidéo propose un tutoriel d’Open Composer en anglais et à quel moment commence‑t‑il ?"
  - "Comment charger un module spécifique dans une session interactive ou un script de tâches dans Open Composer ?"
  - "Où consulter la liste des modules disponibles et leurs versions dans Open Composer ?"
  - "Quelle commande le ''Module Browser'' fournit‑il pour charger un module depuis le terminal ?"
  - "Comment accéder et interpréter le fichier output.log pour diagnostiquer les erreurs d’une tâche interactive sous Open OnDemand ?"
  - "Quelle est la procédure recommandée lorsqu’on rencontre l’erreur « Your session has entered a bad state » dans Open OnDemand ?"
  - "Où puis‑je trouver les tutoriels vidéo et quelles sont les principales différences entre Open OnDemand et JupyterHub ?"
  - "Quelles sont les limites de ressources (nombre de cœurs, quantité de mémoire et durée maximale) pour chaque plateforme présentée ?"
  - "Quels services de suivi des tâches, de soumission, ainsi que de notification et de journalisation des erreurs sont offerts par chaque environnement ?"
  - "Quel est le matériel (CPU, RAM, GPU) et les piles logicielles disponibles sur chaque système d’exploitation indiqué ?"
  - "Quelles sont les différences d’authentification entre JupyterHub et Open OnDemand ?"
  - "Quelles sont les dates de première installation et de la mise à jour la plus récente pour chaque plateforme ?"
  - "Quels environnements de programmation (Jupyter Notebook, JupyterLab, R, Python, Julia) chaque solution prend‑elle en charge ?"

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

La plateforme Open OnDemand propose un navigateur qui permet de gérer vos fichiers et répertoires dans le système de fichiers. Pour y accéder, cliquez sur l'onglet *Files* et sélectionnez le répertoire à gérer dans le menu déroulant (`HOME`, `SCRATCH` ou `PROJECT`). Le navigateur sera affiché et vous pourrez :

* Naviguer dans vos répertoires
* Téléverser et télécharger des fichiers
* Créer des fichiers et répertoires
* Supprimer des fichiers et répertoires
* Modifier des fichiers existants

Vous pouvez aussi faire afficher les quotas de stockage en cliquant sur le lien *Storage Quotas* sous l'onglet *Files*.

### Téléverser des fichiers

La taille maximale des fichiers que vous pouvez téléverser est présentement de 10 Go. Pour téléverser un fichier plus volumineux ou si vous rencontrez des problèmes de téléversement (par exemple, en raison d'une mauvaise connexion Internet), utilisez [Globus](../getting-started/globus.md). Un bouton Globus se trouve en haut à droite. Cliquez sur ce bouton pour faire afficher l'interface web de Globus où vous pourrez vous connecter avec votre nom d'utilisateur et votre mot de passe pour votre compte. Le chemin d'accès affiché dans le navigateur Open OnDemand sera identique à celui ouvert dans Globus.

* [Navigateur, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=e6Z2PvHRsCVmTKAQ&t=1510)

## Applications interactives

Open OnDemand offre aussi des applications interactives exécutables directement depuis votre navigateur web. Sous l'onglet *Interactive Apps*, sélectionnez l'application voulue dans le menu déroulant. Ceci affiche la page de soumission des tâches, où vous pouvez choisir les paramètres de votre tâche, par exemple :

* durée de la tâche (en heures)
* nombre de cœurs demandé
* quantité de mémoire allouée (en Go)
* ressources GPU (Le seul [profil MIG disponible présentement est **h100_1.10**](../programming/multi-instance_gpu.md) qui offre 10 Go de mémoire et 1/8e de la puissance d'un GPU NVIDIA H100 entier.)
  * [Demander un GPU, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=64jipPoV-5ZzQpky&t=3025)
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
* [LibreChat](https://www.librechat.ai)

Pour faire installer d'autres applications, écrivez à [support@scinet.utoronto.ca](mailto:support@scinet.utoronto.ca).

* [JupyterLab, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=Xxvu96XYVMNHocq8&t=2469)
* [Bureau, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

### Configurer JupyterLab

Il y a deux façons d'exécuter JupyterLab.

**Option 1** : Utiliser Python 3 par défaut (ipykernel)

Le noyau par défaut inclut les paquets Python préinstallés suivants : `numpy`, `redis`, `jwcrypto`, `jupyterlmod`, `matplotlib`, `h5py`, `cython`, `pandas`, `ipympl`, `jupyterlab_favorites` et `jupyter-resource-usage`. Vous pouvez démarrer une session JupyterLab avec ce noyau et utiliser ces paquets sans configuration supplémentaire. Si vous souhaitez utiliser d'autres paquets, vous pouvez charger les modules requis avant de démarrer votre noyau via l'onglet *Software Modules*, situé à l'extrême gauche de l'interface. Si votre noyau est déjà en cours d'exécution, vous devrez l'arrêter puis le redémarrer pour que les modifications soient prises en compte. Pour ce faire, cliquez sur *Kernel > Shut Down Kernel* dans le menu du haut.

Pour utiliser un paquet Python qui n'est pas installé par défaut ou qui n'est pas inclus en tant que module logiciel, vous pouvez créer un environnement virtuel Python avec les paquets requis installés et l'exécuter en tant que noyau JupyterLab (voir l'option 2 ci-dessous).

**Option 2** : Travailler dans un [environnement virtuel Python](../software/python.md) que vous avez créé.

À partir d'un terminal (lancé soit dans JupyterLab, soit en cliquant sur *Cluster → Accès à l'interface Trillium* dans la barre de navigation OnDemand), vous pouvez créer votre propre environnement virtuel Python et installer les paquets nécessaires. Par exemple, pour créer un environnement virtuel nommé `myenv` et installer le paquet numpy, exécutez :

```bash
[username@tri-login01]$ module load python/3.14.2
[username@tri-login01]$ virtualenv --no-download ~/.virtualenvs/myenv
[username@tri-login01]$ source ~/.virtualenvs/myenv/bin/activate
```

```bash
(myenv)[username@tri-login01]$ pip install numpy
```

Pour convertir cela en noyau JupyterLab, exécutez la commande suivante à partir de l'environnement virtuel activé :

```bash
(myenv)[username@tri-login01]$ venv2jup
```

Au lancement d'une session JupyterLab, votre environnement virtuel `myenv` apparaîtra comme option du noyau.

### Extensions de VS Code

Par défaut, VS Code offre environ 40 extensions. Vous pouvez aussi installer vos propres extensions.

Pour installer vos propres extensions pour les versions du serveur de code d'avant novembre 2026, suivez ces étapes :

* Dans un terminal, créez des liens symboliques vers les extensions code-serveur qui se trouvent dans votre répertoire `HOME` :

```bash
module load code-server
export CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions
mkdir -p $CODESERVER_EXTENSIONS_DIR
cp $MODULE_CODESERVER_EXTENSIONS_DIR/extensions.json $CODESERVER_EXTENSIONS_DIR
for f in $MODULE_CODESERVER_EXTENSIONS_DIR/*-*; do ln -s $f $CODESERVER_EXTENSIONS_DIR; done
```

* Ajoutez la commande suivante à votre fichier `~/.bashrc` : `CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions`
* Lancez une nouvelle session VS Code interactive et vous pourrez installer vos extensions.

### LibreChat (disponible bientôt)

LibreChat is a browser-based AI assistant that uses SciNet's AI inference service. The official LibreChat documentation can be found [here](https://www.librechat.ai/docs).

Each session has a private sandbox at `/scratch/<username>/librechat-workspace`, also shown on the session card. Put any files you want the assistant to read or change in that directory; your files outside it are not exposed to the assistant.

Two tools are enabled by default and can be turned off (or on) from the **+** menu in the chat box:
* **Sandbox files** — read and write files in the sandbox.
* **Run commands** — run commands in the sandbox. The compilers (`gcc`, `g++`), `make`, `git` and common utilities are available; shell and interpreter names (Python, bash) are rejected. Use the compilers to build and run code.

**LibreChat can:**
* Chat with SciNet AI in your browser. Inference runs on SciNet's AI service, so the session needs no GPU or local model.
* Read and write files in the session sandbox.
* Build and run code in the sandbox: e.g. `gcc`, `g++`, `make`, `git` and common command-line tools are available.
* Read the software stack under `/cvmfs/`.

**LibreChat cannot:**
* Run Python, shells or other interpreters through the command tool; those names are rejected by design.
* See or change your other files outside the sandbox, including the rest of scratch, home and project space.
* Submit or manage Slurm jobs. It can suggest commands for you to run, but it cannot call `sbatch`, `srun` or `squeue`.
* Search the web with a built-in tool: there is no web search or browsing integration at this time.

#### Permissions

The assistant acts with your permissions. Its tools are scoped to your account, it cannot do anything you cannot do yourself.

Prompts, and any sandbox files the assistant reads, are sent to SciNet's AI service. Do not put sensitive data in the chat or in the sandbox.

## Interfaces graphiques

Si vous souhaitez exécuter un logiciel doté d'une interface graphique et qui n'est pas installé comme application interactive, par exemple Octave, vous pouvez utiliser l'application *Trillium Desktop*. Cette application fournit un environnement de bureau à distance accessible via votre navigateur web. Dans l'exemple suivant, nous exécutons l'interface graphique d'Octave.

1. Sous l'onglet *Interactive Apps*, sélectionnez *Trillium Desktop* dans le menu déroulant.
2. Dans la page de soumission des tâches qui s'affiche, choisissez le nombre de cœurs et la quantité de mémoire à allouer à votre session, ainsi que la durée de la tâche (en heures). Cliquez ensuite sur le bouton *Launch* pour ajouter votre tâche à la file d'attente.
3. La page *My Interactive Sessions* sera affichée. Une fois votre tâche en cours d'exécution, vous pourrez améliorer la qualité et la compression de l'image de la session de bureau. Dépendant de la vitesse de votre connexion Internet, vous pouvez réduire ces paramètres pour améliorer les performances et la réactivité du bureau. Cliquez sur le bouton *Connect to Trillium Desktop* pour lancer l'environnement de bureau distant dans un nouvel onglet.
4. Une fois que l'environnement de bureau est chargé, ouvrez une fenêtre de terminal à l'aide du raccourci sur le bureau et chargez les modules nécessaires à Octave :

```bash
$ module load StdEnv/2023 gcc/12.3 openmpi/4.1.5 octave/7.2.0
```

5. Lancez ensuite l'interface graphique d'Octave en saisissant `octave --gui` dans la fenêtre de terminal.

L'interface graphique d'Octave devrait maintenant apparaître dans l'environnement de bureau distant. Vous pouvez utiliser cette méthode pour exécuter d'autres applications graphiques; assurez-vous simplement de charger les modules appropriés avant de lancer l'application. Les applications peuvent avoir différentes méthodes pour lancer leur interface graphique; veuillez consulter la documentation pour chacune des applications. Pour voir la liste des binaires installés pour une application particulière en consultant sa variable d'environnement, ici pour la liste des binaires Octave, lancez `ls $EBROOTOCTAVE/bin`.

* [Interface Octave, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

## Soumettre une tâche

Open OnDemand offre également une interface qui permet de soumettre des tâches en lots à Trillium. Ceci peut s'avérer utile lorsque vous avez besoin de plus de ressources que celles fournies par les tâches interactives, par exemple un accès exclusif à 192 cœurs et 755 Go de mémoire sur un nœud de calcul de Trillium.

L'application [Open Composer](https://github.com/RIKEN-RCCS/OpenComposer) offre plusieurs scripts modèles que vous pouvez soumettre directement à l'ordonnanceur. Elle offre aussi sous l'onglet *History*, une interface pour faire le suivi des tâches que vous avez soumises. Vous avez accès à Open Composer sous le menu déroulant *Jobs* ou en cliquant sur un modèle de script.

Une fois le modèle sélectionné, la page de soumission de tâche est affichée. Celle-ci est en deux parties : les paramètres de la tâche à gauche et le script à droite. Les paramètres vous permettent de contrôler les ressources utilisées, comme le nombre de nœuds, le nombre de tâches par nœud, la durée d'exécution et le nom du fichier de sortie. Le script affiche le texte qui sera soumis à l'ordonnanceur. Toute modification apportée aux paramètres se reflète automatiquement dans le script. Vous pouvez également modifier le script directement.

Les champs dans le haut de la page servent à modifier la manière dont la tâche sera soumise :

* *Script Location* indique le répertoire dans lequel le script sera sauvegardé et la tâche sera exécutée.
* *Script Name* indique le nom du fichier qui contient le script pour la tâche.
* *Job Name* indique le nom de la tâche tel qu'il sera dans la queue.
* *Cluster* permet de choisir la grappe sur laquelle la tâche sera soumise, par exemple Trillium (par défaut) ou Trillium-GPU. En sélectionnant Trillium-GPU, un paramètre s'ajoutera pour demander des ressources GPU.

Une fois que votre script est bien défini, cliquez sur le bouton *Submit* pour soumettre la tâche à l'ordonnanceur et enregistrer le script dans *Script Location*. Si tout se passe bien, un message de confirmation sera affiché, avec l'identifiant de la tâche.

Remarque : Les scripts modèles sont des exemples de base que vous devrez adapter à vos besoins spécifiques, notamment en chargeant les modules requis et en spécifiant les fichiers d’entrée/sortie. Le script doit également respecter les limites imposées par l'ordonnanceur Slurm. Voir [Trillium Quickstart](../clusters/trillium_quickstart.md) pour plus d’information sur la rédaction des scripts.

Pour des instructions détaillées sur Open Composer, voir [le manuel d'utilisation](https://riken-rccs.github.io/OpenComposer/docs/manual.html).

* [Open Composer, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=r5vcEw-lgM7xSJ6_&t=4263)

### Suivi des tâches dans Open Composer

Sous l'onglet *History* se trouve la liste de toutes vos tâches, avec leur état (en attente, en cours d'exécution, terminée, échec). Pour raffiner une recherche, utilisez le champ *Filter* ou cliquez dans les cases à cocher ci-dessous. En cliquant sur les différentes colonnes, des informations spécifiques à chaque tâche seront affichées :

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
* VASP

## Suivi des tâches

Pour obtenir un aperçu de toutes vos tâches en attente, utilisez l'interface de suivi des tâches. Sous l'onglet *Jobs*, sélectionnez *Active Jobs*. Vous pouvez utiliser le champ de texte *Filter* en haut à droite. Pour trier une colonne, cliquez sur son en-tête, par exemple par statut (en cours, terminée, échec, etc.). Cliquez sur le bouton à gauche d'une tâche pour obtenir des informations supplémentaires, telles que l'heure de début et de fin, la liste des nœuds et le compte auquel se rapporte l'utilisation des ressources. Pour afficher toutes les tâches en attente, cliquez sur le menu déroulant en haut à droite et sélectionnez *All Jobs*. Une vue plus détaillée de vos tâches est disponible sur [le portail myscinet](https://my.scinet.utoronto.ca).

* [Tâches actives, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=rf_JMYBFz9ytpkR_&t=1818)

## Accès via terminal

Si vous préférez utiliser un terminal pour interagir avec la grappe, Open OnDemand met à votre disposition un terminal web pour accéder à l'interface ligne de commande. Pour ce faire, rendez-vous dans l'onglet *Clusters* et sélectionnez *Trillium Shell Access*. Une nouvelle fenêtre de terminal s'ouvrira alors dans votre navigateur, où vous pouvez exécuter des commandes comme dans une session de terminal classique.

* [Terminal, tutoriel vidéo de SciNet (en anglais)](https://youtu.be/XRozBBKwA8c?si=REh17mvUn8q50iys&t=1904)

## Modules logiciels

Trillium offre plusieurs logiciels accessibles via des modules. Ces modules peuvent être chargés dans vos sessions interactives, votre terminal ou vos scripts de tâches dans Open Composer. Vous pouvez consulter les modules disponibles et leurs versions grâce à l'application *Module Browser*, sous l'onglet *Clusters* de la barre de navigation. Le navigateur de modules fournit également une commande à exécuter dans le terminal pour charger un module spécifique, ce qui peut s'avérer utile lors de la rédaction de scripts de tâches.

## Debogage

Si vous rencontrez des erreurs lors de l'utilisation d'une tâche interactive, vous pouvez consulter les fichiers de journalisation. Pour y accéder, rendez-vous sous l'onglet *My Interactive Sessions* et sélectionnez votre session active. Cliquez sur le lien `output.log` pour ouvrir un nouvel onglet affichant la sortie de votre tâche. Ce fichier contient la sortie standard et les messages d'erreur générés par la tâche, ce qui peut vous aider à identifier les problèmes qui seraient survenus pendant la session. Si vous avez besoin d'assistance, cliquez sur le bouton de soutien qui se trouve dans la carte de la session. Veuillez inclure le fichier `output.log` et toute autre information pertinente afin de nous permettre de vous aider plus efficacement.

## Dépannage

### État de session indéterminé, erreur *Your session has entered a bad state.*

Cette erreur survient quand le processus de calcul perd la trace de la session Open OnDemand, par exemple pendant des travaux de maintenance lorsque les nœuds de calcul et l'ordonnanceur sont relancés.

**Solution**

Cette procédure peut échouer si l'ordonnanceur n'est pas en fonction :
1. Cliquez sur le bouton *Cancel*.
2. Consultez le fichier `output.log` pour lire les messages d'erreur ou les avis de maintenance, s'il y a lieu.
3. Soumettez votre session de nouveau.

Si ceci ne fonctionne pas, cliquez sur le bouton *Submit Support Ticket* et joignez le fichier `output.log`; notre équipe technique examinera le problème.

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
| Matériel | 1 x CPU de 40 Intel "CascadeLake" cœurs à 2.5 GHz, 1To de RAM | 62 x CPU de 40 cœurs Intel CascadeLake à 2.5 GHz, 180 Go de RAM (par défaut)<br>3 x CPU de 40 cœurs Intel CascadeLake à 2.5 GHz, 1 To de RAM (mémoire forte)<br>4 x GPU NVIDIA H100 80GB<br>1 x CPU9 de 6 cœurs AMD EPYC 9654 CPU à 2.4 GHz, 810 Go de RAM |

<sup>1</sup> À l'intérieur des limites demandées.

<sup>2</sup> Parce que les limites pour JupyterHub n'ont pas été implémentées très strictement, elles peuvent temporairement être surpassées.

<sup>3</sup> Demander les limites avant de lancer une application.

<sup>4</sup> Vous devez détenir une licence.