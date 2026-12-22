---
title: Remove the Zoom app from Arc
description: Disconnect Zoom in ServiceNow Arc, and remove the app from your Zoom account, so that Arc can no longer access your Zoom data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/remove-zoom-app-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-16"
reading_time_minutes: 1
keywords: [Zoom, disconnect, remove app, Zoom App Marketplace]
breadcrumb: [Zoom in Arc, Extend ServiceNow Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Remove the Zoom app from Arc

Disconnect Zoom in ServiceNow Arc, and remove the app from your Zoom account, so that Arc can no longer access your Zoom data.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

To remove access fully, disconnect Zoom in Arc, and remove the app from your Zoom account.

## Procedure

1.  In Arc, navigate to **Settings** &gt; **MCP Servers**.

2.  On the Zoom server, select **Disconnect**.

    Arc deletes your Zoom sign in from your device.

3.  Sign in to your Zoom account, and go to the Zoom App Marketplace.

4.  Select **Manage** &gt; **Added Apps**, or search for **ServiceNow Arc**.

    If you added Zoom with your own Zoom app, find and remove that app instead.

5.  Select **ServiceNow Arc**, and then select **Remove**.

    Zoom revokes Arc's access.


## Result

Arc can no longer access your Zoom account, and Zoom features stop working in Arc. To use them again, add the app again. For more information, see [Add the Zoom app to Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/add-zoom-app-arc.md).

**Parent Topic:**[Zoom in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/zoom-arc.md)

