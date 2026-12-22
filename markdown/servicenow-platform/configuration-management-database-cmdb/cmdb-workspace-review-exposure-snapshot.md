---
title: Complete your snapshot
description: Complete your snapshot to unlock the full Exposure Snapshot, including active exposure, and to get the Security Exposure Snapshot PDF report.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-review-exposure-snapshot.html
release: australia
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
keywords: [exposure snapshot, security snapshot, exposure snapshot dashboard, complete snapshot]
breadcrumb: [Configure, CMDB Workspace, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Complete your snapshot

Complete your snapshot to unlock the full Exposure Snapshot, including active exposure, and to get the Security Exposure Snapshot PDF report.

## Before you begin

Role required: CMDB administrator \(sn\_cmdb\_admin\)

To check for active exposure, the software and operating system versions in your CMDB are checked against Armis vulnerability intelligence.

-   What is shared: Software names and versions \(vendor, product, version\), and operating system names and versions, including build. Each version is sent once, with no link to a device.
-   What is never shared: Device or CI names, IP addresses, host names, users, device counts, your instance name, or anything else that identifies your company.
-   The versions are checked once and aren't kept after processing. For full details, see KB3239730.

Complete your snapshot is available after the first snapshot completes. You complete your snapshot only once. After that, the dashboard stays unlocked.

## Procedure

1.  Navigate to **Workspaces** &gt; **CMDB Workspace** and then select Insights on the CMDB Workspace menu bar.

2.  In the Exposure Snapshot tile, select **View Snapshot**.

3.  Select **Complete your snapshot**.

    The link in the Active exposure section also opens the same dialog.

4.  In the dialog, review what is shared and what is never shared.

    To see the full details, select **Read exactly what is shared**.

5.  Select **Share and unlock**.

    Selecting **Share and unlock** is your consent to share this information. Your name, the time, and the snapshot's report ID are recorded on your instance.


## Result

-   The dashboard shows "Completing your snapshot" while the full snapshot is generated. On large CMDBs this can take a few hours.
-   When the full snapshot completes, the dashboard unlocks and you get an email with a link to the dashboard.
-   The Security Exposure Snapshot report is generated on your instance. Select **Download report \(PDF\)** in the banner.
-   If the full snapshot fails, you get an email and the dashboard that the full snapshot could not be generated. Select Refresh snapshot to try again.

The PDF report contains the same sections as the unlocked dashboard and is in English. It's stored on your instance. Only users with the sn\_cmdb\_admin role can download it, and it isn't sent by email. Each full snapshot creates its own report, and the dashboard always offers the report of the current snapshot.

**Parent Topic:**[Configuring CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/configuring-cmdb-workspace.md)

**Related topics**  


[Insights view in CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-insights-view.md)

[Exposure Snapshot dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-prereqs-exp-snapshot.md)

[Exposure Snapshot properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-ws-exposure-snapshot-properites.md)

