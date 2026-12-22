---
title: Create a UI action for a problem state
description: Create a form button that moves a problem to the new state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/create-request-approval-ui-action.html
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

# Create a UI action for a problem state

Create a form button that moves a problem to the new state.

## Before you begin

Role required: admin

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

Use the default **Fix** UI action as a reference.

\[Omitted image "prb-state-05\_uiaction\_fix\_before.png"\] Alt text: Out-of-the-box Fix UI action form.

The script is self-contained and uses `g_scratchpad.STATE.PENDING_APPROVAL`, which you defined in [Extend the problem state script includes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/extend-problem-state-script-includes.md). You do not need to change the `ProblemModalUIHelpers` UI script.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **UI Actions** and select **New**.

2.  Fill in the form.

    -   **Name**: Request Approval
    -   **Table**: Problem \[problem\]
    -   **Action name**: `move_to_pending_approval`
    -   **Order**: `110` \(the Fix action is 120, so Request Approval appears first\)
    -   **Active**, **Client**, and **Form button**: selected
    -   **Show update**: selected; **Show insert**: cleared
    -   **Form style**: Primary
    -   **Hint**: Change State to Pending Approval
    -   **Onclick**: `onRequestApproval()`
    -   **Condition**: `current.canWrite() && new ProblemStateUtils().canRequestApproval(current)`
3.  In the **Script** field, enter the following script.

    ```
    function onRequestApproval() {
    	if (!g_form.hasField('state')) {
    		g_form.addErrorMessage(getMessage("Cannot request approval because 'State' is not visible"));
    		return false;
    	}
    
    	// g_scratchpad.STATE is ProblemState.STATES, published by the
    	// 'Set State variables on Scratchpad' display business rule
    	g_form.setValue('state', g_scratchpad.STATE.PENDING_APPROVAL);
    	if (g_form.mandatoryCheck())
    		g_form.save();
    }
    ```

4.  Select **Submit**.

5.  Open the UI action. In the **UI Action Roles** related list, add the `problem_coordinator` role.

    The Fix action has the same single role row. Do not add UI Action View rows, because the Fix action has none. Leave **Isolate script** at its default value.

    \[Omitted image "prb-state-05\_uiaction\_request\_approval\_after.png"\] Alt text: Request Approval UI action form.


## Result

The **Request Approval** button appears on a problem in Root Cause Analysis.

## What to do next

If the transition must collect fields such as an approver or a justification, copy a view such as `assess_dialog_form_view` and follow the pattern of `ProblemModalUIHelpers.onFix()`.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

