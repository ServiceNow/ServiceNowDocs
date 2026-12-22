---
title: CMDB governance agentic workflow
description: Evaluates the state of your CMDB and advises on governance best practices, such as principal classes, life cycle and data certification policies, and health metrics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 3
keywords: [CMDB governance, agentic workflow, AI agents]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# CMDB governance agentic workflow

Evaluates the state of your CMDB and advises on governance best practices, such as principal classes, life cycle and data certification policies, and health metrics.

## Overview of the CMDB governance agentic workflow

The CMDB governance agentic workflow is named Provide advice on CMDB governance. The agentic workflow assigns a governance request to one of five AI agents. Each agent covers one area of CMDB governance.

## Benefits

-   Check the data certification, attestation, and life cycle policy coverage of several CI classes, or of all principal classes, in one conversation.
-   Measure the ownership quality of a CI class and get a Poor, Average, or Healthy score.
-   Review the status of the health dashboard jobs and the health scores of several CI classes in one conversation.
-   Mark or unmark principal classes in one conversation and review a summary of the changes.

## Roles required

To set up or use the CMDB governance agentic workflow, you must have the following roles.

|Role|Description|
|----|-----------|
|CMDB administrator \[sn\_cmdb\_admin\]|Required to run the AI agents.|
|ServiceNow Otto panel user \[now\_assist\_panel\_user\]|Required to open the ServiceNow Otto panel and use the AI agents.|

Some options require additional access. For the options and the access that determines them, see [Using the CMDB governance agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-use.md).

## Availability

The agentic workflow and its AI agents are part of ServiceNow Otto for CMDB \(sn\_cmdb\_gen\_ai\).

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The agents are members of the CMDB Data Governance team in the Provide advice on CMDB governance agentic workflow. The agents run in the ServiceNow Otto panel.

## Assists consumed per invocation

Charged at the standard rate for agentic workflows. For details, see [Assist overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/sn-assist-overview.pdf).

## AI agents in the agentic workflow

<table id="otto-cmdb-wf-governance-agent-cards" class="nav-card presentation"><tbody><tr><td>

[CMDB data certification and attestation manager AI agentChecks whether CI classes have data certification and attestation policies and identifies the policy that applies to each class.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-cert-attestation.md)

</td><td>

[CMDB data ownership manager AI agentEvaluates the quality of CI ownership data for a CI class and returns an ownership health score of Poor, Average, or Healthy.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-data-ownership.md)

</td></tr><tr><td>

[CMDB health metrics manager AI agentReports the status of the CMDB Health Dashboard jobs and metrics and retrieves the health scores of CI classes.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-health-metrics.md)

</td><td>

[CMDB life cycle manager AI agentCheck whether CI classes have life cycle policies or retirement definitions to keep stale CIs and irrelevant reference data out of the CMDB.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-life-cycle.md)

</td></tr><tr><td>

[CMDB principal class manager AI agentReview principal CI classes, get recommendations for new principal classes, and mark or unmark classes as principal.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-principal-class.md)

</td><td>

 

</td></tr></tbody>
</table>## Get started

<table id="otto-cmdb-wf-governance-cards" class="nav-card presentation"><tbody><tr><td>

[Configure\[Omitted image "bus-sdlc.svg"\] Alt text:Review the prerequisites for the agentic workflow.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-configure.md)

</td><td>

[Architecture\[Omitted image "bus-workflow.svg"\] Alt text:See what each AI agent does and the tools that it uses.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-architecture.md)

</td><td>

[Use the agentic workflow with ServiceNow Otto\[Omitted image "bus-ai-otto.svg"\] Alt text:Start the agentic workflow and review the options that it offers.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-use.md)

</td></tr><tr><td>

[Reference\[Omitted image "bus-learn.svg"\] Alt text:Find additional details about the agentic workflow, such as properties, tables, and domain separation.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-reference.md)

</td><td>

[Troubleshooting\[Omitted image "bus-root-cause-issue-resolution.svg"\] Alt text:Find out why a request to an AI agent failed.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

</td><td>

 

</td></tr></tbody>
</table>