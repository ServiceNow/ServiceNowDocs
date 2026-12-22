---
title: Create a CI with ServiceNow Otto
description: Create a CI by choosing a class and entering attribute values in a conversation with the CMDB CI creator AI agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [create CI, configuration item, CMDB CI creator AI agent, Otto]
breadcrumb: [Create configuration item agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a CI with ServiceNow Otto

Create a CI by choosing a class and entering attribute values in a conversation with the CMDB CI creator AI agent in the ServiceNow Otto panel.

## Before you begin

Role required: sn\_cmdb\_editor and now\_assist\_panel\_user

## Procedure

1.  In CMDB Workspace or Service Graph Workspace, select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\].

    The ServiceNow Otto panel opens.

2.  Enter a request to create a CI.

    The request can include the class of the CI to create.

3.  Enter the class of the CI to create.

    The agent asks for the class only when the request doesn't include one. A free-form name, such as Linux server, is accepted. The agent lists up to five similar classes that support creation.

    The agent lists the attributes that the class requires.

4.  Enter values for the required attributes.

    If the agent lists more than one group of attributes, provide every attribute in at least one group. Enter the values in free form or in a structured format such as JSON or YAML. XML isn't supported.

5.  Confirm the class and the attribute values.

    The agent creates the CI and returns a link to it.


## Utterances

Utterances such as the following invoke the agent:

-   `Help me create a CI`
-   `Help me create a Linux server`
-   `Help me populate the CMDB`

## What to do next

The agent asks whether to create another CI. To create another CI, reply yes.

