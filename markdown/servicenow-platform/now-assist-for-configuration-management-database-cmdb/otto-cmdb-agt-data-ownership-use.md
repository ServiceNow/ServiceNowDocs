---
title: Check the data ownership of a CI class with ServiceNow Otto
description: Evaluate the ownership quality of one or more CI classes by asking the CMDB data ownership manager AI agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-data-ownership-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [data ownership, CI ownership, Otto panel]
breadcrumb: [Use, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Check the data ownership of a CI class with ServiceNow Otto

Evaluate the ownership quality of one or more CI classes by asking the CMDB data ownership manager AI agent in the ServiceNow Otto panel.

## Before you begin

Role required: sn\_cmdb\_admin and now\_assist\_panel\_user

## Procedure

1.  Select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] on the banner.

    The ServiceNow Otto panel opens.

2.  Enter `Help me with my CMDB Governance`.

    Answer the principal class question. Then select **Manage the ownership of CI classes** or **Review the ownership of CI classes**.

3.  When the agent asks which CI class to check, enter a CI class name or label.

    You can enter any CI class. The ownership evaluation requires a class that contains CIs.

4.  If the agent lists similar CI classes, enter the class with CIs that you meant.

5.  Confirm the ownership field, or enter a different ownership field.

    The agent proposes the Managed By Group field by default. A different field must reference the User or Group table.

    The agent returns the health score and a breakdown of the CIs that have no owner or an inactive owner.

6.  To check another CI class, answer yes when the agent asks, and then enter the next class.


## Result

If you evaluate several classes, the agent summarizes the scores for the selected classes.

