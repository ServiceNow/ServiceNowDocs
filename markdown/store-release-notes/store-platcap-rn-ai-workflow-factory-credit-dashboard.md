---
title: AI Workflow Factory Credit Dashboard release notes
description: Version history for the ServiceNow AI Workflow Factory Credit Dashboard application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-platcap-rn-ai-workflow-factory-credit-dashboard.html
release: store
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# AI Workflow Factory Credit Dashboard release notes

Version history for the ServiceNow® AI Workflow Factory Credit Dashboard application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.0.15 - November 2026**
    -   Fixed issues
        -   1. Access controls enforced on daily usage data
            -   Daily usage data in the Credit Dashboard now respects the same access controls as the rest of the application. Only users with the sn\_aiwf\_credit.credit\_adminrole \(or admin\) can view daily financial consumption and peak reading details.
        -   2 Peak capability credits calculated per contract quarter
            -   Credits for peak capabilities \(ATF Cloud Runner, Developer Sandbox\) were overcounted. Peak usage was charged on every day held rather than once per period, and the 90-day rolling window let a peak carry into the next quarter.
            -   Peak capabilities are now charged once per closed contract quarter, on the quarter's last day, based on that quarter's peak.
            -   A quarter that is still open appears as Pending, with the peak so far displayed for reference. It doesn't count against capacity remaining.
            -   A quarter that has closed but hasn't been booked yet appears as closed, charge not yet booked until the next daily run books it.
            -   On upgrade, a fix script automatically corrects existing ledger records. No action is required.
        -   3. Dashboard populates on initial install
            -   The Credit Dashboard no longer shows - No capabilities are configured for this instance after a fresh install without demo data. Capabilities are now set up automatically within a few minutes of installation.
-   **Version 1.0.13 - October 2026**

    A ServiceNow-instance dashboard for customer admins to see how their AI Workflow Factory Prime SKU credits are being consumed. It aggregates raw usage from each capability's DEF ID \(records, users, lanes, instances\), applies the MDM-hosted rate card to convert usage into funds, and shows both per-capability burn and total funds remaining against the customer's purchased pool.


**Parent Topic:**[ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-platcap-rn-other-landing.md)

