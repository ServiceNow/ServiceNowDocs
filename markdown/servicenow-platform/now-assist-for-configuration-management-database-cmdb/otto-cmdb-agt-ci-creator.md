---
title: Create configuration item agentic workflow
description: Create a CI in the CMDB by choosing a class and providing attribute values in a conversation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [CMDB CI creator AI agent, Create configuration item, create CI, agentic workflow, Otto]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Create configuration item agentic workflow

Create a CI in the CMDB by choosing a class and providing attribute values in a conversation.

## Overview of the Create configuration item agentic workflow

Creating a CI manually requires knowing its class and the attributes that the class requires. The Create configuration item agentic workflow guides you through the process in a conversation with ServiceNow Otto. The workflow uses the CMDB CI creator AI agent, which finds the class, lists the attributes that it requires, and creates the CI after you provide values.

## Benefits

-   Find the right class from a free-form name, such as Linux server, instead of the technical class name.
-   Review the attributes that a class requires before you enter values.
-   Create CIs through identification and reconciliation, so the agent doesn't create a CI that matches an existing one.

## Roles required

To set up or use the Create configuration item agentic workflow, you must have the following roles.

|Role|Description|
|----|-----------|
|CMDB editor \[sn\_cmdb\_editor\]|Required to use the agent.|
|ServiceNow Otto panel user \[now\_assist\_panel\_user\]|Required to open the ServiceNow Otto panel and use the agent.|

## Availability

The agentic workflow and its CMDB CI creator AI agent are installed with ServiceNow Otto for CMDB.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

For steps to activate them, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

## Assists consumed per invocation

Charged at the standard rate for agentic workflows. For details, see [Assist overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/sn-assist-overview.pdf).

## Get started

<table id="otto-cmdb-agt-ci-creator-cards" class="nav-card presentation"><tbody><tr><td>

[Configure\[Omitted image "bus-sdlc.svg"\] Alt text:Review the prerequisites for the agent.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-configure.md)

</td><td>

[Architecture\[Omitted image "bus-workflow.svg"\] Alt text:See the stages the agent follows and the tools it uses.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-workflow.md)

</td><td>

[Create a CI with ServiceNow Otto\[Omitted image "bus-ai-otto.svg"\] Alt text:Create a CI by choosing a class.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-use.md)

</td></tr><tr><td>

[Reference\[Omitted image "bus-learn.svg"\] Alt text:Find additional details about the agent, such as tables and domain separation.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-reference.md)

</td><td>

[Troubleshooting\[Omitted image "bus-root-cause-issue-resolution.svg"\] Alt text:Find out why a request to an AI agent failed.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

</td><td>

 

</td></tr></tbody>
</table>