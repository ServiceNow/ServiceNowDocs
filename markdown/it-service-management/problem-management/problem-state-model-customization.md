---
title: Problem state model customization
description: Understand how the Problem Management state model works in the classic UI \(UI16\) before you add an intermediate state to it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/problem-management/problem-state-model-customization.html
release: australia
product: Problem Management
classification: problem-management
topic_type: concept
last_updated: "2026-11-12"
reading_time_minutes: 8
breadcrumb: [Configuring Problem Management, Problem Management, IT Service Management]
---

# Problem state model customization

Understand how the Problem Management state model works in the classic UI \(UI16\) before you add an intermediate state to it.

A problem state is controlled by several records that work together: choice lists, a problem model or legacy state model, script includes, UI actions, data policies, business rules, and the process flow. To add a state, such as **Pending Approval** \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\), you create or change each of them.

## Scope and baseline

-   The records and values described in this documentation describe a default instance that has the Problem Management state model plugin \(`com.snc.best_practice.problem.madrid.state_model`\) and Problem Models \(`com.snc.problem.problem_model`\) active. Sys\_ids can differ on your instance if the records were customized or recreated, so look records up by name.
-   The customization topics cover the classic UI \(UI16\) record forms. Service Operations Workspace, Agent Workspace, reports, Performance Analytics dashboards, flows, SLA definitions, and automated test framework \(ATF\) tests are not covered. See [Considerations for problem state customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/problem-state-customization-considerations.md) for how to check them.

## Protected and customer-updated records

Don't edit the following protected records \(**Protection policy** is Read-only\).

|Record|Why it matters|
|------|--------------|
|`ProblemStateSNC`|Holds the state constants \(`NEW` to `CLOSED`\). It has the number `105`, so define the new value in `ProblemState`.|
|`ProblemStateUtilsSNC`|Holds every `canX()` helper. Extend it from `ProblemStateUtils`.|

## Two state mechanisms

|Mechanism|Records|Status on a default instance|
|---------|-------|----------------------------|
|Problem model|`prb_model`, `sttrm_state`, `sttrm_state_transition`, `sttrm_transition_condition`|Live when the `com.snc.problem_management.models.enabled` property is `true`. Every problem gets a default model.|
|Legacy state model|`sys_state_model`, `sys_state_transition`|Dormant for problems that have a model. `validateStateTransition()` returns `false` whenever the record has a model.|

For a problem with a model, only the model records determine which moves are allowed. The legacy records matter only for problems without a model, that is, when the Problem model is off or the record has no `prb_model`.

**Important:** Check which path you are on before you start. Read the `com.snc.problem_management.models.enabled` property and count the problems with an empty **Problem model** field. If the property is `false` or missing, or problems have no model, the model changes have no effect on those problems. Use [Add a state to the legacy problem state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-state-to-legacy-state-model.md) for them. A mixed instance has two sets of rules, so keep them equivalent or the same button behaves differently on two problems.

## State fields and choices

-   `problem.state`, inherited from `task`, is the field that users see.
-   `problem.problem_state` is a second integer field with its own choice list. The **Copy State to Problem State** and **Copy Problem State to State**. Business rules keep the two equal. Add a new value to both choice lists.
-   `prb_model.state_field` is `state`, so the model works on `state`.
-   The `task.state` choice list is unrelated to problem states. Problem has a dictionary override \(default value `101`\) and its own `sys_choice` rows with **Table** set to `problem`. The model reads them through `GlideSysChoice(table_name, state_field)`.

## The General model

The General model is the only `prb_model` record. It is the default model for the `problem` table and has six states and twelve manual transitions. See [General problem model states and transitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/problem-general-model-states-and-transitions.md). The model has no field policies and no state attributes, so the required-field rules for problems live in data policies, not in the model. The state sequence only orders states and picks the initial state when none is flagged. Transition logic does not read it.

Transition conditions are encoded queries that are evaluated against the problem when the state changes. If a condition fails, the model blocks the move. A new transition into or out of a gated state needs its own copy of the right condition.

## Runtime flow in UI16

