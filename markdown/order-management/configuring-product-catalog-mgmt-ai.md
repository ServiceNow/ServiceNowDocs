---
title: Configuring ServiceNow Otto for Product Catalog Management
description: ServiceNow Otto for Product Catalog Management adds the product offering agent, which helps catalog managers create, update, copy, version, and publish product offerings by using natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configuring-product-catalog-mgmt-ai.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [configure, product offering agent]
breadcrumb: [Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring ServiceNow Otto for Product Catalog Management

ServiceNow Otto for Product Catalog Management adds the product offering agent, which helps catalog managers create, update, copy, version, and publish product offerings by using natural language.

## Configuration overview

1.  Install the ServiceNow Otto for Product Catalog Management \(sn\_prd\_pm\_ai\) application from AI Admin Hub. For more information, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).
2.  Install the following applications on your ServiceNow instance if you haven't installed them already:
    -   Product Catalog Management Core \(sn\_prd\_pm\) version 21.0.0 or higher
    -   Generative AI Controller \(sn\_generative\_ai\) version 15.0.0 or higher
    -   ServiceNow Otto for Platform \(sn\_genai\_platform\) version 11.2.0 or higher
    -   CPQ Integration \(sn\_cpq\_intg\). This is necessary only for synchronizing product offering configuration to ServiceNow CPQ.
3.  Activate the following AI assets from the AI Agent Studio:

    -   Product Catalog Management agentic workflow
    -   Product offering AI agent
    -   CPQ advanced field configurator AI agent
    -   CPQ advanced rules configurator AI agent
    For more information, see [Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-aia-new.md).

    **Note:** If you're creating configurable product offerings, you must have installed and configured ServiceNow CPQ. For more information, see [Setting up ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-cpq-integrator.md).

4.  [Set up the CPQ Admin MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-cpq-admin-mcp-server.md)

    Connect the ServiceNow instance to your ServiceNow CPQ admin tenant, enabling the CPQ AI agents to add fields and configuration rules to configurable offerings in ServiceNow CPQ and deploy the configuration.

    The product offering AI agent and Product Catalog Management agentic workflow function independently of the CPQ Admin MCP server, allowing users to create offerings and sync their configuration.


The AI agent runs as the signed-in user, so the access rules for that user still apply.

**Related topics**  


[Create a product offering using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offering-product-catalog-agent.md)

[Manage product offerings using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publish-offering-product-catalog-agent.md)

[Create and deploy configuration rules conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-rule-product-catalog-agent.md)

[Create and deploy configuration fields conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-field-product-catalog-agent.md)

