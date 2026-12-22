---
title: Configure approvals for a workflow
description: Attach approvals to a workflow so issues or remediation tasks require approval before certain actions can be completed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/configure-approvals-for-a-workflow.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-09-16"
reading_time_minutes: 2
breadcrumb: [Issue workflows, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure approvals for a workflow

Attach approvals to a workflow so issues or remediation tasks require approval before certain actions can be completed.

## Before you begin

An approval configuration record must already exist for the approval that you want to attach. See [Set up an approval configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/set-up-approval-configurator.md).

Role required: sn\_grc\_issue\_mgmt.issue\_workflow\_admin

## About this task

\[Omitted video\] Description: How to configure approvals for an issue workflow

An approval can apply to an issue or to a remediation task. A **State Change** approval prevents an issue from progressing beyond a specified state until the approval is granted. A **Due Date Extension** approval is used when a due date extension request requires approval and is not associated with a specific workflow state.

**Note:**

After an approval has been requested under an approval, that approval can no longer be deleted. The **Applicable table**, **State**, and **Approval type** fields can no longer be changed so that the existing approval history stays intact. The remaining fields, including whether the approval is active and the order in which it's presented, stay editable. To stop using an approval that's in use, make it inactive instead of deleting it.

## Procedure

1.  On the **Approvals** step, start a new approval by selecting **Add**.

2.  Fill in the approval fields.

    |Field|Description|
    |-----|-----------|
    |**Approval name**|A name for the approval.|
    |**Applicable table**|The table to apply this approval to, either **Issue** or **Remediation Task**.|
    |**Approval**|An approval defined in the approval configuration. This field becomes available after you enter a name and select a table. The available approval records depend on the selected table. To create an approval configuration record, select **Create new**.|
    |**Approval type**|Whether this approval requires a **State Change** or a **Due Date Extension** request.|
    |**State**|The state in which the approval can be requested. Available only when **Approval type** is set to **State Change**. The list contains the states defined in the workflow's state model.|

3.  Attach the approval to the workflow by selecting **Add**.

4.  Repeat these steps for any remaining approvals that the workflow requires.


## Result

-   The approvals are associated with the workflow.
-   For a **State Change** approval, an issue can't move beyond the associated state until the approval is granted. Actions that move the issue to the next state are unavailable while the approval is pending.

## What to do next

Review and activate the workflow. See [Review and activate a workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/review-and-activate-a-workflow.md).

**Parent Topic:**[Issue workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/issue-workflows.md)

