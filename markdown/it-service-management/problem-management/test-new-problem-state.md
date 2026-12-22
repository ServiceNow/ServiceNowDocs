---
title: Test a problem state
description: Verify the buttons, transitions, data policies, and events of a new problem state on the form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/test-new-problem-state.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 3
breadcrumb: [Problem state model customization, Configuring Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Test a problem state

Verify the buttons, transitions, data policies, and events of a new problem state on the form.

## Before you begin

Role required: admin

## About this task

Run the tests in UI16 on a test instance after you complete the customization. The expected results describe the Pending Approval example. Test problems with a model and, if you use the legacy path, problems without a model.

**Note:** Do not test with the Table API. Test the gate from the form. Notifications, flows, and automated test framework \(ATF\) suites on your instance depend on your configuration and are not covered by these steps.

## Procedure

1.  Open a problem in Root Cause Analysis.

    The process flow shows seven stages with Pending Approval between Root Cause Analysis and Fix in Progress. The buttons are Request Approval, Mark Duplicate, Cancel, and Accept Risk. The Fix button is gone if you deleted the bypass transition.

    \[Omitted image "prb-state-08\_T1\_rca\_before\_request\_approval.png"\] Alt text: Problem form in Root Cause Analysis with the Request Approval button.

2.  Select **Request Approval**.

    The **State** and **Problem state** fields are `105`. The flow highlights Pending Approval, and Root Cause Analysis is ticked. The buttons are Fix, Re-Analyze, Mark Duplicate, Cancel, and Accept Risk. There is no Resolve button.

    \[Omitted image "prb-state-08\_T2\_after\_request\_approval.png"\] Alt text: Problem form in Pending Approval.

3.  Select **Fix**.

    A modal asks for required Cause notes and Fix notes. After you select **OK**, **State** is `104` and `fix_at` and `fix_by` are set.

    \[Omitted image "prb-state-08\_T3\_fix\_modal\_from\_pending\_approval.png"\] Alt text: Fix modal opened from Pending Approval.

4.  Test the bypass: on another problem in Root Cause Analysis, set **State** to **Fix in Progress** and select **Update**.

    The update is blocked with the message "Problem model 'General' prevented state transition from Root Cause Analysis to Fix in Progress", and the record keeps `state = 103`. On the legacy path, the message is "Invalid state transition. Can not update from state 'Root Cause Analysis' to state 'Fix in Progress' with given values."

    \[Omitted image "prb-state-08\_T5\_gate\_after\_update\_blocked.png"\] Alt text: Error message that shows the blocked state transition.

5.  In Pending Approval, clear the **Assigned to** field and select **Update**.

    The message "The following mandatory fields are not filled in: Assigned to" appears, and the stored assignee is unchanged.

    \[Omitted image "prb-state-09\_T6\_after\_update\_blocked\_by\_data\_policy.png"\] Alt text: Mandatory field message for Assigned to.

6.  In Pending Approval, select **Re-Analyze**.

    The problem returns to Root Cause Analysis with no side effects.

    \[Omitted image "prb-state-10\_T7\_reanalyze\_after\_back\_in\_rca.png"\] Alt text: Problem form after Re-Analyze.

7.  In Pending Approval, select **Cancel**, enter close notes, and submit the modal.

    The modal pre-fills **State** as Closed and **Resolution code** as canceled. The problem closes \(`state = 107`, `active = false`\).

    \[Omitted image "prb-state-10\_T8\_cancel\_modal\_from\_pending\_approval.png"\] Alt text: Cancel modal opened from Pending Approval.

8.  Repeat the test with **Mark Duplicate** and **Accept Risk**.

    Mark Duplicate closes the problem with resolution `duplicate` and `duplicate_of` set. Accept Risk, with Cause notes and Risk accepted reason filled in, closes it with resolution `risk_accepted`.

    \[Omitted image "prb-state-P1\_model\_dup\_after.png"\] Alt text: Problem closed as a duplicate.

9.  On a problem in Pending Approval, try to move to Fix in Progress or Closed with the required notes empty.

    The form shows "The following mandatory fields are not filled in" and lists Cause notes and Fix notes, or Canceled reason. The message is the same on the model and legacy paths.

    \[Omitted image "prb-state-GM\_A\_fix\_no\_notes.png"\] Alt text: Mandatory field message for Cause notes and Fix notes.

10. Verify that `problem_state` equals `state` after each move, and that one `problem.state_change` event is processed for each move.

    Parm1 is the new state and parm2 is the previous state. The system log has no error entries.


## Result

All buttons, gates, and data policies behave as expected for the new state. Also verify that the Confirm button from Assess to Root Cause Analysis works unchanged, and that the Request Approval button works with **Isolate script** both selected and cleared.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

