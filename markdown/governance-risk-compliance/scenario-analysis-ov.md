---
title: Scenario analysis
description: Conduct a scenario analysis to assess how a critical service performs under adverse conditions. Starting with Operational Resilience version 22.3.1, you can use advanced scenario analysis with simulation to apply statistical modelling, quantify financial impact, and record treatment decisions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/scenario-analysis-ov.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 7
breadcrumb: [Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Scenario analysis

Conduct a scenario analysis to assess how a critical service performs under adverse conditions. Starting with Operational Resilience version 22.3.1, you can use advanced scenario analysis with simulation to apply statistical modelling, quantify financial impact, and record treatment decisions.

## What is a scenario analysis

A scenario analysis evaluates the impact of adverse-event scenarios on the services that support your business. You run scenarios against a service and its dependencies. You can then use the results to make a treatment decision and log operational vulnerabilities or issues.

Releases before Operational Resilience, version 22.3.1 supported the legacy scenario analysis flow, which had the following limitations:

1.  Complex navigation — Steps opened simultaneously as tabs with no guided sequence, making it difficult for analysts to track progress or determine next steps.
2.  Limited output — The result was a "Breached/Not breached" outcome with minimal contextual data, providing little actionable insight.
3.  Manual, repetitive effort — Analysts manually answered each question for every scenario event, with no data-driven assistance to populate or guide responses.

## Benefits of using simulation and the guided experience

Starting with Operational Resilience, version 22.3.1, the advanced scenario analysis with the Playbook experience offers the following benefits:

1.  Structured Playbook guidance: Replaces the fragmented, manually driven legacy process with a structured, data-driven Playbook that guides analysts from scope definition to treatment decision.
2.  Monte Carlo statistical modelling: Quantifies financial risk exposure through simulated annual loss projections, providing more accurate and reliable risk assessments than manual methods.The downtime model simulates downtime from incidents and returns outputs such as the mean expected downtime and the simulated maximum downtime.
3.  Data-driven financial impact analysis: Uses an Annual Loss Model and historical risk-event reference data to produce a quantified financial impact and calculate the probability of breaching a service's loss tolerance.The downtime model uses historical incident durations as input.

## Statistical model profile

When you create a scenario analysis record, select **Statistical Modelling** — used for advanced scenario analysis — or **Manual** in the **Method** field. The Statistical model profile bridges the simulation engine and the analyst experience by mapping mathematical parameters to plain-language assessment questions.

**Note:** The **Statistical Modelling** method of scenario analysis is only available with the IRM Advanced license.

The base configuration includes an annual loss model driven by risk events, which references input and output templates managed through the Smart Assessment Engine \(SAE\).

Starting with Operational Resilience version 23.4.3, the base configuration also includes a downtime model driven by incidents. This model references its own input and output templates.

The assessment workspace lists four simulation templates. Each model has an input and an output template: the annual loss model is driven by risk events, and the downtime model is driven by incidents. The downtime templates collect values in minutes.

Before selecting a method, verify with your administrator that Smart Assessment templates have been created and published in the Assessment Workspace. Verify that the templates use the purpose Scenario Analysis or Scenario Analysis - Manual. For more information, see the following topics:

-   [Verify the Smart Assessment templates setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/set-up-sae-templates-for-sca.md)
-   [Create a scenario analysis record using simulation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/create-sca-record.md)
-   [Building a scenario analysis using simulation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-playbook-experience.md)

## Reference data for the simulation

Starting with Operational Resilience version 23.4.3, the reference data table depends on the statistical model profile. The annual loss model uses the risk events table. The downtime model uses the incident table.

The reference data step shows the Add risk events button for risk events and the Add incidents button for incidents.

The Add risk events list shows risk events that are linked to the selected services and dependencies. A risk event is linked when its primary entity or one of its related entities is the entity of a selected service or a selected dependency. Dependencies of the location type aren't matched. Risk events that you already added aren't listed.

The Add incidents list shows only incidents that meet all of the following criteria:

-   Opened within the last 12 months.
-   State is Resolved or Closed.
-   Urgency, impact, and priority are 1 or 2.
-   Not already added as reference data for the analysis.
-   Linked to a selected service or to the configuration item of a selected dependency. A service is linked when it is the business service or configuration item on the incident. A service is also linked when it is in the impacted services and configuration items of the task. A dependency is linked when its configuration item is in the affected CIs of the task.

The list shows at most 500 incidents, the most recently resolved first.

If no incident meets all of these criteria, the list is empty.

The incident list shows the Resolve time column in seconds. The assessment converts each duration to minutes and rounds it up to a whole minute, with a minimum of 1 minute.

If an incident has no Resolve time, the system uses the calendar duration. If that is also unavailable, it uses the time between when the incident was opened and resolved. The system skips unresolved incidents. It ignores any duration longer than one year and uses the next source. It skips the incident if no valid duration remains.

The annual loss model uses the net loss of each selected risk event.

## States for the analysis

A scenario analysis record moves through different states. A newly created record starts in the **Draft** state. When you select **Complete analysis**, the record moves to **Completed** and becomes read-only.

## Known limitations

The following limitations apply to the advanced scenario analysis:

-   Owner and assessor roles — The owner and assessor must be the same person.
-   Single service per analysis — Only one critical business service can be scoped per scenario analysis record.
-   Model capabilities — The Monte Carlo model is tightly coupled to the configuration. You cannot swap distribution types \(for example, triangular or normal\) or introduce custom models.
-   Reference data — Only risk events are supported as reference data inputs.
-   Reference data: Only risk events and incidents are supported as reference data inputs.

## Playbook step order

By default, the Scope step comes before the Scenarios step in the playbook. Starting with Operational Resilience version 23.4.3, a system administrator can reverse these two steps in Workflow Studio.

The Scope and Scenarios steps are the only steps that you can reorder. For the procedure, see [Shuffle the order of the Scope and Scenarios steps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/shuffle-sca-scope-scenarios-steps.md).

On the Scenarios step, the list shows active scenarios in the pillars of the selected services. When no service is selected, or the selected services have no pillar, the list shows all active scenarios.

If the selected services have a pillar and no active scenario is in that pillar, the list is empty. Select **New** to create a scenario.

The example shows the Scenarios step as the first step in the playbook.

\[Omitted image "sca-changed-flow-sce-first.png"\] Alt text: Scenarios step with an empty Scenarios list, the Add, Remove, and New buttons, and the Mark as complete button.

The example shows the Scenario dialog with one scenario selected.

\[Omitted image "sca-select-sce-first.png"\] Alt text: Scenario dialog listing five scenarios with their pillars, Flooding Situation selected, and the Cancel and Add \(1\) buttons.

The example shows the Scenarios step after you add a scenario.

\[Omitted image "sca-sce-first-selct-bs-associated-w-bs-pillar.png"\] Alt text: Scenarios step marked complete with one scenario, Test Scenario, and the pillar Business Services.

On the Scope step, the Services list shows only services in the pillars of the selected scenarios. When the selected scenarios have no pillar, the list shows all enrolled services.

If no enrolled service is in the pillars of the selected scenarios, the list is empty.

The example shows the Service dialog on the Scope step after the Scenarios step is complete.

\[Omitted image "sca-sce-first-selct-bs-associated.png"\] Alt text: Service dialog listing Retail Banking and Wealth Management with the Business criticality, Used for, and Service classification columns.

