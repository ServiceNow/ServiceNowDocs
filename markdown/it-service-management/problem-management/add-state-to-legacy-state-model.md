---
title: Add a state to the legacy problem state model
description: Add a new state to the legacy state model for problems that do not use a problem model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/add-state-to-legacy-state-model.html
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

# Add a state to the legacy problem state model

Add a new state to the legacy state model for problems that do not use a problem model.

## Before you begin

Role required: admin

The state choices, script includes, UI action, process flow, and data policy changes are done. See [Add a state choice to the problem state fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/add-problem-state-choices.md).

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

A problem uses the legacy state model when its `prb_model` field is empty. In the legacy model, `sys_state_transition` rows are target states. The **Enter Condition** of each row lists the source states that can move into it. There is no separate from-to record and no per-transition condition record.

\[Omitted image "prb-state-L20\_legacy\_model\_form.png"\] Alt text: Problem Management: Default Flow state model form.

By default, the rows are as follows.

|Target state|Value|Order|Enter condition|
|------------|-----|-----|---------------|
|Assess|102|200|`state=101^EQ`|
|Root Cause Analysis|103|300|`stateIN102,106,104,107^EQ`|
|Fix in Progress|104|400|`state=103^EQ`|
|Resolved|106|600|`stateIN103,104^EQ`|
|Closed|107|700|`stateIN102,103,104,106^EQ`|

If you add the new row but not the edits to the existing rows, the form shows no buttons in the new state because it has no exits.

## Procedure

1.  Open the `sys_state_transition.list` list and filter for **State Model** is **Problem Management: Default Flow**.

2.  Select **New** and create the row for the new state.

    Set **State** to Pending Approval \(`105`\), **Order** to `350`, **Enter Condition** to `state=103^EQ`, and leave **Terminal State** cleared.

    \[Omitted image "prb-state-L21\_legacy\_row\_105\_form.png"\] Alt text: Legacy state transition row for Pending Approval.

    The form has no label field. Verify that the saved row shows the label Pending Approval.

3.  Edit the **Root Cause Analysis** \(103\) row so that Re-Analyze can send a problem back.

    Change the **Enter Condition** from `stateIN102,106,104,107^EQ` to `stateIN102,105,106,104,107^EQ`.

    \[Omitted image "prb-state-L21\_legacy\_row\_103\_rca\_form.png"\] Alt text: Legacy state transition row for Root Cause Analysis.

4.  Edit the **Closed** \(107\) row so that Cancel, Mark Duplicate, and Accept Risk work.

    Change the **Enter Condition** from `stateIN102,103,104,106^EQ` to `stateIN102,103,104,105,106^EQ`.

    \[Omitted image "prb-state-L21\_legacy\_row\_107\_closed\_form.png"\] Alt text: Legacy state transition row for Closed.

5.  Edit the **Fix in Progress** \(104\) row.

    Change the **Enter Condition** from `state=103^EQ` to `state=105^EQ` to make approval required. To keep approval optional, leave the condition as it is or use `stateIN103,105^EQ`.

    \[Omitted image "prb-state-L21\_legacy\_row\_104\_fix\_form.png"\] Alt text: Legacy state transition row for Fix in Progress.

6.  Only if the `problem.acceptrisk.move_to_closed` property is `false`, edit the **Resolved** \(106\) row.

    Change the **Enter Condition** from `stateIN103,104^EQ` to `stateIN103,104,105^EQ`. Accept Risk then targets Resolved.

7.  Reload the problem form.


## Result

The legacy model rows now route problems through Pending Approval.

\[Omitted image "prb-state-L20\_legacy\_transitions\_list\_after.png"\] Alt text: List of legacy state transitions that includes Pending Approval.

Three default rows become customer updates and are skipped on upgrade. Check them after each upgrade.

**Important:** Do not add a notes check, such as `cause_notesISNOTEMPTY`, to the Enter Condition of the Fix in Progress row. The legacy validator checks the stored record when it draws the buttons, so the **Fix** button disappears while the notes are empty, and the notes can be entered only in the Fix modal. The data policies already make Cause notes and Fix notes required in Fix in Progress.

\[Omitted image "prb-state-P3\_legacy\_fix\_with\_notes\_condition.png"\] Alt text: Problem form in Pending Approval without the Fix button.

The Resolved row still allows a move from Root Cause Analysis to Resolved. Remove 103 from it \(`state=104^EQ`\) only if that skip must also be blocked, and check every flow that resolves from Root Cause Analysis first.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

