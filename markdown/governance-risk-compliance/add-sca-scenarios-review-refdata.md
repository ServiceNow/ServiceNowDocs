---
title: Add scenarios and review reference data
description: Select the adverse-event scenarios to test against the scoped service, then review the historical reference data that the system will use to auto-populate simulation inputs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/add-sca-scenarios-review-refdata.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [Scenario Analysis, Operational Resilience, scenarios, reference data, Statistical Model Profile]
breadcrumb: [Building a scenario analysis using simulation, Conducting a scenario analysis, Scenario analysis, Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add scenarios and review reference data

Select the adverse-event scenarios to test against the scoped service, then review the historical reference data that the system will use to auto-populate simulation inputs.

## Before you begin

Role required: **sn\_oper\_res.admin**, **sn\_oper\_res.manager**

## About this task

The Scenarios step lets you select a scenario record. The Risk Events list in the Reference data step is empty by default — no records are auto-populated; select **Add** to choose events.

The Scenarios step lets you select a scenario record. The list shows active scenarios in the pillars of the selected service. If no active scenario is in the pillar of the selected service, the list is empty. Select **New** to create one.

The Reference data step lists risk events or incidents, depending on the Statistical model profile. The list is empty by default. No records are auto-populated. Select **Add risk events** or **Add incidents** to choose records.

For risk events, select at least two with different net losses. If the net losses are the same, the assessment shows this message: "The standard deviation \(variable losses σ\) must be greater than 0. Please change the input values." If the minimum loss isn't less than the maximum loss, the assessment shows this message: "The minimum loss must be less than the maximum loss. Please change the input values." You can edit the pre-filled values before you run the simulation. The calculation excludes risk events with a net loss of zero or less. If all selected risk events are excluded, the assessment shows this message: "No risk event losses found for this scenario analysis."

For incidents, select several resolved incidents with different durations. If no selected incident has a usable duration, the assessment shows this message: "No incident downtime found for this scenario analysis." If all selected incidents have the same duration, the simulation might not return meaningful results.

If a system administrator reverses the order of the Scope and Scenarios steps, you select scenarios before services. The list then shows all active scenarios, because no service is selected yet. For more information, see [Scenario analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-ov.md).

**Note:** Selected records are captured as a snapshot; events created or updated after you mark the step complete are not reflected, and the snapshot does not refresh when the source risk-event record is updated.

**Note:** Selected records stay linked to the analysis. Records created after you mark the step complete are not added.

## Procedure

1.  Navigate to **All** &gt; **Operational Resilience** &gt; **Scenario Analysis** and open the Scenario Analysis record form.

2.  In the Playbook stage panel, select **Scenarios**.

3.  Select **Add** to open the **Select Scenarios** dialog.

    \[Omitted image "sca-scenarios-step-empty.png"\] Alt text: Scenarios step with an empty Scenarios list and the Add and New buttons available.

4.  Browse scenarios by **Name**, **Description**, or **Pillar**, then select one or more scenarios.

    \[Omitted image "sca-scenarios-selection-dialog.png"\] Alt text: Scenario selection dialog listing the Earthquake scenario with the columns Name, Description, and Pillars, and the Add button disabled.

5.  Select **Add** to confirm the selection.

    The **Scenarios** step shows a completed status in the stage panel. The action button shown on the **Reference data** step is derived from the Statistical model profile selected on the record. Selecting the **Annual loss model driven by risk events** profile renders an **Add risk events** action; other profiles render the equivalent action for their reference table.

    \[Omitted image "sca-ref-data-add-risk-events.png"\] Alt text: Reference Data step with an empty Risk Event list, the Add risk events button, and the columns Number, Name, Event type, Sub type, Category, and State.

    The **Downtime model driven by incidents** profile renders an **Add incidents** action.

    \[Omitted image "sca-ref-data-add-incidents.png"\] Alt text: Reference Data step with an empty Incident list, the Add incidents button, and the columns Number, Opened, Short description, Caller, Priority, State, and Resolve time. \[Omitted image "sca-ref-data-risk-events-added.png"\] Alt text: Reference Data step with two risk events listed and the Mark as complete button available.

6.  If no scenario matches, select **New** to create one.

    The **Create New Scenario** form opens. Enter values in the **Name**, **Description**, and **Pillars** fields, then select **Save**.

    \[Omitted image "sca-new-scenario-pillars.png"\] Alt text: Create New Scenario form with the Name Earthquake and the Pillars Business Services, Processes, Application Services, and Facilities selected.

7.  Select **Mark as complete**.

    The Scenarios step is complete.

8.  Select **Reference data** in the Playbook stage panel.

9.  To open the selection pop-up, select **Add risk events** or **Add incidents**.

    The pop-up lists only the records that are linked to the selected services and dependencies. For the criteria, see [Scenario analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-ov.md). Use the **Add condition** control to filter by other attributes before confirming a selection.

    \[Omitted image "sca-reference-data-popup-incidents.png"\] Alt text: Reference Data pop-up listing two incidents, both selected, with the Cancel and Add \(2\) buttons.

    You can associate reference data with the scope and add tags and descriptions.

10. To open the risk event selection pop-up, select **Add** in the Risk Events section.

    The pop-up lists all available risk events with the columns **Name**, **Primary entity**, **Event type**, **Sub type**, and **State** by default. Use the **Add condition** control to filter by other attributes \(for example, **Date of discovery** or **Net loss**\) before confirming a selection.

    You can associate reference data with the scope and add tags and descriptions.

11. Select the checkboxes for the desired records, then select **Add**.

    The selected records appear in the Risk Event or Incident list on the **Reference data** step.

    Removing a record from the list deletes only its link to the analysis. The risk event or incident isn't deleted.

12. Select the checkboxes for the desired risk events, then confirm.

    The selected risk events appear in the Risk Events list on the **Reference data** step.

13. Verify that the listed events are appropriate for the service in scope, then select **Mark as complete**.

    The **Reference data** step shows a completed status in the stage panel.

    \[Omitted image "sca-ref-data-complete.png"\] Alt text: Reference Data step marked complete with two risk events and the Net loss and Gross loss columns.\[Omitted image "sca-ref-data-incidents-complete.png"\] Alt text: Reference Data step marked complete with two incidents and the Duration and Resolve time columns.

    The annual loss calculation uses net loss.


## Result

The **Scenarios** and **Reference data** steps are complete. The playbook advances to **Scenario testing**.

## What to do next

For information on reversing the order of the Scope and Scenarios steps, see [Shuffle the order of the Scope and Scenarios steps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/shuffle-sca-scope-scenarios-steps.md). For information on completing scenario testing, see [Start simulation and run scenario testing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/complete-sca-scenario-testing.md).

