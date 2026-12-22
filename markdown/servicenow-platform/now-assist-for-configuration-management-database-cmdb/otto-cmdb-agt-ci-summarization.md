---
title: Configuration item summarization AI agent
description: Generates a summary of a CI from its sys\_id by using the CI summarization skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [Configuration item summarization AI agent, CI summarization, summarize CI, Otto]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configuration item summarization AI agent

Generates a summary of a CI from its sys\_id by using the CI summarization skill.

## Overview of the Configuration item summarization AI agent

Understanding the state of a CI means checking its attributes, alerts, and vulnerabilities in separate places. The Configuration item summarization AI agent generates a summary of a CI from the sys\_id of the CI by using the CI summarization skill. An administrator or an orchestrating agent provides the sys\_id.

## Benefits

-   Get a summary of a CI in one step from its sys\_id.
-   Base the summary on the data that is available for the CI. The data includes attributes, alert counts by severity, vulnerability counts by risk rating, CMDB 360 discovery sources, and the incidents, problems, and change requests of the CI.
-   Limit summaries to CIs that you can read.

## Roles required

To set up or use the Configuration item summarization AI agent, you must have the following roles.

|Role|Description|
|----|-----------|
|CMDB user \[sn\_cmdb\_user\]|Required to use the agent.|

You must also have read access to the CI that you summarize.

## Availability

The Configuration item summarization AI agent is installed with ServiceNow Otto for CMDB.

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

## CI summarization skill

The CI summarization skill generates a concise, human-readable summary of the key information about a CI. You can run the skill from a CI form or through the Configuration item summarization AI agent.

The skill is an in-product skill, so it has no invocation phrase. You run it by selecting **Summarize** on a CI form.

To use the skill, you must have the sn\_cmdb\_user role. For setup, see [Configuring the Configuration item summarization AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-configure.md). For the steps to run the skill, see [View a summary of a CI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-use.md).

## Assists consumed per invocation

The CI summarization skill uses one assist per invocation. The Configuration item summarization AI agent does not consume assists.

<table><thead><tr><th>

Name

</th><th>

Invocation

</th><th>

Assists

</th></tr></thead><tbody><tr><td>

CI summarization

</td><td>

One summary that you generate by selecting **Summarize** on a CI form

</td><td>

1

</td></tr></tbody>
</table>## Get started

<table id="otto-cmdb-agt-ci-summarization-cards" class="nav-card presentation"><tbody><tr><td>

[Configure\[Omitted image "bus-sdlc.svg"\] Alt text:Review the prerequisites for the agent.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-configure.md)

</td><td>

[Architecture\[Omitted image "bus-workflow.svg"\] Alt text:See the stages the agent follows and the tools it uses.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-workflow.md)

</td><td>

[View a summary of a CI\[Omitted image "bus-ai-otto.svg"\] Alt text:View the summary of a CI from the CI form.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-use.md)

</td></tr><tr><td>

[Reference\[Omitted image "bus-learn.svg"\] Alt text:Find additional details about the agent, such as tables and domain separation.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-reference.md)

</td><td>

[Troubleshooting\[Omitted image "bus-root-cause-issue-resolution.svg"\] Alt text:Find out why a request to an AI agent failed.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

</td><td>

 

</td></tr></tbody>
</table>