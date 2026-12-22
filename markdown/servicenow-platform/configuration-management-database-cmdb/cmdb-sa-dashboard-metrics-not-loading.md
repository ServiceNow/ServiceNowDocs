---
title: Some dashboard metrics not loading
description: Check the data collection job log when an advisor dashboard displays a notification that some metrics didn't load.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-dashboard-metrics-not-loading.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: topic
last_updated: "2026-11-10"
reading_time_minutes: 1
keywords: [dashboard metrics not loading, data collection limit, advisor dashboard notification, data collection job log]
breadcrumb: [Reference, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Some dashboard metrics not loading

Check the data collection job log when an advisor dashboard displays a notification that some metrics didn't load.

## Symptom

The advisor dashboard for Hardware Asset Management \(HAM\), Data Foundations, or Software Asset Management \(SAM\) displays a notification banner. The banner indicates that some metrics couldn't load and that the data collection limit might have been reached. The banner includes the **Learn more about data collection limits** link.

## Cause

The latest run of the Performance Analytics data collection job for the product ended in the Collected with errors state. The banner names the data collection limit as one possible reason.

The banner displays only while the most recent run ended with errors.

Another possible cause is a data collection job whose Run as user was deleted or deactivated. The job log then indicates that the job couldn't impersonate that user.

## Resolution

Role required: admin or pa\_data\_collector

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics Administration** &gt; **Data Collector** &gt; **Job Logs**.

2.  Filter the list on the data collection job for the affected product.

    The job names start with **CMDB success advisor data collection for**, followed by **HAM**, **Data Foundation**, or **SAM**.

3.  Open the log with the most recent **Completed** date.

4.  Check the **State** field.

    If the state is Collected with errors, the run caused the banner. To review the data collector limits, see [Data collector Performance Analytics properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/pa-dc-props.md).

5.  If the log indicates that the job couldn't impersonate the Run as user, set the **Run as** field of the job to an active user.

    For information about the field, see [Create or schedule a data collection job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/t_CreatASchedDataCollJob.md).


**Parent Topic:**[CMDB success advisor reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-reference.md)

