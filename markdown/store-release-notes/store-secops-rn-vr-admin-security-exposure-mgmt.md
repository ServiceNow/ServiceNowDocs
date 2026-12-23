---
title: Administration for Security Exposure Management release notes
description: Version history for the ServiceNow Administration for Security Exposure Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-vr-admin-security-exposure-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Vulnerability Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Administration for Security Exposure Management release notes

Version history for the ServiceNow® Administration for Security Exposure Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 30.9.0 - December 2026**
    -   New: Assignment Group changes now trigger automatic recalculation of Remediation Target Date. When a Finding is assigned to an Assignment Group for the first time or reassigned to a different group, the system automatically resets the Remediation Target Date based on the current Risk Rating. This recalculation is configurable and disabled by default, and all activity is recorded in the audit log.
    -   Fixed:
        -   New findings covered by a remediation target rule that uses the "Recalculate from risk change date and always set to earliest target date" method now get a remediation target date. They no longer show a false "Target Missed" status.
        -   The remediation target date is now set correctly when a vulnerable item's risk rating changes and a matching remediation target rule with recalculation enabled applies. The date is no longer left empty with an "Approaching Target" status, and items already in that state are corrected after upgrade.
        -   Deleting a remediation target rule in the UI no longer leaves it active until the next reapply finishes. Updates to findings now recompute the remediation target as expected.
        -   Closed vulnerable items no longer show an in-flight remediation status. The status stays accurate when items are closed.
        -   Remediation target dates are no longer one hour off when the target period crosses a daylight saving time change.
        -   When assignment rules are reapplied, findings whose rule no longer matches now keep their assignment group and have the assignment rule cleared. They no longer end up with their previous team and a blank rule.
        -   Reapplying assignment rules now splits the work into batches of the configured size. Vulnerable item number ranges are compared correctly, so jobs no longer process far more records than expected and no longer run for hours.
        -   Rollup risk score jobs no longer fail on very large data volumes.
        -   Task rollup rules now show their "Applies to" values after the USEM migration, so rollup scores are displayed as expected.
        -   Strengthened access controls so that statistics and aggregate queries on administration data respect each user's report-view permissions.
-   **Version 30.6.9 - November 2026**
    -   Fixed:
        -   Improved data ingestion performance by eliminating repeated metadata lookups during finding processing, significantly reducing database load for large imports.
        -   Improved access control for remediation target rules: rule conditions are now evaluated with query access controls enforced, so rules can only affect records their author is permitted to filter on.
        -   Updated access controls so that summary counts in the administration experience correctly honor report-level permissions.
        -   Fixed script errors that were logged to the system log during application installation and activation.
-   **Version 30.7.1 - October 2026**

    Fixed: For large environments processing high volumes of EPSS score updates, improved the NVD synchronization performance and reduced sync run times.

-   **Version 30.6.6 - September 2026**
    -   Fixed:
        -   Filtering on the re-apply column in CI look-up rules returns the expected results.
        -   Users on the Yokohama release are able to create or update assignment rules.
        -   Migrating from non-USEM to USEM does not cause errors when rolling down solutions to vulnerable items.
        -   Remediation target date is calculated as expected when a vulnerable item's risk rating is escalated from "None" with no previous remediation target date.
-   **Version 30.5.7 - August 2026**

    Fixed: Fixed an issue where Remediation Roll-up Calculators with custom script logic would fail when executed across multiple application scopes. Roll-up calculations now execute correctly regardless of scope.

-   **Version 30.5.3 - July 2026**

    Fixed: Resolved an issue where the remediation target date for vulnerable items in a Deferred state was lost when the items were re-detected.

-   **Version 30.5.0 - June 2026**
    -   Fixed:
        1.  Resolved an issue where assignment rules could be created without completing all mandatory fields, ensuring validation is enforced during rule creation.
        2.  Resolved a duplicate key error caused by a script conflict that prevented records from being inserted.
        3.  Resolved an issue in Configuration Compliance where the time-to-remediate evaluation was not accounting for the configured TTR start date field when reapplying remediation target rules.
-   **Version 30.2.1 - April 2026**

    Minor enhancements.

-   **Version 30.1.5 - March 2026**

    Fixed: Moved "Run severity calculator after vuln entry promotion" scheduled job to Vulnerability Response application to remove Security Support Common dependency from Risk Scoring for Security Exposure Management application.

-   **Version 30.1.4 - January 2026**
    -   **Note:** This app version is intended for Unified Security Exposure Management \(USEM\), a significant architectural upgrade to the Vulnerability Response applications. If you are currently using Vulnerability Response and upgrading to USEM for the first time, you must use the Migration assistant for Unified Security Exposure Management to ensure a safe and successful upgrade. If you do not intend to upgrade to USEM, please select a version below 30.x when installing or upgrading.

    -   The Administration for Security Exposure Management application provides a unified administrative experience across all Unified Security Exposure Management \(USEM\) applications.
    -   It introduces the Admin Console within the Security Exposure Management \(SEM\) Workspace, enabling administrators to configure all SEM apps and monitor integrations from a single location.

**Parent Topic:**[ServiceNow Store - Vulnerability Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-vr.md)

