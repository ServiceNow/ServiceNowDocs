---
title: Technology Product Support Case release notes
description: Version history for the Technology Product Support Case application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-public-sector-tech-product-support-case.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 11
breadcrumb: [ServiceNow Store - Public Sector Industry version history release notes, ServiceNow Store version history release notes]
---

# Technology Product Support Case release notes

Version history for the Technology Product Support Case application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 4.20.0 - December 2026 \(Brazil\)**
    -   New:
        -   Customers can now submit service requests directly from the portal. The portal interface enables users to initiate new requests and track their status without contacting support.
        -   Admins can configure custom approval workflows for service requests. Approval steps and routing can be tailored to organizational requirements.
    -   Changed:
        -   The portal dashboard now displays real-time request status updates. Users see immediate changes as requests progress through workflow stages.
        -   Notification settings have been updated to allow users to opt in or out of email alerts. Preferences can be managed from the user profile page.
    -   Fixed:
        -   Request submission errors have been resolved; users can now complete and submit forms without encountering validation failures.
        -   Approval workflow routing issues have been corrected; requests now follow the configured approval sequence reliably.
        -   UI improvements. Layout inconsistencies and display issues in the portal have been addressed.
-   **Version 4.10.1 - December 2026 \(Zurich\)**
    -   New:
        -   Full version history and restore actions for Product Adoption Roadmaps. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records. Each version is tracked in a dedicated version history, and the UI provides a "Reverted to this" action. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control roles. Admins can now assign independent read, write, and delete permissions for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   PAR Kanban board auto-refresh. The PAR Kanban board now automatically refreshes to reflect the latest version status after changes, ensuring users always see current information.
        -   Governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage for Customer Discovery Hub tables. Viewer, writer, and delete roles are provided by default, with full access control and query range enforcement for compliance.
        -   Extensible validation logic for Customer Discovery Hub. Customers can override specific out-of-box validation methods via a customer-editable script include without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   Use Case role containment chains and UI surfaces revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
        -   SDWAN application files migrated to Telecom Core. All decision tree test files and related data have been moved, and SDWAN flow tests now run within the core app. The plugin name has been updated, and build errors have been resolved. The Fluent SDK framework is now used for the migrated files, with Jest and Mocha test runners integrated for both legacy and new code paths.
    -   Removed: SDWAN-specific files removed from Telecom Core. Decision multi result and decision question files, as well as test files no longer relevant after the migration, have been deleted.
-   **Version 4.5.0 - October 2026 \(Brazil\)**

    No new features are released.

-   **Version 4.4.6 - October 2026 \(Australia\)**

    No new features are released.

-   **Version 4.2.21 - October 2026 \(Zurich\)**

    No new features or behavior changes are introduced in this release.

-   **Version 4.4.5 - September 2026 \(Australia\)**

    No new features in this release.

-   **Version 4.2.20 - September 2026 \(Zurich\)**

    No new features in this release.

-   **Version 4.3.12 - August 2026 \(Australia\)**

    Done OTTO Rebranding work on existing code.

