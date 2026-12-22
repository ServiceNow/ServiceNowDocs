---
title: Use the Change Approval Policy workflow activity
description: Apply your Change Approval Policy in your Change Request workflow to manage the approvals.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/use-change-policy-wf-activity.html
release: brazil
product: Change Management
classification: change-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Creating change approval policies, Use, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Use the Change Approval Policy workflow activity

Apply your Change Approval Policy in your Change Request workflow to manage the approvals.

## Before you begin

Role required: admin

## About this task

The **Change Approval Policy** activity generates approvals from the associated change approval policy. Approval timing, due dates, and escalation are governed by the approval definitions in the policy and not by the activity. To set due dates and automatic resolution \(approve, reject, or cancel on due date\), use the Apply Change Approval policy flow action.

**Note:** The **Finish Condition** completes the activity ahead of time when the change request changes. For example, when the change request is on hold, it doesn't escalate pending approvals.

## Procedure

1.  Navigate to **All** &gt; **Workflow Editor**.

2.  Open the change request workflow that you want to use in the **Change Policy** activity.

3.  Drag and drop the **Change Approval Policy** activity from the **Change Policy** section in the **Core** activities tab.

    **Note:** This activity is only available when the workflow runs on a table that extends or is the change\_request table.

4.  Configure the activity by specifying the Change Approval Policy in the workflow.

5.  Configure the Policy input field to setup inputs that are defined on the associated Change Approval Policy record.

6.  Configure the **Finish condition** if the workflow needs to handle a scenario where the activity needs to complete ahead of time because of a change in the Change Request.

    For example, when the change request is on-hold.

7.  Select **Update**.


**Parent Topic:**[Creating change approval policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/using-change-approval-policies-cf.md)

