---
title: "AI inference services"
slug: "ai_inference_services"
lang: "base"

source_wiki_title: "AI inference services"
source_hash: "bc5a5417f8b139a0716efce28ed265a4"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:49:45.900067+00:00"

tags:
  - ai-and-machine-learning

keywords:
  - "Brine"
  - "vLLM"
  - "SciNet Chatbot"
  - "Alliance account"
  - "Hosted inference on Vulcan"
  - "cluster allocation"
  - "support"
  - "Aleph"
  - "SciNet MCP servers"
  - "OpenAI- and Anthropic-compatible APIs"
  - "Read-only HPC tools"
  - "SciNet MCP API token"

questions:
  - "Which AI service should I choose for my specific use case (e.g., querying SciNet job information, integrating HPC tools, calling a hosted model, chatting without an API key, or running my own model)?"
  - "What are the key differences between the hosted inference services Brine and Aleph in terms of provider, access method, capabilities, and service guarantees?"
  - "How do the SciNet Chatbot and SciNet MCP servers differ in functionality, access requirements, and intended usage scenarios?"
  - "What accounts, tokens, and allocations are required to access each of the services listed (SciNet Chatbot, SciNet MCP servers, Brine, Aleph, and vLLM)?"
  - "How can users check the current status of these services and where should they direct support requests?"
  - "Which related pages and resources are recommended for learning more about AI, machine learning, and the specific tools mentioned?"
  - "What authentication methods are required to access the SciNet Chatbot and the SciNet MCP servers?"
  - "Which APIs and interfaces does the hosted inference on Vulcan provide for OpenAI‑ and Anthropic‑compatible usage?"
  - "How does vLLM’s self‑hosted, open‑source deployment differ from the other managed services listed?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Alliance users have access to several AI services. They are not interchangeable. Some provide hosted inference, one is an assistant that uses tools on your behalf, some are tool servers for your own agent, and one is software you run yourself. This page explains the difference and links to the documentation for each service.

## Which service do I need?

| I want to...                                                               | Use                       | Start here                                   |
| :------------------------------------------------------------------------- | :------------------------ | :------------------------------------------- |
| Ask questions about my SciNet jobs, quotas, storage, software, or documentation in a browser | [SciNet Chatbot](scinet_chatbot.md) | [chatbot.scinet.utoronto.ca](https://chatbot.scinet.utoronto.ca) |
| Connect my own agent or MCP-capable client to HPC tools                   | [SciNet MCP servers](scinet_mcp_servers.md) | [mcp.scinet.utoronto.ca](https://mcp.scinet.utoronto.ca) |
| Call a hosted model from my own code                                      | Brine or Aleph            | [Nibi](../../clusters/nibi.md) section 5.9, or [Aleph](aleph.md) |
| Chat with a hosted model in a browser without an API key                  | [Aleph OpenWebUI](https://llm.vulcan.alliancecan.ca) | [Aleph](aleph.md)                                  |
| Run my own model on a cluster                                             | vLLM                      | [VLLM](vllm.md)                                    |

## Hosted inference

Hosted inference services run a model for you and expose an API. You do not install or manage the model server.

### Brine

Brine is SHARCNET's AI-as-a-Service platform, hosted in the Nibi data centre. It provides an always-on, OpenAI-compatible API for hosted models that support chat, tool calling, and audio transcription. Access is by request. See [Nibi](../../clusters/nibi.md) section 5.9, "Brine: AI-as-a-Service platform".

!!! warning
    Brine processes data on hardware in Canada. It is still a shared service: do not send it sensitive data. The Nibi page lists the categories to avoid.

### Aleph

Aleph is the AI inference gateway on the Vulcan cluster at the University of Alberta. It provides OpenAI- and Anthropic-compatible endpoints and a browser chat interface. A personal key is generated automatically the first time you log in to Vulcan. Aleph is a proof of concept with no service-level agreement; capacity is shared. See [Aleph](aleph.md).

## Assistants and tool servers

These services do not provide a model endpoint for your application. The assistant uses a model to answer questions and calls tools on your behalf. The MCP servers expose the tools themselves.

### SciNet Chatbot

The [SciNet Chatbot](scinet_chatbot.md) is a browser-based support assistant for SciNet and Alliance HPC questions. It can look up your own job history, queue position, allocation usage, storage quotas, CCDB records, and files, check licence server reachability, and search Alliance and SciNet documentation. It is read-only: it cannot submit or change jobs or files.

### SciNet MCP servers

The [SciNet MCP servers](scinet_mcp_servers.md) expose the same HPC data to MCP-capable clients through read-only tools. Use them when you want your own agent or client to query Slurm, job accounting, CCDB, documentation, or your files. They are a tool-access layer, not an inference service: they do not host or serve a language model.

## Self-hosted inference

### vLLM

vLLM is an open-source inference server that you can install and run in a job on an Alliance cluster. You choose the model, run the server, and manage the endpoint. See [VLLM](vllm.md).

## Comparison

| Service                         | Provider                | What it provides                           | Interface                                | Access                                     |
| :------------------------------ | :---------------------- | :----------------------------------------- | :--------------------------------------- | :----------------------------------------- |
| Brine                           | SHARCNET                | Hosted inference on Nibi                   | OpenAI-compatible API                    | Request access; see [Nibi](../../clusters/nibi.md) section 5.9 |
| [Aleph](https://inference.vulcan.alliancecan.ca/) | University of Alberta   | Hosted inference on Vulcan                 | OpenAI- and Anthropic-compatible APIs; web chat | Vulcan access; key generated on first login |
| [SciNet Chatbot](scinet_chatbot.md) | SciNet                  | HPC support assistant with read-only tools | Web browser                              | Alliance account                           |
| [SciNet MCP servers](scinet_mcp_servers.md) | SciNet                  | Read-only HPC tools for MCP clients        | MCP over HTTPS                           | Alliance account and a minted token        |
| vLLM                            | Open source, run by you | Self-hosted inference                      | OpenAI-compatible API                    | Cluster allocation and a job               |

## Accounts and access

The SciNet Chatbot requires an Alliance account. The SciNet MCP servers also require a SciNet MCP API token, minted in the [token portal](https://token.scinet.utoronto.ca). Brine access is by request. Aleph requires Vulcan access. vLLM requires a cluster allocation and a job.

An account is not the same as an entitlement. Each service enforces the access rules of the resource it reads. For example, the SciNet Chatbot can show Trillium job data only if you have Trillium access. [Apply for a CCDB account](../../getting-started/apply_for_a_ccdb_account.md) explains how to get an Alliance account.

## Status and support

*   Alliance service status: [status.alliancecan.ca](https://status.alliancecan.ca)
*   Brine status: the link in [Nibi](../../clusters/nibi.md) section 5.9.3
*   Aleph support: see [Aleph](aleph.md)
*   SciNet Chatbot and SciNet MCP servers: `support@scinet.utoronto.ca`
*   vLLM: [Technical support](../../support/technical_support.md)

!!! warning
    Do not include passwords, API tokens, or other credentials in a support request.

## Related pages

*   [AI and Machine Learning](ai_and_machine_learning.md)
*   [Using AI Agents](using_ai_agents.md)
*   [Getting started with Claude on Alliance clusters](getting_started_with_claude_on_alliance_clusters.md)
*   [Large Language Models (LLMs)](large_language_models__llms.md)
*   [Trillium](../../clusters/trillium.md)
*   [Nibi](../../clusters/nibi.md)
*   [Aleph](aleph.md)
*   [VLLM](vllm.md)