---
title: Create a compliance state model
description: Create a state model to define the workflow states and transition conditions for compliance case types and request types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-state-model.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a compliance state model

Create a state model to define the workflow states and transition conditions for compliance case types and request types.

## Before you begin

Role required: sn\_comp\_case.compliance\_case\_admin

## About this task

A state model is a list of states that describe the workflow of a record. With a state model, you can define the state transitions for a specific case or request type. Each state model applies to one table, so compliance cases and compliance requests need separate state models. A case type or request type follows the states and transition conditions in its model.

For example, your organization handles credit card and loan requests as request types that use the base system workflow with three states: New, In progress, and Complete. However, service requests must move through two custom states, Investigate and Approval, before they can move to Complete. To set this up, define the custom states in the sys\_choice table first. Then, create a state model for each request type, and add the states that its workflow uses. Then select the matching state model on each request type record.

## Procedure

1.  Navigate to **All** &gt; **Compliance Case Management** &gt; **State Models**.

2.  Select **New**.

3.  To define the state model, on the form, fill in the fields.

    For a description of the field values on the GRC State Model form, see [GRC State Model form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/grc-state-model-form.md).

4.  Select **Submit**.

5.  To create a copy of the state model, open the state model record, and select **Copy Model**.

    You can't add states to a state model while active cases or requests use it. Use this option to add states to a model in use, and then activate the copy. You can select the copy on the **Case type** or **Request type** record. Do this only after the open cases or requests that use the original model are closed. Closed cases and requests keep the original model.


## Result

The state model is saved, and you can now add the states that a case or a request must transition through.

## What to do next

A state model doesn't contain any states until you add them. The states that a case or request moves through are workflow states, and you add them in the GRC workflow states related list of the model. For steps, see [Create a workflow state for a compliance case or request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-workflow-state.md).

If the State list doesn't offer a state that you need, define it in sys\_choice table first. For steps, see [Add a custom state for compliance cases or requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/add-a-state-for-compliance-cases-choice-list.md).

-   **[GRC State Model form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/grc-state-model-form.md)**  
Use the GRC State Model form to define the workflow states and transition conditions for compliance cases and compliance requests in the Compliance Case Management application.

**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

