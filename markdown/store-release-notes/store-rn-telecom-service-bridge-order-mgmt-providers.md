---
title: Service Exchange Order Management for Providers release notes
description: Version history for the Service Exchange Order Management for Providers application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-telecom-service-bridge-order-mgmt-providers.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 11
breadcrumb: [ServiceNow Store - Technology Provider Service Management version history release notes, ServiceNow Store version history release notes]
---

# Service Exchange Order Management for Providers release notes

Version history for the Service Exchange Order Management for Providers application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.5.2 - December 2026**
    -   All apps — v2.5.2
    -   Service Exchange \(SE\) Order Management for Providers
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   Untranslated "Table loaded" message PRB2107403, PRB2104405
    -   Foundation Data Sync for Providers
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   Removals skipped on upgrade PRB2144828
            -   Coalesce fields unvalidated PRB2099776
            -   Publish blocked on mixed Maintain sys\_id PRB2130495
            -   CMDB subscription issues PRB2100111
            -   Untranslated sync text PRB2099681
            -   Non-global entitlements missing PRB2099976
    -   Foundation Data Sync for Consumers
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   Removals skipped on upgrade PRB2144828
            -   Coalesce fields unvalidated PRB2099776
            -   Publish blocked on mixed Maintain sys\_id PRB2130495
            -   CMDB subscription issues PRB2100111
            -   Untranslated sync text PRB2099681
    -   Foundation Data Sync
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   Removals skipped on upgrade PRB2144828
            -   Reused cancelled data source PRB2137838
            -   Request stuck in New PRB2135301
            -   Coalesce fields unvalidated PRB2099776
            -   Publish blocked on mixed Maintain sys\_id PRB2130495
            -   Untranslated sync text PRB2099681
            -   Duplicate KB attachments PRB2099659
            -   Unneeded item comment PRB2100069
            -   Preview ignored conditions PRB2099780
            -   SB Admin lacked FDS Admin PRB2099661
            -   No sync if relationship empty PRB2098642
    -   SE for Providers
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   No OAuth scope \(pre-2.2.7\) PRB2140752
            -   Change parent remote task link PRB2101996
            -   Wrong source on deleted parents PRB2104393
            -   Non-global entitlements missing PRB2099976
            -   Poorly formatted warnings PRB2138443
        -   Changed
            -   Catalog admin role notice
        -   New
            -   Sync when help text
            -   2.5.x+ remote task definitions now resolve simultaneous updates to the same field: the conflict owner on the field mapping \(Provider, Consumer or Origin\) decides whose value is kept, and a work note records what was kept and discarded PRB2142061
    -   SE for Consumers
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   No OAuth scope \(pre-2.2.7\) PRB2140752
            -   UI policy/client scripts dropped PRB2095895
            -   Duplicate inactive RRPs PRB2120643
            -   Empty persona group connection PRB2098545
            -   Pre-flow blanked by revisions PRB2096212
            -   Duplicate variable entries PRB2145186
            -   Attachments missed on later sync PRB2129542
            -   Change parent remote task link PRB2101996
            -   Empty reference variables, 2.4.17 PRB2105440
            -   User group view changed PRB2100205
            -   Poorly formatted warnings PRB2138443
            -   Default ACL on REST services PRB2028515
        -   New
            -   Sync when help text
    -   SE Base
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Outbound vars overwritten PRB2126897
            -   No OAuth scope \(pre-2.2.7\) PRB2140752
            -   UI policy/client scripts dropped PRB2095895
            -   Removals shown as skipped PRB2092285
            -   Duplicate 2.3.x+ compatibility PRB2099719
            -   Simple trigger broke on clone PRB2082960
            -   HTML fields unsynced, RTD PRB2099922
            -   Duplicate KB attachments PRB2099659
            -   Off-boarding deleted other alias PRB2117972
            -   Off-boarding failed, no company PRB2119092
            -   State choices missing PRB2138204
            -   OAuth API hardened PRB2130138
        -   Changed
            -   Clearer off-boarding logs
        -   New
            -   Sync when help text
    -   SE Health
        -   Fixed
            -   UI policy/client scripts dropped PRB2095895
            -   Removals shown as skipped PRB2092285
            -   Protection policy read-only PRB2127494
            -   Empty error code categories PRB2106591
            -   Brazil onboarding images PRB2100444
            -   Scan panel ACL bypass PRB2038484
        -   Changed
            -   Lower severity for slow findings
        -   New
            -   Slow connection banner
            -   Errored queue records purged after 90 days
    -   SE Remote Process Sync Transport
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
            -   Errors left records Running PRB2112987
            -   Default ACL on REST services PRB2028515
    -   Transporter
        -   Fixed
            -   RRP/RTD lost on clone PRB2111481
        -   New
            -   Errored queue records purged after 90 days
