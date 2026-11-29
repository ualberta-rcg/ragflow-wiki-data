---
title: "AI inference services/fr"
slug: "ai_inference_services"
lang: "fr"

source_wiki_title: "AI inference services/fr"
source_hash: "fbe5ddae532655f79f5b8b422904f630"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:52:21.392700+00:00"

tags:
  - ai-and-machine-learning

keywords:
  - "Brine"
  - "Slurm job accounting"
  - "vLLM"
  - "SciNet Chatbot"
  - "Alliance cluster"
  - "cluster allocation"
  - "Aleph"
  - "open-source inference server"
  - "self-hosted inference"
  - "SciNet MCP servers"
  - "OpenAI-compatible API"
  - "HPC data"
  - "MCP-capable clients"
  - "read-only tools"

questions:
  - "How can I choose the appropriate Alliance AI service for my specific need (e.g., asking HPC questions, connecting my own agent, or running my own model)?"
  - "What are the main capabilities, access methods, and data‑privacy limitations of the hosted inference services Brine and Aleph?"
  - "In what ways do the SciNet Chatbot and the SciNet MCP servers differ regarding functionality, tool access, and intended usage?"
  - "What are the required steps and resources (e.g., cluster allocation, job) to run vLLM on an Alliance cluster?"
  - "How does vLLM differ from the other listed inference services in terms of provider, interface, and access method?"
  - "Where can users obtain status updates and technical support for vLLM and the other services mentioned?"
  - "What role do the read‑only tools play in exposing HPC data to MCP‑capable clients?"
  - "Which services or resources (such as Slurm, job accounting, CCDB, documentation, or files) can be queried using these tools?"
  - "In what way does the tool‑access layer differ from an inference service regarding hosting or serving a language model?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Les utilisateurs de l'Alliance ont accès à plusieurs services d'IA. Ils ne sont pas interchangeables. Certains offrent de l'inférence hébergée, l'un est un assistant qui utilise des outils en votre nom, d'autres sont des serveurs d'outils pour votre propre agent, et un est un logiciel que vous exécutez vous-même. Cette page explique les différences et fournit des liens vers la documentation de chaque service.

## Quel service me faut-il?

