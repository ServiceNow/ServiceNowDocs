---
title: Baseline version 9.0
description: Baseline version 9.0 adds 33 hardening settings to Security Center, updates existing settings, and removes three settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/hardening-settings-rn-baseline-9-0.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: topic
last_updated: "2026-11-27"
reading_time_minutes: 32
keywords: [Security Center, hardening settings, baseline 9.0]
breadcrumb: [Hardening settings release notes, Hardening settings, Platform Security]
---

# Baseline version 9.0

Baseline version 9.0 adds 33 hardening settings to Security Center, updates existing settings, and removes three settings.

## What's new

-   **[Apply static analysis to all users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-apply-static-analysis-to-all-users.md)**

    Configure static analysis to examine scripts from both authenticated and unauthenticated users instead of guest users only.

-   **[Capture audit records for Code Signing-protected records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-capture-audit-records-for-code-signing.md)**

    Control whether the system logs changes to Code Signing-protected code. Set the **sn\_cse.com.snc.csf.vault\_audit\_enabled** property to `true`.

-   **[CSRF enforcement for session-authenticated REST APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-csrf-enforcement-for-session-authenticated-rest-apis.md)**

    Validate Cross-Site Request Forgery \(CSRF\) tokens for public REST APIs that use session-cookie authentication. Set the **glide.security.csrf.rest.public\_csrf.enabled** property to `true`.

-   **[Disable log-and-allow mode for cross-scope dot-walk access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-log-and-allow-cross-scope-dot-walk-access.md)**

    Control logging and enforcement of access violations when dot-walk is used across scopes. Set the **glide.script.dot\_walk.log\_and\_allow\_violations** property to `false`.

-   **[Enable anti-CSRF token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-anti-csrf-token.md)**

    Confirm that incoming requests are identified and validated with a secure token. Set the **glide.security.use\_csrf\_token** property to `true`.

-   **[Enable CRL-based certificate revocation checking for outbound HTTP requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-crl-based-checking-for-outbound-http-requests.md)**

    Control Certificate Revocation List \(CRL\) checking for outbound HTTP requests over Transport Layer Security \(TLS\). Set the **com.glide.communications.httpclient.disable\_crl\_check** property to `false`.

-   **[Enable CSRF enforcement for authenticated processors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-csrf-enforcement-for-authenticated-processors.md)**

    Protect authenticated processor requests from CSRF attacks when session cookies are used for authentication. Set the **glide.security.csrf.processor.all.authenticated.enabled** property to `true`. The default value is `false`.

-   **[Enable MID Server governance checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-mid-server-governance-checks.md)**

    Use an inactivity timeout on your MID Servers to reduce exposure to potential attackers.

-   **[Enable sanitization of inbound Virtual Agent chat messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-sanitization-of-inbound-virtual-agent-chat-messages.md)**

    Run a dedicated HTML sanitization check on chat messages that a requester sends to an agent. Set the **glide.cs.sanitize\_inbound\_messages.enabled** property to `true`. The default value is `false`.

-   **[Enable static analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-static-analysis.md)**

    Provide compile-time security checks for JavaScript code in the scripting sandbox.

-   **[Enable synchronous mode for static analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-synchronous-mode-for-static-analysis.md)**

    Block scripts that have static analysis security violations instead of recording the violations asynchronously. Set the **com.glide.script.static\_analysis.enable\_sync** property to `true`. The default value is `false`.

-   **[Enforce CRL certificate revocation checking for outbound HTTP requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-certificate-revocation-check.md)**

    Terminate outbound HTTP requests when CRL checks can't determine revocation status. Set the **com.glide.communications.httpclient.fail\_on\_non\_pass\_crl\_status** property to `true`.

-   **[Enforce cross-scope table access when performing dot-walk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-cross-scope-table-access-when-performing-dot-walk.md)**

    Define the base access control decision for all table data that is accessed through cross-scope dot-walk. Set the **glide.script.dot\_walk.enforce\_cross\_scope\_access\_all\_tables** property to `true`.

