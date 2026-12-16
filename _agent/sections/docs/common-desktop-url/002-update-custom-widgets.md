---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:9d08ccbdef70deb2910c5a198ee7ae3cf6a9ef1e182d68abe86c33af1456111e
publication_state: verified_published_snapshot
heading_hierarchy:
- Update custom widgets
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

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
