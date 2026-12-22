---
title: Disable evaluation for an AI system
description: Stop generating evaluation scores for one or more AI systems by disabling evaluation from the inventory, while preserving all historical score data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/disc-disable-evaluation.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, use]
breadcrumb: [Evaluating AI systems, Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Disable evaluation for an AI system

Stop generating evaluation scores for one or more AI systems by disabling evaluation from the inventory, while preserving all historical score data.

## Before you begin

**Note:** Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can disable evaluations only for assets that they own.

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward

## About this task

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  Disable evaluation for one or more AI systems.

<table><thead><tr><th align="left" id="d179963e109">

Option

</th><th align="left" id="d179963e112">

Steps

</th></tr></thead><tbody><tr><td id="d179963e118">

**Disable evaluation for a single AI system**

</td><td>

1.  Select the AI system's display name to open its asset record.
2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Turn off evaluation**.
3.  In the confirmation dialog box, review the AI system that you selected.
4.  Select **Turn off evaluation** to confirm.


</td></tr><tr><td id="d179963e153">

**Disable evaluation for multiple AI systems**

</td><td>

1.  Select the check box for each AI system that you want to disable evaluation for.
2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Disable evaluation**.
3.  In the confirmation dialog box, review each AI system that you selected and its current state, and optionally remove any AI system that you don't want to update.
4.  Remove any AI system that you don't want to update by selecting X.
5.  Select **Turn off evaluation** to confirm.


</td></tr></tbody>
</table>
## Result

Evaluation is turned off for each AI system that you updated.

-   New evaluation scores stop appearing within a few hours.
-   Historical scores are saved and remain visible on the **Monitor** tab of each asset record.
-   You can re-enable evaluation for these AI systems at any time, as long as they are managed.

## What to do next

To resume scoring, see [Enable evaluation for an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-enable-evaluation.md).

