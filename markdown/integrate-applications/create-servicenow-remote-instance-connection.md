---
title: Create a ServiceNow Remote Instance connection
description: Establish a zero copy connection to a remote ServiceNow instance in Zero Copy Connector Hub.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/create-servicenow-remote-instance-connection.html
release: australia
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 6
breadcrumb: [ServiceNow Remote Instance, Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
---

# Create a ServiceNow Remote Instance connection

Establish a zero copy connection to a remote ServiceNow instance in Zero Copy Connector Hub.

## Before you begin

Work with your remote instance administrator to complete the following tasks on each remote instance that you want to connect to:

-   Create an OAuth endpoint on the remote instance. For more information, see [Create an endpoint for clients to access the instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/t_CreateEndpointforExternalClients.md). If you use the Access Token credential type, set **Redirect URL** to `https://<local-instance>/oauth_redirect.do`, where &lt;local-instance&gt; is the instance where you create this connection, and set **Auth scope** to **Broadly scoped**.
-   Create a user account with read access to the tables that you want to query. This account acts as the service account in the zero copy connection.
-   Obtain the OAuth Client ID and OAuth Client Secret from the OAuth application registry record on the remote instance.

To let users without the df\_connection\_admin role get personal access tokens, install the Personal Authentication \(com.snc.sn\_ihub\_personal\_auth\) plugin on your instance. The plugin provides the Personal Authentication dashboard, where these users create their initial token.

Role required: df\_connection\_admin

## About this task

This connector supports personal authentication. For more information, see [Personal authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/personal-auth-zcc.md).

## Procedure

1.  Navigate to the available primary connectors in Zero Copy Connector Hub in one of the following ways:

    -   Navigate to **All** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
    -   Navigate to **Admin** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
2.  Find the ServiceNow Remote Instance connector and select **Connect**.

3.  On the form, fill in the fields.

<table id="table_kmx_fw1_2fc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

Name and description

</td></tr><tr><td>

Connection label

</td><td>

Unique name for this connection. This helps in identifying the connection within your system.

</td></tr><tr><td>

Connection name

</td><td>

System-generated name based on the Connection label. This field cannot be modified once the connection is established.

</td></tr><tr><td>

Short description

</td><td>

Description of the connection explaining what it is about.

</td></tr><tr><td class="sub-head" colspan="2">

Connection attributes

</td></tr><tr><td>

Connection URL

</td><td>

HTTPS URL of the remote ServiceNow instance to establish the connection. For example:`https://<host>.service-now.com`

</td></tr></tbody>
</table>4.  To set how the connection authenticates with the remote ServiceNow instance, select the OAuth credential type that you want to use.

<table id="choicetable_sn_remote_auth"><thead><tr><th align="left" id="d473962e277">

Option

</th><th align="left" id="d473962e280">

Description

</th></tr></thead><tbody><tr><td id="d473962e286">

**Password Grant**

</td><td>

Option to authenticate with a fixed service account username and password on the remote instance. See [ServiceNow Remote Instance authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/servicenow-remote-instance-authentication-method-fields-zcc.md) for the specific fields \(OAuth Client ID, OAuth Client Secret, Username, Password\).

</td></tr><tr><td id="d473962e308">

**Access Token**

</td><td>

Option to use an existing OAuth entity profile for the remote instance's OAuth endpoints, with either a shared \(**System**\) or per-user \(**Personal**\) integration type. See [ServiceNow Remote Instance authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/servicenow-remote-instance-authentication-method-fields-zcc.md) for the specific fields \(Select OAuth entity profile, Select OAuth integration type\).

 Before you use the Access Token credential type, create a record in the Application Registries \[oauth\_entity\] table with an OAuth entity profile for your data source or identity provider. For details, see [Use a third-party OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/web-services/t_UseAThirdPartyOAuthProvider.md).

 Set the following values on the application registry record:

 -   **Default Grant type**: **Authorization Code**
-   **Client ID** and **Client Secret**: The values from the OAuth endpoint on the remote instance.
-   **Authorization URL**: `https://<remote-instance>/oauth_auth.do`
-   **Token URL**: `https://<remote-instance>/oauth_token.do`
-   **Redirect URL**: `https://<local-instance>/oauth_redirect.do`. This value must exactly match the redirect URL on the remote instance's OAuth endpoint, including the scheme. A trailing slash or an http and https mismatch causes an `Invalid redirect_uri` error.
 When you save the application registry record, a default OAuth entity profile is created in the **OAuth Entity Profiles** related list. Select that profile in the **Select OAuth entity profile** field.

 With the **System** integration type, a connection admin authorizes the connection once. That token is stored for the connection, and every user's queries run under that account.

</td></tr></tbody>
</table>5.  If you selected **Access Token**, select **Get OAuth Token** to open the authentication flow in a new browser tab, and sign in to the remote ServiceNow instance.

    With **System**, the token you get is stored for the connection, and every user's queries run under that account. With **Personal**, the token covers only your own access, and each user gets their own token.

    To manage your access token outside the Zero Copy Connector Hub, use the Personal Authentication dashboard in Integration Hub. For details, see [Manage your personal access tokens](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/personal-auth-zcc.md).

6.  Select **Connect**.


## Result

A test connection is made to the external data source, verifying that the connection details are correct and the data source is accessible.

## What to do next

If the connection succeeds, configure data steward access on the **Access Control** tab. See [Manage access to an established connection using roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-access-connection-zcc.md).

If the connection fails, verify the OAuth credentials and service account permissions with your remote instance administrator and try again.

