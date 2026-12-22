---
title: Update the change request workflow
description: Update the change request workflow to reflect the addition of the Complete state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/change-management/t\_UpdateWorkflow.html
release: australia
product: Change Management
classification: change-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Tutorial: add a new change management state, Reference, Change Management, IT Service Management]
---

# Update the change request workflow

Update the change request workflow to reflect the addition of the **Complete** state.

## Before you begin

Role required: admin

## About this task

Update the Change Request-Normal workflow for the **Normal** type change request to **Complete** instead of **Review**.

**Important:** These steps apply only to the legacy Change Request - Normal workflow, which runs on change requests that don't have a change model. Change requests that use a change model run flows in Workflow Studio instead. For more information, see [Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/change-management/change-flows.md).

To make the same update on change requests that use a change model, open the Change-Normal-Implement flow in Workflow Studio. Change the post-implementation state action from **Complete** to **Review**, and then activate the flow. For more information, see [Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/change-management/change-flows.md)

In case of a change request of type **Normal**, in the **Assess** state, any user from the **Assignment group** can approve the change request. When the value of **Risk** is **Moderate** or **High**, a CAB approval is initiated in the **Authorization** state. In case the **Risk** is **Low**, an approval from the CAB team is not required. Instead, the manager of the assignment group can approve the change request.

**Note:** If the manager of the assignment group also happens to be the user who had approved the change request in the **Assess** state, the **Authorize** state is skipped and the state of the change request is set to **Scheduled**.

New instances use change models and flows by default, so the Change Request-Normal workflow isn't used unless a change request has no change model.

## Procedure

1.  Navigate to **All** &gt; **Workflow** &gt; **Workflow Editor**.

2.  Select **Change Request – Normal** from the list of workflows.

3.  Select the **Checkout** option from the **Context** menu to create a new version of this workflow.

4.  Open the **Set Values** activity that transitions to the **End** activity and modify the following fields.

    |Field|Value|
    |-----|-----|
    |Name|Move to Complete|
    |Set these values|State = Complete|

5.  Select **Update**.

6.  Open the **Wait for conditions** activity that transitions to the End activity and modify the following fields.

    |Field|Value|
    |-----|-----|
    |Name|Change moves to Complete|
    |Set these values|\[State\] \[is\] \[Complete\]|

    \[Omitted image "Change\_Workflow1.png"\] Alt text: Editing the condition

7.  Select **Update**.

8.  Open the Workflow Actions menu and select **Publish**.


**Parent Topic:**[Tutorial: add a new change management state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/change-management/t_AddNewStateTutorial.md)

**Previous topic:**[Create a process flow record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/change-management/t_CreateNewProcessFlowRecord.md)

**Next topic:**[Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/change-management/change-flows.md)

