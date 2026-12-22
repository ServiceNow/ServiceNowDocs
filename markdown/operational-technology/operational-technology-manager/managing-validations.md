---
title: Managing validations
description: Validation enables you to review and manage the imported data in the staging table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/operational-technology/operational-technology-manager/managing-validations.html
release: australia
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 2
keywords: [managing validations for OT, Control module parent id, Serial number, Correlation id]
breadcrumb: [Validate imported staging records, Using the Service Graph Connector for Microsoft Excel through import tasks, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
---

# Managing validations

Validation enables you to review and manage the imported data in the staging table.

Validations to be executed:

-   Missing correlation id \(Correlation id\)
-   Missing parent correlation id in case the type is Control module \(Control module parent id\)
-   Missing serial number \(Serial number\)
-   Missing transformed name \(Transformed name\)
-   Missing MAC Address \(validation is executed on column MAC Address 1\)
-   Missing type \(Type\)
-   Missing rack number \(Rack number\)
-   Missing slot number \(Slot number\)
-   Equipment model entity path does not exist \(Equipment model entity path\)
-   Site name provided is invalid \(Site name\)
-   Validate duplicates on transformed name \(Transformed name\)

    **Note:** This validation is skipped for control modules.

-   Validate duplicates on MAC Address \(checks for duplicate MAC addresses across MAC Address 1 through MAC Address 9, including matches between different MAC address columns on different record\)
-   Validate duplicates on Serial number column \(Serial number\)
-   Validate duplicates on Correlation id column \(Correlation id\)
-   Validate duplicates on rack and slot numbers

    **Note:** This validation is only for control modules.

-   Validate Has module and Control module parent id

    **Note:** This validation is only for PLCs and control modules.

-   Validate invalid types \(Type\): Compare the value in the Type column with the **Source Class** values of the active records in the Excel SGC Class Mapping \[excel\_sgc\_class\_mapping\] table. If the type doesn't resolve to a specific class, the following message appears: `Missing/Invalid type`. To add a type, create a class mapping for it. For more information, see [Review class mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/operational-technology-manager/review-class-mappings-sgc-excel.md).

    The base system implementation of the **sn\_otsm\_sgc.SGOTAssetImportExtensionPoint** extension point performs this lookup. To change how types are classified, see [Add a custom implementation for device classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/operational-technology-manager/adding-custom-implementation-for-asset-classification.md).


**Note:** If you're validating staging table records for device classes that aren't supported, add a custom implementation for that device classification. Otherwise, those devices are considered invalid and the following message appears: `Please provide Operating system and OS Version information if it is available for this record. Operating system is used for classification.`

For example, an ESX server \(cmdb\_ci\_esx\_server\) classed device may come out as invalid because it's a distinct class with unique identification rules. To successfully validate an ESX service classed device, customizations in the Exact Transform Load \(ETL\) mapping script must be implemented. For more information about adding a custom implementation for device classification, see [Add a custom implementation for device classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/operational-technology-manager/adding-custom-implementation-for-asset-classification.md).

**Parent Topic:**[Validate imported staging records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/operational-technology-manager/run-validations.md)

