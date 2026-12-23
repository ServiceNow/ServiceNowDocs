---
title: Security Incident Response integration with AWS SecurityHub release notes
description: Version history for the Security Incident Response integration with AWS SecurityHub application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-secops-rn-sir-int-aws-security-hub.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Security Incident Response version history release notes, ServiceNow Store - Security Operations version history release notes, ServiceNow Store version history release notes]
---

# Security Incident Response integration with AWS SecurityHub release notes

Version history for the Security Incident Response integration with AWS SecurityHub application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.1.5 - December 2026**
    -   Fixed:
        -   The Active field on AWS Security Hub Findings Profiles, including the Active checkbox on the List View, is now read-only until the profile configuration is complete. This prevents users from enabling a profile before it is fully configured. Complete all sections of the configuration and click Finish before activating the profile.
        -   AWS Security Hub integration error logs now identify the failed component and include the profile, run, finding, or incident IDs, along with the actual error text.
        -   Security Incident creation and aggregation notes from AWS Security Hub findings now appear in the SIR Automation activity instead of the Work notes. Notes are also logged for findings without a Source URL \(for example, Amazon Inspector findings\). For these findings, the “Click here” Security Hub link is omitted.
        -   Fixed AWS Security Hub profile column selection. Fields selected in All Finding Fields now remain selected after their import columns are created, and the profile no longer remains on "Columns are importing" after the import completes.
-   **Version 1.1.4 - September 2026**

    Fixed: Profile mapping section now renders the fields handling the empty column labels.

-   **Version 1.1.2 - June 2026**

    Fixed: Added OOB field translations for Priority, Category and Configuration Item fields.

-   **Version 1.1.1 - May 2026**
    -   Fixed:
        -   SIRs are not created from SIEM ingestion due to "Secure Notes" access issue to Crypto module since Yokohama upgrade is fixed.
        -   Access issues for Security Analyst on querying tables.
-   **Version 1.1.0 - December 2025**

    New: Upgraded all dictionary-level read-only fields to Strict Read-Only to enhance security and prevent unauthorized changes. This ensures the server consistently enforces read-only behaviour across all UIs, scripts, and integrations.

-   **Version 1.0.3 - August 2025**

    Fixed: Blank SIR's getting created due to gr.update in Process Raw Data.

-   **Version 1.0.2 - March 2025**

    Fixed: Version 1.0.2 of "Security Incident Response integration with AWS SecurityHub" includes a bug fix.

-   **Version 1.0.1 - November 2024**

    AWS Security Hub integration with Security Incident Response is a new SIEM integration. The AWS Security Hub integration enables SIR to ingest Security Hub findings and create corresponding security incidents.


**Parent Topic:**[ServiceNow Store - Security Incident Response version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/sn-store-rn-secops-sir.md)

