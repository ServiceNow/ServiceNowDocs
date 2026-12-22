---
title: Managing your AI asset inventory
description: Use Super Intelligence Control Tower to track every AI system, model, dataset, MCP server, and prompt across your enterprise and control which assets participate in governance, monitoring, and risk workflows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-ai-asset-inventory.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Managing your AI asset inventory

Use Super Intelligence Control Tower to track every AI system, model, dataset, MCP server, and prompt across your enterprise and control which assets participate in governance, monitoring, and risk workflows.

## Key benefits

The AI asset inventory is the central record of AI assets in your organization. Assets that Control Tower discovers or identifies through traces appear here, organized by asset type.

-   Get a complete picture of every AI asset across your organization, including assets discovered automatically and those added manually or through connectors.
-   Control which assets participate in governance, monitoring, and risk workflows by setting management status directly from the inventory list.
-   Focus on what needs attention by filtering the asset list by type, risk classification, lifecycle state, and asset status, and by switching between managed and unmanaged assets.
-   Add assets manually when a connector or trace can't reach them. See [Creating AI assets manually](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/creating-ai-assets-newexperience.md).

For the ways Control Tower adds assets to your inventory automatically, see [Discovering AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-discovering-ai-assets.md).

\[Omitted image "disc-inventory.png"\] Alt text: Example AI asset inventory showing a list of managed AI assets.

## Choosing a list view

View different columns by changing the view. The AI Steward view shows each asset's lifecycle state for day-to-day governance work. The AI Executive view shows how often each asset was used over the last 30 days in place of state, so you can see which assets are in use.

The list opens on the view that matches your role. The AI executive persona starts on the AI Executive view, and every other user starts on the AI Steward view. After you pick a view, the list opens on it on your next visit. Each view keeps its own filters.

Admins can change which columns each view shows.

## AI assets list columns

The asset inventory shows the following columns by default. The State and Usage \(30 d\) columns depend on the list view.

|Column|Description|
|------|-----------|
|Name|The name of the AI asset as registered in Control Tower.|
|Provider|The organization that built the AI asset.|
|Vendor|The company that the asset was purchased from.|
|Status|The governance status of the asset within its current phase.|
|State|The operational state of an AI asset. Appears in the AI Steward view.|
|Usage \(30 d\)|The number of times the AI asset was invoked over the last 30 days. Appears in the AI Executive view.|
|Risk classification|The assessed risk level of an AI asset.|
|Managed by|The team or individual responsible for governing the asset.|

## Required roles

Accessing the AI asset inventory requires the sn\_ai\_governance.aict\_executive, sn\_ai\_asset\_mgmt.ai\_asset\_owner, or sn\_ai\_governance.ai\_steward role.

## Accessing the AI asset inventory

Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

## Filtering the inventory list

Narrow a long inventory to the assets that you need by filtering the list.

-   Select an asset type on the Inventory page to focus on one kind of AI asset: **AI systems**, **AI models**, **Datasets**, **MCP servers**, **Prompts**, or **All**. For descriptions of each type, see [AI asset types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-asset-types.md).
-   The **Refine results** filters match the columns in the list. When a column is added to the list, its filter is added too.
-   Advanced filters start from the conditions that you set in the simple filters. If you switch back to the basic filters, any condition that the simple filters can't show is cleared.
-   Each column can also be filtered on its own.

The first column stays in place when you scroll the list horizontally, so you can always see which asset a row belongs to.

## Adding AI assets

Complete your inventory by adding assets yourself or by setting up automatic sources. Selecting **Add AI asset** lets you enter an asset's details, import assets with connectors, or discover assets through traces. When you enter details yourself, you choose the asset type first. For more information, see [Creating AI assets manually](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/creating-ai-assets-newexperience.md).

Adding AI assets requires the sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward role.

## Finding reusable assets in the marketplace

Check whether another team already published an AI asset you need before you build or register your own. Selecting **Go to Marketplace** opens the marketplace in a new browser tab. The link appears when the AI &amp; Data Marketplace \(sn\_data\_mrktplace\) plugin is active on your instance.

## Reviewing duplicate AI assets

AI asset deduplication can detect assets in your inventory that perform the same function, such as when two teams independently build similar AI agents to solve the same problem. Control Tower surfaces these likely duplicates as a group for an AI steward to review. The AI steward can then confirm the group as true duplicates or dismiss it, before changes are made to relevant asset records. For more information, see [Duplicate AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-duplicates.md).

## Enriching asset data

Fill gaps in asset records with AI-generated suggestions. When suggestions are waiting for review, open the more actions menu and then select **Enrich asset data**. The option shows the number of suggestions and opens a panel where you accept or reject each one. For more information, see [Enriching asset data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/inventory-intelligence-agent.md).

## Managing the status of AI assets

Control whether an AI asset participates in governance workflows by setting its management status. Managed assets are included in lifecycle management, governance, risk classification, value assessment, security, and privacy capabilities. Unmanaged assets are tracked in the inventory but excluded from those workflows. For more information, see [Managed and unmanaged AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-managed-unmanaged.md).

Focus on the assets you govern, or on the candidates for governance, by switching between the **Managed** and **Unmanaged** tabs.

## Managing AI assets in bulk

Classify large numbers of AI assets automatically instead of moving them to managed one at a time by creating automation rules. A rule matches assets against conditions you define, such as asset type or usage patterns, and marks every matching asset as managed at each scheduled run. For more information, see [Managing AI assets in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-bulk-managing-assets.md).

## Managing evaluations

Detect quality and safety regressions in your managed AI assets by enabling evaluation. Evaluation scoring assesses AI interactions against configurable quality and safety metrics and surfaces trends so you can investigate regressions before they affect users. Disable evaluation when an asset no longer needs active scoring; historical scores are retained either way. For more information, see [Evaluating AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-evaluating-ai-assets.md).

