---
title: Check life cycle policies with ServiceNow Otto
description: Check the life cycle policies of CI classes by asking the CMDB life cycle manager AI agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-life-cycle-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB life cycle manager AI agent, life cycle policies, retirement definition, CMDB]
breadcrumb: [Use, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Check life cycle policies with ServiceNow Otto

Check the life cycle policies of CI classes by asking the CMDB life cycle manager AI agent in the ServiceNow Otto panel.

## Before you begin

Role required: sn\_cmdb\_admin and now\_assist\_panel\_user

## About this task

The agent runs as part of the Provide advice on CMDB governance agentic workflow. The agent checks policies and provides links to the workspace where you create a policy or a retirement definition. The agent doesn't create or change them.

## Procedure

1.  Open the ServiceNow Otto panel.

2.  Enter `Help me with my CMDB Governance`.

    Select **Manage the lifecycle policies of CI classes**. If you have read-only access, the option is **Review the lifecycle policies of CI classes**.

3.  Enter the CI classes to check.

    Enter `all` to check all principal classes. Otherwise, enter the name or label of one or more CI classes.

4.  If the agent lists similar CI classes, enter the class that you mean.

5.  Review the result for each class.

    The agent reports the life cycle policy or retirement definition that applies to each class. The agent also provides a link to the Data Manager page.


## Result

The agent confirms that the life cycle policy step is complete.

