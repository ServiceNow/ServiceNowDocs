---
title: Add a custom state for compliance cases or requests
description: Add a new state to the list of states in addition to the pre-defined states that compliance cases or compliance requests can move through. The state then becomes available to be used in a state model for that record type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/add-a-state-for-compliance-cases-choice-list.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add a custom state for compliance cases or requests

Add a new state to the list of states in addition to the pre-defined states that compliance cases or compliance requests can move through. The state then becomes available to be used in a state model for that record type.

## Before you begin

Role required: personalize\_choices and sn\_comp\_case.compliance\_case\_admin

## About this task

Compliance cases and compliance requests each start with a set of states that the base system provides. A state model can use only the states that are defined for the sn\_comp\_case\_compliance\_case or sn\_comp\_case\_compliance\_request tables. These states are stored as choices in the Choice \[sys\_choice\] table. If your workflow needs a stage that the base states don't cover, add a custom state first in this table.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Choice Lists**.

2.  Select **New**.

3.  In the form, fill in the fields.

<table id="table_choice_record_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table

</td><td>

Table that stores the states.-   For compliance cases, select **Compliance case**.
-   For compliance requests, select **Compliance request**.


</td></tr><tr><td>

Element

</td><td>

Field that stores the state. Enter `state` to match the **State field** value on the state model.

</td></tr><tr><td>

Language

</td><td>

Language of the label. The default is `en`.

</td></tr><tr><td>

Sequence

</td><td>

Position of the state in the **State** list. A state model also takes its initial stepper order from this value.

</td></tr><tr><td>

Inactive

</td><td>

Option to omit the state from the **State** list.

</td></tr><tr><td>

Label

</td><td>

Label that a compliance case, a compliance request, and a state model show for the state. For example, `Escalate`.

</td></tr><tr><td>

Value

</td><td>

Value that a compliance case or a request stores in its **State** field when the record reaches this state. Enter a unique number that no other state on the same table uses.The **State** field accepts whole numbers only.

</td></tr><tr><td>

Dependent value

</td><td>

This field should be left empty. The field applies only to choice lists in which another field on the form controls the available choices.

</td></tr><tr><td>

Hint

</td><td>

Additional information about the state. This field is optional.

</td></tr></tbody>
</table>4.  To save the state, select **Submit**.

    The new state appears for selection to be defined as a workflow state for a state model.


## What to do next

Add the state to a state model so that compliance cases or requests can transition through it. For steps, see [Create a workflow state for a compliance case or request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-workflow-state.md).

**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

