---
title: Workday configuration for worker time off and leave of absence report
description: Retrieve the worker time off and leave of absence request data based on Employee ID by creating the worker time off and leave of absence report.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/wdhr-worker-time-off-loa-rep.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 2
breadcrumb: [Workday HR Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Workday configuration for worker time off and leave of absence report

Retrieve the worker time off and leave of absence request data based on Employee ID by creating the worker time off and leave of absence report.

## Before you begin

-   Role required: Confirm that you have the access to create reports.
-   User who creates this report must have report creation access.
-   User must have access to the **All Active and Terminated Workers** report data source.
-   Create all calculated fields for this report before developing the report, so that all fields are available while creating the report.
-   While creating the report, ensure that the report name, report field names, or column heading override for the respective field \(if given in the report document\) are the same as in the report document. Report field labels must match the report document. Otherwise, the developed action fails.
-   While creating the filter, ensure that you add parenthesis.
-   All reports must be owned by the ISU user, which is used for accessing these actions on the ServiceNow platform.
-   In the **Advanced** section, select the **Enable as webservice** option.

Create the following calculated fields so that they can be used while developing the report.

-   Calculated field 1: Create **True/False Condition** type calculated field named **CF\_time\_off\_is\_approved**.

    \[Omitted image "wdhr-worker-time-off-loa-rep-1.png"\] Alt text: CF\_time\_off\_is\_approved True/False Condition calculated field configuration

-   Calculated field 2: Create **Extract Multi-Instance** type calculated field named **CF\_approved\_time\_off**.

    \[Omitted image "wdhr-worker-time-off-loa-rep-2.png"\] Alt text: CF\_approved\_time\_off Extract Multi-Instance calculated field configuration


## Procedure

1.  Access the Create Custom Report task.

2.  Provide the report name such as, `CR_Worker_time_off_and_leave_of_absence_request`.

3.  Select report type as **Advanced**.

4.  Clear the **Optimized for performance** option.

5.  Select **Data Source** as **All Active and Terminated Workers**.

6.  Do not select the **Temporary report** option and click **OK**.

    \[Omitted image "wdhr-worker-time-off-loa-rep-3.png"\] Alt text: View Custom Report page after the report is created

7.  Select the report business object and report fields as given below.

    \[Omitted image "wdhr-worker-time-off-loa-rep-4.png"\] Alt text: Columns tab showing business objects and report fields

8.  In **Group Column Headings** section, select the value as given below.

    \[Omitted image "wdhr-worker-time-off-loa-rep-5.png"\] Alt text: Group Column Headings configuration

9.  In **Filter** section, select the value as given below.

    Ensure to add parenthesis.

    \[Omitted image "wdhr-worker-time-off-loa-rep-6.png"\] Alt text: Filter on instances configuration with parenthesis

10. In **Prompts** section, select the **Populate Undefined Prompt Defaults** option.

    \[Omitted image "wdhr-worker-time-off-loa-rep-7.png"\] Alt text: Prompts section with Populate Undefined Prompt Defaults option selected

11. Select the value of prompts as given below under **Prompt Defaults** section.

    Make sure the **Label For Prompt XML Alias** of all prompt fields is the same as shown below.

    \[Omitted image "wdhr-worker-time-off-loa-rep-8.png"\] Alt text: Prompt Defaults table with Employee ID prompt and Label For Prompt XML Alias

12. In **Advanced** section, select the **Enable as webservice** option and click **OK**.

13. Once report configuration is done, select the three dots icon and navigate to **Web Services** &gt; **View URLs**.

    \[Omitted image "wdhr-worker-time-off-loa-rep-9.png"\] Alt text: Actions menu with Web Services and View URLs option

14. Provide the **Employee ID** for which you want to extract the data.

    \[Omitted image "wdhr-worker-time-off-loa-rep-10.png"\] Alt text: View URLs Web Service page prompting for Employee ID

15. In **View URLs Web Service** page, click the marked icon under the **CSV** section.

    A new browser tab opens.

    \[Omitted image "wdhr-worker-time-off-loa-rep-11.png"\] Alt text: View URLs Web Service page with the CSV section

16. Review the RaaS URL of the report in the new browser tab and obtain the following details from the link.

    \[Omitted image "wdhr-worker-time-off-loa-rep-12.png"\] Alt text: RaaS URL displayed in the browser tab

    -   `https://wd2-impl-services1.workday.com` is the base URL of the customer's Workday tenant.
    -   **Tenant\_Name** is the customer's Workday tenant.
    -   **Report\_Owner\_user\_name** is the user name of the report's owner.
    -   **Report\_Name** is the report name.

