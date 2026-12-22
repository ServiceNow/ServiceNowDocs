---
title: Legal Operations dashboard
description: The Legal Operations dashboard provides comprehensive reports to the legal department. The dashboard uses Performance Analytics to provide reports and metrics on legal requests and legal matters.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-service-delivery/legal-operations-dashboard.html
release: australia
product: Legal Service Delivery
classification: legal-service-delivery
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Analytics and Reporting Solutions for Legal Service Delivery, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Legal Operations dashboard

The Legal Operations dashboard provides comprehensive reports to the legal department. The dashboard uses Performance Analytics to provide reports and metrics on legal requests and legal matters.

General Counsel and the practice area leads can use the Performance Analytics [Legal Executive dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/legal-executive-dashboard.md) to gain insights into legal operations, performance, and trends with real-time reporting.

**Note:** The classic version of the Legal Operations dashboard has been deprecated. If you open a saved URL to access the classic Legal Executive Dashboard, the Next Experience dashboard is automatically displayed. If you have customized the classic version, review and migrate your customizations to the Next Experience Legal Operations dashboard.

## Access the Legal Operations dashboard

To open the dashboard, navigate to **All** &gt; **Legal Request** &gt; **Legal Dashboards** and click **Legal Operations**.

\[Omitted image "legal-dashboard-open-requests-matters-tab.png"\] Alt text: Legal Operations dashboard – Open Requests and Matters tab.

\[Omitted image "legal-dashboard-trend-analysis-tab.png"\] Alt text: Legal Operations dashboard – Trend Analysis tab.

## End user and roles

|End user and goal|Required role|
|-----------------|-------------|
|Legal Report Viewer: Has visibility in count, state, assigned and unassigned, trend over specific time for legal requests and legal matters.|sn\_lg\_ops.legal\_report\_viewer|
|Legal Report Publisher: Has access to create, modify, and publish reports for legal request and legal matter.|sn\_lg\_ops.legal\_report\_publisher|

## Data visualizations

<table id="table_xvt_hl4_2fb"><thead><tr><th>

Title

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="3">

Open Requests &amp; Matters tab

</td></tr><tr><td>

Open Requests

</td><td>

Single score \[Omitted image "single-score.png"\] Alt text: Single-score icon.

</td><td>

Number of legal requests that are not in any of these states: Closed Complete, Closed Incomplete, or Cancelled.

</td></tr><tr><td>

Unassigned Requests

</td><td>

Single score \[Omitted image "single-score.png"\] Alt text: Single-score icon.

</td><td>

Number of legal requests that are in the New state and not yet assigned to anyone.

</td></tr><tr><td>

Open Matters

</td><td>

Single score \[Omitted image "single-score.png"\] Alt text: Single-score icon.

</td><td>

Number of legal matters that are not in any of these states: Closed Complete, or Cancelled.

</td></tr><tr><td>

Unassigned Matters

</td><td>

Single score \[Omitted image "single-score.png"\] Alt text: Single-score icon.

</td><td>

Number of legal matters that are in the New state and not yet assigned to anyone.

</td></tr><tr><td>

Open Requests

</td><td>

Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Number of open legal requests. The requests in this report are grouped by practice area. Use the **Group by** and **Stacked By** lists to change the data representation of the chart.

</td></tr><tr><td>

Open Matters

</td><td>

Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Number of open legal matters. The matters in this report are grouped by practice area. Use the **Group by** and **Stacked By** lists to change the data representation of the chart.

</td></tr><tr><td>

Open Requests by Assigned to

</td><td>

Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Number of open legal requests that are in any of these states: New, Assigned, Work In Progress. The requests in this report are grouped by assigned users.

</td></tr><tr><td>

Open Matters by Matter Owner

</td><td>

Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Number of open legal matters that are in any of these states: New, Assigned, Work In Progress. The matters in this report are grouped by matter owners.

</td></tr><tr><td class="sub-head" colspan="3">

Trend Analysis tab

</td></tr><tr><td>

Opened &amp; Closed Request per Month

</td><td>

Time series line \[Omitted image "line-ts-icon.png"\] Alt text: Time series line icon.

</td><td>

Monthly trend of closed legal requests over opened requests that were created in the current year.

</td></tr><tr><td>

Opened Requests &amp; Matters per Month

</td><td>

Time series line \[Omitted image "line-ts-icon.png"\] Alt text: Time series line icon.

</td><td>

Monthly trend of legal requests and legal matters.

</td></tr><tr><td>

Requests This Year

</td><td>

Stacked column \[Omitted image "stacked-column-bkdown-icon.png"\] Alt text: Stacked column icon.

</td><td>

Legal requests created in the current year. The requests in this report are grouped by practice areas.

</td></tr><tr><td>

Matters This Year

</td><td>

Stacked column \[Omitted image "stacked-column-bkdown-icon.png"\] Alt text: Stacked column icon.

</td><td>

Legal matters created in the current year. The matters in this report are grouped by practice areas.

</td></tr><tr><td>

Knowledge Articles Viewed

</td><td>

Stacked column \[Omitted image "stacked-column-bkdown-icon.png"\] Alt text: Stacked column icon.

</td><td>

Number of knowledge articles created in the current year that have been viewed. The articles in this report are grouped by article categories.

</td></tr><tr><td>

Top 10 Knowledge Articles Viewed

</td><td>

Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Top 10 knowledge articles viewed the most number of times. The articles in this report are grouped by the short description of the articles.

</td></tr></tbody>
</table>**Parent Topic:**[Analytics and Reporting Solutions for Legal Service Delivery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/legalsd-content-pack.md)

