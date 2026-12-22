---
title: Enable evaluation for an AI system
description: Start generating quality and safety scores for one or more AI systems by enabling evaluation from the inventory.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-enable-evaluation.html
release: australia
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [Evaluating AI systems, Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Enable evaluation for an AI system

Start generating quality and safety scores for one or more AI systems by enabling evaluation from the inventory.

## Before you begin

Before you enable evaluation for an AI system, complete the following prerequisites:

-   Activate evaluation scoring for the system type.
    -   For ServiceNow AI systems, see [Activate evaluation scoring for ServiceNow AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-monitor-servicenow-ai-system.md).
    -   For external AI systems, see [Activate evaluation scoring for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-monitor-external-ai-system.md).
-   Move the AI system to managed. Only managed AI systems are evaluated, and AI systems that are discovered or that arrive through trace data start as unmanaged. See [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-assets-to-managed.md). You can turn on evaluation at the same time by selecting **Turn on evaluation** in the move dialog box.

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  Enable evaluation for one or more AI systems.

<table><thead><tr><th align="left" id="d182150e159">

Option

</th><th align="left" id="d182150e162">

Steps

</th></tr></thead><tbody><tr><td id="d182150e168">

**Enable evaluation for a single AI system**

</td><td>

1.  Select the AI system's display name to open its asset record.
2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Turn on evaluation**.
3.  In the confirmation dialog box, review the AI system that you selected.
4.  Select **Turn on evaluation** to confirm.


</td></tr><tr><td id="d182150e203">

**Enable evaluation for multiple AI systems**

</td><td>

1.  Select the check box for each AI system that you want to enable evaluation for.
2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Enable evaluation**.
3.  In the confirmation dialog box, review each AI system that you selected and its current state.
4.  Remove any AI system that you don't want to update by selecting X.
5.  Select **Turn on evaluation** to confirm.


</td></tr></tbody>
</table>
## Result

Evaluation is enabled for each AI system that you selected.

-   New evaluation scores appear on the **Monitor** tab of each asset record within minutes.
-   Historical scores for ServiceNow and external systems are saved.
-   You can turn off evaluation for these assets at any time. See [Disable evaluation for an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-disable-evaluation.md).

