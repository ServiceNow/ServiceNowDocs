---
title: Connect Sales CRM server to an AI assistant
description: Connect the Sales CRM server to an AI assistant so that the assistant can manage advanced approval tasks directly from your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/connect-CRM-server-to-AI-assistant.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [ServiceNow Otto for Advanced Approval Management, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Connect Sales CRM server to an AI assistant

Connect the Sales CRM server to an AI assistant so that the assistant can manage advanced approval tasks directly from your ServiceNow instance.

## Before you begin

-   The ServiceNow Otto for Advanced Approval Management application is installed. For details, see [Install ServiceNow Otto for Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-advanced-approval-management-ai.md).
-   The Sales CRM server is available with the Sales Common application \(sn\_sales\_common\). Confirm that the Sales CRM server is enabled on your instance by navigating to **All** &gt; **MCP Server Console**. The Sales CRM server must be Active. If you don't see the server or want to create another MCP server, see [Create a Model Context Protocol server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-mcp-server.md).
-   Confirm that the ServiceNow Otto for Advanced Approval Management tools are enabled on your instance by navigating to **All** &gt; **MCP Server Console** &gt; **Tools**. The following MCP tools must be Active \(set to True\):

    -   Approver Actions
    -   Get Approval Details
    -   Get Pending Approvals List
    -   Requestor Actions
    -   Get Quote Details \(this is an MCP tool included with the Quote AI Agent application\)
    The Sales CRM server also includes the Get Approval Preview and Approval Actions tools from an earlier release, which are now deprecated.


Role required: admin or sn\_mcp\_server.admin

## Procedure

1.  Connect the Sales CRM server to your AI assistant.

    For instructions, see [Connecting to an MCP server from an MCP client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/connect-mcp-server-client.md).

2.  Verify the Sales CRM MCP server.

    1.  Navigate to **All** &gt; **MCP Server Console**.

    2.  On the **Configuration** tab, select **Servers**.

    3.  Select the **Sales CRM** server.

    4.  Verify that the server is active and that the following tools are added: **Create**, **Lookup**, and **Update**.

        To use the approval tasks, also verify that the following tools are added: **Get Pending Approvals List**, **Get Approval Details**, **Requestor Actions**, **Approver Actions**, and **Get Quote Details**.

3.  Copy the value in the **Server URL** field.

    You use this URL when you configure the MCP client.

    The server URL has the format `https://*instance*.service-now.com/sncapps/mcp-server/mcp/sn_sales_common_sales_crm`.

4.  Create an OAuth inbound integration for the MCP client.

    For more information, see [Create an OAuth inbound integration for an MCP client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-oauth-inbound-integration-mcp-client.md).

5.  Copy the **Client ID** and **Client secret**.

6.  In your MCP client, add the Sales CRM MCP server by using the server URL and the client ID and client secret that you copied.

    **Note:** When the MCP client opens the instance sign-in page, sign in as the user whose roles the client should use. The client acts with that user's roles.


