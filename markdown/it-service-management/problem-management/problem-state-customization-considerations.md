---
title: Considerations for problem state customization
description: Business rules, properties, access control lists \(ACLs\), notifications, integrations, and known pitfalls to review after you add a problem state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/problem-state-customization-considerations.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 4
breadcrumb: [Reference section for Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Considerations for problem state customization

Business rules, properties, access control lists \(ACLs\), notifications, integrations, and known pitfalls to review after you add a problem state.

## Business rules that react to state

None of these business rules has to change for the Pending Approval example. Those marked "review" depend on your design.

|Business rule|When and trigger|Impact of the new state|
|-------------|----------------|-----------------------|
|Problem Model: Check State Transition|Before insert or update; model on the record and **State** changes|Enforces the new transitions. No change.|
|Copy State to Problem State, Copy Problem State to State|Before; **State** or **Problem state** changes|Keeps the two fields in sync. Needs the `problem_state` choice.|
|Raise an event when State changes|After update; `stateVALCHANGES`|Fires `problem.state_change` \(parm1 new state, parm2 previous state\) on each move, including moves to and from the new state. Review anything that listens: notifications, flows, and scripts.|
|Update Problem State to Assess|Before update; `state = 101`|Not affected.|
|Update fields when Problem is Confirmed|Before update; `state=103`|Not affected.|
|Update fields when Fix is started|Before update; `state=104`|Stamps `fix_at` and `fix_by`. Still runs when Fix is reached from the new state.|
|Update fields when Problem is Resolved|Before update; `state=106`|Not affected.|
|Update fields on Problem Closure|Before update; `state=107`|Not affected.|
|Cascade closure of Problem Tasks|Async; `stateCHANGESTO107`|Not affected.|
|Update fields on Re-analyzing a Problem|Before update; state changes from 107, 106, or 104 to 103|Not triggered by a move from the new state to Root Cause Analysis, so `reopen_count` and `fix_at` do not change.|
|Copy related records to original Problem|Async; references 107|Not affected.|

## Properties, ACLs, and notifications

-   No system property in the plugin keys off a specific state value \(`problem.closed.*`, `problem.acceptrisk.move_to_closed`, `problem.duplicate.records_to_move`\).
-   The only default state reference in a problem ACL is `CLOSED`, in the `com.snc.itsm.roles.problem_management` plugin. Other ACLs were not reviewed, so check your field-level `problem.*` ACLs. Grant approval permissions with a role or a condition on the new button.
-   None of the eight active `problem` notifications is conditioned on state. To notify approvers, add a notification on the `problem.state_change` event, filtered to `state=105`.

## Impact search checklist

Before release, search your instance for hard-coded state values \(`101` to `107`, `STATES.`, `problem.state`\) in the following places.

-   Service Operations Workspace and Agent Workspace: `sn_sow_problem` script includes \(`SOWProblemUtils*`\), UI actions \(`move_to_rca_ws`, `next_ui_classic_prb`\), and workspace UI policies.
-   Flow Designer flows and subflows on `problem`, workflows, assignment rules, and SLA definitions.
-   Reports, list filters, Performance Analytics indicators, and dashboards \(`com.snc.pa.problem.dashboards`\).
-   Knowledge integration \(`com.snc.best_practice.problem.madrid.knowledge`\): the **Create known error article** action tests `state != CLOSED`.
-   Integrations and scripted REST APIs that set `problem.state` directly. The model business rule rejects disallowed jumps.
-   ATF tests for problem, including any you added.

In the default state model plugin, five data policies, six process flows, eight business rules, one client script, five script includes, and one UI script also reference state values.

## Known pitfalls

1.  Order of creation. Create the choice first, then the model state.
2.  Two choice lists. A missing `problem_state` choice is silent: the sync rule writes a value with no label.
3.  Protected classes. Edit only `ProblemState` and `ProblemStateUtils`.
4.  Client state values. `g_scratchpad.STATE` is the only source of state values on the client. A script that reads `g_scratchpad.STATE.PENDING_APPROVAL` sees `undefined` until the `ProblemState` change is done.
5.  Modal updates. `submitForm` requires the `problem_coordinator` role for any **State** update that comes from a modal. A direct form save, as the Request Approval button does, skips that check.
6.  Model cache. Changes to states and transitions clear it through business rules, but a custom script that caches state lists does not.
7.  Value in use. Before you choose a value, check that it is not already used in the `state` or `problem_state` choice lists and that no script uses it as a literal.
8.  Customer updates. Deleting a default transition, resequencing default choices, and editing `ProblemState`, `ProblemStateUtils`, or the Assigned to data policy create customer updates that are skipped on upgrade.
9.  Conditions are per transition. A new transition does not inherit the condition of the one it replaces.
10. Terminal states. A state with no outgoing transitions is terminal. Give every new state at least one outgoing transition.
11. Testing with the Table API. On the instance used to verify these topics, a REST `PATCH` of `state` returned `200` but did not change the state, even for transitions the model allows. Test the gate from the form.
12. Legacy helpers. A `canX()` override must not return `false` only because `_hasModel()` is false, or the button is hidden with no error. Use `_canMoveToState`.
13. Legacy exits. On the legacy path, adding a row for the new state is not enough. Also add the value to the rows it moves to.

**Parent Topic:**[Reference section for Problem Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/reference-section-for-problem-management.md)

