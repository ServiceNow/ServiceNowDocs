---
title: Supported Tanium Atlas Endpoints sensors
description: Several Tanium Atlas Endpoints sensors are imported as CMDB data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/cmdb-sgc-tanium-endpoints-resource-types.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Tanium Atlas Endpoints, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Supported Tanium Atlas Endpoints sensors

Several Tanium Atlas Endpoints sensors are imported as CMDB data.

The following table lists the Service Graph Connector for Tanium Atlas Endpoints data sources and the Tanium Atlas sensors they import.

<table id="table_tvn_325_hlc"><thead><tr><th>

Tanium Atlas sensor

</th><th>

CMDB CI class

</th><th>

Data source

</th></tr></thead><tbody><tr><td>

Computer Name

</td><td rowspan="15">

Computer \[cmdb\_ci\_computer\], Handheld Computing Device \[cmdb\_ci\_handheld\_computing\]

</td><td rowspan="25">

SG-Tanium-Endpoints Hardware-Software

</td></tr><tr><td>

Computer Serial Number

</td></tr><tr><td>

Domain Name

</td></tr><tr><td>

Manufacturer

</td></tr><tr><td>

Model

</td></tr><tr><td>

RAM

</td></tr><tr><td>

CPU Details

</td></tr><tr><td>

CPU Manufacturer

</td></tr><tr><td>

Operating System

</td></tr><tr><td>

OS platform

</td></tr><tr><td>

Asset OS Version

</td></tr><tr><td>

Service Pack

</td></tr><tr><td>

Total Memory

</td></tr><tr><td>

Is Virtual

</td></tr><tr><td>

eidLastSeen

</td></tr><tr><td>

Mobile Devices

</td><td>

Handheld Computing Device \[cmdb\_ci\_handheld\_computing\]

</td></tr><tr><td>

Physical disk

</td><td>

Disk \[cmdb\_ci\_disk\]

</td></tr><tr><td>

Logical Disk

</td><td>

File System \[cmdb\_ci\_file\_system\]

</td></tr><tr><td>

Tanium Client IP Address

</td><td>

IP Address \[cmdb\_ci\_ip\_address\]

</td></tr><tr><td>

Custom Tags

</td><td>

Key Value \[cmdb\_key\_value\]

</td></tr><tr><td>

Asset Network Adapter

</td><td>

Network Adapter \[cmdb\_ci\_network\_adapter\]

</td></tr><tr><td>

Asset SIU Installed Products \(for software installed on the Computer class\)

</td><td rowspan="2">

When the Software Asset Management \(SAM\) application isn't installed:

-   Software \[cmdb\_ci\_spkg\]
-   Software Instance \[cmdb\_software\_instance\]

</td></tr><tr><td>

Asset Installed Applications \(for software installed on the Handheld Computing Device class\)

</td></tr><tr><td>

Asset SIU Installed Products \(for software installed on the Computer class\)

</td><td rowspan="2">

When the SAM application is installed: Software Installation \[cmdb\_sam\_sw\_install\]

</td></tr><tr><td>

Asset Installed Applications \(for software installed on the Handheld Computing Device class\)

</td></tr><tr><td>

Asset SIU Product Usage

</td><td>

Software Usage \[samp\_sw\_usage\]

</td><td>

SG-Tanium-Endpoints Usage

</td></tr></tbody>
</table>**Note:** Of the four tags available in Tanium Atlas \(Custom, Extended Custom, Enhanced, and Meta\), the Service Graph Connector for Tanium Atlas Endpoints 1.0.0 version supports only Custom Tags.

