---
title: Vault Console release notes
description: Version history for the Vault Console application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-plat-sec-rn-vault-console.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 5
breadcrumb: [ServiceNow Store - ServiceNow AI Platform Security version history release notes, ServiceNow Store version history release notes]
---

# Vault Console release notes

Version history for the Vault Console application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.1.2 - December 2026**
    -   Changed: In Guided Vault, skipping the data classification step now opens a confirmation dialog before you continue.
    -   Fixed:
        -   Users with the admin or security\_admin role couldn't assign the sn\_vault\_console.vault\_console\_admin and sn\_vault\_console.vault\_console\_auditor roles to other users. These roles can now be assigned. \(PRB2135719\)
        -   Home page graphs included only the first 1,000 records, so counts could be understated. The graphs now include all matching records. \(PRB2079687\)
        -   The second graph on the Classifications page didn't load. It now loads correctly. \(PRB2111250\)
        -   In Guided Vault, the Protect data page stopped responding after the classification step, and the table stayed empty after a refresh. The page now loads and the table is populated. \(PRB2111249\)
        -   In Guided Vault, existing data classes didn't appear under Other Classes in the classification preview. They now appear there. \(PRB2111245\)
        -   The classification drilldown had pagination problems and gave no visual feedback during actions. Pagination and UI feedback now work correctly. \(PRB2113633\)
        -   The data discovery drilldown didn't show the job name, the donut chart had no tooltip, and the legend values didn't match the chart. The job name and tooltip now appear, and the legend values are consistent. \(PRB2121188\)
        -   AI Insights graphs merged tables with the same display name into a single bar and showed blank x-axis labels when a channel name was missing. Each table now has its own bar, and x-axis labels are no longer blank. \(PRB2112833\)
        -   The AI Insights summary appeared on instances where the skill that generates it isn't available. The summary now appears only when the skill is available. \(PRB2112801\)
        -   On the Tools page, the Classified data graph under Classification and the Continuous authentication classification status graph under Zero Trust Access showed a "visualization has not been configured" message when no classifications existed. They now show "No data." \(PRB2139169\)
        -   Security fixes
    -   Removed:
        -   Code Signing graphs have been removed from Vault Console.
        -   The refresh button on Vault Console graphs didn't work and has been removed.
-   **Version 3.1.1 - October 2026**
    -   New:
        -   Insights, an AI-generated summary of your data security posture, at the top of the Vault Console home page, covering data discovery, classification, and data protection, with a recommended next step for each area
        -   Code signing activity metrics in Vault Console, tracking create, update, and delete operations on code signing enabled records over the past week, and showing which tables hold the most such records
        -   Log Export Service export monitoring widget, showing total data exported over the past six months, the topics that export the most data, and the data exported by each topic so far in the current month
        -   ServiceNow Vault in Admin Home. Instances with a ServiceNow Vault entitlement show a ServiceNow Vault tile, where an administrator can install Vault Suite and then open Vault Console from the Configuration Console
        -   Default step-up authentication policies for Zero Trust Access, applied automatically when you install Zero Trust Access with ServiceNow Vault, and reviewable at any time from Vault Console
        -   Email notification when ServiceNow Vault onboarding completes on your instance
    -   Changed: Default policies provisioned for field encryption, data privacy, Zero Trust Access, and Log Export Service are now prefixed with Vault by Default, so you can distinguish policies that ServiceNow provisioned from policies your organization created
-   **Version 3.0.0 - September 2026**
    -   New:
        -   Insights, an AI-generated summary of your data security posture, at the top of the Vault Console home page, covering data discovery, classification, and data protection, with a recommended next step for each area
        -   Code signing activity metrics in Vault Console, tracking create, update, and delete operations on code signing enabled records over the past week, and showing which tables hold the most such records
        -   Log Export Service export monitoring widget, showing total data exported over the past six months, the topics that export the most data, and the data exported by each topic so far in the current month
        -   ServiceNow Vault in Admin Home. Instances with a ServiceNow Vault entitlement show a ServiceNow Vault tile, where an administrator can install Vault Suite and then open Vault Console from the Configuration Console
        -   Default step-up authentication policies for Zero Trust Access, applied automatically when you install Zero Trust Access with ServiceNow Vault, and reviewable at any time from Vault Console
        -   Email notification when ServiceNow Vault onboarding completes on your instance
    -   Changed: Default policies provisioned for field encryption, data privacy, Zero Trust Access, and Log Export Service are now prefixed with Vault by Default, so you can distinguish policies that ServiceNow provisioned from policies your organization created
-   **Version 2.2.9 - August 2026**
    -   The security\_admin role has been removed from the roles required to elevate to and administer Vault Console. All administrative tasks including that of viewing tools metrics across the dashboard is now available to the sn\_vault\_console.vault\_console\_admin. This change was made to conform with the principle of least privilege, ensuring administrators only elevate to roles they actually need.
    -   UI fixes to ensure interface elements are displayed according to entitlement settings.
-   **Version 2.1.0 - June 2026**

    This release advances Vault Console’s AI‑driven data protection by combining automatic classification and protection of custom applications and tables with continuous AI insights that surface sensitive data appearing in non‑protected channels. Together, these capabilities help customers proactively discover and secure sensitive data—including custom-built workloads—while maintaining development agility and system performance. AI-assisted workflows reduce manual effort by recommending classifications and protections, while integrated monitoring highlights potential data leakage risks in real time, all within a unified, enterprise-ready Vault experience with role-based controls, auditability, and licensing governance.

-   **Version 1.1.1 - May 2026**
    -   Manage and monitor cloud encryption metrics.
    -   Explore more detail for each metric in Vault console with View more data links.
    -   Get AI guidance with the Ask Now Assist panel in Vault console.
-   **Version 2.0.0 - March 2026**

    This release advances Vault Console’s AI‑driven data protection by combining automatic classification and protection of custom applications and tables with continuous AI insights that surface sensitive data appearing in non‑protected channels. Together, these capabilities help customers proactively discover and secure sensitive data—including custom-built workloads—while maintaining development agility and system performance. AI-assisted workflows reduce manual effort by recommending classifications and protections, while integrated monitoring highlights potential data leakage risks in real time, all within a unified, enterprise-ready Vault experience with role-based controls, auditability, and licensing governance.

-   **Version 1.1.0 - December 2025**
    -   New:
        -   Manage and monitor cloud encryption metrics.
        -   Explore more detail for each metric in Vault console with View more data links.
        -   Get AI guidance with the Ask Now Assist panel in Vault console.
-   **Version 1.0.0 - August 2025**
    -   Vault Console is an application that seamlessly integrates and automatically installs all plugins included in the ServiceNow Vault subscription.
    -   It empowers organizations to efficiently auto-classify sensitive data within workflows, such as Financial Services Operations \(FSO\) and Customer Service Management \(CSM\).

**Parent Topic:**[ServiceNow Store - ServiceNow AI Platform Security version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-plat-sec.md)

