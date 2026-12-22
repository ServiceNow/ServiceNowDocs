---
title: Access CMDB success advisor
description: You can access CMDB success advisor from the Service Graph Workspace, CMDB Workspace, or Software Asset Workspace to set up and manage application-specific dashboards. Depending on your progress, you can either begin the setup or access the dashboard to monitor and manage targeted configuration items \(CIs\) for an application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-access.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 6
keywords: [Access CMDB success advisor, CMDB success advisor entry points, Service Graph Workspace Governance view, CMDB workspace Management view, Get started dialog box, dashboard access roles]
breadcrumb: [CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Access CMDB success advisor

You can access CMDB success advisor from the Service Graph Workspace, CMDB Workspace, or Software Asset Workspace to set up and manage application-specific dashboards. Depending on your progress, you can either begin the setup or access the dashboard to monitor and manage targeted configuration items \(CIs\) for an application.

## Before you begin

**Important:** CMDB success advisor \(sn\_cmdb\_advisor\) is a Next Experience application. It requires CMDB Workspace \(sn\_cmdb\_ws\), SGC Central \(sn\_sgc\_central\), and Content Pack for CMDB \(sn\_cmdb\_cmn\_cont\) to be installed on your instance. If the application isn't visible, contact your administrator to confirm that these dependencies are installed and that you have the sn\_cmdb\_admin or sn\_cmdb\_user role.

CMDB success advisor supports Data Foundations, Hardware Asset Management \(HAM\), and Software Asset Management \(SAM\).

Role access varies by entry point:

-   Users with the sn\_cmdb\_user or sn\_cmdb\_editor role can access CMDB success advisor from the Insights view in Service Graph Workspace and view the Dashboard tab only.
-   Users with the sn\_cmdb\_admin role can access CMDB success advisor from the CMDB Workspace with full access.
-   Users with the sn\_cmdb\_user or sn\_cmdb\_editor role can also open CMDB success advisor from the Home and Management views in CMDB Workspace and view the Dashboard tab only.
-   In the Management view, the Optimize link appears only when the Hardware Asset Management plugin \(sn\_hamp\) is active or a Hardware Asset Management license is present. The Home view doesn't have this requirement.
-   Users with the sam\_user, sam\_admin, or sn\_cmdb\_admin role can access the CMDB success advisor for SAM advisor dashboard from the Software Asset Workspace.

Role required: sn\_cmdb\_admin for full access to CMDB success advisor for HAM, CMDB success advisor for Data Foundations, and CMDB success advisor for SAM.

## About this task

You can access the CMDB success advisor app from Service Graph Workspace and CMDB Workspace.

A role includes the access of every role that it contains. For example, the sn\_cmdb\_admin role contains the sn\_cmdb\_editor role, which contains the sn\_cmdb\_user role. The roles required for each action are listed in the following table.

|Action|Roles required|
|------|--------------|
|View the Data Foundations advisor dashboard|sn\_cmdb\_user, sn\_cmdb\_editor, or sn\_cmdb\_admin|
|View the HAM advisor dashboard|sn\_cmdb\_user, sn\_cmdb\_editor, sn\_cmdb\_admin, or sn\_hamp.ham\_user|
|View the SAM advisor dashboard|sn\_cmdb\_user, sn\_cmdb\_editor, sn\_cmdb\_admin, sam\_user, or sam\_admin|
|Open the CMDB success advisor entry points in the Home and Management views of CMDB Workspace|sn\_cmdb\_user, sn\_cmdb\_editor, or sn\_cmdb\_admin|
|Set up or edit the scope of the Data Foundations or HAM advisor dashboard|sn\_cmdb\_admin|
|Set up or edit the scope of the SAM advisor dashboard|sam\_admin or sn\_cmdb\_admin|
|Use the dashboard filters, including **Reset filters**|pa\_viewer|
|Open the **Settings** tab or the **Data integrations** tab on the Data Foundations or HAM advisor dashboard|sn\_cmdb\_admin|
|Open a business rule from a **Settings** tab action|sn\_cmdb\_admin and business\_rule\_admin|
|Open an asset mapping list from a **Settings** tab action on the HAM advisor dashboard|sn\_cmdb\_admin and asset|
|Create a connection for a Service Graph Connector from the **Data integrations** tab|sn\_cmdb\_admin and cmdb\_inst\_admin|
|Open Application Manager from **Install connector**, **Install plugin**, or **View available versions** on the **Data integrations** tab|sn\_cmdb\_admin|
|View Discovery patterns from the **Data integrations** tab|sn\_cmdb\_admin and pd\_user, pd\_admin, or pd\_mid|
|Modify a Discovery pattern from the **Data integrations** tab|sn\_cmdb\_admin and pd\_admin|

Access to Application Manager is controlled by its own roles.

**Note:** The sn\_cmdb\_user and sn\_cmdb\_editor roles don't include the pa\_viewer role, so dashboard filters aren't available to users who have only one of these roles. The sn\_cmdb\_admin role includes the pa\_viewer role.

## Procedure

-   From the Service Graph Workspace:

    1.  Navigate to Service Graph Workspace.

        To learn more on how to set up Service Graph Workspace, see .

    2.  In the navigation panel, select the **Governance** icon.

    3.  Locate CMDB success advisor from either of these locations in the Governance view.

        -   In the Product highlights section, select the CMDB success advisor card.
        -   In the Management tools section, under Optimize, select the CMDB success advisor link.
    4.  Select an action based on your progress.

        -   On first access, select **Get started**, and then in the Get started with CMDB success advisor dialog box, select **Continue**.

            **Tip:** Select the **Don't show again** check box to skip the dialog box in the future.

        -   On subsequent visits, select **View details**.
-   From the Insights view in Service Graph Workspace:

    1.  Navigate to Service Graph Workspace.

    2.  In the Insights view, select the CMDB success advisor card.

        **Tip:** Users with the sn\_cmdb\_user or sn\_cmdb\_editor role can access CMDB success advisor from this entry point and view the Dashboard tab only.

-   From the [CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace.md):

    1.  Navigate to **Workspaces** &gt; **CMDB Workspace**.

    2.  Locate the CMDB success advisor application, then select an action for your current view.

        -   In the Home view, select the CMDB success advisor card in the Product highlights section. Then select an action based on your progress.
            -   On first access, select **Get started**, and then in the Get started with CMDB success advisor dialog box, select **Continue**.
            -   On subsequent visits, select **View details**.
        -   In the Management view, select the CMDB success advisor link, available within the Optimize category in the Management tools section.The link appears only when the Hardware Asset Management plugin \(sn\_hamp\) is active or a Hardware Asset Management license is present. Then select an action based on your progress.
            -   On first access, select **Get started**, and then in the Get started with CMDB success advisor dialog box, select **Continue**.

                **Tip:** Select the **Don't show again** check box to skip the dialog box in the future.

            -   On subsequent visits, select **View details**.
-   From the Software Asset Workspace in SAM:

    1.  Navigate to **Workspaces** &gt; **Software Asset Workspace**.

        **Note:** This entry point is available only when the Software Asset Workspace plugin \(com.sn\_sam\_workspace\) is installed on your instance.

    2.  On the Software asset overview page, under Notifications in the Activity center, select **Review CMDB data quality**.

        -   If the SAM advisor scope is already configured, the CMDB success advisor for SAM advisor dashboard opens directly for users with the sam\_user, sam\_admin, or sn\_cmdb\_admin role.
        -   If the SAM advisor scope isn't configured yet, users with the sam\_admin or sn\_cmdb\_admin role can select software products in the **Edit dashboard scope** dialog box instead. The **Review CMDB data quality** notification doesn't appear for users with the sam\_user role until the scope is configured.

## Result

The CMDB success advisor landing page opens, displaying product cards for Data Foundations and application-specific modules like HAM and SAM. Each card includes a brief description and actions to configure dashboards and review data quality insights and metrics.

If you access CMDB success advisor from the Software Asset Workspace after the SAM advisor scope is configured, the SAM advisor dashboard opens directly instead of the landing page.

