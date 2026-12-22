---
title: Architecture of the CMDB principal class manager AI agent
description: The agent checks your governance access level, lists current and recommended principal classes, and marks or unmarks the classes that you enter.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-principal-class-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [CMDB principal class manager AI agent, principal classes, principal CI classes, CMDB]
breadcrumb: [Architecture, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB principal class manager AI agent

The agent checks your governance access level, lists current and recommended principal classes, and marks or unmarks the classes that you enter.

## Stages

1.  The agent checks your CMDB governance access level. It uses Manage wording for write access and Review wording for read-only access.
2.  The agent explains the benefit of principal classes. It shares this explanation once per conversation.
3.  The agent lists the current principal classes and recommended classes. The agent also indicates whether you have permission to mark or unmark classes.
4.  If you have write access, the agent asks whether to mark a recommended class or unmark a current principal class. You can enter any CI class or decline.
5.  If a class name isn't recognized, the agent lists similar CI classes and asks you to confirm which class you mean.
6.  The agent marks or unmarks the class, and then asks whether to change another class. This stage repeats until you're done.
7.  If you changed several classes, the agent summarizes the actions. The agent then confirms that the principal class step is complete.

If you have read-only access, the agent skips stages 4 to 6. It asks whether you're done reviewing and repeats the list until you are.

You can skip any step or decline to provide input.

When the Provide advice on CMDB governance agentic workflow requires your access level, the agentic workflow asks the agent to run only the first stage.

## Tools

The agent uses five tools. It doesn't use skills.

|Tool|Description|
|----|-----------|
|Get CMDB governance access level|Checks whether you have write access or read-only access to principal classes, life cycle policies, data certification and attestation policies, health metrics, and data ownership.|
|Identify principal classes|Lists the current principal classes and the recommended classes. Indicates whether you can mark or unmark principal classes.|
|Mark CI class as principal|Marks one or more CI classes as principal. Doesn't apply to the root class, Configuration Item. Runs in supervised mode.|
|Unmark CI class as principal|Removes principal status from one or more CI classes, or from every current principal class when you enter `all`. Runs in supervised mode.|
|Get similar CI Classes|Returns up to five CI classes with names similar to the name that you entered.|

