---
title: Vaccination Status dashboard
description: Use the Vaccination Status dashboard to review reports that can provide insight into the vaccination status of your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/vaccination-status-dashboard.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Vaccination Status, Safe Workplace, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Vaccination Status dashboard

Use the Vaccination Status dashboard to review reports that can provide insight into the vaccination status of your organization.

To access the Vaccination Status dashboard, navigate to **Self-Service** &gt; **Dashboards**.

\[Omitted image "vaccination-status-dashboard.png"\] Alt text: Vaccination Status dashboard

## End user and goals

<table id="table_snk_rcb_3sb"><thead><tr><th>

End user and goal

</th><th>

Required role

</th><th>

Benefits

</th></tr></thead><tbody><tr><td>

Vaccination Status administrator: Review how well vaccination goals are being met and whether vaccine responses are being reported by the organization's users.

</td><td>

sn\_imt\_vaccine.admin

</td><td>

-   Review the number of vaccine approvals that have been reviewed
-   Monitor the percentage of Employee Health and Safety Status users who have been vaccinated
-   Monitor the number of monthly vaccine responses for your organization
-   Monitor the monthly vaccine response rate for your organization

</td></tr><tr><td>

Employee Readiness Core admin: Must determine employee readiness and understand core vaccination metrics, such as the percentage of users who are or are not vaccinated.

</td><td>

sn\_imt\_core.admin

</td><td>

-   Review the number of vaccine approvals that have been reviewed
-   Monitor the percentage of Employee Health and Safety Status users who have been vaccinated
-   Monitor the number of monthly vaccine responses for your organization
-   Monitor the monthly vaccine response rate for your organization

</td></tr></tbody>
</table>## Data visualizations

<table id="table_xvt_hl4_2fb"><thead><tr><th>

Title

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Vaccine Approvals

</td><td>

Pie breakdown \[Omitted image "pie-breakdown-wthoutlabel.png"\] Alt text: Pie breakdown icon

</td><td>

A breakdown of vaccine approvals by type:-   The number of vaccine responses that are approved
-   The number of vaccine responses awaiting review
-   The number of vaccine responses that are rejected

</td></tr><tr><td>

% of Health and Safety Users with Complete Vaccinations

</td><td>

Single score \[Omitted image "single-score.png"\] Alt text: Single-score icon

</td><td>

Displays the percentage of health and safety users in your organization that are considered vaccine complete.**Note:** Vaccine complete depends on your organization's configurations and what number of vaccines \(doses, boosters\) count as vaccine complete.

</td></tr><tr><td>

Vaccine Responses \(Monthly\)

</td><td>

Stacked bar chart\[Omitted image "stacked-bar-chart.png"\] Alt text: Stacked bar chart icon

</td><td>

Compares how many vaccine responses were received \(yes\) versus how many vaccine responses were not received \(no\) at a monthly rate.

</td></tr><tr><td>

Employee Vaccination Status Rate \(Monthly\)

</td><td>

Line\[Omitted image "line-icon.png"\] Alt text: Line icon

</td><td>

Indicates the number of people fully vaccinated. The rate is determined by the number of users in your organization with their vaccination profile COVID-19 completed status marked as true.**Note:** A historical data collection job, **Generate vaccine history records**, runs daily to ensure that the report chart is up-to-date.

</td></tr></tbody>
</table>**Parent Topic:**[Vaccination Status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/vaccination-status.md)