-   **[Enforce domain access control on all tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-domain-access-control-on-all-tables.md)**

    Control which tables have cross-domain write protection enforced. Set the **glide.sys.domain.access\_handler.included\_tables** property to `*`.

-   **[Enforce least privilege on scoped MCP OAuth tokens](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-least-privilege-in-scoped-outbound-tokens.md)**

    Control how OAuth access tokens are cached and reused for Model Context Protocol \(MCP\) flows in AI Gateway. Set the **com.snc.platform.security.oauth.mcp.aig\_scope\_support** property to `true`. The default value is `false`.

-   **[Enforce signature verification for Flow Designer artifacts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-signature-verification-for-flow-designer-artifacts.md)**

    Enforce stricter checks when Code Signing is fully enabled. Set the **com.glide.hub.code\_signing.full.validation.enabled** property to `true`. The default value is `false`.

-   **[Enable KittyScript sandbox security enforcement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-kittyscript-sandbox-security.md)**

    Help prevent untrusted scripts from running with unrestricted system privileges. Review the properties that control enforcement activation, level, and timing.

-   **[Enforce KittyScript validation for guest sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-kittyscript-validation.md)**

    Validate JavaScript from unauthenticated \(guest\) users before it runs in the server-side sandbox. Set the **com.glide.script.kittyscript.validation.mode** property to `block`.

-   **[Enforce strict deny for ACLs referencing only deleted or non-existent roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-deny-acls-referencing-deleted-roles.md)**

    Manage how the system handles access control lists \(ACLs\) that reference roles deleted from the system.

-   **[Ensure MID Server users have appropriate access levels](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-ensure-mid-server-users-have-appropriate-access-levels.md)**

    Verify that your MID Server user accounts don't have more permissions than necessary.

-   **[Limit basic authentication restriction allowed users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-basic-auth-restriction-allowed-users.md)**

    Define the user accounts that bypass the Basic Authentication Restriction gate without multi-factor authentication. Keep the **glide.authenticate.basic\_auth.allowed\_users** property empty, or limit it to individually reviewed dedicated service accounts.

-   **[Limit basic authentication restriction allowed roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-basic-authentication-restriction-allowed-roles.md)**

    Define the roles that bypass the Basic Authentication Restriction gate without multi-factor authentication. Set the **glide.authenticate.basic\_auth.allowed\_roles** property to `snc_basic_auth_api_access`.

-   **[Minimize session activity timeout duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-session-activity-timeout.md)**

    Set the session activity timeout in minutes. Set the **glide.ui.session\_timeout** property to `30` or less.

-   **[Normalize REST API access policy key generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-normalise-rest-api-access-policy-key-generation.md)**

    Control how the platform builds lookup keys for REST API access policies when wildcard flags are set. Set the **glide.rest.policy.normalize\_apply\_all\_fields** property to `true`.

-   **[Prevent disabling of data separation enforcement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-disabling-of-data-separation-enforcement.md)**

    Help prevent bypassing Mosaic domain-visibility filtering to maintain data separation boundaries across business units and customer domains.

-   **[Prevent unauthenticated roleless ACL in scripted ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-unauthenticated-roleless-acl-in-scripted-acls.md)**

    Control whether scripted ACLs can grant access to unauthenticated users when the ACL is otherwise roleless. Set the **glide.security.allow\_unauth\_roleless\_acl** property to `false`.

-   **[Restrict exposure of validation error details to end users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-exposure-of-validation-error-details-to-end-users.md)**

    Return generic error messages instead of detailed validation error text to end users in conversational AI interfaces when skill validation fails.

-   **[Restrict MID IPKI registration key retry attempts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-mid-ipki-registration-key-retry.md)**

    Limit how many times a registration key can be used before it is revoked, to help prevent unauthorized MID Server registration attempts. Set the **sn\_mid\_infra.registration\_key.max\_use\_count** property to a value from `3` to `5`.

-   **[Restrict platform analytics export to authorized roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-platform-analytics-export.md)**

    Limit which roles can export Platform Analytics dashboards and visualizations to PDF or PPT format. Set the **glide.par.export.allowed\_roles** property to a comma-separated list of authorized roles.

