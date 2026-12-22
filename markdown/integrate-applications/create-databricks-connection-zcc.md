---
title: Create a Databricks connection
description: Establish a zero copy connection to the Databricks data analytics platform in Zero Copy Connector Hub.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/create-databricks-connection-zcc.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Databricks, Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
---

# Create a Databricks connection

Establish a zero copy connection to the Databricks data analytics platform in Zero Copy Connector Hub.

## Before you begin

You can optimize queries to Databricks by enabling table statistics. Consult your data source admin to confirm whether table statistics are enabled in Databricks before enabling this option in Zero Copy Connector Hub.

Role required: df\_connection\_admin

## About this task

This connector supports personal authentication. For more information, see [Personal authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/personal-auth-zcc.md).

Work with your data source admin to create a connection to Databricks. For additional information about connecting to Databricks, refer to the [Databricks documentation](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-m2m).

## Procedure

1.  Navigate to the available primary connectors in Zero Copy Connector Hub in one of the following ways:

    -   Navigate to **All** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
    -   Navigate to **Admin** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** &gt; **Primary connectors**.
2.  Find the Databricks connector and select **Connect**.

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

Catalog name

</td><td>

Catalog name used for organizing and locating data assets in Databricks.

</td></tr><tr><td>

Connection URL

</td><td>

JDBC URL to establish the connection. For example: `jdbc:databricks://<host>:<port>`

</td></tr><tr><td>

Warehouse or compute path

</td><td>

Databricks warehouse or compute path. For example:`/sql/1.0/warehouses/`

</td></tr><tr><td>

Enable table statistics

</td><td>

Option to enable table statistics. Optimize SQL queries using table statistics by selecting this option. Enabling table statistics allows the system to use estimates of stored data such as row count, distinct values, and data size for enhanced query processing.

**Note:** You must ensure that gathering table statistics is enabled in the data source before selecting this option.

</td></tr></tbody>
</table>4.  Configure the authentication method that you want to use with Databricks.

<table id="choicetable_h3q_4wg_b3c"><thead><tr><th align="left" id="d180277e276">

Option

</th><th align="left" id="d180277e279">

Description

</th></tr></thead><tbody><tr><td id="d180277e285">

**Databricks Service Principal**

</td><td>

Option to use Databricks as the OAuth provider. Select this option if you're using a Databricks service principal for authentication. See [Databricks authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/databricks-authentication-method-fields-zcc.md) for the specific fields \(OAuth client ID, OAuth secret\).

</td></tr><tr><td id="d180277e304">

**Azure Service Principal**

</td><td>

Option to use Azure Entra ID as the OAuth provider. Select this option if you're using an Azure managed service principal for authentication. This option requires a trust relationship between Databricks and Azure Entra ID. See [Databricks authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/databricks-authentication-method-fields-zcc.md) for the specific fields \(OAuth client ID, Azure tenant ID, OAuth secret\).

</td></tr><tr><td id="d180277e323">

**Access Token**

</td><td>

Option to use a pre-configured OAuth entity profile, with either a shared \(**System**\) or per-user \(**Personal**\) integration type. See [Databricks authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/databricks-authentication-method-fields-zcc.md) for the specific fields \(OAuth entity profile, OAuth integration type\).

 Before you use the Access Token credential type, create a record in the Application Registries \[oauth\_entity\] table with an OAuth entity profile for your data source or identity provider. For details, see [Use a third-party OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/web-services/t_UseAThirdPartyOAuthProvider.md).

</td></tr></tbody>
</table>5.  Select **Connect**.


## Result

A test connection is made to the external data source, verifying that the connection details are correct and the data source is accessible.

## What to do next

If the connection succeeds, configure data steward access on the **Access Control** tab. See [Manage access to an established connection using roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-access-connection-zcc.md).

If the connection fails, verify the connection details with your data source administrator and try again.

**Related topics**  


[Databricks authentication method fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/databricks-authentication-method-fields-zcc.md)

