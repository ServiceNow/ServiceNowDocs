---
title: Create a Threat Response policy
description: Automatically contain an AI agent when a specific threat is detected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/gov-pol-create-threat-response-policy.html
release: australia
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Threat Response, Control Framework, containment]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Create a Threat Response policy

Automatically contain an AI agent when a specific threat is detected.

## Before you begin

Confirm the connector for each AI agent runtime platform you want to cover is active. See [Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring-security-connections.md).

Role required: sn\_ai\_governance.ai\_steward

## About this task

A Threat Response policy watches for a specific threat type. Once conditions matching that type are detected, it automatically contains the affected agent instead of waiting for someone to notice and act.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Select **+ Create policy**.

3.  In the Basic info section, enter a name and description of this policy.

4.  In the Policy type field, select **A threat response**.

5.  In the On threat section, select the threat type the policy watches for, such as **Prompt Injection**.

    For the full list, see [Threat types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-threat-categories.md).

6.  In the On threat section, define which agents the policy covers.

    Build a condition from a field, an operator, and a value, such as a specific agent or a platform vendor. Combine multiple conditions with **and** or **or**, or select **Add group** for another set of conditions.

7.  In the On threat section, set the sensitivity.

    For example, trigger the policy **on every detection**, or only once detections cross a threshold you define.

8.  In the Do this section, add one or more actions.

    Actions run as soon as a matching threat is detected.

<table id="choicetable_tqh_bxr_jkc"><thead><tr><th align="left" id="d221045e210">

Action

</th><th align="left" id="d221045e213">

Description

</th></tr></thead><tbody><tr><td id="d221045e219">

**Deactivate the violating agent, derived from the above detection**

</td><td>

The default action. Select X to remove this action. A policy without this action leaves the agent online.

</td></tr><tr><td id="d221045e228">

**Create a ticket**

</td><td>

1.  Select **+ Add action**.
2.  Select **Create a ticket**.
3.  Select the assignment group that will receive the ticket.


</td></tr><tr><td id="d221045e255">

**Notify**

</td><td>

1.  Select **+ Add action**.
2.  Select **Notify**.
3.  Search or enter the user to notify.


</td></tr></tbody>
</table>9.  Review the policy summary, then select **Publish**.

10. In the confirmation dialog box, select **Publish**.


## Result

The policy runs as soon as a matching threat is detected. When the policy includes the Deactivate action, the affected agent is taken offline and stays offline until it's reinstated from Security. For details, see [Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md).

## What to do next

Confirm the policy is working as expected by reviewing policy enforcement activity. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

You can edit a Threat Response policy directly to change its threat type, scope, sensitivity, or actions. For details, see [Edit a Threat Response policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-edit-threat-response-policy.md). Alternatively, clone the policy to test a variant without changing the original, then delete the original once your clone is confirmed working, if you no longer need it. For details, see [Clone a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-clone-policy.md).

