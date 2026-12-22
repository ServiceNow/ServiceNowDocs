---
title: Event table rotation and alert table cleanup
description: Table rotation and scheduled cleanup limit the growth of event and alert data, which helps maintain instance performance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/rotate-tables-purge-data.html
release: australia
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Manage and monitor alerts, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Event table rotation and alert table cleanup

Table rotation and scheduled cleanup limit the growth of event and alert data, which helps maintain instance performance.

## Containing the growth of event tables

By default, the Event Management event \[em\_event\] table uses table rotation. The table rotation schedule specifies that new data is written to one of the tables in the rotation group. By default, the rotation group contains seven tables, numbered 0000 through 0006 \(for example, em\_event0000 and em\_event0001\), and the tables rotate every seven days. When all seven tables have been written, the oldest table is cleared and a new round of writing begins. Events are retained for seven days by default.

If you cannot find an event, it might have rotated out of the event tables after the retention period. The alert that was created from the event remains, so you can still review the alert record.

You can change the rotation schedule and the number of rotation tables. The effect that a change has on instance performance depends on the volume of events and alerts that your infrastructure generates. This volume can range from a few alerts to millions of alerts a day. Consider this volume before you increase the retention period.

To back up events to a custom table, see [Event Management configuration preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/r_EMBestPractice.md).

## Containing the growth of alert tables

By default, a scheduled job cleans out the alert \[em\_alert\] table. The job also cleans up the impact status and alert history tables.

To view older alerts, open the Alert History \[em\_alert\_history\] table.

-   **[Modify event table rotation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/event-table-rotation.md)**  
Table rotation is used by Event Management, by default, to contain the growth of event \[em\_event\] tables within the rotation table group.
-   **[Purge impact status and alert history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_EMConfigurePurge.md)**  
Automatically cleans up outdated impact statuses and alert history from the database to free up space, improve system performance, and ensure only relevant data is retained.
-   **[Alert table clean up](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/auto-close-alerts.md)**  
Scheduled jobs automatically close alerts in the Alerts \[em\_alert\] table that meet specific conditions, reducing alert noise.

**Parent Topic:**[Manage and monitor alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/c_EMAlert.md)

**Related topics**  


[Purge impact status and alert history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_EMConfigurePurge.md)

[Alert table clean up](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/auto-close-alerts.md)

[Table rotation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/c_TableRotation.md)

[Event Management configuration preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/r_EMBestPractice.md)

