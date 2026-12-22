---
title: CMDB Staleness Agent
description: Groups stale CIs by recommended remediation and guides you through applying an option to each group in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [stale CI, CMDB Staleness Agent, CI remediation, CI retirement, Data Foundations]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# CMDB Staleness Agent

Groups stale CIs by recommended remediation and guides you through applying an option to each group in the ServiceNow Otto panel.

## Overview of the CMDB Staleness Agent

A CI is stale when its record is no longer updated to match the asset that it represents. Stale CIs reduce trust in the CMDB and can cause incorrect assignments in incident management, change management, and compliance processes.

A weekly scheduled job assesses CIs against the staleness threshold of each CI class, using activity signals such as discovery contact, changes, and related tickets. The job saves each stale CI in a group with a recommended remediation.

The CMDB Staleness Agent presents one group at a time in the ServiceNow Otto panel. The weekly job applies a remediation option only after you accept that option for the group.

## Benefits

-   Presents stale CIs in up to four groups, each with a CI count and a recommended remediation.
-   Applies a remediation option to a group only after you accept the option.
-   Automates an option for a group so that later runs apply it to new stale CIs without review.

## Roles required

To set up or use the CMDB Staleness Agent, you must have the following roles.

|Role|Description|
|----|-----------|
|CMDB admin \[sn\_cmdb\_admin\]|Required to display the **Remediate with Otto** action on the **Stale CIs** card.|
|CMDB editor \[sn\_cmdb\_editor\]|Required to read and update the remediation records that the agent uses.|
|ServiceNow Otto panel user \[now\_assist\_panel\_user\]|Required to open the ServiceNow Otto panel and use the agent.|
|AI Agent Studio administrator \[sn\_aia.admin\]|Required to find and activate the CMDB Staleness Agent in AI Agent Studio. This role isn't granted by default. Ask a system administrator to grant it to you.|

## Availability

The CMDB Staleness Agent is installed with ServiceNow Otto for CMDB.

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

For steps to activate the agent, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

The **Remediate with Otto** action on the **Stale CIs** card is available only while the agent is active. The weekly scheduled job is active by default.

## Assists consumed per invocation

<table><thead><tr><th>

Name

</th><th>

Invocation

</th><th>

Assists

</th></tr></thead><tbody><tr><td>

Staleness Remediation Assistant

</td><td>



</td><td>



</td></tr></tbody>
</table>## Get started

<table id="otto-cmdb-agt-staleness-cards" class="nav-card presentation"><tbody><tr><td>

[Configure\[Omitted image "bus-sdlc.svg"\] Alt text:Review the prerequisites for the agent.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-configure.md)

</td><td>

[Architecture\[Omitted image "bus-workflow.svg"\] Alt text:See the stages the agent follows and the tools it uses.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-workflow.md)

</td><td>

[Remediate stale CIs with Otto\[Omitted image "bus-ai-otto.svg"\] Alt text:Review groups of stale CIs and apply a remediation option to each group.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-use.md)

</td></tr><tr><td>

[Reference\[Omitted image "bus-learn.svg"\] Alt text:Find additional details about the agent, such as scheduled jobs, tables, and domain separation.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-reference.md)

</td><td>

[Troubleshooting\[Omitted image "bus-root-cause-issue-resolution.svg"\] Alt text:Find out why a request to an AI agent failed.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

</td><td>

 

</td></tr></tbody>
</table>