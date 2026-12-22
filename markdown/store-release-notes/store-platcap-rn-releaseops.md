---
title: ReleaseOps release notes
description: Version history for the ReleaseOps application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-platcap-rn-releaseops.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 13
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# ReleaseOps release notes

Version history for the ReleaseOps application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.1.0 - December 2026 \(Brazil\)**
    -   ReleaseOps v3.0.2 \(10.2026\) — Release Notes
        -   New
            -   Deployment Request Lifecycle
                -   New: Deployment Requests can now be assessed before being attached to a Release by specifying a pipeline directly on the DR. Teams can validate changes earlier without needing to create or assign a release first.
                -   New: A default pipeline and destination environment can be configured at the system level for on-demand Deployment Requests, reducing manual setup for repeated deployments.
                -   New: Code Diff analysis is now supported on Deployment Requests that are not attached to a Release.
        -   Changed
            -   Deployment Request Lifecycle
                -   Changed: When a pipeline is selected on a Deployment Request, the Release list is automatically filtered to show only compatible releases — reducing the risk of pipeline/release mismatch.
                -   Changed: A confirmation dialog is now shown when the pipeline on a Deployment Request does not match the pipeline on the selected Release, preventing silent misconfigurations.
                -   Changed: Work notes are updated when update sets are already committed on shared test environments during re-assessment, providing better visibility into assessment progress.
        -   Fixed
            -   Deployment Request Lifecycle
                -   Fixed: Cancelling an On Demand Deployment Request now immediately stops the active assessment playbook — Previously, the playbook would continue running after cancellation. \(PRB2060086\)
                -   Fixed: A commit failure during the Assessment phase is now surfaced correctly — Previously, the Deployment Request would be silently deferred at release time instead of reporting the failure. \(PRB2000711\)
            -   Release Management
                -   Fixed: Clearing the freeze date or release date on a Release now correctly removes the associated scheduled jobs — Previously, stale scheduled jobs could accumulate on the system. \(PRB2061675\)
            -   Update Set Operations
                -   Fixed: Releases no longer fail when a Deployment Request's update set is already present on the production environment. \(PRB2025380\)
            -   Pipeline Configuration
                -   Fixed: On-demand Deployment Requests now correctly use the configured default pipeline and destination environment — Previously, these properties were not applied. \(PRB2085070\)
                -   Fixed: The Pipeline and Destination Environment fields on a Deployment Request are now pre-populated correctly for ReleaseOps developers. \(PRB2088087\)
            -   Multi-Instance Operations
                -   Fixed: Self-referential \(same-instance\) pull update set operations no longer incorrectly require a MIF trust profile item. \(PRB2066629\)
            -   Work Notes &amp; Messaging
                -   Fixed: The email notification link for Deployment Requests is now generated correctly — Previously, a reference to a removed method caused the link to be broken. \(PRB2078506\)
-   **Version 2.6.0 - December 2026 \(Australia\)**
    -   Fixed:
        -   Deployment request work notes for update set preview problems now show the correct details and are formatted properly. Previously, the message repeated the number of preview problems where it should have shown the other value, and it displayed on a single line. \(PRB2082193\)
        -   After upgrading ReleaseOps, MIF trust profiles and sn\_mif\_instance\_trusting\_me records are now recreated for deployment instances. Previously, these records could be missing after an upgrade. \(PRB2141883\)
-   **Version 1.7.0 - December 2026 \(Zurich\)**
    -   Fixed:
        -   Deployment request work notes for update set preview problems now show the correct details and are formatted properly. Previously, the message repeated the number of preview problems where it should have shown the other value, and it displayed on a single line. \(PRB2082193\)
        -   After upgrading ReleaseOps, MIF trust profiles and sn\_mif\_instance\_trusting\_me records are now restored for deployment instances. Previously, these records could be missing after an upgrade. \(PRB2141883\)
-   **Version 2.5.1 - November 2026 \(Australia\)**
    -   Fixed:
        -   Commit failures during the Assessment phase are now handled correctly. Previously, the Deployment Request was left deferred at release time. \(PRB2000711\)
        -   Communication between ReleaseOps instances no longer fails when mTLS is not enabled on the customer instance. \(PRB2098782\)
        -   Instances upgraded to ReleaseOps 2.2.1 \(AS3.Jul\) before the platform reached Australia Patch 4, or to 1.4.0 \(ZS4.Aug\) before Zurich Patch 11, can now use sync messaging. Previously, they could not. \(PRB2095457\)
        -   Added missing access control checks on the Stats API and GraphQL Aggregate API calls. \(PRB2095371\)
