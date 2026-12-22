---
title: Baseline version 6.0
description: Baseline version 6.0 adds 16 hardening settings to Security Center, updates existing settings, and removes 22 settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/hardening-settings-rn-baseline-6-0.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: topic
last_updated: "2026-11-27"
reading_time_minutes: 8
keywords: [Security Center, hardening settings, baseline 6.0]
breadcrumb: [Hardening settings release notes, Hardening settings, Platform Security]
---

# Baseline version 6.0

Baseline version 6.0 adds 16 hardening settings to Security Center, updates existing settings, and removes 22 settings.

## What's new

-   **[Enforce application specific ACLs only for application data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-application-specific-acls-only-for-application-data.md)**

    Avoid unauthorized or undesired access to application data by enforcing application-specific access control lists \(ACLs\) only for application data. The recommended value is `true`.

-   **[Disable legacy JQuery UI usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-legacy-jquery-ui-usage.md)**

    Avoid the introduction of unpatched vulnerabilities in the library by disabling legacy JQuery UI usage. The recommended value is `false`.

-   **[Display recommendations for high risk UI pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-display-recommendations-for-high-risk-ui-pages.md)**

    Decrease the likelihood of authorization errors, and unintended information disclosure by displaying recommendations for high risk UI pages. The recommended value is `true`.

-   **[Enforce current password policy compliance requirements on login](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-current-password-policy-compliance-requirements-on-login.md)**

    Reduce the risk of brute force account login by enforcing current password policy compliance requirements on login. The recommended value is `true`.

-   **Prevent users from accepting warning to bypass CSRF validation**

    Use the **glide.security.csrf.strict.validation.mode** property to enable CSRF token strict validation. If the CSRF token doesn't match, it prevents resubmission of the request. The recommended value is `true`.

-   **[Require minimum and maximum password length](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-set-minimal-password-length.md)**

    Set minimum and maximum password lengths to avoid compliance issues and reduce the risk of a successful brute force attack.

-   **[Limit session length for high assurance sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-session-length-for-high-assurance-sessions.md)**

    Reduce the risk of account takeover in high assurance sessions by limiting session length. The recommended value is `30 or lower`.

-   **[Disable deprecated TLS versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-deprecated-tls-versions.md)**

    Avoid loss or leakage of sensitive data by disabling deprecated TLS versions. The recommended value is `true`.

-   **[Disable local login for users with Single Sign-On \(SSO\) enabled](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-local-login-for-users-with-single-sign-on-sso-enabled.md)**

    Update user records to disable local login for users with Single Sign-On \(SSO\) enabled.

-   **[Reduce allowed bypasses for multifactor setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-reduce-allowed-bypasses-for-multifactor-setup.md)**

    Decrease the window of time an account is at risk of compromise by reducing allowed bypasses for multifactor setup. The recommended value is `0`.

-   **[Prevent impersonating user from viewing application data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-impersonating-user-from-viewing-application-data.md)**

    Use system properties to prevent an impersonating user from viewing application data. The recommended value is `true`.

-   **[Prevent verbose HTTP request logging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-prevent-verbose-http-request-logging.md)**

    Help prevent access to sensitive information by reducing verbose HTTP request logging.

-   **[Enable relay state in SAML requests to prevent replay attacks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-relay-state-in-saml-requests-to-prevent-replay-attacks.md)**

    Reduce the risk of replay attacks by enabling relay state in SAML requests to help prevent replay attacks. The recommended value is `true`.

-   **[Minimize failed login attempts for high assurance sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-minimize-failed-login-attempts-for-high-assurance-sessions.md)**

    Decrease the likelihood of a brute force attack by minimizing failed login attempts for high assurance sessions. The recommended value is `5`.

-   **[Apply continuous authentication policies to mobile sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-apply-continuous-authentication-policies-to-mobile-sessions.md)**

    Reduce the risk of session hijacking by applying continuous authentication policies to mobile sessions. The recommended value is `false`.

