---
type: Guide
title: Migrate to the Common Desktop URL | Move 6909141a5110
display_title: Migrate to the Common Desktop URL
canonical_url: https://developer.webex.com/docs/common-desktop-url
content_type: documentation
product_group:
- webex-contact-center
categories:
- webex-contact-center
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/common-desktop-url)

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Before you begin

Complete these preparations before moving users:

- Allow `https://wxcc.cisco.com` through firewalls and web proxies.
- Review custom widgets and integrations for references to regional Desktop URLs.
- Update CRM connector configurations.
- Prepare to recreate Desktop Progressive Web Apps (PWAs).
- Identify bookmarks, shortcuts, kiosk configurations, internal documentation, and training material that use a regional URL.
- Select a small group of agents and supervisors for pilot testing.



> **Info**
>
> During the transition, keep both the regional URLs and `https://wxcc.cisco.com` allowed where integrations must support users on both URLs.



## Update custom widgets

Most custom widgets work without changes. Update a widget when it trusts, validates, or references only a regional Desktop URL. The customer, partner, or other party that owns the widget reviews the areas below. For how Desktop embeds an iframe widget, see [Build Custom Widgets](https://developer.webex.com/docs/desktop-custom-widgets).

### Embedded pages and Content Security Policy

If a page embedded in Desktop allows only a regional URL to frame it, add `https://wxcc.cisco.com` to the `frame-ancestors` directive in the page's `Content-Security-Policy` header.

For example, during the transition:

```http
Content-Security-Policy: frame-ancestors https://desktop.wxcc-<dc>.cisco.com https://wxcc.cisco.com
```

`X-Frame-Options` cannot allow multiple sites. If it is being used to allow a regional Desktop URL, replace it with a `Content-Security-Policy` `frame-ancestors` configuration.

### CORS and origin validation

- Add `https://wxcc.cisco.com` to the CORS allowlist on the widget host and every API called by the widget.
- Update server-side `Origin` and `Referer` checks to accept the common URL.
- Update `postMessage` origin validation to accept the common URL.
- When credentials are used, return the permitted request origin rather than using a wildcard CORS origin.

### Region detection

Do not derive the user's region or data center from the Desktop hostname. The common hostname does not contain a region identifier. Provide the required region through the widget configuration or Desktop layout instead.

### Hard-coded URLs and resources

Replace regional Desktop URLs in:

- Widget source code and configuration
- Desktop layout JSON
- Sign-in and callback URLs
- `frameAncestors` parameters
- Fonts, styles, sounds, and other resource links

Where possible, host widget resources with the widget instead of loading them from a Desktop URL.

### OAuth, SSO, and third-party applications

- Register `https://wxcc.cisco.com/` as an allowed redirect URI with identity providers and other services used by the widget.
- Add `https://wxcc.cisco.com` to trusted-site or embedding allowlists in third-party applications.

Browser storage is isolated by URL. Settings and sessions stored under a regional URL are not available under the common URL, so users may need to sign in to a widget again.

## Update CRM connectors

Replace the regional Desktop URL with `https://wxcc.cisco.com` in the relevant CRM setting:

| CRM | Setting to update |
| --- | --- |
| Salesforce (Version 1—Legacy) | **CTI Adapter URL** in the call center definition |
| ServiceNow (Version 1—Legacy) | `agentdesktop_url` system property |
| Microsoft Dynamics 365 (Version 1—Legacy) | **Channel URL**. When using Channel Integration Framework v2, update `WxCCDesktopUrl` in **Custom Parameters** instead. |
| Zendesk | **Desktop URL** in the Webex Contact Center application settings |
| Freshdesk | **Webex Contact Center platform URL** in the application settings |

Test that Desktop loads inside the CRM and that sign-in, call controls, screen pops, and other integrated workflows operate normally.

## Recreate installed Desktop applications

A PWA installed from `https://wxcc.cisco.com` is a separate application from a PWA installed using a regional URL.

Each user of an installed Desktop PWA should:

1. Open and sign in to [https://wxcc.cisco.com](https://wxcc.cisco.com).
2. Install Desktop again as a PWA from the browser.
3. Confirm that the new application opens and works correctly.
4. Remove the PWA created from the regional URL.
5. Replace pinned taskbar, Dock, Start menu, or desktop shortcuts.

For centrally managed PWA installations, administrators must update the deployment policy to use the common URL. Remove the old application after validating the new deployment.

## Run a pilot

Move a small group of agents and supervisors to the common URL using their normal:

- Desktop layouts
- Custom widgets
- CRM integrations
- Authentication workflows
- Browser and network configurations
- PWA installations, if applicable

Run the pilot during normal work for several days. Validate:

- Users can sign in and are connected to the correct organization and region.
- Standard agent and supervisor workflows operate normally.
- Every page in the Desktop layout loads correctly.
- Custom widgets display data and complete their workflows.
- Desktop loads and operates correctly inside each configured CRM.
- The new PWA opens the common URL.

Use the browser developer tools to check the Console and Network tabs. Errors such as `Refused to frame`, `Refused to connect`, `Blocked by CORS policy`, or redirect URI errors usually identify the widget, server, or identity-provider configuration that must be updated.

## Complete the migration

After the pilot succeeds:

- Move all agents and supervisors to `https://wxcc.cisco.com`.
- Recreate or redeploy PWA applications from the common URL.
- Update bookmarks, shortcuts, kiosk browsers, internal help pages, and training material.
- Remove old PWA applications and regional URL shortcuts.
- Confirm that CRM connectors use the common URL.
- Confirm that custom widgets and third-party applications trust the common URL.
- Remove support for regional URLs from customer-owned integrations only after all users have migrated.

## Expected behavior

- The same URL is used in every region.
- Desktop determines the user's organization and region after sign-in.
- Desktop versions are rolled out gradually, so users in the same organization may temporarily use different versions.
- A user receives an updated version at sign-in or page reload, not in the middle of an active session.
- Users can view and copy their exact Desktop version from the profile panel.
