---
title: Setup Hub release notes
description: Version history for the ServiceNow Setup Hub application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-platcap-rn-setup-hub.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# Setup Hub release notes

Version history for the ServiceNow® Setup Hub application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 7.0.2 - December 2026**
    -   New:
        -   A new section on Admin Home replaces the Otto for Setup banner and explains what you get when you install.
        -   Entitled apps come pre-installed on newly provisioned sub-production instances for Impact, Vault, and ITSM.
        -   For customers with AI-based products:
            -   Otto can be enabled from a new banner on Admin Home.
            -   Conversational support installs the apps you're entitled to. Setup Agent opens App Manager in a new window for installation, and the product card shows install progress when you return to Admin Home.
            -   Conversational setup walks you through configuration step by step, based on what you describe. It explains each step and the roles it requires, and tells you what's required for steps that need AI.
            -   Each product console has a Platform module, with Enable AI settings grouped underneath it.
            -   Suite and AI apps can be installed directly from Product Hub, without going to App Manager.
    -   Changed:
        -   Setup experiences are now called Setup Agent \(AI\) and Setup Hub \(non-AI\).
        -   Suite apps install with the correct default version.
        -   On Admin Home, Product cards now have a separate title link and action button, and the title link always opens the Product Hub overview.
            -   For most products, the action button shows Manage when the product is ready to install or needs attention.
            -   When a product is ready to configure, Configure takes you straight to Configuration Console in the same window.
        -   For customers entitled to Impact:
            -   The Impact card is pinned at the top, followed by the other product cards in alphabetical order.
            -   Before you install, the Impact card shows an Install button and a Start here pill to guide you.
            -   Once Impact is ready to configure, the button changes to Configure and the Start here pill goes away.
-   **Version 4.2.2 - November 2026**
    -   New: Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.
    -   Fixed: Chat experience enhancements with Otto for Setup
-   **Version 4.1.1 - November 2026**

    No new features or updates were released in November.

-   **Version 4.0.4 - October 2026**
    -   Changed: Supported products \(October Release\)
        -   AI Native
            -   ITSM \(Foundation, Advanced, Prime\)
            -   CBS \(Foundation, Advanced, Prime\)
            -   ITOM \(Foundation, Advanced, Prime\)
            -   ESM \(Foundation\)
            -   Employee Slate
            -   AICT
            -   HAM \(Advanced, Prime\)
            -   CCM \(Advanced\)
            -   Sourcing &amp; Procurement \(Foundation, Prime\)
            -   HRSD \(Foundation, Advanced, Prime\)
            -   SPM \(Advanced, Prime\)
            -   OT \(Foundation, Advanced, Prime\)
            -   EAM \(Advanced\)
        -   Pro Plus
            -   ITSM \(Pro Plus\)
            -   HRSD \(Pro Plus\)
            -   ITOM \(Pro Plus\)
            -   SAM \(Pro Plus, Enterprise Plus\)
            -   HAM \(Pro Plus\)
            -   Sourcing &amp; Procurement \(Plus\)
            -   SPM \(Pro Plus\)
    -   Non-AI
        -   ITOM \(Standard, Enterprise, Professional\)
        -   SPM \(Standard, Professional\)
        -   Security Vault
        -   SAM \(Professional, Enterprise\)
        -   HAM \(Professional\)
        -   CCM \(Professional\)
        -   Sourcing &amp; Procurement \(Standard, Professional\)
        -   EAM \(Professional\)
        -   Impact
-   **Version 3.0.7 - September 2026**
    -   Changed:
        -   Layered intelligent Admin Home and navigation:Admin Home is rebuilt on the AINPX framework, introducing a layered intelligence model and a restructured navigation experience that organizes platform management around core administrative jobs.
        -   Planning agent — MVP:Initial release of the Planning agent MVP; Hierarchical Agent - content framework; Cecurity bug mitigation
        -   Seismic-to-Lit conversion utility for the AINPX Console shell:Tooling that converts existing Seismic-based Console components to Lit, enabling the Console to run inside the AINPX shell.
        -   IA BU Onboarding — automated agent and skill creation:SKU-aware generation of agents and skills for business unit onboarding, with built-in validation and a common runtime.
        -   IA BU Onboarding — DARE runtime migration:Migration of existing configuration agents to the DARE runtime, plus generation of ITSM, ESM, CBS, and ITOM skills on DARE.
    -   Fixed: Includes defect fixes across the onboarding toolchain.
-   **Version 2.0.4 - August 2026**
    -   Changed: The following updates are intended for internal use only and are not customer-facing.
        -   Product Hub redesign: UI refresh and modernization using the AIUX framework.
        -   Admin Home MVP redesign: Initial AIUX-based redesign and user experience refresh.
        -   Console POC: Internal adoption of Lit JS for the Console proof of concept.
        -   Otto rebranding: Internal branding updates across Console and HA experiences.
        -   Hierarchical Agents: Defects and improvements for the Q&amp;A Agent and IA Operational Data Agent.
        -   AI Powered BU Onboarding Tool \(Internal\): Enhancements including script include artifacts, deterministic validation, state persistence, Claude Code integration, and token and usage tracking.
    -   Note: These are internal-only features and should not be included in the Store release notes.
-   **Version 1.1.2 - July 2026**
    -   New:
        -   PoCs to explore LitJS and AIUX \(Horizon 2.0\) for Product Hub and Admin Home redesign/uplifts
        -   Continue defining and tracking the U2 metrics framework
        -   Explore Golden Config and App Manager Suite Installation APIs for installs
    -   Fixed: GA defect fixes
-   **Version 1.0.1 - June 2026**
    -   Now Assist for Setup provides a single, guided experience for installing, configuring, and deploying supported ServiceNow products. It replaces fragmented setup workflows with a structured flow that automates installation, applies best‑practice defaults, tracks progress, and packages changes for production deployment.
    -   The experience spans Admin Home, Product Hubs, and Configuration Console powered by Now Assist, reducing setup time and operational risk while improving consistency and auditability.

**Parent Topic:**[ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-platcap-rn-other-landing.md)

