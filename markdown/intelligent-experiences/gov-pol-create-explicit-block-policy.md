---
title: Create a Gate policy
description: Stop a user or a department from using a specific AI agent, model, or domain.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/gov-pol-create-explicit-block-policy.html
release: australia
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Explicit Block, Gate, Control Framework, block]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Create a Gate policy

Stop a user or a department from using a specific AI agent, model, or domain.

## Before you begin

To enforce a block on an external system, confirm the corresponding connector is already configured. External systems include cloud AI agents and devices running Agent Client Collector \(ACC\). See [Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring-security-connections.md).

Role required: sn\_ai\_governance.ai\_steward

## About this task

A Gate policy stops a user or a department from using a specific AI agent, model, or domain. Once published, it stays in effect until you delete it; there's no pause or in-between state.

To block an AI agent from using specific tools, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Select **+ Create policy**.

3.  In the Basic info section, enter a name and description of this policy.

4.  In the Policy type field, select **Gate**.

5.  In the Gate section, define who's blocked and what they're blocked from using.

    The options for what to block depend on who the policy applies to. Blocking a model or a domain requires Agent Client Collector \(ACC\) on the devices you want covered.

<table><thead><tr><th align="left" id="d430546e167">

Who

</th><th align="left" id="d430546e170">

Steps

</th></tr></thead><tbody><tr><td id="d430546e176">

**User**

</td><td>

1.  In the Who field, select **User**.
2.  Search for and select the users to block.
3.  In the What field, select what the users are blocked from using.
    -   To block an AI agent, select **AI agent**, then build a condition using a field, an operator, and a value. For example, **Asset** \| **is** \| **Arc Desktop Agent**. To combine multiple conditions, select **and** or **or**, or select **Add group** for another set of conditions. The policy acts only on managed assets that match the conditions. Blocks on an AI agent are enforced for ServiceNow Arc agents only. A policy that names any other agent publishes, but no block is applied to that agent.
    -   To block a model, select **Model**, then enter one or more models in a comma-separated list.
    -   To block a domain, select **Domain**, then enter one or more domains in a comma-separated list.


</td></tr><tr><td id="d430546e243">

**Department**

</td><td>

1.  In the Who field, select **Department**.
2.  Search for and select the departments to block.
3.  In the What field, select what the departments are blocked from using.
    -   To block a model, select **Model**, then enter one or more models in a comma-separated list.
    -   To block a domain, select **Domain**, then enter one or more domains in a comma-separated list.


</td></tr></tbody>
</table>6.  In the Do this field, select **Block the request**.

7.  In the Gate section, add an action.

    An action runs only when the policy blocks an attempt, not when you publish the policy.

    1.  Select **+ Add action**.

    2.  Select **Notify**.

    3.  Search or enter the user to notify.

8.  Review the policy summary, then select **Publish**.

9.  In the confirmation dialog box, select **Publish**.


## Result

The policy takes effect at every enforcement point it applies to. If enforcement depends on an agent installed on a device, such as ACC, the block takes effect when the policy syncs to that device.

## What to do next

Confirm the policy is working as expected by reviewing the policy enforcement activity. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

To change who or what a published policy blocks, edit it. For details, see [Edit a Gate policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-edit-explicit-block-policy.md). Alternatively, clone the policy to try a variant without changing the original, then delete the original once your clone is confirmed working, if you no longer need it. For details, see [Clone a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-clone-policy.md).

