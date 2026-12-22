---
title: Include related list counts in CI summaries
description: Include counts of related records in CI summaries when the related lists hold more data than the summarization request can carry.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-related-lists.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [CI summarization, related lists, system property]
breadcrumb: [Configure, Configuration item summarization AI agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Include related list counts in CI summaries

Include counts of related records in CI summaries when the related lists hold more data than the summarization request can carry.

## Before you begin

Role required: admin

## About this task

A CI summary includes records from the related lists that the CI summarization skill reads: incidents, problems, change requests, and service associations of the CI.

When the related lists hold more data than the request can carry, the summary can include counts of the records instead. The **sn\_cmdb\_gen\_ai.ci\_summarization\_aggregation** property controls the counts and is false by default.

## Procedure

1.  Open the **sn\_cmdb\_gen\_ai.ci\_summarization\_aggregation** system property.

    For how to find and edit system properties for AI applications, see [Manage system properties for AI applications in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-manage-system-properties.md).

2.  Set the value to `true`.

3.  Save the change.


## Result

The summary includes counts of related records when the related lists hold more data than the request can carry.

**Related topics**  


[Properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-properties.md)

