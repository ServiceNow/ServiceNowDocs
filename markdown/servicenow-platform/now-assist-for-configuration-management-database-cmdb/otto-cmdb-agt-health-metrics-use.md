---
title: Review CMDB health metrics with ServiceNow Otto
description: Review health metrics and health scores by asking the CMDB health metrics manager AI agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-health-metrics-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB health, health metrics, Otto panel]
breadcrumb: [Use, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Review CMDB health metrics with ServiceNow Otto

Review health metrics and health scores by asking the CMDB health metrics manager AI agent in the ServiceNow Otto panel.

## Before you begin

Role required: sn\_cmdb\_admin and now\_assist\_panel\_user

## Procedure

1.  Select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] on the banner.

    The ServiceNow Otto panel opens.

2.  Enter `Help me with my CMDB Governance`.

    Answer the principal class question. Then select **Manage the CMDB health metrics** or **Review the CMDB health metrics**.

    The agent lists the enabled and disabled health dashboard jobs and the status of each health metric.

3.  If the agent asks which CI classes to check, enter one or more CI class names, or enter `all`.

    Entering `all` retrieves the health scores of all principal classes. You can enter any CI class.

    The agent lists the health scores for each class.

4.  If the agent lists similar CI classes, enter the class that you meant.

5.  To review the details of the scores, select the Health Dashboard link in the response.


## Result

If you check several classes, the agent summarizes which of the selected classes have metric scores and which don't.

