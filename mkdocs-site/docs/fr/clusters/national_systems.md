---
title: "National systems/fr"
slug: "national_systems"
lang: "fr"

source_wiki_title: "National systems/fr"
source_hash: "0edfe2025f85e5a431ef936614223858"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:37:24.272175+00:00"

tags:
  []

keywords:
  - "Killarney"
  - "grappes de calcul"
  - "systèmes dédiés"
  - "Amii"
  - "tâches massivement parallèles"
  - "Mila"
  - "nuage IaaS"
  - "Institut Vecteur"
  - "Vulcan"
  - "intelligence artificielle"
  - "Environnement informatique pancanadien de l’IA"
  - "nœuds GPU"
  - "EIPIA"
  - "communauté de recherche canadienne"

questions:
  - "Quels sont les trois groupes de nœuds proposés dans les grappes de calcul d’usage général et quelles sont leurs caractéristiques de mémoire ?"
  - "En quoi une grappe dédiée aux tâches massivement parallèles (ex. Trillium) diffère‑t‑elle d’une grappe d’usage général ?"
  - "Quels services et quelles ressources sont fournis par le nuage IaaS basé sur OpenStack, et quels sont les noms des nuages actuellement en production ?"
  - "Quels sont les projets ou institutions mentionnés dans le texte et quels liens leur sont associés ?"
  - "Quel statut « en production » est indiqué pour chaque entité listée ?"
  - "Où se situent géographiquement les organisations Mila, Institut Vecteur et Amii mentionnées ?"
  - "Quel rôle joue l’Environnement informatique pancanadien de l’IA (EIPIA) dans le soutien aux besoins émergents de la communauté de recherche canadienne en intelligence artificielle ?"
  - "Quels instituts ou organisations sont répertoriés comme participants aux grappes de l’EIPIA selon le tableau présenté ?"
  - "Quel est l’état actuel de fonctionnement ou de déploiement des grappes de l’EIPIA mentionnées dans le texte ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Grappes de calcul

La plupart de nos grappes sont d'usage général et sont conçues pour l'exécution de plusieurs types de tâches. Elles comportent des nœuds qui présentent des caractéristiques différentes et qui sont classés selon trois groupes :
*   nœuds de base (*base nodes*) qui ont typiquement environ 4 Go de mémoire par cœur;
*   nœuds de grande capacité (*large-memory nodes*) qui ont typiquement plus de 8 Go par cœur;
*   nœuds GPU (*GPU nodes*) qui ont des [processeurs graphiques](https://fr.wikipedia.org/wiki/Processeur_graphique).
Une grappe qui prend en charge des tâches massivement parallèles est mieux conçue pour les tâches utilisant plusieurs nœuds que ne l'est une grappe d'usage général. Son architecture est plus homogène et ses politiques d'ordonnancement pourraient différer (voir [Restrictions particulières à Trillium](trillium_quickstart.md)).

Toutes les grappes disposent de stockage de haute performance. Dans le tableau ci-dessous, cliquez sur le nom d'une grappe pour connaître les détails sur le nombre de nœuds disponibles, le nombre et les modèles de CPU et de GPU le stockage, la mémoire et le stockage.

### Liste des grappes de calcul

| Grappe | Type | Sous-systèmes | État |
|---|---|---|---|
| [Fir](../software/fir.md) | usage général | * fir-compute<br>* fir-gpu<br>* fir-storage | en production |
| [Narval](narval.md) | usage général | * narval-compute<br>* narval-gpu<br>* narval-storage | en production |
| [Nibi](nibi.md) | usage général | * nibi-compute<br>* nibi-storage<br>* nibi-storage | en production |
| [Rorqual](rorqual.md) | usage général | * rorqual-compute<br>* rorqual-gpu<br>* rorqual-storage | en production |
| [Trillium](trillium.md) | tâches massivement parallèles | * trillium-compute<br>* trillium-gpu<br>* trillium-storage | en production |

## Nuage (IaaS)

Notre service infonuagique est offert selon le modèle IaaS (*Infrastructure as a Service*) basé sur OpenStack.

| Nuage | Sous-systèmes | Description | État |
|---|---|---|---|
| [Nuage Arbutus](../cloud/cloud_resources.md#nuage-arbutus) | * arbutus-compute-cloud<br>* arbutus-persistent-cloud<br>* arbutus-dcache | * vCPU, VGPU, RAM<br>* Disque local éphémère<br>* Stockage de volumes et instantanés<br>* Stockage sur des systèmes de fichiers partagés<br>* Stockage objet<br>* Adresses IP flottantes<br>* Stockage dCache | En production |
| [Nuage Béluga](../cloud/cloud_resources.md) | * beluga-compute-cloud<br>* beluga-persistent-cloud | * vCPU, RAM<br>* Disque local éphémère<br>* Stockage de volumes et instantanés<br>* Adresses IP flottantes | En production |
| [Nuage Cedar](../cloud/cloud_resources.md#nuage-cedar) | * cedar-persistent-cloud<br>* cedar-compute-cloud | * vCPU, RAM<br>* Disque local éphémère<br>* Stockage de volumes et instantanés<br>* Adresses IP flottantes | En production |
| [Nuage Graham](../cloud/cloud_resources.md) | * graham-persistent-cloud | * vCPU, RAM<br>* Disque local éphémère<br>* Stockage de volumes et instantanés<br>* Adresses IP flottantes | En production |

## Grappes EIPIA

Les [grappes de l'Environnement informatique pancanadien de l’IA (EIPIA)](https://www.alliancecan.ca/fr/nos-services/calcul-informatique-de-pointe/environnement-de-calcul-pan-canadien-pour-lintelligence-artificielle-ecpia) sont des systèmes dédiés aux besoins émergeants de la communauté de recherche canadienne en intelligence artificielle.

| Nom | Institut | État |
|---|---|---|
| [TamIA](tamia.md) | [Mila](https://mila.quebec/) | en production |
| [Killarney](killarney.md) | [Institut Vecteur](https://vectorinstitute.ai/) | en production |
| [Vulcan](vulcan.md) | [Amii](https://www.amii.ca/) | en production |