---
title: AI Discovery release notes
description: Version history for the ServiceNow AI Discovery application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-ai-discovery.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# AI Discovery release notes

Version history for the ServiceNow® AI Discovery application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.12.4 - December 2026**
    -   New and improved
        -   Private Stack Pro support: AI Discovery now supports Private Stack Pro.
        -   Connector rate limiting: Configurable calls-per-minute and a sliding-window strategy, so discovery calls are throttled more predictably.
    -   Fixes: Rate-limiter rows are no longer deleted during an active discovery, so throttling stays accurate on long runs.
-   **Version 2.11.2 - November 2026**
    1.  Trace Collector can now discover Tools from incoming traces
    2.  Bugs fixed in this release:
        1.  Agentic Client is now supported by AiDiscoveryAssetManager
        2.  Staging domain resolution will now correctly fall back to the session domain when no source group is set, instead of failing when the session domain is global or null
-   **Version 2.10.3 - October 2026**
    1.  Trace Collector can now discover Tools from incoming traces
    2.  Bugs fixed in this release:
        1.  Agentic Client is now supported by AiDiscoveryAssetManager
        2.  Staging domain resolution will now correctly fall back to the session domain when no source group is set, instead of failing when the session domain is global or null
-   **Version 2.9.8 - September 2026 \(Brazil\)**

    Please see release notes for AI Control Tower for Enterprise Foundations

-   **Version 2.9.7 - September 2026 \(Australia\)**
    -   New:
        -   Support for -
            -   Domain Separation support for AI discovery and the connectors
            -   Error Handling
-   **Version 2.9.4 - August 2026**

    New: A new configuration item, "Configure external connectors," is available under "AI asset inventory › Discover external AI assets". Admins can connect hyperscaler platforms to enable discovery of external AI assets. The configuration experience is self-contained and handles loading, success, and error states.

-   **Version 2.8.1 - July 2026**

    New: Connectors to discover assets from OpenAI and Moveworks

-   **Version 2.7.0 - June 2026**
    -   New integrations released:
        -   Enables discovery of AI assets via integrations with: AWS Bedrock, SageMaker, Agent Core, Azure Foundry, Copilot Studio, GCP Vertex AI, Salesforce, n8n, Databricks, Snowflake, Hugging Face, LangGraph
        -   Uses Service Graph Connectors framework for scalable integrations
-   **Version 2.6.0 - May 2026**
    -   Enterprise AI discovery systematically identifies, catalogs\(meta-data\) AI agent related assets like models, tools and prompts across an organization’s AI landscape.
    -   Enterprises are increasingly adopting AIsolutions across various platforms, includingAWS Bedrock, Google Cloud Platform \(GCP\),and Microsoft Azure and other SaaSplatforms like Databricks, Salesforce etc. ​AI assets are scattered across multiple hyper scalers, leading to a lack of centralized visibility and control.
    -   The administrator can configure discovery integrations with hyper scaler and SaaSenvironments to offer a unified overview of enterprise AI assets and their connections. This enables the AI steward to monitor AI systems such as AIAgents being created and deployed within the enterprise ecosystem, as well as track associated assets such as models, prompts, and tool details.​

**Parent Topic:**[ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-platcap-rn-other-landing.md)

