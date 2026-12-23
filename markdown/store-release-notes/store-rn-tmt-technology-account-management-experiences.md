---
title: Technology Account Management Experiences release notes
description: Version history for the ServiceNow Technology Account Management Experiences application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-tmt-technology-account-management-experiences.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Telecommunications Service Management version history release notes, ServiceNow Store version history release notes]
---

# Technology Account Management Experiences release notes

Version history for the ServiceNow® Technology Account Management Experiences application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.20.0 - December 2026 \(Brazil\)**

    Chart legend labels in the Executive Portfolio now display correctly when text spacing is increased, and axis labels are no longer clipped in Portfolio overview and Financials. The legend maximum item width has been widened to 400 for improved accessibility.

-   **Version 1.10.0 - December 2026 \(Zurich\)**
    -   New:
        -   Product Adoption Roadmap Versioning enables full version history and restore actions. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records, with each version tracked in a dedicated version history. The UI provides a "Reverted to this" action, and version lists display all available versions. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control allows independent role assignment for Use Case tables. Admins can now assign read, write, and delete permissions specifically for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   Customer Discovery Hub introduces governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can now create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage are now available for all new Customer Discovery Hub tables. Viewer, writer, and delete roles are provided by default, with full access control and query range enforcement for compliance.
        -   Validation logic is extensible via a customer-editable script include. Customers can override specific out-of-box validation methods without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms have been updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   PAR Kanban board now auto-refreshes to reflect the latest version status after changes. Users always see current information without manual reload.
        -   Use Case role containment chains and UI surfaces have been revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
        -   SDWAN application files have been migrated to Telecom Core. All decision tree test files and related data have been moved, and SDWAN flow tests now run within the core app. The plugin name has been updated, and build errors have been resolved. The Fluent SDK framework is now used for the migrated files, with Jest and Mocha test runners integrated for both legacy and new code paths.
    -   Removed: SDWAN-specific files, including decision multi result and decision question files, have been removed from Telecom Core. Test files that are no longer relevant after the migration have also been deleted.
-   **Version 1.2.4 - October 2026**

    No new features are released.

-   **Version 1.1.7 - October 2026**

    No new features are released.

-   **Version 1.0.12 - October 2026**

    No new features are released.

-   **Version 1.0.5 - September 2026**
    -   Account 360: A new multi-tab account workspace giving CSMs and account executives a consolidated view of every account without switching apps.
        -   Overview — Account details, team and customer contacts, key milestones, risk signals, escalations, touchpoint timeline, and a customer activity feed. Quick-create actions directly from the record header.
        -   Account Health — Health indicator visualizations with benchmark comparisons and an aggregated product adoption score.
        -   Financials — ACV, ARR, at-risk ARR, renewal details, and an ACV-over-time trend.
        -   Open Work — Escalated items, SLA achievement, SLA success rate \(year-over-year, quarter-over-quarter, month-over-month\), and aged work items.
        -   Product Adoption — Sold products, adoption scores, product adoption roadmap, top products at risk, and adoption forecast.
        -   Implementations tab, predictive health score, renewal confidence score, Create Touchpoint action from the record header.
    -   Executive Portfolio: A new portfolio-level dashboard for executives and senior CSMs to monitor a full book of business.
        -   Portfolio view — Multi-account view with geo and region filters.
        -   Overview — Renewal pipeline, opportunities by stage, and gross renewal rate.
        -   Financials — At-risk ARR and quarterly ARR trends.
        -   Adoption &amp; Health — Undeployed apps, cases opened by month, and portfolio-wide health roll-ups.
-   **Version 1.1.5 - September 2026 \(Australia\)**
    -   Experience for Sales, Service, and Success
        -   A new Experience plugin that unifies the account lifecycle across the ServiceNow platform, bringing Sales, Service, and Success onto a shared workspace so every persona who touches an account operates from the same source of truth.
        -   Account 360 gives CSMs and account executives one place to understand the full state of a relationship, so they can see where an account stands financially, how healthy it is, whether adopted products are delivering value, and what work is open or at risk, without stitching the picture together across systems. By surfacing risk signals, renewal confidence, and adoption trajectory alongside day-to-day open work, it helps account teams act before problems threaten renewal or expansion.
        -   Executive Portfolio lifts that same intelligence to the book-of-business level, giving executives and senior CSMs a clear read on portfolio health, renewal pipeline, and revenue at risk across every account, filterable by geography and region. It turns hundreds of individual account signals into the roll-ups leaders need to spot exposure, prioritize attention, and steer the business. Together they span the full range of account-facing roles:
            -   Account 360 for the individual relationship, Executive Portfolio for the book of business, grounded in the same account data.

**Parent Topic:**[ServiceNow Store - Telecommunications Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-telecom-highlight.md)

