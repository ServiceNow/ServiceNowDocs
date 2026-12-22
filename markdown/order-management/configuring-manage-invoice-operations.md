---
title: Configuring the Manage Invoice Operations application
description: Business-to-business \(B2B\) customers can submit invoice cases using ServiceNow Otto Virtual Agent from the Business Portal. Interaction channels include chat and voice options. Billing specialists and agents can use the invoice dispute assist agentic workflow from the CRM Workspace to resolve invoice cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configuring-manage-invoice-operations.html
release: brazil
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 1
breadcrumb: [Business Portal, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring the Manage Invoice Operations application

Business-to-business \(B2B\) customers can submit invoice cases using ServiceNow Otto Virtual Agent from the Business Portal. Interaction channels include chat and voice options. Billing specialists and agents can use the invoice dispute assist agentic workflow from the CRM Workspace to resolve invoice cases.

Before you can use the AI agents for managing order operations agent in the Business Portal:

1.  Install the ServiceNow Otto for Order Management plugin \(sn\_som\_gen\_ai\_om\). For more information on installing AI plugins, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).
2.  Activate the following agents and agentic workflow from AI Agent Studio:

    -   Invoice Dispute Voice Agent
    -   Invoice Dispute Intake Assistant
    -   Invoice Dispute Support Assistant
    -   Invoice Dispute Assist
    For more information, see [Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-aia-new.md).

3.  [Configure AI-assisted invoice dispute intake on the Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-manage-invoice-operations-ai-agent.md)
4.  [Configure the invoice quantity validation extension point](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-invoice-quantity-check-ep.md)
5.  [Configure the invoice dispute resolution extension point](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-invoice-case-resolution-ep.md)
6.  [Make the invoice dispute assist workflow available in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-invoice-dispute-assist-agentic-workflow.md)

Enable AI voice agent support on your phone channels by installing the ServiceNow Otto Voice \[sn\_voice\_aia\] plugin. For more information, see [Deploy AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/deploy-ai-agents-for-voice.md).

Configure Chat Summarization to enable the AI summarization and recommendation features in Active Chat. For more information, see [Configure chat summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-chat-summarization-in-now-assist_0.md).

