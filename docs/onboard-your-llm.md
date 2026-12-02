---
type: Guide
title: Bring Your Own LLM | Onboard Your LLM
display_title: Onboard Your LLM
canonical_url: https://developer.webex.com/docs/onboard-your-llm
content_type: documentation
product_group:
- webex-suite
- webex-contact-center
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/onboard-your-llm)

Register your OpenAI-compatible LLM endpoint as an LLM app in Webex for Developers so a supported Webex AI client can use it after administrator provisioning.

## Before you begin

Prepare the following information:

- The URL of your LLM endpoint.
- The LLM service that the endpoint supports: **Chat Completion V1** or **Response V1**. The endpoint must accept and return OpenAI-compatible payloads for the selected service.
- The authentication method required by the LLM provider.
- An icon for the LLM app.
- A unique name and description for the LLM app.

## Open the LLM app registration form

1. Sign in to [Webex for Developers](https://developer.webex.com).
2. Select your profile, and then select **My Webex Apps**.

   ![Webex for Developers profile menu with My Webex Apps highlighted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/bltac7606a799ca53d3/6a6c2559b62af4e3652660a4/byollm-open-my-webex-apps.png)

3. On the **My Apps** page, select **Create a New App**.

   ![My Apps page with the Create a New App button highlighted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt8e2061dc8369f117/6a690775177a2a128722dd53/byollm-create-new-app.png)

4. In the **Agentic App** card, select **Create an Agentic App**.

   ![Create a New App page with the Agentic App option highlighted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt7d19a66d5c5bca97/6a6904330fcb18324c209df2/byollm-select-agentic-app.png)

## Configure the LLM app

1. On the **New Agentic App** page, select **LLM Engine** for the **Agentic App Module**.
2. In **Agentic App URL**, enter the URL of your LLM endpoint. Webex uses this endpoint to send requests to the LLM.
3. In **LLM Service**, select the service that your endpoint supports:
   - **Chat Completion V1**
   - **Response V1**
4. Enter a unique **LLM Engine Name**.
5. Complete the required app description and icon fields.

![New Agentic App form with LLM Engine selected and the available LLM service options displayed.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blta1768ed5594955cc/6a6907b4614b4e6bec1632c7/byollm-llm-engine-configuration.jpg)

## Select an authentication type

Choose the authentication method required by the LLM provider. BYoLLM supports:

- **OAuth 2.0 Client Credentials**
- **OAuth 2.0 Authorization Code**
- **API Key**
- **User Token**
- **Custom Headers**

![Agentic App registration form showing the available authentication types.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blta604a752352f8f98/6a69076716a18c4570e9eff6/byollm-authentication-types.jpg)

Control Hub provisioning for External LLM apps supports **API Key** and **OAuth 2.0 Client Credentials**.

## Complete onboarding

Submit the form to create the LLM app. The registered private app becomes available to the organization in Control Hub.

To make the LLM app publicly available, publish it to App Hub.

An administrator must configure authentication and allow access to the app in Control Hub before a supported Webex AI client can use it.

Continue to [Provisioning in Control Hub](https://developer.webex.com/docs/bring-your-own-llm-provisioning-in-control-hub).
