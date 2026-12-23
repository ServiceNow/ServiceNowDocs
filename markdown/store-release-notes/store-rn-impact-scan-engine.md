---
title: Scan Engine release notes
description: Version history for the ServiceNow Scan Engine application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-impact-scan-engine.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 13
breadcrumb: [ServiceNow Store - Impact version history release notes, ServiceNow Store version history release notes]
---

# Scan Engine release notes

Version history for the ServiceNow® Scan Engine application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 8.0.1 - December 2026**
    -   New:
        -   Added a guided health score widget to start a first scan, track progress, and view the score and top findings.
        -   Added scan failure guidance to the widget: admins can retry; other users are told to contact their admin.
        -   Added a popover explaining how the health score is calculated.
        -   Added Jira service account username and API token fields to Scan Engine properties \(Atlassian tokens up to 192 characters\).
    -   Changed:
        -   Hint text now uses Act, Recommend, and Suggest terminology.
        -   Clarified the Enable Definition Synchronization label and help text.
        -   Improved the Include review findings in technical debt label.
        -   Updated Platform Owner and Team Lead dashboard tooltips.
        -   Added a Team Leads table link to the Open findings by team empty state for Scan Engine Admins.
        -   Added a tooltip to Outstanding Findings on the Platform Owner dashboard explaining exclusions.
        -   Added scan type next to the last completed scan date on the Executive, Platform Owner, Team Lead, and Developer dashboards.
        -   Added a Definition title column to Findings by impact to instance on the Platform Owner dashboard.
        -   Executive dashboard tooltip now notes Health Score and Outstanding Findings update after the next completed scan.
    -   Fixed:
        -   Scans no longer stay in Complete with errors after all Rescan Batch batches succeed.
        -   Improved handling of unresponsive batches on large tables.
        -   Fixed Scan Findings Limit carrying to the next definition and misapplying with multiple Applies To rows on one table.
        -   Delta scans no longer process non-configuration records when Scan Non-Configuration Records is off.
        -   Findings are removed when their definition is deactivated.
        -   Fixed missing start times and progress, wrong durations, and health score updates from on-demand scans.
        -   Fixed Total Technical Debt, exception links to production results, and related list tab names in update set scans.
        -   Initial scans no longer flag unmodified business rules as modified.
        -   Improved Scan Engine Variables business rule performance and cut unneeded Performance Analytics collection.
        -   Fewer best practice false positives for out-of-box ACLs, sys\_id property defaults, missing default-true properties, dot-walked conditions, GlideRecord field writes, and out-of-box catalog items and record producers.
        -   Fixed script errors and logic in best practice checks, including checks that produced no findings.
        -   Updated outdated system-property recommendations and corrected more check logic.
        -   Removed duplicate and overlapping checks; reviewed high-volume checks for accuracy.
        -   Resolved By and Resolved On now populate on resolved findings.
        -   Fixed duplicate resolved-history entries from UI corrections.
        -   Records with open findings can no longer be saved after editing an out-of-box client script.
        -   Fixed undefined finding counts on the Resolved tab.
        -   Jira and Azure DevOps tasks now show the finding, not the definition.
        -   Fixed exception approve and reject actions for authorized team leads.
        -   Fixed missing finding-exception links for exceptions created by Scan Engine users.
        -   Fixed special characters in exception reasons; policy form Finding field now shows the finding number.
        -   Fixed duplicate resolved-finding totals on the Executive dashboard for same-day scans.
        -   Fixed Outstanding Findings showing undefined for dd-mmm-yyyy dates.
        -   Team Lead technical debt trend now lists all members, including those with no findings.
        -   Findings by file type counts now match drill-downs on Platform Owner and Developer dashboards when approved exceptions are excluded.
        -   Global Scope Restricted definitions no longer delete and recreate findings, policies, and exceptions each scan.
        -   Total technical debt resolved on the scan result form no longer shows a greyed-out '00 00 00 00'.
    -   Removed: Removed an unused integration record with stored credentials.
