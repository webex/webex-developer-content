---
type: Excerpt
canonical_url: https://developer.webex.com/docs/onboard-your-llm
lane: production
source_revision: cms-sha256:892a7fcf3e25275835b97e120dc734ef7e36cdd978057b789ee53004509ebabb
publication_state: verified_published_snapshot
heading_hierarchy:
- Select an authentication type
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/onboard-your-llm). [Full Markdown](../../../../docs/onboard-your-llm.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Register your OpenAI-compatible LLM endpoint as an LLM app in Webex for Developers so a supported Webex AI client can use it after administrator provisioning.

## Selected section

## Select an authentication type

Choose the authentication method required by the LLM provider. BYoLLM supports:

- **OAuth 2.0 Client Credentials**
- **OAuth 2.0 Authorization Code**
- **API Key**
- **User Token**
- **Custom Headers**

![Agentic App registration form showing the available authentication types.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blta604a752352f8f98/6a69076716a18c4570e9eff6/byollm-authentication-types.jpg)

Control Hub provisioning for External LLM apps supports **API Key** and **OAuth 2.0 Client Credentials**.
