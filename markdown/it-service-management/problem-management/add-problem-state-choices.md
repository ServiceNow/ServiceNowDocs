---
title: Add a state choice to the problem state fields
description: Create the choice list entries for a new problem state so that the state can be selected in the problem state model and appears on the problem form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/add-problem-state-choices.html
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

# Add a state choice to the problem state fields

Create the choice list entries for a new problem state so that the state can be selected in the problem state model and appears on the problem form.

## Before you begin

Role required: admin

## About this task

This topic uses an example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

Create the choices before you add the model state. The **State** list on the model state form offers only values that already exist in the `problem.state` choice list.

Add the value to both the `state` and the `problem_state` fields. Two business rules, **Copy State to Problem State** and **Copy Problem State to State**, keep the fields equal. If the `problem_state` choice is missing, the synchronization writes a value that has no label.

**Important:** Create the choices on the `problem` table. A choice created on the `task` table is inherited by incident, change, and every other task type. Before you choose a value, search the `sys_choice` table for the value \(for example, `105`\) where **Element** is `state` or `problem_state`. Also search scripts for the literal `'105'`.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Choice Lists** and filter for **Table** is `problem` and **Element** is `state`.

    Review the existing choices.

    \[Omitted image "prb-state-01\_choices\_state\_before.png"\] Alt text: List of the existing problem state choices.

2.  Select **New**.

3.  Fill in the form with the following values.

    -   **Table**: Problem \[problem\]
    -   **Element**: `state`
    -   **Language**: `en`
    -   **Label**: Pending Approval
    -   **Value**: `105`
    -   **Sequence**: `4`
    \[Omitted image "prb-state-01a\_choice\_state\_en\_form.png"\] Alt text: Choice form completed for the Pending Approval state in English.

4.  Select **Submit**.

5.  If the French language is active, create a second `state` choice with **Language** set to `fr` and **Label** set to En attente d'approbation.

    Every existing value has a French row, so add one for the new value.

    \[Omitted image "prb-state-01b\_choice\_state\_fr\_form.png"\] Alt text: Choice form completed for the Pending Approval state in French.

6.  Create a `problem_state` choice with **Language** set to `en` and the same label, value, and sequence.

    \[Omitted image "prb-state-01c\_choice\_problem\_state\_en\_form.png"\] Alt text: Problem state choice form completed in English.

7.  If the French language is active, create the matching `problem_state` choice with **Language** set to `fr`.

    \[Omitted image "prb-state-01d\_choice\_problem\_state\_fr\_form.png"\] Alt text: Problem state choice form completed in French.

8.  Change the **Sequence** of the four **Fix in Progress** rows \(`state` and `problem_state`, `en` and `fr`\) from `4` to `5`.

    Without this change, two choices share sequence 4 and sort in an arbitrary order in the dropdown. These rows are out-of-the-box records, so the change becomes a customer update that is skipped on upgrade.

9.  Reload the problem form.

    Choice lists are cached.


## Result

The new state appears in the `state` choice list.

\[Omitted image "prb-state-01\_choices\_state\_after.png"\] Alt text: List of problem state choices that includes Pending Approval.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

