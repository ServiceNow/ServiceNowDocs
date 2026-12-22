---
title: Manage duplicate CIs skill tables
description: The manage duplicate CIs skill reads records in five tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-24"
reading_time_minutes: 1
keywords: [duplicate CI, manage duplicate CIs, ServiceNow Otto for CMDB, tables]
breadcrumb: [Reference, Manage duplicate CIs skill, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Manage duplicate CIs skill tables

The manage duplicate CIs skill reads records in five tables.

## Tables

The manage duplicate CIs skill reads the following tables.

|Table|Use|
|-----|---|
|Remediate Duplicate Task \[reconcile\_duplicate\_task\]|Holds the de-duplication tasks. The skill counts the active tasks and reads the details of each task.|
|Reconcile Duplicate Task Data \[reconcile\_duplicate\_task\_data\]|Holds the de-duplication task data that the scheduled jobs populate. The skill reads the data to analyze the root causes of duplication.|
|Remediate Duplicate Task Group \[sn\_cmdb\_ws\_reconcile\_duplicate\_task\_group\]|Holds the groups of related tasks that support the root cause analysis.|
|Reconcile Duplicate Template \[reconcile\_duplicate\_template\]|Holds the de-duplication templates. The skill reads the published templates that aren't AI managed, and matches them to the class of a task.|
|Duplicate Audit Result \[duplicate\_audit\_result\]|Holds the results of duplicate audits. The skill counts the CIs that a follow-on task covers.|

**Parent Topic:**[Manage duplicate CIs skill reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-reference.md)

