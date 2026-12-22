---
title: Configure Succession Planning Report
description: Configure the Succession Planning report that the action Look up Succession Planning in the Workday HR spoke uses to view the details of succession planning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/configure-succession-planning-report.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Workday HR Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure Succession Planning Report

Configure the Succession Planning report that the action Look up Succession Planning in the Workday HR spoke uses to view the details of succession planning.

## Before you begin

Role required: Confirm that you have the privilege to create the report.

Confirm that you have the access to the data source of the Succession Plans by Organization.

Confirm that all reports are owned by the ISU user.

Confirm that the **Enable as webservice** option in the Advanced section is selected.

## Procedure

1.  Access the Create Custom Report task.

2.  Provide the report name.

3.  Select the report type as **Advanced**.

4.  Deselect the **Optimized for performance** option.

5.  Select the Succession Plans by Organization data source.

6.  Confirm that the temporary report option is deselected, and then select **Ok**.

    \[Omitted image "workday-report63.png"\] Alt text: Workday report.

7.  Select the report business object and report fields as given in the image.

    \[Omitted image "workday-report64.png"\] Alt text: Workday report.

    \[Omitted image "workday-report65.png"\] Alt text: Workday report.

8.  In the Group column heading section, select all business object.

    The Group Column heading for each business object is empty.

    \[Omitted image "workday-report66.png"\] Alt text: Workday report.

9.  In the Sort section, under Sub level sort, select the value as shown.

    \[Omitted image "workday-report67.png"\] Alt text: Workday report.

10. In the Filter section, select the value as given below.

    Add parenthesis as given in the image.

    \[Omitted image "workday-report68.png"\] Alt text: Workday report.

11. In the prompt section, click on **Populate Undefined Prompt Defaults** option.

    \[Omitted image "workday-report69.png"\] Alt text: Workday report.

12. Select the value of prompts as given below under the Prompt default section.

    Make sure the Label For Prompt XML Alias of all prompt fields must be the same as given below.

    \[Omitted image "workday-report70.png"\] Alt text: Workday report.

13. In the advanced section, select **enable as webservice**, and then click **OK**.

14. Select the three dots icon and go to **Web services&gt; view URLs**.

    \[Omitted image "workday-report71.png"\] Alt text: Workday report.

15. Select the organization for which you want to run this report and select the box if you want to include the subordinate organizations.

    \[Omitted image "workday-report72.png"\] Alt text: Workday report.

16. In the View URLs Web Service page, click on marked icon under CSV section.

    \[Omitted image "workday-report73.png"\] Alt text: Workday report.

    A new browser tab displays the following results.

    Details:

    -   https://wd2-impl-services1.workday.com represents the Base URL of customer’s workday tenant.
    -   Tenant\_Name represents customer’s workday tenant.
    -   Report\_Owner\_user\_name represents user name of the report’s owner.
    -   Report\_Name Represents report name.
    \[Omitted image "workday-report74.png"\] Alt text: Workdat report.


