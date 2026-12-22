---
title: Mark the scenario analysis as complete
description: Complete the Scenario analysis after all required playbook steps are finished to lock the record and save the results, treatment decision, and logged vulnerabilities and issues to it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/complete-sca-analysis.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Scenario Analysis, Operational Resilience, complete analysis, governance, reporting]
breadcrumb: [Building a scenario analysis using simulation, Conducting a scenario analysis, Scenario analysis, Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Mark the scenario analysis as complete

Complete the Scenario analysis after all required playbook steps are finished to lock the record and save the results, treatment decision, and logged vulnerabilities and issues to it.

## Before you begin

Role required: **sn\_oper\_res.admin**, **sn\_oper\_res.manager**

## About this task

The **Complete analysis** button is active only after all required steps are marked complete. Optional steps **Operational vulnerabilities** and **Issues** do not block completion.

## Procedure

1.  Navigate to **All** &gt; **Operational Resilience** &gt; **Scenario Analysis** and open the Scenario Analysis record form.

2.  Confirm that all required steps show a completed status in the stage panel.

    The example shows a record with all the steps completed.

    **Note:** The **Complete analysis** button is active only when all required steps are marked complete. The optional **Operational vulnerabilities** and **Issues** steps do not block completion.

3.  Select **Complete analysis** in the top-right of the form.

    After completion, you can capture additional vulnerabilities or issues for the same scope. Create them directly from the Operational vulnerabilities or Issues list in the workspace and link them back using the **Source record** field.

    An information banner `Scenario Analysis successfully completed` is displayed at the top of the record. The record state transitions to **Completed**. The **Operational vulnerabilities** and **Issues** steps remain visible in read-only mode after completion; the **New**, **Add**, and **Mark as complete** actions on those steps are removed.


## Result

The Scenario analysis record is complete. Simulation results, treatment decision, and any captured vulnerabilities or issues are saved to the record in Operational Resilience Workspace. The **Operational vulnerabilities** and **Issues** stages remain visible in read-only mode after completion; you cannot add new vulnerabilities or issues from the playbook after the record reaches the **Completed** state.

