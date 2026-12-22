---
title: Specify a to-do item for patients
description: Add a to-do item that patients in your healthcare organization must complete as part of their healthcare activity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-and-life-sciences-service-management-core/hcls-config-to-do-items.html
release: brazil
product: Healthcare and Life Sciences Service Management Core
classification: healthcare-and-life-sciences-service-management-core
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Healthcare and Life Sciences Service Management Core, Healthcare and Life Sciences Service Management, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Specify a to-do item for patients

Add a to-do item that patients in your healthcare organization must complete as part of their healthcare activity.

## Before you begin

Set the application scope to Healthcare and Life Sciences using the application picker. For more information, see [Application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_ApplicationPicker.md).

Role required: admin

## Procedure

1.  Enter `sys_properties.list` in the navigation filter, and then open the **sn\_hcls.to.do.tasks.list** property.

2.  In the **Value** field, enter a task table name that is displayed as a to-do item on a patient portal.

    For multiple entries, separate the task table names with commas.

3.  Click **Update**.


**Related topics**  


[Healthcare and Life Sciences Service Management Core properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-and-life-sciences-service-management-core/hcls-properties.md)

