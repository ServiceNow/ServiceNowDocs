---
title: Architecture of the CMDB life cycle manager AI agent
description: The agent explains why life cycle policies matter, and then checks one class, a list of classes, or all principal classes for a published policy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-life-cycle-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB life cycle manager AI agent, life cycle policies, retirement definition, CMDB]
breadcrumb: [Architecture, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB life cycle manager AI agent

The agent explains why life cycle policies matter, and then checks one class, a list of classes, or all principal classes for a published policy.

## Stages

1.  The agent explains why life cycle policies matter. It shares this explanation once per conversation.
2.  The agent asks whether to check life cycle policies for all principal classes or for specific CI classes. You can enter any CI class.
3.  If a class name isn't recognized, the agent lists similar CI classes and asks you to confirm which class you mean.
4.  The agent checks each class for a published life cycle policy. If no policy applies, the agent checks for an active retirement definition. A policy or definition on a parent class applies to its child classes.
5.  The agent reports the result for each class with links to the matching records and to the Data Manager page, where you can create a policy.
6.  If you checked several classes, the agent summarizes which classes have policies and which don't. The agent then confirms that the life cycle policy step is complete.

You can skip any step or decline to provide input.

## Tools

The agent uses two tools. It doesn't use skills.

|Tool|Description|
|----|-----------|
|Check life cycle policies|Checks one class, a list of classes, or all principal classes for a published life cycle policy of type Retire, Archive, or Delete. If no policy applies, checks for an active retirement definition.|
|Get similar CI Classes|Returns up to five CI classes with names similar to the name that you entered.|

