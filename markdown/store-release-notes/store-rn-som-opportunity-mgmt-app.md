---
title: Opportunity Management Application release notes
description: Version history for the Opportunity Management Application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-som-opportunity-mgmt-app.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 9
breadcrumb: [ServiceNow Store - Sales Customer Relationship Management version history release notes, ServiceNow Store version history release notes]
---

# Opportunity Management Application release notes

Version history for the Opportunity Management Application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 14.2.25 - December 2026**
    -   Fixed:
        -   Renewal lines are now removed from the opportunity when the related contract lines are disconnected
        -   Improved Lead to Opportunity conversion, including how line items are processed and overall conversion performance
        -   Guided Selling playbooks now load and stay visible on the Overview tab
        -   The Owner column now appears in the Opportunity list for the Sales Manager persona
        -   The option to create a new touchpoint is no longer offered on Closed Won opportunities
        -   Fixed an incorrect default currency being populated when pricing fails in the Logik configurator
        -   Sellers can now move an opportunity to Closed Lost from any stage without stage validations blocking the change
        -   Meeting start times in the Overview To-Dos now match the Meeting form and Meetings tab
        -   Create Quote is no longer available on closed opportunities
        -   Fixed inconsistent font styling in the error state of the Opportunity Summary Score and Insights card
        -   The Set Forecast Baseline activity in Guided Selling no longer blocks the playbook when Forecasting is disabled
        -   The Quotes list and count now refresh after a quote is created from the Opportunity Quotes tab
        -   Fixed issues with creating a new opportunity from the AE landing page
        -   Fixed the close icon being hidden behind the container in the Create New Opportunity modal
        -   "Summarize this opportunity" now returns a response consistent with the opportunity summary card
        -   Create Task on the Overview tab now opens an editable form
        -   Duplicate line items are no longer created on the opportunity during multiple repricing calls
        -   Line items now stay consistent between the opportunity and its quote
-   **Version 14.1.12 - October 2026 \(Australia\)**
    -   Fixed:
        -   Fixed Net New ACV not syncing correctly from Quote to Opportunity
        -   Meeting occurrences now correctly populate the associated record and table
        -   Corrected touchpoint state data for Opportunity summarization
        -   Fixed source tag information being truncated on the Opportunity summary card
        -   Resolved non-related team members and product offering families appearing on the Manage Allocations page
        -   Fixed a security issue where unauthorized users could access Quote numbers and versions through the Primary Quote reference qualifier
-   **Version 14.0.12 - October 2026 \(Zurich\)**
    -   Fixed:
        -   Fixed Net New ACV not syncing correctly from Quote to Opportunity
        -   Meeting occurrences now correctly populate the associated record and table
        -   Corrected touchpoint state data for Opportunity summarization
        -   Fixed source tag information being truncated on the Opportunity summary card
        -   Resolved non-related team members and product offering families appearing on the Manage Allocations page
        -   Fixed a security issue where unauthorized users could access Quote numbers and versions through the Primary Quote reference qualifier
-   **Version 14.1.0 - September 2026 \(Australia\)**
    -   New:
        -   Sales CRM Mobile experience for Opportunities :  includes opportunity list view, record view, opportunity line items, pipeline health, task management, meetings, quick access, and account record view
        -   Opportunity summarization for the mobile experience
    -   Changed:
        -   Allocation number field in Manage Allocations is now read-only to avoid confusion during split creation
        -   Primary quote field is now available as part of the core opportunity data model
        -   Internal platform upgrades to improve performance, stability, and readiness for upcoming features
    -   Fixed:
        -   Resolved "One or more property values are invalid" error when loading the Manage Allocations page
        -   Fixed allocation percentage validation incorrectly flagging totals that equal 100%
        -   Fixed issue where Opportunity Allocations \(Revenue and Overlay\) could not be set on the opportunity
        -   Net New ACV now syncs correctly from Quote to Opportunity
        -   Improved Quote-to-Opportunity sync logic and performance
        -   Resolved high response times on Economic Buyer and Champion save operations
        -   Fixed plugin dependency errors during application installation
