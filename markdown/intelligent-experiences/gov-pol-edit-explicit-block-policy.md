---
title: Edit a Gate policy
description: Change who a Gate policy blocks, what they're blocked from using, or its actions, without recreating the policy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-edit-explicit-block-policy.html
release: brazil
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Explicit Block, Gate, edit]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Edit a Gate policy

Change who a Gate policy blocks, what they're blocked from using, or its actions, without recreating the policy.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

Narrow or widen an existing block by editing the policy instead of replacing it. Editing keeps the same policy record, along with its enforcement history. Publishing an edit lifts the block that the previous version applied and enforces the edited policy. While the changes from publishing a Gate policy are still being applied, you can't edit it. On the policy page, **Edit** is unavailable until they finish; reload the page to try again.

To edit a policy that blocks tools for an AI agent, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Find the Gate policy you want to edit.

3.  Select **Edit** in one of the following ways:

    -   On the Policies list, select **Edit** from the policy's More actions menu.
    -   Open the policy and select **Edit**.
4.  Update the policy name or description.

5.  In the Gate section, update who's blocked.

    Change the type between **User** and **Department**, remove a selection, or search for another one.

6.  In the Gate section, update what they are blocked from using.

    For an AI agent, adjust the field, operator, or value of each condition, or add and remove conditions. For a model or a domain, update the comma-separated list.

7.  In the Gate section, add, remove, or update actions.

8.  Review the policy summary, then select **Publish**.

9.  In the confirmation dialog box, select **Publish**.


## Result

The policy takes effect with your changes at every enforcement point it applies to. Enforcement activity from before the edit stays available in the **Enforcement activity** tab.

## What to do next

Confirm the policy is working as expected by reviewing policy enforcement activity. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

To try a variant of a policy without changing what's already published, clone it instead of editing it. For details, see [Clone a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-clone-policy.md).

