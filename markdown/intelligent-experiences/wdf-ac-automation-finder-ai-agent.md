---
title: Automation finder AI agent
description: This Workflow Data Fabric agent fetches automation records from tables on your instance. The agent discovers relevant automations for a specified asset, estimates cost and time savings, saves the discovered automations, and presents a value insights summary to the user.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/wdf-ac-automation-finder-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Workflow Data Fabric AI agents, Workflow Data Fabric AI agents, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# Automation finder AI agent

This Workflow Data Fabric agent fetches automation records from tables on your instance. The agent discovers relevant automations for a specified asset, estimates cost and time savings, saves the discovered automations, and presents a value insights summary to the user.

## Workflow

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default. To turn on the AI agent, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

1.  Pass the input JSON received from the data-collection agent to the automation discovery tool to find relevant automations.
2.  For the first few discovered automations, run the saving estimator tool to calculate time and cost savings per run, then append those estimates to each automation's record.
3.  Execute the discovered automations tool to persist the results and generate a summary.
4.  Display the output under the title **Value Insights**, without listing individual automations or inventing additional content.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Allow third party to access this AI agent

</td></tr><tr><td>

Allow AI specialists to access this AI agent

</td></tr><tr><td>

Manage long-term memory

</td></tr><tr><td>

Tools

</td><td>

-   Script: Automation Discovery
-   Topic: Discovered Automations
-   Generative AI skill: Saving Estimator

</td></tr><tr><td>

Allowed user roles

</td></tr><tr><td>

Data access roles

</td><td>

sn\_ac.automation\_technical\_user

</td></tr><tr><td>

Triggers

</td><td>

sn\_ac.automation\_technical\_user

</td></tr><tr><td>

Channels

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Automation Explorer

</td></tr></tbody>
</table>Learn more about Workflow Data Fabric at [Build an automation with AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/build-automation-now-assist.md).

**Parent Topic:**[Workflow Data Fabric AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/wdf-ai-agents-overview.md)

