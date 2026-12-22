---
title: Case Playbook for Onboarding release notes
description: Version history for the Customer Service Management Case Playbook for Onboarding on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-case-playbook-onboarding.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Case Playbook for Onboarding release notes

Version history for the Customer Service Management Case Playbook for Onboarding on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 8.5.0 - December 2026**

    Fixed: Customer rejection or agent Change Solution now restarts the Resolve stage, so a new solution can be proposed and the customer is notified again. The closed email is sent once instead of twice when "Onboarding Playbook with Self Service" is configured

-   **Version 8.4.0 - September 2026**
    -   CSM &amp; Onboarding Improvements
    -   Overview: Defect fixes around performance enhancements, permission fixes, and internationalization updates across Onboarding Case Management.
        -   Fixed role inheritance: csm\_admin now properly includes sn\_onboarding.admin permissions
        -   Improved query performance in Complaint Handling utilities with result set limits on existence checks
        -   Optimized Auto Create Checklist Items business rule to reduce latency during Onboarding Request creation
        -   Fixed redundant StateFlow computation in case completion validation
        -   Resolved duplicate code in PAD version detection utilities
        -   Fixed hardcoded UI strings in CSM Configurable Workspace to support internationalization
-   **Version 8.3.0 - June 2026**

    Fixed: Security enhancements to query access controls for Onboarding Case

-   **Version 8.2.0 - March 2026**

    Changed: Enabled a single user to seamlessly act as either a B2B Contact or a B2C Consumer in Onboarding Cases based on the portal they access \(CSM or CSP\).

-   **Version 8.1.0 - December 2025**
    -   New: Contains new granular admin roles.
    -   Fixed: Contains minor security defect fixes.
-   **Version 8.0.1 - August 2025**

    Contains minor bug fixes.

-   **Version 7.2.0 - February 2025**

    This version of Case Playbook for Onboarding includes minor bug fixes.

-   **Version 7.1.1 - September 2024**
    -   Minor security improvements
    -   Minor bug fixes
-   **Version 7.1.0 - May 2024**

    This version of Case Playbook for Onboarding includes support for the Unified Consumer role.

-   **Version 7.0.2 - March 2024**

    Minor security improvements and other fixes.

-   **Version 7.0.1 - February 2024**

    This version includes changes to the Case Playbook for Onboarding with a new Process Automation Designer, exposing areas of the onboarding process that require customer interaction on the Customer Service Management Portal.

-   **Version 6.1.0 - November 2023**
    -   This version of Case Playbook for Onboarding includes improvements to the process page variants. Changes include:
        -   Added support for the Email tab in the Activity Stream.
        -   Support for email templates on Process Page templates and variants in the contextual side panel.
        -   Support for customization of the start and end states of the approval flow.
-   **Version 6.0.0 - August 2023**

    This version of Playbooks for Customer Service Management includes improvements to the process page variants. Changes include:

    -   Ability to add optional activities
    -   Edit case details in playbooks
-   **Version 5.0.1 - June 2023**

    Fixed: This version of Playbooks for Customer Service Management includes minor fixes to the View Details action on process-based page templates and page variants in CSM Configurable Workspace, including:

    -   Improved saving experience on reference fields within the View Details modal.
    -   Increased View Details modal window.
-   **Version 5.0.0 - May 2023**

    This Case Playbook for Onboarding version includes a process-based page variant that you can activate and use with the onboarding case type in CSM Configurable Workspace. This page includes a horizontal stage picker at the top of the record that provides an end-to-end view of the onboarding process. This page also displays the related list tabs in the Dynamic Related Records component in the contextual side panel and displays account and contact information on the left panel. Agents can create tasks as needed as well as view and update case details.

-   **Version 4.2.0 - February 2023**

    Changed: This release includes minor changes to support executing process definitions on flow engine instead of the process automation designer engine, Next Experience UI changes on the mobile app, demo data for service definitions, and Minor fixes.

-   **Version 4.1.0 - November 2022**
    -   This version of the Case Playbook for Onboarding store app includes changes to support the new record pages included in Playbooks for Customer Service Management v2.1.0 or a later version.
    -   Note that this version of the store app requires updating to CSM Configurable Workspace v23.0.5 or a later version.
-   **Version 4.0.3 - February 2022**
    -   Changed:
        -   Changed highlighted value colors for priority field
        -   Modal header, help text, and labels on case type selector changed to sentence case
        -   Response template: highlight text color changed
        -   Minor changes to activity titles
        -   Fixed minor issue with De-escalate Case declarative action
        -   Added ServiceNow as the application vendor
        -   Minor localization fixes
-   **Version 3.0.5 - July 2021**
    -   Changed:
        -   New refined PAD process created for onboarding case which optimizes the activity cards and removes any redundant cards.
        -   Update to the out-of-box record producer which provides the ability to add in the additional member data. Onboarding Playbook displayed in focused view which enables agents to view one activity at a time and gives them more real estate to work on the task.
        -   Onboarding Playbook displayed in Compact mode which enables agents to complete the Playbook in the contextual side panel. Playbook-specific Dynamic Related Records available in the contextual side panel so agents can quickly view related records without switching tabs.
        -   Activity stream and ribbon available in the contextual side panel so that agents can access information without leaving the playbook focus area.
-   **Version 2.0.1 - January 2021**

    New: Enables support for Playbook in CSM Configurable Workspace. Agents can use the simplified Playbook UI experience in Workspace to update records and complete tasks across multiple workflow activities.

-   **Version 1.0.5 - December 2020**

    Changed: Replaced the mailinator.com domain with example.com in the application demo data.

-   **Version 1.0.1 - July 2020**

    New: Use the Case Playbook for Onboarding to manage the process for taking on new customers or enrolling customers for new products. This playbook provides an end-to-end life cycle for the tasks performed during the onboarding process from initiation to completion.


**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

