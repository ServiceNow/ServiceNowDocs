---
title: Lead Management Data Model release notes
description: Version history for the Lead Management Data Model application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-som-lead-mgmt-data-model.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 5
breadcrumb: [ServiceNow Store - Sales Customer Relationship Management version history release notes, ServiceNow Store version history release notes]
---

# Lead Management Data Model release notes

Version history for the Lead Management Data Model application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 6.7.2 - December 2026 \(Australia\)**
    -   Changed:
        -   Lead search lookup shows more detail. Earlier in CRM Workspace Lead seach lookup only showed the Lead Number. Now it shows Number, First Name, Last Name, and Short Description. You can search, filter, and sort on these columns, so leads with similar names are easier to tell apart.
        -   Sales Ops users can see Priority Activities. Users with the lead\_viewer role, such as Sales Ops, can now see and use Priority Activities on a lead. Before, only sales agents with lead write access could.
        -   Warning when a lead is qualified in platform view. Changing a lead's stage to Qualified in the platform \(classic\) form now shows a warning to use the Workspace for qualification. Workspace already guided users through the conversion flow, and it hasn't changed.
    -   Fixed:
        -   Converting a lead into an existing opportunity dropped the lead's line items. The opportunity kept only its original line items and its amount didn't change, even though the lead showed as Qualified. The lead's line items are now added to the opportunity alongside its existing ones, and the amount updates.
        -   Create Task on a lead mishandled the "^" character in Short description. Any text after a "^" was dropped, and could even set fields that aren't on the form, such as Priority. The short description is now saved exactly as typed.
        -   Error messages appeared behind the Create Lead dialog instead of in it. Errors now show inside the dialog, making the cause readable to the user.
-   **Version 6.7.0 - November 2026 \(Australia\)**
    -   New:
        -   Lead Line card now available in Lead Line record pages - Users can view the same lead line carousal card within individual lead line records, providing consistent information display across lead management screens in the Sales CRM Mobile.
        -   Sales CRM mobile users can now view Lead's CRM Touchpoint details directly in the mobile app - The Touchpoint record view displays the details, including title, associated records \(Account, Contact, Lead, Opportunity\) with navigation, owner, due date, description, priority, primary channel, state, category, and type. Activities are shown with default behavior, and the record view is available in offline mode.
    -   Removed: Unused lead line cards removed from Lead Line record pages. Only relevant carousal cards are now displayed, streamlining the user interface.
-   **Version 6.6.0 - November 2026 \(Zurich\)**
    -   New:
        -   Lead Line card now available in Lead Line record pages - Users can view the same lead line carousal card within individual lead line records, providing consistent information display across lead management screens in the Sales CRM Mobile.
        -   Sales CRM mobile users can now view Lead's CRM Touchpoint details directly in the mobile app - The Touchpoint record view displays the details, including title, associated records \(Account, Contact, Lead, Opportunity\) with navigation, owner, due date, description, priority, primary channel, state, category, and type. Activities are shown with default behavior, and the record view is available in offline mode.
    -   Removed: Unused lead line cards removed from Lead Line record pages. Only relevant carousal cards are now displayed, streamlining the user interface.
-   **Version 6.5.0 - September 2026 \(Australia\)**
    -   New:
        -   Lead management is now available in the Sales CRM Mobile app, with dedicated list and record views for leads, lead lines, lead tasks, and lead meetings, plus quick access to lead tasks from the home page.
        -   Product offering lookups in lead lines and catalog now support an extended product lifecycle, surfacing offerings in In Test and Staged status additionally.
    -   Changed: Leads created from an Account are now automatically pre-filled with additional Account details, including Industry, when that information isn't supplied at creation.
    -   Fixed: Fixed minor issues in 'Convert Lead to Consumer' workflow.
-   **Version 6.4.0 - September 2026 \(Zurich\)**
    -   New:
        -   Lead management is now available in the Sales CRM Mobile app, with dedicated list and record views for leads, lead lines, lead tasks, and lead meetings, plus quick access to lead tasks from the home page.
        -   Product offering lookups in lead lines and catalog now support an extended product lifecycle, surfacing offerings in In Test and Staged status additionally.
    -   Changed: Leads created from an Account are now automatically pre-filled with additional Account details, including Industry, when that information isn't supplied at creation.
    -   Fixed: Fixed minor issues in 'Convert Lead to Consumer' workflow.
-   **Version 6.3.0 - August 2026 \(Australia\)**

    New: Lead apps now support Fluent compatibility. Lead applications have been converted to use Fluent, enabling seamless integration and improved interoperability with August environments.

-   **Version 6.2.0 - August 2026 \(Zurich\)**
    -   New: Lead management applications now support the Fluent framework. The lead management bundle has been converted to use the ServiceNow SDK \(Fluent\), enabling a modernized development experience and improved extensibility for lead-related applications.
    -   Changed: Minor UX enhancement: the Lead workspace page now renders with a consistent UI, free of grey padding.
-   **Version 6.1.0 - July 2026**
    -   New: Introduced AI Search Indexed Sources for Lead table.
    -   Fixed: Minor defect fixes.
-   **Version 6.0.0 - June 2026**
    -   This release includes:
        1.  CRM touchpoints and meetings support within the Lead record, aligning Lead Management with the broader CRM engagement model. Agents can now log, view, and schedule interactions directly from a lead without navigating away.
        2.  Minor security enhancement and accessibility improvements.
-   **Version 5.2.0 - April 2026**

    This release includes: Gain insight into customer interactions by monitoring Lead Tasks in relation to CRM Touchpoints.

-   **Version 5.1.0 - March 2026**

    New: Minor product improvements.

-   **Version 5.0.1 - December 2025**

    Optimizing Lead Management for Sales Territory Management with other minor product improvements.

-   **Version 4.0.1 - August 2025**

    New changes in this release: Performance improvements along with minor product improvements.

-   **Version 4.0.0 - May 2025**

    New changes in this release: Security fixes along with minor product improvements.

-   **Version 3.0.0 - February 2025**
    -   REST APIs for Lead Management provide support to:
        -   Integrate lead management with external applications and websites.
        -   Create and modify leads and lead line items from applications like marketing automation systems.
        -   Retrieve leads and lead line items from your ServiceNow\[var.company-no-reg-tm\] instance.
-   **Version 2.0.0 - November 2024**

    Changed: Along with the existing features on lead, we have fixed minor bugs as part of this release.

-   **Version 1.0.0 - August 2024**
    -   Lead Management is a net new application being released as part of the Sales and Order Management suite. It allows customers to store, manage, and track prospective customer information. Sales agents can record all interactions with customers during the lead nurturing phase. When significant interest is detected, the application enables sales agents to convert leads into customer records and opportunities.
    -   The Lead Management data model plugin includes all the tables required for storing and organizing the information related to leads or prospective customers.

**Parent Topic:**[ServiceNow Store - Sales Customer Relationship Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-sales-order-management-highlights.md)

