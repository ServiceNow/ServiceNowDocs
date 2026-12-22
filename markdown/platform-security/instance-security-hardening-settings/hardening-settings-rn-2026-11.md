---
title: Baseline version 9.1 \(latest\)
description: The baseline version 9.1 release adds seven hardening settings to Security Center and updates guidance for existing settings. Baseline version 9.1 is included in Security Center version 3.5.4.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/hardening-settings-rn-2026-11.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: topic
last_updated: "2026-11-27"
reading_time_minutes: 5
keywords: [Security Center, hardening settings, security properties]
breadcrumb: [Hardening settings release notes, Hardening settings, Platform Security]
---

# Baseline version 9.1 \(latest\)

The baseline version 9.1 release adds seven hardening settings to Security Center and updates guidance for existing settings. Baseline version 9.1 is included in Security Center version 3.5.4.

## What's new

-   **[Require criteria match for catalog item access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-criteria-match-for-catalog-item-access.md)**

    Control how access to catalog items is enforced when **Available for** user criteria are defined. Set the **glide.sc.catalog\_item.subscription\_enforcement** property to the recommended value of `require_criteria`. The default value is `allow_bypass`.

-   **[Enforce REST API OAuth scope restrictions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-rest-api-oauth-scope-restrictions.md)**

    Check REST API requests that use an OAuth access token against the token's auth scopes. Set the **com.glide.rest.api.auth.scope.check.enable** property to `true`.

-   **[Set minimum PKCE code verifier length](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-set-minimum-pkce-code-verifier-length.md)**

    Set the length of the Proof Key for Code Exchange \(PKCE\) code verifier that the platform generates for OAuth flows with external identity providers. Set the **glide.oauth.pkce.external.code\_verifier\_size** property to a value from `43` to `128`.

-   **[Enable session timeout for unauthenticated users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-session-timeout-for-unauthenticated-users.md)**

    Apply a shorter timeout to sessions that aren't signed in and receive an HTTP 401 response. Set the **glide.unauthorized.session\_timeout.enabled** property to `true`.

-   **[Disable resolution of XML system entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable_resolution-of-xml-system-entities.md)**

    Prevent the Streaming API for XML \(StAX\)-based XML parser from resolving SYSTEM entities during XML processing. Keep the **glide.stax.allow\_system\_entities** property set to `false`.

-   **[Enforce role check on sorting tray page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-role-check-on-sorting-tray-page.md)**

    Limit the context ranking sorting page to users with the `itil` role and enforce access controls on its record lookups. Set the **glide.sorting.sort\_template\_new.role\_gate.enabled** property to `true`.

-   **[Limit asset read access for base roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-asset-read-access-for-base-roles.md)**

    Restrict read access to asset records for users who hold only base roles or no roles. Set the **sn\_itam\_restrict\_asset\_read** property to `true`.


## What's changed

-   **[Enable ACLs to control live profile details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-acls-to-control-live-profile-details.md)**

    The recommended value for the **glide.live\_profile.details** property is updated to `ACL` or `STRICT_ACL`. Functional impact details are also added.

-   **Default values that depend on release family**

    The default value for these properties differs by release:

    -   [Disable unauthenticated published reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-unauthenticated-published-reports.md): `false` in Australia and later releases, and `true` in earlier releases.
    -   [Disallow infected files download](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disallow-infected-files-download.md): `false` in Brazil and later releases, and `true` in earlier releases.
-   **[Enforce signature verification for Flow Designer artifacts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-signature-verification-for-flow-designer-artifacts.md)**

    The dependencies and prerequisites are updated.

-   **[Enable CRL-based checking for outbound HTTP requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-crl-based-checking-for-outbound-http-requests.md)**

    A known limitation is documented: outbound TLS revocation checking requires a linear certificate chain. Non-linear chains can cause a `No issuer certificate found` error.

-   **Security risk and functional impact updated**

    Security risk and functional impact information is updated for the following properties:

    -   [Enable HTML Sanitizer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-html-sanitizer.md) \(**glide.html.sanitize\_all\_fields**\): CVSS score updated from 8.8 to 5.4; functional impact added
    -   [Require obfuscation of classic mobile app UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-classic-mobile-app-ui-obfuscation.md) \(**glide.sg.blur\_ui\_when\_backgrounded**\): security risk details and functional impact updated
-   **Functional impact and dependencies added**

    Functional impact and dependencies are added for the following properties:

    -   [Enable Jelly JS interpolation protection for nested expressions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-jelly-js-interpolation-protection-for-nested-expressions.md) \(**glide.ui.jelly.js\_interpolation.protect\_nested\_expressions**\): functional impact and dependencies and prerequisites added
    -   [Clear pasteboard when app backgrounds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-clearing-pasteboard-when-backgrounding-mobile-application.md) \(**glide.sg.clear\_pasteboard\_when\_backgrounded**\): functional impact added; remediation steps now include the `mobile_admin` role
    -   [Deny internal access to explicit external roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-explicit-roles-internal-denylist.md) \(**glide.security.explicit\_roles.enable\_internal\_user\_blacklist**\): functional impact and dependencies added
-   **Functional impact added**

    Functional impact is added for the following properties:

    -   [Restrict HR case updates from personal emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-hr-case-updates-from.md) \(**sn\_hr\_core.restrict\_guest\_email**\)
    -   [Prevent users from accepting warning to bypass CSRF validation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-users-from-accepting-warning-to-bypass-csrf-validation.md) \(**glide.security.csrf.strict.validation.mode**\)
    -   [Restrict access to GlideSystemUserSession scriptable API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-glidesystemusersession-scriptable-api.md) \(**glide.sandbox.usersession.allow\_unsanitized\_messages**\)
    -   [Disable entity expansion within the XMLDocument2 streaming parser](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-entity-expansion.md) \(**glide.stax.allow\_entity\_resolution**\)

## What's removed

-   **Enable Jelly JS interpolation protection for nested expressions**

    The **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property is deprecated. This property controlled interpolation protection for nested Jelly expressions to prevent crafted GET parameters from being evaluated as server-side JavaScript. Because the default value is now `true` and the property is non-revertible, the setting no longer requires active management in Security Center.

-   **Prevent users from accepting warning to bypass CSRF validation**

    The **glide.security.csrf.strict.validation.mode** property is deprecated. This property prevented users from resubmitting POST requests that failed anti-CSRF token validation, reducing the risk of CSRF attacks that exploit leaked tokens from other active sessions. The protection this property provided is now enforced by default.

-   **Enforce credential alias usage**

    The **alias\_filtering\_behavior** MID Server property is deprecated. This property controlled whether Discovery tables were restricted to credentials matching their configured aliases, preventing unnecessary exposure of credentials with elevated privileges.


**Parent Topic:**[Hardening settings release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/hardening-settings-new.md)

