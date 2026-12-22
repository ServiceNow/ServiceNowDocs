---
title: Extend the problem state script includes
description: Define the new state constant and add the helper methods that control which buttons appear on the problem form for the new state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/extend-problem-state-script-includes.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [Problem state model customization, Configuring Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Extend the problem state script includes

Define the new state constant and add the helper methods that control which buttons appear on the problem form for the new state.

## Before you begin

Role required: admin

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

Edit only the `ProblemState` and `ProblemStateUtils` script includes. The `ProblemStateSNC` and `ProblemStateUtilsSNC` script includes are protected \(**Protection policy** is Read-only\). The editable extension classes become customer updates, so check them after each upgrade.

\[Omitted image "prb-state-04\_si\_ProblemStateSNC\_readonly.png"\] Alt text: ProblemStateSNC form that shows Protection policy set to Read-only.

The source states for each button are hard-coded in `ProblemStateUtilsSNC`. The model determines only whether the target is reachable, so adding a model state alone is not enough.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Script Includes** and open `ProblemState`.

2.  Add the new state to `ProblemState.STATES`.

    This object is exposed to client scripts and modals as `g_scratchpad.STATE`.

    ```
    ProblemState.STATES = {
    	NEW : ProblemStateSNC.NEW,
    	ASSESS : ProblemStateSNC.ASSESS,
    	ROOT_CAUSE_ANALYSIS : ProblemStateSNC.ROOT_CAUSE_ANALYSIS,
    	PENDING_APPROVAL : "105",            // new
    	FIX_IN_PROGRESS : ProblemStateSNC.FIX_IN_PROGRESS,
    	RESOLVED : ProblemStateSNC.RESOLVED,
    	CLOSED : ProblemStateSNC.CLOSED
    };
    ```

3.  Select **Update**.

    \[Omitted image "prb-state-04\_si\_ProblemState\_after.png"\] Alt text: ProblemState script include that contains the PENDING\_APPROVAL constant.

4.  Open the `ProblemStateUtils` script include.

5.  Add the `canRequestApproval` method and override the helpers for the buttons that must appear in the new state.

    Each override handles state 105 itself and delegates every other state to the out-of-the-box code. The private `_canMoveToState` helper asks the problem model when the record has one and the legacy state model when it does not, so the same code works on both paths.

    ```
    var ProblemStateUtils = Class.create();
    ProblemStateUtils.prototype = Object.extendsObject(ProblemStateUtilsSNC, {
        initialize: function(argument) {
            ProblemStateUtilsSNC.prototype.initialize.call(this, argument);
        },
    
        // Shows the Request Approval button
        canRequestApproval: function(problemGr) {
            if (!problemGr || !problemGr.isValid())
                return false;
            if (problemGr.state + '' !== ProblemState.STATES.ROOT_CAUSE_ANALYSIS)
                return false;
            return this._canMoveToState(problemGr, ProblemState.STATES.PENDING_APPROVAL);
        },
    
        // Cancel / Mark Duplicate from Pending Approval
        canMarkDuplicateOrCancel: function(problemGr) {
            if (problemGr && problemGr.isValid() && problemGr.state + '' === ProblemState.STATES.PENDING_APPROVAL)
                return this._canMoveToState(problemGr, this.STATES.CLOSED);
            return ProblemStateUtilsSNC.prototype.canMarkDuplicateOrCancel.call(this, problemGr);
        },
    
        // Accept Risk from Pending Approval
        canShowAcceptRisk: function(problemGr) {
            if (problemGr && problemGr.isValid() && problemGr.state + '' === ProblemState.STATES.PENDING_APPROVAL) {
                var targetState = this.moveToClosed === "true" ? this.STATES.CLOSED : this.STATES.RESOLVED;
                return this._canMoveToState(problemGr, targetState);
            }
            return ProblemStateUtilsSNC.prototype.canShowAcceptRisk.call(this, problemGr);
        },
    
        // Re-Analyze (send back to Root Cause Analysis) from Pending Approval
        canReAnalyze: function(problemGr) {
            if (problemGr && problemGr.isValid() && problemGr.state + '' === ProblemState.STATES.PENDING_APPROVAL)
                return this._canMoveToState(problemGr, this.STATES.ROOT_CAUSE_ANALYSIS);
            return ProblemStateUtilsSNC.prototype.canReAnalyze.call(this, problemGr);
        },
    
        // Model path: ask the model. Legacy path (no prb_model): ask the legacy state model.
        _canMoveToState: function(problemGr, targetState) {
            if (this._hasModel(problemGr))
                return this._canMoveToStateInModel(problemGr, targetState);
            return this.validateStateTransition(problemGr, targetState);
        },
    
        type: 'ProblemStateUtils'
    });
    
    ProblemTaskStateUtils.USE_MODEL = ProblemTaskStateUtilsSNC.USE_MODEL;
    ```

    **Note:** Do not redefine `this.STATES` in the extension class. The parent helpers read `this.STATES`, and a redefinition replaces the whole map. Read the new constant as `ProblemState.STATES.PENDING_APPROVAL`. Skip an override if the matching button must stay hidden in the new state. The `canFix`, `canResolve`, `canComplete`, `canConfirm`, and `canAssess` helpers need no change.

6.  Select **Update**.

    \[Omitted image "prb-state-L22\_si\_ProblemStateUtils\_after\_legacy.png"\] Alt text: ProblemStateUtils script include with the Request Approval helper and overrides.


## Result

The **Fix** button appears in Pending Approval once the transition from Pending Approval to Fix in Progress exists. It disappears from Root Cause Analysis if you deleted the bypass transition.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

