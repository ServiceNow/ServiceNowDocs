---
title: Review proposed enrichments across your inventory
description: Fill the gaps in many AI asset records in one session by working through the values proposed for missing fields across your managed assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/review-proposed-enrichments-inventory.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [Enriching asset data, Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Review proposed enrichments across your inventory

Fill the gaps in many AI asset records in one session by working through the values proposed for missing fields across your managed assets.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Enrich asset data**.

    The option shows how many proposals are waiting for review, and it appears only when there are proposals to review.

3.  To review the proposals for one asset type, select its tab.

    Tabs appear only for asset types that have proposals waiting. For AI systems, AI models, and MCP servers, the **Inventory data completeness** metric changes to cover that asset type.

4.  To narrow the list, select the **Refine list** icon, choose your filters, and then select **Apply**.

    You can filter by confidence level, or by a proposed vendor, department, or managing user. To find proposals for a specific asset, select the **Search** icon and enter the asset's name.

5.  For each proposed enrichment, review the proposed values.

    To see where each value came from, select **Rationale**. The confidence level shows how reliable the proposed values are likely to be.

6.  To check the asset before you decide, select **Go to AI asset**.

    The asset's record opens, with its proposals in the Enrich asset data panel.

7.  Act on each proposed enrichment.

    -   To save the proposed values, select **Accept**.
    -   To change a value first, open the menu next to **Accept**, select **Edit fields manually**, update the values, and then select **Save edits**.
    -   To leave the asset unchanged, open the menu next to **Accept** and then select **Reject**.
8.  To accept every proposal on the selected tab at once, select **Accept all**, and then select **Yes**.

    To reject them all instead, open the menu next to **Accept all** and then select **Reject all**.


## Result

The values that you accepted are saved to the asset records, and the reviewed proposals move to the enrichment history.

## What to do next

To undo an accepted proposal, open the menu in the enrichment panel, select **History**, and then select **Revert** on the proposal. For more information, see [Enriching asset data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/inventory-intelligence-agent.md).

