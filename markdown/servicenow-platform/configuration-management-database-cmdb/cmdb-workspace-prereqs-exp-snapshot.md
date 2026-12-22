---
title: Exposure Snapshot dashboard
description: The Exposure Snapshot dashboard provides an overview of potential security exposure in your environment: gaps in endpoint agent coverage, the number of versions of the same software installed, and installed software and operating system versions associated with known exploited vulnerabilities. The dashboard is built only from data already in your CMDB.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-prereqs-exp-snapshot.html
release: australia
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 6
keywords: [exposure snapshot, security snapshot, exposure snapshot dashboard]
breadcrumb: [Reference, CMDB Workspace, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Exposure Snapshot dashboard

The Exposure Snapshot dashboard provides an overview of potential security exposure in your environment: gaps in endpoint agent coverage, the number of versions of the same software installed, and installed software and operating system versions associated with known exploited vulnerabilities. The dashboard is built only from data already in your CMDB.

## Exposure Snapshot requirements

The Exposure Snapshot is available only if all of the following conditions are met:

-   Exposure Snapshot service is enabled for your instance. This happens automatically on eligible instances hosted in ServiceNow's US commercial data centers. Exposure Snapshot isn't available on Government Community Cloud, FedRAMP, or other regulated environments, or on self-hosted instances.
-   CMDB 360 is activated: The ITOM Discovery License plugin \(com.snc.itom.discovery.license\) is active, and the **glide.identification\_engine.multisource\_enabled** property is set to true.
-   The system property **sn\_cmdb\_ws.exposure\_snapshot.enabled** is set to true. \(default\)
-   Your session is in the global domain, or your instance doesn't use domain separation.
-   You have the sn\_cmdb\_admin role.

If any of these requirements aren't met, the tile isn't shown, and opening the dashboard shows Exposure Snapshot isn't available.

## Supported connectors

A device counts as covered when one of these Service Graph Connectors reports it through CMDB 360:

-   Endpoint protection: CrowdStrike, Microsoft Defender, SentinelOne, Trellix
-   Endpoint management: Intune, Jamf Pro, Tanium Asset, VMware Workspace ONE UEM

CMDB admins can count another product, or stop counting one, by adding or deactivating records in the Exposure Snapshot Connector \[sn\_cmdb\_ws\_exposure\_connector\] list. Changes apply from the next snapshot.

## Data readiness

Each section is shown in the dashboard only when the most recent complete snapshot has enough data. The following table lists the minimum data requirements for each section in the dashboard:

|Section|Minimum data \(default\)|
|-------|------------------------|
|Unmanaged devices \(and the dashboard as a whole\)|500 devices|
|Version fragmentation|50 software titles, at least 10 of them with two or more versions, and the device minimum|
|Active exposure|50 software titles, at least 10 of them with two or more versions, and the device minimum|

If the device minimum isn't met, the dashboard shows a not enough data message instead of the results. If only the software minimums aren't met, the Version fragmentation and Active exposure sections display a message that there is not enough data yet to show these sections.

Snapshots don't refresh on their own. If a snapshot was taken before enough data was loaded, [refresh the snapshot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-refresh-snapshot.md) after the data is loaded. If a refresh is already running, check again later.

## How snapshots are created

The Exposure Snapshot dashboard shows the most recent complete snapshot. It doesn't recalculate figures when you open it, and it doesn't refresh on its own. A snapshot is calculated in the background only:

-   Once, automatically, within an hour after Exposure Snapshot is available on your instance. This first snapshot is partially locked.
-   When you [complete your snapshot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-review-exposure-snapshot.md). This full snapshot unlocks the dashboard.
-   When you [refresh the snapshot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-refresh-snapshot.md).

The **Last updated** time in the dashboard header shows when the current snapshot was taken. Only one snapshot can run at a time.

## Partially locked dashboard

Until you complete your snapshot, the dashboard is partially locked. The following table lists the widgets which are partially locked until the snapshot is completed:

<table id="table_vxh_dv2_4lc"><tbody><tr><td>

**Widget**

</td><td>

**Before you complete your snapshot**

</td></tr><tr><td>

Endpoint protection

</td><td>

Shown

</td></tr><tr><td>

Endpoint management

</td><td>

Shown

</td></tr><tr><td>

Unmanaged devices by operating system

</td><td>

Locked

</td></tr><tr><td>

Most versions in use

</td><td>

Shown

</td></tr><tr><td>

Widest version spreads

</td><td>

Shown, with three columns locked

</td></tr><tr><td>

All Active exposure widgets

</td><td>

Locked

</td></tr></tbody>
</table>## Sections in Exposure Snapshot dashboard

The Exposure Snapshot dashboard displays the following details:

-   **Unmanaged devices**

    Shows devices that have no endpoint protection or endpoint management agent reporting to the CMDB. Devices are computers in the Computer \[cmdb\_ci\_computer\] class and its child classes. By default, devices that are Retired, Stolen, or Absent are excluded. A device counts as covered when a supported endpoint protection or endpoint management Service Graph Connector reports it through CMDB 360. For the supported connectors, see Exposure Snapshot requirements.

    -   Endpoint protection coverage:

        The percentage and number of devices with no endpoint protection \(EDR\) agent reporting.

    -   Endpoint management coverage:

        The percentage and number of devices with no endpoint management agent reporting.

    -   Unmanaged devices by operating system:

        A bar chart, grouped by operating system family, of devices that have neither an endpoint protection nor an endpoint management agent reporting. Available after you complete your snapshot.

    **Note:** A device with no agent reporting doesn't necessarily lack the agent. The figures reflect only what your connectors report to the CMDB.

-   **Version fragmentation**

    Shows software titles that have several versions installed across your environment. Many versions of the same software can add operational complexity and security exposure. By default, versions are compared at the major.minor level. Mobile editions are counted separately and labeled \(mobile\). Figures come from Software Installation \[cmdb\_sam\_sw\_install\] records when Software Asset Management is installed, and from Software Instance \[cmdb\_software\_instance\] records otherwise.

    -   Most versions in use:

        A bar chart of the software titles with the most versions in use.

    -   Widest version spreads:

        A table of software titles. For each title, the number of versions, the newest version and its device count, the most common version and its device count are shown. Titles whose most common version is also the newest are dimmed, so titles that lag behind stand out. Until you complete your snapshot, the Devices on newest, Most common version, and Devices on most common columns are locked.

    **Note:** By default, both widgets list up to ten titles, and no manufacturer takes more than half of them.

-   **Active exposure**

    Identifies installed software and operating system versions that match known vulnerabilities \(CVEs\), based on Armis vulnerability intelligence. By default, only CVEs with a CVSS score of 8 or higher are shown, including CVEs marked CISA KEV or Early Warning. CVEs without a CVSS score are always shown. These findings are matches between versions and vulnerabilities. They don't mean that a device has been attacked or compromised. Active exposure is available after you complete your snapshot.

    -   Vulnerable Applications and Devices:

        A bar chart of software versions with matching vulnerabilities, by number of devices.

    -   Breakdown by version:

        For each software version, the number of devices and the matching CVEs are shown. Select a CVE to see its details.

    -   Vulnerable Operating Systems and Devices:

        A bar chart of operating systems \(OS\) versions with matching vulnerabilities, by number of devices.

    -   Breakdown by version:

        For each OS version, the number of devices and the matching CVEs are shown. Select a CVE to see its details.

    CVEs in the CISA Known Exploited Vulnerabilities \(KEV\) catalog are marked CISA KEV. CVEs flagged by Armis Early Warning are marked Early Warning. Investigate devices with these markers first. If no operating system version matches a vulnerability, the operating system widgets aren't shown.


**Parent Topic:**[CMDB Workspace reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/reference-cmdb-workspace.md)

**Related topics**  


[Insights view in CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-insights-view.md)

[Complete your snapshot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace-review-exposure-snapshot.md)

[Exposure Snapshot properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-ws-exposure-snapshot-properites.md)

