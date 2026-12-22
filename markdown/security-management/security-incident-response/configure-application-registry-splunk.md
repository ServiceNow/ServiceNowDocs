---
title: Configure Application Registry on the ServiceNow instance
description: Register the application with the instance to use OAuth authorization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/configure-application-registry-splunk.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [set up or change the instance, System OAuth, Connect to a third party OAuth Provider – Outbound]
breadcrumb: [Setup Splunk environment, ServiceNow Security Operations add-on for Splunk overview, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure Application Registry on the ServiceNow instance

Register the application with the instance to use OAuth authorization.

## Before you begin

Role required: oauth\_admin

## Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **Application Registry**.

2.  Select **New**.

3.  Select **Connect to a third party OAuth Provider – Outbound**.

4.  On the form, fill in the fields.

<table id="choicetable_ecw_c4x_gwb"><thead><tr><th align="left" id="d310972e110">

Field

</th><th align="left" id="d310972e113">

Description

</th></tr></thead><tbody><tr><td id="d310972e119">

**Name**

</td><td>

A unique name that identifies the application that you require OAuth access for.

</td></tr><tr><td id="d310972e128">

**Client ID**

</td><td>

\(Read-Only\) The auto-generated unique ID of the application. The instance uses the client ID when requesting an access token.

</td></tr><tr><td id="d310972e137">

**Client Secret**

</td><td>

The shared secret string that both the instance and the client application or website use to authorize communications with one another. The instance uses the client secret when requesting an access token. Leave this field blank to have the instance auto-generate a client secret. To display existing client secrets, click the lock icon.

</td></tr><tr><td id="d310972e146">

**Redirect URL**

</td><td>

The callback URL that the authorization server redirects to. Enter as many URLs as needed for all possible token consumers. The instance matches the URL of the incoming request to one of the redirect URLs. If no match is made, the instance uses the first redirect URL.

</td></tr><tr><td id="d310972e156">

**Logo URL**

</td><td>

The URL that contains an image to use as the application logo. The logo appears on the approval page when the user receives a request to grant a client application access to a restricted resource on the instance.

</td></tr><tr><td id="d310972e165">

**Application**

</td><td>

The name of the application.

</td></tr><tr><td id="d310972e174">

**Accessible from**

</td><td>

Define the application scope. Select one of the following:-   **All application scopes**
-   **This application scope only**


</td></tr><tr><td id="d310972e194">

**Active**

</td><td>

Select the check box to make the application registry active.

</td></tr><tr><td id="d310972e203">

**Refresh Token Lifespan**

</td><td>

The number of seconds that a refresh token is valid. The instance uses the lifespan value when requesting a refresh token. By default, refresh tokens expire in 100 days \(8640000 seconds\).

</td></tr><tr><td id="d310972e212">

**Access Token Lifespan**

</td><td>

The number of seconds that an access token is valid. The instance uses the lifespan value when requesting an access token. By default, access tokens expire in 30 minutes \(1800 seconds\).

</td></tr><tr><td id="d310972e222">

**Comments**

</td><td>

Additional information to associate with the application.

</td></tr></tbody>
</table>5.  Right-click the form header, and select **Save**.

6.  Select **Submit**.


## What to do next

[Using ServiceNow Security Operations Integration add-on](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-sn-secops-int-addon.md)