-   **Version 1.6.0 - November 2026 \(Zurich\)**
    -   Fixed:
        -   ReleaseOps communication between instances no longer fails when mTLS is not enabled on the customer instance. Previously, intra-instance communication could break without a clear cause. \(PRB2098782\)
        -   Sync messaging now works after upgrading ReleaseOps before the platform has the required patch. Previously, upgrading to 2.2.1 \(AS3.Jul\) before Australia Patch 4, or to 1.4.0 \(ZS4.Aug\) before Zurich Patch 11, left the instance unable to use sync messaging. \(PRB2095457\)
-   **Version 3.0.5 - October 2026**
    -   ReleaseOps v3.0.2 \(10.2026\) — Release Notes
    -   New: Deployment Request Lifecycle
        -   New: Deployment Requests can now be assessed before being attached to a Release by specifying a pipeline directly on the DR. Teams can validate changes earlier without needing to create or assign a release first.
        -   New: A default pipeline and destination environment can be configured at the system level for on-demand Deployment Requests, reducing manual setup for repeated deployments.
        -   New: Code Diff analysis is now supported on Deployment Requests that are not attached to a Release.
    -   Changed: Deployment Request Lifecycle
        -   Changed: When a pipeline is selected on a Deployment Request, the Release list is automatically filtered to show only compatible releases — reducing the risk of pipeline/release mismatch.
        -   Changed: A confirmation dialog is now shown when the pipeline on a Deployment Request does not match the pipeline on the selected Release, preventing silent misconfigurations.
        -   Changed: Work notes are updated when update sets are already committed on shared test environments during re-assessment, providing better visibility into assessment progress.
    -   Fixed: Deployment Request Lifecycle
        -   Fixed: Cancelling an On Demand Deployment Request now immediately stops the active assessment playbook — Previously, the playbook would continue running after cancellation. \(PRB2060086\)
        -   Fixed: A commit failure during the Assessment phase is now surfaced correctly — Previously, the Deployment Request would be silently deferred at release time instead of reporting the failure. \(PRB2000711\)
    -   Release Management
        -   Fixed: Clearing the freeze date or release date on a Release now correctly removes the associated scheduled jobs — Previously, stale scheduled jobs could accumulate on the system. \(PRB2061675\)
        -   Update Set Operations
        -   Fixed: Releases no longer fail when a Deployment Request's update set is already present on the production environment. \(PRB2025380\)
    -   Pipeline Configuration
        -   Fixed: On-demand Deployment Requests now correctly use the configured default pipeline and destination environment — Previously, these properties were not applied. \(PRB2085070\)
        -   Fixed: The Pipeline and Destination Environment fields on a Deployment Request are now pre-populated correctly for ReleaseOps developers. \(PRB2088087\)
    -   Multi-Instance Operations
        -   Fixed: Self-referential \(same-instance\) pull update set operations no longer incorrectly require a MIF trust profile item. \(PRB2066629\)
    -   Work Notes &amp; Messaging
        -   Fixed: The email notification link for Deployment Requests is now generated correctly — Previously, a reference to a removed method caused the link to be broken. \(PRB2078506\)
-   **Version 2.4.3 - October 2026 \(Australia\)**
    -   Defect fixes
        -   Release Management
            -   Fixed: Scheduled jobs tied to a release are now correctly deleted when the release's freeze date or release date is cleared. \(PRB2061675\)
        -   Deployment Request Lifecycle
            -   Fixed: A Deployment Request update set that's already present on production no longer causes the release to fail. \(PRB2025380\)
            -   Fixed: The assessment playbook for an on-demand Deployment Request is now cancelled immediately when the request itself is cancelled - Previously it kept running. \(PRB2060086\)
        -   Work Notes &amp; Messaging- Fixed: The email link in Deployment Request notifications is no longer broken. \(PRB2078506\)
-   **Version 1.5.5 - October 2026 \(Zurich\)**
    -   Defect Fixes
        -   Deployment Request Lifecycle
            -   Fixed: On-Demand Deployment Request Assessment playbooks are now cancelled immediately when the Deployment Request is cancelled - Previously, the playbook could continue running after cancellation. \(PRB2060086\)
        -   Release Management
            -   Fixed: Scheduled jobs are now correctly removed when a release's freeze date or release date is cleared - Previously, stale scheduled jobs could remain and fire unexpectedly. \(PRB2061675\)
        -   Update Set Operations
            -   Fixed: Releases no longer fail when an update set from a Deployment Request is already present on the production instance. \(PRB2025380\)
        -   Work Notes &amp; Messaging
            -   Fixed: The update set email notification link now works correctly - Previously, the link pointed to a removed function and would not load. \(PRB2078506\)
