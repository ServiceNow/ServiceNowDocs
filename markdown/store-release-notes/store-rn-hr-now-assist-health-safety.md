---
title: ServiceNow Otto for Health and Safety release notes
description: Version history for the ServiceNow Otto for Health and Safety application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-hr-now-assist-health-safety.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - HR Service Delivery version history release notes, ServiceNow Store - Employee Service Management version history release notes, ServiceNow Store version history release notes]
---

# ServiceNow Otto for Health and Safety release notes

Version history for the ServiceNow Otto for Health and Safety application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.7.0 - December 2026**
    -   Changed:
        -   Dependency switch
            -   ServiceNow Otto for Health and Safety now depends on Health and Safety Core instead of the Health and Safety Incident Management application. For example, customers without Incident Management can now use the Action Planner on meetings and actions.
            -   The incident summarization and pattern skills, along with their related prompts, access controls, AI Search data source, and demo patterns, now install only with Health and Safety Incident Management.
        -   Skills are default-OFF
            -   AI skills are now off by default: Health and Safety AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) are now OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. This applies to the Health and Safety skills for incident summarization, action planner, pattern summarization, pattern recommendations, and list pattern summarization.
            -   How to turn them on: To turn on generative AI skills, use AI Admin Hub &gt; AI Skills &gt; Activate Skill. To turn on AI agents, agentic workflows, or AI specialists, use AI Agent Studio.
-   **Version 1.6.2 - October 2026**

    New: Mixed AI-Native SKU entitlement support for Health and Safety AI features. Accounts holding both a legacy Pro Plus SKU and an AI-Native Health and Safety SKU can access all Health and Safety AI skills, including incident summarization and pattern recommendations. The entitlement check recognizes AI-Native subscriptions and grants access accordingly.

-   **Version 1.5.1 - August 2026**
    -   New: Unified AI branding across Health and Safety interfaces. All customer-facing references to "Now Assist," "Moveworks," and "AI Experience" have been replaced with "ServiceNow Otto" in Health and Safety. Design review has confirmed consistency across UI elements, tooltips, images, and documentation.
    -   Changed: GenAI capabilities now default to third-party model providers. Four Health and Safety GenAI features have updated their default model provider from Now LLM to the best-performing third-party provider \(Azure OpenAI, Google Gemini, or AWS Claude\) per capability. No Now LLM defaults remain in GenAI workflows.
-   **Version 1.4.1 - June 2026**

    New: Contextual Action Planner sidebar in the Health and Safety Workspace: Create actions manually or from AI suggestions, and review them in context across incidents, observations, investigations, cases, audits, work permits, risk assessments, meetings, etc.

-   **Version 1.3.2 - May 2026**

    Fixed: Updated orders for new third party models for incident summarization

-   **Version 1.3.1 - April 2026**

    Changed: Subscription entries for compatibility with AI-native SKU versions

-   **Version 1.3.0 - March 2026**
    -   New:
        -   Introduced AI gradient styling updates for the incident summarization experience, aligning the Now Assist UI with updated design standards across the Health &amp; Safety workspace.
        -   Applied the AI gradient visual treatment to the incident summarization Gen AI skill output panel, improving visual consistency and branding alignment.
        -   Delivered an AI-powered Health &amp; Safety Incident Pattern Analysis capability that automatically identifies recurring incident patterns across multiple dimensions \(location, time, people, assets, injuries, and categories\). The feature surfaces pattern clusters with confidence-scored tiers \(Exploratory, Moderate, Strong\), provides natural-language summaries via Now Assist, recommends preventive action plans, and enforces role-based Access Control \(RBAC\) to mask sensitive incidents for unauthorized users.
        -   Added a Gen AI-powered Pattern Analysis dashboard to the Health &amp; Safety Workspace, enabling safety investigators to visualize and interact with detected incident patterns and AI-generated summaries directly within their workspace.
    -   Fixed: Fixed an issue where AI security ACL rules were incorrectly triggering role masking warnings for users.
-   **Version 1.2.0 - January 2026**
    -   New: Improved summarization role security
    -   Fixed: Added missing mapping record to allow full 3P model support
-   **Version 1.1.2 - October 2025**

    Fixed: Issue with prompt title for summarization.

-   **Version 1.1.1 - October 2025**

    Fixed: Issue with summarization prompt title.

-   **Version 1.1.0 - September 2025**

    Fixed: Improved security of AI agent flows and ACLs.

-   **Version 1.0.2 - August 2025**

    Changed: True up to Zurich.

-   **Version 1.0.3 - June 2025**

    Xanadu Patch 9 and Now Assist for Platform 6.3.0 support.

-   **Version 1.0.1 - May 2025**
    -   New:
        -   Updated to be provided with AI Agents for Health and Safety application.
        -   Verified new LLMs provided by ServiceNow AI Platform work with existing skills.
-   **Version 1.0.0 - November 2024**

    Now Assist for Health and Safety enhances your ServiceNow Health and Safety Incident Management experience. It includes incident summarization which makes it easy to summarize the details of safety incidents. The summarization feature enhances the incident management experience by summarizing the incident record details, along with any root cause analyses and any corrective or preventive actions that were assigned when working on safety incidents in the Health and Safety Workspace.