| Je veux... | Utiliser | Commencer ici |
| :---------- | :---------- | :---------- |
| Poser des questions sur mes tâches SciNet, mes quotas, mon stockage, mes logiciels ou ma documentation dans un navigateur | [Assistant conversationnel SciNet](scinet_chatbot.md) | [chatbot.scinet.utoronto.ca](https://chatbot.scinet.utoronto.ca) |
| Connecter mon propre agent ou client compatible MCP aux outils de calcul haute performance (CHP) | [Serveurs MCP de SciNet](scinet_mcp_servers.md) | [mcp.scinet.utoronto.ca](https://mcp.scinet.utoronto.ca) |
| Appeler un modèle hébergé depuis mon propre code | Brine ou Aleph | [Nibi](../../clusters/nibi.md) section 5.9, ou Aleph |
| Discuter avec un modèle hébergé dans un navigateur sans clé API | [Aleph OpenWebUI](https://llm.vulcan.alliancecan.ca) | Aleph |
| Exécuter mon propre modèle sur une grappe | vLLM | vLLM |

## Inférence hébergée

Les services d'inférence hébergée exécutent un modèle pour vous et exposent une API. Vous n'avez pas à installer ou à gérer le serveur de modèles.

### Brine

Brine est la plateforme d'IA en tant que service de SHARCNET, hébergée dans le centre de données Nibi. Elle fournit une API toujours active, compatible avec OpenAI, pour les modèles hébergés qui prennent en charge le clavardage, l'appel d'outils et la transcription audio. L'accès se fait sur demande. Voir la section 5.9 de [Nibi](../../clusters/nibi.md), « Brine : plateforme d'IA en tant que service ».

Brine traite les données sur du matériel situé au Canada. Il s'agit toujours d'un service partagé : ne lui envoyez pas de données sensibles. La page Nibi énumère les catégories à éviter.

### Aleph

Aleph est la passerelle d'inférence IA sur la grappe Vulcan de l'Université de l'Alberta. Elle offre des points d'accès compatibles avec OpenAI et Anthropic, ainsi qu'une interface de clavardage par navigateur. Une clé personnelle est générée automatiquement lors de votre première connexion à Vulcan. Aleph est une preuve de concept sans entente de niveau de service; la capacité est partagée. Voir Aleph.

## Assistants et serveurs d'outils

Ces services ne fournissent pas de point d'accès de modèle pour votre application. L'assistant utilise un modèle pour répondre aux questions et appelle des outils en votre nom. Les serveurs MCP exposent les outils eux-mêmes.

### Assistant conversationnel SciNet

L'[Assistant conversationnel SciNet](scinet_chatbot.md) est un assistant de soutien basé sur un navigateur pour les questions de calcul haute performance (CHP) de SciNet et de l'Alliance. Il peut consulter votre historique de tâches, votre position dans la file d'attente, l'utilisation de votre allocation, vos quotas de stockage, vos enregistrements CCDB et vos fichiers, vérifier l'accessibilité du serveur de licences et rechercher dans la documentation de l'Alliance et de SciNet. Il est en lecture seule : il ne peut ni soumettre ni modifier des tâches ou des fichiers.

### Serveurs MCP de SciNet

Les [Serveurs MCP de SciNet](scinet_mcp_servers.md) exposent les mêmes données de calcul haute performance (CHP) aux clients compatibles MCP via des outils en lecture seule. Utilisez-les lorsque vous souhaitez que votre propre agent ou client interroge Slurm, la comptabilité des tâches, le CCDB, la documentation ou vos fichiers. Ils constituent une couche d'accès aux outils, et non un service d'inférence : ils n'hébergent ni ne servent de modèle linguistique.

## Inférence auto-hébergée

### vLLM

vLLM est un serveur d'inférence *open source* (à code source ouvert) que vous pouvez installer et exécuter dans une tâche sur une grappe de l'Alliance. Vous choisissez le modèle, exécutez le serveur et gérez le point d'accès. Voir vLLM.

## Comparaison

| Service | Fournisseur | Ce qu'il fournit | Interface | Accès |
| :---------- | :---------- | :---------- | :---------- | :---------- |
| Brine | SHARCNET | Inférence hébergée sur Nibi | API compatible OpenAI | Accès sur demande; voir la section 5.9 de [Nibi](../../clusters/nibi.md) |
| [Aleph](https://inference.vulcan.alliancecan.ca/) | Université de l'Alberta | Inférence hébergée sur Vulcan | APIs compatibles OpenAI et Anthropic; clavardage web | Accès Vulcan; clé générée à la première connexion |
| [Assistant conversationnel SciNet](scinet_chatbot.md) | SciNet | Assistant de soutien CHP avec outils en lecture seule | Navigateur web | Compte de l'Alliance |
| [Serveurs MCP de SciNet](scinet_mcp_servers.md) | SciNet | Outils CHP en lecture seule pour clients MCP | MCP sur HTTPS | Compte de l'Alliance et un jeton généré |
| vLLM | Code source ouvert, géré par vous | Inférence auto-hébergée | API compatible OpenAI | Allocation de grappe et une tâche |

## Comptes et accès

L'assistant conversationnel SciNet requiert un compte de l'Alliance. Les serveurs MCP de SciNet nécessitent également un jeton API SciNet MCP, généré dans le [portail de jetons](https://token.scinet.utoronto.ca). L'accès à Brine se fait sur demande. Aleph requiert un accès à Vulcan. vLLM requiert une allocation de grappe et une tâche.

Un compte n'est pas la même chose qu'un droit d'accès. Chaque service applique les règles d'accès de la ressource qu'il lit. Par exemple, l'assistant conversationnel SciNet ne peut afficher les données de tâche de Trillium que si vous avez accès à Trillium. La page [Demander un compte CCDB](../../getting-started/apply_for_a_ccdb_account.md) explique comment obtenir un compte de l'Alliance.

## État et soutien

*   État des services de l'Alliance : [status.alliancecan.ca](https://status.alliancecan.ca)
*   État de Brine : le lien dans la section 5.9.3 de [Nibi](../../clusters/nibi.md)
*   Soutien Aleph : voir Aleph
*   Assistant conversationnel SciNet et serveurs MCP de SciNet : `support@scinet.utoronto.ca`
*   vLLM : [Soutien technique](../../support/technical_support.md)

N'incluez pas de mots de passe, de jetons API ou d'autres identifiants dans une demande de soutien.

## Pages connexes

*   [IA et apprentissage automatique](ai_and_machine_learning.md)
*   Utilisation d'agents IA
*   Démarrer avec Claude sur les grappes de l'Alliance
*   Grands modèles de langage (LLM)
*   [Trillium](../../clusters/trillium.md)
*   [Nibi](../../clusters/nibi.md)
*   Aleph
*   vLLM