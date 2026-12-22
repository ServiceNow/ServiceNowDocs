---
title: Source-to-Pay integration with SAP Ariba
description: The Source-to-Pay integration with SAP Ariba lets you handle sales orders, procurement, finance, and so on, in SAP Ariba from your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/source-to-pay-integration-sap-ariba.html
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

# Source-to-Pay integration with SAP Ariba

The Source-to-Pay integration with SAP Ariba lets you handle sales orders, procurement, finance, and so on, in SAP Ariba from your ServiceNow instance.

## Key features

With this application, you can perform the following:

-   Integration hub actions for invoices, cost centers, payment terms, purchasing organizations, departments, GL accounts, currencies, FX rates, invoice payment details, suppliers, and legal entities.
-   Create goods receipts in SAP Ariba.

## Prerequisites

-   Activate the Source-to-Pay integration with the SAP Ariba application from the ServiceNow Store. This automatically activates the SAP Ariba Spoke.
-   Set up [SAP Ariba Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/sap-ariba-spoke.md).

\[Omitted image "sap-ariba-overview.png"\] Alt text: Overview of Source-to-Pay integration with SAP Ariba

ServiceNow Store app plugins: sn\_sap\_ariba\_spoke.

**Note:** The Source-to-Pay integration with SAP Ariba depends on the [SAP Ariba Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/sap-ariba-spoke.md).

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## How it works

The subflows provide a plug-and-play experience for the integration scenarios. Integration Hub Actions provide the building blocks for Source-to-Pay subflows and connects to the SAP Ariba system through REST APIs.

