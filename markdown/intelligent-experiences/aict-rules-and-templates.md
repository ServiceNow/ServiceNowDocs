---
title: Configuring rules and templates
description: Use rules and templates in Super Intelligence Control Tower to configure how AI assets are classified, evaluated, valued, and secured across your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-rules-and-templates.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Configuring rules and templates

Use rules and templates in Super Intelligence Control Tower to configure how AI assets are classified, evaluated, valued, and secured across your organization.

Rules and templates settings bring together the configuration that drives automated AI governance behavior on your instance.

## Rules and templates

-   **Automation rules**

    Define the conditions under which discovered AI assets are automatically marked as managed. Use built-in rules or create your own to reduce manual classification work and keep your inventory current. For more information, see [Managing AI assets in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-bulk-managing-assets.md).

-   **Evaluation**

    Configure evaluation scoring for ServiceNow and external AI systems. Select which metrics are scored on each evaluated session, and use metric templates to define how individual metric scores aggregate into quality and safety scores. For more information, see [Configuring monitoring and evaluations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configuring-aict-evaluations.md).

-   **Templates**

    Manage the value templates that define the productivity gain formula for AI assets. Configure default template rules that determine which template is applied to a new AI asset, and review the AI system mappings that show which template each asset is currently using. For more information, see [Value](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mv-value.md).

-   **AI skills**

    Enable the **AI-generated enrichment** toggle to run LLM-based enrichments with the AI Inventory Intelligence Agent. For more information, see [Enriching asset data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/inventory-intelligence-agent.md).

    Enable the **Intelligent Asset Deduplication** toggle to detect duplicate AI systems with LLM-powered detection. For more information, see [Duplicate AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-duplicates.md).

-   **Cost**

    Configure the AI cost settings used to calculate net AI returns and the cost dimension of value templates. For more information, see [Cost](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mc-cost.md).

-   **Security**

    Configure security rules and templates that control how Control Tower detects and responds to security threats across your AI assets. For more information, see [Configure post-runtime security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-sec-configure-event-metrics.md).


**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring.md)

