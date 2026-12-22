---
title: Add a state and transitions to a problem model
description: Add a state to a problem model, connect it with transitions, and add the transition conditions that keep the required checks in place.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/problem-management/add-problem-model-state-and-transitions.html
release: australia
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 4
breadcrumb: [Problem state model customization, Configuring Problem Management, Problem Management, IT Service Management]
---

# Add a state and transitions to a problem model

Add a state to a problem model, connect it with transitions, and add the transition conditions that keep the required checks in place.

## Before you begin

Role required: admin

The state choices exist. See [Add a state choice to the problem state fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-choices.md).

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\). These steps apply to problems that use a problem model. For problems without a model, see [Add a state to the legacy problem state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-state-to-legacy-state-model.md).

A state that has no outgoing transitions is treated as terminal, so give the new state at least one outgoing transition.

**Note:** Platform business rules clear the model cache when you insert states and transitions. If the new state does not appear, suspect a stale cache first.

## Procedure

1.  Navigate to **All** &gt; **Problem** &gt; **Administration** &gt; **Problem Models** and open the **General** model.

    Before you start, the model has six states.

    \[Omitted image "prb-state-02\_model\_general\_before.png"\] Alt text: General problem model form with its states and transitions related lists.

2.  In the **States** related list, select **New**.

    The form has only the **State**, **Application**, and **Initial state** fields. The label is filled in automatically, and the state sequence is copied from the choice sequence.

3.  In the **State** field, select **Pending Approval** and select **Submit**.

    \[Omitted image "prb-state-02a\_model\_state\_new\_form.png"\] Alt text: New model state form with Pending Approval selected.

    If you did not resequence the Fix in Progress choice, the new state ties with Fix in Progress at sequence 4. The tie is harmless because the sequence only orders states.

4.  In the **Transitions** related list, create the transition from **Root Cause Analysis** to **Pending Approval**.

    \[Omitted image "prb-state-03a\_transition\_rca\_to\_pa\_form.png"\] Alt text: Transition form from Root Cause Analysis to Pending Approval.

5.  Create the transition from **Pending Approval** to **Fix in Progress**.

    \[Omitted image "prb-state-03b\_transition\_pa\_to\_fix\_form.png"\] Alt text: Transition form from Pending Approval to Fix in Progress.

6.  Create the transition from **Pending Approval** to **Root Cause Analysis** so that approvers can send a problem back.

    \[Omitted image "prb-state-03c\_transition\_pa\_to\_rca\_form.png"\] Alt text: Transition form from Pending Approval to Root Cause Analysis.

7.  Create the transition from **Pending Approval** to **Closed**.

    This transition is required for the Cancel, Mark Duplicate, and Accept Risk actions.

    \[Omitted image "prb-state-03d\_transition\_pa\_to\_closed\_form.png"\] Alt text: Transition form from Pending Approval to Closed.

8.  Only if the `problem.acceptrisk.move_to_closed` property is `false`, create the transition from **Pending Approval** to **Resolved**.

    When the property is `false`, the Accept Risk action targets Resolved instead of Closed, so without this transition the **Accept Risk** button is hidden in Pending Approval. Add a condition that copies the one on the **Root Cause Analysis** to **Resolved** transition \(`cause_notesISNOTEMPTY^close_notesISNOTEMPTY^EQ`\).

9.  Create the transition from **Fix in Progress** to **Pending Approval**.

    Create this transition only if a problem in **Fix in Progress** must be approved again. Moving from **Fix in Progress** to **Pending Approval** does not clear fix\_at and fix\_by. The **Update fields when Fix is started** business rule stamps them only when fix\_at is empty, so the problem would keep the original Fix start time and user when it returns to **Fix in Progress**. To clear them, create a before business rule on the Problem table with the condition State changes from Fix in Progress and State changes to Pending Approval \(encoded query stateCHANGESFROM104^stateCHANGESTO105\) and the script `current.setValue("fix_at", ""); current.setValue("fix_by", "");.`

10. Open the **Pending Approval** to **Fix in Progress** transition and, in the **Transition Conditions** related list, select **New**.

    A new transition does not inherit the condition of the transition it replaces. Without a condition, Pending Approval becomes a way to skip the checks that the original transition enforced.

    \[Omitted image "prb-state-03e\_condition\_existing\_rca\_to\_fix.png"\] Alt text: Existing condition on the Root Cause Analysis to Fix in Progress transition.

11. Fill in the condition form.

    -   **Name**: Cause and Fix notes are not empty
    -   **Requires**: Transition Condition
    -   **Condition**: `Cause notes` is not empty AND `Fix notes` is not empty
    -   **Order**: `100`
    \[Omitted image "prb-state-03f\_condition\_pa\_to\_fix\_form.png"\] Alt text: Transition condition form for the Pending Approval to Fix in Progress transition.

12. Select **Submit** and verify that the **State transition** field is filled in.

13. On the **Pending Approval** to **Closed** transition, create a condition named Cancel/Accept Risk/Mark Duplicate from Pending Approval.

    Use the same condition as the Root Cause Analysis to Closed transition. To build the filter, select **Add Filter Condition**, or copy the encoded query into the condition.

    ```
    resolution_code=canceled^close_notesISNOTEMPTY^NQresolution_code=risk_accepted^cause_notesISNOTEMPTY^close_notesISNOTEMPTY^NQresolution_code=duplicate^duplicate_ofISNOTEMPTY^EQ
    ```

    \[Omitted image "prb-state-03g\_condition\_pa\_to\_closed\_form.png"\] Alt text: Transition condition form for the Pending Approval to Closed transition.

14. If approval is required, delete the **Root Cause Analysis** to **Fix in Progress** transition.

    Without this step, users can still move a problem directly to Fix in Progress. The transition to Resolved from Root Cause Analysis also skips approval; decide whether to remove it as well. The old condition stays behind with an empty **State transition** field and is harmless, but you can delete it. Deleting a default transition creates a customer update that is skipped on upgrade.


## Result

The model has the 12 default transitions plus the new transitions into and out of Pending Approval. With the four required transitions added and the Root Cause Analysis to Fix in Progress transition deleted, the model has 15 transitions. Each optional transition that you create adds one more.

\[Omitted image "prb-state-03\_transitions\_after.png"\] Alt text: List of model transitions that includes the Pending Approval transitions.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/problem-state-model-customization.md)