-   **[Restrict script authorship to authorized users only](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-script-authorship-to-authorized-users.md)**

    Require users to hold the script-writer role to create or modify executable script content across the platform. Set the **glide.security.scripting\_governance.enabled** property to `true`.

-   **[Require JWT trust verification for guest embedded sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-jwt-trust-verification-for-guest-embedded-sessions.md)**

    Require JSON Web Token \(JWT\) validation for third-party origin verification of guest embeddable sessions. Set the **glide.embedded.session.trust.verification.enabled** property to `true`.

-   **[Restrict Vault Code Signing audit exclusion to defaults](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-vault-code-signing-audit-exclusion-list-to-default-tables.md)**

    Manage which tables are excluded from Vault Code Signing audit tracking to keep visibility into changes on protected code artifacts.

-   **[Set basic authentication restriction default decision](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-set-basic-authentication-restriction-default-decision.md)**

    Control the automatic decision applied to basic authentication accounts during the Basic Authentication Restriction tracking period. Set the **glide.authenticate.basic\_auth.restriction.default\_decision** property to revoke Basic Auth API login while still allowing UI login.


## What's changed

-   **[Enforce field ACLs on records created from Filtered List view UI query string](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-field-level-acls-on.md)**

    When the **com.glide.acl\_check\_all\_filter\_on\_new** property is `true`, ACLs are enforced for fields in the filter query string when a record is created from the list view. Users without create access to a field can no longer change its value through filter parameters.

-   **[Enable the Protected Tables plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-protected-tables-plugin.md)**

    Enable table protection through the Protected Tables plugin's guided activation flow. Only users with the `security_admin` role can activate this control. Don't set the **com.glide.security.protected\_table.enabled** property directly outside the guided activation flow. When this control is off, which is the default, users with the maintenance role can modify or delete audit and security logs without detection. When it's on, create, update, and delete attempts on tables in the Protected Table Configuration list are blocked, logged, or ignored depending on each table's protection level. Integrations and business rules that write to or delete from a blocking table fail.

-   **[Account recovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-account-recovery.md)**

    When the **glide.sso.acr.enabled** property is `true`, the platform blocks turning on multi-SSO until at least one user is enrolled in account recovery. A session authenticated through the recovery path can write only SSO and account recovery configuration. Without a recovery path, administrators and help desks resort to manual identity checks, which are a target for social engineering.

-   **[Honor admin override ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-honor-admin-override-acls.md)**

    When the **glide.security.admin.override.accessterm** property is `true`, an access rule that denies an admin override still blocks administrators even if another rule on the same resource permits one. When it's `false`, the bypass decision is made at a combined level and can let an administrator through. The fallback value is now `false`. Test resources that are governed by more than one access rule.

-   **[SOAP request authorization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-soap-request-authorization.md)**

    When either **glide.basicauth.required.soap** or **glide.soap.require\_ws\_security** is `false`, unauthenticated SOAP requests map to the guest user and run without credential validation. This can enable unauthorized data export and system operations. The default value is `true,false`.

-   **[Role-based multi-factor authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-role-based-multi-factor-authentication.md)**

    Users with the `admin`, `security_admin`, or `user_admin` role are prompted for a second authentication factor at login. Role-based MFA takes effect only when **glide.authenticate.multifactor** is `true` and the **multi\_factor\_criteria** record is active. The default value is `false`.

-   **[Enable email OTP for multi-factor authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-email-otp-for-multi-factor-authentication.md)**

    When you turn off email one-time passcodes, users who rely only on that method can't complete login. Make sure they enroll an authenticator app, hardware security key, or SMS first.

-   **[Minimize session activity timeout duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-session-activity-timeout.md)**

    The recommended value for the **glide.ui.session\_timeout** property is now `30` minutes or less. It was `60` minutes or less. Users who stay idle longer than the value are logged out and must sign in again. Automation that relies on a long-lived interactive session needs a dedicated authentication method, such as OAuth or a service account. The property is capped by the static **glide.ui.max\_session\_timeout** property at 1440 minutes.