-   **Version 2.3.31 - October 2026 \(Brazil\)**

    Service Exchange Health v2.3.31

    Fixed: Service Exchange Admin \(sn\_sb.admin\) can now deactivate a scan check from the scan\_check table view. \(PRB2082959\)

    Service Exchange for Consumers v2.3.31

    Fixed: Intermittent onboarding issues introduced in version 2.3.29 have been resolved. \(PRB2081177\)

-   **Version 2.4.17 - October 2026**

    Foundation Data Sync v2.4.15

    Changed: Improved the attachment sync strategy between provider and consumer.

    Service Exchange Remote Process Sync Transport v2.4.15

    Fixed

    -   Tightened OAuth client-credential token scope, limiting what a token can access. \(PRB2067950\)
    -   Removed the snc\_internal role requirement from the REST API that failed if the role was missing \(PRB2076065\)
    Service Exchange Health v2.4.15

    -   New
        -   When a connection goes down, some known issues are now auto-diagnosed and fixed, with the outcome logged on the resulting health issue.
        -   Connection health now tracks slow/down occurrences, resetting monthly.
        -   Overridden consumer updates now generate a visible error record instead of failing silently.
        -   Existing error code 999 unknown health issues converted to known issue types
    -   Changed: Stale slow/down status indicators now clear automatically once a connection recovers.
    -   Fixed: Fixed translation issues in scan-suite filtering, offboarding, and a connection status label. \(PRB2038126\)
    Service Exchange for Consumers v2.4.15

    -   New: Error code 999 health issues now include more context on what's affected.
    -   Fixed
        -   Fixed a localization issue found during a routine scan. \(PRB2083235\)
        -   Fixed embedded images appearing broken, or as raw HTML, when synced to the provider. \(PRB2076772\)
    Service Exchange for Providers v2.4.15

    -   New: Existing error code 999 unknown health issues converted to known issue types
    -   Fixed: Fixed catalog item variable-set order not carrying over when published as a Remote Record Producer. \(PRB2074741\)
    Service Exchange Base v2.4.15

    -   New
        -   Admins can upgrade a connection from legacy OAuth to Client Credentials directly from the connection record.
        -   Sync job frequency is now configurable via a system property instead of fixed
    -   Fixed
        -   Tightened OAuth client-credential token scope, limiting what a token can access. \(PRB2067950\)
        -   Fixed an issue blocking simultaneous inbound and outbound transforms on the same field. \(PRB2075724\)
        -   Fixed a Remote Record Producer publish issue where a dependent variable kept pointing to the prior version. \(PRB2074843\)
        -   Fixed a missing translation label on the Case table. \(PRB2083234\)
        -   The Service Exchange Admins group is no longer selectable as a task/problem assignment group. \(PRB2079342\)
    v2.4.15 Foundation Data Sync for Consumers Foundation Data Sync for Providers, Service Exchange Order Management for Providers Transporter: These releases update the application to version 2.4.15 with no functional changes outside of the mentions above.

