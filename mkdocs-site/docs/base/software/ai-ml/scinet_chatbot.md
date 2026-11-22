---
title: "SciNet Chatbot"
slug: "scinet_chatbot"
lang: "base"

source_wiki_title: "SciNet Chatbot"
source_hash: "fa0db458597e8f341b5ee99fd6729ad8"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:17:03.585622+00:00"

tags:
  - ai-and-machine-learning

keywords:
  - "module catalogue"
  - "support"
  - "job history"
  - "SciNet Chatbot"
  - "chat history"
  - "read-only"
  - "Alliance account"
  - "accounting snapshot"
  - "Alliance cluster"
  - "live queue"
  - "port-controlled data"
  - "allocation usage"
  - "sensitive data"
  - "read-only tools"
  - "audit log"

questions:
  - "Who can access the SciNet Chatbot and what account entitlements are needed to view specific system data?"
  - "What functionalities does the SciNet Chatbot provide, and which operations (e.g., job submission, file modification) are explicitly prohibited?"
  - "How does the SciNet Chatbot manage user data, including inference processing, external searches, and audit logging, to ensure privacy and security?"
  - "How can I get real‑time information about my jobs when accounting data may be delayed?"
  - "What troubleshooting steps should I follow if I encounter sign‑in loops or authentication failures with the CCDB?"
  - "How can I verify and correct answers that might be outdated or incorrect, especially regarding documentation or cluster allocations?"
  - "What types of data are prohibited from being sent to a centrally hosted AI service according to the policy?"
  - "How are tool calls logged for audit, and which details are intentionally omitted from those logs?"
  - "What functional limitations are imposed on the assistant, specifically regarding job submission or modification?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

The **SciNet Chatbot** is a web-based AI assistant for questions about SciNet and Alliance high-performance computing resources. It combines a language model with read-only tools that look up information in SciNet and Alliance systems.

Use it for questions that would otherwise need a search through documentation or a support ticket.

!!! warning
    Do not use it as a substitute for checking a job script, a result, or a licence condition.

## Who can use it

Anyone with an Alliance account can sign in. Access to a system's data still depends on your entitlements: you need Trillium access to see Trillium job and file information, and [Balam](https://docs.scinet.utoronto.ca/index.php/Balam) access to see Balam information. [Apply for a CCDB account](../../getting-started/apply_for_a_ccdb_account.md) explains how to get an Alliance account.

## Getting started

