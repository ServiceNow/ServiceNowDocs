---
title: Configure portal-specific authentication
description: Set the login methods a portal offers, independent of the instance-wide authentication settings. Choose whether users log in with a username and password, with one or more identity providers, or with both.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-user-interface/service-portal/configure-portal-specific-authentication.html
release: australia
product: Service Portal
classification: service-portal
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
keywords: [portal-specific authentication, Service Portal login, identity providers]
breadcrumb: [Managing portal access, Configuring Service Portal, Service Portal, Configure UIs and portals, Configure user experiences]
---

# Configure portal-specific authentication

Set the login methods a portal offers, independent of the instance-wide authentication settings. Choose whether users log in with a username and password, with one or more identity providers, or with both.

## Before you begin

-   The multi-provider SSO plugin \(`com.snc.integration.sso.multi.installer`\) must be installed and activated on your instance. If you don't have the plugin installed and activated, you will not see the portal-specific authentication option. For more information, see [Multi-Provider single sign-on \(SSO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/c_MultipleProviderSingleSignOn.md).
-   Set the **glide.authenticate.multisso.enabled** system property to true.
-   To offer identity provider login, at least one identity provider record must have **Show as login option** selected.
-   If portal-specific configuration is enabled, you must enable local login, select at least one identity provider, or enable identifier-first login. Otherwise the form can't be saved.

Role required: admin or sp\_admin

## Procedure

1.  Navigate to **All** &gt; **Service Portal** &gt; **Portals**.

2.  Select the portal that you want to configure.

3.  In the **Authentication Settings** section, select **Enable portal-specific authentication**.

    When this option is cleared, the portal uses the instance-wide authentication settings.

4.  To let users log in with a username and password, select **Enable local login**.

    When this option is cleared, the Login widget hides the username and password fields, the **Remember me** check box, and the **Forgot Password?** link for the portal.

5.  To let users log in with an identity provider, in the **Select Identity Providers** field, select one or more identity providers.

    The list contains only active OpenID Connect and SAML identity providers that have **Show as login option** selected.

6.  Select **Update**.

    The form does not update if the selected identity provider has **Show as login option** cleared, or when a selected identity provider is inactive or has been deleted. Select only active identity providers, and then update the form again.


## Result

The Login widget on the portal shows only the login options that you configured. If you select exactly one identity provider, the widget redirects users to that identity provider's login page. If you select multiple identity providers, the widget displays all of them and does not redirect.

## What to do next

Complete any related portal login configuration:

-   To redirect users to the identity provider without first loading the portal login page, see [Enable early redirection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-user-interface/service-portal/enable-early-redirection.md).
-   If identifier-first login is enabled for the portal, it takes precedence over the local login and identity provider options that you configured. For more information, see [Enable identifier-first login in Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-user-interface/service-portal/identifier-first-login-service-portal.md).

**Note:** If a portal uses a customized or copied Login widget, update the widget with the portal-specific authentication changes or revert to the original Login widget.

**Parent Topic:**[Managing portal access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-user-interface/service-portal/portal-security.md)

