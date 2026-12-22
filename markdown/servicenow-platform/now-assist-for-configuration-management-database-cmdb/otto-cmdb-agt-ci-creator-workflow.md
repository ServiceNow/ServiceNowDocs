---
title: Architecture of the CMDB CI creator AI agent
description: The agent confirms a CI class and its attribute values with you and then creates the CI in that class.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [CMDB CI creator AI agent workflow, create CI]
breadcrumb: [Create configuration item agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB CI creator AI agent

The agent confirms a CI class and its attribute values with you and then creates the CI in that class.

## Stages

1.  You provide a class name, either in the first request or when the agent asks for one.
2.  The agent runs the Get similar CI Classes with attributes for creation tool with the name. The tool returns the matching classes that support creation and the attributes that each class requires.
3.  If no returned class is valid, you can continue with a technical class name and all attributes, or start over with a free-form name.
4.  After the class is confirmed as valid, the agent asks for the attribute values. You can continue without providing every attribute.
5.  The agent summarizes the class and the attribute values as Attribute: Value pairs and waits for you to confirm.
6.  The agent converts the attribute values to a JSON object, whatever format you entered them in, and runs the Create new record for CI class tool. If creation succeeds, the agent returns the tool response, which includes a link to the new CI.
7.  If creation fails because of a technical error, the agent states that an error occurred and asks you to start over.
8.  If creation fails for another reason, such as a missing attribute, the agent relays the error and asks you for the next step.
9.  The agent asks whether to create another CI. If the answer is yes, the process restarts at the first stage. Otherwise, the agent thanks you and ends the conversation.

## Workflow diagram

The diagram shows how a request to create a CI moves through the agent.

\[Omitted image "create-ci-workflow-diagram.svg"\] Alt text: A user starts from the ServiceNow Otto panel or an external AI client. The agent identifies the class, collects and previews values, then creates the CI or stops.

You can start from the ServiceNow Otto panel or from an external AI client that connects through the CMDB MCP server. Both paths follow the same stages.

Before the agent writes anything, it previews the request in the Identification and Reconciliation Engine \(IRE\) as a dry run. The preview confirms that the request is a new, valid CI.

If the preview shows a new, valid CI, the agent creates it and links to it in your workspace. Otherwise, the agent writes nothing and tells you why.

## Tools

|Tool|Description|
|----|-----------|
|Get similar CI Classes with attributes for creation|Finds up to five classes that match a class name, keeps only the classes that support creation, and returns the attributes that each class requires.|
|Create new record for CI class|Creates a CI in the specified class from the attribute values, which the agent passes as a JSON object string.|
|Look up CI Classes|Looks up CI classes by name, confirms that they exist, and returns the description, the required attributes, and whether each class is dependent or independent. Classes that aren't valid aren't returned.|

