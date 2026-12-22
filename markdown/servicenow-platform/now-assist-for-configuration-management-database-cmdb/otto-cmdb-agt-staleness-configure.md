---
title: Configuring the CMDB Staleness Agent
description: Verify the application, the ServiceNow Otto panel, the agent activation, and the staleness settings of your CI classes before you remediate stale CIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-configure.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [configure CMDB Staleness Agent, staleness threshold, stale CI]
breadcrumb: [CMDB Staleness Agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configuring the CMDB Staleness Agent

Verify the application, the ServiceNow Otto panel, the agent activation, and the staleness settings of your CI classes before you remediate stale CIs.

## Prerequisites

Verify these prerequisites before you use the CMDB Staleness Agent:

-   ServiceNow Otto for CMDB \[sn\_cmdb\_gen\_ai\] is installed.
-   CMDB success advisor is installed, because you start the agent from the Data Foundations advisor dashboard.
-   The ServiceNow Otto panel is activated and uses premium chat. If the panel isn't activated or doesn't use premium chat, the **Remediate with Otto** action is disabled.
-   The CMDB Staleness Agent is active. It is inactive by default. See [Activation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-configure.md).
-   To use the agent, you must have the sn\_cmdb\_admin role, the sn\_cmdb\_editor role, and the now\_assist\_panel\_user role. To activate the agent, you must have the sn\_aia.admin role. The sn\_aia.admin role isn't granted by default. Ask a system administrator to grant it to you.

## Activation

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

Activate the agent from the **AI agents** tab in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

The scheduled job that assesses CIs is active by default, and activating the agent doesn't change it. For the job and its schedule, see [CMDB Staleness Agent scheduled jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-scheduled-jobs.md).

## Settings that affect grouping

Each CI class defines how long a CI can go without an update before it is stale. Define these settings for each class in the CI Class Manager:

-   Staleness threshold: the number of days without an update after which a CI is stale. The default is 90 days.
-   Attestation validity: the number of days that a positive attestation excludes a CI from the next staleness check. The default is 365 days.
-   Retirement period: the number of days that a CI stays retired before you can archive it. The default is 30 days.
-   Archive period: the number of days that a CI stays archived before deletion. The default is 120 days.

Retirement definitions in Data Manager control how retirement changes a CI. During the conversation, the agent links to the staleness settings and to the retirement definitions.

