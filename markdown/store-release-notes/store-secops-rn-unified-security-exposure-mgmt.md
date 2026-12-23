---
title: Unified Security Exposure Management release notes
description: Version history for the ServiceNow Unified Security Exposure Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-unified-security-exposure-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Security Operations Shared apps version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Unified Security Exposure Management release notes

Version history for the ServiceNow® Unified Security Exposure Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 31.3.3 - December 2026 \(USEM\)**
    -   Fixed:
        -   To identify whether an install has finished, the Migration assistant now displays when the plugin list was last refreshed, next to the refresh icon.
        -   Locked plugins in the Migration assistant's Upgrade step now show a tooltip that explains why they are locked and what unlocks them.
        -   The dialog shown after the USEM migration completes doesn't show two close buttons now.
-   **Version 31.3.1 - September 2026**
    -   New:
        -   Improved the quality and clarity of exception guidance text, with validated example scripts across workflow actions.
        -   Enhanced exception management to support more generalized, flexible workflows.
    -   Fixed: An excessive volume of warning messages during test results ingestion.
-   **Version 31.2.0 - June 2026**
    -   New:
        -   Added a warning in the upgrade tool alerting administrators that upgrade duration may be significantly longer when Configuration Compliance test results exceed 30 million records.
        -   Extended the ability for remediation owners to create remediation tasks directly from the list page in the Security Exposure Management \(SEM\) workspace, bringing this capability in line with the Remediation View page and IT Remediation workspace.
-   **Version 31.0.2 - April 2026**
    -   Changed: Migration state is now detected using a data-based check for more reliable accuracy during active migrations.
    -   Fixed: Non-admin users are now correctly directed to the Security Exposure Management Workspace instead of the Migration Assistant during an active migration.
-   **Version 30.2.7 - January 2026**
    -   **Note:** This app version is intended for Unified Security Exposure Management \(USEM\), a significant architectural upgrade to the Vulnerability Response applications. If you are currently using Vulnerability Response and upgrading to USEM for the first time, you must use the Migration assistant for Unified Security Exposure Management to ensure a safe and successful upgrade. If you do not intend to upgrade to USEM, please select a version below 30.x when installing or upgrading.

    -   Unified Security Exposure Management \(USEM\) is ServiceNow’s next-generation platform that unifies vulnerabilities, misconfigurations and other exposures across infrastructure, applications, containers, and cloud resources into a single, consistent architecture. USEM delivers a modernized Security Exposure Management Workspace, standardized data models, modularized remediation workflows, and a richer, role-based user experience for analysts, remediation owners, admins, and service owners.
    -   With USEM, organizations gain consolidated visibility, improved prioritization, and faster remediation through unified persona views, enhanced analytics, and streamlined configuration capabilities. USEM brings stronger alignment across all exposure types for consistent orchestration and remediation.

**Parent Topic:**[ServiceNow Store - Security Operations Shared apps version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-shared.md)