-   **Version 4.2.13 - August 2026 \(Zurich\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 4.1.11 - August 2026 \(Yokohama\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 4.3.6 - July 2026 \(Australia\)**
    -   This release contains one targeted fix to ensure correct upgrade behaviour on existing instances.
    -   Form element upgrade-safety fix — Two sys\_ui\_element entries in the case form section now carry the correct INSERT\_OR\_UPDATE action tag, ensuring those records are applied correctly during upgrade rather than being skipped on instances where they already exist.
-   **Version 4.2.7 - July 2026 \(Zurich\)**
    -   This release contains one targeted fix to ensure correct upgrade behaviour on existing instances.
    -   Form element upgrade-safety fix — Two sys\_ui\_element entries in the case form section now carry the correct INSERT\_OR\_UPDATE action tag, ensuring those records are applied correctly during upgrade rather than being skipped on instances where they already exist.
-   **Version 4.1.7 - July 2026 \(Yokohama\)**
    -   This release contains one targeted fix to ensure correct upgrade behaviour on existing instances.
    -   Form element upgrade-safety fix — Two sys\_ui\_element entries in the case form section now carry the correct INSERT\_OR\_UPDATE action tag, ensuring those records are applied correctly during upgrade rather than being skipped on instances where they already exist.
-   **Version 4.3.2 - June 2026 \(Australia\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.
        -   Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 4.2.2 - June 2026 \(Zurich\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.
        -   Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 4.1.2 - June 2026 \(Yokohama\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.
        -   Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 4.3.0 - April 2026 \(Australia\)**

    The Technology Product Support Case application enables technology companies to provide support for digital products and services.

    The Technology Product Support Case application includes the following features:

    -   A case type dedicated to technology product support case needs.
    -   A record page and a playbook experience for CSM Configurable Workspace that agents can use to research and resolve customer issues.
    -   A portal experience that agents and customers can use to report issues and communicate with each other.
-   **Version 4.2.0 - April 2026 \(Zurich\)**
    -   The Technology Product Support Case application enables technology companies to provide support for digital products and services.
    -   The Technology Product Support Case application includes the following features:
        -   A case type dedicated to technology product support case needs.
        -   A record page and a playbook experience for CRM Workspace that agents can use to research and resolve customer issues.
        -   A portal experience that agents and customers can use to report issues and communicate with each other.
-   **Version 4.1.0 - April 2026 \(Yokohama\)**
    -   The Technology Product Support Case application enables technology companies to provide support for digital products and services.
    -   The Technology Product Support Case application includes the following features:
        -   A case type dedicated to technology product support case needs.
        -   A record page and a playbook experience for CRM Workspace that agents can use to research and resolve customer issues.
        -   A portal experience that agents and customers can use to report issues and communicate with each other.
-   **Version 3.10.8 - March 2026 \(Australia\)**

    For this release, we have not developed any new features.

-   **Version 3.10.6 - March 2026 \(Zurich\)**

    For this release, we have not developed any new features.

-   **Version 3.10.4 - March 2026 \(Yokohama\)**

    For this release, we have not developed any new features.

-   **Version 3.8.1 - December 2025 \(Yokohama\)**
    -   Developed Sentiment Analysis alongside the description feature.
    -   Granular admin Security Directive implemented to restrict access of feature only to Granular admin not system admin
-   **Version 3.7.1 - December 2025 \(Xanadu\)**
    -   Developed Sentiment Analysis alongside the description feature.
    -   Granular admin Security Directive implemented to restrict access of feature only to Granular admin not system admin
-   **Version 3.6.0 - August 2025**
    -   Bug fixes:
        -   Test Re-run Issue: The Re-Run icon now correctly triggers test execution in CSM/FSM Workspace and SOW Workspace.
        -   Diagnose Activity Access: Tech Support Agent role users can now view Diagnose Activity tabs under Diagnostic Tasks.
        -   Validation Fix: Users can no longer re-run flows in Pending for inputs without filling mandatory fields.
        -   Test Characteristic Sync: Mandatory characteristics now sync properly in the re-run window for Pending for input state.
        -   TPSC Record Producer: Improvements applied to the Service Portal version of the record producer.
        -   Scheduler Fix: Incident, Change, HI-TEC and SPC test runs now respect scheduler timings and no longer run instantly.
    -   Updates:
        -   AI Recommendations: Recommended Actions now appear in the Contextual Side Panel with AI Search results.
        -   AI Search Scope: AI Search now includes the Subject' field for High-Tech cases by default.
        -   Changes in the TPSC record producer on the service portal
        -   Included all changes from the Telecom Zurich release to maintain alignment across products.
-   **Version 3.5.0 - August 2025 \(Yokohama\)**
    -   Bug fixes:
        -   Test Re-run Issue: The Re-Run icon now correctly triggers test execution in CSM/FSM Workspace and SOW Workspace.
        -   Diagnose Activity Access: Tech Support Agent role users can now view Diagnose Activity tabs under Diagnostic Tasks.
        -   Validation Fix: Users can no longer re-run flows in Pending for inputs without filling mandatory fields.
        -   Test Characteristic Sync: Mandatory characteristics now sync properly in the re-run window for Pending for input state.
        -   TPSC Record Producer: Improvements applied to the Service Portal version of the record producer.
        -   Scheduler Fix: Incident, Change, HI-TEC and SPC test runs now respect scheduler timings and no longer run instantly.
    -   Updates:
        -   AI Recommendations: Recommended Actions now appear in the Contextual Side Panel with AI Search results.
        -   AI Search Scope: AI Search now includes the 'Subject' field for High-Tech cases by default.
        -   Changes in the TPSC record producer on the service portal
        -   Included all changes from the Telecom Zurich release to maintain alignment across products.
-   **Version 3.4.0 - August 2025 \(Xanadu\)**
    -   Bug fixes:
        -   Test Re-run Issue: The Re-Run icon now correctly triggers test execution in CSM/FSM Workspace and SOW Workspace.
        -   Diagnose Activity Access: Tech Support Agent role users can now view Diagnose Activity tabs under Diagnostic Tasks.
        -   Validation Fix: Users can no longer re-run flows in Pending for inputs without filling mandatory fields.
        -   Test Characteristic Sync: Mandatory characteristics now sync properly in the re-run window for Pending for input state.
        -   TPSC Record Producer: Improvements applied to the Service Portal version of the record producer.
        -   Scheduler Fix: Incident, Change, HI-TEC and SPC test runs now respect scheduler timings and no longer run instantly.
    -   Updates:
        -   AI Recommendations: Recommended Actions now appear in the Contextual Side Panel with AI Search results.
        -   AI Search Scope: AI Search now includes the Subject' field for High-Tech cases by default.
        -   Changes in the TPSC record producer on the service portal
        -   Included all changes from the Telecom Zurich release to maintain alignment across products.
-   **Version 3.3.0 - February 2025**
    -   New features:
        -   Ux work to show Diagnostics test definition with the product model - UI capability to support diagnostics as a capability for troubleshooting purposes.
        -   Resolution tasks to be shown post the diagnostics - Test and Diagnostics outcome should result in the creation of the resolution task.
-   **Version 1.1.2 - November 2024**
    -   Fixed:
        -   Health scan Defect - HealthScan issue reported Report View ACL on the table sn\_tech\_product\_support\_case\_type\_category.
        -   Install base version dependency on Glide
-   **Version 1.0.0 - May 2024**

    The Technology Product Support Case application is included in the Technology Provider Service Management and Telecommunications Service Management products. The ServiceNow &amp; Technology Product Support Case application enables Telecommunications, Media, and Technology companies to support digital products and services. Features for this application include Case Type, Record Page, Playbook, and Record Producer.


**Parent Topic:**[ServiceNow Store - Public Sector Industry version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-public-sector-highlight.md)

