---
title: "SciNet Chatbot/fr"
slug: "scinet_chatbot"
lang: "fr"

source_wiki_title: "SciNet Chatbot/fr"
source_hash: "0bc21bc6f3581a71ab9aff5e363be4a9"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:53:10.731206+00:00"

tags:
  - ai-and-machine-learning

keywords:
  - "permissions"
  - "read-only"
  - "sensitive data"
  - "Technical support"
  - "job history"
  - "SciNet MCP servers"
  - "SciNet Chatbot"
  - "run commands on a cluster"
  - "Trillium"
  - "approximate time"
  - "documentation search"
  - "allocation usage"
  - "docs.scinet.utoronto.ca"
  - "Alliance account"
  - "status.alliancecan.ca"
  - "delete files"
  - "check commands before running"
  - "Data protection"
  - "live module tree"
  - "audit log"
  - "user's jobs"
  - "support@scinet.utoronto.ca"
  - "support"
  - "AI inference services"
  - "cluster"

questions:
  - "Who can use the SciNet Chatbot and what type of Alliance account is required?"
  - "What information can the SciNet Chatbot read for you, and which actions (e.g., submitting jobs, modifying files) is it unable to perform?"
  - "How do you access the SciNet Chatbot, sign in, choose language settings, and manage your chat history?"
  - "What permissions does the assistant have, and how does its read‑only mode affect its ability to access or modify files?"
  - "Which kinds of data are explicitly prohibited from being entered, and what should users do if they need to discuss sensitive information?"
  - "What are the main limitations of the assistant (e.g., job submission, live module catalogue) and the recommended troubleshooting steps for common issues?"
  - "What actions are explicitly restricted for users, such as deleting files or running commands on the cluster?"
  - "What safety precautions does the text advise before executing suggested commands, especially those involving `/project`, `/scratch`, `rm`, or `mv`?"
  - "Through which means can a user view another user's jobs or files, according to the passage?"
  - "What is the email address for SciNet support?"
  - "Where can I view the current Alliance service status?"
  - "What information should be included in a support request according to the guidelines?"
  - "What topics are included in the “Related pages” list?"
  - "Which category is assigned to this page?"
  - "How are the listed related pages relevant to AI and Machine Learning?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Le **SciNet Chatbot** est un assistant IA basé sur le web pour les questions concernant SciNet et les ressources de calcul haute performance de l'Alliance. Il combine un modèle linguistique avec des outils en lecture seule qui recherchent des informations dans les systèmes de SciNet et de l'Alliance.

Utilisez-le pour des questions qui autrement nécessiteraient une recherche dans la documentation ou un billet de soutien. Ne l'utilisez pas comme substitut à la vérification d'un script de tâche, d'un résultat ou d'une condition de licence.

## Qui peut l'utiliser

Toute personne ayant un compte de l'Alliance peut se connecter. L'accès aux données d'un système dépend toujours de vos droits : vous avez besoin d'un accès à Trillium pour voir les informations sur les tâches et les fichiers de Trillium, et d'un accès à [Balam](https://docs.scinet.utoronto.ca/index.php/Balam) pour voir les informations de Balam. [Demander un compte CCDB](../../getting-started/apply_for_a_ccdb_account.md) explique comment obtenir un compte de l'Alliance.

## Pour commencer

