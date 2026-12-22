---
title: Core Business Suite release notes
description: The ServiceNow Core Business Suite application provides consolidated case and knowledge management functionalities across business units within one application. See the following sections for release notes by version.Core Business Suite AI skills, capabilities, agents, and workflows are no longer active by default. The AI assets must activated before users can use them.Use the simplified Knowledge module to create and manage Knowledge Base and Knowledge Base articles across departments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/cbs-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Product release notes]
---

# Core Business Suite release notes

The ServiceNow® Core Business Suite application provides consolidated case and knowledge management functionalities across business units within one application. See the following sections for release notes by version.

## About Core Business Suite

-   Lays the foundation to unify disjointed processes across business units.
-   Fulfills different business needs for different personas within a single product suite.
-   Provides simplified setup and conversational requester experience.

See [Core Business Suite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/cbs-landing.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Core Business Suite by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Upgrade information**
    -   The ServiceNow AI Platform now brings you a new AI experience with three licensing tiers available:

        -   Foundation: AI basics to deliver insights
        -   Advanced: AI to boost productivity across relevant use cases
        -   Prime: Act autonomously with all AI assets, and create your own
        For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-native-sku-overview.md).

    -   ServiceNow Otto introduced AI on the platform. As that experience has evolved, there's a new name for the experience. ServiceNow Otto® is the conversational AI platform integrated into ServiceNow workflows. It provides agentic capabilities, supports multimodal interactions across web, mobile, and messaging channels, and enables autonomous orchestration for cross-system workflows.

**Parent Topic:**[Product release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/new-features-changes.md)

## Brazil Patch 4

Core Business Suite AI skills, capabilities, agents, and workflows are no longer active by default. The AI assets must activated before users can use them.

### What's changed

-   **[Core Business Suite AI skills and agents are no longer active by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/now-assist-cbs.md)**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


## Brazil Patch 0

Use the simplified Knowledge module to create and manage Knowledge Base and Knowledge Base articles across departments.

### What's new

-   **[Knowledge Base in Core Business Suite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/kb-cbs.md)**

    Provide specific permissions for business unit admins to own and manage Knowledge Base and Knowledge Base articles in different departments within CBS.

    The functionality is available with Core Business Suite version 3.3.2 along with ServiceNow Otto® for Setup version 5.0.20.


### What's changed

-   **[Exploring employee support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/exploring-emp-home.md) [Exploring supplier support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/core-business-suite/exploring-supplr-home.md)**

    Provide CBS admins with ia\_admin and ia\_user roles to give them broader permissions and control. The roles aren't available for the CBS admin by default.


### Plugin information

-   **New plugins**

    Core Business Suite Foundation \(sn\_cbs\_foundation\): Base package with CBS support.

    Core Business Suite Advanced \(sn\_cbs\_advanced\): Mid-package with CBS support.

    Core Business Suite Prime \(sn\_cbs\_prime\): Top-tier package with CBS support.

-   **Plugins planned for deprecation**

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.