-   **Version 2.3.2 - August 2026**
    -   Defect Fixes
        -   Deployment Request Lifecycle
            -   Fixed: Duplicate update set conflict check now works correctly when the Deployment Request has no release referenced. Previously, the "Deployment request update set already exists" validation was bypassed in this scenario. \(PRB2019706\)
        -   Update Set Operations
            -   Fixed: Preview update set no longer fails with a null update set ID error during deployment. \(PRB2033177\)
        -   Assessment &amp; Testing
            -   Fixed: ATF test status in Deployment Request work notes now displays the correct status instead of "undefined". \(PRB2041389\)- Fixed: The subflow for creating a DR task on ATF failure no longer throws an exception. \(PRB2050898\)
        -   Pipeline Configuration
            -   Fixed: Cross-scope Playbooks can now be used in ReleaseOps pipelines. Previously, a bug in Trigger Business Rules prevented playbooks from other scopes from being referenced. \(PRB1991175\)
-   **Version 1.4.0 - August 2026 \(Zurich\)**
    -   Defect Fixes
        -   Deployment Request Lifecycle
            -   Fixed: The deferred flag on a Deployment Request is now correctly cleared when blanking the release field — Previously, customers could get stuck with DRs they could not act on. \(PRB2016009\)
            -   Fixed: Cancelling a Deployment Request after the release has already reached the freeze date no longer causes it to be moved to the final environment at release time \(PRB2029766\)
            -   Fixed: Deployment Request task for preview problems now contains a link to the preview problem record \(PRB1979874\)
        -   Update Set Operations
            -   Fixed: Pull update set failure now shows correct information when the user lacks access to update sets
            -   Previously, the error message was misleading and did not indicate the actual cause. \(PRB1989841\)
        -   Setup &amp; Configuration
            -   Fixed: ReleaseOps Guided Setup now creates the remote instance between prod and dev required for the Deployment Analyzer
            -   Previously, this connection was missing and the Deployment Analyzer could not function. \(PRB2007225\)
        -   Localization
            -   Fixed: Missing translations in Release Notes UI for Hebrew and French languages \(PRB2014282\)
        -   Work Notes &amp; Messaging
            -   Enhanced: Deployment Request and Release work notes now capture additional detail for improved audit trail \(PRB2010783\)
        -   Performances
            -   Enhanced: MIF Sync messaging support added to ReleaseOps deployment operations
            -   Reduces multi-instance communication latency during deployments. \(PRB2030222\)
-   **Version 2.2.1 - July 2026**
    -   New Features &amp; Enhancements
        -   Faster Multi-Instance Communication
            -   Deployment operations that communicate between instances \(pulling update sets, running tests, checking instance status\) now use synchronous messaging instead of polling. This reduces latency during deployments and makes the overall deployment request lifecycle faster and more responsive.
    -   Defects Fixes
        -   Deployment Request Lifecycle
            -   PRB0844191 — Cancelling a DR after release freeze still moves it to the final environment at release time
            -   PRB0799063 — commit\_time is invalid when generating an info record during the release
        -   Security &amp; Access Control
            -   PRB0837079 — Add query range ACL records for remote deployment request table
            -   PRB0849539 — Remove itil role from ReleaseOps roles
            -   PRB0798923 — Pull update set failure shows incorrect information for users without update set access
        -   UI &amp; Localization
            -   PRB0807809 — No way to see all Update Set Order records for all related DRs on a Release form
            -   PRB0823483 — DR and Release work notes enhancement
            -   PRB0827398 — Missing translations — UI issues in Hebrew/French language
        -   ATF tests
            -   PRB0815891 — Failed to update an existing deployment request ATF suite
            -   PRB0786816 — Misleading work notes when running ATF tests on a deployment request
