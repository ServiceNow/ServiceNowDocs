---
title: Set up a scheduled job for talent profile generation
description: Customize the frequency of the scheduled job to get an uninterrupted flow of new talent profiles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/setup-schd-job-tp.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Talent Profile, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Set up a scheduled job for talent profile generation

Customize the frequency of the scheduled job to get an uninterrupted flow of new talent profiles.

## Before you begin

Role required: sn\_ta\_hiring\_core.admin/ sn\_ta\_tp.talent\_profile\_admin

## About this task

The **Generate Talent Profiles** scheduled job is run daily by default, once you have created a Talent Definition. Update the execution frequency of the scheduled job or run it manually to add more talent profiles.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs** &gt; **Generate Talent Profiles**.

2.  Change the value of the **Run** field to your preferred option from the default option **Daily**.

    The available options are:

    -   **Daily**
    -   **Weekly**
    -   **Monthly**
    -   **Periodically**
    -   **Once**
    -   **On Demand**
    -   **Business Calendar: Entry Start**
    -   **Business Calendar: Entry End**
    1.  Save your changes by either saving or updating the scheduled job.

    -   To save your changes and stay on the page, select and hold \(or right-click\) to select **Save**.
    -   To save your changes and leave the page, select **Update**.
3.  Select **Execute Now**.


**Parent Topic:**[Configuring Talent profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/config-tp.md)

