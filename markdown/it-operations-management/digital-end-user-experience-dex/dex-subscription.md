---
title: DEX subscription
description: Digital End-User Experience \(DEX\) license counting calculates Subscription Unit \(SU\) consumption by counting computers where any of the DEX features \(Desktop Assistant, Application and Device Health, and DEX Content Playbook\) are active.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/dex-subscription.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [dex license, dex licensing, subscription unit \(su\), subscription unit calculation, license counting, dex capacity limits, active applications limit, metric rules limit, metricbase, end user computing device \(euc\), dex pricing]
breadcrumb: [Explore, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# DEX subscription

Digital End-User Experience \(DEX\) license counting calculates Subscription Unit \(SU\) consumption by counting computers where any of the DEX features \(Desktop Assistant, Application and Device Health, and DEX Content Playbook\) are active.

If multiple DEX features report usage on the same configuration items \(CIs\), the SU count removes the duplication.

## DEX capacity limitations

DEX uses the MetricBase datastore to store time-series data sampled at regular intervals. The MetricBase Series limit is controlled by data collection and retention policies for applications and devices that can’t be modified. For example, application and device metric data collected at five-minute intervals from each device is retained for up to seven days for troubleshooting purposes. Roll-ups of aggregated data are available for longer periods to analyze performance and usage trends. For information about policies and check definitions, see [DEX Content Playbook reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/dex-content-playbook-reference.md).

DEX can monitor up to 200 active applications per ServiceNow instance, with no more than 40 active applications per user per week. Active applications include Software as a Service \(SaaS\) and installed applications on end-user computing devices that are monitored by DEX.

DEX uses [metric rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/metric-rules.md) to analyze streams of metric data against sets of criteria and thresholds, triggering alerts when performance metrics deviate from specified parameters. An instance can have up to 50 active metric rules.

## DEX subscription unit calculation

DEX includes entitlement for up to the number of SUs purchased. An SU is a unit of measure applied to Managed IT Resources using Defined Ratios. For DEX, the Managed IT Resource Type is an End-user Computing \(EUC\) device. The SU to EUC device ratio is 1:4. For example, 1,000 SUs = 4,000 EUCs.

## Contact info

Contact your account team for additional information regarding DEX pricing and packaging.

