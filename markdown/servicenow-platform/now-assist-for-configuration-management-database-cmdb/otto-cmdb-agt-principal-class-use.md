---
title: Manage principal CI classes with ServiceNow Otto
description: Review, mark, and unmark principal CI classes by asking the CMDB principal class manager AI agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-principal-class-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB principal class manager AI agent, principal classes, principal CI classes, CMDB]
breadcrumb: [Use, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Manage principal CI classes with ServiceNow Otto

Review, mark, and unmark principal CI classes by asking the CMDB principal class manager AI agent in the ServiceNow Otto panel.

## Before you begin

Role required: sn\_cmdb\_admin and now\_assist\_panel\_user

## About this task

The agent runs as part of the Provide advice on CMDB governance agentic workflow. List views show only CIs in principal classes.

## Procedure

1.  Open the ServiceNow Otto panel.

2.  Enter `Help me with my CMDB Governance`.

    The agent then asks whether to go through your principal classes first. Answer `yes`.

3.  Review the lists of current principal classes and recommended classes.

    The agent recommends classes based on incident, change request, and problem records created in the last 90 days by default.

4.  Enter the CI class to mark or unmark as principal.

    You can enter any CI class, including a class that isn't in the lists. Enter several class names separated by commas to change several classes. To unmark every current principal class, enter `all`.

5.  If the agent lists similar CI classes, enter the class that you mean.

6.  Enter another CI class, or tell the agent that you're done.

    The agent changes the class that you entered and asks whether to change another class.


## Result

If you changed several classes, the agent summarizes the actions that it performed. The agent then confirms that the principal class step is complete.

