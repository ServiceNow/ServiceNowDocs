---
title: Proactive Service Experience Workflows release notes
description: Version history for the Proactive Service Experience Workflows application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-telecom-proactive-service-exp-workflows.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 17
breadcrumb: [ServiceNow Store - Technology Provider Service Management version history release notes, ServiceNow Store version history release notes]
---

# Proactive Service Experience Workflows release notes

Version history for the Proactive Service Experience Workflows application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 8.20.0 - December 2026 \(Brazil\)**
    -   New:
        -   Customers can now view order history directly in the portal. The portal displays a list of past orders with status and details, allowing users to track and reference previous purchases.
        -   Admins can now configure notification preferences for portal users. Notification settings are available in the admin panel, enabling tailored alerts for order updates and account changes.
    -   Changed:
        -   Order tracking now updates in real time. The portal reflects order status changes immediately, improving visibility for customers monitoring shipments.
        -   The portal dashboard layout has been revised for easier navigation. Key actions and information are now grouped more intuitively, reducing steps to access common features.
    -   Fixed:
        -   Duplicate orders no longer appear in the order history list. The issue causing repeated entries has been resolved.
        -   Notification emails now send reliably when orders are shipped. Delivery failures have been addressed.
        -   The dashboard no longer displays incorrect account balances. Account information updates accurately after transactions.
-   **Version 8.10.0 - December 2026 \(Zurich\)**
    -   New:
        -   Product Adoption Roadmap Versioning enables full version history and restore actions. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records, with each version tracked in a dedicated version history. The UI provides a "Reverted to this" action, and version lists display all available versions. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control allows independent role assignment for Use Case tables. Admins can now assign read, write, and delete permissions specifically for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   Customer Discovery Hub introduces governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can now create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage are now available for all new Customer Discovery Hub tables. Viewer, writer, and delete roles are provided out of the box, with full access control and query range enforcement for compliance.
        -   Validation logic is extensible via a customer-editable script include. Customers can override specific out-of-box validation methods without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms have been updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   PAR Version auto-refresh updates the Kanban board in real time. The PAR Kanban board now automatically refreshes to reflect the latest version status after changes, ensuring users always see current information.
        -   Use Case role containment chains and UI surfaces have been revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
        -   SDWAN application files have been migrated to Telecom Core. All decision tree test files and related data have been moved, and SDWAN flow tests now run within the core app. The plugin name has been updated, and build errors have been resolved. The Fluent SDK framework is now used for the migrated files, with Jest and Mocha test runners integrated for both legacy and new code paths.
        -   PAR Versioning &amp; Use Case Access Control foundational data model introduced. Product Achievement Records can now track which published version is currently active, and Use Case access is managed through a dedicated role family, independent of broader capability roles.
    -   Removed: SDWAN-specific files, including decision multi result and decision question files, have been removed from Telecom Core. Test files that are no longer relevant after the migration have also been deleted.
-   **Version 8.8.0 - October 2026 \(Brazil\)**

    No new features are released.

-   **Version 8.7.6 - October 2026 \(Australia\)**

    No new features are released.

-   **Version 8.5.19 - October 2026 \(Zurich\)**

    No new features are released.

-   **Version 8.7.5 - September 2026 \(Australia\)**

    No new features in this release.

-   **Version 8.5.18 - September 2026 \(Zurich\)**

    No new features in this release.

-   **Version 8.4.15 - September 2026 \(Yokohama\)**

    Removed app-tech-product-support dependency from Product Service Experience Workflows

-   **Version 8.6.8 - August 2026 \(Australia\)**
    -   Changed: The SDWAN application files have been migrated to Telecom Core. All decision tree test files and related data have been moved, and SDWAN flow tests now run within the core app. The plugin name has been updated, and build errors have been resolved. The Fluent SDK framework is now used for the migrated files, with Jest and Mocha test runners integrated for both legacy and new code paths.
    -   Removed: SDWAN-specific files, including decision multi result and decision question files, have been removed from Telecom Core. Test files that are no longer relevant after the migration have also been deleted.
-   **Version 8.5.11 - August 2026 \(Zurich\)**
    -   New:
        -   Customer Discovery Healthboard data is now integrated directly into Engagements. Business Challenges, Needs, Expectations, and Customer Use Cases are visible within Engagements, with context for owner, complexity, and product capability. Existing CSM roles automatically inherit Discovery Viewer and Writer permissions.
        -   The data foundation for the Engagement AI Agent is now established. Sold products, contract links, and segment configuration are exposed as context inputs to the agent runtime, gated by plugin activation.
    -   Changed:
        -   Access control has been tightened across the app. The Leadership Adoption data broker now restricts visualization data to CSM roles, and field-level query range for the Customer Success Viewer role excludes internal-only fields on Touchpoint, Success Initiative, and Success Case.
        -   Related list candidate filtering now uses secure queries, and performance has improved for Touchpoint, Success Case, Risk Signal, Success Task, and Contract list pages under high data volumes.
    -   Fixed:
        -   An ACL bypass in the Leadership Adoption data broker has been resolved. Adoption tab visualization data is now correctly restricted to CSM roles.
        -   A query-layer regression affecting list page performance for Touchpoint, Success Case, Risk Signal, Success Task, and Contract has been resolved.
