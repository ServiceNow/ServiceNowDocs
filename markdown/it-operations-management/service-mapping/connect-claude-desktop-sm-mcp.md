---
title: Connect Claude Desktop to the Service Mapping MCP Server
description: Add the Service Mapping MCP Server as a custom connector in Claude Desktop so you can query service instance data from your ServiceNow instance in natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/connect-claude-desktop-sm-mcp.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-05-20"
reading_time_minutes: 3
keywords: [Claude Desktop, MCP Server, Service Mapping, connect, OAuth, ITOM, Now Assist, CMDB]
breadcrumb: [Service Mapping MCP tools, AI in Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Connect Claude Desktop to the Service Mapping MCP Server

Add the Service Mapping MCP Server as a custom connector in Claude Desktop so you can query service instance data from your ServiceNow® instance in natural language.

## Before you begin

Before connecting Claude Desktop to the Service Mapping MCP Server, confirm the following requirements are met.

-   Claude Desktop is installed on your computer.
-   You have a Claude account with permission to add custom MCP connectors. If your organization manages Claude through an Enterprise or Team plan, verify that custom connectors are enabled in your organization's settings.
-   The Service Mapping MCP Server is active, and you have the following details:

    -   MCP Server URL
    -   OAuth Client ID
    -   OAuth Client Secret
    For more information, see: [Activate the CMDB MCP Server for Service Mapping tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/activate-sm-mcp-server.md)

-   Verify that you have the required role configuration. For more information, see [Configure roles for the Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/sm-mcp-config-role-hierarchy.md).

    Role required: sn\_sm\_gen\_ai.sm\_mcp\_user

    \[Omitted image "sm-mcp-roles-sep26.png"\] Alt text: sn\_sm\_gen\_ai.sm\_mcp\_admin contains sn\_sm\_gen\_ai.sm\_mcp\_user and service\_mapping\_admin. sn\_sm\_gen\_ai.sm\_mcp\_user contains service\_mapping\_user and sn\_mcp\_server.viewer.


## About this task

Claude Desktop supports custom MCP connectors that let Claude query external data sources on your behalf. After you add the Service Mapping MCP Server as a connector and authorize it with your ServiceNow credentials, Claude can call the Service Mapping MCP tools according to the prompt.

For detailed information, see [Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-mcp-server.md)

## Procedure

1.  Open Claude Desktop on your computer.

2.  Open **Settings**.

3.  Select the **Connections** tab.

4.  Select **Add custom connector**.

5.  Fill in the connection details on the form.

    1.  In the **Name** field, enter a name for the connector, for example `ServiceNow Service Mapping`.

    2.  In the **Remote MCP server URL** field, enter the MCP Server URL.

    3.  Select **Advanced settings**.

    4.  In the **OAuth Client ID** field, enter the Client ID.

    5.  In the **OAuth Client Secret** field, enter the Client Secret.

6.  Select **Add**.

7.  Complete the authorization in the browser.

    1.  If prompted, enter your ServiceNow® user name and password and select **Log In**.

    2.  Review the requested permission scope and select **Allow**.

    The browser displays: Claude connected successfully. Close the browser window and return to Claude Desktop.

8.  Verify the connection.

    1.  Open a new chat in Claude Desktop.

    2.  Enter a test prompt, for example: `Use the get_all_application_service_names tool to list all application services.`

        For more information about the prompts, see [Service Mapping MCP tools reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/sm-mcp-tools.md).

        Claude returns a list of service instance names from your ServiceNow® instance.

9.  Confirm that the Service Mapping MCP tools appear.

    1.  In the same chat, enter: `List the tools available from the ServiceNow Service Mapping connector.`

        Claude lists the available tools. A user with the sn\_sm\_gen\_ai.sm\_mcp\_admin role sees all six: get\_all\_application\_service\_names, get\_all\_application\_services\_for\_a\_server, get\_application\_service\_topology, get\_server\_impact\_graph, get\_unmapped\_topology, and create\_top\_down\_application\_service.

    If no tools appear, verify the **Auth scope** on the inbound integration. For the steps, see [Activate the CMDB MCP Server for Service Mapping tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/activate-sm-mcp-server.md).


## Result

Claude Desktop is connected to the Service Mapping MCP Server. In any new chat, you can ask questions about your service instances in natural language and Claude will query your ServiceNow® instance using the available tools.

## What to do next

For the full list of available tools, input parameters, example queries, and usage guidelines, see [Service Mapping MCP tools reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/sm-mcp-tools.md).

**Parent Topic:**[Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-mcp-server.md)

