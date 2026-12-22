---
title: Create a status report in Project Workspace
description: Create a status report in Project Workspace for your projects. Your team can view the report and be updated on project health, metrics, risks, issues, and milestones.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/create-a-status-report-in-project-workspace.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-09-12"
reading_time_minutes: 4
breadcrumb: [Manage projects, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a status report in Project Workspace

Create a status report in Project Workspace for your projects. Your team can view the report and be updated on project health, metrics, risks, issues, and milestones.

## Before you begin

Role required: it\_pps\_admin, it\_project\_manager

## About this task

## Procedure

1.  Open a project from the home page of Project Workspace.

    For information, see [Access the Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/access-new-project-workspace.md).

2.  Open the Status reports page of the project by selecting **Status Reports** from the list.

3.  From the Pages section, select how you want to create the status report.

    -   To use the default template, select **Create status report**.
    -   To use another template, select **Create New from template** from the drop-down. Then, on the "Welcome to your Template Center!" screen, select **Use** for the template that you want.
4.  On the Create status report form, fill in the fields.

    For a description of the field values, see [Create status report form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/create-status-report-form.md).

5.  Select **Submit**.

    \[Omitted image "status-report-ACME.png"\] Alt text: Sample status report.

    **Note:** The status report appears with the data and information that you entered populated in the default status report template. You can replace the existing default template with your desired template and set it as default by updating the sys id in value field of system property \(sn\_pw.project\_status\_report\_default\_templateId\).

6.  Select the **More actions** icon and then perform these steps.

    1.  Select **Export as PDF** to share and archive a PDF version of the report.

    2.  Select **Keyboard shortcuts** to view keyboard shortcuts on status report.

    3.  Select **Hide Live Presence** to hide the live presence.

    4.  Select **Edit status report** to open and edit the status report.

    5.  Select **Duplicate status report** to create a copy of status report.

7.  Make changes to the report by editing the data, formatting, organizing the content, and entering additional data.

    The changes you make to the status report here are saved to the underlying status report record. You can access this record from the status report related list in the Projects form.

    **Note:** Status reports are read-only by default. To edit a report, set the **sn\_pw.status\_report\_doc\_read\_only** system property to false, or set the **Allow edit status report** field to true on the Details page. For more information, see [Update status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/update-status-report-project-workspace.md).

8.  Observe and monitor the report.

    For more information on viewing and analyzing status reports, see [Analyze the status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/view-status-report-in-project-workspace.md).

    If you don’t have old status reports, you can't see the import option. For more information on importing existing status report, see [Import old project status report to Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/import-old-status-reports.md).


## Result

The status report is created in Draft status and listed in the Pages section. For more information, see [Draft and Published status for status reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/analyzing-status-report-states.md).

-   **[Analyze the status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/view-status-report-in-project-workspace.md)**  
Observe a status report in Project Workspace for your project to learn about project health, metrics, risks, issues, and milestones.
-   **[Draft and Published status for status reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/analyzing-status-report-states.md)**  
Status reports in Project Workspace use Draft and Published status to help project managers track where a report is in their own process. These visibility labels for your project team don't send, share, or restrict the report.
-   **[Update status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/update-status-report-project-workspace.md)**  
Modify a status report in Project Workspace for your project to update project health, metrics, risks, issues, and milestones.
-   **[Duplicate a status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/duplicate-status-report-pw.md)**  
Save time by duplicating an existing status report to copy all the project details without having to copy the information manually in the Project Workspace.
-   **[Import old project status report to Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/import-old-status-reports.md)**  
Migrate your old status reports from the classic Project Workspace to the new Project Workspace and optimize reporting process of your projects.
-   **[Add dynamic content to a status report or docs template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/add-dynamic-content-to-status-report-in-pw.md)**  
Add dynamic content to a status report or a Project Docs template in Project Workspace. The dynamic content gets updated automatically as a change is made to the underlying record.

**Parent Topic:**[Managing projects with Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/use-projects-pw.md)

**Related topics**  


[Add dynamic content to a status report or docs template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/add-dynamic-content-to-status-report-in-pw.md)

[Status reporting in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/status-reporting-in-pw.md)

[Analyze the status report in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/view-status-report-in-project-workspace.md)

[Import old project status report to Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/import-old-status-reports.md)

[Create a status report or docs template in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/create-a-status-report-template-project-workspace.md)

