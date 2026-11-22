---
title: "Visualization/fr"
slug: "visualization"
lang: "fr"

source_wiki_title: "Visualization/fr"
source_hash: "88b5208b4f6709518673397ef3a66e70"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:13:17.423297+00:00"

tags:
  - software

keywords:
  - "python's matplotlib"
  - "Xvfb"
  - "Webinaires"
  - "tâche interactive"
  - "ParaView"
  - "VisIt"
  - "traitement graphique intensif"
  - "ParaView & VisIt"
  - "connexion SSH"
  - "xmgrace"
  - "YT"
  - "serveur X"
  - "VMD"
  - "Gnuplot"
  - "VNC"
  - "VTK"
  - "redirection X11"
  - "remote visualization tools (X-forwarding and VNC)"
  - "SciNet"
  - "visualisation distante"

questions:
  - "Quels sont les principaux paquets de visualisation 3D présentés et quelles sont leurs fonctionnalités clés ?"
  - "Quelle méthode de visualisation interactive est recommandée sur les grappes de l’Alliance, et comment le mode client‑serveur fonctionne‑t‑il avec ParaView et VisIt ?"
  - "Quelles options de visualisation à distance sont disponibles (X11, VNC, etc.) et quelles sont leurs limites ou recommandations d’usage ?"
  - "Comment se connecter à la grappe et lancer une application graphique en utilisant la redirection X11 ou VNC ?"
  - "Quelles sont les méthodes (Xvfb, vglrun) pour exécuter des applications graphiques en mode headless et dans quels cas les privilégier ?"
  - "Quels ateliers de formation en visualisation sont disponibles et comment contacter le support pour les organiser ?"
  - "Pourquoi faut‑il éviter la redirection X11 pour les traitements graphiques intensifs ?"
  - "Dans quels cas spécifiques peut‑on se connecter aux grappes via SSH avec redirection X11 ?"
  - "Quelle exigence doit être remplie sur l’ordinateur local pour pouvoir utiliser la redirection X11 ?"
  - "Quels outils de visualisation (Gnuplot, xmgrace, X‑forwarding, VNC, matplotlib, etc.) sont présentés dans le cours « ss2016_visualization‑I.pdf » ?"
  - "Où et quand s’est déroulée l’école d’été 2016 en Ontario, et qui était l’intervenant principal ?"
  - "Quel aperçu du logiciel ParaView et de VisIt est proposé dans le document « ss2016_visualization‑II.pdf » ?"
  - "Quels webinaires et présentations courtes sont répertoriés sur la page « Visualization Resources » du partenaire de l’Ouest canadien ?"
  - "Quelles ressources supplémentaires (présentations, documents, liens) sont proposées pour la visualisation scientifique et qui en sont les auteurs ou intervenants ?"
  - "Où trouver les informations de dépannage, les partenaires régionaux et les contacts du soutien technique mentionnés dans la section correspondante ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Paquets populaires

