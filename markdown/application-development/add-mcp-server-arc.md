---
title: Add an MCP server for Arc users
description: Make a remote Model Context Protocol \(MCP\) server available to Arc users, so they can connect to it in one step without entering its details themselves.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/add-mcp-server-arc.html
release: brazil
topic_type: task
last_updated: "2026-10-27"
reading_time_minutes: 1
keywords: [MCP server, Arc Connectors, MCP allowlist, grant type, Authorization Code \(PKCE\), Client Credentials]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Add an MCP server for Arc users

Make a remote Model Context Protocol \(MCP\) server available to Arc users, so they can connect to it in one step without entering its details themselves.

## Before you begin

The MCP server's URL and the client ID that Arc uses to authenticate with it must be available. If the server uses the Client Credentials grant type, its client secret and token URL must also be available.

Role required: sn\_app\_arc.admin

## About this task

MCP servers you add appear first in the **Available** list in users' **MCP Servers** settings in Arc, ready to connect. Users can't edit or delete them.

## Procedure

1.  In the navigation filter, enter `sn_app_cowork_connector.list`, and press Enter.

    The **Arc Connectors** list opens.

2.  Select **New**.

3.  In the **Connector ID** and **Display Label** fields, enter an ID, Description and a label..

4.  In the **Connector Type** field, select **MCP Server**.

5.  In the **MCP Server URL** field, enter the server's URL.

6.  In the **Grant Type** field, select how Arc authenticates with the server, and then complete the fields for that grant type.

    -   **None**: Enter the **Client ID**, and optionally the **Scopes**.
    -   **Authorization Code \(PKCE\)**: Enter the **Client ID**, and optionally the **Scopes**.
    -   **Client Credentials**: Enter the **Client ID**, **Client Secret**, and **Token URL**, and optionally the **Scopes** and **Authorization URL**.
7.  In the **Domain** field, select a domain.

8.  Confirm that **Active** is selected, and then select **Submit**.


## What to do next

To stop users from using the server, open its record and clear **Active**. For what users see when they connect, see [Connect ServiceNow Arc to MCP servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/connect-mcp-servers.md).

Zoom MCP is in the **Arc Connectors** list but isn't active by default. To let users connect it, open its record and select **Active**.

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

