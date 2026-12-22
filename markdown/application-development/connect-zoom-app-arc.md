---
title: Connect Arc to Zoom with your own Zoom app
description: If Zoom isn't listed in ServiceNow Arc, add it yourself with a Zoom OAuth app that you create.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/connect-zoom-app-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [Zoom, Zoom app, OAuth, Add Custom Server, client ID]
breadcrumb: [Zoom in Arc, Extend ServiceNow Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Connect Arc to Zoom with your own Zoom app

If Zoom isn't listed in ServiceNow Arc, add it yourself with a Zoom OAuth app that you create.

## Before you begin

-   You need a licensed Zoom account. For the Zoom settings each feature needs, see [Zoom in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/zoom-arc.md).
-   You can create apps in the Zoom App Marketplace.
-   Your administrator allows custom MCP servers. If you don't see **Add Custom Server** in Arc, your administrator has turned them off.

Role required: sn\_app\_arc.user

## Procedure

1.  In the Zoom App Marketplace, go to **Develop** &gt; **Build App**, and create a user managed **General App**.

2.  In Arc, navigate to **Settings** &gt; **MCP Servers**, and select **Add Custom Server**.

    The form shows a callback URL.

3.  In your Zoom app, add the callback URL as the **Redirect URL for OAuth**, and to the **OAuth allow list**.

4.  In your Zoom app, add the scopes for the features you want to use.

    For the scope each tool needs, see the [Zoom MCP server documentation](https://developers.zoom.us/docs/mcp/zoom/).

5.  Copy your app's **Client ID** and **Client Secret**.

6.  In the **Add Custom Server** form in Arc, fill in the fields.

    |Field|Value|
    |-----|-----|
    |Server Name|`Zoom`|
    |Transport|**HTTP / SSE**|
    |Server URL|`https://mcp.zoom.us/mcp/zoom/streamable`|
    |OAuth Client ID|The client ID from your Zoom app.|
    |OAuth Client Secret|The client secret from your Zoom app.|
    |Authorization URL and Token URL|Leave empty. Arc finds them automatically.|

7.  Select **Add &amp; Connect**.

    The Zoom sign in page opens in your browser.

8.  Sign in to Zoom, and select **Allow**.

    The Zoom server shows as connected in Arc.


## What to do next

To stop Arc from using Zoom, disconnect it in **Settings** &gt; **MCP Servers**, and then remove your app in the Zoom App Marketplace.

**Parent Topic:**[Zoom in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/zoom-arc.md)

