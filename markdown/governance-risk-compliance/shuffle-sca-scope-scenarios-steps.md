---
title: Shuffle the order of the Scope and Scenarios steps
description: Change the order of the Scope and Scenarios steps in the scenario analysis playbook so that analysts select scenarios before they define the scope.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/shuffle-sca-scope-scenarios-steps.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 2
keywords: [Scenario Analysis, Operational Resilience, Playbook, Workflow Studio, step order]
breadcrumb: [Building a scenario analysis using simulation, Conducting a scenario analysis, Scenario analysis, Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Shuffle the order of the Scope and Scenarios steps

Change the order of the Scope and Scenarios steps in the scenario analysis playbook so that analysts select scenarios before they define the scope.

## Before you begin

Role required: admin

## About this task

Change the application scope to GRC: Operational Resilience. By default, the Scope step is displayed before the Scenarios step in the playbook. Starting with Operational Resilience version 23.4.3, you can shuffle the order of the Scope and Scenarios steps in Workflow Studio. You must log in as a system administrator with the **admin** role to perform this task. As a result, you can view the Scenarios step first and then the Scope in Operational Resilience Workspace.

The Scope and Scenarios steps are the only steps that you can reorder.

## Procedure

1.  In Workflow Studio, open the Scenario analysis playbook.

2.  In the menu of the Scenarios stage, select **Configure stage**.

    \[Omitted image "sca-wf-studio-sce-firs-confi.png"\] Alt text: Workflow Studio board with the Scenarios stage menu open and Configure stage selected.

3.  For the Scenarios stage, set the start rule to **When playbook starts**.

4.  For the Scope stage, set the start rule to **After specific stages**.

    \[Omitted image "sca-wf-studio-scope-after-sce.png"\] Alt text: Scope properties panel with the Starts after field set to 2. Scenarios and the Save and close button.

5.  Select **Scenarios** in the **Starts after** field.

6.  For the Reference data stage, set the **Starts after** field to **Scope**.

    \[Omitted image "sca-wf-studio-ref-data-after-scope.png"\] Alt text: Reference data properties panel with the Starts after field set to 2. Scope and the Save and close button.

7.  Select **Activate**.

    \[Omitted image "sca-wf-studio-activate.png"\] Alt text: Workflow Studio board with the stages in the order Scenarios, Scope, Reference data, Scenario testing, and Treatment decision, and the Activate button.


## Result

The playbook shows the Scenarios step first and the Scope step second in Operational Resilience Workspace.

## What to do next

For the effect of the new order on the Scenarios and Services lists and building a scenario analysis using the playbook, see [Scenario analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-ov.md) and [Building a scenario analysis using simulation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-playbook-experience.md).