1.  Allez à [chatbot.scinet.utoronto.ca](https://chatbot.scinet.utoronto.ca).
2.  Sélectionnez **Se connecter avec vos identifiants de l'Alliance**.
3.  Authentifiez-vous avec votre nom d'utilisateur, mot de passe et l'authentification multifacteur de l'Alliance.
4.  Tapez votre question et appuyez sur Entrée.

Utilisez le sélecteur de langue dans la barre latérale pour basculer l'interface entre l'anglais et le français. L'assistant répond dans la langue de votre question et fournit des liens vers la documentation dans cette même langue.

Votre historique de discussion est sauvegardé avec votre compte pour que vous puissiez y revenir. Sélectionnez **Effacer l'historique de discussion** dans la barre latérale pour l'effacer.

## Exemples de questions

| Question                                    | Ce que l'assistant vérifie                                                               |
| :------------------------------------------ | :--------------------------------------------------------------------------------------- |
| Pourquoi ma tâche est-elle en attente?      | Vos tâches en file d'attente, la file d'attente en direct et votre utilisation d'allocation |
| Pourquoi ma tâche a-t-elle échoué?          | Comptabilité de la tâche, code de sortie, efficacité et statut en direct                 |
| Quelle est mon utilisation de l'espace de stockage? | Registres de quota My.SciNet                                                             |
| Quelle est l'utilisation de mon allocation? | Utilisation de l'allocation et part par utilisateur                                      |
| Comment soumettre une tâche GPU?            | Documentation de l'Alliance et de SciNet                                                 |
| Quels modules sont disponibles pour un paquet? | Documentation. L'assistant ne consulte pas l'arborescence des modules en direct.         |
| Que signifie cette erreur?                  | Documentation et vos registres de tâches                                                 |
| Trouver la page sur un sujet.               | Documentation de l'Alliance et de SciNet                                                 |
| Mes serveurs de licence sont-ils accessibles? | Vos fichiers `~/.licenses` et une sonde de joignabilité                                  |
| Quel est le nom de mon allocation?          | Registres du CCDB et d'allocation                                                        |

Soyez précis. Nommez le cluster et, si vous en avez un, l'identifiant de la tâche. « Pourquoi la tâche 123456 sur Trillium a-t-elle échoué? » donne une meilleure réponse que « Pourquoi ma tâche a-t-elle échoué? »

## Ce qu'il peut faire et ce qu'il ne peut pas faire

Il peut :

*   lire l'historique de vos tâches, vos registres de comptabilité, votre position dans la file d'attente, votre utilisation d'allocation et vos quotas de stockage;
*   lire votre propre enregistrement CCDB et les détails de votre allocation;
*   lire les fichiers que vous pouvez lire, en mode lecture seule;
*   vérifier si les serveurs de licence dans vos fichiers `~/.licenses` sont accessibles;
*   rechercher dans la documentation de l'Alliance et de SciNet et expliquer les messages d'erreur;
*   suggérer des commandes et des scripts de tâches.

Il ne peut pas :

*   soumettre, annuler, mettre en attente ou modifier des tâches;
*   modifier les quotas, les allocations ou les paramètres de compte;
*   écrire, déplacer ou supprimer des fichiers;
*   exécuter des commandes sur un cluster;
*   voir les tâches ou les fichiers d'un autre utilisateur, sauf via les outils du personnel avec accès contrôlé;
*   consulter l'arborescence des modules en direct;
*   garantir qu'une réponse est correcte ou à jour.

!!! avertissement
    Les commandes suggérées ne sont que des suggestions. Vérifiez-les avant de les exécuter, surtout les commandes qui écrivent dans `/project` ou `/scratch`, et toute commande contenant `rm` ou `mv`.

## Permissions

L'assistant agit avec vos permissions. Ses outils sont limités à votre compte, et une demande de données d'un autre utilisateur est refusée. Il ne peut rien faire que vous ne puissiez faire vous-même.

!!! avertissement
    Le mode lecture seule signifie que l'assistant ne peut pas modifier l'état via ses outils. Il peut toujours lire les fichiers que vous pouvez lire, alors ne lui demandez pas d'ouvrir des fichiers que vous ne souhaiteriez pas qu'un service d'IA traite.

## Gestion des données

L'inférence s'exécute sur un serveur opéré par SciNet. Les invites ne sont pas envoyées à une API de modèle commercial. Si une question nécessite des informations actuelles que la documentation ne couvre pas, l'assistant peut envoyer une requête de recherche à un fournisseur de recherche web externe; cette requête quitte SciNet.

!!! avertissement
    Ne saisissez pas :

    *   mots de passe ou codes d'authentification multifacteur;
    *   clés privées SSH ou jetons API;
    *   données personnelles, de santé, financières ou confidentielles de tiers;
    *   données soumises à un contrôle d'exportation, ou données régies par un accord communautaire;
    *   tout ce que vous n'êtes pas autorisé à envoyer à un service d'IA hébergé de manière centralisée.

Si vous devez discuter de données sensibles, contactez plutôt le soutien.

Les appels d'outils sont enregistrés à des fins d'audit. Les journaux enregistrent l'outil, le compte, la cible, le résultat et la durée. Le contenu des fichiers n'est pas écrit dans le journal d'audit. L'historique des discussions est stocké avec votre compte jusqu'à ce que vous l'effaciez.

## Limites et problèmes connus

*   **Lecture seule.** L'assistant ne peut ni soumettre ni modifier des tâches.
*   **La comptabilité est un instantané.** Une tâche qui a commencé il y a quelques minutes pourrait ne pas encore apparaître dans les données comptables. Posez des questions sur la file d'attente en direct pour les questions « pour le moment ».
*   **Pas de catalogue de modules en direct.** Les questions sur les modules sont répondues à partir de la documentation, et non de l'arborescence des modules installés.
*   **[Balam](https://docs.scinet.utoronto.ca/index.php/Balam) n'est pas un cluster de l'Alliance.** Les réponses de Balam dépendent de votre accès à Balam, et Balam ne figure pas dans le CCDB.
*   **Les réponses peuvent être erronées.** L'interface affiche un avis de non-responsabilité. Confirmez les détails importants avec la documentation ou le soutien.
*   **Les conversations longues peuvent perdre leur contexte.** Si l'assistant se répète ou oublie une contrainte, commencez une nouvelle question avec les détails pertinents.

## Dépannage

| Symptôme                                          | Quoi essayer                                                                                              |
| :------------------------------------------------ | :------------------------------------------------------------------------------------------------------- |
| Boucles de connexion, ou « votre tentative de connexion a expiré » | Déconnectez-vous, effacez les témoins (*cookies*) du site et reconnectez-vous.                             |
| « Échec de l'authentification »                   | Confirmez votre compte Alliance et l'authentification multifacteur. Essayez de vous connecter au CCDB.     |
| « Je ne peux pas voir mes tâches »                  | Confirmez votre accès au cluster dans le CCDB, et nommez le cluster dans votre question.                   |
| « Il dit que je n'ai pas d'allocation »             | Vérifiez le nom de l'allocation. Un compte peut avoir plusieurs allocations, et certaines sont sur d'autres clusters. |
| La réponse cite une ancienne page                 | Demandez la page actuelle. La documentation peut être désuète; suivez le lien et vérifiez.                 |
| « Échec de l'envoi du message »                    | Réessayez une fois. Si le problème persiste, contactez le soutien avec l'heure et la question.             |
| Il ne lira pas un fichier                         | Confirmez le chemin et vos permissions. L'assistant est en lecture seule et ne lit que les fichiers que vous pouvez lire. |

## Soutien

*   Courriel : `support@scinet.utoronto.ca`
*   État des services de l'Alliance : [status.alliancecan.ca](https://status.alliancecan.ca)
*   Documentation SciNet : [docs.scinet.utoronto.ca](https://docs.scinet.utoronto.ca)

Incluez l'heure approximative, le cluster et la question. N'incluez pas de mots de passe ou de jetons.

## Pages connexes

*   [Serveurs MCP SciNet](scinet_mcp_servers.md)
*   [Services d'inférence IA](ai_inference_services.md)
*   [Trillium](../../clusters/trillium.md)
*   [Démarrage rapide de Trillium](../../clusters/trillium_quickstart.md)
*   [Protection des données, confidentialité et discrétion](../../storage-and-data/data_protection__privacy__and_confidentiality.md)
*   [Soutien technique](../../support/technical_support.md)