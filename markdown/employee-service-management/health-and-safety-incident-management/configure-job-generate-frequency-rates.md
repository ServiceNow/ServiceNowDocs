---
title: Configure scheduled jobs to generate frequency rates
description: Configure the scheduled jobs to load the safety frequency rates and verify that the safety metrics on the Health and Safety Workspace landing page are up to date.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-incident-management/configure-job-generate-frequency-rates.html
release: brazil
product: Health and Safety Incident Management
classification: health-and-safety-incident-management
topic_type: task
last_updated: "2026-11-16"
reading_time_minutes: 1
breadcrumb: [Configure, Health and Safety Incident Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure scheduled jobs to generate frequency rates

Configure the scheduled jobs to load the safety frequency rates and verify that the safety metrics on the Health and Safety Workspace landing page are up to date.

## Before you begin

Verify that the application scope is selected as Health and Safety Incident Management PA Content Pack. For more information, see [Application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_ApplicationPicker.md).

Role required: sn\_ohs\_im.admin

## About this task

The **\[OHS\] Safety Metrics** job collects the injury and illness counts and the total hours worked that the frequency rate metrics, such as TCIR and DART, are calculated from. Until the **\[OHS\] Safety Metrics** job has run, these metrics show no data available on the Health and Safety dashboard. The **\[OHS\] Total Hours Worked** job collects the total hours worked for each establishment.

Both jobs are set to run daily by default.

You need to run the **\[OHS\] Safety Metrics** job on demand after you install the Health and Safety Incident Management PA Content Pack or when you update the total hours worked for an establishment, so that the metrics are updated before the next scheduled run.

For information on the other scheduled jobs that collect data for the dashboard, see [Components installed with Health and Safety Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/components-installed-with-hs-incident-mgmt.md).

## Procedure

1.  Navigate to **All** &gt; **Performance Analytics** &gt; **Jobs**.

2.  Search and open the scheduled job.

    -   **\[OHS\] Safety Metrics**
    -   **\[OHS\] Total Hours Worked**
3.  In the **Run** field, set the frequency of the scheduled job.

4.  To activate the scheduled job, select the **Active** check box.

5.  Select **Update**.

    **Note:** To run the scheduled job and update metrics on demand, select **Execute Now**.


**Parent Topic:**[Setting up Health and Safety Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/setting-up-hs-incident-mgmt.md)

