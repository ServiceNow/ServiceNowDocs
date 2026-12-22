---
title: Activate AI agents
description: Activate each AI agent that you want to make available for AI-driven supplier onboarding.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/activate-ai-agents.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Now Assist, generative AI, AI Agents, agentic AI, SLO AI Agent, SLO Agentic AI, AI Agent Studio]
breadcrumb: [AI driven supplier onboarding, Use, ServiceNow Otto for SLO, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Activate AI agents

Activate each AI agent that you want to make available for AI-driven supplier onboarding.

## Before you begin

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Role required: admin

## About this task

The AI driven supplier onboarding playbook requires four AI agents. If any of these agents isn't active, the **Onboarding on Hold: Agent Activation Needed** card opens. The playbook moves to the next step only after all the onboarding agents are active.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Overview**.

2.  Under AI agents, select and activate all the AI agents one by one to make them available in the ServiceNow Otto panel.

    -   Supplier data steward AI agent
    -   Supplier data validator AI agent
    -   Supplier approval AI agent
    -   Supplier document strategy generator AI agent
    For example, select the **Supplier data steward AI agent**.

3.  In the Describe and instruct page, select **Continue**.

    The Describe and instruct page is read-only.

4.  In the Add tools and information page, select **Continue**.

    The Add tools and information page is read-only.

5.  In the Describe and instruct page, select **Continue**.

    The Describe and instruct page is read-only.

6.  In the Define trigger page, select **Continue**.

    The Define trigger page is read-only.

7.  In the Define availability page, switch the **Display** toggle to the open position so that the AI agents are enabled in the ServiceNow Otto panel.

8.  To activate the agentic workflow, select **Save and test**.


## Result

After you activate the agents, you must also activate the agentic workflow separately.

## What to do next

If the supplier onboarding playbook is on hold because of the inactive AI agents, the user working on the case can select **Revalidate status** on the **Onboarding on Hold: Agent Activation Needed** card. The playbook restarts and continues with onboarding. For more information, see [AI driven supplier onboarding using ServiceNow Otto for SLO](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supplier-onboarding-agentic-workflow.md).

**Related topics**  


[AI driven supplier onboarding using ServiceNow Otto for SLO](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supplier-onboarding-agentic-workflow.md)

[Supplier document strategy generator AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supplier-document-strategy-generator-ai-agent.md)

