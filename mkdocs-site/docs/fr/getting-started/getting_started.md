---
title: "Getting started/fr"
slug: "getting_started"
lang: "fr"

source_wiki_title: "Getting started/fr"
source_hash: "d4cf0bec95327001e2b9fccb627801be"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:52:39.601892+00:00"

tags:
  []

keywords:
  - "grappes d'usage général"
  - "partenaires régionaux"
  - "logiciels"
  - "logiciels disponibles"
  - "besoins en mémoire"
  - "tamIA"
  - "tâches parallèles intensives"
  - "service de transfert Globus"
  - "environnement virtuel Python"
  - "Killarney"
  - "formation"
  - "Environnement de calcul pan-canadien"
  - "grappe"
  - "CCDB"
  - "Vulcan"

questions:
  - "Quels systèmes de calcul sont disponibles sur le portail CCDB et quelles sont leurs particularités ?"
  - "Comment créer un compte CCDB, s’authentifier (MFA) et accéder aux ressources pour soumettre des travaux ?"
  - "Quels guides et outils sont fournis pour le transfert de données, l’installation de logiciels (Python, R) et l’utilisation du cloud ou de Globus ?"
  - "Pourquoi le terme « grappe » est‑il privilégié pour désigner nos superordinateurs plutôt que « superordinateur » ?"
  - "Quels critères (logiciels, licences, automatisation, compatibilité Linux, besoins en mémoire, puissance, stockage, bande passante, fréquence d’exécution) doivent être renseignés pour choisir le système le plus adapté à vos besoins ?"
  - "Quelles sont les principales activités de formation proposées par les partenaires régionaux et comment peut‑on y accéder (en ligne ou en personne) ?"
  - "Quels sont les objectifs principaux des grappes Killarney, tamIA et Vulcan au sein de l'Environnement de calcul pan‑canadien pour l'intelligence artificielle (ECPIA) ?"
  - "Pourquoi ces grappes sont‑elles spécifiquement conçues pour les tâches parallèles intensives de plus de 1000 cœurs ?"
  - "Comment ces ressources de calcul contribuent‑elles à la recherche en intelligence artificielle au Canada ?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Qu'est-ce que vous voulez faire?

*   Si vous ne possédez pas de compte, voyez
    *   Demander un compte CCDB
    *   Authentification multifacteur
    *   Foire aux questions sur le portail CCDB.
