---
title: Architecture of the CMDB health metrics manager AI agent
description: The agent reports which health dashboard jobs are enabled, the status of each health metric, and the health scores of the CI classes that you specify.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-health-metrics-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [CMDB health, health scores, AI agent, workflow]
breadcrumb: [Architecture, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB health metrics manager AI agent

The agent reports which health dashboard jobs are enabled, the status of each health metric, and the health scores of the CI classes that you specify.

## Stages

The agent works through the following stages. You can skip any stage or choose not to provide input.

1.  If the agent hasn't explained health metrics in the conversation, it explains that health checks run as scheduled jobs. The agent also explains that you can review details on the CMDB Health dashboards. The agent then describes the following checks:
    -   The Completeness check measures the percentage of CIs that have all required and recommended attributes set.
    -   The Correctness check measures the percentage of CIs that are orphans, are stale, or are duplicates of other CIs.
    -   The Relationship check measures the percentage of CIs that have relationships with CIs that fail the Correctness checks.
    -   The Compliance check measures the percentage of CIs that comply with audits of specified CI settings.
2.  The agent uses the Check CMDB health dashboard jobs and health metrics tool. The response lists the enabled jobs and the disabled jobs. If you have the admin role, the response also links to the health job list. The response lists the status of each health metric.
3.  If no health metrics are calculated, the agent skips class selection and goes to the summary. If no jobs are enabled, the response indicates that you can calculate health metrics by enabling and running the jobs.
4.  If health metrics exist, the agent asks whether to retrieve health scores for all principal classes or for specific classes. You can enter any CI class, and the agent doesn't display a list of classes. If the name doesn't match a CI class, the agent uses the Get similar CI Classes tool and asks you to confirm which class you mean.
5.  The agent uses the Get CMDB health scores tool. For each class, the response lists each metric with its score as a percentage, its status, and how long ago the metric was evaluated. The response links to the Health Dashboard. For a class that has no scores, the response links to the health inclusion rules of the class.
6.  If you checked more than one class, the agent summarizes which classes have metric scores and which don't. The agent then confirms that the step is complete.

## Tools

The agent uses three tools. It doesn't use skills.

<table><thead><tr><th>

Tool

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Check CMDB health dashboard jobs and health metrics

</td><td>

Lists the health dashboard jobs that are enabled and disabled and the status of each health metric. Takes no input.

</td></tr><tr><td>

Get CMDB health scores

</td><td>

Retrieves the health scores of the CI classes that you specify, or of all principal classes.

</td></tr><tr><td>

Get similar CI Classes

</td><td>

Retrieves up to five CI classes with names similar to the name that you provided.

</td></tr></tbody>
</table>