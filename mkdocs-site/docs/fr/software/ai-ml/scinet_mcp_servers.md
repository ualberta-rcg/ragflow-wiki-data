---
title: "SciNet MCP servers/fr"
slug: "scinet_mcp_servers"
lang: "fr"

source_wiki_title: "SciNet MCP servers/fr"
source_hash: "0b1c22d0ec2476084315fccd894fdb3a"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:54:51.513993+00:00"

tags:
  - ai-and-machine-learning

keywords:
  []

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: false
  ragflow_synced: false
  qa_generated: false
---

Les serveurs **SciNet MCP** offrent un accès en lecture seule aux données de calcul haute performance (CHP) de SciNet et de l'Alliance via le [Protocole de Contexte du Modèle](https://modelcontextprotocol.io/) (MCP). Un client compatible MCP, tel qu'un agent d'IA ou un assistant de bureau, appelle des outils sur le serveur pour consulter les tâches, les allocations, la documentation et les fichiers.

Les serveurs constituent une couche d'accès aux outils, et non un service d'inférence. Ils n'hébergent ni ne servent de modèle linguistique et ne génèrent pas de texte. Votre client fournit le modèle; le serveur fournit les données.

## Qui peut les utiliser

Toute personne possédant un compte de l'Alliance peut se connecter au portail de jetons SciNet et créer un jeton. L'accès aux données de chaque serveur dépend toujours de vos droits :

