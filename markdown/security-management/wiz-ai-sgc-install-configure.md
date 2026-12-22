---
title: Install the Wiz AI Service Graph Connector
description: Configure the AI Service Graph Connector to connect ServiceNow to Wiz and import AI asset inventory and AI security finding metrics. Set the API URL and enter OAuth credentials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/wiz-ai-sgc-install-configure.html
release: australia
topic_type: task
last_updated: "2026-08-06"
reading_time_minutes: 4
keywords: [Wiz, AI Service Graph Connector, install, configure]
breadcrumb: [AI Service Graph Connector for Wiz, Integrate, Unified Security Exposure Management, Security Operations]
---

# Install the Wiz AI Service Graph Connector

Configure the AI Service Graph Connector to connect ServiceNow to Wiz and import AI asset inventory and AI security finding metrics. Set the API URL and enter OAuth credentials.

## Before you begin

Before you begin, gather the following information from your Wiz tenant:

-   Wiz API endpoint URL: the regional GraphQL API endpoint for your tenant, in the form https://api.&lt;region&gt;.app.wiz.io \(for example, https://api.us80.app.wiz.io\). You can find it in the Wiz portal under **User Settings** &gt; **Tenant**.
-   Client ID: from a Wiz service account that has permission to read your AI resources.
-   Client Secret: from the same Wiz service account that has permission to read your AI resources.
-   OAuth token URL: the Wiz authentication endpoint \(default: https://auth.app.wiz.io/oauth/token\).

The Wiz service account must have permission to read cloud resources \(inventory\) and the read:ai\_security\_findings permission.

Make sure the following applications are installed and active on your instance:

-   Integration Commons for CMDB
-   AI Security Common \(sn\_sec\_ai\_cmn\)
-   AI Control Tower / AI Security and Privacy \(com.snc.ai\_securityandprivacy\). This is needed to publish AI security finding metrics to the AI Control Tower dashboard.

For more information about SCG Central, see:

-   Install a Service Graph Connector from ServiceNow Store in SGC Central
-   Create a connection for a Service Graph Connector in SGC Central

If the application isn't on your instance yet, go to the ServiceNow Store, find the **AI Service Graph Connector for Wiz** application, and install it on your ServiceNow AI Platform instance.

Role required: cmdb\_inst\_admin

## Procedure

1.  Navigate to **All** &gt; **Service Graph Connectors** &gt; **AI Wiz** &gt; **Setup**.

2.  Select **Create Connection** and then select **AI Wiz**.

3.  Fill in the connection and authentication fields.

<table id="table_sbq_zkh_mlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Connection name

</td><td>

Display name for the connection.

</td></tr><tr><td>

Connection URL

</td><td>

Wiz GraphQL API endpoint for your tenant. For example:https://api.us80.app.wiz.io

</td></tr><tr><td>

Client ID

</td><td>

Client ID of the Wiz service account.

</td></tr><tr><td>

Client secret

</td><td>

Client secret of the Wiz service account.

</td></tr><tr><td>

OAuth token URL

</td><td>

Wiz OAuth token endpoint. For example: https://auth.app.wiz.io/oauth/token

</td></tr></tbody>
</table>    **Note:** The connector automatically adds the audience=wiz-api parameter that Wiz requires to the OAuth token request. You don't need to configure it.

4.  Test the connection.

    1.  Navigate to **All** &gt; **Service Graph Connectors** &gt; **Connections**.

    2.  Open the SG-AI-Wiz connection.

    3.  Select **Test Connection** to validate the credentials.

        ServiceNow sends a small request to Wiz and confirms the credentials work.

        If the test fails, check that the Connection URL matches your Wiz tenant region and that the Client ID and Client Secret are correct. The connection record shows a suggestion based on the error returned:

        |Status code|Suggestion|
        |-----------|----------|
        |400|Internal Error.|
        |401 / 403|Check if your credentials are valid.|
        |404|Resource not found or no longer exists.|
        |429|Received too many requests in a given amount of time.|
        |500|Internal server error.|
        |502|The server timed out. Try again later.|
        |503|Service is temporarily unavailable.|

5.  Select **Submit** to save the connection.


## What to do next

After you create the connection, you can set connection properties to control which Wiz projects are imported and activate the import schedules. Connection properties are on the Connection properties tab of the connection record in SGC Central.

|Property|Description|Default|
|--------|-----------|-------|
|Projects|Limits the import to specific Wiz projects. Enter a comma-separated list of Wiz Project IDs or leave it blank to import everything.|\(blank — all projects\)|
|Exclude Projects|Skips specific Wiz projects. Used only when Projects are blank, so everything is imported except the projects you list here.|\(blank\)|

Open your connection from SGC Central and activate the imports you want from its Scheduled Imports. The SG-AI-Wiz Organization import is the parent schedule. Every other import runs as a child of it, right after the parent finishes. The parent schedule is inactive by default. Activate it from the Import Schedules module to start importing data.

|Import schedule|Data|Frequency|
|---------------|----|---------|
|SG-AI-Wiz Organization|Cloud organizations \(parent schedule\)|Daily \(inactive by default\)|
|SG-AI-Wiz AI Agent|AI agents|After the parent schedule|
|SG-AI-Wiz AI Dataset|AI datasets|After the parent schedule|
|SG-AI-Wiz AI Deployment|AI deployments|After the parent schedule|
|SG-AI-Wiz AI Extension|AI extensions|After the parent schedule|
|SG-AI-Wiz AI Guardrail|AI guardrails|After the parent schedule|
|SG-AI-Wiz AI Model|AI models|After the parent schedule|
|SG-AI-Wiz AI Pipeline|AI pipelines|After the parent schedule|
|SG-AI-Wiz AI Security Finding|AI security finding resources|After the parent schedule|
|SG-AI-Wiz AI Service|AI services|After the parent schedule|
|SG-AI-Wiz AI Tool|AI tools|After the parent schedule|
|SG-AI-Wiz MCP Server|MCP servers|After the parent schedule|
|SG-AI-Wiz IDE|IDEs|After the parent schedule|
|SG-AI-Wiz AI Security Metric Findings|AI security findings; publishes AI Control Tower metrics after loading|After the parent schedule|

Load behavior:

-   AI asset imports: The first run is a full load. Later runs are delta loads that only fetch resources updated since the last successful run, tracked by the data source's last run time.
-   AI security findings import: Fetches all findings on every run \(full load\). When Wiz resolves or rejects a finding, the new status is picked up on the next run.
-   Test Load 20 Records: A test load from a data source doesn't move the last run time forward, so it doesn't affect the next delta load.

    The page size for Wiz API requests is 100 records by default.


|Module|Purpose|
|------|-------|
|Setup|Opens SGC Central to create and manage the connection.|
|Data Sources|Lists the data sources installed by this connector.|
|Import Schedules|Lists the import schedules installed by this connector.|
|Connections|Lists the service graph connections for this connector.|

You can open these modules by navigating to **All** &gt; **Service Graph Connectors** &gt; **AI Wiz**.

You need the cmdb\_inst\_admin role to configure the connector. The SGC viewer role gives view-only access.

**Note:** The connector supports one Wiz connection per instance.

**Parent Topic:**[Wiz AI Service Graph Connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/wiz-ai-sgc.md)

