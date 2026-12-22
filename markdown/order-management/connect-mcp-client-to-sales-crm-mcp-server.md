---
title: Connect a MCP client to the Sales CRM MCP server
description: Connect a Model Context Protocol \(MCP\) client to the preconfigured Sales CRM MCP server so that you can use the CRM conversational query agent from the client.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/connect-mcp-client-to-sales-crm-mcp-server.html
release: brazil
topic_type: task
last_updated: "2026-10-21"
reading_time_minutes: 1
keywords: [MCP Server Console, Sales CRM MCP server, MCP client]
breadcrumb: [CRM conversational query, Opportunity Management, Sales automation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Connect a MCP client to the Sales CRM MCP server

Connect a Model Context Protocol \(MCP\) client to the preconfigured Sales CRM MCP server so that you can use the CRM conversational query agent from the client.

## Before you begin

Verify that the MCP Server Console plugins are installed.

Role required: sn\_mcp\_server.viewer

## About this task

The Sales CRM MCP server is preconfigured in MCP Server Console for Sales Customer Relationship Management \(Sales CRM\). You don't have to create a server or add tools.

## Procedure

1.  Verify the Sales CRM MCP server.

    1.  Navigate to **All** &gt; **MCP Server Console**.

    2.  On the **Configuration** tab, select **Servers**.

    3.  Select the **Sales CRM** server.

    4.  Verify that the server is active and that the following tools are added: **Create**, **Lookup**, and **Update**.

    5.  Copy the value in the **Server URL** field.

        You use this URL when you configure the MCP client.

        The server URL has the format `https://*instance*.service-now.com/sncapps/mcp-server/mcp/sn_sales_common_sales_crm`.

2.  Create an OAuth inbound integration for the MCP client.

    For more information, see [Create an OAuth inbound integration for an MCP client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-oauth-inbound-integration-mcp-client.md).

3.  In your MCP client, add the Sales CRM MCP server by using the server URL and OAuth authentication.

    The connection process varies by MCP client. Depending on the client, you might need the client ID and client secret from the OAuth inbound integration. For details, see the documentation for your MCP client.

    **Note:** When the MCP client opens the instance sign-in page, sign in as the user whose roles the client should use. The client acts with that user's roles.


## Result

The MCP client lists the Sales CRM server tools, and you can use the CRM conversational query agent from the client.