-   **[Timeout guest sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-timeout-guest-sessions.md)**

    The default value for the **glide.guest.session\_timeout** property is now `5` minutes on new instances. It was `30`. If the property doesn't exist, the value is `0`, and guest sessions use the general UI session timeout in **glide.ui.session\_timeout**.

-   **Limit active session life span for UI, guest, and integration sessions**

    The maximum lifespan of an active session must be greater than or equal to the idle timeout. If you set it lower, the platform raises the effective lifespan to match the idle timeout and logs a warning. Guest and integration sessions that exceed the lifespan are silently invalidated and reissued a new session ID, and session state is lost. Authenticated UI sessions are logged out, and the default value for UI sessions is now `0`. See [Limit UI active session life span](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-ui-active-session-life-span.md), [Limit guests active session life span](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-guests-active-session-life-span.md), and [Limit integrations active session life span](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-integrations-active-session-life-span.md).

-   **Outbound HTTPS certificate checks**

    Outbound integrations to hosts with a mismatched hostname, invalid certificate chain, or unreachable revocation service fail to connect when these controls are on. See [Verify certificate chain and hostname](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-verify-certificate-chain-and-hostname.md), [Verify certificate revocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-verify-certificate-revocation.md), and [Enforce OCSP check on network error](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-ocsp-check-on-network-error.md). Hostname and chain validation run independently of revocation checking. The OCSP setting has no effect unless **com.glide.communications.httpclient.verify\_revoked\_certificate** is `true`.

-   **[Prevent usage of 3DES keys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-usage-of-3des-keys.md)**

    You can't set **glide.security.3des.static\_keys\_usable** to `false` until the scheduled job that rotates out static 3DES keys reports `KEYS_DEACTIVATED` or `RESUPPLIED` in the **glide.security.3des.removal\_job\_status** property. Setting it earlier can break decryption of data still encrypted with those keys.

-   **[Disable adding default roles to skill ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-adding-default-roles-to-skill-acls.md)**

    When the **com.glide.one\_extend.include\_default\_roles\_for\_skill\_acl** property is `false`, roles are no longer automatically granted access to generative AI skill ACLs. Each role that runs a skill must satisfy the skill's own access control. The **com.glide.one\_extend.default\_roles\_for\_skill\_acl** property has no effect while it's `false`.

-   **[Disallow infected files download](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disallow-infected-files-download.md)**

    Users can download unscanned attachments if the antivirus service is down or unreachable.

-   **[Enable Jelly JavaScript interpolation protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-jelly-js-interpolation-protection.md)**

    The default value for this property is `true` in Australia and later releases, and `false` in earlier releases. The platform rejects Jelly JavaScript expressions that aren't recognized as safe or marked as `SAFE`. Test custom UI pages, macros, and portal widgets, and update dynamic expressions to use the `SAFE` designation.

-   **[Access GlideSystemUserSession scriptable API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-glidesystemusersession-scriptable-api.md), [Restricted binding functionality in case bearer authorization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restricted-binding-functionality-in-case-bearer-authorization.md)**

    The documented default value changed. The **glide.sandbox.usersession.allow\_unsanitized\_messages** property now defaults to `false`, and the restricted binding property for case bearer authorization now defaults to `true`.

-   **[Enable identity and access audit tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-identity-and-access-audit-tool.md)**

    This setting now includes the **com.glide.security.audit** property in addition to **glide.identity.security.audit.enabled**.

-   **[Enforce application-specific ACLs only for application data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-application-specific-acls-only-for-application-data.md)**

    The setting now covers two additional applications, `sn_tf` and `sn_lco_cmn`.

-   **[Prevent impersonating user from viewing application data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-impersonating-user-from-viewing-application-data.md)**

    The topic now lists the applications and plugins that this setting applies to, such as `sn_hr_core`, `sn_em`, and `sn_jny`.

