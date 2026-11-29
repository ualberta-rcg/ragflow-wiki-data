---
title: "SubatomicPhysics/fr"
slug: "subatomicphysics"
lang: "fr"

source_wiki_title: "SubatomicPhysics/fr"
source_hash: "8b7c0345bb30044841176ea8e607e8be"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:40:32.781604+00:00"

tags:
  []

keywords:
  - "HEP_OSLibs"
  - "CVMFS"
  - "Graph Driver"
  - "Trillium"
  - "Singularity"
  - "atlas-grid-centos7"
  - "conteneurs Singularity"
  - "Apptainer"
  - "LCG_95"
  - "liste des images publiées automatiquement"
  - "ATLAS"
  - "conteneur"
  - "fusionner une image additionnelle"

questions:
  - "Quels problèmes la configuration CCenv peut‑elle engendrer lorsqu’elle accède aux dépôts CVMFS sur les nœuds de calcul de Calcul Canada ?"
  - "Quelle méthode est recommandée pour configurer une vue CentOS‑7 incluant les compilateurs et bibliothèques (geant4, ROOT, etc.) sur l’infrastructure de Calcul Canada ?"
  - "Où et comment accéder aux images de conteneurs Singularity pour les expériences ATLAS et WLCG distribuées via CVMFS ?"
  - "Comment accéder aux images situées sous le répertoire `/cvmfs/unpacked.cern.ch/` ?"
  - "Quelle commande et quel lien symbolique utiliser pour invoquer un conteneur avec Apptainer (alias Singularity) sur Trillium ?"
  - "Quelles sont les différences de performance entre invoquer directement une image depuis le dépôt CVMFS et la télécharger localement avant exécution ?"
  - "Comment peut‑on instancier des images directement depuis CVMFS en utilisant le plugiciel Graph Driver ?"
  - "Où trouver la documentation complète du projet DUCC et les instructions d’utilisation du Graph Driver ?"
  - "Quelle est la procédure pour proposer l’ajout d’une image supplémentaire à la liste des images publiées automatiquement (ex. : atlas‑grid‑centos7) ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Logiciels de physique subatomique et de physique des hautes énergies

Voyez aussi la page Astronomy and High Energy Physics Interactive Analysis Facility.

La plupart des groupes de physique subatomique expérimentale utilisent les dépôts CVMFS du CERN, du consortium Open Science Grid et des dépôts spécifiques pour chacune des expériences.

La configuration CCenv qui est à la disposition des utilisateurs réguliers peut créer des conflits avec certaines configurations de ces dépôts parce que l'accès se fait avec Nix et EasyBuild à partir du dépôt CVMFS `soft.computecanada.ca` de Calcul Canada plutôt que par le logiciel installé sur le système d'exploitation de base des nœuds de calcul.

Les utilisateurs ATLAS trouveront de l'information utile dans les pages du twiki TRIUMF.

!!! note "À noter"
    Utilisez les configurations recommandées pour Tier-3 plutôt que de réinventer les techniques décrites plus bas.

*   <https://twiki.atlas-canada.ca/bin/view/AtlasCanada/ComputeCanadaTier3s>
*   <https://twiki.atlas-canada.ca/bin/view/AtlasCanada/Containers>

Plusieurs configurations présupposent que les nœuds de base sont configurés avec le paquet [HEP_OSLibs](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/master/README.md), ce qui **n'est pas le cas** de nos nœuds de calcul. Il serait possible de fonctionner avec certaines configurations simples du dépôt `sft.cern.ch`, mais l'approche recommandée est plutôt d'utiliser des conteneurs Singularity où les RPM requis sont installés (voir ci-dessous), ce qui permet en plus d'utiliser plusieurs bases de systèmes d'exploitation (par exemple SL6) sur l'infrastructure CentOS-7 de Calcul Canada.

Pour configurer une vue CentOS-7 à partir de `sft.cern.ch` qui comprend les chemins nécessaires aux compilateurs geant4, ROOT, etc. :

```bash
source /cvmfs/sft.cern.ch/lcg/views/setupViews.sh LCG_95 x86_64-centos7-gcc8-opt
```

Les configurations disponibles de `arch-os-complier` pour LCG_95 sont :
*   x86_64-centos7-gcc7-dbg
*   x86_64-centos7-gcc7-opt
*   x86_64-centos7-gcc8-dbg
*   x86_64-centos7-gcc8-opt
*   x86_64-slc6-gcc62-opt
*   x86_64-slc6-gcc7-dbg
*   x86_64-slc6-gcc7-opt
*   x86_64-slc6-gcc8-dbg
*   x86_64-slc6-gcc8-opt
*   x86_64-ubuntu1804-gcc7-opt
*   x86_64-ubuntu1804-gcc8-dbg
*   x86_64-ubuntu1804-gcc8-opt

Une liste de tous les RPM installés via HEP_OSLibs pour CentOS-7 se trouve sur <https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt>.

### Exécution dans un conteneur

En date de mai 2020, nous connaissons deux dépôts principaux pour des images de conteneurs pour les logiciels de physique des hautes énergies; ils sont distribués via les dépôts CVMFS.

*   ATLAS : Les distributions des images Singularity sont bien documentées dans <https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment>
    *   Images contenues dans un fichier archive unique (*packed images*) : `/cvmfs/atlas.cern.ch/repo/containers/images/singularity/`
    *   Images contenues dans un répertoire (*unpacked images*) : `/cvmfs/atlas.cern.ch/repo/containers/fs/singularity/`
*   WLCG : dépôt (*unpacked repository*). Ce projet de développement utilise [DUCC](https://cvmfs.readthedocs.io/en/stable/cpt-ducc.html) pour publier automatiquement dans CVMFS les images de conteneurs d'un registre Docker. Les images sont publiées dans CVMFS selon un format de structure de répertoire standard qui est utilisé par Singularity ainsi que selon le format en couches utilisé par Docker, ce qui permet d'instancier des images directement de CVMFS avec le plugiciel [Graph Driver](https://cvmfs.readthedocs.io/en/stable/cpt-graphdriver.html). Vous trouverez plus de documentation sur ce projet sur <https://github.com/cvmfs/ducc>. La [liste des images publiées automatiquement](https://gitlab.cern.ch/unpacked/sync/blob/master/recipe.yaml) inclut l'image `atlas-grid-centos7`. Vous pouvez demander de fusionner à cette liste une image additionnelle.
    *   Les images sont sous `/cvmfs/unpacked.cern.ch/`.

## Invoquer une image Singularity

Sur Trillium, les conteneurs sont exécutés avec [Apptainer](../containers/apptainer.md). Vous pouvez utiliser la commande `apptainer` et le lien symbolique `/usr/bin/singularity`.

Pour invoquer un conteneur à partir d'un dépôt CVMFS vous pouvez soit le faire directement puisque l'image sera cachée, soit le télécharger localement ce qui peut améliorer la performance, dépendant du système.