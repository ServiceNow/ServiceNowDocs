---
title: SAP Fieldglass spoke release notes
description: Version history for the Integration Hub SAP Fieldglass spoke on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-sap-fieldglass.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Integration Hub version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# SAP Fieldglass spoke release notes

Version history for the Integration Hub SAP Fieldglass spoke on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.3.4 - December 2026**
    -   Fixed:
        -   Required input field's date format for Upload Time Sheets action
        -   Descriptions for Configuration template's hints and defaults
-   **Version 1.3.1 - August 2026**

    Fixed: Approve and Reject action needs to be modified because dynamic inputs cannot be selected for reference-type fields. The input type should be changed from Reference to String to enable dynamic value mapping during workflow execution

-   **Version 1.3.0 - June 2026**

    Security patch for non-glide ACLs

-   **Version 1.2.1 - October 2023**
    -   Fixed:
        -   Improvements in the installation performance.
        -   Multiple flows configured to run as User instead of System.
-   **Version 1.2.0 - September 2023**

    Added authentication template.

-   **Version 1.1.5 - March 2023**

    Fixed: Fixed bugs in the Look up Pending Approvals, Get Work Order Offer, and Look up Reject Reasons actions.

-   **Version 1.1.1 - March 2022**

    Fixed: This version includes a fix for the crypto module error.

-   **Version 1.1.0 - October 2021**

    Fixed: Security bug.

-   **Version 1.0.0 - November 2020**

    The SAP Fieldglass Spoke provides a list of actions that interact with SAP Fieldglass. It provides the foundation to interact with Fieldglass's both Buyer and Supplier REST API. Given that SAP Fieldglass is a highly customizable system, SAP Fieldglass Spoke also showcases the design pattern that can support additional use cases beyond what is out of the box.


