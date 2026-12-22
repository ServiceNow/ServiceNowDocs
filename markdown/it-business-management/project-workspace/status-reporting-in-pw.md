---
title: Status reporting in Project Workspace
description: A status report in Project Workspace provides a snapshot of your project health across key areas such as cost, resources, milestones, and schedule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/status-reporting-in-pw.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: concept
last_updated: "2026-09-12"
reading_time_minutes: 3
breadcrumb: [Explore, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Status reporting in Project Workspace

A status report in Project Workspace provides a snapshot of your project health across key areas such as cost, resources, milestones, and schedule.

\[Omitted video\] Description: Status reporting in Project Workspace video.

The Status reports in Project Workspace provide a comprehensive, configurable, and customizable view of the current state of a project. They capture and display key project metrics such as overall health, schedule, scope, cost, and resource utilization. Status reports help project teams and stakeholders track progress, identify risks, and manage any project-related issues in real-time.

|Metric|Description|
|------|-----------|
|Overall health|The general condition of the project \(green, yellow, or red\).|
|Completion status|The percentage of project completion.|
|Schedule and scope|Key milestones and any changes in scope.|
|Cost metrics|Planned and actual costs, and budget variance.|
|Resource utilization|Allocation and effort tracking for project resources.|

## Key benefits

The status report feature in Project Workspace provides a clear view of the project’s overall health, progress, and key metrics, confirming effective communication and tracking throughout the project life-cycle.

With status reports in Project Workspace, you can:

-   Gain improved project visibility by having a concise summary of key metrics such as schedule, cost, and resource utilization, enabling stakeholders to track the progress.
-   Facilitate better decision-making by providing a snapshot of the project’s current state, helping project managers and stakeholders address potential challenges.
-   Enhance risk management by highlighting any risks, issues, or variances, enabling teams to respond proactively to project concerns.
-   Maintain consistent communication across teams and stakeholders by delivering regular, standardized updates, confirming everyone stays informed about the project's progress and health.
-   Increase efficiency through the use of templates that streamline the creation of reports, saving time and confirming consistency across projects while enabling for customization as needed.

## Status report templates

Status report templates simplify the process of generating project updates by providing pre-defined structures, confirming consistency and saving time. Two default templates are available:

-   One Page Status Report: This template provides a concise one-page summary of key project metrics, making it ideal for quick updates where a high-level overview is sufficient.
-   Default Status Report: This template includes a more comprehensive range of data points, covering areas such as milestones, risks, issues, decisions, and change requests. It offers a detailed view of the project's progress and status, similar to a classic status report.

To include a risk, issue, decision, action, or change request in a status report, select **Show on project status report** on that record.

-   You can create a status report using one of the existing templates: [Create a status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/create-a-status-report-in-project-workspace.md)
-   You can also create your own status report template from scratch: [Create a status report or docs template in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/create-a-status-report-template-project-workspace.md)

## AI project status reports

AI status reports help project managers create project updates faster by generating health assessments, executive summaries, and supporting rationales based on project data and configured criteria. When enabled, the generate status report action creates a status report draft where AI pre-populates key fields:

-   Overall project health
-   Health by dimensions \(schedule/cost/resources/scope\)
-   Executive summary
-   Rationale/analysis for each predicted health value

This reduces manual effort and helps stakeholders quickly understand what changed and what needs attention.

## AI project health prediction

ServiceNow Otto health outcomes \(such as red/yellow/green\) are determined by admin-configured criteria. Overall health follows these rules:

-   Overall health includes all dimensions: schedule, cost, resources, and scope.
-   Dimensions with missing or incomplete configuration are handled in the rollup.
-   If any dimension is red, overall health is red.

**Parent Topic:**[Exploring Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/exploring-project-workspace.md)

**Related topics**  


[Analyze the status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/view-status-report-in-project-workspace.md)

[Import old project status report to Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/import-old-status-reports.md)

[Add dynamic content to a status report or docs template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/add-dynamic-content-to-status-report-in-pw.md)