-   **Version 2.4.10 - September 2026**
    -   Service Exchange Order Management for Providers — v2.4.10
        -   Fixed: Addressed release-verification issues with config-failure errors and stale inactive offerings on the request page. \(PRB2076821\)
    -   Service Exchange for Providers — v2.4.10
        -   Fixed
            -   Remote Choice Definitions with Account Secure could fail lookups for external integration users. \(PRB2054434\)
            -   An emoji in the off-boarding message blocked translation when switching languages. \(PRB2032117\)
        -   Changed: Provider Task activity stream now defaults to Additional Comments instead of Work Notes.
    -   Service Exchange Base — v2.4.10
        -   Fixed
            -   Near-simultaneous updates on provider and consumer could drop one side's change. \(PRB2029744\)
            -   output.ignore=true on a transform didn't actually exclude the field from the sync payload. \(PRB2066768\)
            -   The Case table lacked a proper label/plural, showing an auto-generated name to some users. \(PRB1923483\)
            -   A multi-row variable set on a record producer overwrote all rows with the last row's value. \(PRB2061638\)
        -   Changed: Restart Connection after a clone/upgrade now also reactivates capture definitions automatically.
        -   New: Added a scheduled sweep to reactivate capture definitions left inactive after a clone/upgrade.
    -   Service Exchange Remote Process Sync Transport — v2.4.10
        -   Fixed
            -   Onboarding could time out on slow connections, leaving OAuth credentials empty. \(PRB2064896\)
            -   OAuth credentials during onboarding were sent via URL query params instead of the request body. \(PRB2060125\)
    -   Transporter — v2.4.10: No functional changes.
    -   Service Exchange Health — v2.4.10
        -   Fixed
            -   Integration-user-naming scan check didn't validate the required prefix. \(PRB2023585\)
            -   Some pre-onboarding scan failures didn't generate an Issue record, hiding the block reason. \(PRB2025384\)
            -   Tightened ACLs on Health records; removed a console log exposing connection data. \(PRB2071380\)
            -   Fixed message alignment and a duplicate message on the admin-group scan check. \(PRB2067053\)
            -   Connection Dashboard now shows accurate inbound/outbound transport queue backlog counts.
        -   Changed: Consolidated two magic-link scan checks into one, gated on whether magic links are enabled.
        -   New:
            -   Added a clearer down-connection warning about data loss after 7+ days.
            -   Added a notification to admins when the Admin group has no users.
            -   Added warning messages for missing roles \(itil, cmdb\_read, personalize, import\_admin\).
-   **Version 2.2.25 - August 2026 \(Australia\)**

    Security enhancements applied.

-   **Version 2.1.46 - August 2026 \(Zurich\)**

    Security enhancements applied.

-   **Version 2.3.29 - August 2026**
    -   Fixed a security issue where a Foundation Data Sync manager could delete, archive, or modify another company's offering, subscription, or CMDB records. \(PRB2028446\)
    -   Fixed a security issue where a specially crafted company name or field label could execute a malicious script when displayed in a Foundation Data Sync error message. \(PRB2028450\)
-   **Version 2.3.18 - June 2026**
    -   Connections tab in the Service Exchange Center: Create, view, request, and offboard provider and consumer connections from a single location in the Service Exchange Center. Search and filter connections without navigating across multiple screens.
    -   Improved consumer registration and onboarding: Onboard consumers faster with a guided, step-by-step registration experience. Upgraded consumers are automatically redirected to this experience to receive clearer progress indicators during onboarding, and actionable messaging for failure and delay scenarios, minimizing onboarding friction and support dependency.
    -   Improved FDS capabilities:
        -   Improve your connection experience, by syncing Knowledge Base articles between provider and consumer instances.
        -   Reduce data inconsistencies by maintaining sys IDs for CMDB data and dependent relationships through transform maps.
        -   Ensure CI functionality is preserved on the destination instance by choosing to automatically create CI dependency relationships when relationship data is received from the source.
        -   Improved compliance through restricted data sync from non production instances to production instances for CMDB tables.
    -   Journal Field Framework enhancements:
        -   Increase flexibility in journal data synchronization between provider and consumer instances by mapping multiple source fields to a single target journal field.
        -   Configure journal fields such of type journal\_input fields alongside journal type, ensuring all journal entries are preserved during synchronization without requiring custom scripting
    -   Group-based persona assignments for Remote Catalog: Assign Remote Catalog personas to user groups so existing group-based access management practices extend to Remote Catalog, reducing administrative effort by managing access at the group level instead of individual users.
-   **Version 2.3.15 - May 2026**
    -   Fixed:
        -   Inbound Transform Execution
            -   Resolved an issue where inbound transforms could fail to execute due to permission-related constraints, ensuring reliable data ingestion and processing.
        -   Connection Entitlements Retention
            -   Fixed a condition where entitlements could be lost after a connection was interrupted and later re-established. Entitlements are now consistently preserved across reconnections.
        -   Improved Onboarding Error Handling
            -   Enhanced onboarding behavior so that, if an error occurs in an onboarding flow, a clear error message is presented instead of the process remaining in a “Work in Progress” state.
-   **Version 2.2.13 - April 2026 \(Australia\)**
    -   New:
        -   Added translations
        -   Change name from Service Bridge to Service Exchange
-   **Version 2.1.36 - April 2026 \(Zurich\)**
    -   New:
        -   Added translations
        -   Change name from Service Bridge to Service Exchange
-   **Version 2.0.75 - April 2026 \(Yokohama\)**
    -   New:
        -   Added translations
        -   Change name from Service Bridge to Service Exchange