-   **Version 14.0.0 - September 2026 \(Zurich\)**
    -   New:
        -   Sales CRM Mobile experience for Opportunities :  includes opportunity list view, record view, opportunity line items, pipeline health, task management, meetings, quick access, and account record view
        -   Opportunity summarization for the mobile experience
    -   Changed:
        -   Allocation number field in Manage Allocations is now read-only to avoid confusion during split creation
        -   Primary quote field is now available as part of the core opportunity data model
        -   Internal platform upgrades to improve performance, stability, and readiness for upcoming features
    -   Fixed:
        -   Resolved "One or more property values are invalid" error when loading the Manage Allocations page
        -   Fixed allocation percentage validation incorrectly flagging totals that equal 100%
        -   Fixed issue where Opportunity Allocations \(Revenue and Overlay\) could not be set on the opportunity
        -   Net New ACV now syncs correctly from Quote to Opportunity
        -   Improved Quote-to-Opportunity sync logic and performance
        -   Resolved high response times on Economic Buyer and Champion save operations
        -   Fixed plugin dependency errors during application installation
-   **Version 13.0.1 - August 2026 \(Zurich\)**
    -   New:
        -   Added support for Opportunity records in global search
        -   UI refinements on the Opportunity page — padding fixes and rebranding updates
        -   Quote tasks for primary quotes now appear in the To-Do section of the Opportunity Overview page
        -   Added configurable dependency between Won/Lost stage and Won/Lost reason fields, controlled via system properties
    -   Fixed:
        -   Resolved UX defects on the Opportunity Overview page and Guided Selling experience
        -   Fixed semantic search results for Opportunity records
        -   Corrected inconsistencies in Contract End Date and Term \(months\) calculations within Opportunity Management
        -   Price list on Opportunity now updates correctly when currency is changed
        -   Resolved intermittent "One or more property values are invalid" error in Manage Allocations when saving allocation splits
        -   Addressed performance issues on the Opportunity page
-   **Version 13.1.0 - August 2026 \(Australia\)**
    -   New:
        -   Added support for Opportunity records in global search
        -   UI refinements on the Opportunity page — padding fixes and rebranding updates
        -   Quote tasks for primary quotes now appear in the To-Do section of the Opportunity Overview page
        -   Added configurable dependency between Won/Lost stage and Won/Lost reason fields, controlled via system properties
    -   Fixed:
        -   Resolved UX defects on the Opportunity Overview page and Guided Selling experience
        -   Fixed semantic search results for Opportunity records
        -   Corrected inconsistencies in Contract End Date and Term \(months\) calculations within Opportunity Management
        -   Price list on Opportunity now updates correctly when currency is changed
        -   Resolved intermittent "One or more property values are invalid" error in Manage Allocations when saving allocation splits
        -   Addressed performance issues on the Opportunity page
-   **Version 12.1.0 - July 2026 \(Australia\)**

    New: Create a guided selling framework to enforce stage exit governance, and manage all deal-related actions from a uniﬁed opportunity workspace.

-   **Version 12.0.1 - July 2026 \(Zurich\)**

    New: Create a guided selling framework to enforce stage exit governance, and manage all deal-related actions from a uniﬁed opportunity workspace.

-   **Version 11.0.0 - June 2026 \(Zurich\)**
    -   New:
        -   A new landing page for sales rep that gives a dedicated starting point that surfaces pipeline health, priority deals, and key tasks — without navigating across multiple CRM modules.C
        -   Create touchpoints and schedule meetings directly from an opportunity record for a consolidated view of all customer interactions.
    -   Changed: This release includes fixes for known issues to improve stability and reliability. No new features or enhancements have been introduced.
-   **Version 11.1.0 - June 2026 \(Australia\)**

    Changed: This release includes fixes for known issues to improve stability and reliability. No new features or enhancements have been introduced.

-   **Version 10.0.7 - May 2026**

    Fixed: Minor enhancements and security fixes.

-   **Version 10.0.1 - April 2026**
    -   This release includes:
        -   Allocate opportunity revenue among multiple contributors by utilizing Opportunity Allocations. This method allows for precise attribution of sales contributions, ensures accurate incentive distribution, and enhances forecast reporting for collaborative sales teams. It promotes transparency and fairness in recognizing and compensating all team members.
        -   Record Direct or Indirect deal types on customer entities to align opportunities with defined routes to market.