-   **Version 7.2.1 - November 2026**
    -   New:
        -   Added out-of-the-box user groups for Scan Engine and Code Fix, enabling administrators to grant access without manually creating groups.
        -   Added access controls to strengthen the security of exception management.
    -   Changed:
        -   Replaced the Exception reason link on finding records with a Manage Exception button.
        -   Enabled members of the exception approval group to open exception reasons without requiring an additional Scan Engine user role.
        -   Added input validation to Scan Engine properties. Invalid values are rejected or reset to the applicable default value.
        -   Added validation and an upper limit to the property that controls the maximum number of parallel scan workers.
        -   Clarified scan scheduling configuration so administrators can identify the days on which scans are scheduled to run.
        -   Updated source record links on the Platform Health Analytics Dashboard to open within the ServiceNow application header, making Fix with Now Assist available.
    -   Fixed:
        -   Fixed an issue where custom definitions that failed during execution weren't identified in completed scans. Failed definitions and affected records are now reported in the scan Errors journal and Summary Scan Progress.
        -   Fixed an issue where canceled scans could remain in the Waiting state and continue background processing.
        -   Improved the formatting of cancellation and unfinished-work messages on the Messages tab with consistent timestamps and separators.
        -   Fixed an issue where setting the number of scan retry attempts to 0 reset the value to 2.
        -   Fixed an issue where opening the status history of scans with large journal entries could make the browser unresponsive.
        -   Fixed an issue where Act, Suggest, and Review totals on scan records didn't match the corresponding findings.
        -   Fixed an issue where findings from real-time scans were missing from the definition's Instance Scan Findings related list.
        -   Fixed an issue where findings for missing properties were incorrectly shown as resolved after delta scans.
        -   Fixed an issue where health scores were displayed inconsistently across the Executive and Team Lead/Platform Owner views. Health scores are now rounded to the nearest whole number.
        -   Fixed an issue where the Health Score tile on the Analytics Dashboard displayed an undefined findings percentage when no scan had been run.
        -   Corrected finding counts across the Platform Owner, Team Lead, and Developer views so dashboard charts and grids match the underlying records.
        -   Corrected the count displayed in the Others row of the Findings by team grid.
        -   Corrected the filters applied when opening records from the Findings by team related list.
        -   Fixed an issue where rescanning the same update set on a development instance could set corresponding production exceptions to No longer required.
        -   Fixed an issue where the approval status wasn't updated correctly when an exception reason was approved.
        -   Fixed an issue where the Approved by field displayed a value for rejected exception reasons.
        -   Corrected the message displayed for rejected exception reasons.
        -   Fixed an issue where unauthorized users could access Scan Engine integration credentials through the user interface or REST APIs.
        -   Fixed an issue that prevented failed scan batches from being retried when an invalid parallel-worker value was configured.
        -   Fixed an issue where the Scan Engine API returned a successful response when resolved\_on\_from&amp;amp;nbsp;was later than resolved\_on\_to. The API now returns 400 Bad Request&amp;amp;nbsp;for an invalid date range.
        -   Improved security controls for the Scan Engine API.
-   **Version 7.1.4 - November 2026**
    -   New:
        -   Category-weighted Instance Health Score: The Instance Health Score now uses a category-weighted calculation across Security, Performance, Manageability, Upgradeability, and User Experience to provide a more representative view of overall instance health.
        -   Consistent scoring across scan types: Full and Delta scans now use the same instance-wide counting scope, providing consistent score calculations across both scan types.
        -   Human-readable finding numbers: Each scan finding now includes a unique, human-readable number, making findings easier to reference, track, and manage.
    -   Changed: Faster On-Demand Definition Scans: On-Demand Definition Scans now evaluate only the files relevant to the selected definitions, improving scan performance and reducing processing time.
    -   Fixed:
        -   Fixed an issue where the Fix with Now Assist button remained enabled when the associated skill was deactivated.
        -   Fixed an issue where on-demand scan requests did not return the correct asynchronous response code.
        -   Improved input validation and error handling for Scan Engine REST API endpoints.
        -   Resolved a security vulnerability in the exception modal.
        -   Added the missing access control for exception reason lookups.
        -   Fixed an issue where dashboard links did not open correctly in Next Experience.