*   Si vous avez de l'expérience en calcul de haute performance (CHP) et que vous voulez vous connecter à une grappe, vous voudrez savoir
    *   quels sont les [systèmes disponibles](#quels-sont-les-systemes-disponibles) et comment vous y connecter;
    *   quels sont les [logiciels disponibles](../programming/available_software.md);
    *   comment [utiliser les modules](../programming/utiliser_des_modules.md);
    *   comment soumettre une tâche;
    *   comment les [systèmes de fichiers](../storage-and-data/storage_and_file_management.md) sont organisés.
*   Pour vous initier au CHP
    *   apprenez comment vous connecter à nos grappes de CHP avec [SSH](ssh.md) ou [votre navigateur web](../interactive/jupyterhub.md);
    *   lisez cette introduction à Linux;
    *   voyez comment [transférer des données](transferring_data.md), soit vers nos systèmes, soit en provenance de ceux-ci.
*   Pour connaître les ressources qui sont disponibles pour une discipline particulière, consultez les guides spécialisés :
    *   [Intelligence artificielle et apprentissage machine](../software/ai-ml/ai_and_machine_learning.md)
    *   [Bio-informatique](../software/bioinformatics/bioinformatics.md)
    *   [Simulation biomoléculaire](../software/molecular-sim/biomolecular_simulation.md)
    *   [Chimie computationnelle](../software/chemistry/computational_chemistry.md)
    *   [Mécanique des fluides numérique](../programming/computational_fluid_dynamics.md)
    *   [Systèmes d'information géographique](../software/gis.md)
    *   [Visualisation](../software/visualization.md)
*   Si vous avez des centaines de gigaoctets de données à transférer entre les serveurs, lisez à propos du [service de transfert Globus](globus.md).
*   Apprenez à installer des modules Python dans un environnement virtuel en lisant la page [Python](../software/python.md), sections *Créer et utiliser un environnement virtuel* et suivantes.
*   Apprenez à [installer des paquets R](../software/r.md).
*   Pour utiliser des logiciels qui ne sont pas conçus pour fonctionner sur nos grappes de CHP, vous pourriez utiliser l'[environnement infonuagique](../cloud/cloud.md).

Pour toute autre question, vous pouvez utiliser le champ de recherche dans le coin supérieur droit de la présente page, consulter [notre documentation technique](../general/technical_documentation.md) ou encore [nous joindre par courriel](../support/technical_support.md).

## Nom d'utilisateur et mot de passe

Le mot de passe pour vous connecter à nos systèmes est [le même que vous utilisez pour vous connecter à CCDB](https://ccdb.alliancecan.ca/). Votre nom d'utilisateur est affiché au haut de la page CCDB.

## Quels sont les systèmes disponibles?

Dans le [Portail CCDB](https://ccdb.alliancecan.ca/me/access_systems), sous l'onglet **Ressources**, cliquez sur **Accès aux systèmes** pour demander la permission d'accéder aux systèmes que vous voulez utiliser.

*   [Arbutus](../cloud/cloud_resources.md#nuage-arbutus) est un nuage pour configurer et exécuter des instances virtuelles. Pour savoir comment y accéder, voyez [Service infonuagique](../cloud/cloud.md).
*   [Fir](../software/fir.md), Narval, [Nibi](../clusters/nibi.md) et Rorqual sont des **grappes d'usage général** (*superordinateurs*) qui sont composées de différents types de nœuds, incluant des nœuds à grande mémoire et des nœuds avec des accélérateurs comme les GPU.
*   [Trillium](../clusters/trillium.md) est une grappe homogène (*superordinateur*) conçue pour les **tâches parallèles intensives** (>1000 cœurs).
*   [Killarney](../clusters/killarney.md), tamIA et [Vulcan](../clusters/vulcan.md) sont des grappes de l'Environnement de calcul pan-canadien pour l'intelligence artificielle [ECPIA](https://www.alliancecan.ca/fr/nos-services/calcul-informatique-de-pointe/environnement-de-calcul-pan-canadien-pour-lintelligence-artificielle-ecpia) et sont conçues pour **la recherche en IA**.

Pour désigner un superordinateur, nous privilégions le terme *grappe* qui représente mieux l'architecture de nos systèmes; plusieurs ordinateurs distincts (*nœuds*) forment une unité semblable à une grappe.

### Quels sont les systèmes qui répondent à mes besoins?

Répondre à cette question n'est pas facile puisqu'ils peuvent subvenir à un large éventail de besoins. Si vous avez besoin de clarifications, n'hésitez pas à communiquer avec le [soutien technique](../support/technical_support.md).

Les questions suivantes nous aideront à identifier les ressources pertinentes :

*   Quels sont les logiciels que vous voulez utiliser?
    *   Les logiciels doivent-ils être sous licence commerciale?
    *   Les logiciels peuvent-ils opérer sans l'intervention d'un utilisateur? Peuvent-ils être contrôlés par un fichier de commandes ou faut-il passer par une interface graphique?
    *   Les logiciels peuvent-ils fonctionner sous Linux?
*   Pour une tâche type, quels sont les besoins en mémoire, temps, puissance de traitement, accélération, espace de stockage, bande passante sur le réseau, etc.? (fournir une estimation)
*   À quelle fréquence ce type de tâche sera-t-il exécuté?

Si vous ne connaissez pas les réponses à ces questions, notre équipe technique peut vous guider et vous indiquer les ressources appropriées.

## Quelles sont les activités de formation?

La plupart des ateliers sont organisés par nos partenaires régionaux; ils sont offerts en ligne ou en personne et pour tous les niveaux d'expertise.

*   WestDRI (Colombie-Britannique et provinces des Prairies)
    *   [site web de matériel de formation](https://training.westdri.ca), cliquez sur l'image pour *Prochaines sessions* ou explorez le menu de navigation dans le haut de la page
    *   [UAlberta ARC Bootcamp](https://www.ualberta.ca/information-services-and-technology/research-computing/bootcamps.html)
*   [SHARCNET](https://www.sharcnet.ca) (Ontario)
    *   [Calendrier](https://www.sharcnet.ca/my/news/calendar)
    *   [YouTube](http://youtube.sharcnet.ca/)
    *   [Ateliers en ligne](https://training.sharcnet.ca/)
*   [SciNet](https://www.scinethpc.ca) (Ontario)
    *   [Site de formation](https://education.scinet.utoronto.ca)
    *   [YouTube](https://www.youtube.com/c/SciNetHPCattheUniversityofToronto)
*   [Calcul Québec](https://www.calculquebec.ca/fr/) (Québec)
    *   [Événements](https://calculquebec.eventbrite.ca/)
    *   [Formation](https://www.calculquebec.ca/services-aux-chercheurs/formation/)
*   [ACENET](https://www.ace-net.ca/) (provinces de l'Atlantique)
    *   [Formation](https://www.ace-net.ca/training.html)
    *   [YouTube](https://www.youtube.com/@ACENETDRI)
Voir aussi la liste des [événements de formation sur Explora](https://explora.alliancecan.ca/events).