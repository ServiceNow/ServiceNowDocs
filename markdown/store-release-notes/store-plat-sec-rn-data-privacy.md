---
title: Data Privacy release notes
description: Version history for the Data Privacy application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-plat-sec-rn-data-privacy.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - ServiceNow AI Platform Security version history release notes, ServiceNow Store version history release notes]
---

# Data Privacy release notes

Version history for the Data Privacy application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 9.1.2 - December 2026**
    -   This patch release improves stability and usability for policy management, tokenization, role-based access, localization and upgrades. It doesn’t add any new features.
    -   Policy management
        -   You can now publish channel-based real-time anonymization policies.
        -   The policy multi-select dropdown now stays open while you select several entries, and results filter as you type.
    -   Tokenization
        -   When you save a tokenization policy, its table settings no longer change unexpectedly.
        -   Privacy admins can now trigger de-tokenization jobs as well as create them.
        -   Fixed display issues and button behavior in the tokenization experience.
    -   Roles and access
        -   Users with the data\_discovery\_adminrole can now delete data patterns.
        -   Users with the now\_assist\_data\_privacy\_adminrole can now create and edit policies.
    -   Localization: Some interface labels were translated when they shouldn’t have been. They now display correctly in localized instances.
    -   Upgrade: Fixed an issue that caused a UI component to be skipped when upgrading from version 9.1.1. Upgrading to 9.1.2 now applies all updates as expected.
-   **Version 9.1.1 - October 2026**
    -   Admins can now configure policies for job-based anonymization - data/tables and catalog variables without using Active Data Patterns &amp; Target tables: Flexibility to define anonymization policies for jobs and catalog items without referencing Active Data Patterns or Target Tables.
    -   AICT Default Anonymization Policy to scrub sensitive data in traces and spans: Default anonymization policy to anonymize sensitive data in AICT span tables. The policy is defined on any AICT instance with DP or Vault license; requires user to manually trigger anonymization job before policy can act on sensitive data in the AICT tables.
-   **Version 9.0.2 - September 2026**

    New: Admins can now select child tables from different scopes when configuring policies. This enables more flexible policy management across parent and inherited child tables, allowing separate handling of inherited child table fields.

-   **Version 8.1.4 - August 2026**

    \*RTA not supporting selection of child tables from different scopes other than the scope of the policy\*All columns selected from parent automatically apply to children \(Need to add support for handling inherited child table field separately\)

-   **Version 8.1.1 - March 2026**
    -   Real-time alerting and blocking of sensitive data: Analyze user input in real time at the field level to identify sensitive data and alert users about potential sensitive data entry. You can also choose to block users from saving this information.
    -   Data logs for real-time sensitive data: Leverage real-time alerting and blocking capabilities to obtain insights into where sensitive data is being entered into the instance and by which users during interactive sessions.
    -   Real-time sensitive data-scanning for attachments: Scan attachments for sensitive data during user uploads into fields. If sensitive data is detected, the attachment is quarantined. This restricts the access and download of the file to the original document owner and authorized users until the admin reviews the files.
    -   Anonymization support for catalog variables: Anonymize sensitive data in catalog items \(including record producers\) using anonymization jobs \(in production and during cloning\).
    -   Condition-based data anonymization: Optional condition filter when running anonymization jobs to fine tune the scope of data to be anonymized
    -   Enhanced anonymization reporting: Demonstrate defensible compliance to regulators, auditors and internal teams using the new anonymization dashboard to provide quantitative insights into anonymization and data protection operations.
-   **Version 7.0.1 - February 2026**
    -   Detect and mask sensitive data during agent and requester conversations using Data Privacy for Virtual Agent
    -   AI/ML based data patterns for intelligent anonymization of sensitive data that is already on the platform
    -   Recurring data anonymization jobs
    -   Error logging to track and triage errors from anonymization jobs
    -   Anonymization of encrypted fields
-   **Version 6.0.1 - February 2026**

    View anonymized journal fields in Classic UI

-   **Version 7.0.0 - August 2025**
    -   Detect and mask sensitive data during agent and requester conversations using Data Privacy for Virtual Agent
    -   AI/ML based data patterns for intelligent anonymization of sensitive data that is already on the platform
    -   Recurring data anonymization jobs
    -   Error logging to track and triage errors from anonymization jobs
    -   Anonymization of encrypted fields
-   **Version 6.0.0 - February 2025**

    View anonymized journal fields in Classic UI.

-   **Version 5.0.1 - August 2024**

    Data Privacy for real time, support for journal fields.

-   **Version 3.0.1 - February 2024**
    -   Data pattern anonymization
    -   Real time Anonymization APIs support
-   **Version 2.0.0 - November 2023**

    New: Ability to pick groups for user data anonymization to support Right to be forgotten use case.

-   **Version 1.0.0 - February 2023**

    Provides organizations the ability to classify and anonymize sensitive data in production and sub-production environments based on various global, regional, and industry data privacy regulations.


