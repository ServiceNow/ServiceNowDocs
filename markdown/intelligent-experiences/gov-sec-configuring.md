---
title: Configuring security metrics
description: Plan and configure your implementation of security metrics. You can configure metrics to measure the integrity of your data model and monitor potential threats in large language model \(LLM\) input and output. You can also customize the AI asset security score and see the status of the Security Analyzer agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/gov-sec-configuring.html
release: australia
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, configure]
breadcrumb: [Managing AI asset security, Govern AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Configuring security metrics

Plan and configure your implementation of security metrics. You can configure metrics to measure the integrity of your data model and monitor potential threats in large language model \(LLM\) input and output. You can also customize the AI asset security score and see the status of the Security Analyzer agent.

-   **[Configure overview security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-overview.md)**  
If you have external AI agent data you want reflected in the Privileged AI agents metric in Super Intelligence Control Tower, set up a Traceloop connection to the external AI server and perform other setup to make sure agent data appears in the metric. Or, set up a static connection for Amazon Web Services \(AWS\) or Azure.
-   **[Configure Veza access intelligence in the agent map](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-veza-access-intelligence.md)**  
Integrate Veza with ServiceNow using OAuth 2.0 to display agent risk scores and severity levels in the agent map in Super Intelligence Control Tower. Complete this configuration for each AI agent platform that has AI assets you want to monitor.
-   **[Activate design-time security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-design-time.md)**  
Set up AI Service Graph Connectors for the AI security tools you currently use to import AI model vulnerability and AI validation \(automated red teaming\) data and show it in design-time metrics in Super Intelligence Control Tower. To see additional metrics, including details for each metric, activate the AI Security Exposure Management plugin \(com.sn\_sec\_ai\).
-   **[Configure runtime security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-pi-sensitive-metrics.md)**  
Set up a Traceloop connection and API key for prompt injection, offensive content, sensitive data input, and sensitive data anonymized trace data from external AI servers in Super Intelligence Control Tower. Review data privacy settings to see which patterns detect sensitive data in LLM input and output.
-   **[Configure post-runtime security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-event-metrics.md)**  
Customize security and content moderation policies, sampling rate, skill call usage limit, LLMs, and related metrics in Super Intelligence Control Tower.
-   **[Configure the AI asset security score](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-score.md)**  
Customize the AI asset security score in Super Intelligence Control Tower to align with your enterprise's security practices. You can omit large language model \(LLM\) guardrail categories from the score or change the weights of categories.
-   **[Configure AI agent containment using kill switch protocol manually](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-ai-agent-containment.md)**  
Connect identity providers and AI agent platforms to ServiceNow to let you contain and enforce guardrails for AI assets at runtime using kill switch protocol in Super Intelligence Control Tower.
-   **[Update system property to limit records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-system-property.md)**  
Update the sn\_ai\_security.analyzer\_max\_record\_age\_hours system property to limit the age \(in hours\) of AI asset invocation records evaluated for AI asset security metrics.
-   **[Turn on the Security Analyzer agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-security-analyzer-agent.md)**  
Turn on the Control Tower Security Analyzer agent to enable automated analysis of AI asset security events, add those events to **Your top recommendations** or **Security events detected**, and generate security tasks in Super Intelligence Control Tower.

**Parent Topic:**[Managing AI asset security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-landing.md)