*   `jobs`, `status`, `ccdb`, et `docs` nécessitent un compte de l'Alliance.
*   `files`, `slurm/trillium`, et `slurm/trillium-gpu` nécessitent un accès à Trillium.
*   `slurm/balam` nécessite une adhésion à [Balam](https://docs.scinet.utoronto.ca/index.php/Balam) (`lcl_balam`) et un accès actuel à Trillium.

Un jeton vous identifie. Il n'accorde pas d'accès. Les demandes de données auxquelles vous n'avez pas droit sont refusées.

## Points d'accès (Endpoints)

Tous les points d'accès utilisent le protocole HTTP en flux sur HTTPS. Utilisez le chemin d'accès exactement tel qu'indiqué; ces serveurs offrent le MCP directement sur le chemin d'accès, ne rajoutez donc pas `/mcp`.

| Point d'accès | ID de service | Données | Accès |
| :----------------------------------------- | :------------ | :----------------------------------------------------------------------------------------------------- | :------------------------------------ |
| `https://mcp.scinet.utoronto.ca/jobs`      | `jobs`        | Historique des tâches, comptabilité, efficacité, estimations de file d'attente et de temps d'attente | Compte de l'Alliance                  |
| `https://mcp.scinet.utoronto.ca/status`    | `status`      | Allocations, utilisation, parts, quotas, statut du cluster, charge des nœuds de connexion                | Compte de l'Alliance                  |
| `https://mcp.scinet.utoronto.ca/ccdb`      | `ccdb`        | Allocations CCDB et projets d'allocation de ressources                                                 | Compte de l'Alliance                  |
| `https://mcp.scinet.utoronto.ca/docs`      | `docs`        | Recherche et contenu des pages de documentation de l'Alliance et de SciNet                             | Compte de l'Alliance                  |
| `https://mcp.scinet.utoronto.ca/files`     | `file-mcp`    | Accès en lecture seule à vos fichiers personnels, de travail (scratch) et de projet                  | Accès à Trillium                      |
| `https://mcp.scinet.utoronto.ca/slurm/trillium` | `slurm-trillium` | État Slurm en direct sur Trillium                                                                      | Accès à Trillium                      |
| `https://mcp.scinet.utoronto.ca/slurm/trillium-gpu` | `slurm-trillium-gpu` | État Slurm en direct sur Trillium-GPU                                                                  | Accès à Trillium                      |
| `https://mcp.scinet.utoronto.ca/slurm/balam` | `slurm-balam` | État Slurm en direct sur [Balam](https://docs.scinet.utoronto.ca/index.php/Balam)                      | `lcl_balam` et accès à Trillium |

L'établissement de la connexion (handshake) et la liste des outils MCP sont publics. Chaque appel `tools/call` nécessite une accréditation et renvoie `401 Unauthorized` si elle est absente. Une accréditation présente mais invalide échoue lors de l'établissement de la connexion. Certains serveurs MCP utilisent un suffixe `/mcp`; ceux-ci non. Utilisez le chemin d'accès exactement tel qu'indiqué.

## Authentification

Utilisez un jeton API SciNet MCP. Il s'agit d'une accréditation autonome sous la forme `fmcpv1.*`, liée à votre nom d'utilisateur de l'Alliance et à un serveur. Créez un jeton pour chaque serveur que vous utilisez.

Le portail à l'adresse [token.scinet.utoronto.ca](https://token.scinet.utoronto.ca) est un service SciNet. Il émet des jetons uniquement pour ces serveurs MCP; ce n'est pas un service général de jetons de l'Alliance.

Pour créer un jeton :

1.  Allez à [token.scinet.utoronto.ca](https://token.scinet.utoronto.ca).
2.  Connectez-vous avec votre compte de l'Alliance.
3.  Sélectionnez le service. Les entrées Slurm n'apparaissent que si vous avez accès à ce cluster.
4.  Choisissez une durée de vie et, facultativement, un nom. La valeur par défaut est de 30 jours; le maximum est de 365 jours.
5.  Copiez le jeton lorsqu'il est affiché. Il ne sera plus affiché.

Stockez le jeton dans une variable d'environnement ou un gestionnaire de secrets. Ne le commettez pas (dans un dépôt de code), ne le collez pas dans une invite de commande et ne l'incluez pas dans un ticket de support.

Chaque jeton fonctionne sur un point d'accès. Un jeton créé pour `/jobs` ne fonctionnera pas pour `/status`.

Révoquez un jeton depuis la même page lorsque vous n'en avez plus besoin. La révocation prend effet sans attendre l'expiration du jeton.

### L'authentification n'est pas l'autorisation

Une accréditation valide prouve votre identité. Elle n'accorde pas l'accès à un cluster, à une allocation ou aux données d'un autre utilisateur. Chaque outil applique les mêmes vérifications de droits que le service SciNet correspondant. Un jeton valide peut toujours recevoir un `403 Forbidden`, un résultat vide ou un refus structuré.

Il n'y a pas de portées (scopes) par outil. Le jeton est lié à un serveur; les outils de ce serveur appliquent ensuite vos permissions.

## Connexion d'un client

Votre client doit prendre en charge le MCP via HTTP en flux et un en-tête `Authorization` personnalisé. Un client qui ne peut pas définir d'en-tête ne peut pas utiliser un jeton API SciNet MCP.

### Configuration générique

La plupart des clients acceptent une configuration JSON comme celle-ci. Les noms exacts des clés varient; consultez la documentation de votre client.

```json
{
  "mcpServers": {
    "scinet-jobs": {
      "type": "http",
      "url": "https://mcp.scinet.utoronto.ca/jobs",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN_HERE"
      }
    }
  }
}
```

Certains clients utilisent `servers` au lieu de `mcpServers`, ou `streamableHttp` au lieu de `http`. Si votre client prend en charge la substitution d'environnement, utilisez-la au lieu de coller le jeton dans le fichier.

### Claude Code

Claude Code se connecte nativement à ces serveurs via HTTP en flux. Créez un jeton API SciNet MCP pour le point d'accès, puis ajoutez le serveur avec le jeton dans un en-tête `Authorization`. Pour installer Claude Code, consultez Commencer avec Claude sur les clusters de l'Alliance.

**1. Créez un jeton** pour le point d'accès dans le [portail de jetons](https://token.scinet.utoronto.ca).

**2. Mettez-le dans une variable shell** sans le laisser dans votre historique :

```bash
read -rs MCP_TOKEN
```

Le shell attend une entrée. Collez le jeton et appuyez sur Entrée; il n'est pas affiché et n'est pas écrit dans l'historique de votre shell.

**3. Ajoutez le serveur.**

```bash
claude mcp add --transport http --scope user scinet-jobs \
  https://mcp.scinet.utoronto.ca/jobs \
  --header "Authorization: Bearer $MCP_TOKEN"
```

`--scope user` rend le serveur disponible dans chaque projet. Omettez-le pour limiter l'entrée au projet actuel.

**4. Supprimez la variable.**

```bash
unset MCP_TOKEN
```

**5. Vérifiez la connexion.**

```bash
claude mcp list
```

`scinet-jobs` devrait afficher `✔ Connected`.

**6. Appelez un outil.** Démarrez `claude`, exécutez `/mcp`, et posez une question qui utilise le serveur, par exemple « Montre-moi mes cinq dernières tâches. »

Une connexion réussie seule ne prouve pas que le jeton fonctionne. L'établissement de la connexion et la liste des outils sont publics; seul l'appel d'outil s'authentifie. Si la connexion réussit mais que chaque appel d'outil renvoie `401`, l'en-tête est manquant ou le jeton est incorrect.

Claude Code stocke l'en-tête dans `~/.claude.json`. Protégez ce fichier comme une accréditation : ne le commettez pas, ne le synchronisez pas et ne le copiez pas vers un compte partagé. Révoquez le jeton dans le portail lorsque vous n'en avez plus besoin.

Chaque jeton est lié à un point d'accès. Pour un autre serveur, créez un autre jeton et ajoutez une autre entrée :

```bash
read -rs MCP_TOKEN
claude mcp add --transport http --scope user scinet-slurm-trillium \
  https://mcp.scinet.utoronto.ca/slurm/trillium \
  --header "Authorization: Bearer $MCP_TOKEN"
unset MCP_TOKEN
```

Pour supprimer une entrée, exécutez `claude mcp remove scinet-jobs`. Supprimer l'entrée efface l'en-tête stocké mais ne révoque pas le jeton; révoquez-le également dans le portail.

Les drapeaux actuels sont documentés dans la [documentation MCP de Claude Code](https://code.claude.com/docs/en/mcp). Vérifiez `claude mcp add --help` si votre version diffère.

Le connecteur personnalisé à distance de Claude Desktop peut également envoyer des en-têtes de requête, mais cette fonctionnalité est en version bêta et n'est disponible que pour un ensemble limité d'organisations. Elle est destinée à une accréditation partagée par tous ceux qui utilisent le connecteur, et non aux jetons par utilisateur. La recette Claude Code ci-dessus est le chemin d'accès par utilisateur documenté ici.

### Test avec curl

Cette requête vérifie que le point d'accès est joignable, sans aucune bibliothèque client :

```bash
curl -sS -X POST https://mcp.scinet.utoronto.ca/jobs \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"my-client","version":"0"}}}'
```

Une réponse `200` avec un résultat JSON-RPC signifie que le point d'accès est joignable. Cela ne prouve pas que le jeton fonctionne : l'établissement de la connexion est public et réussit sans jeton. Un appel `tools/call` avec un jeton valide est le véritable test; sans un jeton, il renvoie `401`. Avec un jeton présent mais invalide, l'établissement de la connexion lui-même renvoie `401`.

Un client HTTP brut doit envoyer le `Mcp-Session-Id` renvoyé par `initialize` lors des requêtes ultérieures. Les bibliothèques clientes MCP gèrent cela pour vous.

## Outils

Les noms d'outils sont sensibles à la casse. Les tableaux listent les outils destinés aux utilisateurs. Les outils réservés au personnel ne sont pas accessibles aux utilisateurs généraux.

*Catalogue d'outils vérifié pour la dernière fois : 2026-11-20.*

### Tâches (`/jobs`)

| Outil                       | Retourne                                                                                               |
| :-------------------------- | :----------------------------------------------------------------------------------------------------- |
| `get_my_recent_jobs`        | Vos lignes de comptabilité récentes, les plus récentes en premier, avec pagination.                    |
| `get_job_details`           | Une de vos tâches, avec la commande, l'environnement et le script enregistrés si disponibles.           |
| `get_my_job_utilization`    | Utilisation CPU et GPU pour vos tâches, par tranches de temps.                                          |
| `get_job_efficiency`        | Efficacité CPU et mémoire, heures-cœurs gaspillées et ressources allouées.                               |
| `get_job_run_history`       | Historique par soumission pour un nom de tâche.                                                        |
| `get_job_gpu_diagnostics`   | Métriques DCGM par nœud et par GPU pour l'une de vos tâches.                                           |
| `get_job_status`            | L'état, le code de sortie, les temps, les ressources et l'efficacité dérivée d'une tâche.                |
| `get_account_usage`         | Utilisation des heures-cœurs et des heures-GPU par cluster, compte et QoS.                               |
| `get_my_queue`              | Vos lignes en file d'attente enregistrées en comptabilité, la plus longue attente en premier.          |
| `queue_outlook`             | Arriéré, position dans la file d'attente et estimation du temps d'attente pour une tâche en file d'attente. |

`get_my_queue` et `queue_outlook` lisent la table de comptabilité, qui ne contient pas la plupart des tâches en file d'attente. Pour la file d'attente en direct, utilisez `list_active_jobs` ou `count_jobs_in_queue` sur un point d'accès Slurm.

### Statut (`/status`)

| Outil                     | Retourne                                                                    |
| :------------------------ | :-------------------------------------------------------------------------- |
| `get_user_allocations`    | Les noms d'allocations auxquelles vous appartenez, par cluster.               |
| `get_allocation_usage`    | Les cœurs et le pourcentage utilisés d'un compte, par cluster.              |
| `get_allocation_sshare`   | Les fractions de partage par utilisateur d'un compte, par cluster.            |
| `get_disk_usage`          | Utilisation du quota pour une entrée de système de fichiers.                |
| `get_cluster_status`      | L'ordonnanceur en direct et un aperçu de l'état d'un cluster.                 |
| `get_login_node_load`     | Charge, CPU et mémoire sur les nœuds de connexion.                          |
| `get_catalog`             | Les noms de clusters et de systèmes de fichiers acceptés par le serveur.    |
| `get_user_overview`       | Vos comptes, utilisation, parts et quotas en un seul appel.                 |

### CCDB (`/ccdb`)

| Outil                                         | Retourne                                                                 |
| :-------------------------------------------- | :----------------------------------------------------------------------- |
| `get_CCDB_allocations_from_username`          | Vos projets d'allocation, identifiants RAP et champs de profil.          |
| `get_CCDB_resource_allocation_project_details_from_RAP` | Détails pour un projet d'allocation de ressources (RAP).                 |

Les appelants non-membres du personnel ne peuvent interroger que leurs propres enregistrements. Le personnel peut interroger d'autres utilisateurs.

### Slurm (`/slurm/trillium`, `/slurm/trillium-gpu`, `/slurm/balam`)

| Outil                     | Retourne                                                            |
| :------------------------ | :------------------------------------------------------------------ |
| `get_cluster_summary`     | Partitions, nombres de nœuds et un instantané de la file d'attente. |
| `list_partitions`         | Partitions, limites de temps et GRES.                               |
| `list_nodes`              | Un regroupement de nœuds par partition, ou des lignes de nœuds paginées. |
| `get_node`                | Un nœud, une liste ou une liste d'hôtes Slurm.                      |
| `list_reservations`       | Réservations et leurs fenêtres.                                     |
| `list_active_jobs`        | Lignes `squeue` en direct.                                          |
| `count_jobs_in_queue`     | Nombres de tâches en file d'attente par état et partition.          |
| `list_slurm_accounts`     | Comptes sous lesquels vous pouvez soumettre, avec les détails d'association. |
| `get_job`                 | Une tâche, un élément de tableau ou une étape de tâche.             |
| `list_job_history`        | Tâches terminées dans une plage de temps, les plus récentes en premier. |
| `get_accounting_summary`  | Totaux des tâches terminées pour une fenêtre de temps.             |

Sans un filtre `user`, `list_active_jobs` nécessite un accès du personnel; sinon, il renvoie vos tâches. `count_jobs_in_queue` et les outils de nœud et de partition à l'échelle du cluster sont ouverts à tout appelant authentifié.

### Documentation (`/docs`)

| Outil                         | Retourne                                                               |
| :---------------------------- | :--------------------------------------------------------------------- |
| `search_alliance_docs`        | Rechercher la documentation de l'Alliance et de SciNet.                  |
| `list_alliance_docs_categories` | Lister les catégories de documentation.                                  |
| `get_alliance_page_by_title`  | Trouver une page et retourner ses métadonnées.                           |
| `get_alliance_page_info`      | Métadonnées pour une page.                                             |
| `list_all_alliance_pages`     | Un répertoire paginé de pages.                                         |
| `get_alliance_page_content`   | Le contenu complet d'une page, ou une section.                         |

Les six acceptent un argument `site` pour le wiki de l'Alliance ou de SciNet.

### Fichiers (`/files`)

| Outil                     | Retourne                                                            |
| :------------------------ | :------------------------------------------------------------------ |
| `read_file`               | Lire un fichier.                                                    |
| `read_multiple_files`     | Lire plusieurs fichiers en un seul appel.                           |
| `list_directory`          | Lister un répertoire.                                               |
| `list_user_directory`     | Lister le répertoire d'un utilisateur par système de fichiers.        |
| `search_files`            | Trouver des fichiers par modèle de nom.                             |
| `get_file_info`           | Métadonnées pour un fichier ou un répertoire.                       |
| `get_directory_size`      | Taille d'un répertoire.                                             |
| `list_allowed_directories` | Les répertoires racines que vous pouvez lire.                       |

Les chemins sont restreints à vos répertoires personnels (home), de travail (scratch) et de projet. Les lectures sont plafonnées à environ 1 Mo par fichier par défaut. Le serveur est en lecture seule.

## Limites

*   **Lecture seule.** Il n'y a pas d'outil de soumission, d'annulation, d'écriture ou de suppression de tâches ou de fichiers.
*   **Portée personnelle.** Les outils renvoient vos données. Les outils du personnel sont gérés séparément, et l'accès aux fichiers d'un autre utilisateur nécessite son consentement.
*   **Paginées.** Les outils qui peuvent renvoyer des résultats volumineux rapportent `total_matching`, `returned`, `truncated`, et `next_offset`. Utilisez `limit` et `offset`.
*   **Décalage de comptabilité.** Les outils `/jobs` sont des instantanés. Vérifiez `as_of` et `data_through`. Utilisez `/slurm/*` pour l'état en direct.
*   **Plafonds de charge utile.** Certains outils plafonnent la taille de la réponse et tronquent à la limite d'une ligne; `truncated` et `next_offset` vous indiquent ce qui a été coupé.
*   **Pas de catalogue de modules en direct.** Les outils `/docs` recherchent la documentation; ils n'interrogent pas l'arborescence des modules installés.

## Sécurité

Traitez un jeton comme un mot de passe.

*   Ne mettez jamais un jeton dans une invite de commande, un ticket de support, une capture d'écran, une URL, l'historique du shell ou un fichier committé.
*   Utilisez une variable d'environnement, un gestionnaire de secrets ou un fichier de configuration client que vous seul pouvez lire.
*   Créez un jeton par serveur et révoquez les jetons que vous n'utilisez plus.
*   Si un jeton apparaît dans une invite de commande ou un lieu public, révoquez-le et créez-en un nouveau.

Chaque appel d'outil est enregistré à des fins d'audit avec le compte, l'outil, la cible, le résultat et la durée. Les arguments d'outil tels que les chemins et les termes de recherche peuvent être enregistrés. Le contenu des fichiers ne l'est pas.

Si vous soupçonnez qu'un jeton a été compromis, révoquez-le sur [token.scinet.utoronto.ca](https://token.scinet.utoronto.ca) et contactez le support.

## Dépannage

| Symptôme                                                             | Cause probable                                                                            | Que faire                                                                                                    |
| :------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| `401 Unauthorized`                                                   | Jeton manquant, expiré, révoqué ou pour le mauvais serveur; en-tête mal formé             | Créez un jeton pour ce point d'accès et envoyez `Authorization: Bearer <token>`.                              |
| Claude Code montre `Connected`, mais chaque appel d'outil échoue avec `401` | Pas d'en-tête `Authorization` (par exemple, le serveur a été ajouté sans `--header`)       | Ré-ajoutez le serveur avec `--header` et un jeton pour ce point d'accès. L'établissement de la connexion et la liste des outils sont publics, donc une connexion seule ne teste pas le jeton. |
| Claude Code montre `! Needs authentication`                          | Pas d'en-tête `Authorization`; Claude Code cherche un flux de connexion                   | Supprimez et ré-ajoutez le serveur avec `--header` et un jeton pour ce point d'accès.                        |
| `403 Forbidden`                                                      | Authentifié mais non autorisé                                                             | Vérifiez votre accès au cluster, votre allocation ou votre adhésion à [Balam](https://docs.scinet.utoronto.ca/index.php/Balam), et si vous avez demandé les données d'un autre utilisateur. |
| `404 Not Found`                                                      | Mauvais chemin                                                                            | Utilisez le point d'accès exactement tel qu'indiqué; n'ajoutez pas `/mcp`.                                    |
| `unknown_filter`                                                     | Une partition, un compte ou un utilisateur ne correspond pas                              | Utilisez l'un des noms renvoyés dans l'erreur.                                                               |
| `unknown_user`                                                       | Aucun enregistrement de comptabilité pour ce nom d'utilisateur                            | Vérifiez l'orthographe. Un compte très récent peut n'avoir encore aucune ligne.                              |
| `ambiguous_jobid`                                                    | Le même ID numérique existe sur plus d'un cluster                                         | Préfixez-le avec `tric:`, `trig:`, ou `balam:`.                                                               |
| Un résultat Slurm vide                                                | Aucune tâche ne correspond au filtre, ou vous n'avez aucune association sur ce cluster    | Vérifiez le filtre, puis `list_slurm_accounts` et votre accès CCDB.                                         |
| Lignes de comptabilité périmées                                       | Décalage d'ingestion                                                                      | Vérifiez `as_of` et `data_through`; utilisez `/slurm/*` pour l'état en direct.                             |
| Un jeton fonctionne sur un point d'accès mais pas un autre            | Les jetons sont liés à un serveur                                                         | Créez un jeton pour l'autre serveur.                                                                         |

## Statut et support

*   Statut du service de l'Alliance : [status.alliancecan.ca](https://status.alliancecan.ca)
*   Courriel : `support@scinet.utoronto.ca`
*   Documentation SciNet : [docs.scinet.utoronto.ca](https://docs.scinet.utoronto.ca)

Incluez le point d'accès, le nom de l'outil, l'heure approximative et le code d'erreur. N'incluez pas le jeton.

## Pages connexes

*   [Agent conversationnel SciNet](scinet_chatbot.md)
*   [Services d'inférence IA](ai_inference_services.md)
*   Utilisation des agents IA
*   Commencer avec Claude sur les clusters de l'Alliance
*   [Trillium](../../clusters/trillium.md)
*   [Support technique](../../support/technical_support.md)