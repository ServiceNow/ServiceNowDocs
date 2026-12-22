---
title: Exploring AI Agent Advisor
description: AI Agent Advisor automatically discovers automation opportunities in your instance and helps you to deploy AI agents to implement them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/exploring-ai-agent-advisor.html
release: australia
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 2
keywords: [AI Agent Advisor, AI Admin Center, Agent Miner, AI agents, AI opportunities, AI setup]
breadcrumb: [AI Agent Advisor, AI Admin Center, Enable AI experiences]
---

# Exploring AI Agent Advisor

AI Agent Advisor automatically discovers automation opportunities in your instance and helps you to deploy AI agents to implement them.

## AI Agent Advisor overview

AI Agent Advisor analyzes your instance data to identify the most frequent and impactful opportunities for efficiency gains in your workflows. For each identified opportunity, it proposes AI agents that can automate the solution, and generates new agents when no existing match is available.

This gives the AI administrator a data-driven starting point for AI adoption, eliminating the guesswork of deciding where to apply automation.

## AI Agent Advisor users

The following table lists the primary users of AI Agent Advisor.

<table id="table_rzv_n21_k3c"><thead><tr><th>

User

</th><th>

Description

</th></tr></thead><tbody><tr><td>

AI Administrators

</td><td>

AI administrators responsible for organization-wide AI deployment and management

</td></tr><tr><td>

Platform administrators

</td><td>

Platform administrators overseeing enterprise AI governance

</td></tr><tr><td>

AI builders and practitioners

</td><td>

AI practitioners building and deploying custom AI solutions across ServiceNow workflows

</td></tr></tbody>
</table>## AI Agent Advisor workflow

The following diagram shows the AI Agent Advisor workflow.

\[Omitted image "mmasset0022026-ai-agent-advisor-workflow.png"\] Alt text: AI Agent Advisor workflow and activities.

AI Agent Advisor operates through three sequential phases:

-   **Mine**

    The system analyzes the records in your instance \(for example, incident and case records\) on a scheduled basis to identify recurring problems that are candidates for automation.

    You can configure the data sources, filters, and schedule to target the most relevant records for your organization.

-   **Match**

    For each identified opportunity, the system maps the resolution steps to existing AI agents, tools, and agentic workflows already available on your platform.

-   **Make**

    When no existing agent is a strong match for a resolution step, the system generates a new AI agent tailored to that specific problem.


The result is a prioritized list of automation opportunities. Each opportunity displays the estimated time and cost savings, number of records analyzed, and available AI assets. AI Agent Advisor generates the resolution steps using the data from existing records on your instance. You can use this list to decide which opportunities to act on first.

## AI Agent Advisor benefits

AI Agent Advisor provides the following benefits.

<table id="table_u3s_hpz_q3c"><thead><tr><th>

Benefit

</th><th>

Feature

</th><th>

User

</th></tr></thead><tbody><tr><td>

Quickly discover automation opportunities for your instance. AI Agent Advisor analyzes actual instance data to identify and propose AI automations that provide the greatest efficiency gains.

</td><td>

[Automation discovery with AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.md)

</td><td>

AI administrator

</td></tr><tr><td>

Matches identified automation opportunities to existing AI agents on the platform and supports automated creation and deployment of new agents, shortening the path from insight to action.

</td><td>

[AI agent matching and automated deployment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-implement-automation-opportunity.md)

</td><td>

AI administrator

 AI developer

</td></tr></tbody>
</table>## What to explore next

To learn more about configuring and using AI Agent Advisor, see:

-   [Configuring AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configuring-ai-agent-advisor.md)
-   [Using AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/using-ai-agent-advisor.md)
-   [AI Agent Advisor reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-agent-advisor-reference.md)