### ParaView
[ParaView](http://www.paraview.org) est un outil d'usage général de visualisation tridimensionnelle pour les domaines scientifiques.
Ce logiciel libre fonctionne sous Linux, Windows et Mac; traite la plupart des formats de données; offre plusieurs modes de rendu; utilise les scripts Python; et peut gérer des dizaines de milliers de processeurs pour produire des rendus à partir de grands ensembles de données.

*   [page wiki de l'Alliance](paraview.md)
*   [documentation](http://www.paraview.org/documentation)
*   [galerie](http://www.paraview.org/gallery)
*   [wiki](http://www.paraview.org/Wiki/ParaView)
*   [scriptage Python](http://www.paraview.org/Wiki/ParaView/Python_)

### VisIt
Semblable à ParaView, le logiciel libre d'usage général [VisIt](https://wci.llnl.gov/simulation/computer-codes/visit/) est un outil d'analyse et de visualisation tridimensionnelle, capable d'opérer sur un poste de travail ou dans un environnement CHP avec des dizaines de milliers de processeurs.

*   [page wiki de l'Alliance](visit.md)
*   [site web de VisIt](https://visit-dav.github.io/visit-website)
*   [galerie VisIt](https://visit-dav.github.io/visit-website/examples)
*   [wiki de la communauté d'utilisateurs](http://www.visitusers.org/)
*   [tutoriels](http://www.visitusers.org/index.php?title=VisIt_Tutorial) avec [jeux de données d'exemple](http://www.visitusers.org/index.php?title=Tutorial_Data)

### VMD
[VMD](http://www.ks.uiuc.edu/Research/vmd) est un logiciel libre pour afficher, animer et analyser les grands systèmes moléculaires en mode tridimensionnel. C'est un outil de visualisation multiplateforme (macOS X, Linux, Windows) qui accepte les scripts Tcl et Python. Capable d'intégrer un grand nombre de plugiciels (*plugins*), l'application permet de travailler avec plusieurs formats de données moléculaires.

*   [page wiki de l'Alliance](vmd.md)
*   [Guide d'utilisateur de VMD](http://www.ks.uiuc.edu/Research/vmd/current/ug)

### VTK
VTK (*Visualization Toolkit*) est une boîte à outils logiciels 3D ouverts pour le traitement des images et la visualisation. Comprenant une bibliothèque de classes C++ et d'interfaces pour plusieurs langages interprétés dont Tcl/Tk, Java et Python, VTK a servi de base à plusieurs excellents logiciels de visualisation comme ParaView et VisIt.

*   [page wiki de l'Alliance](vtk.md)
*   [tutoriels](https://itk.org/Wiki/VTK/Tutorials)

### YT
YT est une bibliothèque Python pour l'analyse et la visualisation de données volumétriques multirésolution. Développée au départ pour les données de simulation en astrophysique, elle peut traiter toutes les données uniformes multirésolution sur les particules et dans des maillages non structurés cartésiens et curvilignes.

*   [page wiki de l'Alliance](yt.md)

## Utiliser nos grappes

Il existe plusieurs options de travail à distance. Règle générale, pour un rendu interactif, nous recommandons autant que possible la visualisation **client-serveur** avec des nœuds interactifs ou de haute priorité. Pour une visualisation non interactive, nous recommandons les tâches en lot avec des nœuds de calcul réguliers.

D'autres options moins efficaces sont la redirection X11 et VNC qui, dans le cas de certains paquets, sont les seules options d'interface utilisateur à distance.

### Visualisation interactive client-serveur

En mode client-serveur (avec ParaView et VisIt), les données sont traitées sur la grappe à distance avec le rendu sur CPU ou GPU, alors que vous travaillez avec une interface utilisateur client sur votre ordinateur. Pour configurer la visualisation client-serveur, voyez les pages [ParaView](paraview.md) et [VisIt](visit.md).

### Fenêtres à distance avec redirection X11

Règle générale, il faut éviter la redirection X11 pour le traitement graphique intensif puisqu'il y a beaucoup d'interactions et que la vitesse est moindre qu'avec VNC (ci-dessous). Par contre, dans certains cas, vous pouvez vous connecter à nos grappes via SSH par X11, comme indiqué ci-dessous. Un serveur X doit être installé sur votre ordinateur.

#### Rorqual, Fir, Nibi, Narval

Connectez-vous à la grappe avec l'indicateur `-X/-Y` pour la redirection X11. Vous pouvez démarrer votre application graphique dans le nœud de connexion (pour les petites visualisations).

```bash
module load vmd
vmd
```

Vous pouvez aussi demander des ressources interactives avec un nœud de calcul (visualisations d'envergure).

```bash
salloc --time=1:00:0 --ntasks=1 --mem=3500 --account=def-someprof --x11
```

Une fois que la tâche est en exécution, démarrez l'application graphique à l'intérieur de la tâche.

```bash
module load vmd
vmd
```

#### Trillium

Puisque le temps d'exécution dans les nœuds de connexion est limité, vous pourriez demander une tâche test afin de disposer de plus de temps pour explorer et visualiser vos données. Un avantage serait que vous auriez accès à 40 cœurs sur chacun des nœuds demandés. Pour utiliser une session de visualisation interactive, suivez les directives ci-dessous.

1.  Connectez-vous via SSH à `trillium.alliancecan.ca` avec l'indicateur `-X/-Y` pour la redirection X11.
2.  Demandez une tâche interactive.
    ```bash
    debugjob
    ```
    Ceci vous connectera à un nœud, par exemple "niaXYZW".
3.  Démarrez l'application graphique (ici, VMD).
    ```bash
    module load vmd
    vmd
    ```
4.  Quittez la session de débogage.

### Écrans virtuels avec Xvfb

Certaines applications insistent pour afficher les résultats sous forme graphique, mais il n'est pas vraiment nécessaire de les voir parce qu'ils sont enregistrés dans un fichier.
Pour travailler sans l'affichage des graphiques, la tâche peut être soumise par lots sur un CPU ou un GPU; pour ceci, exécutez l'application avec les commandes Xvfb (*X virtual framebuffer*) suivantes:

```bash
xvfb-run <nom-de-l-application>
```

si vous travaillez avec un CPU

```bash
xvfb-run vglrun -d egl <nom-de-l-application>
```

si vous travaillez avec un GPU. Dans ce cas, vous devez réserver un GPU (voir [Ordonnancement Slurm des tâches exécutées avec GPU](../running-jobs/using_gpus_with_slurm.md)). Remarquez que si le GPU est surchargé, il pourrait ne pas être plus rapide qu'un CPU. L'étalonnage est donc important pour éviter d'utiliser des GPU qui sont plus coûteux.

### Connexion à distance par VNC

Il peut souvent être utile de démarrer une interface utilisateur graphique pour certaines applications comme MATLAB, mais faire ceci par redirection X peut ralentir de beaucoup la connexion au serveur. Nous recommandons d'utiliser VNC pour démarrer et se connecter à distance. Pour plus d'information, voyez la [page VNC](../interactive/vnc.md).

## Formation

Si vous êtes intéressé à organiser un atelier à votre établissement, écrivez à [support@tech.alliancecan.ca](mailto:support@tech.alliancecan.ca).

### Ateliers d'une journée ou demi-journée
*   [atelier VisIt](https://docs.alliancecan.ca/mediawiki/images/5/5d/Visit201606.pdf), HPCS 2016 à Edmonton, *Marcelo Ponce* et *Alex Razoumov*
*   [atelier ParaView](https://docs.alliancecan.ca/mediawiki/images/6/6c/Paraview201707.pdf), juillet 2017, *Alex Razoumov*
*   [Gnuplot, xmgrace, outils de visualisation à distance (redirection X11 et VNC), Matplotlib avec Python](https://support.scinet.utoronto.ca/~mponce/courses/ss2016/ss2016_visualization-I.pdf), école d'été 2016 en Ontario, *Marcelo Ponce* (SciNet, Université de Toronto)
*   [Bref aperçu de ParaView et VisIt](https://support.scinet.utoronto.ca/~mponce/courses/ss2016/ss2016_visualization-II.pdf) école d'été 2016 en Ontario, *Marcelo Ponce* (SciNet, Université de Toronto)

### Séminaires Web et autres brèves présentations

Les [Ressources de visualisation du partenaire de l'Ouest canadien](https://training.westdri.ca/tools/visualization) présentent des diapositives et des vidéos de plusieurs webinaires:

*   Série YT: « Utiliser YT pour l’analyse et la visualisation de données volumétriques » (Partie 1) et « Travailler avec des objets de données dans YT » (Partie 2)
*   « Visualisation scientifique avec Plotly »
*   « Nouvelles techniques de visualisation du défi Visualize This 2017 »
*   « Visualisation de données sur les superordinateurs de Calcul Canada »; recettes et démos client-serveur avec ParaView et scripts batch ParaView sur partitions CPU et GPU de nos grappes de calcul
*   « Utiliser ParaViewWeb pour la visualisation 3D et l’analyse de données dans un navigateur web »
*   « Scriptage et autres sujets avancés en visualisation avec VisIt »
*   « Rendu basé sur CPU avec OSPRay »
*   « Graphes 3D avec NetworkX, VTK et ParaView »
*   « Visualisation de graphes avec Gephi »

Autres présentations:

*   [Infographie à distance sur le système GPC de SciNet (client-serveur et VNC)](https://oldwiki.scinet.utoronto.ca/wiki/images/5/51/Remoteviz.pdf), rencontre du SciNet User Group d'octobre 2015, *Ramses van Zon* (SciNet, Université de Toronto)
*   [Notions de base de VisIt](https://support.scinet.utoronto.ca/education/go.php/242/file_storage/index.php/download/1/files%5B%5D/6399/), rencontre du SciNet User Group de février 2016, *Marcelo Ponce* (SciNet, Université de Toronto)
*   [Introduction à la visualisation de réseaux complexes avec Python](https://oldwiki.scinet.utoronto.ca/wiki/images/e/ea/8_ComplexNetworks.pdf), *Marcelo Ponce* (SciNet, Université de Toronto)
*   [Introduction à la programmation d'interface utilisateur graphique (GUI) avec Tkinter](https://oldwiki.scinet.utoronto.ca/wiki/images/9/9c/Tkinter.pdf), septembre 2014, *Erik Spence* (SciNet, Université de Toronto)

## Trucs et astuces

Vous pouvez ajouter ici vos propres scripts et autres renseignements qui ne se trouvent pas dans la documentation signalée sur cette page. Ils pourraient s'avérer intéressants pour d'autres utilisateurs.

## Partenaires régionaux et autres références

*   [**Page de l'équipe nationale pour la visualisation** (comprend plusieurs exemples)](https://ccvis.netlify.app)
*   [Webinaires archivés, Université Simon-Fraser](https://training.westdri.ca/tools/visualization)

### [SciNet, le CHP à l'Université de Toronto](http://www.scinet.utoronto.ca)
*   [Tests et débogage](../clusters/trillium_quickstart.md#tests-et-débogage) pour la redirection X11 et les sessions graphiques interactives sur Trillium
*   [VNC](../interactive/vnc.md) pour l'accès à un bureau à distance

## Dépannage
Contactez le [soutien technique](../support/technical_support.md).