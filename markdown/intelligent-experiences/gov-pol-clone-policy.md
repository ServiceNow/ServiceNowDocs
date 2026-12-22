---
title: Clone a policy
description: Start a new policy using an existing policy as a template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-clone-policy.html
release: brazil
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Explicit Block, Gate, Threat Response, clone]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Clone a policy

Start a new policy using an existing policy as a template.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

Clone a policy when you want to start a new version from an existing one, without changing what's already published. The clone is a separate, independent policy; the original keeps running until you delete it.

For example:

-   Clone a Gate policy when you want to scope the same block to a different set of users or models without changing the original. You can also edit a Gate policy directly; see [Edit a Gate policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-edit-explicit-block-policy.md). Once your clone is confirmed working, delete the original if you no longer need it.
-   Clone a Threat Response policy when you want to test a variant of its threat type, scope, or sensitivity without changing the original. You can also edit a Threat Response policy directly; see [Edit a Threat Response policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-edit-threat-response-policy.md). Once your clone is confirmed working, delete the original if you no longer need it.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Find the policy that you want to clone.

3.  Select **Clone** in one of the following ways:

    -   On the Policies list, select **Clone** from the policy's More actions menu.
    -   Open the policy and select **Clone**.
4.  In the confirmation dialog box, select **Confirm**.

    The policy form opens with a copy of the policy. Nothing is saved until you publish it.

5.  Update the cloned policy's conditions.

6.  Select **Publish**.

7.  In the confirmation dialog box, select **Publish**.


## Result

The policy is cloned with any optional updates that you added. The original policy stays in force.

## What to do next

Once the clone is confirmed working as expected, you can delete the original if it's no longer needed. For details, see [Delete a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-delete-policy.md).

