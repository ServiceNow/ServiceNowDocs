---
title: Source-to-Pay integration with Oracle Financial Cloud
description: The Source-to-Pay integration with Oracle Financial Cloud lets you manage sales orders, procurement, finance, and so on, in Oracle Financial Cloud from your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/source-to-pay-oracle-fin-cloud-integration.html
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

# Source-to-Pay integration with Oracle Financial Cloud

The Source-to-Pay integration with Oracle Financial Cloud lets you manage sales orders, procurement, finance, and so on, in Oracle Financial Cloud from your ServiceNow instance.

## Key features

With this application, you can perform the following:

-   Look up Currencies, General Ledger \(GL\) accounts, Legal entities, Payment terms details, Plant Address, Cost Center, Purchasing Orgs, and Purchasing Groups from Oracle Financial Cloud.
-   Create or update Supplier locations in Oracle Financial Cloud
-   Create or update Supplier payment details in Oracle Financial Cloud
-   Create, update, or deactivate Suppliers in Oracle Financial Cloud

\[Omitted image "oracle-fin-integration-overview.png"\] Alt text: Overview of the Source-to-Pay integration with Oracle Financial Cloud

## Prerequisites

First, you must activate the Source-to-Pay integration with the Oracle Financial Cloud application from the ServiceNow Store. This automatically activates the Oracle Financial Cloud Spoke. Next you must set up [Oracle Financial Cloud Spoke](https://www.servicenow.com/docs/access?context=setup-oracle-fin-cloud&version=zurich).

ServiceNow Store app plugins: sn\_Oracle Financial Cloud\_spoke.

**Note:** The Source-to-Pay integration with Oracle Financial Cloud depends on the [Oracle Financial Cloud Spoke](https://www.servicenow.com/docs/access?context=oracle-fin-cloud&version=zurich).

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## How it works

The subflows provide a plug-and-play experience for the integration scenarios. Integration Hub Actions provide the building blocks for Source-to-Pay subflows and connects to the Oracle Financial Cloud system through REST APIs.

