---
title: AI agent request fails or returns an error
description: Check the Execution Plan and Generative AI Log tables to find out why a request to an ServiceNow Otto for CMDB AI agent failed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-ai-agent-request-fails.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: topic
last_updated: "2026-12-01"
reading_time_minutes: 1
keywords: [AI agent, agentic workflow, troubleshooting, Execution Plan, Generative AI Log]
breadcrumb: [Troubleshooting, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# AI agent request fails or returns an error

Check the Execution Plan and Generative AI Log tables to find out why a request to an ServiceNow Otto for CMDB AI agent failed.

## Symptom

A request to a ServiceNow Otto for CMDB AI agent or agentic workflow returns an error or doesn't finish.

## Solution

## Procedure

1.  Open the Execution Plan \[sn\_aia\_execution\_plan\] table by entering `sn_aia_execution_plan.list` in the navigation filter.

    The table stores the runs of agentic workflows.

2.  Open the record of the request.

    Use the **Agentic workflow** or **Agent** field and the **Start time** field to find the record.

3.  Check the **Status**, **State**, and **State Reason** fields.

    A **Status** of **Error** means that the run failed. The **State Reason** field shows the cause, such as **Planning Failed** or **Execution Failed**.

4.  Open the Generative AI Log \[sys\_generative\_ai\_log\] table by entering `sys_generative_ai_log.list` in the navigation filter.

    Check the **Status**, **Error**, and **Error Code** fields of the entries that were logged when the request ran.


**Parent Topic:**[Troubleshooting ServiceNow Otto for CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

