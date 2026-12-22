---
title: Transform maps for the SAP publisher pack
description: When your ServiceNow instance imports SAP data, a transform map processes each import set table into the corresponding ServiceNow SAP table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/sap-transform-maps.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 5
keywords: [SAP transform maps, transform map, import set table, staging table, SAP publisher pack, SAP integration, SAP data import, samp\_sap tables, imp\_samp\_sap tables, run business rules, active by default, SAP User Activity, SAP Web Activity, Software Asset Management]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Transform maps for the SAP publisher pack

When your ServiceNow instance imports SAP data, a transform map processes each import set table into the corresponding ServiceNow SAP table.

## Default SAP transform maps

By default, ServiceNow provides the SAP transform maps that process the SAP data you import using the SAP publisher pack. Each transform map reads records from an SAP import set table \[imp\_samp\_sap\_\*\] and writes them to the corresponding SAP target table \[samp\_sap\_\*\]. The following table lists each transform map, its source and target tables.

|Transform map name|Source table|Target table|
|------------------|------------|------------|
|SAP Client Data|SAP Client \[imp\_samp\_sap\_client\]|SAP Client \[samp\_sap\_client\]|
|SAP Digital Access Data|SAP Digital Access \[imp\_samp\_sap\_digital\_access\]|SAP Digital Access \[samp\_sap\_digital\_access\]|
|SAP Engine Usage Data|SAP License Metric Measurement \[imp\_samp\_sap\_license\_metric\_measurement\]|SAP License Metric Measurement \[samp\_sap\_license\_metric\_measurement\]|
|SAP Role Data|SAP Role Data \[imp\_samp\_sap\_role\]|SAP Roles \[samp\_sap\_role\]|
|SAP User Data|SAP User Data \[imp\_samp\_sap\_user\_data\]|SAP System User \[samp\_sap\_system\_user\]|
|SAP Transactions Data|SAP Transactions Data \[imp\_samp\_sap\_transactions\]|SAP Transactions \[samp\_sap\_transactions\]|
|SAP User Transaction Data|SAP User Transaction Data \[imp\_samp\_sap\_user\_transaction\_data\]|SAP User Active Transactions \[samp\_sap\_user\_active\_transactions\]|
|SAP User Activity|SAP User Activity \[imp\_samp\_sap\_user\_activity\]|SAP User Activity \[samp\_sap\_user\_activity\]|
|SAP User Role Data|SAP User Role Data \[imp\_samp\_sap\_user\_role\_data\]|SAP User Roles \[samp\_sap\_user\_has\_role\]|
|SAP USMM Rules Data|SAP USMM Rules Data \[imp\_samp\_sap\_usmm\_rule\]|SAP USMM Rules \[samp\_sap\_usmm\_rule\]|
|SAP Web Activity|SAP Web Activity \[imp\_samp\_sap\_web\_activity\]|SAP Web Activity \[samp\_sap\_web\_activity\]|

All SAP transform maps run in order 100.

## How SAP data reaches the target tables

When you pull SAP data, the integration loads records from the custom SAP tables on the SAP system into the import set tables in your ServiceNow instance.

The transform maps then process those import set records into the target tables listed in the [SAP transform map table mappings table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-transform-maps.md).

The custom SAP tables that supply date to each import set table are listed in the SAP table mapping section of the [Tables installed with the SAP publisher pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/component-installed-sap-plugin.md) topic. For example, the SAP client data comes from the /NOW/SAMP\_RFC table and loads into the SAP Client \[samp\_sap\_client\] table.

After a transform map runs, the target table holds the processed SAP data for use in Software Asset Management reconciliation and reporting.

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[SAP publisher pack integration architecture]()

[Tables installed with the SAP publisher pack]()

[SAP integration setup]()

[Establish an SAP connection using basic authentication]()

[Establish an SAP connection using OAuth 2.0]()

[Create software models for SAP]()

[Create entitlements for SAP]()

[Create a custom SAP named user type]()

[Map a role to a named user type]()

[Create custom SAP price lists]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[SAP USMM-based optimization]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

[SAP publisher pack integration architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-integration-architecture.md)

[Tables installed with the SAP publisher pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/component-installed-sap-plugin.md)

