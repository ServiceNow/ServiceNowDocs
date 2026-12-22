---
title: Audit Engagement Overview Performance Analytics dashboard
description: The Audit Engagement Overview dashboard provides an executive view into audit results and engagement breakdowns by task, allowing areas of concern to be identified quickly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/audit-management/grc-audit-mgmt-dashboard.html
release: brazil
product: Audit Management
classification: audit-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Analytics and reporting solutions, Audit Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Audit Engagement Overview Performance Analytics dashboard

The Audit Engagement Overview dashboard provides an executive view into audit results and engagement breakdowns by task, allowing areas of concern to be identified quickly.

## Audit Engagement Overview dashboard

**Important:** Starting with version 18.1.5 of the Audit Management application, the Audit Engagement Overview dashboard is available in the Next Experience UI Framework.

If you are on Vancouver or Washington DC, you can view the dashboard in the Next Experience UI Framework.

To access the Audit Engagement Overview dashboard in the Next Experience UI Framework, navigate to **All** &gt; **Audit** &gt; **Analytics Overview**.

\[Omitted image "audit-engagement-ov-dashboard-washingtondc.png"\] Alt text: Audit Engagement Overview dashboard in Next Experience UI framework.

The following roles and tasks are associated with this solution:

-   Audit Manager \(sn\_audit.manager\): To have clear visibility into the overall state and volume of vulnerabilities within the organization.
-   Audit Administrator \(sn\_audit.admin\): To pinpoint areas of concern quickly.
-   Audit Analyst \(sn\_audit.user\): To prioritize which risks or tasks to focus on based on criticality to the organization.

|Name|Type|Description|
|----|----|-----------|
|Adequate Engagements|Single Score \[Omitted image "single-score.png"\] Alt text: Single-score icon|Displays the number of engagements closed with an adequate result.|
|Audit Task Breakdown|Horizontal bar \[Omitted image "horizontal-bar.png"\] Alt text: Horizontal bar icon|Total number of active audit tasks broken down by type, state, and assigned to|
|Control Test Results|Donut\[Omitted image "donut-icon.png"\] Alt text: Donut icon|The number of completed control tests, broken down by overall control effectiveness rating.|
|Controls by Engagement|Donut \[Omitted image "donut-icon.png"\] Alt text: Donut icon|Breakdown of the number of open controls by audit engagement|
|Engagement Results|Bar \[Omitted image "column-icon.png"\] Alt text: Bar icon|Displays an overall count of audit engagements conducted for each entity. The chart is stacked to display the overall audit results for each entity.|
|Inadequate Engagements|Single Score \[Omitted image "single-score.png"\] Alt text: Single-score icon|Displays the number of engagements closed with an inadequate result.|
|Issue Breakdown|Horizontal bar \[Omitted image "horizontal-bar.png"\] Alt text: Horizontal bar icon|Count of issues grouped by Engagement, State, or Response|
|Overdue Audit Tasks|List \[Omitted image "scorecard-icon.png"\] Alt text: List icon|List of open audit tasks that have exceeded the planned end date.|
|Profiles by Engagement|Donut \[Omitted image "donut-icon.png"\] Alt text: Donut icon|Select one or many entities to view and compare their audit findings.|
|Satisfactory Engagements|Single Score \[Omitted image "single-score.png"\] Alt text: Single-score icon|Displays the number of engagements closed with a satisfactory result.|

## Audit Engagement Overview – Premium dashboard

**Important:** The Audit Engagement Overview dashboard with PA filters is now available as part of the Audit Management plugin.

Starting with version 18.1.5, the Audit Engagement Overview – Premium dashboard is being prepared for future deprecation. It will be no longer available on new instances.

As this dashboard uses interactive filtering, the licensed version of Performance Analytics is required.

The Audit Engagement Overview dashboard has one view, with reports on engagement results and various drilldowns, with interactive filters.\[Omitted image "audit-engagement-dashbrd.png"\] Alt text: Audit Engagement Overview dashboard showing Engagement Results, Profiles by Engagement, Controls by Engagement, and interactive filters