1.  Go to [chatbot.scinet.utoronto.ca](https://chatbot.scinet.utoronto.ca).
2.  Select **Sign in with your Alliance credentials**.
3.  Authenticate with your Alliance username, password, and multifactor authentication.
4.  Type your question and press Enter.

Use the language toggle in the sidebar to switch the interface between English and French. The assistant answers in the language of your question and gives documentation links in that language.

Your chat history is stored with your account so you can return to it. Select **Clear Chat History** in the sidebar to clear it.

## Example questions

| Question | What the assistant checks |
| :------- | :------------------------ |
| Why is my job pending? | Your queued jobs, the live queue, and your allocation usage |
| Why did my job fail? | Job accounting, exit code, efficiency, and live status |
| What is my storage usage? | My.SciNet quota records |
| How much of my allocation have I used? | Allocation usage and per-user share |
| How do I submit a GPU job? | Alliance and SciNet documentation |
| Which modules are available for a package? | Documentation. The assistant does not query the live module tree. |
| What does this error mean? | Documentation and your job records |
| Find the page about a topic. | Alliance and SciNet documentation |
| Are my licence servers reachable? | Your `~/.licenses` files and a reachability probe |
| What is my allocation name? | CCDB and allocation records |

!!! tip
    Be specific. Name the cluster and, when you have one, the job ID. "Why did job 123456 on Trillium fail?" gets a better answer than "Why did my job fail?"

## What it can and cannot do

It can:

*   read your own job history, accounting records, queue position, allocation usage, and storage quotas;
*   read your own CCDB record and allocation details;
*   read files you can read, read-only;
*   check whether the licence servers in your `~/.licenses` files are reachable;
*   search Alliance and SciNet documentation and explain error messages;
*   suggest commands and job scripts.

It cannot:

*   submit, cancel, hold, or modify jobs;
*   change quotas, allocations, or account settings;
*   write, move, or delete files;
*   run commands on a cluster;
*   see another user's jobs or files, except through the separately gated staff tools;
*   query the live module tree;
*   guarantee that an answer is correct or current.

!!! warning
    Commands it suggests are suggestions. Check them before you run them, especially commands that write to `/project` or `/scratch`, and anything with `rm` or `mv`.

## Permissions

The assistant acts with your permissions. Its tools are scoped to your account, and a request for another user's data is refused. It cannot do anything you cannot do yourself.

!!! warning
    Read-only means the assistant cannot change state through its tools. It can still read files you can read, so do not ask it to open files you would not want an AI service to process.

## Data handling

Inference runs on a SciNet-operated server. Prompts are not sent to a commercial model API. If a question needs current information that the documentation does not cover, the assistant may send a search query to an external web-search provider; that query leaves SciNet.

!!! warning
    Do not enter:

    *   passwords or multifactor authentication codes;
    *   SSH private keys or API tokens;
    *   personal, health, financial, or confidential third-party data;
    *   export-controlled data, or data governed by a community agreement;
    *   anything you are not authorized to send to a centrally hosted AI service.

If you need to discuss sensitive data, contact support instead.

Tool calls are logged for audit. The logs record the tool, the account, the target, the outcome, and the duration. File contents are not written to the audit log. Chat history is stored with your account until you clear it.

## Limits and known issues

*   **Read-only.** The assistant cannot submit or change jobs.
*   **Accounting is a snapshot.** A job that started a few minutes ago may not appear in the accounting data yet. Ask about the live queue for "right now" questions.
*   **No live module catalogue.** Module questions are answered from documentation, not from the installed module tree.
*   **[Balam](https://docs.scinet.utoronto.ca/index.php/Balam) is not an Alliance cluster.** Balam answers depend on your Balam access, and Balam is not in CCDB.
*   **Answers can be wrong.** The interface displays a disclaimer. Confirm important details against the documentation or with support.
*   **Long conversations can lose context.** If the assistant repeats itself or forgets a constraint, start a new question with the relevant details.

## Troubleshooting

| Symptom | What to try |
| :------ | :---------- |
| Sign-in loops, or "your login attempt expired" | Sign out, clear cookies for the site, and sign in again. |
| "Authentication failed" | Confirm your Alliance account and multifactor authentication. Try signing in to the CCDB. |
| "I can't see my jobs" | Confirm your access to the cluster in the CCDB, and name the cluster in your question. |
| "It says I have no allocation" | Check the allocation name. An account can have several allocations, and some are on other clusters. |
| The answer cites an old page | Ask for the current page. Documentation can be outdated; follow the link and check. |
| "Failed to send message" | Retry once. If it persists, contact support with the time and the question. |
| It will not read a file | Confirm the path and your permissions. The assistant is read-only and reads only files you can read. |

## Support

*   Email: `support@scinet.utoronto.ca`
*   Alliance service status: [status.alliancecan.ca](https://status.alliancecan.ca)
*   SciNet documentation: [docs.scinet.utoronto.ca](https://docs.scinet.utoronto.ca)

Include the approximate time, the cluster, and the question. Do not include passwords or tokens.

## Related pages

*   [SciNet MCP servers](scinet_mcp_servers.md)
*   [AI inference services](ai_inference_services.md)
*   [Trillium](../../clusters/trillium.md)
*   [Trillium Quickstart](../../clusters/trillium_quickstart.md)
*   [Data protection, privacy, and confidentiality](../../storage-and-data/data_protection__privacy__and_confidentiality.md)
*   [Technical support](../../support/technical_support.md)