-   **Version 7.0.3 - October 2026**
    -   New:
        -   Category-weighted Instance Health Score: The Instance Health Score now uses a category-weighted calculation across Security, Performance, Manageability, Upgradeability, and User Experience to provide a more representative view of overall instance health.
        -   Consistent scoring across scan types: Full and Delta scans now use the same instance-wide counting scope, providing consistent score calculations across both scan types.
        -   Human-readable finding numbers: Each scan finding now includes a unique, human-readable number, making findings easier to reference, track, and manage.
    -   Changed: Faster On-Demand Definition Scans: On-Demand Definition Scans now evaluate only the files relevant to the selected definitions, improving scan performance and reducing processing time.
    -   Fixed:
        -   Fixed an issue where the Fix with Now Assist button remained enabled when the associated skill was deactivated.
        -   Fixed an issue where on-demand scan requests did not return the correct asynchronous response code.
        -   Improved input validation and error handling for Scan Engine REST API endpoints.
        -   Resolved a security vulnerability in the exception modal.
        -   Added the missing access control for exception reason lookups.
        -   Fixed an issue where dashboard links did not open correctly in Next Experience.
-   **Version 6.0.3 - September 2026**
    -   New:
        -   Headless Scan Engine APIs for CI/CD and ReleaseOps: Scan Engine can now be triggered, monitored, and queried outside the ServiceNow UI using REST APIs. Customers can start scans, check status, retrieve results, cancel scans, and access findings programmatically. This enables integration with CI/CD pipelines such as Jenkins and GitHub Actions to implement automated quality gates.
        -   Introduced By Tracking for Findings: Added a new "Introduced By" field to findings. When a full or delta scan detects a violation, Scan Engine records the update set that introduced the issue, making it easier to trace findings back to the originating change.
    -   Changed:
        -   Smoother Exception Handling and Governance: Exception handling is now more predictable and auditable. Update sets with out-of-scope findings can be resolved appropriately, approval workflows better support enterprise governance models, and reporting relationships between findings and exceptions have been improved.
        -   Dedicated Exception Approver Role \(scan\_engine\_exception\_approver\): Exception approval responsibilities are now separated from dashboard access, allowing designated non-administrators to approve exceptions without requiring broader system permissions.
    -   Fixed:
        -   Finding and Exception Reporting Improvements: Resolved issues affecting the reliability of relationships between findings and their associated exceptions for reporting and auditing scenarios.
        -   General Defect Fixes and Stability Improvements: This release includes multiple defect corrections and platform stability enhancements.
-   **Version 5.0.2 - August 2026**
    -   New:
        -   Scan-time completion warnings — Added warnings during scan execution when the selected Suite Scan may not meet the requirements needed to complete an Update Set or application workflow.
        -   New statistical rule detection type — Added support for a new statistic detection type for Scan Engine statistical rules, including schema validation and compile/decompile support.
    -   Changed: Clearer Suite Scan messaging — Improved labels, descriptions, and enforcement messaging for Update Set and Application Suite Scan settings. Users now receive clearer guidance when Suite Scan is unavailable, including restricted actions and recommended next steps.
    -   Fixed:
        -   Full-table custom definition scanning restored — Restored support for custom Scan Engine definitions that scan entire tables. Additional warning guidance is now provided when targeting the System Properties table.
        -   Improved Platform Health Analytics dashboard performance to reduce load times.
        -   Corrected findings count inconsistencies in Platform Owner dashboard views.
        -   Fixed Update Set enforcement issues when complex AND/OR conditions are configured.
        -   Resolved exception-handling issues affecting findings during rescans.
        -   Corrected clone behaviour for resolved finding history records.
        -   Fixed localisation issues in My Resolved Findings.
        -   Resolved UI branding and consistency issues across Health Findings, and AI Code Review pages.
-   **Version 4.0.3 - July 2026**
    -   New: Statistical Definitions framework introduced
    -   Fixed:
        -   Cross-Instance Exception User References - Fixed an issue where exception records could contain invalid user references when user sys\_id values differed across instances.
        -   Improved memory handling during scans to reduce the risk of excessive memory consumption and improve scan stability on large instances.
