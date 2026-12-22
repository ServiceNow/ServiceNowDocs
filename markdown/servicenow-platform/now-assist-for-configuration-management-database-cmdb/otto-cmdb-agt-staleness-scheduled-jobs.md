---
title: CMDB Staleness Agent scheduled jobs
description: The CMDB Staleness Agent depends on one scheduled job that assesses stale CIs and applies the options that you accept.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-scheduled-jobs.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [CMDB Staleness Agent, scheduled jobs, stale CI]
breadcrumb: [Reference, CMDB Staleness Agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB Staleness Agent scheduled jobs

The CMDB Staleness Agent depends on one scheduled job that assesses stale CIs and applies the options that you accept.

## Scheduled jobs

The CMDB Staleness Agent depends on one job in the Scheduled Script Execution \[sysauto\_script\] table. The job is active by default and runs whether or not the agent is active.

|Job|Default state|Schedule|Description|
|---|-------------|--------|-----------|
|**CMDB Staleness Remediation DF Advisor Job**|Active|Every week on Monday.|Assesses CIs against the staleness thresholds and saves each stale CI for review in a group. Applies the options that you accepted. For groups that you set to automate, applies the saved option without review.|

The job runs only while staleness remediation is enabled.

