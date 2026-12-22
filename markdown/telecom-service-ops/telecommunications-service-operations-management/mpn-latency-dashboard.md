---
title: MPN latency metrics
description: Monitor UE-to-switch latency and related KPIs across MPN-connected devices, with combined and per-KPI trend views, an instance summary table, and a last-recorded-value panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-service-ops/telecommunications-service-operations-management/mpn-latency-dashboard.html
release: australia
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: concept
last_updated: "2026-07-14"
reading_time_minutes: 2
keywords: [Nokia MPN, E2E latency, UE-to-switch latency]
breadcrumb: [Fault Management: Events and alerts, Telecom Assurance, Explore, Telecommunications Service Operations Management]
---

# MPN latency metrics

Monitor UE-to-switch latency and related KPIs across MPN-connected devices, with combined and per-KPI trend views, an instance summary table, and a last-recorded-value panel.

Use the MPN latency dashboard to monitor latency between the collector, the user equipment \(UE\), and the switch for each data network name \(DNN\). The dashboard shows the two latency KPIs that the MPN Pull Connector collects and the UE-to-switch KPI that TSOM calculates from them. All latency values are in milliseconds. For KPI definitions, see [MPN latency KPIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-latency-kpis.md).

## Average Latency for All KPIs

The **Average Latency for All KPIs** panel is a combined time-series chart showing all three latency KPIs together, in 30-second buckets. Filter the chart by Assurance ID, Instance, or DNN.

|Title|Type|Description|
|-----|----|-----------|
|Average Latency for All KPIs|Combined time-series chart|The average value of all three latency KPIs \(`collector2ue`, `collector2sw`, `ue2sw`\) over time, in 30-second buckets, filterable by Assurance ID, Instance, or DNN|

## Per-KPI trend views

Three separate panels, one per latency KPI, each showing the trend in 2-minute buckets with legends by DNN and Instance.

|Title|Type|Description|
|-----|----|-----------|
|Collector-to-UE latency|Time-series chart|Trend of the `collector2ue` KPI, in 2-minute buckets, with legends by DNN and Instance|
|Collector-to-switch latency|Time-series chart|Trend of the `collector2sw` KPI, in 2-minute buckets, with legends by DNN and Instance|
|UE-to-switch latency|Time-series chart|Trend of the derived `ue2sw` KPI, in 2-minute buckets, with legends by DNN and Instance|

## Additional Info

The **Additional Info** table lists latency data by instance, sorted by Instance.

|Column|Description|
|------|-----------|
|Instance|The instance identifier|
|Customer|The customer associated with the instance|
|opCo|The operating company associated with the instance|
|Assurance ID|The assurance identifier for the instance|
|DNN|The data network name associated with the instance|
|Product|The product associated with the instance|
|Vendor|The vendor associated with the instance|
|Last value of Latency|The most recently recorded latency value for the instance, in milliseconds|
|KPI|The latency KPI the row's value belongs to|

## Instances with Latency \(Last Recorded Value\)

The **Instances with Latency \(Last Recorded Value\)** panel shows the most recently recorded latency value for each instance.

## Understanding data gaps

If a DNN is missing a UE-side or switch-side value in a collection cycle, TSOM skips the `ue2sw` calculation for that cycle. The skipped cycle appears as a gap in the dashboard panels, not as a repeated or estimated value.

If the calculated `ue2sw` value is negative, TSOM sets it to 0. Negative results can occur because of timing differences between samples or short-term network anomalies, so a value of 0 doesn't always mean zero latency.

The `ue2sw` KPI appears only for switch CIs that have a DNN key-value pair. If a switch CI doesn't have this value, the dashboard shows no UE-to-switch latency for it.

**Related topics**  


[MPN latency KPIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-latency-kpis.md)

