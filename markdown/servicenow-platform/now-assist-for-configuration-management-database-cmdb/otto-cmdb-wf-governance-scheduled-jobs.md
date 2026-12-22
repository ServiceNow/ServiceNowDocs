---
title: Scheduled jobs used by the CMDB governance agentic workflow
description: Scheduled jobs calculate the health scores that the CMDB health metrics manager AI agent reports.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-scheduled-jobs.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [scheduled jobs, CMDB health, AI agents]
breadcrumb: [Reference, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Scheduled jobs used by the CMDB governance agentic workflow

Scheduled jobs calculate the health scores that the CMDB health metrics manager AI agent reports.

The CMDB health metrics manager AI agent lists the Scheduled Script Execution \[sysauto\_script\] jobs whose name contains CMDB Health. The response reports whether each job is active.

<table><thead><tr><th>

Job

</th><th>

Description

</th></tr></thead><tbody><tr><td>

CMDB Health Dashboard - Completeness Score Calculation

</td><td>

Calculates the completeness KPI of CMDB health.

</td></tr><tr><td>

CMDB Health Dashboard - Compliance Score Calculation

</td><td>

Calculates the compliance KPI of CMDB health.

</td></tr><tr><td>

CMDB Health Dashboard - Correctness Score Calculation

</td><td>

Calculates the correctness KPI of CMDB health.

</td></tr><tr><td>

CMDB Health Dashboard - Relationship Score Calculation

</td><td>

Calculates the CI relationships KPI of CMDB health.

</td></tr><tr><td>

CMDB Health Dashboard - Relationship Compliance Processor

</td><td>

Calculates the compliance of relationships with suggested relationships and with hosting and containment rules.

</td></tr></tbody>
</table>The four score calculation jobs are inactive by default. Enable the jobs to calculate health metrics. For instructions, see [Enable and configure a CMDB Health Dashboard job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/t_EnableCMDBHealthDashboardJob.md).

**Parent Topic:**[CMDB governance agentic workflow reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-reference.md)

