---
title: Source-to-Pay integration with SAP
description: The Source-to-Pay integration with SAP lets you send purchase orders, receipts, and invoices created on the SAP from your ServiceNow instance. This integration helps in looking up or extracting primary data objects from SAP into ServiceNow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/source-to-pay-sap-integration.html
release: brazil
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Source-to-Pay integration with SAP

The Source-to-Pay integration with SAP lets you send purchase orders, receipts, and invoices created on the SAP from your ServiceNow instance. This integration helps in looking up or extracting primary data objects from SAP into ServiceNow.

## Key features

With this application, you can perform the following:

-   Integration hub actions for purchase requisition, purchase order, receipt, and invoices.
-   Create or update purchase orders in SAP.
-   Cancel purchase orders in SAP.
-   Create good receipts in SAP.
-   Create invoices in SAP.

\[Omitted image "source-to-pay-integration-sap-overview.png"\] Alt text: Overview of the Source-to-Pay integration with SAP ECC and SAP S4 HANA Public Cloud and OData

## Prerequisites

First, you must activate the Source-to-Pay integration with the SAP application from the ServiceNow Store. This automatically activates the SAP ECC, SAP S4 Public, and SAP S4 HANA OData Spoke. Next you must set up the following SAP ECC or SAP S4 HANA based on your requirement:

-   [SAP ECC RFC Spoke](https://www.servicenow.com/docs/access?context=sap-ecc-rfc-spoke&version=yokohama)
-   [SAP S4 HANA Public Cloud Spoke](https://www.servicenow.com/docs/access?context=sap-s4-hana-cloud-spk&version=yokohama)
-   [SAP S4 HANA OData Spoke](https://www.servicenow.com/docs/access?context=sap-s4-odata-spoke&version=yokohama)

The following are the ServiceNow Store app plugins:

-   sn\_sap\_ecc\_rfc\_spo.SAP\_ECC
-   sn\_s4\_hana\_cld\_spk.SAP\_S4\_HANA\_Cloud
-   sn\_hana\_odata\_spk.SAP\_S4\_HANA\_OData

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## How it works

The subflows provide a plug-and-play experience for the integration scenarios. Integration Hub Actions provide the building blocks for Source-to-Pay subflows and connects to the SAP system through REST APIs.

