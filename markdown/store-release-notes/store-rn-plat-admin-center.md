---
title: Admin Center release notes
description: Version history for the Admin Center application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-plat-admin-center.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 5
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# Admin Center release notes

Version history for the Admin Center application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 6.5.4 - December 2026**
    -   New:
        -   Manage Platform navigation
            -   Renamed Admin to Manage Platform and split the navigation into two sections: Product Setup and Apps &amp; Tools.
            -   Added Overview so users can always get back to Admin Home.
            -   Added a bookmarkable All products page that stays in the navigation no matter how many products a customer owns.
            -   Product Hubs appear under Product Setup in alphabetical order. The teams that own Apps &amp; Tools entries control the order of their entries.
        -   Setup Agent and Setup Hub
            -   Replaced the Otto for Setup banner with a section that explains what customers get when they install. AI customers see Setup Agent \(Otto\), and non-AI customers see Setup Hub.
            -   Setup Agent opens App Manager in a new window for installation. When users return to Admin Home, the card shows install progress.
            -   Setup Hub installs directly from Admin Home using the install API.
        -   Turn on Otto/Enable AI Assistant Banner
            -   When Otto is off and the user has the required permissions, a banner prompts them to turn on the panel before they reach the configuration state.
            -   Added a banner that prompts users to turn on Otto before they reach the configuration state. It appears only when Otto is off and the user has the required permissions.
                -   The banner reads "Otto can help you set up and configure your products," with a short explanation that Otto is an AI assistant that can answer questions and guide users through setup step by step.
                -   A Learn more link gives more detail about Otto.
                -   A Turn on Otto button turns on the panel.
                -   Users can dismiss the banner with the close \(X\) icon.
        -   Product cards
            -   Product cards now have a separate title link and action button.
            -   The title link always opens the Product Hub overview, whatever state the product is in.
            -   For most products, the action button shows Manage when the product is ready to install or needs attention.
            -   When the product is ready to configure, the button shows Configure and takes users directly to Configuration Console in the same window.
        -   Impact
            -   For customers entitled to Impact, the Impact card is pinned at the top, followed by the other product cards in alphabetical order.
            -   Before installation, the Impact card shows an Install button and a Start here pill to guide users to it.
            -   Once Impact is ready to configure, the button changes to Configure and the Start here pill goes away.
-   **Version 6.4.5 - November 2026**
    -   New: Fluent conversion: Admin Center metadata is now converted to Fluent \(ServiceNow SDK\) and ships from a dedicated Fluent-only release branch.
    -   Changed: Version bump: Admin Center is updated to version 6.4.0 for the November 19 release.
-   **Version 6.3.0 - October 2026**

    Changed: Dependency update: Upgraded

-   **Version 6.2.1 - August 2026**

    Changed: The update is intended for internal use only and are not customer-facing.

-   **Version 6.1.3 - July 2026**
    -   New: PoCs to explore LitJS and AIUX \(Horizon 2.0\) for Admin Home redesign/uplifts
    -   Fixed: GA defect fixes
-   **Version 6.1.1 - June 2026**
    -   Minor UX enhancements
    -   Pre-installed applications — In sub-prod, customers will see the non-AI version of Implementation Agent installed before first login
    -   Banner — Clear and dismissible banner indicating app pre-install
    -   Product cards — Clickable product name cards
-   **Version 6.0.3 - May 2026**
    -   Data cleanliness
    -   Localisation fixes
    -   Stability fixes
    -   Minor UX enhancements
-   **Version 6.0.0 - April 2026**
    -   "Manage Your Products"
        -   We've introduced a new "Manage Your Products" section on Admin Center and Admin Home to simplify onboarding and provide a centralized, guided entry point for ServiceNow administrators that surfaces entitled products, entry into product hubs and installation actions, and implementation guidance in a single, unified experience. It replaces fragmented starting points across the platform by providing admins with clear “where do I start” context, enabling them to discover, install, and configure products through a consistent workflow. Admin Home serves as the foundation for product onboarding, autoinstallation, and post-install configuration via Product Hubs, reducing complexity and accelerating time to value for customers.
    -   What's New:
        -   Four product tiles are now available:
            -   AI-Native IT Svc Desk \(fka CoreIT\)
            -   Core Business Suite Foundation
            -   IT Operations Management
            -   Now Assist Admin
        -   Each tile includes a "View product overview" button to start the implementation journey from Product Hubs.
    -   Granular Admin Role:
        -   What's New:
            -   Introduced a granular Admin Center admin role to allow controlled access to Admin Center capabilities without granting full system admin privileges
    -   Changed: Enhanced administrative governance by enabling role‑based delegation specific to Admin Center functionality
    -   Admin Center &amp; Access Experience:
        -   The Admin Center granular role allows organizations to safely extend administrative responsibilities for platform setup, adoption guidance, and configuration workflows—without increasing security risk.
        -   This capability supports large enterprises and regulated environments by aligning administrative access with least‑privilege principles, while preserving a consistent and intuitive Admin Center experience.
-   **Version 4.2.7 - December 2025**

    Bug fixes: Fixed label name on Shared admin dashboard.

-   **Version 4.2.6 - July 2025**

    This patch release has a fix to a bug related to i18n

-   **Version 4.2.5 - June 2025**

    This version has compatibility to coral theme.

-   **Version 4.2.3 - May 2025**

    Includes few bug fixes and minor change to upgrade card on home page.

-   **Version 2.1.2 - February 2025**

    This version contains backport fix for following bug: Nothing happens after clicking on a record in 'All Active Tasks' widget in the 'Shared admin dashboard'.

-   **Version 4.1.0 - November 2024**

    Minor changes to menu items.

-   **Version 2.1.1 - June 2024**

    Minor bug fixes.

-   **Version 2.0.7 - February 2024**

    Fixed: Minor bug fixes and improvements.

-   **Version 2.0.4 - December 2023**

    A broken link is fixed.

-   **Version 1.2.3 - May 2023**
    -   New:
        -   Embedded PA Dashboard for Admin users on Admin Home
        -   Surfaced critical instance information on Admin Home
        -   Ability to provide feedback on the Admin Home
-   **Version 1.1.4 - December 2022**

    Fixed video content duplication on Application Details pages.

-   **Version 1.1.3 - November 2022**

    Fixed: Minor fixes for broken links and supported version content.

-   **Version 1.1.2 - August 2022**
    -   The ServiceNow Admin Center is a new application in the Tokyo release. This inaugural release features Adoption Blueprints, which provide a centralized view of applications included in your license and how you can use them to achieve measurable IT business outcomes.
    -   Admin Center will continue to evolve to become a centralized place to manage all your strategic and tactical administrative work on the platform. Stay tuned for updates!

