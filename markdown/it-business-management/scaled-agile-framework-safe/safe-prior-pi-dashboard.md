---
title: SAFe Prior PI Dashboard
description: The SAFe Prior PI Dashboard provides data visualization on scope, actual burndown, and forecast trends of previous program increments \(PI\). Analyze the data and plan the work for upcoming PIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/scaled-agile-framework-safe/safe-prior-pi-dashboard.html
release: brazil
product: Scaled Agile Framework \(SAFe\)
classification: scaled-agile-framework-safe
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Performance Analytics Content Pack for Essential SAFe, Scaled Agile Framework \(SAFe\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# SAFe Prior PI Dashboard

The SAFe Prior PI Dashboard provides data visualization on scope, actual burndown, and forecast trends of previous program increments \(PI\). Analyze the data and plan the work for upcoming PIs.

\[Omitted image "safe-prior-sprint-widgets.png"\] Alt text: SAFe Prior PI dashboard widgets.

\[Omitted image "safe-prior-pi-burndown.png"\] Alt text: SAFe Prior PI burnup report.

\[Omitted image "safe-prior-pi-burnup.png"\] Alt text: SAFe Prior PI burnup report.

## End user and roles

|End user and goal|Required role|
|-----------------|-------------|
|SAFe ART user: Analyze the scope, burndown, and forecast trends of previous program increments.|safe\_scrum\_user|

## Indicators

-   **SAFe: Sum of story points of completed stories in the active PIs**

    Generates the actual burndown series in the PI Burndown report, and the completed series in the PI Burnup report.

-   **SAFe: Sum of story points of all stories in active PIs**

    Generates the scope series in the PI Burndown and PI Burnup reports.


## Breakdowns

SAFe: Prior PI.

## Widgets

-   **Features**

    Indicates the total number of features that were planned for completion in the previous PI.

-   **Completed**

    Indicates the total number of features that were completed in the previous PI.

-   **Stories Missing Estimates**

    Indicates the total number of stories in the previous PI that were missing estimates.


## Data visualizations

<table id="table_xvt_hl4_2fb"><thead><tr><th>

Title

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

PI Burnup

</td><td>

Line chart\[Omitted image "inline-data-vis-96px-line.png"\] Alt text:

</td><td>

Analyze the burnup trends of the previous PI.

</td></tr><tr><td>

PI Burndown

</td><td>

Line chart\[Omitted image "inline-data-vis-96px-line.png"\] Alt text:

</td><td>

View the scope and rate of scope change, the ideal rate for work completion, and the actual rate of work completion. Analyze the burndown trends and accordingly plan the workload for an upcoming PI.

</td></tr><tr><td>

PI Velocity Chart

</td><td>

Bar chart\[Omitted image "inline-data-vis-96px-bar-vertical.png"\] Alt text:

</td><td>

View the velocity of the ART members for the previous PI and plan the workload for an upcoming PI.

</td></tr></tbody>
</table>You can customize the Burnup and Burndown reports. For more information, see [Customizing Essential SAFe dashboard reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scaled-agile-framework-safe/customizing-safe-dashboard-reports.md).

**Parent Topic:**[Performance Analytics Content Pack for Essential SAFe](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scaled-agile-framework-safe/pa-content-pack-essential-safe.md)

