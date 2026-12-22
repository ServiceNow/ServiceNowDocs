---
title: Customer Household Data Model release notes
description: Version history for the ServiceNow Customer Household Data Model application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-customer-household-data-model.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Household Data Model release notes

Version history for the ServiceNow® Customer Household Data Model application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 2.6.0 - December 2026**
    -   New:
        -   HouseHoldUtils is sandbox-callable again. Releases 2.4.1 and 2.5.0 shipped it as not callable, so Query rules and Dynamic Filters that use it \(for example, Sold Products\) did not work correctly.
        -   Household form related lists are restored for installs without Install Base.
        -   Security enhancements
-   **Version 2.5.0 - September 2026**
    -   New:
        -   Admins can now assign multiple roles to users during onboarding. This streamlines user setup by allowing role selection in a single workflow.
        -   Users can reset their passwords via email link. The password reset process now supports secure email-based recovery.
    -   Changed:
        -   The user profile interface now displays assigned roles more clearly. Role information is shown in a dedicated section for easier review.
        -   Onboarding workflow has been updated to include role selection. The process now prompts admins to choose roles before completing user creation.
    -   Fixed:
        -   Duplicate user records have been resolved. The system now prevents creation of users with identical email addresses.
        -   Role assignment errors during onboarding have been corrected. Users now consistently receive the roles selected by admins.
        -   Password reset emails now send reliably. Users requesting password resets receive email links without delay.
-   **Version 2.3.0 - September 2026**
    -   Changed: Java compile version updated to Java 21
    -   Fixed: Performance improvement on Manage Hosuehold Member on Consumer Portal
-   **Version 2.2.4 - September 2026**

    Fixed: Security enhancements

-   **Version 2.2.1 - May 2026**

    Defect fixes

-   **Version 2.1.0 - April 2026**

    Fixed: Defect fixes.

-   **Version 2.0.6 - March 2026**
    -   Customer Household Data Model provides a structured foundation for representing households as logical groupings of individual consumers. It enables organizations to create households, define household members, and establish relationships between members providing a comprehensive representation of household structure.
    -   By providing a consolidated view of household dynamics, the application empowers service teams to deliver more personalized, coordinated, and efficient support. It enhances visibility into shared services, improves case handling across related customers, and drives better customer outcomes through contextual awareness.

**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

