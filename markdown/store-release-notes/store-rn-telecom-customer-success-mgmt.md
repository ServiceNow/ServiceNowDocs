---
title: Customer Success Management release notes
description: Version history for the Customer Success Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-telecom-customer-success-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 16
breadcrumb: [ServiceNow Store - Technology Provider Service Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Success Management release notes

Version history for the Customer Success Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 6.20.0 - December 2026 \(Brazil\)**

    This maintenance release includes UI improvements. Chart legend labels in the Executive Portfolio now display correctly, and axis labels are no longer clipped when text spacing is increased.

-   **Version 6.10.0 - December 2026 \(Zurich\)**
    -   New:
        -   Product Adoption Roadmap Versioning enables full version history and restore actions. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records, with each version tracked in a dedicated version history. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control allows independent role assignment for Use Case tables. Admins can now assign read, write, and delete permissions specifically for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   PAR Kanban board now auto-refreshes to reflect latest version status. The Kanban board automatically updates in real time after changes, ensuring users always see current information.
        -   Customer Discovery Hub introduces governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage are now available for Customer Discovery Hub tables. Viewer, writer, and delete roles are provided by default, with full access control and query range enforcement.
        -   Validation logic is extensible via a customer-editable script include. Customers can override specific out-of-box validation methods without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms have been updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   Use Case role containment chains and UI surfaces have been revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
        -   SDWAN application files have been migrated to Telecom Core. All decision tree test files and related data have been moved, and SDWAN flow tests now run within the core app. The plugin name has been updated, and build errors have been resolved. The Fluent SDK framework is now used for the migrated files, with Jest and Mocha test runners integrated for both legacy and new code paths.
    -   Removed: SDWAN-specific files, including decision multi result and decision question files, have been removed from Telecom Core. Test files that are no longer relevant after the migration have also been deleted.
-   **Version 6.8.3 - October 2026 \(Brazil\)**

    Customer Success Managers working on complex or multi-tenant implementations can now associate a single engagement with multiple onboarding cases — directly in the platform, without manual workarounds.

    What's new:

    -   A new many-to-many relationship connects engagements to multiple onboarding cases
    -   "Engagement Onboarding Links" related list on the Engagement record \(form and Workspace\)
    -   "Engagement Onboarding Links" related list on the Onboarding Case record \(form and Workspace\)
    -   Duplicate links are prevented automatically
-   **Version 6.7.15 - October 2026 \(Australia\)**

    Customer Success Managers working on complex or multi-tenant implementations can now associate a single engagement with multiple onboarding cases — directly in the platform, without manual workarounds.

    What's new:

    -   A new many-to-many relationship connects engagements to multiple onboarding cases
    -   "Engagement Onboarding Links" related list on the Engagement record \(form and Workspace\)
    -   "Engagement Onboarding Links" related list on the Onboarding Case record \(form and Workspace\)
    -   Duplicate links are prevented automatically
-   **Version 6.5.22 - October 2026 \(Zurich\)**

    Customer Success Managers working on complex or multi-tenant implementations can now associate a single engagement with multiple onboarding cases — directly in the platform, without manual workarounds.

    What's new:

    -   A new many-to-many relationship connects engagements to multiple onboarding cases
    -   "Engagement Onboarding Links" related list on the Engagement record \(form and Workspace\)
    -   "Engagement Onboarding Links" related list on the Onboarding Case record \(form and Workspace\)
    -   Duplicate links are prevented automatically
-   **Version 6.7.5 - September 2026 \(Australia\)**
    -   Touchpoint Conversation Builder
    -   AI-assisted preparation and post-meeting actioning layered on top of the Touchpoint record.
        -   Pre-meeting brief — Generates a structured prep document from account context \(health, financials, open work, recent activities\), accessible from the touchpoint record.
        -   Post-meeting recap — AI-generated recap and follow-up success task created from meeting notes.
-   **Version 6.5.19 - September 2026 \(Zurich\)**
    -   Touchpoint Conversation Builder
    -   AI-assisted preparation and post-meeting actioning are layered on top of the Touchpoint record.
        -   Pre-meeting brief — Generates a structured prep document from account context \(health, financials, open work, recent activities\), accessible from the touchpoint record.
        -   Post-meeting recap — AI-generated recap and follow-up success task created from meeting notes.
-   **Version 6.6.11 - August 2026 \(Australia\)**
    -   This release includes two features: PAR Versioning and Use Case Access Control.
        -   PAR Versioning — Data Model Foundation
            -   Product Achievement Records can now track which published version is currently active. This release introduces the foundational versioning layer — each record can reference its current version, and immutable snapshots are stored with metadata, lineage, and notes, protected by role-appropriate access controls. All future PAR Versioning capabilities build on this foundation.
        -   Use Case Access Control — Granular Role Family
            -   Use Case access is now managed through a dedicated role family, independent of broader capability roles. Previously, capability access automatically carried over to Use Case tables, creating unintended over-privilege. Administrators can now grant or revoke access to Base Use Case, Supported Use Case, and Use Case Solution Map independently — without affecting any other capability permissions.
-   **Version 6.5.12 - August 2026 \(Zurich\)**
    -   This release includes two features: PAR Versioning and Use Case Access Control.
        -   PAR Versioning — Data Model Foundation
            -   Product Achievement Records can now track which published version is currently active. This release introduces the foundational versioning layer — each record can reference its current version, and immutable snapshots are stored with metadata, lineage, and notes, protected by role-appropriate access controls. All future PAR Versioning capabilities build on this foundation.
        -   Use Case Access Control — Granular Role Family
            -   Use Case access is now managed through a dedicated role family, independent of broader capability roles. Previously, capability access automatically carried over to Use Case tables, creating unintended over-privilege. Administrators can now grant or revoke access to Base Use Case, Supported Use Case, and Use Case Solution Map independently — without affecting any other capability permissions.
-   **Version 6.4.12 - August 2026 \(Yokohama\)**
    -   This release includes two features: PAR Versioning and Use Case Access Control.
        -   PAR Versioning — Data Model Foundation
            -   Product Achievement Records can now track which published version is currently active. This release introduces the foundational versioning layer — each record can reference its current version, and immutable snapshots are stored with metadata, lineage, and notes, protected by role-appropriate access controls. All future PAR Versioning capabilities build on this foundation.
        -   Use Case Access Control — Granular Role Family
            -   Use Case access is now managed through a dedicated role family, independent of broader capability roles. Previously, capability access automatically carried over to Use Case tables, creating unintended over-privilege. Administrators can now grant or revoke access to Base Use Case, Supported Use Case, and Use Case Solution Map independently — without affecting any other capability permissions.
-   **Version 6.5.3 - July 2026 \(Zurich\)**
    -   This release brings Customer Discovery Healthboard data directly into Engagements, lays the data foundation for the Engagement AI Agent, and tightens security and access control across the app.
        -   Customer Discovery integration — Business Challenges, Business Needs, Business Expectations, and Customer Use Cases from Customer Discovery Healthboard are now visible within Engagements via a new Customer Use Cases related list, with owner, complexity, and product capability context surfaced alongside each engagement. Existing CSM roles automatically inherit the corresponding Discovery Viewer and Writer permissions — no manual role reassignment required.
        -   Engagement AI Agent — The data access layer for the Engagement AI Agent is now in place, exposing sold products, contract links, and segment configuration as context inputs to the agent runtime. The integration is plugin-gated and has no impact on deployments that do not activate the Customer Success AI Agent plugin.
        -   Access control hardening — An ACL bypass in the Leadership Adoption data broker has been closed so that the Adoption tab's visualization data is restricted to CSM roles. Field-level query range for the Customer Success Viewer role is now tightened on Touchpoint, Success Initiative, and Success Case to exclude internal-only fields such as work notes.
        -   Security compatibility — Related list candidate filtering now uses GlideRecordSecure. Performance — A query-layer regression that slowed Touchpoint, Success Case, Risk Signal, Success Task, and Contract list pages under high data volumes has been resolved.
-   **Version 6.6.3 - July 2026 \(Australia\)**
    -   This release brings Customer Discovery Healthboard data directly into Engagements, lays the data foundation for the Engagement AI Agent, and tightens security and access control across the app:
        -   Customer Discovery integration — Business Challenges, Business Needs, Business Expectations, and Customer Use Cases from Customer Discovery Healthboard are now visible within Engagements via a new Customer Use Cases related list, with owner, complexity, and product capability context surfaced alongside each engagement. Existing CSM roles automatically inherit the corresponding Discovery Viewer and Writer permissions — no manual role reassignment required.
        -   Engagement AI Agent — The data access layer for the Engagement AI Agent is now in place, exposing sold products, contract links, and segment configuration as context inputs to the agent runtime. The integration is plugin-gated and has no impact on deployments that do not activate the Customer Success AI Agent plugin.
        -   Access control hardening — An ACL bypass in the Leadership Adoption data broker has been closed so that the Adoption tab's visualization data is restricted to CSM roles. Field-level query range for the Customer Success Viewer role is now tightened on Touchpoint, Success Initiative, and Success Case to exclude internal-only fields such as work notes.
        -   Security compatibility — Related list candidate filtering now uses GlideRecordSecure. Performance — A query-layer regression that slowed Touchpoint, Success Case, Risk Signal, Success Task, and Contract list pages under high data volumes has been resolved.
-   **Version 6.4.3 - July 2026 \(Yokohama\)**
    -   This release brings Customer Discovery Healthboard data directly into Engagements, lays the data foundation for the Engagement AI Agent, and tightens security and access control across the app:
        -   Customer Discovery integration — Business Challenges, Business Needs, Business Expectations, and Customer Use Cases from Customer Discovery Healthboard are now visible within Engagements via a new Customer Use Cases related list, with owner, complexity, and product capability context surfaced alongside each engagement. Existing CSM roles automatically inherit the corresponding Discovery Viewer and Writer permissions — no manual role reassignment required.
        -   Engagement AI Agent — The data access layer for the Engagement AI Agent is now in place, exposing sold products, contract links, and segment configuration as context inputs to the agent runtime. The integration is plugin-gated and has no impact on deployments that do not activate the Customer Success AI Agent plugin.
        -   Access control hardening — An ACL bypass in the Leadership Adoption data broker has been closed so that the Adoption tab's visualization data is restricted to CSM roles. Field-level query range for the Customer Success Viewer role is now tightened on Touchpoint, Success Initiative, and Success Case to exclude internal-only fields such as work notes.
        -   Security compatibility — Related list candidate filtering now uses GlideRecordSecure. Performance — A query-layer regression that slowed Touchpoint, Success Case, Risk Signal, Success Task, and Contract list pages under high data volumes has been resolved.
-   **Version 6.3.2 - June 2026 \(Australia\)**
    -   This release delivers a unified Touchpoint data model, AI Web Agent enablement for customer experimentation, accessibility upgrades, and a set of productivity enhancements that help Customer Success Managers work faster and more proactively.
        -   General CSM improvements — Auto-initiation of Success Initiatives, outcome templates enriched with metric data, AI-driven search, internal-only touchpoints, and play sequencing.
        -   Unified Touchpoint data model — Touchpoint tables migrated to the new CRM Touchpoint for a unified, scalable, CRM-aligned data architecture.
        -   AI Web Agents enabled for customer experimentation — Customers can now experiment with prompt-driven and show-me-once agent models on their own CSM workflows.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — CSM now meets the accessibility bar for this release.
-   **Version 6.2.2 - June 2026 \(Zurich\)**
    -   This release delivers a unified Touchpoint data model, AI Web Agent enablement for customer experimentation, accessibility upgrades, and a set of productivity enhancements that help Customer Success Managers work faster and more proactively.
        -   General CSM improvements — Auto-initiation of Success Initiatives, outcome templates enriched with metric data, AI-driven search, internal-only touchpoints, and play sequencing.
        -   Unified Touchpoint data model — Touchpoint tables migrated to the new CRM Touchpoint for a unified, scalable, CRM-aligned data architecture.
        -   AI Web Agents enabled for customer experimentation — Customers can now experiment with prompt-driven and show-me-once agent models on their own CSM workflows.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — CSM now meets the accessibility bar for this release.
-   **Version 6.1.2 - June 2026**
    -   This release delivers a unified Touchpoint data model, AI Web Agent enablement for customer experimentation, accessibility upgrades, and a set of productivity enhancements that help Customer Success Managers work faster and more proactively.
        -   General CSM improvements — Auto-initiation of Success Initiatives, outcome templates enriched with metric data, AI-driven search, internal-only touchpoints, and play sequencing.
        -   Unified Touchpoint data model — Touchpoint tables migrated to the new CRM Touchpoint for a unified, scalable, CRM-aligned data architecture.
        -   AI Web Agents enabled for customer experimentation — Customers can now experiment with prompt-driven and show-me-once agent models on their own CSM workflows.
        -   Accessibility — WCAG 2.2 AA + 400% zoom/reflow support — CSM now meets the accessibility bar for this release.
-   **Version 6.3.0 - April 2026 \(Australia\)**

    For this release, we are not shipping any new functionalities.

-   **Version 6.2.0 - April 2026 \(Zurich\)**

    For this release, we are not shipping any new functionalities.

-   **Version 6.1.0 - April 2026 \(Yokohama\)**

    For this release, we are not shipping any new functionalities.

-   **Version 5.11.1 - March 2026 \(Australia\)**
    -   We are releasing the following features in this release:
        -   Success Initiatives Automation &amp; CSM Workflow Enhancements
        -   Native Meetings Management
        -   Touchpoint \| M2M Association Framework &amp; Source Linking Enablement
        -   Enhanced Success Outcome Templates with Metric Integration – Pre-configured metrics auto-populate on outcome creation
        -   AI-Powered Search – Contextual keyword search across 13 CSM tables via right sidebar
        -   Internal Touchpoint Management – Restrict touchpoints to internal users only
        -   Success Report Navigation Enhancement – Moved to top-level menu for faster access
        -   Approval Workflow for Success Objective Template – Supports approval requests, state updates, and cancellations
-   **Version 5.10.7 - March 2026 \(Zurich\)**
    -   We are releasing the following features in this release:
        -   Success Initiatives Automation &amp; CSM Workflow Enhancements
        -   Native Meetings Management
        -   Touchpoint \| M2M Association Framework &amp; Source Linking Enablement
        -   Enhanced Success Outcome Templates with Metric Integration – Pre-configured metrics auto-populate on outcome creation
        -   AI-Powered Search – Contextual keyword search across 13 CSM tables via right sidebar
        -   Internal Touchpoint Management – Restrict touchpoints to internal users only
        -   Success Report Navigation Enhancement – Moved to top-level menu for faster access
        -   Approval Workflow for Success Objective Template – Supports approval requests, state updates, and cancellations
-   **Version 5.9.1 - March 2026 \(Yokohama\)**
    -   We are releasing the following features in this release:
        -   Success Initiatives Automation &amp; CSM Workflow Enhancements
        -   Native Meetings Management
        -   Touchpoint \| M2M Association Framework &amp; Source Linking Enablement
        -   Enhanced Success Outcome Templates with Metric Integration – Pre-configured metrics auto-populate on outcome creation
        -   AI-Powered Search – Contextual keyword search across 13 CSM tables via right sidebar
        -   Internal Touchpoint Management – Restrict touchpoints to internal users only
        -   Success Report Navigation Enhancement – Moved to top-level menu for faster access
        -   Approval Workflow for Success Objective Template – Supports approval requests, state updates, and cancellations
-   **Version 5.7.6 - December 2025 \(Zurich\)**
    -   The following is the list of features that we are shipping in the December Z Release:
        -   Moving the Health metric from PA to DCE
        -   Risk timeline visualisation
            -   Addition of a new M2M table -&gt; Risk Impacted records
            -   Extending support of Risk signal and issues, touchpoints to the Onboarding case
        -   Taking up the data workflow fabric in DCE
        -   Security Directives
            -   Granular Admin Roles Enablement – Reducing Risk by Decomposing the "admin" Role
            -   Enforcing Dot walk Cross-Scope Access Checks on Restricted Tables – Australia Release
            -   Remediate Read-Only Fields per Australia Security Directive
-   **Version 5.6.6 - December 2025 \(Yokohama\)**
    -   The following is the list of features that we are shipping in the December Z Release:
        -   Moving the Health metric from PA to DCE
        -   Risk timeline visualisation
            -   Addition of a new M2M table -&gt; Risk Impacted records
            -   Extending support of Risk signal and issues, touchpoints to the Onboarding case
        -   Taking up the data workflow fabric in DCE
        -   Security Directives
            -   Granular Admin Roles Enablement – Reducing Risk by Decomposing the "admin" Role
            -   Enforcing Dot walk Cross-Scope Access Checks on Restricted Tables – Australia Release
            -   Remediate Read-Only Fields per Australia Security Directive
-   **Version 5.5.6 - December 2025 \(Xanadu\)**
    -   The following is the list of features that we are shipping in the December Z Release:
        -   Moving the Health metric from PA to DCE
        -   Risk timeline visualisation
            -   Addition of a new M2M table -&gt; Risk Impacted records
            -   Extending support of Risk signal and issues, touchpoints to the Onboarding case
        -   Taking up the data workflow fabric in DCE
        -   Security Directives
            -   Granular Admin Roles Enablement – Reducing Risk by Decomposing the "admin" Role
            -   Enforcing Dot walk Cross-Scope Access Checks on Restricted Tables – Australia Release
            -   Remediate Read-Only Fields per Australia Security Directive
-   **Version 5.3.10 - October 2025**

    Fixed a defect on script logic used by the 'Success health monitor AI agent'.

-   **Version 5.3.8 - October 2025**

    Fixed a defect on script logic used by the 'Success health monitor AI agent'.

-   **Version 5.3.6 - October 2025**

    Fixed a defect on script logic used by the 'Success health monitor AI agent'.

-   **Version 5.3.4 - September 2025 \(Zurich\)**
    -   Chart label end date caused confusion about included dates in filter for product usage and product capability usage pages
    -   Bar Chart width is inconsistent in 6 week health score between Yokohama and Zurich Instances
-   **Version 5.3.2 - September 2025 \(Yokohama\)**
    -   Chart label end date caused confusion about included dates in filter for product usage and product capability usage pages
    -   Bar Chart width is inconsistent in 6 week health score between Yokohama and Zurich Instances
-   **Version 5.3.0 - September 2025 \(Xanadu\)**
    -   Chart label end date caused confusion about included dates in filter for product usage and product capability usage pages
    -   Bar Chart width is inconsistent in 6 week health score between Yokohama and Zurich Instances
-   **Version 5.2.5 - August 2025**
    -   New:
        -   Timeline views on the Engagement record in the Contextual Side-Panel
        -   Engagement hierarchy view to see child engagements
        -   Product Usage tab added to the Engagement page, along with dedicated Product Usage and Product Capability Usage pages
        -   Addition of Calculated Metrics to support Product Usage in Data Context Engine
-   **Version 5.1.5 - August 2025 \(Yokohama\)**
    -   New:
        -   Timeline views on the Engagement record in the Contextual Side-Panel
        -   Engagement hierarchy view to see child engagements
        -   Product Usage tab added to the Engagement page, along with dedicated Product Usage and Product Capability Usage pages
        -   Addition of Calculated Metrics to support Product Usage in Data Context Engine
-   **Version 5.0.4 - August 2025 \(Xanadu\)**

    The ServiceNow Customer Success Management application enables Technology, Media, and Telecom \(TMT\) providers to streamline, automate, and measure critical workflows across the entire enterprise customer journey from onboarding and adoption to renewals. By embedding workflow automation into customer success management, it helps providers improve customer experiences, accelerate time to value, and maximize return on investment. The solution also fosters seamless collaboration among account, sales, and delivery teams, all within the unified ServiceNow platform


