---
title: Exposure Snapshot properties
description: Exposure Snapshot properties are in the CMDB Workspace \(sn\_cmdb\_ws\) application scope, and their names start with sn\_cmdb\_ws.exposure\_snapshot. Only users with the sn\_cmdb\_admin role can view and change them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-ws-exposure-snapshot-properites.html
release: australia
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [exposure snapshot, security snapshot, exposure snapshot dashboard, system properties, exposure snapshot properties]
breadcrumb: [Reference, CMDB Workspace, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Exposure Snapshot properties

Exposure Snapshot properties are in the CMDB Workspace \(sn\_cmdb\_ws\) application scope, and their names start with sn\_cmdb\_ws.exposure\_snapshot. Only users with the sn\_cmdb\_admin role can view and change them.

If a property holds a value that isn't valid, its default is used. Properties that affect how a snapshot is calculated apply from the next snapshot. To apply them, refresh the snapshot. The data readiness minimums and the consent KB article apply the next time the dashboard loads.

The following table lists the general properties for Exposure snapshot:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.enabled|true|Turns Exposure Snapshot on or off on your instance. When false, the tile and the dashboard are hidden, no snapshot is calculated, and you can't refresh or complete the snapshot. Earlier snapshots are kept and are shown again when you set it back to true.|
|sn\_cmdb\_ws.exposure\_snapshot.retention\_days|90|Number of days snapshot history is kept. Older snapshots are deleted when a new snapshot completes. The current snapshot, and the full snapshots created when you complete or refresh your snapshot, are always kept.|
|sn\_cmdb\_ws.exposure\_snapshot.consent.kb\_article|KB3239730|KB article that **Read exactly what is shared** opens from the Complete your snapshot dialog box. Must be KB followed by 7 digits.|

The following table lists the properties for the Unmanaged devices section:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.device.excluded\_install\_status|7,8,100|Comma-separated install status values of devices that are left out of every figure. The default excludes Retired, Stolen, and Absent devices. For example, add 6 to also exclude devices that are In Stock.|
|sn\_cmdb\_ws.exposure\_snapshot.coverage.max\_age\_days|0|Counts a device as covered only if its connector data was updated in the last number of days you set. 0 counts connector data of any age. Use it when connectors keep data for agents that were removed.|

The following table lists the properties for the Version fragmentation section:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.fragmentation.version\_granularity|major\_minor|How versions are compared. major\_minor compares the first two parts of the version, so 153.0.4234.46 and 153.0.4234.50 both count as 153.0. Every build is considered as its own version.|
|sn\_cmdb\_ws.exposure\_snapshot.fragmentation.mobile\_classes|cmdb\_ci\_handheld\_computing|Comma-separated CI classes, including their child classes, whose software is counted as a separate mobile edition and labeled \(mobile\).|
|sn\_cmdb\_ws.exposure\_snapshot.fragmentation.rows|10|Number of software titles shown in Most versions in use and Widest version spreads, on the dashboard and in the PDF report. A whole number from 1 to 20. No manufacturer takes more than half of the titles.|
|sn\_cmdb\_ws.exposure\_snapshot.fragmentation.partition\_length|1|How software data is split into batches while a snapshot is calculated: 0 \(no batches\), 1, or 2 \(smaller batches\). Set it to 2 if a snapshot fails because there are too many software titles.|

The following table lists properties for the Active Exposure section:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.exposure.cvss\_threshold|8|Lowest CVSS score a CVE must have to be shown in Active exposure and in the PDF report, including CVEs marked CISA KEV or Early Warning. CVEs without a CVSS score are always shown. A number of 0 or more.|
|sn\_cmdb\_ws.exposure\_snapshot.exposure.timeout\_seconds|30|Maximum time, in seconds, for each vulnerability lookup request, from 1 to 120. A request that times out is retried automatically, up to three times. Raise it if lookups keep timing out.|

The following table lists the data readiness properties for Exposure snapshot:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.readiness.min\_device|500|Minimum number of devices for the dashboard to show any section.|
|sn\_cmdb\_ws.exposure\_snapshot.readiness.min\_software\_titles|50|Minimum number of software titles for the Version fragmentation and Active exposure sections to be shown.|
|sn\_cmdb\_ws.exposure\_snapshot.readiness.min\_fragmented\_titles|10|Minimum number of software titles with two or more versions for the Version fragmentation and Active exposure sections to be shown.|

The following table lists the Snapshot processing properties for Exposure snapshot:

|Property|Default|Description|
|--------|-------|-----------|
|sn\_cmdb\_ws.exposure\_snapshot.job.time\_budget\_minutes|45|Number of minutes a snapshot runs before it pauses and continues in a new background run. Keep it lower than job.stale\_minutes.|
|sn\_cmdb\_ws.exposure\_snapshot.job.max\_resumes|20|Number of times a snapshot can pause and continue before it fails. Raise it for very large CMDBs.|
|sn\_cmdb\_ws.exposure\_snapshot.job.stale\_minutes|180|A running snapshot that makes no progress for this number of minutes is marked failed, so that a new snapshot can start.|
|sn\_cmdb\_ws.exposure\_snapshot.job.partition\_length|0|How device data for Unmanaged devices is split into batches while a snapshot is calculated: 0 \(no batches\), 1 \(16 batches\), or 2 \(256 batches\). Change it only if snapshots fail because a single step runs too long.|
|sn\_cmdb\_ws.exposure\_snapshot.report.max\_attempts|3|Number of times the PDF report is generated before it's marked failed. Minimum 1.|

**Parent Topic:**[CMDB Workspace reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/reference-cmdb-workspace.md)

**Related topics**  


[Insights view in CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-insights-view.md)

[Exposure Snapshot dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-prereqs-exp-snapshot.md)

[Complete your snapshot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-review-exposure-snapshot.md)

