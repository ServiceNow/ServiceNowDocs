---
title: Customer Discovery Hub release notes
description: Version history for the ServiceNow Customer Discovery Hub application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-tmt-customer-discovery-hub.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 5
breadcrumb: [ServiceNow Store - Technology Provider Service Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Discovery Hub release notes

Version history for the ServiceNow® Customer Discovery Hub application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.20.0 - December 2026 \(Brazil\)**

    Chart legend labels in the Executive Portfolio now display correctly when text spacing is increased, and axis labels are no longer clipped. The legend maximum item width has been widened to 400 pixels, improving accessibility and readability in Portfolio overview and Financials screens.

-   **Version 1.10.0 - December 2026 \(Zurich\)**
    -   New:
        -   PAR Versioning enables full version history and restore actions for Product Adoption Roadmaps. Users can now publish, view, and revert to previous versions of Product Adoption Roadmap records, with each version tracked in a dedicated version history. The UI provides a "Reverted to this" action, and version lists display all available versions. Versioning is enforced via granular access controls, and admins can manage permissions independently for each Use Case table.
        -   Granular Use Case access control allows independent role assignment for Use Case tables. Admins can now assign read, write, and delete permissions specifically for Base Use Case, Supported Use Case, and Use Case Solution Map tables, decoupling these from broader capability roles. Audit logging and bulk role assignment are supported for streamlined administration.
        -   PAR Version auto-refresh updates the Kanban board in real time. The PAR Kanban board now automatically refreshes to reflect the latest version status after changes, ensuring users always see current information.
        -   Customer Discovery Hub introduces governed lifecycle management for business challenges, needs, expectations, and use cases. Customers can now create, qualify, and publish Business Challenges, Business Needs, Business Expectations, and Customer Use Cases anchored to their customer relationships. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Customer Use Cases can be mapped to product capabilities and published for broader visibility.
        -   Role-based access control and query range coverage are now available for all new Customer Discovery Hub tables. Viewer, writer, and delete roles are provided by default, with full access control and query range enforcement for compliance.
        -   Validation logic is extensible via a customer-editable script include. Customers can override specific out-of-box validation methods without modifying platform code.
    -   Changed:
        -   PAR Versioning UI and workspace forms have been updated for improved clarity and workflow. The workspace view now restricts related lists to PAR Version records, and form layouts have been revised for easier navigation and visibility of version history. Confirmation dialogs and audit notes are provided for revert actions.
        -   Use Case role containment chains and UI surfaces have been revised to reference new granular roles. All business rules and ACLs now enforce access based solely on the new Use Case role family, with UI hints and tooltips added for administrators.
-   **Version 1.5.1 - October 2026 \(Brazil\)**

    No new features or behavior changes are introduced in this release.

-   **Version 1.3.4 - October 2026 \(Australia\)**

    No new features or behavior changes are introduced in this release.

-   **Version 1.1.16 - October 2026 \(Zurich\)**

    No new features are released.

-   **Version 1.3.3 - September 2026 \(Australia\)**

    No new features in this release.

-   **Version 1.1.15 - September 2026 \(Zurich\)**

    No new features in this release.

-   **Version 1.2.11 - August 2026 \(Australia\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 1.1.8 - August 2026 \(Zurich\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 1.0.8 - August 2026 \(Yokohama\)**

    This application is included in the August 2026 A bundle as part of the coordinated TMT Service Management Bundle release. All existing functionality remains fully operational and consistent with the prior release.

-   **Version 1.2.2 - July 2026 \(Australia\)**
    -   This is the initial release of the Customer Discovery Hub app.
    -   Introduces Business Challenge, Business Need, Business Expectation, and Customer Use Case as governed,  lifecycle-managed records anchored to the customer relationship. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Business Expectations pre-populate from  their parent Business Need. Customer Use Cases can be published and mapped to product capabilities from the Product Capability Core app via the Use Case to Products and Capabilities relationship. Three roles \(viewer, writer, delete\) with full ACL and Cobalt Raven query range coverage ship out of the box. Validation logic is extensible via a customer-editable script include that overrides specific OOB methods without modifying platform code.
-   **Version 1.1.2 - July 2026 \(Zurich\)**
    -   This is the initial release of the Customer Discovery Hub app.
    -   Introduces Business Challenge, Business Need, Business Expectation, and Customer Use Case as governed,  lifecycle-managed records anchored to the customer relationship. Qualifying a Business Challenge automatically creates a linked Business Need in Draft state. Business Expectations pre-populate from  their parent Business Need. Customer Use Cases can be published and mapped to product capabilities from the Product Capability Core app via the Use Case to Products and Capabilities relationship. Three roles \(viewer, writer, delete\) with full ACL and Cobalt Raven query range coverage ship out of the box. Validation logic is extensible via a customer-editable script include that overrides specific OOB methods without modifying platform code.
-   **Version 1.0.2 - July 2026 \(Yokohama\)**

    Customer Discovery Hub centralizes the business intelligence gathered during customer discovery —Business Challenges, Business Needs, Business Expectations, and Customer Use Cases — in a structured, lifecycle-managed repository on the ServiceNow platform. It bridges the gap between pre-sales discovery and post-sales Customer Success by making customer intent data available across teams without manual handoff. Each record type follows a governed state machine anchored to a Lead, Opportunity, or Engagement, ensuring full traceability to the customer relationship. Customer Use Cases can be mapped directly to product capabilities from the Product Capability Core app, enabling teams to track which customer use cases are addressed by which products and capabilities.


**Parent Topic:**[ServiceNow Store - Technology Provider Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-tech-highlights.md)

