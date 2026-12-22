---
title: AI asset overview
description: View a summary of an AI asset and what it still needs to be fully governed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/reviewing-ai-asset-status.html
release: australia
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 13
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# AI asset overview

View a summary of an AI asset and what it still needs to be fully governed.

The **Overview** tab of an asset record shows what the asset is, the steps left to bring it under governance, the work that needs attention, its governance scores, the value it delivers, and how it connects to other AI assets. The cards on the tab depend on the asset type and on whether the asset is managed.

## Key benefits

-   See an overview of an AI asset and take the next governance step from the asset journey.
-   Act on the recommendations and tasks for this asset without leaving the record.
-   Spot governance strengths and weaknesses from the asset's compliance, risk, security, quality, and safety scores, compared with the previous period.
-   Track the AI actions, time, money, and net returns the asset delivers.
-   Trace how the asset connects to the models, prompts, datasets, and tools around it.

To act on the asset, such as moving it to managed or creating a change request, use the actions in the record header. For more information, see [Taking action on an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/reviewing-ai-asset-status.md).

\[Omitted image "disc-asset-overview.png"\] Alt text: The Overview tab on an AI asset record, showing the asset brief, action items that need attention, governance and insights, and value and engagement widgets.

## Reviewing the asset brief

Get a quick read on an asset and its governance progress from the **Asset brief** card at the top of the tab. The card shows the asset's description and its asset journey.

Give every asset a clear description that people can find and trust. When an AI system, AI model, or MCP server has no description, select **Generate description using Otto**. Review the suggestion, and then select **Accept**, or open the menu next to it to edit or reject the text. Accepted text becomes the asset's description. If the AI-generated enrichment skill is turned off, a dialog asks you to have your administrator turn it on in AI Admin Center.

Bring the asset under governance step by step with the asset journey. The journey shows how many steps are complete and suggests the next best action, with a button that takes you to where you complete it. Select **Show all steps** to see every step.

The steps vary by asset. A step appears only when it applies to the asset and to your instance, and only when you can act on it. Every step except **Manage asset** stays locked until the asset is managed, and some steps also wait until asset onboarding is complete. If a step doesn't apply yet, select **Skip** to move to the next one. A skipped step stays in the step list, where you can select it later.

|Step|Description|
|----|-----------|
|**Manage asset**|Activate governance for the asset so that its risk, compliance, security, quality, and value are tracked. For more information, see [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-asset-to-managed-from-record.md).|
|**Enrich asset data**|Review the values proposed for the fields that are empty on the asset's record, and accept, edit, or reject them. For more information, see [Enriching asset data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/inventory-intelligence-agent.md).|
|**Complete asset onboarding**|Work through the onboarding playbook on the **Lifecycle** tab. For more information, see [Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-lifecycle-newexperience.md).|
|**Review and issue passport**|Review an agentic AI system's passport and then issue it, so that the system is governed the same way in every environment it runs in. Appears for agentic AI systems only. For more information, see [AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md).|
|**Set up cost and value**|Set up value templates and cost so you can see the value and net return the asset delivers. Appears for AI systems only. For more information, see [Viewing templates associated with an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/measuring-ai-asset-value-templates.md).|
|**Set up security**|Review the security settings that detect threats to the asset, such as prompt injection and unauthorized data access. Appears for AI systems only. For more information, see [Governing AI asset security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-ai-asset.md).|

## Viewing items that need attention

See the recommendations, tasks assigned to you, and unassigned tasks that apply to this specific asset, and act on them without leaving the record, in the **Needs attention** list. Recommendations, tasks assigned to you, and unassigned tasks are organized into **Recommendations**, **Assigned to you**, and **Unassigned** sub-tabs. Confirm that a recommendation is accurate and aligns with your needs before acting on it. Select **See all Recommendations in Activity Center** to review work that applies to other assets. For more information about how recommendations differ from lifecycle tasks and how they're generated, see [Recommendations and AI insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-recommendations-ai-insights.md).

For an unmanaged asset, the **Needs attention** card is locked until you move the asset to managed. The card doesn't appear on domain-separated instances.

## Reviewing governance and insights

See how well an asset is governed, and whether that's improving, from the **Governance and Insights** card. Tiles show the asset's compliance score, risk score, security score, quality score, safety score, and average latency, each compared with the previous period. Choose the period from the card's date range. Select a tile to open the tab that the score comes from, such as **Risk &amp; compliance**, **Security**, or **Monitor**.

Tiles appear only for the areas that apply to the asset, and a tile without data shows **No data yet**. The card doesn't appear for prompts. For an unmanaged asset, the card is locked, and you can select **Move to managed** from it. For more information, see [Governing AI asset risk and compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-airc-ai-asset.md), [Governing AI asset security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-ai-asset.md), and [Monitoring an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-asset-monitor.md).

## Tracking asset value

Track the work an asset does and the return it delivers from the **Value &amp; engagement** card, which appears next to the **Governance and Insights** card for managed assets. The card has its own date range.

-   **Total AI actions**

    The number of AI actions the asset completed in the selected period.

-   **Hours saved**

    The time the asset saved people in the selected period.

-   **Money saved**

    The estimated cost savings from the asset in the selected period.

-   **Net AI returns**

    The value the asset delivered minus what it cost to run, in the selected period.


