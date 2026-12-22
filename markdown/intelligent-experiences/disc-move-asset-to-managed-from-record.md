---
title: Move an AI asset to managed
description: Bring an AI asset under governance from its asset record, and start its onboarding review and evaluation at the same time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/disc-move-asset-to-managed-from-record.html
release: brazil
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [AI asset overview, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Move an AI asset to managed

Bring an AI asset under governance from its asset record, and start its onboarding review and evaluation at the same time.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  On the **Unmanaged** tab, select the asset that you want to update.

3.  Move the asset to managed status using one of the following options.

    -   In the asset record header, select **Move to Managed**.
    -   In the Asset brief on the **Overview** tab, select **Move to managed**.
    -   In the Governance and Insights card on the **Overview** tab, select **Move to managed**.
4.  If the asset has no **Managed by** value, search for and select the user who manages the asset in the **Managed by** field.

    Starting the onboarding review requires a **Managed by** value. If you clear the **Start onboarding review** check box, the field doesn't appear.

5.  Select or clear the **Start onboarding review** check box.

    The check box is selected by default. Starting the onboarding review begins the onboarding playbook for the asset on its **Lifecycle** tab.

6.  Select or clear the **Turn on evaluation** check box.

    The check box appears for Agentic AI assets and is selected by default. Evaluation scores the asset's interactions against quality and safety metrics.

7.  Select **Move to Managed**.


## Result

The asset moves to managed, and the remaining steps in the asset journey unlock. If you started the onboarding review, the onboarding playbook starts on the asset's **Lifecycle** tab.

## What to do next

To move several assets to managed at once, see [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md).

**Parent Topic:**[AI asset overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/reviewing-ai-asset-status.md)

