---
title: Use dedicated Exadata classes
description: Use a system property to control whether Oracle Exadata DB Homes and databases are discovered in dedicated Exadata classes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/set-oracle-exadata-db-classes.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-11-18"
reading_time_minutes: 2
keywords: [OCI Exadata, OCI DB Home, Oracle Instance, discovery system properties, OCI discovery]
breadcrumb: [Oracle Exadata cloud as a service, OCI discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Use dedicated Exadata classes

Use a system property to control whether Oracle Exadata DB Homes and databases are discovered in dedicated Exadata classes.

## Before you begin

Verify that you have at least version 1.37.0 of Discovery and Service Mapping Patterns.

Role required: discovery\_admin

## About this task

By default, Discovery discovers Exadata DB Homes as Cloud Resource \[cmdb\_ci\_cmp\_resource\] CIs and Exadata databases as Cloud DataBase \[cmdb\_ci\_cloud\_database\] CIs. The **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** system property controls whether they are discovered as OCI DB Home \[cmdb\_ci\_oci\_db\_home\] and Oracle Instance \[cmdb\_ci\_db\_ora\_instance\] CIs instead. By default, the property is set to false. If you set the property to true, the next discovery places new and existing Exadata DB Homes and databases in the new classes. If you set the property to true and revert it back to false, the CIs move back to Cloud Resource and Cloud DataBase on the next discovery. Fields that exist only in the new classes are removed.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `sn_itom_pattern.oci_exadata_use_exadata_db_classes`.

4.  Select the **sn\_itom\_pattern.oci\_exadata\_use\_exadata\_db\_classes** property.

5.  In the **Value** field, enter `true`.

    To use the Cloud Resource and Cloud DataBase classes again, enter `false`. Any value other than true is treated as false.

6.  Select **Update**.


## What to do next

Run Discovery again or wait for the scheduled run to apply the change.

**Parent Topic:**[Oracle Exadata cloud as a service pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-exadata-pattern.md)

**Related topics**  


[Oracle Exadata cloud as a service pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-exadata-pattern.md)

[Oracle Exadata and OCI databases discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-exadata-database-pattern.md)

[OCI DB Home pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-db-home-pattern.md)

