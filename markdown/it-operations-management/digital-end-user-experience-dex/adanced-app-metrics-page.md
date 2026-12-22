---
title: Advanced app metrics page
description: The Advanced app metrics page displays health, cache, management point, log, and inventory details for the Microsoft Configuration Manager \(MCM\) client on a device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/adanced-app-metrics-page.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Device details pages, DEX Application and Device Health reference, Reference, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Advanced app metrics page

The Advanced app metrics page displays health, cache, management point, log, and inventory details for the Microsoft Configuration Manager \(MCM\) client on a device.

## Advanced app metrics for MCM

<table id="table_oly_jtv_w2c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

MCM installed

</td><td>

Indication of whether the MCM client is installed on the device.Value *True* or *False*

</td></tr><tr><td class="sub-head" colspan="2">

General

</td></tr><tr><td>

MCM running

</td><td>

Indication of whether the MCM client service is active.

</td></tr><tr><td>

Site code

</td><td>

Assigned Configuration Manager site the client belongs to.

</td></tr><tr><td>

Free cache size

</td><td>

Unused space available in the client cache.

</td></tr><tr><td>

MCM version

</td><td>

Installed version of the MCM client.

</td></tr><tr><td>

Total cache size

</td><td>

Full capacity allocated for MCM caching.

</td></tr><tr><td>

Provisioning mode state

</td><td>

Indication of whether the client is in provisioning mode during setup.

</td></tr><tr><td>

MCM eval

</td><td>

Timestamp of the most recent client health evaluation.

</td></tr><tr><td>

Client health status

</td><td>

Overall status of the client’s health.

</td></tr><tr><td>

Number of client crashes

</td><td>

Count of crashes related to the MCM client.

</td></tr><tr><td class="sub-head" colspan="2">

Management points

</td></tr><tr><td>

Pending management point update

</td><td>

Indication of whether there are any pending updates for the client from the management point.

</td></tr><tr><td>

Current management point

</td><td>

Main server the client communicates with.

</td></tr><tr><td>

Internet management point FQDN

</td><td>

Cloud-based server endpoint \(fully qualified domain name\) for internet-managed devices.

</td></tr><tr><td>

DP management point

</td><td>

Distribution point server used for content downloads.

</td></tr><tr><td class="sub-head" colspan="2">

Log related

</td></tr><tr><td>

Log max history

</td><td>

Number of log versions retained.

</td></tr><tr><td>

Log max size \(KB\)

</td><td>

Maximum log file size before rollover.

</td></tr><tr><td>

Log level

</td><td>

Detail level of the logs being captured.

</td></tr><tr><td>

Is log enabled

</td><td>

Indication of whether logging is turned on.

</td></tr><tr><td class="sub-head" colspan="2">

Inventory actions

</td></tr><tr><td>

Data Discovery Record cycle

</td><td>

Cycle that gathers system and user discovery data for the CM database.

</td></tr><tr><td>

Software Inventory cycle

</td><td>

Cycle that collects details about installed software.

</td></tr><tr><td>

Hardware Inventory cycle

</td><td>

Cycle that gathers information about hardware specifications.

</td></tr><tr><td>

File Collection cycle

</td><td>

Cycle that copies designated files from the client to the server.

</td></tr><tr><td class="sub-head" colspan="2">

Scheduled task details

</td></tr><tr><td>

Configuration Manager Idle Detection

</td><td>

Task that identifies idle times for running background tasks.

</td></tr><tr><td>

Configuration Manager Health Evaluation

</td><td>

Task that validates client health and auto-fixes known issues.

</td></tr></tbody>
</table>**Parent Topic:**[Device details pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/user-device-details-pages.md)

