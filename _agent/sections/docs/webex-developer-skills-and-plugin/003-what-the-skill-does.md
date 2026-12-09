---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:a1fc8b69cac544c8da744f336b5ee5b9d2388bea170f21aeb4a3362ef941646b
publication_state: verified_published_snapshot
heading_hierarchy:
- What the skill does
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

## What the skill does

The `webex-developer-knowledge` skill grounds Webex development work in current documentation. When you ask a Webex development question, the skill:

1. Reviews your request and the relevant code in your local project.
2. Creates focused documentation searches for the Webex product, API resource, operation, language or SDK, authentication requirement, or error involved.
3. Signs you in to Webex when authentication is required.
4. Retrieves matching records from the Webex developer knowledge service.
5. Uses the retrieved API operations, fields, scopes, constraints, and source URLs to explain the answer or implement the requested code.
6. Validates code changes with the project's normal tests or an appropriate focused check.

The skill can help with:

| Area | Example tasks |
| --- | --- |
| REST APIs | Find the appropriate operation, request fields, response model, pagination behavior, and error handling. |
| OAuth integrations | Explain authorization flows, redirect URIs, scopes, and token handling, or add OAuth support to a project. |
| Webhooks | Identify event resources, create subscriptions, validate incoming events, and handle retries or failures. |
| Meetings | Build or troubleshoot meeting creation, retrieval, participants, recordings, or related workflows. |
| Messaging | Work with rooms, messages, memberships, attachments, and bot or integration authentication. |
| Calling | Find calling APIs and apply their documented authentication, resource, and operation requirements. |
| Contact Center | Retrieve relevant Webex Contact Center API guidance and adapt it to the project's implementation. |
| Troubleshooting | Investigate Webex API errors using the specific operation, authentication context, and returned documentation. |

The skill instructs the agent not to include source code, secrets, personal data, or complete logs in documentation search queries. The helper limits the number and length of queries but does not inspect their content, so avoid including secrets in your requests. If retrieved information is incomplete, it reports the limitation instead of presenting an unsupported answer as Webex documentation.
