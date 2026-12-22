---
title: Create a workflow state for a compliance case or request
description: Create a workflow state for a compliance case or request to define the life cycle of the case or request using the Compliance Case Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-workflow-state.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a workflow state for a compliance case or request

Create a workflow state for a compliance case or request to define the life cycle of the case or request using the Compliance Case Management application.

## Before you begin

A state model record exists for the compliance case or compliance request table. For steps to configure one, see [Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md).

Role required: sn\_comp\_case.compliance\_case\_admin

## About this task

For compliance cases or requests to move through different states, add the states to the GRC workflow states related list of the state model. For example, your organization wants its service request workflow to move through New, In progress, Investigate, Approval, and Complete. In the state model record for service requests, add all five states to the GRC workflow states related list.

**Note:** You can't add new states to a state model while active cases or requests use it. To add states to a model in use, create a copy of the model by selecting **Copy Model**, and then add the states to the copy. You must activate the copy. You can then select the copy on the case type or request type, but only after the open cases or requests that use the original model are closed. For steps, see [Define model state transitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-a-model-state-transition-for-compliance-case.md).

## Procedure

1.  Navigate to **All** &gt; **Compliance Case Management** &gt; **State Models**.

2.  Open the state model that you want to add the workflow states to.

3.  To add a workflow state, in the GRC workflow states related list, select **New**.

4.  On the form, fill in the fields.

<table id="table_wsf_display_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

State

</td><td>

State you want to add to the state model for a compliance case or request.**Note:** The **State** list only shows the states that are defined for the table in the **Table name** field of the state model. It omits the states that the model already uses. If the workflow needs a custom state that isn't yet available for compliance cases or compliance requests, define it in the sys\_choice table first. For steps, see [Add a custom state for compliance cases or requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/add-a-state-for-compliance-cases-choice-list.md).

</td></tr><tr><td>

Application

</td><td>

Name of the application that this workflow state applies to. This field is automatically set to **GRC: Compliance Case Management**. You cannot update it.

</td></tr><tr><td>

Model

</td><td>

State model that uses this workflow state. This field is automatically set to the state model name. You cannot update it.

</td></tr></tbody>
</table>5.  In the **Stepper configuration** section, fill in the fields.

<table id="table_opt_lpj_mlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Display type

</td><td>

Display type option of the workflow state:-   **As node**: Option to select as a parent state.
-   **As sub-level**: Option to select as a sub-state of the parent state.


</td></tr><tr><td>

Is optional

</td><td>

Option to select the state as optional. This field appears only when **As node** is selected from **Display type**.

</td></tr><tr><td>

Parent state

</td><td>

Parent state for the sub-level state. This field appears only when **As sub-level** is selected from **Display type**.

</td></tr><tr><td>

Stepper label

</td><td>

Label that the stepper shows for the state in the Overview tab of a compliance case or request.

</td></tr></tbody>
</table>6.  Select **Submit**.

    The **Sequence** column appears in the GRC workflow states related list after you add a state. It decides the order of the states in the stepper. You can edit the values in the column to change the order.


## Result

The workflow state appears in the GRC workflow states related list of the state model.

## What to do next

Workflow states define the stages that a case or request moves through. However, a record can't move into or out of the state until you define a transition and the conditions that must be met for it. For example, your service requests must move from In progress to Investigate, and then to Approval. You must add one transition from In progress to Investigate and another from Investigate to Approval.

To add a transition, open a workflow state, and then use its Model State Transitions related list. For steps, see [Define model state transitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-a-model-state-transition-for-compliance-case.md).

**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

**Related topics**  


[https://www.servicenow.com/docs/r/it-service-management/change-management/state-field-policies-change-models.html](https://www.servicenow.com/docs/r/it-service-management/change-management/state-field-policies-change-models.html)

[https://www.servicenow.com/docs/r/it-service-management/change-management/change-model-attributes.html](https://www.servicenow.com/docs/r/it-service-management/change-management/change-model-attributes.html)

