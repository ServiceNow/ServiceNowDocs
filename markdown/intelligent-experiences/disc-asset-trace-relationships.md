---
title: Trace the relationships between AI assets
description: Identify the AI assets that depend on or feed into a specific AI asset to assess the impact of a planned change, investigate an unexpected evaluation score, or respond to an audit question about how data and models flow through your AI inventory.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-asset-trace-relationships.html
release: australia
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
keywords: [asset relationship map, asset map, dependencies, related AI assets, change impact, indirect discovery, sub-agents]
breadcrumb: [AI asset overview, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Trace the relationships between AI assets

Identify the AI assets that depend on or feed into a specific AI asset to assess the impact of a planned change, investigate an unexpected evaluation score, or respond to an audit question about how data and models flow through your AI inventory.

## Before you begin

**Note:** Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can view relationships for any asset but can update relationships only on unmanaged assets that they own.

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward

## About this task

The asset relationship map shows the current AI asset at the center, with connected AI assets arranged around it. Connected assets are grouped by category: AI models, AI prompts, business applications, configuration items, evaluation datasets, inputs and outputs, sub AI systems, and tools.

When Super Intelligence Control Tower discovers an AI system through indirect discovery, the map shows the sub-agents that the system calls. Each sub-agent is an AI system with its own record and its own map, which shows the models, tools, and prompts that the sub-agent uses. The map is complete after full discovery runs, which happens when the next trace from the AI system arrives after its first trace. To see what indirect discovery found, you can open the AI system that sent the traces to view its sub-agents, and then open a sub-agent to see the models, tools, and prompts that it uses. See [Discovering AI assets through indirect discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-discovering-trace-connectors.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  Select the name of the AI asset whose relationships you want to trace.

3.  On the **Overview** tab, find the **Asset relationship map**.

4.  To show or hide the assets in a category, select the category's node.

5.  To see the related assets as lists, select the list view icon, and then select a category.

6.  To return to the graph, select the graph view icon.

7.  To see the full map on its own page, select the expand icon.

    The full-page map shows every category open. To return to the **Overview** tab, select the collapse icon.

8.  View a related asset's record.

    1.  Select the related asset's node on the map.

    2.  In the summary, select **View details**.


## What to do next

Depending on the relationships identified, take one of the following actions:

-   To add or remove a relationship to another asset, see [Add or remove related AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-add-remove-relationships.md).
-   If a related asset will be affected by an upcoming change, create a change request for that asset. See [Create change requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-ai-asset-change-request-newexperience.md)
-   If you're investigating evaluation scores for an AI system, review the **Evaluation** tab on a connected AI model's record to see how that model performs in isolation. See [Monitoring an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-asset-monitor.md).

**Parent Topic:**[AI asset overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/reviewing-ai-asset-status.md)