A tile that needs a value template shows **Set up value template**, which opens the value and cost settings. For more information, see [Viewing value metrics for an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/measuring-ai-asset-value-engagement.md) and [Viewing templates associated with an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/measuring-ai-asset-value-templates.md).

## Tracing asset relationships

See what an asset depends on and what depends on it from the **Asset relationship map**. The map shows the related models, prompts, datasets, and tools, grouped by relationship type, and you can collapse or expand each group. To open the full-page map, expand the card. For more information, see [Trace the relationships between AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-trace-relationships.md).

## Confirming key details

Confirm what an asset is and who manages it from the **Key details** card. By default, the card shows the asset's version, provider, source system, the user who manages it, and when it was last updated. Select the arrow on the card to open the **Details** tab, where you can edit these values and review the asset's full metadata. For more information, see [Managing AI asset details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-asset-details.md).

## Reviewing use and purpose

An AI system's risk classification comes from how it's used. When automated risk classification is set up, a risk assessment scores the system's use and purpose, such as how autonomous it is, how much human oversight it has, and what data it uses, and it reassesses the system each time its use and purpose is updated. The **Use &amp; purpose** card shows the answers behind the classification in the record header, so you can check that they still match how the system is used. Until the system is assessed, its risk classification shows **To be determined**.

When an AI system has no use and purpose yet, the card shows **Set risk classification**. You describe the system's use and purpose on the **Details** tab. For more information, see [Update the use and purpose of an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-update-use-purpose.md). The card appears for AI systems only.

## Reviewing external registrations

Check where an AI agent is registered outside ServiceNow from the **External registries** card. The card shows whether the agent is publishable and lists each registration with its registry, status, registration ID, and last status update. The card appears for AI agents built in AI Agent Studio. For more information, see [External Registries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/external-registries.md).

## Taking action on an AI asset

Act on an asset from the buttons and the **Actions** menu in the record header. The actions available depend on the asset's type, its management and lifecycle state, and your role.

-   **__Move to Managed__**

    Brings an unmanaged asset into governance, and can start its onboarding review and evaluation at the same time. It's the primary header button for an unmanaged asset, and it requires the sn\_ai\_governance.ai\_steward role. For more information, see [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-asset-to-managed-from-record.md).

-   **__Move to Unmanaged__**

    Removes a managed asset from governance workflows while keeping it in the inventory. For more information, see [Move an AI asset to unmanaged](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-asset-to-unmanaged-from-record.md).

-   **__Turn on evaluation__ or __Turn off evaluation__**

    Starts or stops evaluation scoring for a managed agentic AI asset. Historical scores are kept when you turn evaluation off. For more information, see [Evaluating AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-evaluating-ai-assets.md).

-   **__Enrich data__**

    Opens the values proposed for a managed asset's empty fields, so you can accept, edit, or reject them. For more information, see [Review proposed enrichments for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-proposed-enrichments-asset.md).

-   **__Mark as publishable__ or __Mark as unpublishable__**

    Controls whether a deployed, approved AI agent from AI Agent Studio can be published to external registries. For more information, see [External Registries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/external-registries.md).

-   **__Review and issue passport__**

    Opens an agentic AI system's passport for review, where you issue it so that the system is governed the same way in every environment it runs in. Start it from the **Review and issue passport** step in the asset journey or from the **Passport** tab. For more information, see [AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md).

-   **__Deactivate Agent__ or __Reinstate Agent__**

    Deactivate a managed AI agent directly from its asset record using AI agent containment with kill switch protocol. For more information, see [Deactivate a managed AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-contain-managed-asset.md).

    After you deactivate an agent, the same menu offers **Reinstate Agent**.

-   **__Create change request__ or __Create offboarding request__**

    Opens a request to change or retire a deployed, approved managed asset that you manage. Change requests apply to AI systems, AI models, and datasets, and offboarding requests also apply to MCP servers. For more information, see [Create change requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-ai-asset-change-request-newexperience.md) and [Create offboarding requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-ai-asset-offboarding-request-newexperience.md).


-   **[Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-asset-to-managed-from-record.md)**  
Bring an AI asset under governance from its asset record, and start its onboarding review and evaluation at the same time.
-   **[Move an AI asset to unmanaged](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-asset-to-unmanaged-from-record.md)**  
Stop governing an AI asset that no longer needs oversight, while keeping it in the inventory.
-   **[Review proposed enrichments for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-proposed-enrichments-asset.md)**  
Fill the gaps in the record of the AI asset that you're working on by reviewing the values proposed for its missing fields.
-   **[Trace the relationships between AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-trace-relationships.md)**  
Identify the AI assets that depend on or feed into a specific AI asset to assess the impact of a planned change, investigate an unexpected evaluation score, or respond to an audit question about how data and models flow through your AI inventory.
-   **[Add or remove related AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-add-remove-relationships.md)**  
Keep an AI asset's relationships accurate by adding the assets that it depends on from your AI asset inventory, or by removing relationships that no longer apply.
-   **[Recommendations for your AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/recommendations-aisteward-newexperience.md)**  
Recommendations for AI assets are automatically generated in Super Intelligence Control Tower for you to review and act on.
-   **[Deactivate a managed AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-contain-managed-asset.md)**  
Deactivate a managed AI agent directly from its asset record using kill switch protocol, even if the agent has no associated security event.

**Parent Topic:**[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-managing-ai-assets.md)

