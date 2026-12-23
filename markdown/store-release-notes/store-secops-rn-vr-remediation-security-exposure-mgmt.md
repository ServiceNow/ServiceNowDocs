---
title: Remediation for Security Exposure Management release notes
description: Version history for the ServiceNow Remediation for Security Exposure Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-vr-remediation-security-exposure-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Vulnerability Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Remediation for Security Exposure Management release notes

Version history for the ServiceNow® Remediation for Security Exposure Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 31.1.0 - December 2026**
    -   Changed:
        -   In the Security Exposure Management Workspace administration menu, the Remediation task entry is now named Remediation task rules, which matches the rule card name.
        -   When a finding is first created, remediation task rule processing no longer runs an unlink query for each rule that doesn't match, which reduces database work during ingestion.
    -   Fixed:
        -   When remediation task rules use the match-first mode, a vulnerable item that is evaluated again, for example after its configuration item or vulnerability changes or after it's reopened from Closed or Deferred, now stays linked only to the remediation task of its first matching rule. Previously, it could also be linked to a remediation task from a lower-priority rule.
        -   If you reapply remediation task rules while another reapply operation is running, the message now says that remediation task rules are already being reapplied, links to the running operation, and asks you to wait before you try again.
        -   Corrected the error message that appears when a remediation task rule has an invalid Assign remediation tasks by value.
-   **Version 31.0.13 - October 2026**

    Fixed: An issue where re-evaluating remediation task rules didn't unlink findings from its existing remediation task, when the finding no longer matched the rule's conditions.

-   **Version 31.0.12 - September 2026**
    -   Fixed:
        -   Real instance-generated sysids are now used to prevent record conflicts.
        -   The re-evaluate functionality ensures a task is created for each finding rather than only one.
-   **Version 31.0.6 - August 2026**

    Fixed: Security fixes

-   **Version 31.0.3 - July 2026**
    -   Fixed:
        -   Remediation task rules now correctly unlink findings that no longer match the rule's conditions when rules are re-evaluated
        -   Significantly improved the performance of the "Reapply remediation task rules" operation
        -   Remediation task lookups now correctly apply query limits
        -   Configuration records shipped with the product now use valid unique identifiers
-   **Version 31.0.2 - June 2026 \(USEM\)**
    -   Fixed:
        -   Resolved an issue where vulnerable items remained linked to a remediation task after the task's rule conditions no longer matched during a re-evaluate operation.
        -   Improved performance and stability of remediation task lookups by applying a result limit during retrieval queries.
-   **Version 31.0.1 - April 2026**
    -   New:
        -   Remediation tasks in the Security Exposure Management \(SEM\) workspace now map one-to-one with findings for more precise tracking and ownership.
        -   The Admin console now includes a Users and Groups list view for centralized access and role management.
        -   Manual remediation tasks can now be created for remediation orders using "All" selection mode to include all eligible findings at once
        -   AI-powered approver recommendations are now available in the workspace, suggesting approvers based on context \(available to eligible service tiers\).
    -   Changed:
        -   SEM workspace configurations including exception rules, exclusion rules, remediation task rules, rollup calculators, and exception management settings can now be exported to update sets for easier promotion across environments.
        -   System properties in the Security Exposure Management workspace are now modularized for simpler management directly from the Administration console.
        -   The advanced settings page now shows inline success and error notifications when configuration changes are saved or fail.
        -   Approval forms have been updated with cleaner layouts and more consistent field behavior.
        -   Exception management pages have been refreshed with clearer interactions and a more refined visual presentation.
        -   The integrations page now displays an explicit message when an integration is not supported, replacing an ambiguous empty stateIntegration drill-down is now supported in the new integration framework, enabling navigation into integration details from the workspace.
        -   Bulk deferral now validates that selected items are not already deferred before processing, and notifies users when items are excluded.
    -   Fixed:
        -   Delegated approvers can now correctly view vulnerability items assigned to them, resolving a security constraint that previously blocked access.
        -   The New Risk Rule form no longer pre-fills with values from a previously viewed rule.
        -   The "Approve/Reject" button is no longer incorrectly disabled during approval or rejection actions.
        -   Approval level records now display the full set of approver field choices after upgrading to v30.
        -   Now Assist approval recommendations now display correctly in dark mode.
        -   Drag-and-drop interactions now work correctly across all supported workspace views.
        -   Custom columns can once again be added to the grouping criteria of remediation task rules.
        -   The Condition field in remediation task rules no longer refreshes on every keystroke, improving the rule authoring experience.
        -   The "Applies to" column filter in the USEM administration page now correctly filters tag-type fields.
        -   A security vulnerability in query handling has been resolved.
        -   Multiple layout, spacing, and field visibility issues across administration forms have been corrected.
        -   Messaging, button states, and read-only enforcement in administration rule forms now behave consistently regardless of the user's role.
-   **Version 30.2.0 - January 2026**
    -   **Note:** This app version is intended for Unified Security Exposure Management \(USEM\), a significant architectural upgrade to the Vulnerability Response applications. If you are currently using Vulnerability Response and upgrading to USEM for the first time, you must use the Migration assistant for Unified Security Exposure Management to ensure a safe and successful upgrade. If you do not intend to upgrade to USEM, please select a version below 30.x when installing or upgrading.

    -   The Remediation for Security Exposure Management application enables security teams to efficiently group and manage exposure findings across all Unified Security Exposure Management \(USEM\) applications into remediation tasks.
    -   Tasks can be created manually or automatically usingRemediation Task Rules—all defined centrally in theAdmin Console within the Security Exposure Management \(SEM\) Workspace. This ensures consistent remediation workflows across infrastructure, application, container, and configuration compliance exposures.

**Parent Topic:**[ServiceNow Store - Vulnerability Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-vr.md)

