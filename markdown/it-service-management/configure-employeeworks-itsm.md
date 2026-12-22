---
title: Configure EmployeeWorks Web App for ITSM
description: Use EmployeeWorks Web App for ITSM to manage IT service requests using Employee Slate for Moveworks or with Employee Slate \(built for Now Assist\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-employeeworks-itsm.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 4
keywords: [EmployeeWorks Web App for ITSM, Employee Slate \(built for Now Assist\), EmployeeWorks Web App for Moveworks]
breadcrumb: [EmployeeWorks Web App for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure EmployeeWorks Web App for ITSM

Use EmployeeWorks Web App for ITSM to manage IT service requests using Employee Slate for Moveworks or with Employee Slate \(built for Now Assist\).

## Before you begin

Download the EmployeeWorks Web App for ITSM application from [Employee Slate for ITSM store app](https://store.servicenow.com/store/app/44dfb6fd472ecf10392d3369126d4350).

Role required: admin

## About this task

You can use EmployeeWorks Web App for ITSM either with Employee Slate for Moveworks or with Employee Slate \(built for Now Assist\).

An administrator completes the setup. After setup is complete, users don't need a specific role to use EmployeeWorks Web App for ITSM.

## Procedure

1.  Install the EmployeeWorks Web App for ITSM plugin to enable the EmployeeWorks Web App for ITSM application.

2.  Integrate EmployeeWorks Web App for ITSM with either Employee Slate for Moveworks or Employee Slate \(built for Now Assist\).

<table id="choicetable_wsn_kmw_pkc"><thead><tr><th align="left" id="d159467e144">

To

</th><th align="left" id="d159467e147">

Do this

</th></tr></thead><tbody><tr><td id="d159467e153">

**Integrate with Employee Slate for Moveworks**

</td><td>

1.  [Set up EmployeeWorks Web App](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/empworks-set-up-moveworks.md).

This includes configuring Moveworks chatbot for EmployeeWorks Web App and configuring EmployeeWorks Web App for Moveworks.

2.  [Configure Employee Slate for Moveworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/config-es-cbs-moveworks.md)
    1.  Navigate to **Admin** &gt; **Admin Home**.

\[Omitted image "employeeworks-mw-admin-menu.png"\] Alt text: Admin menu listing Admin Home and other administration pages.

    2.  In the **Manage your products** section on Admin Home, select the **ServiceNow EmployeeWorks Web App** card.

\[Omitted image "employeeworks-mw-manage-products.png"\] Alt text: Admin Home page with product cards, including ServiceNow EmployeeWorks Web App.

    3.  Select **Start new setup**.

\[Omitted image "employeeworks-mw-start-new-setup.png"\] Alt text: EmployeeWorks Web App setup page with options to set up for the first time or move existing work from another instance.

    4.  On the **Apps and plugins** page, select the install icon for **ServiceNow EmployeeWorks Web App**.

When the installation is complete, the app appears on the **Installed** tab and EmployeeWorks Web App is ready to configure.

\[Omitted image "employeeworks-mw-install-app.png"\] Alt text: Product Hub page for ServiceNow EmployeeWorks Web App showing the Configure button and the Installed tab with ServiceNow EmployeeWorks Web App and ServiceNow EmployeeWorks Web App Extended.

    5.  After the installation, go back to the Product Hub page and select **Configure**.
    6.  In the Configuration Console, select each section to set up EmployeeWorks Web App.

The Configuration Console page opens, showing the overall setup status and a card for each configuration section. The setup status displays the percentage of sections completed.

    7.  On the Configuration Summary menu, follow through the steps. For description of the field values, see [Employee Slate for Moveworks configuration menu](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/es-moveworks-cbs-fsummary.md).
    8.  Select **Mark as configured** after finishing configuration of each section.
    9.  In the Configuration Console, scroll down to the **Configuration activity** section and verify that **Moveworks setup** displays in the **Configuration items** tab.

\[Omitted image "employeeworks-configuration-console.png"\] Alt text: Configuration Console page showing the Configuration Summary menu and the Configuration activity table.

    10. After all sections are complete, select **Package and download** to export the configuration.

For more information, see [Employee Slate for Moveworks configuration menu](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/es-moveworks-cbs-fsummary.md).

3.  Install the following plugins from the MoveWorks Marketplace and follow the on-screen instructions to complete the installation.
    -   Outage Lookup plugin
    -   IT Walk-up Visits plugin


</td></tr><tr><td id="d159467e319">

**Integrate with Employee Slate \(built for Now Assist\)**

</td><td>

1.  Navigate to **Admin** &gt; **Admin Home**.

\[Omitted image "employeeworks-admin-menu.png"\] Alt text: Admin menu listing Admin Home and other administration pages.

2.  In the **Manage your products** section, select the **Employee Slate \(built for Now Assist\)** card.

\[Omitted image "employeeworks-manage-products.png"\] Alt text: Admin Home page with product cards, including Core Business Suite and Employee Slate built for Now Assist.

3.  Select **Start new setup**.

\[Omitted image "employeeworks-start-new-setup.png"\] Alt text: Employee Slate setup page with options to set up for the first time or move existing work from another instance.

4.  In the Application Manager page, select **Install**.

A message appears when the installation is complete and Employee Slate \(built for Now Assist\) is ready to configure.

\[Omitted image "employeeworks-install-app.png"\] Alt text: Application Manager page for Employee Slate showing the Install button.

5.  After the installation, go back to the Product Hub page and select **Configure**.
6.  In the Configuration Console, select each section to set up Employee Slate \(built for Now Assist\).

The Configuration Console page opens, showing the overall setup status and a card for each configuration section. The setup status displays the percentage of sections completed.

7.  On the Configuration Summary menu, follow through the steps.

For a description of the field values, see [Employee Slate for Now Assist configuration menu](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/es-na-cbs-fsummary.md).

8.  Select **Mark as configured** after finishing configuration of each section.
9.  After all sections are complete, select **Package and download** to export the configuration.

For more information, see [Configure Employee Slate for Now Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/config-es-cbs-na.md).

</td></tr></tbody>
</table>3.  To customize your walk-up experience, refer to [Configuring Walk-up Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/walk-up-experience/walkup-experience-configuration.md).


