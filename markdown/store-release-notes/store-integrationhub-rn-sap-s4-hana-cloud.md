---
title: SAP S4 HANA Cloud Spoke release notes
description: Version history for the SAP S4 HANA Cloud Spoke application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-sap-s4-hana-cloud.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Integration Hub version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# SAP S4 HANA Cloud Spoke release notes

Version history for the SAP S4 HANA Cloud Spoke application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.3.2 - December 2026**
    -   Fixed:
        -   Fixed the corner case of page size of 0 logic for any Look up...Streaming actions
        -   to\_AddressUsage on an address without usage rows
        -   Aligned Look up Invoices Stream action's output fields with the right data type
-   **Version 1.3.0 - December 2024**

    Added 1 new spoke action.

-   **Version 1.2.1 - November 2024**

    Added more input/output fields for Look up Invoices action.

-   **Version 1.2.0 - September 2024**

    Added more output fields for 3 existing actions: Create Invoice, Look up POs Stream, and Look up Invoices Stream.

-   **Version 1.1.0 - August 2024**

    Added 11 Actions, sample remote table, sample outbound flow/sub-flow, and sample inbound flow/subflow.

-   **Version 1.0.0 - June 2024**
    -   SAP S/4 HANA Public Cloud spoke is built by Bristlecone Inc.
    -   SAP S/4 HANA Public Cloud spoke provides a list of actions that interact with SAP standard OData APIs. It provides the foundation to synchronize ServiceNow and SAP S/4 HANA Public Cloud, such as looking up suppliers, purchase orders, receipts, invoices, and so on.
    -   Given that SAP S/4 HANA Public Cloud is a highly customizable system, SAP S/4 HANA Public Cloud Spoke also showcases the design pattern that can support custom OData APIs and more standard OData APIs beyond what is out of the box.
    -   When both ServiceNow and SAP S/4 HANA Public Cloud do financial operations together, the possibilities are endless.

