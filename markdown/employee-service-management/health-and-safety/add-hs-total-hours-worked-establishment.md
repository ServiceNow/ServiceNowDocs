---
title: Add total hours worked for an establishment
description: Add the total hours worked for an establishment annually.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety/add-hs-total-hours-worked-establishment.html
release: brazil
product: Health and Safety
classification: health-and-safety
topic_type: task
last_updated: "2026-11-11"
reading_time_minutes: 2
breadcrumb: [Health and Safety injury and illness reports, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add total hours worked for an establishment

Add the total hours worked for an establishment annually.

## Before you begin

Role required: sn\_ohs\_im.compliance\_manager

## About this task

Frequency rate metrics on the Health and Safety Workspace landing page, such as TCIR and DART, use the total hours worked for the previous calendar year. The total annual hours information is also used for auto-filing the total hours worked by employees in a year when exporting the injury and illness reports, for example OSHA 300A form, for an establishment. When an establishment has no total hours available for that year in the **Annual information** tab, the system uses the value of the **Total hours worked** system property.

For more information, see [Property to set employee hours worked](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/configure-hs-property-hours-worked.md).

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety Workspace**.

2.  Select the incident management icon \(\[Omitted image "list-icon-hs.png"\] Alt text: Incident Management icon.\).

3.  In the **Lists** tab, under the **Establishments** list, select **All**.

4.  Select to open the establishment record to add the total hours worked to.

5.  In the **Annual information** tab, select **New**.

6.  In the **Year** field, enter the year to add the total hours for and select **Save**.

    The **Periodic total work hours** tab appears for the year.

7.  In the **Periodic total work hours** tab, add the hours worked for each time period in the year.

    1.  Select **New**.

    2.  Select start date and end date for the period.

    3.  In the **Total hours worked** field, enter the total hours worked for the selected period.

    4.  Select **Save**.

8.  Repeat step 7 to add the required number of periods and their hours worked.

9.  Select **Save**.


## Result

-   All periodic hours logged for a year are listed in the **Periodic total work hours** tab of the year.
-   All periodic hours for a year add up to the annual total hours worked for that year. The total hours worked for a year are listed in the **Total hours worked** column under the **Annual information** tab.

**Parent Topic:**[Health and Safety injury and illness reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/injury-illness-reports.md)

