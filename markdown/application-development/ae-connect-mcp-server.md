---
title: Connect Autonomous Engineer to a supported MCP server
description: Connect a supported MCP server to Autonomous Engineer to access external tools and resources when planning and implementing apps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-connect-mcp-server.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Autonomous Engineer, MCP, Model Context Protocol, external tools, connections]
audience: programmer
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Connect Autonomous Engineer to a supported MCP server

Connect a supported MCP server to Autonomous Engineer to access external tools and resources when planning and implementing apps.

## Before you begin

Before you can enable an MCP server in Build Agent and Autonomous Engineer, a user with the sn\_ai\_governance.ai\_steward role must approve it as an AI asset in Super Intelligence Control Tower. An administrator without this role can't approve the server. Each MCP server requires this approval, regardless of whether the server is enabled by default. For the approval steps, see [Onboard MCP server approval playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-onboard-mcp-server-approval-playbook.md).

You must have Connect Hub installed.

See [MCP connections and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-mcp-connections.md) for a list of supported MCP servers and additional details, like the end-to-end-flow.

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **App Development** &gt; **ServiceNow Studio**.

2.  Select the Chats icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel to open Build Agent.

3.  Select the Settings icon \[Omitted image "ba-settings-icon.png"\] Alt text: in the Build Agent chat panel.

    \[Omitted image "ba-settings-panel-1.png"\] Alt text: Build Agent panel showing greeting message and the Settings button

4.  Select the **Enable MCP servers** toggle on the **MCP** tab.

5.  Select the MCP server to enable.

    \[Omitted image "ba-settings-panel-mcp-tab.png"\] Alt text: MCP tab of the Settings panel with the Enable MCP servers and ATF Cloud runner toggles turned on.

    **Note:** If the MCP server isn't available, authenticate the connection first. Navigate to **All** &gt; **IntegrationHub** &gt; **Personal Authentication** &gt; **Personal Integrations**. This task requires the sn\_personal\_auth.personal\_auth\_user role. For more information, see [Using the Personal Authentication dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/integrate-applications/personal-auth-dashboard.md).

6.  Select **Allow** in the confirmation dialog.

    You must do this only for the initial connection.

7.  View the list of available tools that you can call for each MCP server by expanding the server name.

    \[Omitted image "ba-mcp-list-tools.png"\] Alt text: MCP Servers panel showing available tools.


## Result

After you authenticate the connection, Autonomous Engineer can use the tools from the MCP server during planning and implementation.

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

