---
title: Meeting Scheduler Plus release notes
description: Version history for the ServiceNow Meeting Scheduler Plus application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-tmt-meeting-scheduler-plus.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Telecommunications Service Management version history release notes, ServiceNow Store version history release notes]
---

# Meeting Scheduler Plus release notes

Version history for the ServiceNow® Meeting Scheduler Plus application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.20.0 - December 2026 \(Brazil\)**

    Chart legend labels in the Executive Portfolio now display correctly when text spacing is increased, and axis labels are no longer clipped in Portfolio overview and Financials. The legend maximum item width has been widened to 400 for improved accessibility.

-   **Version 1.10.0 - December 2026 \(Zurich\)**
    -   New:
        -   PAR Versioning enables full version history and restore actions for Product Adoption Roadmaps. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records, with each version tracked in a dedicated version history. The UI provides a "Reverted to this" action, and version lists display all available versions. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control allows independent role assignment for Use Case tables. Admins can now assign read, write, and delete permissions specifically for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   PAR Version auto-refresh updates the Kanban board in real time. The PAR Kanban board now automatically refreshes to reflect the latest version status after changes, ensuring users always see current information.
        -   Customer Discovery Hub introduces governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can now create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage are now available for all new Customer Discovery Hub tables. Viewer, writer, and delete roles are provided out of the box, with full access control and query range enforcement for compliance.
        -   Validation logic is extensible via a customer-editable script include. Customers can override specific out-of-box validation methods without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms have been updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   Use Case role containment chains and UI surfaces have been revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
        -   PAR Version auto-refreshes on Kanban board updates. The Kanban board now automatically refreshes the displayed PAR Version when status changes occur, ensuring users see the latest version without manual reload.
        -   PAR Versioning UI and workspace have been enhanced. The workspace view now displays current and historical versions, supports modal dialogs for revert actions, and updates activity streams. Related lists and form layouts have been revised for clarity and usability.
-   **Version 1.0.4 - October 2026**

    Meeting Scheduler Plus extends the meeting management experience with structured agenda and follow-up tracking. Customer Success Managers can now plan, track, and triage every aspect of a customer meeting — before, during, and after — without losing context between sessions. This release replaces the freeform agenda text field with per-item records, and introduces a dedicated capture layer for unresolved follow-ups so nothing falls through the cracks post-meeting.


**Parent Topic:**[ServiceNow Store - Telecommunications Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-telecom-highlight.md)

