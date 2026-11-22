---
title: "SubatomicPhysics/fr"
slug: "subatomicphysics"
lang: "fr"

source_wiki_title: "SubatomicPhysics/fr"
source_hash: "f79bcc73ba6c5b6ce88e98c2f8b3007e"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:03:52.400816+00:00"

tags:
  []

keywords:
  - "Calcul Canada"
  - "ATLAS"
  - "ducc"
  - "liste des images publiées automatiquement"
  - "invocation d'une image Singularity"
  - "images sous /cvmfs/unpacked.cern.ch"
  - "téléchargement local du conteneur pour performance"
  - "3.2.0"
  - "Singularity"
  - "atlas-grid-centos7"
  - "HEP_OSLibs"
  - "exécutable Singularity dépend du site"
  - "versions Singularity 2.6.1"
  - "3.3.0"
  - "Graph Driver"
  - "CVMFS"

questions:
  - "Quels dépôts et configurations sont recommandés pour installer les logiciels de physique subatomique sur les nœuds de calcul de Calcul Canada ?"
  - "Pourquoi l’utilisation de conteneurs Singularity est‑elle privilégiée plutôt que les configurations basées sur HEP_OSLibs sur l’infrastructure CentOS‑7 de Calcul Canada ?"
  - "Où trouver les images de conteneurs Singularity et la documentation de déploiement pour les expériences ATLAS et WLCG ?"
  - "Où les images Singularity sont‑elles situées selon le texte ?"
  - "Pourquoi l’exécutable Singularity diffère‑t‑il d’un site de Calcul Canada à l’autre et quelles versions sont actuellement proposées ?"
  - "Quelles sont les deux méthodes d’invocation d’un conteneur depuis un dépôt CVMFS et quels bénéfices chacune peut‑elle apporter ?"
  - "Comment peut‑on instancier des images directement depuis CVMFS en utilisant le plugiciel Graph Driver ?"
  - "Où trouver la documentation complète du projet ducc ainsi que la liste des images publiées automatiquement ?"
  - "Quelle procédure faut‑il suivre pour demander l’ajout d’une image supplémentaire à la liste des images publiées (par exemple : atlas‑grid‑centos7) ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Logiciels de physique subatomique et de physique des hautes énergies

Voyez aussi la page Installation en astrophysique et physique des hautes énergies.

La plupart des groupes de physique subatomique expérimentale utilisent les dépôts CVMFS du CERN, du consortium Open Science Grid et des dépôts spécifiques pour chacune des expériences.

La configuration CCenv qui est à la disposition des utilisateurs réguliers peut créer des conflits avec certaines configurations de ces dépôts parce que l'accès se fait avec Nix et EasyBuild à partir du dépôt CVMFS `soft.computecanada.ca` de Calcul Canada plutôt que par le logiciel installé sur le système d'exploitation de base des nœuds de calcul.

Les utilisateurs ATLAS trouveront de l'information utile dans les pages du twiki TRIUMF.
!!! note "À propos des configurations Tier-3"
    Utilisez les configurations recommandées pour Tier-3 plutôt que de réinventer les techniques décrites plus bas.

