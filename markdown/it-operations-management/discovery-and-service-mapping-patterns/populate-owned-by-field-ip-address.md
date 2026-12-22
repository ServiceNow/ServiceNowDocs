---
title: Reference the main CI on discovered IP addresses
description: Populate the Owned By Configuration Item field on discovered IP address records with a direct reference to the main CI, instead of requiring a dot-walk through the network adapter. Populating the reference is supported for AIX, Linux, HP-UX, and Solaris Server discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/populate-owned-by-field-ip-address.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-11-09"
reading_time_minutes: 2
keywords: [IP address discovery, cmdb\_ci\_ip\_address, owned by configuration item, AIX discovery]
breadcrumb: [Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Reference the main CI on discovered IP addresses

Populate the **Owned By Configuration Item** field on discovered IP address records with a direct reference to the main CI, instead of requiring a dot-walk through the network adapter. Populating the reference is supported for AIX, Linux, HP-UX, and Solaris Server discovery.

## Before you begin

Verify that you have the required version of Discovery and Service Mapping Patterns.

-   For AIX: at least version 1.35.2
-   For Linux, HP-UX, and Solaris: at least version 1.37.0.

Role required: discovery\_admin

## About this task

By default, the relationship between a discovered IP address and its main CI is available only through a dot-walk via the Network Adapter \[cmdb\_ci\_network\_adapter\] table \(nic.configuration\_item\). When the **add.owned.by.attribute** system property is set to true, the **Owned By Configuration Item** field on the IP Address \[cmdb\_ci\_ip\_address\] table is populated with a direct reference to the main CI. The default value is false. When enabled, any existing **Owned By Configuration Item** references are cleared and recreated for the discovered IP addresses.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `add.owned.by.attribute`.

4.  Select the **add.owned.by.attribute** system property.

5.  In the **Value** field, enter `true`.

    To revert to the default behavior and leave the **Owned By Configuration Item** field unpopulated, set the value to `false`.

6.  Select **Update**.


## What to do next

Run Discovery again to apply the change.

**Parent Topic:**[Discovery patterns used by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/c_MappingPatternsCustomization.md)

**Previous topic:**[Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md)

**Next topic:**[Cryptographic Asset Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/CAC-landing-page.md)

**Related topics**  


[AIX server discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoAIXComputers.md)

[HP-UX discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoHPUXComputers.md)

[Linux discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoLinuxComputers.md)

[Solaris discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoSolarisComputers.md)

