---
title: Update the Assigned to data policy for a problem state
description: Add the new state value to the data policy that makes the Assigned to field required.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/update-assigned-to-data-policy-for-new-state.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Problem state model customization, Configuring Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Update the Assigned to data policy for a problem state

Add the new state value to the data policy that makes the Assigned to field required.

## Before you begin

Role required: admin

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

The **Make 'Assigned to' mandatory when State is one of 'Assess', 'Root Cause Analysis', 'Fix in Progress', 'Resolved' or 'Closed'** data policy is the only default policy that lists state values. Without the change, **Assigned to** is not required in the new state. The change is required, not cosmetic. Editing the policy creates a customer update that is skipped on upgrade.

The other state-based policies \(Cause notes, Fix notes, and Resolution code\) test a single state and need no change. Create a new policy only if the new state needs its own required fields.

## Procedure

1.  Navigate to **All** &gt; **System Policy** &gt; **Data Policies** and open the **Assigned to** policy.

    \[Omitted image "prb-state-07\_datapolicy\_assignedto\_before.png"\] Alt text: Data policy condition that lists states 102, 103, 104, 106, and 107.

2.  Change the condition to include the new value.

    ```
    stateIN102,103,104,105,106,107^prb_modelISEMPTY^ORprb_model=<General>
    ```

    Keep the `prb_model` clause. Every default policy uses it so that the policy applies to problems with and without a model.

3.  Update the short description so that it lists the new state.

4.  Select **Update**.

    \[Omitted image "prb-state-07\_datapolicy\_assignedto\_after.png"\] Alt text: Data policy condition that includes state 105.


## Result

In Pending Approval, **Assigned to** is required on the form and on imports.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

