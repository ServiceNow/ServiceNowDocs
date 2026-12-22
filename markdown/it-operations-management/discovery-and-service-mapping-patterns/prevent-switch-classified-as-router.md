---
title: Keep switches from being classified as routers
description: Keep switches that return unreliable SNMP data from being classified as routers by the Network Router pattern.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/prevent-switch-classified-as-router.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 1
keywords: [Network Router pattern, MID Server properties, switch classification]
breadcrumb: [Network router, Available on-premise discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Keep switches from being classified as routers

Keep switches that return unreliable SNMP data from being classified as routers by the Network Router pattern.

## Before you begin

Verify that you have at least version 6.36.0 of Visibility Content.

Role required: discovery\_admin

## About this task

Some switches return SNMP data that makes the Network Router pattern classify them as routers. The **mid.discovery.router\_switch\_guard.enabled** MID Server property checks the device against the SNMP object IDs for switch and router classes. By default, the property is set to `false`. When set to `true`, the pattern stops if the device matches a switch class, and the device keeps its switch classification.

## Procedure

1.  Navigate to **All** &gt; **MID Server** &gt; **Properties**.

2.  In the **Name** column, search for `mid.discovery.router_switch_guard.enabled`.

3.  Select the **mid.discovery.router\_switch\_guard.enabled** property.

4.  In the **Value** field, enter `true`.

5.  Select **Update**.


## What to do next

Run Discovery again or wait for the scheduled run to apply the change.

**Parent Topic:**[Network router discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/network-router-patterns.md)

**Related topics**  


[Network router discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/network-router-patterns.md)

