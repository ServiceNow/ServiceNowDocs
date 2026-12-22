---
title: CMDB success advisor dashboard data refresh and chart totals
description: Charts show data from the last scheduled data collection. Drill-down lists query records when you open them, so a chart total and a list count can differ.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-dashboard-data-refresh.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 2
keywords: [dashboard data refresh, Last updated timestamp, Refresh view, chart total does not match list count, drill-down list count, data collection schedule]
breadcrumb: [Reference, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB success advisor dashboard data refresh and chart totals

Charts show data from the last scheduled data collection. Drill-down lists query records when you open them, so a chart total and a list count can differ.

## Data collection schedule

The charts and metrics on each dashboard display values from a scheduled data collection job, not live data. Hardware Asset Management \(HAM\), Software Asset Management \(SAM\), and Data Foundations each have their own job. The job runs once a day. After auto-setup, the job runs monthly until you open the dashboard for the first time.

The **Last updated** timestamp on each dashboard shows when the most recent run completed. The information icon next to the timestamp displays a tooltip indicating that the data refreshes on a schedule and that changes appear in the next update.

For the scheduled jobs and the Performance Analytics jobs they start, see [Components installed with CMDB success advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-components-installed.md).

For the data collection schedule that applies after auto-setup, see [Automatic dashboard setup for Data Foundations in CMDB success advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-auto-setup.md) and [Automatic dashboard setup for HAM in CMDB success advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cmdb-sa-ham-auto-setup.md).

## Refresh view action

After you save changes to the dashboard scope, a notification displays the **Refresh view** action. The action reloads the page. It doesn't start data collection, so the charts display the values from the last run until the next run completes.

## Chart totals and drill-down lists

The center of a donut chart displays the total of its segments, including the **Others** segment. Selecting a segment, the **Others** segment, or the center total opens the KPI Details page. The page displays a list of the matching records.

The chart displays values from the last data collection run. The list queries records when the page opens. Selecting a segment narrows the list to that segment. The following table describes the filters that each list applies.

|Product|Chart|Records in the list|
|-------|-----|-------------------|
|HAM|CIs by model category and CIs by data integration source|Operational CIs in the selected model categories, last updated on or before the **Last updated** time|
|HAM|CIs by normalization status|Operational CIs in the selected model categories, including CIs with no normalization status and excluding CIs whose hardware product model has the New normalization status|
|SAM|Installs by chart, broken down by software product|Software installs that have a normalized software product|
|Data Foundations|CIs by principal class and CIs by data integration source|Operational CIs in the principal classes that the dashboard filters include, last updated on or before the **Last updated** time|

A chart total and a list count can also differ for the following reasons:

-   Lists for the HAM and Data Foundations charts by model category, principal class, or data integration source omit CIs created or updated after the **Last updated** time. These lists can contain fewer CIs than the chart total.
-   Scope changes appear in the chart values only after the next data collection run.

**Parent Topic:**[CMDB success advisor reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-reference.md)

