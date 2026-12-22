---
title: Workday configuration for total rewards report
description: Retrieve the total rewards data for a worker by creating the total rewards report.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/wdhr-total-rewards-rep.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 1
breadcrumb: [Workday HR Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Workday configuration for total rewards report

Retrieve the total rewards data for a worker by creating the total rewards report.

## Before you begin

-   Role required: Confirm that you have the access to create reports.
-   Access to custom report creation.
-   Access to the **All Workers** data source.

## Procedure

1.  Access the Create Custom Report task.

2.  Provide the report name such as, `RPT total rewards`.

3.  Select report type as **Advanced**.

4.  Clear the **Optimized for performance** option.

5.  Select **Data Source** as **All Workers**.

6.  Do not select the **Temporary report** option and click **OK**.

    \[Omitted image "wdhr-total-rewards-rep-1.png"\] Alt text: View Custom Report page after the report is created, with the Data Source set to All Workers

7.  Provide the values in the report as given below.

    \[Omitted image "wdhr-total-rewards-rep-2.png"\] Alt text: Columns tab showing the Worker and Total Rewards Items business objects and report fields

8.  In **Group Column Headings** section, select the value as given below.

    The **Group Column Heading** for each business object is blank.

    \[Omitted image "wdhr-total-rewards-rep-3.png"\] Alt text: Group Column Headings configuration for the Total Rewards Items business object

9.  In **Filter** section, select the value as given below.

    \[Omitted image "wdhr-total-rewards-rep-4.png"\] Alt text: Filter on instances configuration for the Employee ID field

10. In **Prompts** section, select the **Populate Undefined Prompt Defaults** option.

    This option populates all built-in prompts.

    \[Omitted image "wdhr-total-rewards-rep-5.png"\] Alt text: Prompts tab with the Populate Undefined Prompt Defaults option

    **Note:** Make sure the prompts are configured as shown below.

    \[Omitted image "wdhr-total-rewards-rep-6.png"\] Alt text: Prompt Defaults table with the Currency and Employee ID prompts

11. In **Advanced** section, select the **Enable as webservice** option and click **OK**.

12. Once report configuration is done, select the three dots icon and navigate to **Web Services** &gt; **View URLs**.

    \[Omitted image "wdhr-total-rewards-rep-7.png"\] Alt text: Actions menu with the Web Services and View URLs option

13. Select any **Currency** and provide an **Employee ID** in the parameters, and click **OK**.

    \[Omitted image "wdhr-total-rewards-rep-8.png"\] Alt text: View URLs Web Service dialog with Currency and Employee ID fields

14. In **View URLs Web Service** page, click the marked icon under the **CSV** section.

    A new browser tab opens.

    \[Omitted image "wdhr-total-rewards-rep-9.png"\] Alt text: View URLs Web Service page with the CSV section

15. Review the RaaS URL of the report in the new browser tab and obtain the following details from the link.

    \[Omitted image "wdhr-total-rewards-rep-10.png"\] Alt text: RaaS URL displayed in the browser tab

    -   `https://wd2-impl-services1.workday.com` is the base URL of the customer's Workday tenant.
    -   **Tenant\_Name** is the customer's Workday tenant.
    -   **Report\_Owner\_user\_name** is the user name of the report's owner.
    -   **RPT\_total\_rewards** is the report name alias.

