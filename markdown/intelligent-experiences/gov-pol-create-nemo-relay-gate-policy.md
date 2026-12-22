---
title: Create a NeMo Relay policy
description: Block an AI agent from calling specific tools by creating a NeMo Relay Gate policy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/gov-pol-create-nemo-relay-gate-policy.html
release: australia
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Gate, NeMo Relay, tools, block]
breadcrumb: [Managing NeMo Relay policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Create a NeMo Relay policy

Block an AI agent from calling specific tools by creating a NeMo Relay Gate policy.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

Turn on NeMo Relay policies by setting the `sn_ai_policy_fwk.nemo_relay.enabled` system property to `true`. For details, including setup, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).

## About this task

A NeMo Relay policy is a Gate policy that blocks an AI agent from calling specific tools. Other agents can still use those tools, and the blocked agent can still use its other tools. The block applies on devices where NeMo Relay is installed. Once published, the policy stays in effect until you delete it; there's no pause or in-between state.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Select **+ Create policy**.

3.  In the Basic info section, enter a name and description of this policy.

4.  In the Policy type field, select **Gate**.

5.  In the Gate section, in the Who field, select **AI agent**.

6.  Search for and select the AI agent that you want to block from using tools.

    The search lists the AI agents in your inventory.

7.  In the What field, confirm that **Tools** is selected.

8.  Search for and select the tools to block.

    The list shows the tools recorded for the selected AI agent in inventory. You can select more than one tool. If a tool you expect is missing, confirm that it's in AI inventory under the same name that the agent uses, then reload the policy form.

9.  In the Do this field, select **Block the request**.

10. Review the policy summary, then select **Publish**.

11. In the confirmation dialog box, select **Publish**.


## Result

The policy is published. The Where this can run panel marks NeMo Relay as an enforcement point for the policy, and NeMo Relay blocks the agent from calling the tools after it retrieves the published policy.

## What to do next

To confirm that the policy reached NeMo Relay, review the policy enforcement activity. The activity shows when the policy was sent to NeMo Relay. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

To change the agent or the tools that a published policy blocks, edit it. For details, see [Edit a NeMo Relay policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-edit-nemo-relay-gate-policy.md). To end the block, delete the policy. For details, see [Delete a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-delete-policy.md).

