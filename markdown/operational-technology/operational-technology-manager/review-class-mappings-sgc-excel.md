---
title: Review class mappings
description: Review and update the class mappings available for the Service Graph Connector for Microsoft Excel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/review-class-mappings-sgc-excel.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 3
keywords: [Industrial Core plugin, Review class mappings]
breadcrumb: [Configuring the Service Graph Connector for Microsoft Excel, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Review class mappings

Review and update the class mappings available for the Service Graph Connector for Microsoft Excel.

## Before you begin

-   The Industrial Core plugin must be installed so you can view the class mapping tables available.
-   Role required: admin or cmdb\_ot\_admin

## About this task

The Service Graph Connector for Microsoft Excel uses the configuration available in the Excel SGC Class Mapping \[excel\_sgc\_class\_mapping\] table to determine the best ServiceNow Configuration Management Database \(CMDB\) class for each configuration item \(CI\). You can modify these settings at any time but it is best to review the current configuration before running your first import.

During validation, the value in the Type column of each staging record is matched with the **Source Class** field of the active class mappings. If no class mapping matches, validation reports it as `Partially valid` unless another validation reports it as `Missing/Invalid type`. Only `Valid` and `Partially valid` records are eligible for export to the import-set table.

To import a new source type of record or a device source type that is not present in the class mapping, you can add new class mapping.

## Procedure

1.  Navigate to **All** &gt; **Industrial Workspace Admin** &gt; **OT Manager Admin** &gt; **Excel SGC Class Mappings**.

    The list shows the class mappings, including the class mappings provided with the base system.

2.  Open a class mapping to review it, or select **New** to create one.

    For example, you're importing devices whose source type is Network Gear and they must be mapped to the Network Gear \[cmdb\_ci\_netgear\] class. In this case, you have to create a class mapping with the **Source Class** set to network gear and the **Target CMDB Class** set to Network Gear \[cmdb\_ci\_netgear\].

3.  Review and update the following fields in the class mapping records as needed.

<table id="table_b2z_zgx_cdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Class

</td><td>

The class aasigned to the source CI.

The **Type** column value in the import spreadsheet must match the value of the Source Class in the table. Matching is not case-sensitive.

</td></tr><tr><td>

Target CMDB class

</td><td>

The expected ServiceNow class for the CI.

</td></tr><tr><td>

OT Device type

</td><td>

The category type that the OT device is classified as. The device type is also the function that the device plays on the OT network.

 For example: An IT device, such as a server, can be converted to an OT device, and the function it plays on the network is an HMI. Therefore, its class is **server** and its device type is **HMI**.

 Also, if an OT device is classified based on OS that changes the target CMDB class. However,the OT Device Type is retained from the matching class mapping.

 For example: An HMI can be classified as a **Windows server** while retaining HMI as its **OT Device type**.

 **Note:** In some cases, there are OT devices with no OT function or OT devices where the device type is unknown. For OT devices with no OT function, select **No OT Function**. For OT devices where the device type is unknown, select **Unknown**.

</td></tr><tr><td>

Allow OS classification

</td><td>

Setting that controls whether the CI is classified by its operating system. When set to **True**, if an operating system is found on the CI, the target is switched away from the target CMDB class. The CI is assigned to a ServiceNow class that matches its OS.

</td></tr><tr><td>

Active

</td><td>

Option that sets the class mapping to **Active** when selected.

</td></tr></tbody>
</table>
**Parent Topic:**[Configuring the Service Graph Connector for Microsoft Excel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/configuring-service-graph-connector-for-excel.md)

