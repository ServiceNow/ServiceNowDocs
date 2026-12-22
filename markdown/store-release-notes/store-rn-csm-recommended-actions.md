---
title: Recommended Actions for Customer Service release notes
description: Version history for the Recommended Actions for Customer Service application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-recommended-actions.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Recommended Actions for Customer Service release notes

Version history for the Recommended Actions for Customer Service application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 33.0.3 - December 2026**

    Fixed: The accessibility issues on the case guidance have been resolved.

-   **Version 33.0.2 - November 2026**

    Fixed: Improved support for multiple contexts in CRM use cases by fixing related issues.

-   **Version 33.0.1 - October 2026**
    -   New:
        -   Actionable guidance is now available for recommended actions in contextual search. Users interacting with the CRM AI Native Workspace can now view and use guidance inputs for emails, work notes, and comments directly within the knowledge base widget when reviewing search results. Action configurations are integrated to support these actions, enabling informed decisions and seamless workflows through Search result mappings.
        -   The search result mapping record in 'Case Context for CRM AI Native Workspace' for the 'Attach Knowledge' widget has been updated with new guidance inputs related to action configurations.
-   **Version 32.0.6 - September 2026**

    New: Recommended actions now support new guidances - "Attach Knowledge" and "Relevant Case" for AI Search results that will surface on CRM workspace.

-   **Version 31.0.2 - April 2026**
    -   New: Introduced relevancy score support for the Case resolution guidance.
    -   Changed: Renamed the app toRecommended Actions for Service.
-   **Version 30.0.1 - August 2025**

    Made improvements to support asynchronous loading of Recommended actions in the CSM/FSM Configurable Workspace.

-   **Version 29.0.1 - May 2025**
    -   Replaced Agent Assist with RA – AI Search on Agent Workspace Case and Interaction pages for zboot customers.
    -   Added Catalog items as a part of search resources.
-   **Version 28.0.0 - February 2025**
    -   New guidances for case, incident, problem and change request.
    -   Added search result mapping records for the case context to map to a default guidance.
-   **Version 26.0.4 - November 2024**

    TI Similarity - RA Guidance setup configurations.

-   **Version 26.0.2 - August 2024**

    Fixes to support active flag configuration for case context.

-   **Version 26.0.1 - May 2024**

    Enabled automatic search for knowledge source for case records.

-   **Version 28.0.1 - December 2023**
    -   Fixed:
        -   Removal of read access to 'Roles' table for Next best action author.
        -   Deletion of system property 'resource generator time out' which is not used any more.
-   **Version 24.0.2 - June 2023**
    -   Fixed:
        -   Minor changes on existing guidances.
        -   Fixed cosmetic changes.
-   **Version 24.0.0 - November 2022**
    -   Added CSM specific OOTB Guidances, Resource Generators for Recommended Actions and Demo Data.
    -   Guidances:
        -   Apply Resolution from solved case
        -   Communicate workaround
        -   Reassign case
        -   Read message to customer
        -   Link a case to existing issue
        -   Link a case to existing Open case
        -   Create Case task
    -   Resource Generator:
        -   Find most read KB Article for Product
        -   Find Matching PRB without workaround
        -   Find Matching PRB with workaround
    -   Demo Data:
        -   Create Rule: When case is of KX1000 and is resolved
-   **Version 23.0.0 - August 2022**

    Recommended Actions for Customer Service provides predefined guidances and recommendation context records tailored for Customer Service. This app also provides workspace configurations that display recommended actions in the contextual side panel without the need for admin configuration.


