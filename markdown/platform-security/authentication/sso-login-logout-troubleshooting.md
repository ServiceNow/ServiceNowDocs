---
title: Troubleshoot SSO login failure and logout failures
description: Find the cause of a failed single sign-on login or logout. Start with the correlation ID on the error page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/authentication/sso-login-logout-troubleshooting.html
release: brazil
product: Authentication
classification: authentication
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Multi-Provider single sign-on \(SSO\), Authentication, Access Management]
---

# Troubleshoot SSO login failure and logout failures

Find the cause of a failed single sign-on login or logout. Start with the correlation ID on the error page.

## Correlation ID

When a login or logout fails, the page shows a correlation ID. Use the ID to find the system log entries for that attempt. For details, see [Tracing a failed login or logout with the correlation ID](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/correlation-id.md).

## Login failures

If users cannot log in through single sign-on, start with the SAML 2.0 troubleshooting topic and the list of SAML errors and fixes:

-   [SAML 2.0 troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/c_SAML2.0Troubleshooting.md)
-   [Multi-SSO \(SAML 2.0\) errors and fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/saml-errors.md)

Use the correlation ID to find the errors for the failed attempt.

## Logout failures

If a logout fails, or users stay logged in after logging out, check the single logout request service URL first:

-   [Set the SingleLogoutRequest service URL](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/t_SetTheSingleLogoutRequestSvcURL.md)

Then review the login activity and login events for the attempt:

-   [Monitor the event queue for login activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/r_EventQueueLoginActivities.md)
-   [Event queue login events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/authentication/r_EventQueueLoginEvents.md)

