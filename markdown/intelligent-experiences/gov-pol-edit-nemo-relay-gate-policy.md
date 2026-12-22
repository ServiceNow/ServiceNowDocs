---
title: Edit a NeMo Relay policy
description: Change the AI agent or the blocked tools in a NeMo Relay Gate policy, without recreating the policy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-edit-nemo-relay-gate-policy.html
release: brazil
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Gate, NeMo Relay, tools, edit]
breadcrumb: [Managing NeMo Relay policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Edit a NeMo Relay policy

Change the AI agent or the blocked tools in a NeMo Relay Gate policy, without recreating the policy.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

The `sn_ai_policy_fwk.nemo_relay.enabled` system property is set to `true`. For details, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).

## About this task

Narrow or widen an existing tool block by editing the policy instead of replacing it. Editing keeps the same policy record, along with its enforcement history. While the changes from publishing the policy are still being applied, you can't edit it. On the policy page, **Edit** is unavailable until they finish; reload the page to try again.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Find the Gate policy that blocks tools for the AI agent that you want to change.

3.  Select **Edit** in one of the following ways:

    -   On the Policies list, select **Edit** from the policy's More actions menu.
    -   Open the policy and select **Edit**.
4.  Update the policy name or description.

5.  In the Gate section, select a different AI agent.

    Changing the AI agent removes any selected tools that the new agent doesn't use.

6.  In the Gate section, add or remove tools.

    The list shows the tools recorded for the selected AI agent in inventory.

7.  Review the policy summary, then select **Publish**.

8.  In the confirmation dialog box, select **Publish**.


## Result

NeMo Relay applies your changes after it retrieves the updated policy. Enforcement activity from before the edit stays available in the **Enforcement activity** tab.

## What to do next

To confirm that the updated policy reached NeMo Relay, review the policy enforcement activity. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

