---
title: Discovery of storage area networks \(SAN\)
description: Discovery collects information about storage area networks from specialized devices, such as storage arrays and Fibre Channel \(FC\) switches. Discovery creates specific references between the tables in the SAN schema.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/itom-visibility/storage-area-networks.html
release: australia
product: ITOM Visibility
classification: itom-visibility
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Storage discovery via SMI-S and CIM, Storage discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
---

# Discovery of storage area networks \(SAN\)

Discovery collects information about storage area networks from specialized devices, such as storage arrays and Fibre Channel \(FC\) switches. Discovery creates specific references between the tables in the SAN schema.

Discovery discovers SAN components as part of storage discovery via SMI-S and CIM. The MID Server uses CIM probes to query the SMI-S provider \(CIM server\) that manages the storage arrays and FC switches.

The SMI - Fabric probe collects the SAN, fabric, zone, endpoint, and connection data. The SMI 1.5 - Storage Server probe collects SAN exports. The CIM - Identity and SMI - Fibre Channel Switch probes collect storage switches.

For the requirements and the full list of probes, see [Storage discovery via SMI-S and CIM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoStorageviaSMISCIM.md). For the fields that Discovery collects on each SAN table, see [Data collected on SAN components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoStorageDevices.md).

## ServiceNow SAN schema

This diagram shows the tables in the SAN schema and the default references defined between them.

\[Omitted image "SANSchemaDiagram.png"\] Alt text: SAN schema

## Multipath SAN storage example

This diagram shows the relationship of SAN storage volumes to a host computer.Storage accessible to the Linux host consists of two physical fibre channel \(FC\) disks, mpatha and mpathb, connected to the host via a multipath FC SAN. The two HBAs on the host interface are connected with two fibre cables each to separate FC switches for failover capability. The FC fabric switches are connected to two FC storage processors on the storage server. In this example, each storage processor is connected to the storage volume's, **LUN 1** and **LUN 2**.

\[Omitted image "SimpleLinuxMultipathDiagram.png"\] Alt text: Multipath SAN storage

**Parent Topic:**[Storage discovery via SMI-S and CIM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoStorageviaSMISCIM.md)

