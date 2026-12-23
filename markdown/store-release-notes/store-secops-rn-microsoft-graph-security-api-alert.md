---
title: Microsoft Graph Security API Alert Ingestion integration for Security Operations release notes
description: Version history for the Microsoft Graph Security API Alert Ingestion integration for Security Operations on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-microsoft-graph-security-api-alert.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Security Incident Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Microsoft Graph Security API Alert Ingestion integration for Security Operations release notes

Version history for the Microsoft Graph Security API Alert Ingestion integration for Security Operations on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 10.5.6 - December 2026**
    -   Fixed:
        -   If a scheduled Microsoft Graph Security alert fetch fails, the next run now fetches alerts from the last successful run, so alerts updated during the failed period are no longer skipped. A failed one-time retrieval is retried instead of being marked done.
        -   Alert values and close notes that contain $ sequences such as $&amp; or $1 are now copied exactly into security incidents, mapping previews, and comments sent back to Microsoft. Previously, these values could hang processing or corrupt the text.
        -   The "Microsoft Graph Security API Data Cleanup" job no longer deletes alert-to-task links for security incidents that are still open or whose closure update has not yet been sent to Microsoft. Incidents open longer than the alert-to-task expiry \(default 30 days\) now send closure status and comments to Microsoft when closed. Re-fetched alerts no longer create duplicate security incidents.
        -   Updating a closed security incident no longer resends the closure status and comment to the Microsoft Graph alert. They are sent once when the incident is closed and again only if it is reopened and closed.
        -   Closing a security incident now updates and comments on Microsoft Graph alerts only from linked profiles with "Close alerts upon SIR incident closure" turned on. Previously, alerts from every linked profile were updated. Closure updates already waiting for profiles with the option turned off are marked Skipped and are not sent, even if the option is turned on later.
        -   An incident is now linked to its Microsoft Graph Security alert even when adding related details such as observables, configuration items, or MITRE techniques fails during ingestion, and the error is logged with its details. Previously, the incident was created without the link. An alert is also no longer aggregated into an unrelated incident when no matching incident is found.
-   **Version 10.5.5 - July 2026**

    Fixed: Restored the buildInputValue function in the Graph Security API transform, fixing SIR fields being mapped as empty when a referenced source field is missing from the alert response.

-   **Version 10.5.3 - June 2026**

    Changed: Replaced hardcoded endpoint path to system properties.

-   **Version 10.5.2 - March 2026**

    Fixed: Reintroduced a new column to filter alerts.

-   **Version 10.5.1 - February 2026**

    Fixed: Successful validation message getting displayed during configuration tile validation despite invalid credentials.

-   **Version 10.5.0 - December 2025**

    New: Upgraded all dictionary-level read-only fields to Strict Read-Only to enhance security and prevent unauthorized changes.This update ensures the server consistently enforces read-only behaviour across all UIs, scripts, and integrations.

-   **Version 10.4.13 - August 2025**

    Fixed: Improved Handling of Next Poll Date for Microsoft Graph Security Alert Integration on HTTP Failures.

-   **Version 10.4.8 - May 2024**

    The dependency on the new UI is removed.

-   **Version 10.4.7 - November 2023**

    Fixed: Updated the dependent application's \(Common Plugin for SecOps SIEM Integration\) version to the latest version.

-   **Version 10.4.6 - May 2023**
    -   New:
        -   The Microsoft Graph Security API - ServiceNow Security Incident Response integration has been upgraded to V2.0 API.
        -   Provides you with the ability to map MITRE ATT&amp;CK data in the Graph Security alert to the MITRE ATT&amp;CK field in the security incident.
    -   Fixed:
        -   One-Time Retrieval is not working on the scheduling page of the profile when we change the date format to dd-MM-YYYY for the Graph Security API.
        -   Microsoft Graph Security API Alert Ingestion Integration: Dark theme is not applied to all fields.
-   **Version 10.4.5 - September 2022**

    Changed: Performance fix.

-   **Version 10.4.4 - June 2022**

    Fixed: When there is a Business Rule on Observable/CI and task M2M records, which updates the SIR fields automatically. This occurs since SIR was not persisted at the creation time using SIEM, and the SIR fields are not getting updated. This issue has been resolved, and now SIR would persist first in DB, and then the M2M records are created.

-   **Version 10.4.2 - December 2021**

    Fixed: UI fixes.

-   **Version 10.4.1 - October 2021**

    Fixed: Added additional password-related policies.

-   **Version 10.4.0 - May 2021**
    -   Changed: When multiple alert fields are mapped to a SIR field and if one of the alert field value is NULL or blank, that doesnt empty the SIR field instead will map the values available.
    -   New: Alerts ingestion mechanism is improved to avoid missing alerts injestion during polling intervals
-   **Version 10.3.3 - December 2020**

    Changed: With Key Management Framework plugin, developers will have an ability to manage keys used for Password2 fields through crypto module definition.

-   **Version 10.0.6 - May 2020**
    -   The Microsoft Graph Security API is an intermediary service \(or broker\) that provides a single programmatic interface to connect multiple security providers \(Native to Microsoft as well as ServiceNow Partners\).
    -   The Microsoft Graph Security Alert Ingestion integration allows you to automatically fetch alerts from multiple security providers and convert them into security incidents and enable automated response actions.

**Parent Topic:**[ServiceNow Store - Security Incident Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-sir.md)

