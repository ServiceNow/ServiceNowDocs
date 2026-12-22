---
title: Delete a policy
description: Remove a policy you no longer need.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-delete-policy.html
release: brazil
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Explicit Block, Gate, Threat Response, delete]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Delete a policy

Remove a policy you no longer need.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

A policy has no pause or disable state. You must delete the policy to end enforcement. While the changes from publishing a Gate policy are still being applied, you can't delete it. On the policy page, **Delete** is unavailable until they finish; reload the page to try again.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Find the policy you want to remove.

3.  Select **Delete** in one of the following ways:

    -   On the Policies list, select **Delete** from the policy's More actions menu.
    -   Open the policy and select **Delete**.
4.  In the confirmation dialog box, select **Delete**.

    Deleting a policy can't be undone. Activity from the deleted policy stays available in the **Enforcement activity** tab.


## Result

What happens next depends on the policy type.

-   **Threat Response**

    The policy stops responding to new detections. An agent it already took offline stays offline; reinstate it separately from Security. For details, see [Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md).

-   **Gate**

    Access is restored at every enforcement point the policy applied to. If the block can't be fully lifted, the policy stays active and you can try again.