-   **Version 3.0.4 - June 2026**
    -   What's New Starting June 11th:
        -   Real-Time Prevention Messaging Redesign — When the scan engine catches a problem in your code, developers now see a cleaner, easier-to-read breakdown of what needs attention. Issues are organized by severity — Act, Recommend, and Suggest — in a persistent side panel with improved contrast and reduced scrolling. Exception requests appear right next to the relevant finding, and developers get a clear confirmation once something is resolved.
        -   Parallel Bulk Remediation Processing — The Remediation Agent now handles multiple batches at the same time using an event-driven queue, so a large or slow batch no longer holds up everything else. A built-in safeguard automatically clears out any batch that gets stuck for more than six hours, keeping things moving without manual intervention.
        -   Analytics Dashboard — You can now click any segment of the donut chart to drill into the findings behind it. The heatmap has been updated to meet accessibility standards, making results easier to read for everyone. Dashboard data now refreshes in near real-time, with status updates so you always know where things stand.
        -   Scan Engine Backend — Each flagged finding in an update set now requires its own exception reason, so nothing is ignored. A new tooltip on the Level of Finding field explains what Act, Recommend, Suggest, and Review each mean — right in context, without needing to look it up.
-   **Version 2.1.0 - April 2026**

    Fixed: Fixed an issue where definition synchronization failed when email notifications required additional permissions.

-   **Version 2.0.3 - March 2026**
    -   New:
        -   Run scans directly from the Scan Results list view using UI actions. You can now trigger delta scans using Initiate Scan and start a full scan using Force Full Scan \(including cancelling an in-progress delta scan to immediately begin a full scan\).
        -   Scan Engine will now perform a Live Scan on any Record \(sys\_metadata\) during load of Form View. This means that Findings are immediately created in real-time. This “Passive Enforcement” mode allows the Real-Time Validation to be set to False so that Developers are not interrupted on Insert / Update of records, but when the Form View loads, a Scan is performed and Findings are generated.
        -   Creates exception reasons directly from findings \(without needing to navigate to the underlying scanned record\).
    -   Changed:
        -   Improved scan initiation behavior and visibility for scan UI actions. Updated behavior around when scan buttons appear and how scan initiation messaging behaves on the Scan      Results page.
        -   Out-of-box \(OOTB\) scanning is no longer customer-configurable. This change prevents Scan Engine from scanning partner/store application records and surfacing findings that customers can’t act on.
        -   Additional logging information has been added to the Scan Status page. This provides additional feedback to indicate where the current scan is within the process of loading application files.
    -   Fixed:
        -   Resolved issues where story/task details and links from a source instance were not fully syncing to the target \(production\) instance.
        -   Fixed cases where newly created Jira stories/tasks could have a blank short description.
        -   Corrected Exclude Approved Exception counts so governance totals reflect expected values.
        -   Fixed discrepancies in exception views where definitions and line numbers were incorrect.
        -   Ensured exceptions created during remediation are reliably linked to their originating findings for accurate governance and reporting.
    -   Removed:
        -   Removed the property that allowed enabling out-of-box scanning.
        -   The related setting is set to false \(off\) for any customer instances where it had previously been enabled.
-   **Version 1.1.1 - February 2026**
    -   Fixed:
        -   Scan Engine &amp; Definition Fixes
            -   Fixed Scan Engine definition logic and prefixing issues that caused incorrect findings.
            -   Prevented loss of findings from previous full and delta scans.
            -   Improved scan messaging and metadata accuracy.
        -   Findings &amp; Validation
            -   Blocked exception submission when conflicting Act-level and Recommend-level findings exist.
            -   Fixed incorrect “All findings resolved” messaging on scan errors.
        -   UI &amp; Platform Improvements
            -   Resolved Scan Status, dashboard data mismatch, and formatting issues.
            -   Migrated legacy Scan Engine workflows to Flow-based implementations.
-   **Version 1.0.4 - December 2025**

    The Scan Engine is a ServiceNow application designed to automate recommended practice enforcement, manage technical debt, and optimize workflows across ServiceNow environments. It enables administrators and developers to proactively identify, remediate, and track issues through real‑time, on‑demand, and scheduled scans, ensuring continuous improvement in platform health and compliance. Integrated directly into the development lifecycle, it provides real‑time checks within App Engine Studio and script editors to prevent non‑compliant changes before they reach production, while offering intelligent fix suggestions to accelerate resolution.


**Parent Topic:**[ServiceNow Store - Impact version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-impact-highlight.md)

