---
title: Activate a USEM AI agent
description: Activate the AI agents included with Unified Security Exposure Management application you downloaded to enable automated vulnerability analysis and remediation workflows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/activate-ai-agent.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Activating AI skills, AI agents, and using agentic workflows for USEM, Implement, Unified Security Exposure Management, Security Operations]
---

# Activate a USEM AI agent

Activate the AI agents included with Unified Security Exposure Management application you downloaded to enable automated vulnerability analysis and remediation workflows.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/define-sec-controls-aw.md).

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The ServiceNow Otto® panel must be activated. See [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md) for more information.

Role required: aia-admin

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic solutions** &gt; **AI agents**.

2.  Locate the following agents and select the **link** to open the agent setup page.

    **Note:** You can set the filtering to look for the agent names to help you find agents.

    You can only see the agents you're entitled to from the following list.

    -   Data analysis agent - This agent is required for the Security Exposure 360 agentic workflow.
    -   VR Data retrieval agent - You activate this agent if you want to use the Vulnerability exposure analysis agentic workflow.
    -   Vulnerability exposure analysis AI agent - You activate this agent if you want to use the Vulnerability exposure analysis agentic workflow.
    -   Remediation compliance analysis AI Agent - You activate this agent if you want to use the Remediation compliance agentic workflow.
    -   Review AI validation findings and their guardrails - This agent is used for AI Security Exposure Management. You must install the AI Security Exposure Management \[sn\_sec\_ai\] and ServiceNow Otto for Unified Security Exposure Management \[sn\_vul\_ai\] applications to see this AI agent. See [Using the AI guardrails helper skill and agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/ai-security-exposure-skill-agent.md) for more information.
    See [Unified Security Exposure Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/usem-ai-agents-overview.md) for more information about AI agents and workflows for USEM.

3.  Select **Activate**.


## What to do next

Verify your [agentic workflows are activated](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-vr-acticvate-agentic-workflow.md).

