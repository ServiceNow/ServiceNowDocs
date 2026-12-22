---
title: Agentic AI in the Virtual Agent application
description: Use AI agents in Virtual Agent to autonomously resolve tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/itsm-va-ai-agents.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Now Assist, Agentic AI, generative AI, Gen AI]
breadcrumb: [Use agentic AI in IT Service Management, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Agentic AI in the Virtual Agent application

Use AI agents in Virtual Agent to autonomously resolve tasks.

## Platform Requester AI agents

View tickets and make updates to them from ServiceNow Otto for Virtual Agent, the ServiceNow Otto panel, or Microsoft Teams using the Request Status AI agent. For more information, see [Using the request status AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/plat-request-status-agent-ai-agent.md).

## ITSM AI agents used in Virtual agent

The **DEMO Password reset agent** is a demo AI agent that provides requesters with password reset instructions for the account that they need help with. The agent guides the users with these instructions from KB articles in their self-service portal. When you install the ServiceNow Otto for IT Service Management plugin \(sn\_itsm\_gen\_ai\) along with the demo data, you can use the **DEMO Password reset agent** to provide you with password reset instructions.

**Note:** The agent is shipped inactive by default.

To activate, in the **Select channels and status** screen:

-   Enable the **Allow** button in the **Engage via Virtual Agent assistants** section.
-   In the **Chat assistants** field, select **ServiceNow Otto in Virtual Agent \(default\)** to use the AI agent from the Virtual Agent.
-   In the **Activation status** section, enable the **This AI agent is active** button.

\[Omitted image "now-assist-demo-password-reset-agent1.png"\] Alt text: Demo password reset agent- enable Engage via Virtual Agent assistants\[Omitted image "now-assist-demo-password-reset-agent2.png"\] Alt text: Demo password reset agent- enable the agent

The DEMO Password reset agent uses the ESC Portal Default Search Profile. \[Omitted image "itsm-demo-pw-reset-agent-search-profile.png"\] Alt text: ESC Portal Default Search Profile

