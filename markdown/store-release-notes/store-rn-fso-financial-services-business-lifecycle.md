---
title: Financial Services Business Lifecycle release notes
description: Version history for the Financial Services Business Lifecycle application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fso-financial-services-business-lifecycle.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Financial Services version history release notes, ServiceNow Store version history release notes]
---

# Financial Services Business Lifecycle release notes

Version history for the Financial Services Business Lifecycle application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 4.2.2 - December 2026 \(Australia\)**

    Fixed: Fixed the Business Lifecycle Operation so the National ID field is no longer required when creating a contact. That field was intentionally removed earlier, but the Create Contact form still enforced it. Users can now create contacts without being blocked by a field that no longer exists.

-   **Version 4.2.1 - November 2026**

    Fixed: The Manager role inherits the Performance Analytics viewer role again, so managers can see the analytics dashboards. The role-inheritance link that was empty after installation is now restored.

-   **Version 4.1.1 - September 2026**

    Changed: Updated internal application components to support ongoing platform enhancements

-   **Version 3.8.2 - August 2026**

    Changed: Updated internal application components to support ongoing platform enhancements

-   **Version 3.7.0 - April 2026**

    Updated: FSO now uses the native CSM Case Type Selector with Agent and User Criteria support, replacing custom extension logic and legacy components to reduce maintenance overhead and standardize case type handling across all user types.

-   **Version 3.6.0 - March 2026**

    Updated: Updated the read-only option to 'Strict Read Only' for read-only fields

-   **Version 3.4.1 - August 2025**

    Changed: Included additional translations to support localization for Q4.

-   **Version 3.3.0 - November 2024**

    New: Added scope flow executor role to subflows.

-   **Version 3.2.1 - August 2024**

    Fixed label in the playbook activity.

-   **Version 3.2.0 - May 2024**
    -   New:
        -   Migrated data from FSO service category \(sn\_bom\_service\_definition\_category\) table to CSM service category\(sn\_csm\_case\_types\_service\_category\) and relationship tables
        -   Added new menus for Next experience dashboard
    -   Changed: Modified configuration for localization support
-   **Version 3.1.0 - February 2024**
    -   Changed:
        -   Migrated the landing pages to UIB layout 3.0
        -   Upgraded snc-app-parent version to 5.1.0.16
        -   Modified configuration for localization support
-   **Version 2.3.1 - May 2023**

    New: Added localization changes.

-   **Version 2.3.0 - February 2023**
    -   Changed:
        -   Updated contributor roles
        -   Updated UI Actions for case
-   **Version 2.2.0 - November 2022**
    -   New: Added business location functionality
    -   Fixed: Fixed dark theme issues
-   **Version 2.1.0 - August 2022**

    New: Added configuration for document signing with integration to Document Template

-   **Version 2.0.1 - May 2022**
    -   New:
        -   Security-related additions
        -   Added decision table for defining document rules
    -   Changed: Updated Flows and Process automation designer to use "Document Processor" actions and activity definitions for document verification
    -   Fixed: Added icon for all catalog items
    -   Removed:
        -   Removed inbound/outbound document creation actions and activity definitions for flows and Process automation
        -   Removed "Financial Services Document Management" plugin dependency
-   **Version 1.0.3 - August 2021**

    Financial Services Business Lifecycle enables financial institutions to shorten their time-to-revenue for new accounts and respond to events that affect account contacts and KYC over time. With an intelligent workflow that includes rulesets, playbooks, and agent workspaces, each team member can deliver an efficient, consistent, and compliant experience.


