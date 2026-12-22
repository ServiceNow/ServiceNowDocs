---
title: Import schedules for Service Graph Connector for Tanium Atlas
description: The initial run of the SG-Tanium-Atlas Hardware-Software scheduled import job performs a full data pull. All endpoints and any sensors that you activated are imported in the full data pull. Subsequently, the delta pull import schedules import an endpoint when a trigger sensor for the import schedule is modified.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-import-schedules-tanium-atlas.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: reference
last_updated: "2026-11-24"
reading_time_minutes: 3
breadcrumb: [Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Import schedules for Service Graph Connector for Tanium Atlas

The initial run of the SG-Tanium-Atlas Hardware-Software scheduled import job performs a full data pull. All endpoints and any sensors that you activated are imported in the full data pull. Subsequently, the delta pull import schedules import an endpoint when a trigger sensor for the import schedule is modified.

## Import schedules

The following table lists the import schedules for the Service Graph Connector for Tanium Atlas.

<table id="table_g2t_s4q_3lc"><thead><tr><th>

Import schedule

</th><th>

Parent import schedule

</th><th>

Run type

</th><th>

Active as shipped

</th><th>

Order

</th></tr></thead><tbody><tr><td>

SG-Tanium-Atlas Hardware-Software

</td><td>

-

</td><td>

Weekly

</td><td>

No

</td><td>

100

</td></tr><tr><td>

SG-Tanium-Atlas Remove Software

</td><td>

SG-Tanium-Atlas Hardware-Software

</td><td>

Runs after the SG-Tanium-Atlas Hardware-Software scheduled import job runs

</td><td>

Yes

</td><td>

200

</td></tr><tr><td>

SG-Tanium-Atlas Hardware Delta

</td><td>

SG-Tanium-Atlas Hardware-Software

</td><td>

Daily

</td><td>

No

</td><td>

300

</td></tr><tr><td>

SG-Tanium-Atlas Identity-Network Delta

</td><td>

SG-Tanium-Atlas Hardware Delta

</td><td>

Runs after the SG-Tanium-Atlas Hardware Delta scheduled import job runs

</td><td>

Yes

</td><td>

400

</td></tr><tr><td>

SG-Tanium-Atlas Installed Applications Delta

</td><td>

SG-Tanium-Atlas Hardware Delta

</td><td>

Runs after the SG-Tanium-Atlas Hardware Delta scheduled import job runs

</td><td>

Yes

</td><td>

500

</td></tr><tr><td>

SG-Tanium-Atlas Additional Sensors Delta

</td><td>

SG-Tanium-Atlas Hardware Delta

</td><td>

Runs after the SG-Tanium-Atlas Hardware Delta scheduled import job runs

</td><td>

Yes

</td><td>

600

</td></tr><tr><td>

SG-Tanium-Atlas Usage

</td><td>

SG-Tanium-Atlas Hardware-Software

</td><td>

Monthly \(day 1\)**Note:** The SG-Tanium-Atlas Usage import schedule runs only when the SAM \(com.snc.samp\) plugin is active.

</td><td>

No

</td><td>

700

</td></tr></tbody>
</table>**Note:** Do not modify the **Order** values of the import schedules.

The SG-Tanium-Atlas Remove Software and SG-Tanium-Atlas Hardware Delta import schedules run only after you activate and run the SG-Tanium-Atlas Hardware-Software parent import schedule \(see [Configure Service Graph Connector for Tanium Atlas using SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgcc-configure-tanium-atlas.md)\).

The SG-Tanium-Atlas Identity-Network Delta, SG-Tanium-Atlas Installed Applications Delta, and SG-Tanium-Atlas Additional Sensors Delta run only after you activate and run the SG-Tanium-Atlas Hardware Delta parent import schedule. To activate the SG-Tanium-Atlas Hardware Delta import schedule, navigate to **All** &gt; **Service Graph Connectors** &gt; **Tanium Atlas** &gt; **Import schedules**, select the **SG-Tanium-Atlas Hardware Delta** import schedule, and then set the schedule to **Active**.

The SG-Tanium-Atlas Remove Software import schedule runs after the initial run of the SG-Tanium-Atlas Hardware-Software parent import schedule. This import schedule loads software records that can be deleted.

## Delta pull import schedules

The initial run of the SG-Tanium-Atlas Hardware-Software scheduled import job performs a full data pull. All endpoints and any sensors that you activated are imported in the full data pull. Subsequently, the delta pull import schedules fetch an endpoint when a trigger sensor for the import schedule is modified.

The first run of the delta pull import schedules uses the `Last run datetime` value of the SG-Tanium-Atlas Hardware-Software import schedule. Subsequently, the delta pull import schedules use their own `Last run datetime` value. If a delta run fails, the next delta run retries the same period.

The following table lists the delta pull scheduled import jobs and the sensors that trigger each import job when modified.

|Delta pull import schedule|Data source|Trigger sensors that initiate a delta pull when modified|
|--------------------------|-----------|--------------------------------------------------------|
|SG-Tanium-Atlas Hardware Delta|SG-Tanium-Atlas Hardware Delta|Physical Disk, CPU Details, Is Virtual, RAM, Operating System, Total Memory, Manufacturer, Model, Computer Serial Number, OS Platform, CPU Manufacturer, Custom Tags, Service Pack|
|SG-Tanium-Atlas Identity-Network Delta|SG-Tanium-Atlas Identity-Network|Tanium Client IP Address, Asset Network Adapter, Domain Name, Computer Name|
|SG-Tanium-Atlas Installed Applications Delta|SG-Tanium-Atlas Installed Applications|Asset Installed Applications, Asset SIU Installed Products|
|SG-Tanium-Atlas Additional Sensors Delta|SG-Tanium-Atlas Additional Sensors|Physical Disk, Logical Disk, Computer Serial Number, OS Platform, Asset Installed Applications, Asset SIU Installed Products, and all additional sensors that you activated|

