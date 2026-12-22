---
title: Activate an agentic AI asset
description: Activate an existing agentic AI asset, such as a default AI agent or agentic workflow installed with ServiceNow AI applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/activate-aia-new.html
release: australia
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [activate ai agent, activate agentic workflow, activate ai agent studio, turn on ai agent, turn on agentic workflow, turn on ai agent studio]
breadcrumb: [AI Agent Studio, Enable AI experiences]
---

# Activate an agentic AI asset

Activate an existing agentic AI asset, such as a default AI agent or agentic workflow installed with ServiceNow AI applications.

## Before you begin

Role required: sn\_aia.admin

## About this task

Agentic AI assets must be activated before you can use them. After they are activated, you can set the channels where users can invoke them or triggers to run them automatically under certain conditions.

By default, agentic AI assets installed with ServiceNow applications and ServiceNow Otto must be activated before they can be used.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the tab based on the type of asset you need to activate.

3.  Select the agentic AI asset to open the node map view.

    You can use the keyword search or list filtering to help locate the specific asset.

    The node map shows the underlying AI agents and tools.

4.  Select **Activate**.

    \[Omitted image "aia-activate-node-view.png"\] Alt text: Node map of an AI agent with the "Activate" button highlighted

    Selecting **View** on any node opens the setup where you can make edits. The types of edits available depend on whether the asset is custom or part of a ServiceNow AI application. You may need to change your current scope to make edits to certain assets.

    After you make edits, you can select **Activate** in the setup page.

    \[Omitted image "aia-activate-setup-view.png"\] Alt text: Setup settings of an AI agent with the "Activate" button highlighted

5.  Select **Save** to save your changes.


## What to do next

After activating your agentic AI asset, you must add channels or triggers to use them.

If you want the asset to be available via chat, enable the ServiceNow Otto panel, Otto assistants, or both as channels of access. Users can't invoke activated agents without enabled channels. See [Select channels for an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aia-new.md) and [Select channels for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) for the procedure.

If your asset is a voice agent, you can associated it with an Otto voice assistant in the **Channels** section of the voice agent setup view.

If you would rather invoke the asset automatically under certain conditions, you can set a trigger. See [Add a trigger to an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aia-new.md) or [Add a trigger to an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aia-new.md).

