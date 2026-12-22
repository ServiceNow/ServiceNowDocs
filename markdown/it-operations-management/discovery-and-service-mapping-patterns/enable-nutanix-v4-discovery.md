---
title: Enable Nutanix v4 discovery
description: Enable Nutanix v4 discovery by setting the MID Server property value to the exact v4 version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/enable-nutanix-v4-discovery.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Nutanix Acropolis, Available on-premise discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable Nutanix v4 discovery

Enable Nutanix v4 discovery by setting the MID Server property value to the exact v4 version.

## Before you begin

Verify that you have Discovery and Service Mapping Patterns installed \(starting with version 1.29.0\).

Role required: discovery\_admin

## Procedure

1.  Navigate to **All** &gt; **MID Server** &gt; **Properties**.

2.  In the **Name** column, search for the `sn_itom_pattern.nutanix_prism_version` property.

3.  Select the **sn\_itom\_pattern.nutanix\_prism\_version** property.

4.  In the **Value** field, enter the exact v4 version to discover.

    For example: `v4.0.b1`.

5.  Select **Update**.


**Parent Topic:**[Nutanix Acropolis discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/nutanix-pattern.md)

