---
title: Configure security event severity and insights
description: You can choose how security event severity and insights that appear in Your top recommendations, Security events detected, and Post-runtime metrics in Super Intelligence Control Tower are determined. Determine them with rule criteria you specify, or with the Control Tower Security Analyzer AI agent.If you've configured LLM-based event evaluation, Post-runtime probabilistic metrics require that the Control Tower Security Analyzer agent is turned on. Both the AI agent and probabilistic metrics are turned off by default, and the sampling rate for the metrics is set to 1%. Turn them on to get additional monitoring and analysis of your AI systems in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-sec-configure-security-analyzer-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Managing AI asset security, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
---

# Configure security event severity and insights

You can choose how security event severity and insights that appear in **Your top recommendations**, **Security events detected**, and **Post-runtime** metrics in Super Intelligence Control Tower are determined. Determine them with rule criteria you specify, or with the Control Tower Security Analyzer AI agent.

## Before you begin

Role required: sn\_ai\_governance\_ai\_steward

## About this task

Rule-based event evaluation considers past events across 1 hour, 24 hours, and 7 days with thresholds that you assign for each severity level.

LLM-based event evaluation uses the Control Tower Security Analyzer agent to analyze AI asset security events automatically. After analysis, it adds those events to **Your top recommendations** or **Security events detected** and generates security tasks in Control Tower.

The Control Tower Security Analyzer agent is turned off by default, so that no AI usage is consumed until you choose to turn it on. When the agent is turned on, it analyzes security events using historical trends and intents. For more information about the agent, see [Control Tower security analyzer AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/plat-ai-aict-security-analyzer-agent-ai-agent.md).

**Note:** When you turn on the agent, any post-runtime settings that are enabled \(except for Sensitive Information Disclosure and Improper Input and Output Handling\) increase monitoring for threats and may increase token consumption.

## Procedure

1.  In Control Tower, navigate to **Settings** &gt; **Rules and templates** &gt; **Security**.

2.  Select the **Overview** sub-tab.

3.  Under Security insights, select one of the following.

    -   **Rule-based event evaluation** - For each severity level, specify the minimum number of events required to assign that severity level to the event. Each time window value must be greater than or equal to the prior time window. For example, if Last 1 hour is 20, then Last 24 hours must be 20 or greater.
    -   **LLM-based event evaluation** - Activate the Control Tower Security Analyzer agent. For details, see the next step.
4.  If you selected **LLM-based event evaluation**, turn on the AI agent as follows.

    -   If you aren't on a domain-separated instance, the agent is turned on automatically.
    -   If you're on a domain-separated instance, select **AI Agent Studio**. In AI Agent Studio, turn on the Control Tower Security Analyzer agent. For more information, see [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).
5.  Save your settings.


**Parent Topic:**[Configuring security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configuring.md)

## Control Tower Security Analyzer agent and post-runtime settings

If you've configured LLM-based event evaluation,Post-runtime probabilistic metrics require that the Control Tower Security Analyzer agent is turned on. Both the AI agent and probabilistic metrics are turned off by default, and the sampling rate for the metrics is set to 1%. Turn them on to get additional monitoring and analysis of your AI systems in Super Intelligence Control Tower.

### Metrics turned off by default

The following metrics are turned off by default so that no AI usage is consumed until you choose to turn them on. For more information about configuring these metrics, see [Configure post-runtime security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md).

**Warning:** AI judge model classifications are probabilistic in nature and may be incomplete or incorrect. They don't constitute professional advice and shouldn't be relied on as the sole basis for assessing risk.

-   Agent goal deviation
-   Correctness detection
-   Data integrity incident detection
-   Excessive agency
-   System prompt leakage