-   **Version 1.3.1 - June 2026**
    -   Defect fixes.
        -   Deployment Request Lifecycle
            -   Fixed: Failed/Cancelled Deployment Requests can now be recovered — Previously, there was no way to recover a DR that failed or was cancelled for any reason. \(PRB2016691\)- Fixed: "Ready to Assess" UI action now appears correctly on valid DRs via AEMC interface \(PRB1983286\)- Fixed: UI actions on Deployment Requests now work as expected \(PRB1993143\)- Fixed: Promoting an update set already associated to a DR no longer creates an empty draft DR \(PRB2005326\)
        -   Update Set Operations
            -   Fixed: Update sets no longer queried locally on the controller instance — Previously, incorrect local queries could cause both the Release and DR to fail. \(PRB1924757\)- Fixed: Update set state no longer committed unexpectedly before preview/commit — Race condition that caused Release and DR failures has been resolved. \(PRB1924767\)- Fixed: Integrate DR subflow now warns when an update set is already committed — Prevents silent failures when processing unexpectedly committed update sets. \(PRB2006340\)- Fixed: Invalid data mapping in Integration DR subflow for deployment instance URL \(PRB2013552\)
        -   Release Management
            -   Fixed: On-demand release freeze date is no longer editable — The missing freeze date warning no longer displays incorrectly. \(PRB2006663\)- Fixed: Release Date is now correctly assigned when a Change is associated — Previously the field was made readonly without being populated. \(PRB1956031\)
        -   Setup &amp; Configuration
            -   Fixed: ReleaseOps Guided Setup can now be restarted — Previously, re-running the Guided Setup was not possible. \(PRB1981557\)- Fixed: Read-only directive now applies correctly for Australia upgrades with ReleaseOps ZS2 v1.2.3 \(PRB1997746\)
        -   Work Notes &amp; Messaging
            -   Fixed: Misleading work notes in Deployment Request during ATF test execution — Work notes now accurately reflect test run status. \(PRB1979850\)
-   **Version 2.1.1 - June 2026**
    -   New: Synchronize deployment requests on Prod with Dev via MIM.
    -   Fixed:
        -   Promoting an update set already associated to a DR no longer creates an empty draft DR \(PRB2005326\)
        -   The deferred flag on a DR is now correctly cleared when blanking the release field \(PRB2016009\)
        -   Invalid data mapping in Integration DR subflow for deployment instance URL \(PRB2013552\)
        -   Integrate DR subflow now warns when an update set is already committed \(PRB2006340\)
        -   On-demand release freeze date is no longer editable; missing freeze date warning no longer displays incorrectly \(PRB2006663\)
        -   Release Notes version no longer resets to 0 after deleting and regenerating \(PRB1989009\)
        -   OnDemandValidator getRowCount now correctly calls the function instead of referencing it \(PRB2007218\)
        -   ReleaseOps Guided Setup now creates the remote instance between prod and dev for the Deployment Analyzer \(PRB2007225\)
        -   Updated stale sys\_dictionary XML reference \(PRB2020934\)
        -   Worknotes links to update set no longer return "record not found" \(PRB1996809\)
        -   ReleaseOps logging now includes relevant information in syslog table \(PRB1999832\)
-   **Version 2.0.1 - April 2026**
    -   New:
        -   Leverage Automated Test Framework \(ATF\) code coverage and code difference to view what percentage of code is covered by ATF test suites and what code is new in deployment requests.
        -   Add manual, flexible activities to your ReleaseOps deployments using runbook tasks, which pause playbook progression until all associated tasks are completed.
        -   With ServiceNow Otto for Creator, you can generate update set descriptions and release notes for ReleaseOps releases.
    -   Changed: Cancel deployment requests stuck in the "Assessing" state with the "Cancel" button. You can also move deployment requests in the "Cancelled" or "Failed" state back to the "Draft" state with the "Move back to draft" option.
    -   Fixed: Improvements to ReleaseOps guided setup.
-   **Version 1.2.3 - February 2026 \(Zurich\)**

    Use new ReleaseOps guided setup to help make the initial configuration process easier.

-   **Version 1.2.1 - December 2025 \(Zurich\)**

    New: Use new ReleaseOps guided setup to help make the initial configuration process easier.

-   **Version 1.0.3 - August 2025**
    -   ReleaseOps: Deploy Custom Apps and Update Sets Reliably and Quickly
    -   ReleaseOps helps overcome the complexity of deploying software updates safely and at scale. It's built to automate manual steps while still maintaining control. It will assist in policy and quality control compliance, improve visibility, and promote confidence that you can deploy code changes consistently.
    -   At its core, ReleaseOps introduces structured deployment workflows that guide your ServiceNow application updates from development to production. These workflows are powered by Releases and Deployment Requests, which serve as the foundation for managing Update Set driven deployments across ServiceNow instances.
    -   Pipelines automate the movement of code between instances and allow ReleaseOps to enforce organizational standards through customizable integrations that may include:
        -   Instance Scan
        -   Automated Test Framework \(ATF\)
        -   Change Management
    -   To ensure visibility and deployment success, ReleaseOps generates Deployment Tasks when issues are detected, assigning them to the right developers or stakeholders for resolution before the deployment proceeds.Teams benefit from the flexibility to follow a controlled release cadence while retaining the agility to fast-track hotfixes or urgent security patches on demand.
    -   Throughout the process, ReleaseOps delivers full transparency with real-time status updates, progress tracking, and detailed notes, keeping developers, release managers, and stakeholders aligned.

**Parent Topic:**[ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-platcap-rn-other-landing.md)

