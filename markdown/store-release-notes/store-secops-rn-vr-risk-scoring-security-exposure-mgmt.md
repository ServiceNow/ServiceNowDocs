---
title: Risk Scoring for Security Exposure Management release notes
description: Version history for the ServiceNow Risk Scoring for Security Exposure Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-vr-risk-scoring-security-exposure-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Vulnerability Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Risk Scoring for Security Exposure Management release notes

Version history for the ServiceNow® Risk Scoring for Security Exposure Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 30.1.10 - December 2026**
    -   Fixed:
        -   An issue where risk scores could be calculated before classification rules ran, when both target the same table. Classification now completes first, so risk scores use the correct classification values.
        -   An issue where a classification rule using a script to set the classification and classification type left both fields empty. The scripted values are now retained.
        -   For improved security, access controls are now enforced when the conditions of calculator rules are reapplied.
        -   Improved the risk score calculation performance by reducing repeated lookups of calculator configuration.
        -   An issue where the Reapply Risk Calculators job always reported 0 items processed.
-   **Version 30.1.9 - September 2026**
    -   Fixed:
        -   An issue where risk score calculations could fail for findings evaluated against a basic filter condition.
        -   An issue where classification rule, classification, and classification type were not synced correctly when new third-party vulnerability entries were created.
        -   Reduced excessive, unnecessary log output generated during risk score calculations when weight configuration was missing for a table.
-   **Version 30.1.5 - June 2026**

    Fixed: Resolved an issue where remediation tasks were not assigned the correct risk rating based on the configured weights. Risk ratings on the Vulnerability table now accurately reflect the configured weight settings.

-   **Version 30.1.4 - March 2026**

    Fixed: Moved the Run Severity Calculator background job and related scripts to the Vulnerability Response application, removing the Security Support Common dependency from Risk Scoring in the Security Exposure Management application.

-   **Version 30.1.3 - January 2026**
    -   **Note:** This app version is intended for Unified Security Exposure Management \(USEM\), a significant architectural upgrade to the Vulnerability Response applications. If you are currently using Vulnerability Response and upgrading to USEM for the first time, you must use the Migration assistant for Unified Security Exposure Management to ensure a safe and successful upgrade. If you do not intend to upgrade to USEM, please select a version below 30.x when installing or upgrading.

    -   The Risk Scoring for Security Exposure Management application delivers unified risk scoring capabilities across all Unified Security Exposure Management \(USEM\) applications.
    -   Administrators can define Risk Calculators and Risk Rules in the Security Exposure Management \(SEM\) Workspace to consistently evaluate exposure findings based on configurable factors. Risk scoring can be configured across infrastructure, application, container, and configuration compliance findings to ensure consistent prioritisation.
    -   With Risk Rollup Calculators, scores can be aggregated from individual findings to higher-level entities, such as Remediation Tasks, Assets, Vulnerability Items, and Configuration Tests, providing teams with a clear view of risk at every level.

**Parent Topic:**[ServiceNow Store - Vulnerability Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-vr.md)