-   **[Disable use of TripleDES/3DES encryption algorithm](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-disable-use-of-tripledes-3des-encryption-algorithm.md)**

    Avoid the security risks of outdated encryption methods by disabling the use of the TripleDES/3DES encryption algorithm. The recommended value is `false`.


## What's changed

-   **Severity scores updated**

    The severity score changed for these settings:

    -   [Enable ACLs for Encoded Query in Simple List Widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enable-acls-for-encoded-query-in-simple-list-widget.md): `5.3` to `4.3`
    -   [Sanitize All Translated HTML Fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-sanitize-all-translated-html-fields.md): `8.8` to `4.6`
    -   [Implement the x-frame-options: SAMEORIGIN security header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-x-frame-options-sameorigin.md): `7.1` to `5.9`
    -   [Enable script sandbox](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-client-generated-scripts-sandbox.md): `9.8` to `10`
    -   [Restrict oauth parameters to POST body](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-oauth-parameters-to-post-body.md): `7.4` to `4.2`
    -   [Enforce URL allowlist check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-enforce-url-allowlist-check.md): `8.3` to `6.3`
    -   [Validate file MIME type in AttachmentCreator web service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-validate-file-mime-type-in-attachmentcreator.md): `7.5` to `6.7`
    -   [Deny by default with empty ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-security-manager-default-deny.md): `8.8` to `6.3`
    -   [Escape Excel formulas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-escape-excel-formula.md): `6.5` to `6.4`
    -   [Enable SNC access control plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-snc-access-control-plugin.md): `8.2` to `3.3`
    -   [Restrict access to emails with empty target table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-access-to-emails-with-empty-target-table.md): `5.4` to `6.5`
    -   [Restrict downloadable MIME types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-downloadable-mime-type-denylist.md): `8` to `6.4`
    -   [Define active session timeout exception roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-define-active-session-timeout-exception-roles.md): `7.1` to `6.4`
    -   [Limit HTTP response body size](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-limit-http-response-body-size.md): `6.4` to `3.1`
-   **Configuration names updated**

    These settings now list different properties or tables as their configuration name:

    -   [Enable email spam scoring and filtering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-email-spam-scoring-and-filtering.md): `com.glide.email_filter` to `com.glide.email_filter,glide.email.read.active`
    -   [Maximize failed login unlock timeout duration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-managing-unlock-timeout-after-failed-logins.md): `glide.user.unlock_timeout_in_mins` to `glide.user.unlock_timeout_in_mins, sysevent_script_action`
    -   [Restrict access to specific IP ranges plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-access-to-specific-ip-ranges-plugin.md): `com.snc.ipauthenticator` to `com.snc.ipauthenticator,ip_access`

## What's removed

-   **Enforce ACL on HR Lifecycle Events Data**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Security Scope License and Permit Playbook**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce ACL on HR Core Data**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Restrict Global Administrators from Bypassing Scoped App Access Restrictions**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Disable Legacy AngularJS Behavior**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Field Level ACLs in GlideRecordSandbox**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Scope Security for Public Sector Digital Services**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Restrict Downloadable Files Types in Static Content**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Scoped ACL Access for Information Request Playbooks**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Minimize SAML "notBefore" or "notOnOrAfter" Constraint Duration**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Restrict Delegated Developers Read Access**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Password Policy on All Methods**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Security Scope for Service Application Information**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Require Obfuscation of Classic Mobile App UI**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enable SSL in LDAP Authentication**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Security Scope for Agent Workspace for HR Case Management**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Limit Attachment Size in Training and Prediction Flows**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Remove Credentials From Welcome Page**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce ACL on HR Virtual Agent Data**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Check Impersonation on ACL Evaluation in HR App**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Restrict Allowed Java Packages**

    This hardening setting is removed from Security Center baseline version 6.0.

-   **Enforce Strict Code Signing Checks**

    This hardening setting is removed from Security Center baseline version 6.0.


**Parent Topic:**[Hardening settings release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/hardening-settings-new.md)

