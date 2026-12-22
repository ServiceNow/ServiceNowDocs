---
title: MPN latency KPIs
description: Reference for the latency KPIs collected by the MPN Pull Connector and the derived UE-to-switch latency metric.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-latency-kpis.html
release: australia
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [Nokia MPN]
breadcrumb: [Reference, Telecommunications Service Operations Management]
---

# MPN latency KPIs

Reference for the latency KPIs collected by the MPN Pull Connector and the derived UE-to-switch latency metric.

## Source KPIs

The MPN Pull Connector collects the following latency KPIs from the `e2e-latency-collector-{env}` Elasticsearch index.

|KPI|Description|
|---|-----------|
|`collector2ue`|Latency between the collector and the user equipment \(UE\), in milliseconds.|
|`collector2sw`|Latency between the collector and the switch, in milliseconds.|

## Derived KPI

TSOM calculates one additional KPI from the source KPIs. This value is not reported directly by the vendor; it is computed after both source KPIs are collected.

|KPI|Description|
|---|-----------|
|`ue2sw`|User-equipment-to-switch latency in milliseconds, calculated for each UE instance as `collector2ue` minus the `collector2sw` value of the switch in the same DNN. If a switch-side record is missing for a given DNN in a collection cycle, the calculation is skipped for that cycle. If the result is negative, TSOM sets it to 0.|

**Parent Topic:**[Telecommunications Service Operations Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/components-installed-with-tsom.md)

**Related topics**  


[MPN Formulas table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-formulas-table.md)

[MPN Formula Engine processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-formula-engine.md)

[MPN latency metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/mpn-latency-dashboard.md)