-   **Default values documented for existing settings**

    Default values were previously blank. The following settings now document a default value:

    -   [Disable AJAXEvaluate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-ajaxevaluate.md): `false`
    -   [Escape XML markup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-xml.md): `true`
    -   [Turn off verbose SQL error messages for import processor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-turn-off-verbose-sql-error-messages-for-import-processor.md): `true`
    -   [Require authorization for excel requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-excel-request-authorization.md): `true`
    -   [Restrict permissions for CMDB model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-permissions-cmdb-model.md): `false`
    -   [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-chat-server-debugging.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-chat-server-debugging.md): `false`
    -   [Escape scripts in scratchpad](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-scratchpad.md): `true`
    -   [Disable locked form elements debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-locked-form-elements-debugging.md): `true`
    -   [Configure service portal widgets table allow list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-configure-service-portal-widgets-table-allow-list.md): `'' (empty string)`
    -   [Set automatic token cleanup for token credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-set-automatic-token-cleanup-for-token-credentials.md): `true, 7`
    -   [Require authorization for JSONv2 request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-jsonv2-request-authorization.md): `true`
    -   [Implement the x-frame-options: SAMEORIGIN security header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-x-frame-options-sameorigin.md): `true`
    -   [Maximize reset password SMS complexity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-sms-complexity.md): `6`
    -   [Limit concurrent sessions across all nodes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-concurrent-sessions-across-all-nodes.md): `true`
    -   [Minimize reset password SMS expiry duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-sms-expiracy.md): `5`
    -   [Double check inbound transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-double-check-inbound-transactions.md): `true`
    -   [Disable soap fault stack trace display](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-soap-fault-stack-trace-display.md): `false`
    -   [Limit Invalid Password Reset Attempts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-max-attempts.md): `3`
    -   [Anti-CSRF token validation time](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-anti-csrf-token-validation-time.md): `86400`
    -   [Require CAPTCHA for guest walk-up experience in customer service application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-captcha-for-guest.md): `true`
    -   [Require authorization for csv requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-authorization-for-csv-requests.md): `true`
    -   [Disable public access to favorites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-public-access-to-favorites.md): `false`
    -   [Proactively invalidate sessions after defined durations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-proactively-invalidate-inactive-sessions.md): `false`
    -   [Escape JavaScript](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-javascript.md): `true`
    -   [Enable HTTP Only Cookie Flag](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-http-only-cookie-flag.md): `true`
    -   [Enforce SOAP request strict security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-soap-request-strict-security.md): `true`
    -   [Block rooted or jailbroken mobile devices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-block-rooted-or-jailbroken-mobile-devices.md): `false`
    -   [Enforce strict elevate privilege](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-strict-elevate-privilege.md): `true`
    -   [Enable the hardened java security manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-the-hardened-java-security-manager.md): `com.glide.sys.security.ContextualSecurityManager`
    -   [Disable legacy JQuery behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-legacy-jquery-behavior.md): `false`
    -   [Enforce strict user image upload](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-strict-user-image-upload.md): `true`
    -   [Minimize session window timeout duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-session-window-timeout.md): `15`
    -   [Maximize reset password verification delay duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-verification-delay.md): `1000`
    -   [Log session audit events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-log-session-audit-events.md): `true`
    -   [Ensure archive table ACLs are checked](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-ensure-archive-table-acls-are-checked.md): `true`
    -   [Enforce HTML sanitization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-check-unsanitized-html.md): `enforce`
    -   [Enable CAPTCHA for external user registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-captcha-external-user-registration.md): `true`
    -   [Require AJAXGlideRecord ACL checking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enabling-ajaxgliderecord-acl-checking.md): `true`
    -   [Enable password reset policy checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-password-reset-policy-checks.md): `true`
    -   [Enforce oauth state parameter validation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-oauth-state-parameter-validation.md): `true`
    -   [Restrict Global App Development by Role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-global-app-development-by-role.md): `false`
    -   [Restrict knowledge bases access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-knowledge-bases-access.md): `true`
    -   [Restrict flow context read access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-flow-context-read-access.md): `true`
    -   [Minimize external user registration link expiration duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-external-user-registration-link-expiration.md): `3`
    -   [Require authorization for SCHEMA requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-schema-request-authorization.md): `true`
    -   [Enable UserCookie version 3.1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-usercookie-version-3-1.md): `true`
    -   [Configure service portal widgets allow list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-configure-service-portal-widgets-allow-list.md): `''`
    -   [Require authorization for XML output requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-xml-output-authorization.md): `true`
    -   [Enforce production instance behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-production-instance-behavior.md): `true`
    -   [Restrict HR case updates from personal emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-hr-case-updates-from.md): `true`
    -   [Restrict JSONP requests to trusted URLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-jsonp-requests-to-trusted-urls.md): `true`
    -   [Minimize reset password request success window duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-success-window.md): `1440`
    -   [Require authorization for RSS requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-rss-request-authorization.md): `true`
    -   [Apply domain separation on dot walked fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-apply-domain-separation.md): `false`
    -   [Disable logger for low privilege users in script sandbox](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-glide-security-logger-no-loggining-for-sandbox.md): `true`
    -   [Maximum allowed attachment size](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-max-allowed-attachment-size.md): `1024`
    -   [Maximize reset password request unlock window duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-unlock-window.md): `1440`
    -   [Require authorization for PDF requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-authorization-for-pdf-requests.md): `true`
    -   [Enable antivirus scan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-antivirus-scan.md): `true`
    -   [Prevent empty ACL creation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-empty-acl-creation.md): `true`
    -   [Disable Multi-SSO debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-multisso-debugging.md): `false`
    -   [Escape Excel formulas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-excel-formula.md): `true`
    -   [Disable JavaScript tags in embedded HTML](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-allow-javascript-tags-in-embedded-html.md): `false`
    -   [Restrict downloadable MIME types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-downloadable-mime-type-denylist.md): `true`
    -   [Prevent inactive users from logging in](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-inactive-users-from-logging-in.md): `true`
    -   [Enable HTML sanitizer within Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-html-sanitizer.md): `true`
    -   [Enable policy based session access for mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-policy-based-session-access-for-mobile.md): `true`
    -   [Enable report view ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-report-view-acls.md): `true`
    -   [Maximize reset password request retry window duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-retry-window.md): `1440`
    -   [Deny by default with empty ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-security-manager-default-deny.md): `deny`
    -   [Disable unauthenticated published reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-unauthenticated-published-reports.md): `false`
    -   [Minimize SMTP Recipient Quantity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-max-smtp-recipients.md): `100`
    -   [Clear pasteboard when app backgrounds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-clearing-pasteboard-when-backgrounding-mobile-application.md): `false`
    -   [Restrict uploaded MIME types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-upload-mime-type-restriction.md): `true`
    -   [Enable ACLs for Encoded Query in Simple List Widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-acls-for-encoded-query-in-simple-list-widget.md): `true`
    -   [Require Authorization for XSD Requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-xsd-request-authorization.md): `true`
    -   [Enable SMS code notification for enrollment and verification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-sms-code-notification-for-enrollment-and-verification.md): `true`
    -   [Use of secure insert multiple operation within import set API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-use-of-secure-insert-multiple-operation-within-import-set-api.md): `false`
    -   [Set safe content security policy for SVG files](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-set-safe-content-security-policy-for-svg-files.md): `true`
    -   [Check UI action conditions before execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-check-ui-action-conditions-before-execution.md): `true`
    -   [Disable inbound emails for locked out users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-inbound-emails-locked-out-users.md): `false`
    -   [Rotate HTTP session identifiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-rotate-http-session-identifiers.md): `true`
    -   [Escape Jelly script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-jelly.md): `true`
    -   [Set Xframe options to prevent embedding third-party websites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-xframe-options.md): `sameorigin`
    -   [Require authorization for WSDL request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-wsdl-request-authorization.md): `true`
    -   [Minimize absolute session timeout duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-absolute-session-timeout.md): `30`
    -   [Limit the policy-based mobile refresh token interval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-policy-based-session-access-mobile-refresh.md): `1800`
    -   [Control lockout time for invalid password reset attempts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-max-attempts-window.md): `1440`
    -   [Limit max subscriptions per user per day](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-max-subscriptions-per-user-per-day.md): `500`
    -   [Restrict access to emails with empty target table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-access-to-emails-with-empty-target-table.md): `false`
    -   [Enable CAPTCHA in password reset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-captcha-in-password-reset.md): `false`
    -   [Validate SOAP content type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-soap-content-type-checking.md): `true`
    -   [Disable secure cookie debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-secure-cookie-debugging.md): `false`
    -   [Limit max comments per user per day](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-max-comments-per-user-per-day.md): `500`
    -   [Validate remote host](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-validate-remote-host.md): `true`
    -   [Require authorization for data broker rest API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-broker-rest-api-authorization.md): `true`
    -   [Require authorization for script requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-script-request-authorization.md): `true`
    -   [Require authentication by default for client-callable script includes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-privacy-on-client-callable-script-includes.md): `false`
    -   [Enforce relative links](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-relative-links.md): `true`
    -   [Require obfuscation of mobile app UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-mobile-app-ui-obfuscation.md): `false`
    -   [Enable work order management query rules for service organizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-work-order-management-query-rules.md): `false`
    -   [Enforce device encryption and passcode requirements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-device-encryption-and-passcode-requirements.md): `false`
    -   [Disable SQL error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disabling-sql-error-messages.md): `false`
    -   [Minimize entity expansion threshold for GlideXMLUtil scriptable](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-setting-entity-expansion-threshold.md): `3000`
    -   [Disable GlideRecord scope fencing legacy behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-gliderecord-scope-fencing-legacy-behavior.md): `false`
    -   [Restrict Impersonation to Admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-impersonation-to-admin.md): `false`
    -   [Remove remember me](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-remove-remember-me.md): `true`
    -   [Disable outbound SSLv2/SSLv3 connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disabling-sslv2-sslv3.md): `true`
    -   [Log user impersonation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-log-user-impersonation.md): `true`
    -   [Enable ACLs to control live profile details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-acls-to-control-live-profile-details.md): `ACL`
    -   [Deny unauthorized access to request items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-deny-unauthorized-access-to-request-items.md): `deny`
    -   [Sanitize All Translated HTML Fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-sanitize-all-translated-html-fields.md): `true`
    -   [Disable creating users from incoming emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-emails-by-domain.md): `false`
    -   [Restrict performance monitoring access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-performance-monitoring-acl.md): `true`
    -   [Require write access to access service catalog add item page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-write-access-to-access-service-catalog-add-item-page.md): `true`
    -   [Block access for delegated developers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-block-access-for-delegated-developers.md): `true`
    -   [Enforce strict security of session cookies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-secure-session-cookies.md): `true`
    -   [Enforce field ACLs for inbound query requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-field-acls-for-inbound-query-requests.md): `true`
    -   [Minimize reset password request expiration duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reset-password-request-expiration.md): `10`
    -   [Enforce URL allowlist check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-url-allowlist-check.md): `true,""`
    -   [Require authorization for import requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-import-request-authorization.md): `true`
    -   [Enforce password reset on API requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-password-reset-on-api-requests.md): `true`
    -   [Disable external content URL](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-external-content-url.md): `false`
    -   [Enforce security rules to sharing dashboards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-security-rules-to-sharing-dashboards.md): `false`
    -   [Require authorization for unload requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-authorization-for-unload-requests.md): `true`
    -   [Require authorization for XML requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-xml-request-authorization.md): `true`
    -   [Require authorization for API requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-api-request-authorization.md): `true`

## What's removed

-   **Restrict access to specific IP ranges plugin**

    This hardening setting is removed from Security Center baseline version 9.0.

-   **Hide user comments on articles**

    This hardening setting is removed from Security Center baseline version 9.0.

-   **Disable embedded HTML code**

    This hardening setting is removed from Security Center baseline version 9.0.


**Parent Topic:**[Hardening settings release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/hardening-settings-new.md)

