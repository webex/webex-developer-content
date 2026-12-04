---
type: Excerpt
canonical_url: https://developer.webex.com/docs/onboard-your-llm
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- Configure the LLM app
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/onboard-your-llm). [Full Markdown](../../../../docs/onboard-your-llm.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md) [Select an authentication type](004-select-an-authentication-type.md)

## Article introduction

Register your OpenAI-compatible LLM endpoint as an LLM app in Webex for Developers so a supported Webex AI client can use it after administrator provisioning.

## Selected section

## Configure the LLM app

1. On the **New Agentic App** page, select **LLM Engine** for the **Agentic App Module**.
2. In **Agentic App URL**, enter the URL of your LLM endpoint. Webex uses this endpoint to send requests to the LLM.
3. In **LLM Service**, select the service that your endpoint supports:
   - **Chat Completion V1**
   - **Response V1**
4. Enter a unique **LLM Engine Name**.
5. Complete the required app description and icon fields.

![New Agentic App form with LLM Engine selected and the available LLM service options displayed.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blta1768ed5594955cc/6a6907b4614b4e6bec1632c7/byollm-llm-engine-configuration.jpg)
