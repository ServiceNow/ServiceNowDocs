---
title: Data mapping for Service Graph Connector for Tanium Atlas
description: Data from the Tanium Atlas data sources is mapped and transformed into the ServiceNow CMDB Configuration Item \(CI\) class definitions using the Robust Transform Engine \(RTE\). Data is inserted into the ServiceNow CMDB using the Identification and Reconciliation Engine \(IRE\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-data-mapping-tanium-atlas.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: reference
last_updated: "2026-10-06"
reading_time_minutes: 3
breadcrumb: [Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Data mapping for Service Graph Connector for Tanium Atlas

Data from the Tanium Atlas data sources is mapped and transformed into the ServiceNow CMDB Configuration Item \(CI\) class definitions using the Robust Transform Engine \(RTE\). Data is inserted into the ServiceNow CMDB using the Identification and Reconciliation Engine \(IRE\).

## Data mapping for Service Graph Connector for Tanium Atlas

When you complete setting up the connection, you can configure the integration to periodically pull data from Tanium Atlas.

The following table lists the data sources, the staging tables, and the target tables as CMDB CI classes for the Service Graph Connector for Tanium Atlas.

<table id="table_data_mapping" class="custom-rows"><thead><tr><th class="filter">

Data source

</th><th>

Staging table

</th><th>

Target tables

</th></tr></thead><tbody><tr><td>

SG-Tanium-Atlas Hardware-Software

</td><td>

SG-Tanium-Atlas Hardware-Software \[sg\_tanium\_atlas\_hardware\_software\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md) [Virtual Machine Instance 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Computer \[cmdb\_ci\_computer\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[File System 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Disk 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Network Adapter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[IP Address 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr><tr><td>

SG-Tanium-Atlas Remove Software

</td><td>

Integration Commons Remove Record \[sn\_cmdb\_int\_util\_remove\_record\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr><tr><td>

SG-Tanium-Atlas Hardware Delta

</td><td>

SG-Tanium-Atlas Hardware-Software \[sg\_tanium\_atlas\_hardware\_software\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md) [Virtual Machine Instance 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[File System 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Disk 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Network Adapter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[IP Address 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr><tr><td>

SG-Tanium-Atlas Identity-Network

</td><td>

SG-Tanium-Atlas Hardware-Software \[sg\_tanium\_atlas\_hardware\_software\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md) [Virtual Machine Instance 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[File System 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Disk 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Network Adapter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[IP Address 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr><tr><td>

SG-Tanium-Atlas Usage

</td><td>

SG-Tanium-Atlas Usage \[sg\_tanium\_atlas\_usage\]**Note:** The SG-Tanium-Atlas Usage import schedule runs only when the SAM \(com.snc.samp\) plugin is active.

</td><td>

SG-Tanium-Atlas Usage

</td></tr><tr><td>

SG-Tanium-Atlas Installed Applications

</td><td>

SG-Tanium-Atlas Hardware-Software \[sg\_tanium\_atlas\_hardware\_software\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md) [Virtual Machine Instance 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[File System 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Disk 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Network Adapter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[IP Address 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr><tr><td>

SG-Tanium-Atlas Additional Sensors

</td><td>

SG-Tanium-Atlas Hardware-Software \[sg\_tanium\_atlas\_hardware\_software\]

</td><td>

[Software 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md) [Virtual Machine Instance 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[File System 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Disk 1 - Computer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Network Adapter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[IP Address 2 - Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Handheld Computing Device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

</td></tr></tbody>
</table>You can use the IntegrationHub ETL app to view the data maps. See [IntegrationHub ETL](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integration-hub-etl/integrationhub-etl.md) for more information.

## Delta pull import schedules for Service Graph Connector for Tanium Atlas

The initial run of the SG-Tanium-Atlas Hardware-Software scheduled import job performs a full data pull. All endpoints and any sensors that you activated are imported in the full data pull. Subsequently, the delta pull import schedules import an endpoint when a trigger sensor for the import schedule is modified.

The following table lists the delta pull scheduled import jobs and the sensors that trigger each import job when modified.

|Delta pull import schedule|Trigger sensors that initiate a delta pull when modified|
|--------------------------|--------------------------------------------------------|
|SG-Tanium-Atlas Hardware Delta|Physical Disk, CPU Details, Is Virtual, RAM, Operating System, Total Memory, Manufacturer, Model, Computer Serial Number, OS Platform, CPU Manufacturer, Custom Tags, Service Pack|
|SG-Tanium-Atlas Identity-Network|Tanium Client IP Address, Asset Network Adapter, Domain Name, Computer Name|
|SG-Tanium-Atlas Installed Applications|Asset Installed Applications, Asset SIU Installed Products|
|SG-Tanium-Atlas Additional Sensors|Physical Disk, Logical Disk, Computer Serial Number, OS Platform, Asset Installed Applications, Asset SIU Installed Products, and all additional sensors that you activated|

