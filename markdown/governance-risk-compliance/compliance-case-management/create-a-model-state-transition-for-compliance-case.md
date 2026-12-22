---
title: Define model state transitions
description: Define the transition conditions to control how a compliance case traverses through the different workflow states by using the GRC: Compliance Case Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-a-model-state-transition-for-compliance-case.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Define model state transitions

Define the transition conditions to control how a compliance case traverses through the different workflow states by using the GRC: Compliance Case Management application.

## Before you begin

The state model contains the workflow states that the transition connects. For steps to create a workflow state, see [Create a workflow state for a compliance case or request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-workflow-state.md).

Role required: sn\_comp\_case.compliance\_case\_admin

## About this task

A case or request can move from the starting state to the target state only when every condition on the transition passes. When a condition fails, the case stays in its current state and the error message from the condition is shown. In the State Transitions table, use the condition builder to build a list of required conditions for entering or exiting each state.

For example, your organization handles service requests that must move through Investigate and Approval, before they can move to Complete. To set this up, add a transition from Investigate to Approval and another from Approval to Complete. Then add conditions to each transition that must pass before the request can move to the next state.

## Procedure

1.  Navigate to **All** &gt; **Compliance Case Management** &gt; **State Models**.

2.  Open the state model that you want to define the model state transition for.

3.  From the GRC workflow states related list, select the required workflow state.

4.  Add a transition from the selected state.

    1.  In the Model State Transitions related list, select **New**.

    2.  To set the state that the record moves to, in the **To** field, select the state.

    3.  To enable the automatic transition of the workflow state, select the **Automatic transition** option.

        **Note:** Selecting **Automatic transition** does not, by itself, move the state when the conditions are met. The state model applies the transition only when something triggers it to check the conditions, such as a business rule or flow. Your implementation must provide this trigger for the transition to occur automatically.

5.  Open the form context menu and select **Save**.

    The GRC model state transition conditions related list appears.

6.  To add conditions to the transition, in the Model State Transitions related list, open the transition.

7.  To add a condition, in the GRC model state transition conditions related list, select **New**.

8.  On the form, fill in the fields.

    For a description of the field values on the GRC model state transition form, see [GRC Model State Transition Condition form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/grc-model-state-transition-condition-form.md).

9.  Select **Submit**.


## What to do next

A state model takes effect for cases and requests only after you select it on a case type or request type. To select the state model, open the case type or request type configuration from **All** &gt; **Compliance Case Management** &gt; **Case types** or **Request types**. In the State Model tab, select the state model. For a description of the case type form, see [Case type and request type forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md).

You can't change the state model on a case type or request type while open cases or requests of that type use the current model. To change it, first close the open cases or requests of that type.

-   **[GRC Model State Transition Condition form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/grc-model-state-transition-condition-form.md)**  
Use the GRC Model State Transition Condition form to define the transition conditions to control how a compliance case or request traverses through the different workflow states by using the GRC: Compliance Case Management application.

**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

