---
title: Log Export Service release notes
description: Version history for the Log Export Service on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-platcap-rn-log-export-service.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 6
breadcrumb: [ServiceNow Store - Configuration Management Database \(CMDB\) version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# Log Export Service release notes

Version history for the Log Export Service on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.6.2 - December 2026**
    -   New:
        -   You can now replay historical log data to a Kafka destination. Select a log table, date range, target topic, batch size, and throttling for each run. Backfill run settings lock once a run begins, and live run status appears during processing.
        -   Additional log source tables are now supported for export. Log Export Service can now export flow execution logs, user login history, and audit records for deletions and relationship changes.
    -   Fixed:
        -   Log sources created with a scope filter now export logs using specified configured settings, and not the default Syslog settings.
        -   The Topic field now appears immediately when creating a Syslog or audit log source, without requiring the record to be saved and reopened.
        -   Broken links in the Kafka and MID Server consumer guided setup screens have been resolved.
        -   The Hermes Messaging Service setup step now displays the correct status and contains a working link.
        -   The backfill run table now displays report visibility correctly for all users.
-   **Version 3.6.0 - September 2026**
    -   New:
        -   Historical log backfill: You can now replay historical log data to your Kafka destination, in addition to live logs. A new setup screen lets you select the log table, date range, target topic, batch size, and throttling. Backfill settings are locked once a run begins to prevent accidental changes mid-run, and a live run status is displayed while the backfill is in progress.
        -   LES now supports the following additional log source tables:
        -   -   sys\_flow\_log: Captures execution details and status of flow engine processes, for both live and historical export
-   sys\_user\_login\_history: Captures user login attempts and authentication events
-   sys\_audit\_delete and sys\_audit\_relation: Delete and relationship audit records — so your compliance trail now includes record deletions and reference-field changes, not just regular field changes.
        -   Auditor role: A new sn\_logstoanalytics.auditor role lets auditors view Log Export Service activity without broader administrator access.
    -   Changed: Guided setup now includes a Test MID Connection step, so you can verify connectivity to the Kafka cluster before exporting logs catching configuration problems earlier.
    -   Fixed:
        -   Log sources created with a scope filter exported logs using the default Syslog configuration instead of the specified configuration.
        -   The Topic field did not appear when creating a Syslog or sys\_audit log source until the record was saved and reopened.
        -   Broken links in the Kafka and MID Server consumer guided setup screens.
        -   A broken link on the Hermes Messaging Service setup step, which also displayed an inaccurate status.
        -   The backfill run table earlier displayed an inaccurate report visibility issue for some users due to a missing ACL.
-   **Version 3.5.0 - June 2026**
    -   What's New:
        -   Auto-Configuration of Default Log Sources on Plugin Activation Log Export Service now automatically configures syslog and sys\_audit as default log sources when the LES plugin is activated. Previously, administrators had to manually configure these sources after activation. This reduces post-install setup time and ensures a consistent baseline configuration out of the box.
        -   LES Metrics Visibility in Vault Console New APIs expose LES operational metrics directly within the Vault Console. Security administrators can now view export health, throughput, and connectivity status alongside other platform security posture data without context-switching to a separate LES admin view. This closes a key dependency \(DEP0046129\) required for the Vault Console integration.
        -   Extended Audit Log Source Support: LES now supports two additional audit log source types: sys\_audit\_delete, which captures records of deleted items, and sys\_audit\_relation, which captures relationship-level audit changes. This enhancement expands audit coverage for organizations with compliance requirements related to record deletions and relational data changes.
        -   Updated Guided Setup for MID Server Connectivity \(Hermes\) The LES guided setup flow has been refreshed to include an updated connectivity check for Hermes-based MID server configurations, improving clarity and reducing friction during initial setup and re-configuration.
-   **Version 3.4.0 - March 2026**
    -   New:
        -   Introduced network connectivity validation UI action for MID Server, enabling one-click Kafka cluster connectivity testing directly from the ServiceNow interface without requiring manual network commands in the MID Server environment.
        -   Published MID Server performance guidelines for Log Export Service, including validated scalability thresholds and capacity planning recommendations.
    -   Changed: Enhanced granular role-based access control across Log Export Service, enabling delegation of LES administration through feature-specific roles \(sn\_logstoanalytics.admin\) without requiring full platform admin privileges.
    -   Fixed: Enhanced Log Export Service to maintain reliable operations during Hermes service slowness, without impacting instance stability.
-   **Version 3.3.0 - August 2025**
    -   New:
        -   Enhanced Logs Exported reports with intuitive drill-down from month to week to day, source-level breakdown, and support for 395 days of data.
        -   Enable multiple LES consumers to run in parallel across different topics without conflict or failure.
    -   Fixed:
        -   Removed unnecessary informational logs being continuously generated by the MID Server LES consumer.
        -   Fixed a bug where selecting an existing topic during consumer creation caused an error, and selecting a correct new topic did not create the expected record.
        -   The system property sn\_logstoanalytics.debug is now disabled by default to prevent unnecessary debug logs in node logs.
        -   Fixed an issue where updating existing syslog log source records to sys\_audit did not remove associated log source topic and logger configuration records.
-   **Version 3.2.0 - May 2025**
    -   New: Added the ability to set different filters for the syslog source and assign the log source configuration to different topics.
    -   Fixed: Resolved an issue where consumer context records were not deleted properly when cloning an instance with a MID server configuration.
-   **Version 3.1.0 - February 2025**
    -   New: The capability to create and name the topics, as well as assign various sys\_audit tables to each topic.
    -   Fixed: System log filters not applied accurately while pushing system log events to the Hermes topic.
-   **Version 2.2.3 - November 2024**

    New: Option to store log events from each log source into a separate Kakfa topic in Hermes Messaging Service.

-   **Version 3.0.6 - August 2024**
    -   New:
        -   New data consumption report that shows how much data has been copied to Hermes Messaging Service per each log source
        -   Option to store log events from each log source into a separate Kakfa topic in Hermes Messaging Service.
        -   Added description to sys\_logger\_configuration record
-   **Version 2.2.1 - May 2024**
    -   This is a minor release with a small number of user experience improvements including:
        -   The organization of Log Export Service pages in the universal navigation dropdown has been improved
        -   The status details information in the Consumer page has been moved to its own page called Consumer Status
-   **Version 2.1.0 - November 2023**
    -   New:
        -   Added two new Guided Setup tools to the App to help cutomers complete the initial setup with step by step instructions and guidance.
        -   One Guided Setup tool is for the MID Server integration option and the other for the Kafka Consumer option.
-   **Version 2.0.1 - August 2023**

    New:

    -   New functionality with Log Export Service v2
    -   Added support for leveraging dedicated MID Server to easily connect to ServiceNow cloud and then push log events to your own log analytics tool via standard REST protocol.
-   **Version 1.0.4 - May 2023**

    Improvements for ServiceNow cloud internal reporting purposes.

-   **Version 1.0.3 - January 2023**

    Fixed: Security fix

-   **Version 1.0.1 - November 2022**
    -   First version of this service; we plan to add more connectivity options and log sources in future versions.
    -   Supports the following connectivity options:
        -   Kafka native
        -   Splunk Connect for Kafka
    -   Supports the following system and application log sources:
        -   System Log Tables
            -   syslog table
            -   syslog\_transaction table
        -   Audit Table
            -   sys\_audit table
        -   Node Log Files
            -   localhost files \(for all nodes\)
    -   Supports filters to reduce log source export size.
    -   Provides report and analytics for log sources data size.

**Parent Topic:**[ServiceNow Store - Configuration Management Database \(CMDB\) version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-cmdb-landing.md)

