---
title: Microsoft Defender Incident ingestion integration for Security Operations release notes
description: Version history for the ServiceNow Microsoft Defender Incident ingestion integration for Security Operations application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-sir-ms-defender-incident-ingestion-int-sec-ops.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Security Incident Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Microsoft Defender Incident ingestion integration for Security Operations release notes

Version history for the ServiceNow® Microsoft Defender Incident ingestion integration for Security Operations application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 4.1.2 - December 2026**
    -   Fixed:
        -   When Close Defender incident upon SIR Incident closure uses Incident classification-SIR close code mapping, every Classification Code must now have at least one SIR close code before the profile can be saved. Existing profiles with an incomplete mapping keep ingesting; complete the mapping before editing or copying them.
        -   Closure-status synchronization with Microsoft Defender no longer stops early when Defender cannot process a closure update; the job records the issue and continues with the remaining updates.
        -   With incident aggregation enabled, only Defender incidents that create a new security incident now count toward the daily security incident creation limit, so new security incidents are no longer blocked too early.
        -   Fixed the OAuth client secret and access tokens being written to the system log in plain text \(with debug logging enabled, or when sample incident retrieval failed\). Secrets and tokens are no longer written to any log.
        -   Faster ingestion of Microsoft Defender incidents, especially large ones.
        -   Security incidents from a deactivated Defender incident profile no longer send work notes, closure status, initial status, or comments to Microsoft Defender, and updates made while the profile is inactive are not sent when it is reactivated.
        -   The internal "Security Incident is triggered by the Defender incident ID" note now appears under Automation activity instead of Work notes and is no longer posted to the Defender incident as a comment.
        -   During a Microsoft Sentinel to Microsoft Defender profile migration, active Sentinel incidents with no matching Defender incident are now recorded on the migration job as Skipped with a reason, instead of being left out silently.
        -   Ingestion profile admins can now view, create, update, and delete Defender Sentinel migration records; security analysts keep read access.
        -   The migration job now shows In Progress, Completed, or Incomplete \(if any source failed, the pre-check failed, or no source was mapped\).
        -   When an Azure Sentinel → Microsoft Defender migration fails, Sentinel profiles that were inactive before the migration now stay inactive instead of being switched back on.
        -   Defender incident ingestion no longer writes a debug log row for every field or alert content to the logs; a large incident now produces 2 log entries instead of tens of thousands.
        -   Timestamps with a character other than "." before the fractional seconds are now kept as the original text instead of being converted to a date; valid Defender timestamps are converted as before.
        -   Defender incident ingestion no longer adds a duplicate work note to a security incident each time Defender returns that incident when the Work notes field mapping has Override enabled. Duplicate work notes created before this fix are not removed.
-   **Version 4.1.1 - September 2026**

    Fixed: Close Code Mapping issues have been fixed.

-   **Version 4.0.1 - May 2026**
    -   Fixed:
        -   SIRs are not created from SIEM ingestion due to "Secure Notes" access issue to Crypto module since the Yokohama upgrade was fixed.
        -   Access issues for Security Analyst on querying tables.
        -   Security fixes.
-   **Version 4.0.0 - March 2026**

    The Microsoft Defender integration for ServiceNow Security Operations ingests alerts and incidents into the ServiceNow Security Incident Response \(SIR\) platform for centralized case management. Bi-directional synchronization keeps status and work notes aligned across both platforms, ensuring teams working in either system maintain consistent information without discrepancies.


**Parent Topic:**[ServiceNow Store - Security Incident Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-sir.md)

