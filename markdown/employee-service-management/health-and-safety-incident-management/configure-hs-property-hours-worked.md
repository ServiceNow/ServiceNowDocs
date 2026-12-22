---
title: Configure property to set employee hours worked
description: Configure the property that sets the total number of employee hours worked for your organization in the past 12 months. These hours are for the entire organization and aren't broken down per establishment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-incident-management/configure-hs-property-hours-worked.html
release: brazil
product: Health and Safety Incident Management
classification: health-and-safety-incident-management
topic_type: task
last_updated: "2026-11-11"
reading_time_minutes: 1
breadcrumb: [Configure, Health and Safety Incident Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure property to set employee hours worked

Configure the property that sets the total number of employee hours worked for your organization in the past 12 months. These hours are for the entire organization and aren't broken down per establishment.

## Before you begin

Role required: sn\_ohs\_im.admin

## About this task

-   Frequency rate metrics on the Health and Safety Workspace landing page, such as TCIR and DART, use this property value when an establishment has no total hours worked for the previous calendar year. To calculate the metrics from actual hours, update this property or add the total hours worked for each establishment. For more information, see [Add total hours worked for an establishment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/add-hs-total-hours-worked-establishment.md).
-   This property value also auto-fills the total hours worked in exported injury and illness reports, such as the OSHA 300A form, when the establishment has no annual information.

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety administration** &gt; **Properties**.

2.  In the property **Total Hours Worked**, enter the total number of employee hours worked for your organization in the past 12 months.

    The default value is 2,500,000.

3.  Select **Save**.


**Parent Topic:**[Setting up Health and Safety Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/setting-up-hs-incident-mgmt.md)

