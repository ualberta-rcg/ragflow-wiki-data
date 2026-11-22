---
title: "Modules/fr"
slug: "modules"
lang: "fr"

source_wiki_title: "Modules/fr"
source_hash: "8e092b178530ac7a399e147e9cde44f1"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:54:53.607339+00:00"

tags:
  []

keywords:
  - "module Python"
  - "Standard software environments"
  - "wheel"
  - "module Lmod"
  - "environnement virtuel"

questions:
  - "Quelle est la fonction principale des modules Lmod et comment permettent‑ils de modifier l’environnement du shell pour utiliser des paquets ou des versions de logiciels spécifiques ?"
  - "En quoi un module Python diffère‑t‑il d’un paquet Python, et quelles sont les étapes nécessaires pour importer ou installer ces modules, notamment via les « wheels » et les environnements virtuels ?"
  - "Quels environnements logiciels standards sont fournis (par ex. StdEnv/2020) et quelles optimisations CPU (AVX, AVX2, AVX512) sont proposées pour les modules Lmod ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

En programmation, un module est un logiciel indépendant et interchangeable qui contient tout ce qu'il faut pour fournir une certaine fonctionnalité.

Selon le contexte, le terme *module* peut avoir sens différent. Nous décrivons ici quelques types de modules et suggérons d'autres références de documentation.

## Précision

### Modules Lmod

Aussi nommés *modules d'environnement*, les modules Lmod sont employés pour modifier votre environnement (*shell*) pour permettre l'utilisation d'un paquet logiciel ou d'une version d'un logiciel autre que celle offerte par défaut, par exemple pour les compilateurs (voir [Utiliser des modules](utiliser_des_modules.md)).

### Modules Python

Un module Python est un fichier constitué habituellement de code Python qui peut être chargé avec les énoncés `import ...` ou `from ... import ...`. Un paquet Python est une collection de modules Python; notez que les termes *paquet* et *module* sont souvent employés sans distinction.

Certains modules Python tels que Numpy peuvent être importés si vous chargez d'abord le module Lmod `scipy-stack` au niveau du *shell*
(voir [Pile logicielle SciPy](../software/python.md)).

Nous offrons une importante collection de [*wheels* Python](../software/python.md)
qui sont des modules précompilés compatibles avec nos [environnements logiciels standards](standard_software_environments.md).
Avant d'importer des modules d'un *wheel*, vous devez créer un [environnement virtuel](../software/python.md).

Les modules Python qui ne sont ni dans le module Lmod `scipy-stack` ni dans notre collection de *wheels* peuvent être installés à partir de l'internet tel que décrit dans [Installer des paquets](../software/python.md).

## Pour plus d'information

*   [Logiciels disponibles](available_software.md)
*   [Environnements logiciels standards](standard_software_environments.md); par défaut, la collection de modules est `StdEnv/2020` (depuis le 1er avril 2021)
*   Modules Lmod optimisés avec [instructions CPU](standard_software_environments.md) pour AVX, **AVX2** et **AVX512**
*   Liste des pages de notre site wiki relatives aux logiciels du commerce ou offerts avec licence