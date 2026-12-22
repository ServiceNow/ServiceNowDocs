---
title: Create a Teradata connection
description: Establish a zero copy connection to a Teradata system in Zero Copy Connector Hub.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/create-teradata-connection.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Teradata, Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
---

# Create a Teradata connection

Establish a zero copy connection to a Teradata system in Zero Copy Connector Hub.

## Before you begin

Role required: df\_connection\_admin

## About this task

This connector supports personal authentication. For more information, see [Personal authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/personal-auth-zcc.md).

Work with your data source admin to create a connection to Teradata. For additional information about connecting to Teradata, refer to the [Teradata documentation](https://github.com/Teradata/trino/blob/teradata-connector/docs/src/main/sphinx/connector/teradata.md).

## Procedure

1.  Navigate to the available primary connectors in Zero Copy Connector Hub in one of the following ways:

    -   Navigate to **All** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
    -   Navigate to **Admin** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
2.  Find the Teradata connector and select **Connect**.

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

JDBC URL to establish the connection. For example:`jdbc:teradata://<host>:<port>;database=<databaseName>`

</td></tr></tbody>
</table>4.  Configure the authentication method that you want to use with Teradata.

<table id="choicetable_teradata_auth"><thead><tr><th align="left" id="d159156e229">

Option

</th><th align="left" id="d159156e232">

Description

</th></tr></thead><tbody><tr><td id="d159156e238">

**Basic Authentication**

</td><td>

Option to use basic authentication.

 1.  Enter the database username associated with the source.
2.  Enter the database password associated with the username.


</td></tr><tr><td id="d159156e259">

**OAuth**

</td><td>

Option to use OAuth authentication. Teradata supports both secret-based and JWT authentication methods, both of which fall under OAuth. Select the OAuth credential type that you want to use:

 -   **Teradata Service Principal**: Use a Teradata service principal for secret-based authentication. Enter the client ID and client secret.
-   **Bearer Token**: Use JWT-based authentication. Attach or paste the private key and JWS certificate, and enter the client ID.
-   **Access Token**: Use an OAuth entity profile. Select the OAuth entity profile, then select the OAuth integration type \(**System** or **Personal**\). For the Personal option, select **Get OAuth Token** to open the authentication flow in a new browser tab and sign in.

Before you use the Access Token credential type, create a record in the Application Registries \[oauth\_entity\] table with an OAuth entity profile for your data source or identity provider. For details, see [Use a third-party OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/web-services/t_UseAThirdPartyOAuthProvider.md).

 For field descriptions, see [Teradata authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/teradata-authentication-method-fields-zcc.md).

</td></tr></tbody>
</table>5.  Select **Connect**.


## Result

A test connection is made to the external data source, verifying that the connection details are correct and the data source is accessible.

## What to do next

If the connection succeeds, configure data steward access on the **Access Control** tab. See [Manage access to an established connection using roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-access-connection-zcc.md).

If the connection fails, verify the connection details with your data source administrator and try again.

**Related topics**  


[Teradata authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/teradata-authentication-method-fields-zcc.md)