-   **Version 9.0.0 - March 2026**
    -   This release includes:
        -   Support to effectively capture the primary reasons for winning or losing a given opportunity.
        -   Associate competitors with opportunity products and record contributing factors to report and analyze competitor trends, product‑level competitive pressure, and opportunity outcome patterns. Additionally,  track incumbent competitors and any new or emerging entrants in the market.
        -   Gain complete visibility into customer engagement by viewing a complete touchpoint timeline on Opportunity tasks so that teams have context at their fingertips.
-   **Version 8.0.2 - January 2026**

    Fixed: Resolved currency-related issues in Opportunity Pricing. Previously, the amount fields in opportunities displayed values in the default currency \(USD\) instead of reflecting the specific opportunity currency and the correct prices were not derived from the price list for the product offerings.

-   **Version 8.0.0 - December 2025**
    -   This release includes:
        -   Opportunity associated contact
        -   Clearly identify multiple stakeholders from the account,ensuring clear identification of all stakeholders and their respective roles.
        -   Opportunity team member
        -   Engage multiple team members with an opportunity to enable a structured collaboration, and grant access based on their roles.
        -   Delta pricing for opportunity
        -   Enhancements for enabling calculation of delta amount on opportunity and its lines, during contract line upsells and downsells.
-   **Version 6.1.0 - August 2025**

    New changes in this release: Performance improvements along with minor product improvements and security fixes.

-   **Version 6.0.1 - July 2025**

    As part of this release, we have provided support for new workspace bundle list page.

-   **Version 6.0.0 - May 2025**
    -   New changes in this release:
        -   Support product configurator on Opportunity:
            -   This feature enables customers to customize bundled products and products with complex characteristics in the product catalogue.
        -   Post-upgrade task: Run scheduled job 'Revise existing opportunities on upgrade' to update existing opportunity lines that were created prior to the upgrade, to follow a parent-child hierarchy relationship.
        -   Support Sales forecasting on Opportunity
            -   This feature enables Sales team to forecast on Opportunities and gain sales insights on conversion trends.
-   **Version 5.0.0 - February 2025**

    New Feature: Support pipeline inspection in the Opportunity Kanban View This feature enables customers to view the auto-calculated opportunity amount rollup for each opportunity stage in the Kanban View.

-   **Version 4.0.0 - November 2024**
    -   New:
        -   Along with the existing features on opportunity, we have included the following features this time:
            -   Subscription revenue metrics: Enable sales agents and managers to access and view key calculated metrics such as ARR, MRR, ACV, TCV, Amount, and Weighted Amount. These metrics support more effective pipeline inspection, enhance revenue reporting, and provide a clearer understanding of recurring revenue dynamics.
            -   Sync quote to opportunity: Enable sales agents or managers to keep the opportunity revenue up-to-date with the quote through its various stages and revisions for accurate revenue reporting at any point in time.
            -   Location-based opportunity: Enable sales agents to filter the product catalog based on customer's service location &amp; capture opportunities and opportunity line items across their different service locations.
-   **Version 3.0.0 - August 2024**
    -   Changed:
        -   Along with the existing features on Opportunity, we have included the following features this time:
            -   Multi-select opportunity lines and create quotes for them: Allowing sales agents or managers to create multiple quotes for specific line items through the 'Create New Quote' UI action available in the line items related list.
            -   Sidebar chat integration with Teams on Opportunity: Facilitating collaboration among sales agents and subject matter experts within the context of an opportunity by integrating the Sidebar with Teams platform capability in Opportunity Management
                -   Sidebar chat integration with Teams on Opportunity will require minimum platform version as Xanadu
-   **Version 2.0.1 - May 2024**

    Changed: Included pricing-related fields within Opportunity Header and Line items. Facilitated pricing requests from Opportunity to the pricing engine for retrieving prices of offerings listed in the price lists.

-   **Version 1.0.0 - February 2024**

    Opportunity Management enables customers to create and track opportunities across the lifecycle of the customer journey. On an opportunity you can capture customer related details, customer requirements, products and services the customer is interested in, and interactions within the sales team or with external stakeholders.


