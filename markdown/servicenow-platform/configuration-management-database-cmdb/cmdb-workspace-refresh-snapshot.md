---
title: Refresh the snapshot
description: Refresh the snapshot to recalculate the figures from your current CMDB data, for example after you load more data or add connectors.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-refresh-snapshot.html
release: australia
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [exposure snapshot, security snapshot, exposure snapshot dashboard, refresh snapshot]
breadcrumb: [Configure, CMDB Workspace, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Refresh the snapshot

Refresh the snapshot to recalculate the figures from your current CMDB data, for example after you load more data or add connectors.

## Before you begin

Role required: CMDB administrator \(sn\_cmdb\_admin\)

## Procedure

1.  Navigate to **Workspaces** &gt; **CMDB Workspace** and then select Insights on the CMDB Workspace menu bar.

2.  On the Insights view, select **View Snapshot** in the Exposure Snapshot tile.

    The Exposure Snapshot dashboard is displayed.

3.  Select **Refresh snapshot**.


## Result

-   The refresh process is started. The current figures stay visible until the refresh completes.
-   **Refresh snapshot** isn't available while a snapshot is running.
-   Before you complete your snapshot, a refresh calculates a partially locked snapshot. After you complete it, a refresh calculates a full snapshot and creates a new PDF report.
-   You get an email when the refresh completes or fails. If the refresh fails, the dashboard shows that the refresh failed and keeps the last complete figures. Select **Refresh snapshot** to try again.

**Parent Topic:**[Configuring CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/configuring-cmdb-workspace.md)

**Related topics**  


[Insights view in CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-insights-view.md)

[Exposure Snapshot dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-prereqs-exp-snapshot.md)

[Exposure Snapshot properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-ws-exposure-snapshot-properites.md)