*   [Twiki ATLAS Canada - Compute Canada Tier3s](https://twiki.atlas-canada.ca/bin/view/AtlasCanada/ComputeCanadaTier3s)
*   [Twiki ATLAS Canada - Containers](https://twiki.atlas-canada.ca/bin/view/AtlasCanada/Containers)

Plusieurs configurations présupposent que les nœuds de base sont configurés avec le paquet [HEP_OSLibs](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/master/README.md) [1], ce qui **n'est pas le cas** de nos nœuds de calcul. Il serait possible de fonctionner avec certaines configurations simples du dépôt `sft.cern.ch`, mais l'approche recommandée est plutôt d'utiliser des conteneurs Singularity où les RPM requis sont installés (voir ci-dessous), ce qui permet en plus d'utiliser plusieurs bases de systèmes d'exploitation (par exemple SL6) sur l'infrastructure CentOS-7 de Calcul Canada.

Pour configurer une vue CentOS7 à partir de `sft.cern.ch` qui comprend les chemins nécessaires aux compilateurs geant4, ROOT, etc. :

```bash
source /cvmfs/sft.cern.ch/lcg/views/setupViews.sh LCG_95 x86_64-centos7-gcc8-opt
```

Les configurations disponibles de `arch-os-compiler` pour LCG_95 sont :
```
x86_64-centos7-gcc7-dbg
x86_64-centos7-gcc7-opt
x86_64-centos7-gcc8-dbg
x86_64-centos7-gcc8-opt
x86_64-slc6-gcc62-opt
x86_64-slc6-gcc7-dbg
x86_64-slc6-gcc7-opt
x86_64-slc6-gcc8-dbg
x86_64-slc6-gcc8-opt
x86_64-ubuntu1804-gcc7-opt
x86_64-ubuntu1804-gcc8-dbg
x86_64-ubuntu1804-gcc8-opt
```

[1] Une liste de tous les RPM installés via HEPOS_Libs pour CentOS7 se trouve sur [https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt](https://gitlab.cern.ch/linuxsupport/rpms/HEP_OSlibs/blob/7.2.11-3.el7/dependencies/HEP_OSlibs.x86_64.dependencies-recursive-flat.txt).

### Exécution dans un conteneur

En date de mai 2020, nous connaissons deux dépôts principaux pour des images de conteneurs pour les logiciels de physique des hautes énergies; ils sont distribués via les dépôts CVMFS.
*   ATLAS : Les distributions des images Singularity sont bien documentées dans [https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment](https://twiki.cern.ch/twiki/bin/view/AtlasComputing/ADCContainersDeployment)
    *   Images contenues dans un fichier archive unique (*packed images*) : `/cvmfs/atlas.cern.ch/repo/containers/images/singularity/`
    *   Images contenues dans un répertoire (*unpacked images*) : `/cvmfs/atlas.cern.ch/repo/containers/fs/singularity/`

*   WLCG : dépôt (*unpacked repository*). Ce projet de développement utilise [DUCC](https://cvmfs.readthedocs.io/en/stable/cpt-ducc.html) pour publier automatiquement dans CVMFS les images de conteneurs d'un registre Docker. Les images sont publiées dans CVMFS selon un format de structure de répertoire standard qui est utilisé par Singularity ainsi que selon le format en couches utilisé par Docker, ce qui permet d'instancier des images directement de CVMFS avec le plugiciel [Graph Driver](https://cvmfs.readthedocs.io/en/stable/cpt-graphdriver.html). Vous trouverez plus de documentation sur ce projet sur [https://github.com/cvmfs/ducc](https://github.com/cvmfs/ducc). La [liste des images publiées automatiquement](https://gitlab.cern.ch/unpacked/sync/blob/master/recipe.yaml) inclut l'image `atlas-grid-centos7`. Vous pouvez demander de fusionner à cette liste une image additionnelle.
    *   Les images sont sous `/cvmfs/unpacked.cern.ch/`.

## Invoquer une image Singularity

L'exécutable Singularity est quelque peu différent selon le site de Calcul Canada parce qu'il est démarré dans un environnement `setuid` par défaut et donc installé ailleurs qu'avec les logiciels CVMFS habituels de Calcul Canada. Plusieurs versions sont disponibles sur chacun des sites et les valeurs par défaut peuvent être modifiées; il est donc préférable d'invoquer la version nécessaire (présentement, ce sont possiblement 2.6.1, 3.2.0 et 3.3.0).

Pour invoquer un conteneur à partir d'un dépôt CVMFS vous pouvez soit le faire directement puisque l'image sera cachée, soit le télécharger localement ce qui peut améliorer la performance, dépendant du système.