1.  The **Make Problem State read only** UI policy makes **State** read-only on the form. Users move a problem between states with form buttons.
2.  The **Set State variables on Scratchpad** display business rule publishes `g_scratchpad.STATE = new ProblemState().getProblemState()`, which is `ProblemState.STATES`.
3.  Each button is a client UI action. Its condition calls a `ProblemStateUtils.canX(current)` helper. The helper checks the current state and then asks the model through `new Problem(gr).isNextManualState(target)`. See [Problem state form buttons and their conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/problem-state-ui-action-conditions.md).
4.  The button `onclick` runs a `ProblemModalUIHelpers.onX()` function. It sets **State** from `g_scratchpad.STATE`, runs `g_form.mandatoryCheck()` and saves, or opens a modal to collect extra fields. Modals submit through GlideAjax to `ProblemUtilsClientSNC.submitForm()`.
5.  On save, the **Problem Model: Check State Transition** before business rule runs when `prb_model` is set and **State** changes. It calls `ProblemModel.canTransition()`. A disallowed move is stopped with the message "Problem model '\{0\}' prevented state transition...". This is the server-side enforcement.
6.  Data policies enforce required fields by state value, business rules stamp fields on entry to a state, and the process flow bar renders from `sys_process_flow`.

\[Omitted image "prb-state-00\_baseline\_prb0001000\_rca.png"\] Alt text: Baseline problem form with six stages and the Fix button.

## Customization steps

The order matters. Create the artifacts in the following order.

1.  [Add a state choice to the problem state fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-choices.md)
2.  [Add a state and transitions to a problem model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-model-state-and-transitions.md)
3.  [Extend the problem state script includes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/extend-problem-state-script-includes.md)
4.  [Create a UI action for a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/create-request-approval-ui-action.md)
5.  [Add a state to the problem process flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-to-process-flow.md)
6.  [Update the Assigned to data policy for a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/update-assigned-to-data-policy-for-new-state.md)
7.  Business rules, events, notifications, and integrations can be affected. See [Considerations for problem state customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/problem-state-customization-considerations.md).
8.  [Test a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/test-new-problem-state.md)

|Goal|Difference|
|----|----------|
|Optional step \(Root Cause Analysis can still go directly to Fix in Progress\)|Keep the Root Cause Analysis to Fix in Progress transition. The Fix button stays visible from both states.|
|Mandatory gate|Delete the bypass transition and confirm that no other button skips the gate \(Root Cause Analysis to Resolved, Root Cause Analysis to Closed\).|
|Different position|Repeat the steps with the new neighbors. Update the hard-coded source states in the `can*` helpers that name those neighbors, and copy the conditions of the transitions you replace.|
|Approval by a person or group|Add the approval logic to the new button and rules. The model framework does not do this, and the base system has no approval hook for problem state.|

The following records don't need to change: the legacy `sys_state_model` and `sys_state_transition` records \(unless you use the legacy path\), `sttrm_state_field_policy` and `sttrm_state_attribute`, the `process_flow.xml` macro and `sys_ui_formatter` rows, the **Problem Model: Check State Transition** business rule, and `ProblemModalUIHelpers`.

-   **[Add a state choice to the problem state fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-choices.md)**  
Create the choice list entries for a new problem state so that the state can be selected in the problem state model and appears on the problem form.
-   **[Add a state and transitions to a problem model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-model-state-and-transitions.md)**  
Add a state to a problem model, connect it with transitions, and add the transition conditions that keep the required checks in place.
-   **[Extend the problem state script includes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/extend-problem-state-script-includes.md)**  
Define the new state constant and add the helper methods that control which buttons appear on the problem form for the new state.
-   **[Create a UI action for a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/create-request-approval-ui-action.md)**  
Create a form button that moves a problem to the new state.
-   **[Add a state to the problem process flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-to-process-flow.md)**  
Add the new state to the process flow bar on the problem form.
-   **[Update the Assigned to data policy for a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/update-assigned-to-data-policy-for-new-state.md)**  
Add the new state value to the data policy that makes the Assigned to field required.
-   **[Add a state to the legacy problem state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-state-to-legacy-state-model.md)**  
Add a new state to the legacy state model for problems that do not use a problem model.
-   **[Test a problem state](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/test-new-problem-state.md)**  
Verify the buttons, transitions, data policies, and events of a new problem state on the form.

**Parent Topic:**[Configuring Problem Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/configuring-problem-mgmt.md)

**Previous topic:**[Create a problem task model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/create-problem-task-model.md)

**Next topic:**[Add a state choice to the problem state fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/add-problem-state-choices.md)

