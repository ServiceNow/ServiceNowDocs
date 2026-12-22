---
title: Manage duplicate CIs skill scheduled jobs
description: Three scheduled jobs prepare the de-duplication data that the manage duplicate CIs skill reads.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-scheduled-jobs.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-24"
reading_time_minutes: 1
keywords: [duplicate CI, manage duplicate CIs, ServiceNow Otto for CMDB, scheduled jobs]
breadcrumb: [Reference, Manage duplicate CIs skill, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Manage duplicate CIs skill scheduled jobs

Three scheduled jobs prepare the de-duplication data that the manage duplicate CIs skill reads.

## Scheduled jobs

The manage duplicate CIs skill depends on three jobs in the Scheduled Script Execution \[sysauto\_script\] table.

|Job|Default state|Schedule|Description|
|---|-------------|--------|-----------|
|**De-duplication: Populate Duplicate Task Data**|Active|Daily at 00:45.|Populates the Reconcile Duplicate Task Data \[reconcile\_duplicate\_task\_data\] table that the skill reads.|
|**PopulateDuplicate Task Group Daily**|Active|Daily at 04:00.|Groups related de-duplication tasks to provide the root cause analysis.|
|**CMDB Health Dashboard - Correctness Score Calculation**|Inactive|Daily at 03:00.|Improves the accuracy of the summary details on the CMDB Health Dashboard. The skill checks whether this job is active.|

**Parent Topic:**[Manage duplicate CIs skill reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-reference.md)

