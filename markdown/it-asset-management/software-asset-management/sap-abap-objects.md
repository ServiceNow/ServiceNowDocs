---
title: SAP objects read by the ABAP program
description: The Advanced Business Application Programming \(ABAP\) program reads standard SAP tables, function modules, and function groups to collect data from your SAP systems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/sap-abap-objects.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [SAP ABAP objects, ABAP program, SAP tables, function modules, function groups, RFC, SAP data collection, SAP publisher pack, standard SAP objects]
breadcrumb: [Software Asset Management references, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# SAP objects read by the ABAP program

The Advanced Business Application Programming \(ABAP\) program reads standard SAP tables, function modules, and function groups to collect data from your SAP systems.

## Tables

The ABAP program reads the following standard SAP tables and the ServiceNow custom tables.

|Table|Description|
|-----|-----------|
|TUREP|Captures engine data.|
|TUPL|Captures user price list information.|
|TUPLT|
|TUTYPPL|
|TUTYPNOW|
|TUTYPA|
|AGR\_TEXTS|Captures role-related information.|
|TSTCT|Captures transaction code information.|
|/NOW\*|ServiceNow custom table to store SAP data.|

## Function modules

The ABAP program calls the following standard SAP function modules. The program performs only read operations on these modules.

|Function module|Description|
|---------------|-----------|
|ST03/ST03N|Collects user activity information that helps with indirect access.|
|SWNC\_COLLECTOR\_GET\_AGGREGATES|
|TR\_SYS\_PARAMS|Determines the system name, type, and change option.|
|RZL\_SUBMIT|Runs the standard program that collects engine data.|
|RFC\_READ\_TABLE|Reads table data.|
|RFC\_PING|Verifies whether your Remote Function Call \(RFC\) connections are active.|
|RFCPING|
|MENU\_READ\_TSTC|Reads transaction code-related information.|
|MENU\_GET\_TSTCT\_TEXT|
|BAPI\_USER\_GETLIST|Collects user information that helps with named user analysis and optimization.|
|BAPI\_USER\_GET\_DETAIL|
|/NOW/SAMP\_HANADB|Collects the HANADB data in the satellite system. This function module is available only in the satellite system.|

## Function groups

The ABAP program uses the following standard SAP function groups.

|Function group|Description|
|--------------|-----------|
|SU\_USER|Provides methods for the object user.|
|SMNV\_MIGRATION|Migrates the area menu.|
|SYST|Provides the system interface.|
|SDTX|Provides desktop access.|
|SCSM\_COLLECTOR|Collects NetWeaver workload data.|
|/OSP/CORE|Provides extended table maintenance \(generated\).|

**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/references.md)

**Related topics**  


[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

[SAP publisher pack integration architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-integration-architecture.md)

[Deploy the ABAP program for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/import-abap-program-sap.md)

[Tables installed with the SAP publisher pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/component-installed-sap-plugin.md)

