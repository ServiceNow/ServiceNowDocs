---
title: Source data mappings for OT device network records
description: Field mappings between the source data and the IP Address and OT Discovered Subnet records, required to map OT devices to equipment model entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/source-data-mappings-for-ot-device-network-records.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [source data, mappings, OT devices, OT device network records]
breadcrumb: [Reference, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Source data mappings for OT device network records

Field mappings between the source data and the IP Address and OT Discovered Subnet records, required to map OT devices to equipment model entities.

## Discovered Subnet type prerequisites

If the OT subnet mapping record uses the Discovered Subnet type, verify that the following data is in place:

-   For OT devices populated from Service Graph Connector or Discovery: in the IP Address \[cmdb\_ci\_ip\_address\] record related to each OT device, the **IP Address**, **Netmask**, and **Network Partition Identifier** fields are populated.

    The fields must contain the following values from the source data.

    |Value from the source|Field in the IP Address \[cmdb\_ci\_ip\_address\] record|
    |---------------------|--------------------------------------------------------|
    |IP Address|IP Address \(ip\_address\)|
    |Subnet|Netmask \(netmask\)|
    |Managed Network|Network Partition Identifier \(network\_partition\_identifier\)|

-   For OT devices populated from Service Graph Connector: an OT Discovered Subnet \[sn\_ot\_discovered\_subnet\] record exists, with the **CIDR**, **Discovered Managed Network**, and **Site** fields populated. Without this record, OT devices can't be mapped to equipment model entities.

    The fields must contain the following values from the source data.

    |Value from the source|Field in the OT Discovered Subnet \[sn\_ot\_discovered\_subnet\] record|
    |---------------------|-----------------------------------------------------------------------|
    |Subnet|CIDR \(cidr\)|
    |Managed Network|Discovered Managed Network \(discovered\_managed\_network\)|
    |ISA Site Sys ID|Site \(isa\_entity\_site\)|


**Parent Topic:**[Industrial Process Manager reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/manufacturing-process-mgr-reference.md)

