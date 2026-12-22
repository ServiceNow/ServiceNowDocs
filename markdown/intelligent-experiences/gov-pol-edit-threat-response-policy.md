---
title: Edit a Threat Response policy
description: Change an existing Threat Response policy's threat type, scope, sensitivity, or actions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-edit-threat-response-policy.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Threat Response, edit]
breadcrumb: [Managing policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Edit a Threat Response policy

Change an existing Threat Response policy's threat type, scope, sensitivity, or actions.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

You can change the threat type, which agents it applies to, and more by editing an existing Threat Response policy. Editing keeps the same policy record, along with its enforcement history. The policy type is read only. To use a different policy type, create a new policy instead.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies**.

2.  Find the Threat Response policy you want to edit.

3.  Select **Edit** in one of the following ways:

    -   On the Policies list, select **Edit** from the policy's More actions menu.
    -   Open the policy and select **Edit**.
4.  In the On threat section, update the threat type, which agents the policy covers, or the sensitivity.

5.  In the Do this section, add, remove, or update actions.

6.  Review the policy summary, then select **Publish**.

7.  In the confirmation dialog box, select **Publish**.


## Result

The policy takes effect with your changes. Enforcement activity from before the edit stays available in the policy's history.

## What to do next

Confirm the policy is working as expected by reviewing policy enforcement activity. For details, see [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md).

