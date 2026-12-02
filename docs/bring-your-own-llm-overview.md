---
type: Guide
title: Bring Your Own LLM | Overview
display_title: Overview
canonical_url: https://developer.webex.com/docs/bring-your-own-llm-overview
content_type: documentation
product_group:
- webex-suite
- webex-contact-center
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/bring-your-own-llm-overview)

Bring Your Own LLM connects customer- or vendor-provided OpenAI-compatible LLMs to supported Webex AI clients through the broader Bring Your Own AI framework.

## Overview

Bring Your Own LLM (BYoLLM) gives customers and vendors flexibility in the LLMs they use with Webex AI clients. They can register an external LLM endpoint and make it available to a supported client, such as Webex Contact Center AI Agent.

BYoLLM provides the Cisco-managed registration and governance layer for this connection. Customers retain the flexibility to use their preferred LLM while Cisco provides the connection between the registered LLM and the supported Webex AI client.

BYoLLM supports LLM endpoints that accept and return OpenAI-compatible payloads for **Chat Completion V1** or **Response V1**.

## How it works

1. A customer or vendor provides the URL of their OpenAI-compatible LLM endpoint.
2. A developer registers the endpoint as an LLM app in [Webex for Developers](https://developer.webex.com).
3. The registered private app becomes available to the organization in Control Hub.
4. An administrator configures authentication and allows access to the app.
5. A supported Webex AI client can then consume the LLM service.

## Possible use cases

- Connect a customized, domain-specific LLM to a supported Webex AI client.
- Use an existing customer or vendor LLM subscription instead of a Cisco-provided LLM.
- Connect a vendor-managed LLM while using Cisco registration and Control Hub governance.

## Guides

- [Onboard your LLM](https://developer.webex.com/docs/onboard-your-llm)
- [Provisioning in Control Hub](https://developer.webex.com/docs/bring-your-own-llm-provisioning-in-control-hub)
