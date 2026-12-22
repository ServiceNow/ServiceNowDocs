---
title: OT subnet to equipment model entity mapping form
description: The OT Subnet to Equipment Model Entity Mapping form defines how an Operational Technology \(OT\) subnet maps to an equipment model entity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/ot-subnet-to-equipment-model-entity-mapping-form.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: reference
last_updated: "2026-11-26"
reading_time_minutes: 1
keywords: [OT subnet mapping, equipment model entity, mapping, form]
breadcrumb: [Reference, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# OT subnet to equipment model entity mapping form

The OT Subnet to Equipment Model Entity Mapping form defines how an Operational Technology \(OT\) subnet maps to an equipment model entity.

<table id="table_y3j_nmx_mtb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Zone or VLAN name for the subnet.

</td></tr><tr><td>

Site

</td><td>

ISA site from the list of available sites, if not already populated.

</td></tr><tr><td>

Type

</td><td>

Subnet type, from these options:-   IP Range - a subset of IP addresses in a subnet
-   IP Network - the entire subnet, in CIDR notation
-   Discovered Subnet - a discovered subnet in your OT network

</td></tr><tr><td>

Discovered subnet

</td><td>

Reference to the OT Discovered Subnet \[sn\_ot\_discovered\_subnet\] table. This field appears only when Discovered Subnet is selected from the **Type** field.

</td></tr><tr><td>

Starting IP Address

</td><td>

Starting IP for the IP Range This field appears only when IP Range is selected from the Type field.

</td></tr><tr><td>

Ending IP address

</td><td>

Ending IP for the IP Range This field appears only when IP Range is selected from the Type field.

</td></tr><tr><td>

Source name

</td><td>

Name of the source, such as NetDB or Firewall.

</td></tr><tr><td>

Firewall Name

</td><td>

Name of the firewall managing the zone if applicable.

</td></tr><tr><td>

Description

</td><td>

Description for the subnet mapping.

</td></tr><tr><td>

Active

</td><td>

Option to include the subnet in automated mapping when the OT Subnet Mapping scheduled flow executes.

</td></tr><tr><td>

Equipment model entity

</td><td>

Equipment model entity from the list of available entities, if not already populated.

</td></tr><tr><td>

Subnet

</td><td>

Subnet address, in CIDR format. This field appears only when IP Network is selected from the Type field.

</td></tr><tr><td>

Location

</td><td>

Location that is automatically added to or updated in the mapped OT devices.**Note:** The location is mapped based on the **sn\_otsm.subnet\_mapping.location\_auto\_update** system property. For more information about system properties used for OT subnet mapping, see [System properties used by the OT subnet mapping feature](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/system-properties-used-by-automated-mapping-feature.md).

</td></tr><tr><td>

Interface name

</td><td>

Name for the firewall interface if applicable.

</td></tr><tr><td>

VLAN ID

</td><td>

VLAN ID, if applicable.

</td></tr></tbody>
</table>**Parent Topic:**[Industrial Process Manager reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/manufacturing-process-mgr-reference.md)

