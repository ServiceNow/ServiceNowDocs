---
title: Configure the serial number type for Linux Server discovery
description: Control which serial number type populates the Serial number field on discovered Linux server configuration items \(CIs\) by setting a system property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/configure-linux-serial-number-type.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 3
keywords: [Linux Server discovery, serial number, cmdb\_ci\_linux\_server, system property]
breadcrumb: [Linux, Operating systems discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure the serial number type for Linux Server discovery

Control which serial number type populates the **Serial number** field on discovered Linux server configuration items \(CIs\) by setting a system property.

## Before you begin

-   The following minimum versions must be installed:
    -   Discovery and Service Mapping Patterns version 1.35.2
    -   Visibility Content version 6.35.1
-   Linux server CIs must be discovered only by the Linux Server pattern.
-   The hardware rule CI identifier must not be modified, because modifying it can create duplicate CIs.
-   A customized Populate Linux Server Serial Number post sensor must be deleted manually before the property is configured. An upgrade doesn't delete a customized post sensor.
-   If the property was set in a version earlier than Discovery and Service Mapping Patterns version 1.35.2, the upgrade skips the update to its description and choices. The property continues to work. For the steps to revert the description and choices to the base version, see the [Linux Server CI serial number changes on every discovery run and can create duplicate CIs after upgrading Discovery and Service Mapping Patterns to 1.35.0 or later \[KB3230703\]](https://support.servicenow.com/kb?sys_kb_id=c849ba78c3b41fd4a9ea601bb00131d2&id=kb_article_view) article in the Now Support Knowledge Base.

Role required: admin

## About this task

By default, Discovery populates the **Serial number** field on the Linux Server \[cmdb\_ci\_linux\_server\] table with the serial number chosen during identification, in the default prioritization order: system, baseboard, uuid, chassis. To use a specific serial number type instead, set the **sn\_itom\_pattern.linux\_server\_preferred\_serial\_number\_type** system property. If the property is empty, or its value is invalid or not found on a host, Discovery uses the default order.

The property has the following limitations:

-   The property doesn't apply to VMware virtual machines \(VMs\). They keep the system serial number, because vCenter links a Linux server to its VM only with that value. If you previously set the property to another type, the serial numbers of VMware VMs revert to the default order on the first Discovery run after the upgrade.
-   For servers hosted on Hyper-V, don't use uuid. The server might not get the Virtualized by::Virtualizes relationship with the Hyper-V instance.
-   For servers hosted on Nutanix, don't use baseboard or chassis. A newly discovered server that has multiple or no IP addresses might not be linked to its Nutanix VM.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `sn_itom_pattern.linux_server_preferred_serial_number_type`.

4.  Select the **sn\_itom\_pattern.linux\_server\_preferred\_serial\_number\_type** system property.

5.  In the **Value** field, enter one of the following serial number types:

    -   `system`
    -   `baseboard` or `board`
    -   `uuid`
    -   `chassis`
    To revert to the default behavior, leave the value empty.

6.  Select **Update**.


Duplicate Linux Server CIs can appear after the serial number changes, for example when a customized identification rule matches on serial number only or when another discovery source reports the same server. To find and resolve the duplicates, see the [Linux Server CI serial number changes on every discovery run and can create duplicate CIs after upgrading Discovery and Service Mapping Patterns to 1.35.0 or later \[KB3230703\]](https://support.servicenow.com/kb?sys_kb_id=c849ba78c3b41fd4a9ea601bb00131d2&id=kb_article_view) article in the Now Support Knowledge Base. Resolve the duplicates before you run Discovery again.

## What to do next

Run Discovery again to apply the change.

**Parent Topic:**[Linux discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/r_DataCollDiscoLinuxComputers.md)

**Related topics**  


[Linux discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/r_DataCollDiscoLinuxComputers.md)

