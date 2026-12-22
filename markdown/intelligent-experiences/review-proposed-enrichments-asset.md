---
title: Review proposed enrichments for an AI asset
description: Fill the gaps in the record of the AI asset that you're working on by reviewing the values proposed for its missing fields.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/review-proposed-enrichments-asset.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [AI asset overview, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Review proposed enrichments for an AI asset

Fill the gaps in the record of the AI asset that you're working on by reviewing the values proposed for its missing fields.

## Before you begin

The asset must be managed. Enrichments are proposed for managed assets only.

Role required: sn\_ai\_governance.ai\_steward

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  On the **Managed** tab, select the name of the asset.

3.  Open the asset's proposed enrichments.

    -   In the Asset brief on the **Overview** tab, select **Review enrichments**.
    -   In the record header, select **Enrich data**.
    -   In the **Needs attention** card on the **Overview** tab, select **Review** on the proposed enrichment recommendation.
4.  Review the proposed values.

    To see where each value came from, select **Rationale**. The confidence level shows how reliable the proposed values are likely to be.

5.  Act on the proposed enrichment.

    -   To save the proposed values, select **Accept**.
    -   To change a value first, open the menu next to **Accept**, select **Edit fields manually**, update the values, and then select **Save edits**.
    -   To leave the asset unchanged, open the menu next to **Accept** and then select **Reject**.

## Result

The values that you accepted are saved to the asset's record, and the reviewed proposal moves to the enrichment history.

## What to do next

To review proposals for other assets, select **All enrichments** in the enrichment panel. For more information, see [Review proposed enrichments across your inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/review-proposed-enrichments-inventory.md).

**Parent Topic:**[AI asset overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/reviewing-ai-asset-status.md)

