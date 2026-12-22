---
title: Review patterns extracted from a source type in Health Log Analytics
description: Inspect all learned patterns extracted from a source type in a source type structure, together with the log sources in which these patterns appeared. Reviewing these patterns can provide valuable insights into the log message patterns that Health Log Analytics tracks for each source type and log source.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-view-source-type-patterns.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [ServiceNow, Health Log Analytics, HLA, source type structure, source types, patterns, log sources, log messages, Aggregated Log Patterns]
breadcrumb: [Additional data input setup tasks, Set up data inputs manually, Set up HLA on your instance, Configuring, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Review patterns extracted from a source type in Health Log Analytics

Inspect all learned patterns extracted from a source type in a source type structure, together with the log sources in which these patterns appeared. Reviewing these patterns can provide valuable insights into the log message patterns that Health Log Analytics tracks for each source type and log source.

## Before you begin

Role required: evt\_mgmt\_admin

## Procedure

1.  Navigate to **All** &gt; **Health Log Analytics** &gt; **Source Type Structures**.

2.  Select a source type in the **Source type name** column.

3.  On the Source Type form, select the **Aggregated Log Patterns** related list.

    The tab shows the following data for each pattern that was extracted from this source type. The displayed data is updated every hour.

    |Column|Description|
    |------|-----------|
    |Pattern text|The content of the aggregated pattern.|
    |Sources|The sources in which the pattern appeared.|
    |Domain|The domain to which the pattern belongs.|


**Parent Topic:**[Additional data input setup tasks in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-data-input-setup-extra.md)

