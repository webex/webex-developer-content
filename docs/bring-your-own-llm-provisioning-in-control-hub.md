---
type: Guide
title: Bring Your Own LLM | Provisioning in Control Hub
display_title: Provisioning in Control Hub
canonical_url: https://developer.webex.com/docs/bring-your-own-llm-provisioning-in-control-hub
content_type: documentation
product_group:
- webex-suite
- webex-contact-center
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/bring-your-own-llm-provisioning-in-control-hub)

Enable a registered Bring Your Own LLM app in Control Hub so a supported Webex AI client can use it.

## Before you begin

- Complete the [LLM onboarding process](https://developer.webex.com/docs/onboard-your-llm).
- Make sure the LLM app is registered in Webex for Developers and is available to your organization.
- Sign in to [Control Hub](https://admin.webex.com) with an administrator account.

## Find the LLM app

1. In Control Hub, go to **Apps > Agentic Apps**.
2. Find the registered LLM app. LLM apps appear with the type **External LLM**.
3. Select the LLM app to open its settings.

![Control Hub Agentic Apps list with an allowed external LLM highlighted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt91c5fabdd5e81fec/6a6d0a49c07ec59983b6c348/byollm-control-hub-select-external-llm.jpg)

## Configure authentication

1. Select the **Authentication** tab.
2. Select the authentication method used by the LLM provider.
3. Complete the required authentication configuration.

For LLM apps, Control Hub supports:

- **API Key**
- **OAuth 2.0 Client Credentials**

![Control Hub Agentic App authentication settings showing API Key and OAuth 2.0 Client Credentials options.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt3b23531524ad0783/6a6907630735cc15381bc11b/byollm-control-hub-authentication.jpg)

## Allow the LLM app

1. Select the **General** tab.
2. Under **Access**, select **Allowed for all users**.
3. Confirm that the app status is **Allowed**.

![Control Hub Agentic App details page with Allowed for all users selected.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt5ebdc63181845fb3/6a6c23dc9b96f233c4bb229e/byollm-control-hub-allow-access.jpg)

If you enable **Authorize automatic server data updates**, changes to the server name, description, URL within the same domain, or other metadata can take effect without reauthorization. Control Hub indicates when server data changes.

## Confirm provisioning

After the administrator enables the app, a supported Webex AI client, such as Webex Contact Center AI Agent, can consume the registered LLM service.
