---
title: Modify event table rotation
description: Table rotation is used by Event Management, by default, to contain the growth of event \[em\_event\] tables within the rotation table group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/event-table-rotation.html
release: australia
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Event table rotation and alert table cleanup, Manage and monitor alerts, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Modify event table rotation

Table rotation is used by Event Management, by default, to contain the growth of event \[em\_event\] tables within the rotation table group.

## Before you begin

Role required: evt\_mgmt\_admin

## About this task

Table rotation helps limit the size of event tables.

Each table rotation has a schedule, according to which new data is written to one of the tables in the rotation group. A table rotation group includes the original table plus several additional tables. After the rotation procedure has written the last table in a rotation, the rotation overwrites the first table in the rotation.

By default, the table rotation for Event Management uses seven tables, numbered 0000 through 0006 \(for example, em\_event0000 and em\_event0001\), and rotates them every seven days. Events are therefore retained for seven days.

If an event is missing, it might have rotated out of the event tables after the retention period. The alert that was created from the event remains, so you can still review the alert record.

If you change the rotation schedule or the number of tables, you change how long events are retained. The effect on instance performance depends on the volume of events and alerts that your infrastructure generates. This volume can range from a few alerts to millions of alerts a day. Consider this volume before you increase the retention period.

For information about backing up events to a custom table, see [Event Management configuration preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/r_EMBestPractice.md).

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Table Rotations**.

2.  Select the \[em\_event\] table rotation group to modify.

3.  Edit the required fields.

4.  Select **Update**.


**Parent Topic:**[Event table rotation and alert table cleanup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/rotate-tables-purge-data.md)

**Related topics**  


[Table rotation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/c_TableRotation.md)

[Apply table rotation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_ApplyTableRotation.md)

[Event table rotation and alert table cleanup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/rotate-tables-purge-data.md)

[Event Management configuration preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/r_EMBestPractice.md)

