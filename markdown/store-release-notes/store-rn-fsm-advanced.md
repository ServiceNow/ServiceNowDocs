---
title: FSM - Advanced release notes
description: Version history for the ServiceNow FSM - Advanced application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-advanced.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 5
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# FSM - Advanced release notes

Version history for the ServiceNow® FSM - Advanced application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.3.0 - December 2026**
    -   New:
        -   FSM AI assets now ship switched off \(default-off\). From this release, every out-of-the-box FSM AI agent, agentic workflow and skill is inactive when installed, including its chat discovery, and customers opt in. On a fresh install, the Parts Audit and Create work order AI agents, the Validate parts and Create a work order agentic workflows, and the asset matching skills are off. The KB generation, Work Order Task Summarization and Sidebar summarization skills continue to ship inactive.
        -   Opt in through the standard admin path. Activate skills in AI Admin Hub &gt; AI Skills &gt; Activate Skill. Activate agents and workflows in AI Agent Studio by turning on their triggers and channels; activating an agent or workflow also switches on its chat entry in ServiceNow Otto.
        -   Upgrades keep your current settings. Upgrading does not switch off agents, workflows or skills that are already on; the on/off state you chose is preserved. The on/off records for the FSM AI agents and workflows are no longer locked, so admins can switch them.
        -   Create work order and Validate parts are visible and discoverable in ServiceNow Otto Virtual Agent for FSM \(mobile\), and opted-in summarization is offered in FSM Virtual Agent discovery and preferred for direct summarization requests.
    -   Changed:
        -   Minimum supported platform versions are now Australia Patch 10 and Brazil Patch 4.
        -   KB generation is no longer gated behind the FSM - Advanced subscription.
        -   FSM - Foundation and FSM - Advanced can be installed directly by entitled customers, instead of failing with "This app can only be installed as a dependency".
        -   Work order task summaries use a work order task prompt for every task state, including Cancelled, On Hold and custom states, and closed-task summaries reflect the task's final state.
    -   Fixed:
        -   Work order task summaries no longer state that information was sent by email.
        -   Work order task summaries include Smart Assessment Number, Checkbox, Reference and Attachment answers.
        -   Localized work order task summary headings are shown in the user's language again.
        -   If closure notes generation fails in the Close Complete or Close Incomplete dialogs, an error is shown and the notes can be entered manually.
        -   Field service agents \(wm\_agent\) can use Create work order in ServiceNow Otto without the "You don't have the required access to complete this request" error.
    -   Removed:
        -   The FSM - Advanced asset subscription for KB generation has been removed.
        -   Agent team members left behind from early versions of Create a work order are removed on upgrade.
-   **Version 2.2.1 - November 2026**
    -   New:
        -   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
        -   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.
    -   Changed:
        -   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
        -   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.
    -   Removed:
        -   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
        -   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.
-   **Version 2.1.2 - September 2026**

    Fixed Fluent conversion issues

-   **Version 2.0.9 - August 2026**
    -   New: Fluent based development support added.
    -   Changed: ServiceNow Otto is the new Al experience brand. This change is reflected in the name of ServiceNow products, including Field Service Management. Your product entitlements remain unchanged. Check your entitlements to determine your access to specific features.
-   **Version 2.0.1 - June 2026**
    -   New:
        -   AI-powered mobile form auto-fill for field technicians.
            -   Field technicians can use mobile camera to capture images and auto-populate form fields via AI image recognition, supporting smart assessments, input forms, and scripted questionnaires.
        -   Consistent AI visual indicators across applications.
            -   AI features now display unified gradient styles and subtle animations to indicate activity in Workspace, UI16, and mobile experiences, meeting accessibility standards.
        -   Parts Debrief automation in NAP and NAVA.
            -   Agents can automate parts debrief workflows, handling empty work notes, invalid part usage, quantity normalization, and error scenarios.
        -   Expanded AI summarization and knowledge workflows.
            -   Users can trigger work order/sidebar chat summarization and knowledge article generation across platforms with role-based workflows and answer validation.
        -   Create work order agent with enhanced persona coverage.
            -   System supports creating work orders from text/images in NAP/NAVA with persona validation, blocking invalid content.
        -   FSM AI Mandate features available on mobile and workspace.
            -   FSM AI capabilities \(IT automation, NAVA integration, smart assessments\) are now mobile/workspace accessible with role-based access.
        -   Telemetry for AI feature usage.
            -   Admins can track AI lens feature usage for FSM use cases.
        -   Skill refinement for FSM digital agents.
            -   FSM agents enhanced for improved automation and workflow handling.
    -   Changed:
        -   Broadened test and validation coverage for FSM AI use cases.
            -   Testing expanded across mobile/agent/NextWave experiences to certify features.
        -   Enhanced automation for AI SKU and agent studio test cases.
            -   Remaining automation scenarios completed with monitoring on latest NAP version.
        -   Improved parts debrief workflow handling.
            -   Better management of edge cases like unrecognized assets and invalid task states.
        -   Refined questionnaire answer validation in summarization workflows.
            -   Validation improved across NAP/NAVA/UI16/Workspace for task summarization.
        -   Performance testing for Q1 deliveries.
            -   Testing conducted to ensure system stability and responsiveness.
-   **Version 1.0.0 - April 2026**
    -   FSM - Advanced activates enhanced AI capabilities for customers on the Advanced product tier subscription. It builds on FSM - Foundation and works alongside ServiceNow Otto for Field Service Management \(FSM\) to deliver a broader set of AI skills and agentic workflows for field service teams.
    -   This tier includes Work Order Task Summarization, Knowledge Article Generation to automatically draft KB articles from completed work orders, and Sidebar Chat Summarization for contextual AI assistance during dispatcher conversations. It also includes two AI agents: the Create Work Order Agent, which handles work order creation from text and images, and the Parts Manager AI Agent, which detects part usage within work notes and updates the status of all used, removed, or unused parts automatically.

**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

