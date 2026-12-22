---
title: Oracle TNS Listener pattern-based discovery
description: Discovery and Service Mapping Patterns uses the Oracle - TNS Listener pattern to find Transparent Network Substrate \(TNS\) Listener instances running on Windows servers. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-tns-listener-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-11-22"
reading_time_minutes: 2
keywords: [Oracle TNS Listener pattern-based discovery, TNS Listener, Oracle patterns, application pattern]
breadcrumb: [Available on-premise discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Oracle TNS Listener pattern-based discovery

Discovery and Service Mapping Patterns uses the Oracle - TNS Listener pattern to find Transparent Network Substrate \(TNS\) Listener instances running on Windows servers. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

Starting with version 1.37.0 of Discovery and Service Mapping Patterns, the Oracle - TNS Listener pattern creates Oracle Database Listener \[cmdb\_ci\_db\_ora\_listener\] CIs. In earlier versions, the pattern created Application \[cmdb\_ci\_appl\] CIs. If you ran the pattern before version 1.37.0, the Application records that it created remain in the CMDB, but they are no longer updated. To remove these records, see [Delete CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/delete-class-records-ci-class-mgr.md).

## Pattern-based discovery and mapping requirements

-   **Verify that the following applications are up to date**
    -   Discovery and Service Mapping Patterns
    -   Visibility Content
    -   CMDB CI Class Models
    -   ITOM Content Service
-   **Activate the ITOM Content Service classifier**

    The classifier for this pattern is inactive by default. Activate it only if you want to discover this product. For more information, see [Enable discovery with ITOM Content Service]().

-   **Create Windows credentials**

    For more information, see [Windows credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/r_WindowsCredentialsForm.md).

-   **Verify read access to the application executable**

    Verify you have permission for the following command: `powershell -Command "(Get-Item '{executablePath}').VersionInfo"`.

-   **Schedule a horizontal discovery**

    For more information, see [Schedule a horizontal discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/t_CreateADiscoverySchedule.md).


## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the Oracle - TNS Listener pattern.

If you have the Software Asset Management Core \(com.snc.sam.core\) or Software Asset Management \(com.snc.software\_asset\_management\) plugins, Discovery also populates the Software Installation \[cmdb\_sam\_sw\_install\] table.

|Field|Description|
|-----|-----------|
|Name \[name\]|Name of the application in the following format: **TNS Listener@\{hostname\}**.|
|Product \[product\]|Product name. The value is set to **TNS Listener**.|
|Publisher \[publisher\]|Publisher of the application. The value is set to **Oracle**.|
|Installation directory \[install\_directory\]|Installation directory of the application.|
|Version \[version\]|Version of the application.|
|Software Install \[software\_install\]\*|References the Software Installation \[cmdb\_sam\_sw\_install\] table.|

\* Populated only when a Software Asset Management plugin is activated.

## CI relationships and references

The Oracle - TNS Listener pattern creates the following relationships and references to support Oracle TNS Listener discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI|Relationship|CI|
|---|------------|---|
|Oracle Database Listener \[cmdb\_ci\_db\_ora\_listener\]|Runs on::Runs|Windows Server \[cmdb\_ci\_win\_server\]|

|CI|Field|Referenced CI|
|---|-----|-------------|
|Oracle Database Listener \[cmdb\_ci\_db\_ora\_listener\]|Software Install \[software\_install\]|Software Installation \[cmdb\_sam\_sw\_install\]\*|

\* Populated only when a Software Asset Management plugin is activated.

**Parent Topic:**[Available on-premise discovery patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/available-patterns.md)

