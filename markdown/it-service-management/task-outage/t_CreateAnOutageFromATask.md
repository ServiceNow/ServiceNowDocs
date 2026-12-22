---
title: Create an outage from a task
description: Create an outage from a task record to understand the downtime of a configuration item.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/task-outage/t\_CreateAnOutageFromATask.html
release: brazil
product: Task Outage
classification: task-outage
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Task outages, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an outage from a task

Create an outage from a task record to understand the downtime of a configuration item.

## Before you begin

Role required: itil or admin

## About this task

The **Create Outage** UI action is added for the Task \[task\] table. When the Task-Outage Relationship plugin \(com.snc.task\_outage\) is activated, the Outages related list is added to task forms such as the Incident, Problem, and Change forms. If you have the admin role, you can assign multiple tasks to an outage by configuring the Tasks related list to appear on the Outage form.

## Procedure

1.  Open the task record.

2.  Select the Additional action icon \[Omitted image "AdditionalActions.png"\] Alt text: and then select **Create Outage**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Number|Unique number that identifies the outage.|
    |Configuration Item|Configuration item affected by the outage. To choose a configuration item, select the lookup icon \[Omitted image "look-up-icon.png"\] Alt text:.|
    |Type|Type of the outage.|
    |Begin|Date and time when the outage starts. To populate the field with the current date and time, select the **Begin Outage Now** related link.|
    |End|Date and time when the outage ends. When the outage ends, open the record and enter the date and time, or select the **End Outage Now** related link to populate the field with the current date and time.|
    |Duration|Duration of the outage in days and hours.|
    |Task number|Number of the parent task record that the outage is created from.|
    |Short description|Brief description of the outage.|

4.  Select **Submit**.


**Parent Topic:**[Task outages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/task-outage.md)