-   **Version 8.4.10 - August 2026 \(Yokohama\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 8.5.3 - July 2026 \(Zurich\)**
    -   This release extends the Customer Impact notification workflow to Problem records, upgrades the notification composer to a rich text editor, and hardens the security of the customer notification flow.
        -   Proactive case generation for Problems — The "Generate Proactive Cases for Accounts and Consumers" workflow now supports Problem records alongside Incidents and Changes. A new dedicated subflow handles proactive case creation triggered by Problems, and the GenerateProactiveCasesUtilOOB utility is updated to route Problem-sourced records through the correct case-type selection logic.
        -   Rich text editor in the Notify Customers modal — The plain textarea in the "Notify Customers via Related Cases" notification composer has been replaced with the Activity Stream Compose component, giving agents text formatting options when drafting customer notifications. The submit button activates as soon as the composer has content. Message persistence is unchanged — notifications are still posted to the case and task comment journals.
        -   Message button enabled for Reactive cases — The message button in the Customer Impact component is now active for Reactive cases, not only Proactive ones, so agents can send notifications from either case type without switching context.
        -   Consumer communication options — email removed — Email is no longer offered as a communication channel for consumer contacts in the Customer Impact notification flow, reflecting the channels that are actually reachable for consumer-type accounts.
        -   Security hardening — Notify Customers query — The CustomerImpactUtilOOB Script Include and the "Notify Customers via Related Cases" data broker transform now use GlideRecordSecure for all task and customer case lookups, and an allowed-task-tables check is enforced to prevent unauthorised data access through the notification flow.
-   **Version 8.6.2 - July 2026 \(Australia\)**
    -   This release extends the Customer Impact notification workflow to Problem records, upgrades the notification composer to a rich text editor, and hardens the security of the customer notification flow.
    -   Proactive case generation for Problems — The "Generate Proactive Cases for Accounts and Consumers" workflow now supports Problem records alongside Incidents and Changes. A new dedicated subflow handles proactive case creation triggered by Problems, and the GenerateProactiveCasesUtilOOB utility is updated to route Problem-sourced records through the correct case-type selection logic.
    -   Rich text editor in the Notify Customers modal — The plain textarea in the "Notify Customers via Related Cases" notification composer has been replaced with the Activity Stream Compose component, giving agents text formatting options when drafting customer notifications. The submit button activates as soon as the composer has content. Message persistence is unchanged — notifications are still posted to the case and task comment journals.
    -   Message button enabled for Reactive cases — The message button in the Customer Impact component is now active for Reactive cases, not only Proactive ones, so agents can send notifications from either case type without switching context.
    -   Consumer communication options — email removed — Email is no longer offered as a communication channel for consumer contacts in the Customer Impact notification flow, reflecting the channels that are actually reachable for consumer-type accounts.
    -   Security hardening — Notify Customers query — The CustomerImpactUtilOOB Script Include and the "Notify Customers via Related Cases" data broker transform now use GlideRecordSecure for all task and customer case lookups, and an allowed-task-tables check is enforced to prevent unauthorised data access through the notification flow.
-   **Version 8.4.3 - July 2026 \(Yokohama\)**
    -   This release extends the Customer Impact notification workflow to Problem records, upgrades the notification composer to a rich text editor, and hardens the security of the customer notification flow.
    -   Proactive case generation for Problems — The "Generate Proactive Cases for Accounts and Consumers" workflow now supports Problem records alongside Incidents and Changes. A new dedicated subflow handles proactive case creation triggered by Problems, and the GenerateProactiveCasesUtilOOB utility is updated to route Problem-sourced records through the correct case-type selection logic.
    -   Rich text editor in the Notify Customers modal — The plain textarea in the "Notify Customers via Related Cases" notification composer has been replaced with the Activity Stream Compose component, giving agents text formatting options when drafting customer notifications. The submit button activates as soon as the composer has content. Message persistence is unchanged — notifications are still posted to the case and task comment journals.
    -   Message button enabled for Reactive cases — The message button in the Customer Impact component is now active for Reactive cases, not only Proactive ones, so agents can send notifications from either case type without switching context.
    -   Consumer communication options — email removed — Email is no longer offered as a communication channel for consumer contacts in the Customer Impact notification flow, reflecting the channels that are actually reachable for consumer-type accounts.
    -   Security hardening — Notify Customers query — The CustomerImpactUtilOOB Script Include and the "Notify Customers via Related Cases" data broker transform now use GlideRecordSecure for all task and customer case lookups, and an allowed-task-tables check is enforced to prevent unauthorised data access through the notification flow.
-   **Version 8.3.4 - June 2026 \(Australia\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.
        -   Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 8.2.4 - June 2026 \(Zurich\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 8.1.4 - June 2026 \(Yokohama\)**
    -   No new features are being released in this version. This release focuses on platform compliance, security hardening, and quality improvements to keep the application current with the latest platform standards.
        -   Platform compliance — Updates to meet platform-wide security directives including default-deny agentic AI ACLs, cross-scope access enforcement, and CSRF protection on public APIs.
        -   Security &amp; ACL hardening — Embedded query ACLs directly into product source code, eliminating the need for customers to re-run audits after install or upgrade.
        -   Platform readiness — Java 21 compile support and related framework upgrades to stay current with the underlying platform.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — Now meets the accessibility bar for this release.
-   **Version 8.3.2 - April 2026 \(Australia\)**
    -   Make Customer Impact its own tab, which shows the same way on Incident, Change, and Problem, that has its own UX format that complements what we are doing with the Diagnostic Framework
    -   TSM flag to be renamed ‘PSM’ and returns true when ANY customer impact is identified for an Incident, Problem, or Change. We will be using this for Telemetry
    -   Major Case system property does not work as is; we need to let people determine via a different method, and IF they want to use Major Incident as well
    -   The notify feature is deprecated and has been replaced by Email templates. A template is built based on the data in the records and sent via email instead.
    -   Bring the Account Analytics up to L1 so the value is clear, easy to find, and not buried behind several clicks. Renamed Analytics to Service overview delivery.
-   **Version 8.2.2 - April 2026 \(Zurich\)**
    -   Make Customer Impact its own tab, which shows the same way on Incident, Change, and Problem, that has its own UX format that complements what we are doing with the Diagnostic Framework
    -   TSM flag to be renamed ‘PSM’ and returns true when ANY customer impact is identified for an Incident, Problem, or Change. We will be using this for Telemetry
    -   Major Case system property does not work as is; we need to let people determine via a different method, and IF they want to use Major Incident as well
    -   The notify feature is deprecated and has been replaced by Email templates. A template is built based on the data in the records and sent via email instead.
    -   Bring the Account Analytics up to L1 so the value is clear, easy to find, and not buried behind several clicks. Renamed Analytics to Service overview delivery.
-   **Version 8.1.2 - April 2026 \(Yokohama\)**
    -   Make Customer Impact its own tab, which shows the same way on Incident, Change, and Problem, that has its own UX format that complements what we are doing with the Diagnostic Framework
    -   TSM flag to be renamed ‘PSM’ and returns true when ANY customer impact is identified for an Incident, Problem, or Change. We will be using this for Telemetry
    -   Major Case system property does not work as is; we need to let people determine via a different method, and IF they want to use Major Incident as well
    -   The notify feature is deprecated and has been replaced by Email templates. A template is built based on the data in the records and sent via email instead.
    -   Bring the Account Analytics up to L1 so the value is clear, easy to find, and not buried behind several clicks. Renamed Analytics to Service overview delivery.
-   **Version 7.9.5 - March 2026 \(Australia\)**

    In Service Operations Workspace, Service Delivery Overview

-   **Version 7.9.3 - March 2026 \(Zurich\)**

    In Service Operations Workspace, Service Delivery Overview

-   **Version 7.9.1 - March 2026 \(Yokohama\)**

    In Service Operations Workspace, Service Delivery Overview

-   **Version 7.7.1 - December 2025 \(Zurich\)**

    Granular admin Security Directive implemented to restrict access of feature only to Granular admin not system admin.

-   **Version 7.6.1 - December 2025 \(Yokohama\)**

    Granular admin Security Directive implemented to restrict access of feature only to Granular admin not system admin.

-   **Version 7.5.1 - December 2025 \(Xanadu\)**

    Granular admin Security Directive implemented to restrict access of feature only to Granular admin not system admin.

-   **Version 7.7.0 - August 2025**
    -   New:
        -   In Service Operations Workspace
            -   Incident form: Diagnostic Framework support
            -   Change: Diagnostic Framework support
-   **Version 7.6.0 - August 2025 \(Yokohama\)**
    -   New:
        -   In Service Operations Workspace
            -   Incident form: Diagnostic Framework support
            -   Change: Diagnostic Framework support
-   **Version 7.5.0 - August 2025 \(Xanadu\)**
    -   New:
        -   In Service Operations Workspace
            -   Incident form: Diagnostic Framework support
            -   Change: Diagnostic Framework support
-   **Version 7.3.5 - May 2025 \(Yokohama\)**

    Fix: Poor performance in the SOW workspace due to PSEW analytics tab.

-   **Version 7.2.5 - May 2025 \(Washington, Xanadu\)**

    Poor performance in the SOW workspace due to PSEW analytics tab.

-   **Version 7.3.0 - February 2025**
    -   New:
        -   The capability to select the right case type would be determined based on the product model associated with the application service. There can be multiple application services each corresponding to a different product model.
        -   Capability to show consumers being affected due to the service disruption.
-   **Version 5.3.2 - November 2024**

    Indicators updated for Analytics tab for the indicators \(Avg active case, Avg time to resolve case, Avg time to fulfill, My team avg SLAs report, Overdue SLAs\).

-   **Version 5.1.1 - August 2024**

    New: 55 new KPIs tied to the new Performance Analytics Dashboard pages.

-   **Version 5.0.1 - March 2024**

    Fixed: Product references to set trigger points for the trouble ticket use cases. Include few script includes, BRs and dependency.

-   **Version 4.3.1 - November 2023**
    -   New: Five tables \(Change, Major Incident, Major Case, Problem, and Work-Order\) added to the Operations Account 360 View.
    -   Changed:
        -   Filter modifications to existing tables on the Operations Account 360 Review
        -   Backend UXF migration from Record Page Tabs to Standard Record Pages
        -   Backend UXF migration from Tab Components to Standard Page Collections
    -   Removed: Removed the Provider Request table from the Operations Account 360 View
-   **Version 4.0.0 - May 2023**

    New: Add support for Change Management.

-   **Version 3.1.0 - February 2023**
    -   New:
        -   Operations Account 360 view improves the Service Operations Workspace with account data to empower technical support to make the right decisions fast
        -   Auto-identification of the accounts affected when a configuration item field is added or changed in the Details section of an incident record
-   **Version 3.0.2 - December 2022**

    Changed: Renamed from Proactive Workflows for Providers

-   **Version 3.0.0 - November 2022**
    -   New:
        -   Comments sync between Incident and Case
        -   Auto-close proactive Cases, when the respective Incident is resolved
        -   Incident Escalation Policy:
            -   Upgrade the Decision Table to Decision Builder also added an extra result Assignment Group
        -   Needs Attention flag:
            -   Set it to true when an Incident is created OR escalation happens
            -   Set it to false when a user from the Assignment Group updates the Incident
        -   SOW: New impact Cards under the impact Section:
            -   Affected Accounts
            -   Cases
        -   SOW: New Related List UI Actions
            -   Generate Proactive Cases on the Cases Related List. It will generate proactive Cases based on the Affected Accounts.
            -   Notify Customer on Cases Related List. It will be used to sync the message from Incident to Selected Cases.
            -   Identify Affected Accounts on Affected Accounts Related List. Identify the Affected Accounts from the Affected CIs and Impacted Services.
    -   Changed: Renamed the Telecommunications and Media Assurance Workflows app to Proactive Service Experience.
-   **Version 2.0.0 - August 2022**

    Changed: Updated APIs to make it TMF conformant

-   **Version 1.3.9 - June 2022**

    Changed: Dependency application version has been updated based on family trued-up version

-   **Version 1.3.8 - May 2022**

    Fixed: Fixed a compatibility issue caused by an underlying application dependancy

-   **Version 1.3.0 - February 2022**
    -   New: Added support for Related Entity and Related Party for trouble ticket APIs:
        -   Case
        -   Incident
-   **Version 1.2.2 - December 2021**

    Changed: Telecom core dependency version update

-   **Version 1.2.1 - September 2021**

    Changed: Dependency changes

-   **Version 1.2.0 - July 2021**

    New: Application name changed from Telecommunications Assurance Workflows to Telecommunication and Media Assurance Workflows

-   **Version 1.1.0 - June 2021**

    New: This version includes a new API called the Trouble Ticket Open API which is based on the TMForum TMF 621 Trouble Ticket Open API specification

-   **Version 1.0.2 - March 2021**

    New: Incorporates updates to telecommunication assurance workflow demo data

-   **Version 1.0.1 - December 2020**
    -   New:
        -   Added demo data for network edge CMDB CI class models
        -   Added demo data for SD-WAN and CMDB CI class models
-   **Version 1.0.0 - September 2020**

    The Telecommunications Assurance Workflows application includes five workflows that improve the Incident Management application in the Telecommunications Service Management product for incidents which originate from alarms from network management systems.


**Parent Topic:**[ServiceNow Store - Technology Provider Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-tech-highlights.md)

**Parent Topic:**[ServiceNow Store - Telecommunications Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-telecom-highlight.md)