-   **Version 2.3.9 - March 2026**
    -   New:
        -   Service Exchange Center
            -   Introduced the unified Health Dashboard for improved visibility into connections through a new Heartbeat capability, more accurate connection status, enhanced search and filtering, and centralized issue tracking with validation and resolution.
        -   Automated Onboarding
            -   Delivered automated Consumer–Provider onboarding with secure registration, automated pre‑ and post‑onboarding suite validations, improved retry and timeout handling including one‑sided consumer offboarding, and clearer onboarding states with actionable error messaging and recovery.
        -   Service Exchange Core
            -   Improved transport reliability, strengthened Remote Task error handling, enabled provider‑to‑consumer task variable updates, and ensured Remote Choice values remain accurate.
        -   Documentation
            -   Restructured Service Exchange documentation.
    -   Fixed:
        -   Improved resilience of RPS outbound \(PRB1918189\)
        -   RPS connection failures caused by malformed attachments \(PRB1969541\)
        -   Additional comments are not updated as expected \(PRB1984220\)
        -   Improved retry behavior during onboarding and Offboarding \(PRB1925551\)
        -   Corrected CI sync behavior after initial payload \(PRB1961406\)
        -   Improved handling of inbound email attachments \(PRB1920319\)
        -   Resolved Clone script conflicts \(PRB1966599\)
-   **Version 2.1.33 - March 2026 \(Zurich\)**

    Service Bridge renamed to Service Exchange

-   **Version 2.0.70 - March 2026 \(Yokohama\)**

    Service Bridge renamed to Service Exchange

-   **Version 2.2.5 - September 2025**

    No updates.

-   **Version 2.2.2 - August 2025**
    -   New:
        -   Journal Field Framework \(JFF\) - Remote Task
            -   Support all journal field types
            -   Support for historical journal sync
            -   Write journals as the real user
        -   Foundation Data Sync \(FDS\) \(Provider to Consumer Only\)
            -   Non-CMDB tables /w Transform Maps
            -   CMDB /w IH ETL and IRE
            -   Supported tables: CMDB, Asset, User, Group, Location, Company, Department
        -   Health Dashboard
            -   Proactive Issue Detection: Instance scan checks identify inconsistencies early, maintaining health via the Health Dashboard for findings and errors.
            -   Key Benefits: Enhances integration stability, reduces troubleshooting, offers error solutions, boosts productivity.
            -   Scan Suites: Provide on-demand/scheduled scans
        -   Magic Links: SSO login for consumers directly to resources in the provider instance
    -   Changed: Remote Task uses the new journal field framework.
    -   Fixed:
        -   Proper handling of HTML tags in journal fields
        -   Identity is missing in clone.
        -   \(Clone\) Remove Excludes on OOB table sys\_alias and replace with a post clone cleanup script
        -   Flow "Update Error Message on Remote Task" called but errors out after work note added
        -   \(RPS\) Ensure the OAuth tokens do not expire due to no transactions within 24 hours of expiration
        -   Service Bridge needs logging to inform customers when attachments are dropped, for example, per the Restrict File Extensions system property
        -   Related lists disappearing after adding or removing the related list on the table, Remote record producer
        -   RTD getting deleted with Refresh entitlements, Scheduled job
        -   "Create Remote Task for Provider" and "Create Remote Task for Consumer" buttons are visible for users without the role "sn\_sb.remote\_task\_creator"
        -   Clone - After clone, in target instances, existing/old Provider tasks data\(Variable, Comments, and attachments\) are missing.
        -   Reference variables do not list any values when certain variable attributes are set
        -   RRP Catalog Item Categories clone cleanup script errors and stops all clone cleanup scripts from completing
        -   RRP Catalog Item Categories cleanup script fails, causing all the subsequent cleanup scripts to not run post-clone
        -   The Change Request state \(close\) is not transferring to the Service Bridge Provider when the request is closed
-   **Version 2.1.30 - June 2025**

    No updates this release.

-   **Version 1.0.5 - February 2025**

    No updates this release.

-   **Version 1.0.0 - August 2024**

    Providers often struggle with inefficiencies in their ordering processes when working with customers who have their own ServiceNow instances. This lack of integration results in poor communication, manual order handling, and delays in fulfilling orders, negatively impacting service delivery and customer satisfaction. Order Management for Providers with Service Bridge offers seamless integration and automation to transform the ordering experience, making it faster, more accurate, and more satisfying for both providers and customers.


