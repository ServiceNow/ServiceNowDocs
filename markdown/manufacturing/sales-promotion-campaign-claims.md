---
title: Sales promotion campaign data model
description: A sales promotion is a marketing strategy of implementing new ideas to increase sales, raise brand awareness, and provide discounts to the customers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/manufacturing/sales-promotion-campaign-claims.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Data model, Reference, Manufacturing Commercial Operations]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Sales promotion campaign data model

A sales promotion is a marketing strategy of implementing new ideas to increase sales, raise brand awareness, and provide discounts to the customers.

## Introduction to sales promotion campaign claims

Manufacturers or Original equipment manufacturers \(OEMs\) announce the sales promotion discounts or offers to the dealers. These promotions are applicable to a set of customers or all the customers based on the OEM marketing strategies. The dealer agents can raise the promotion claims to OEMs for the reimbursement of the discounts or offers provided during the sales process. The sales promotion feature enables the dealer to raise the claims post sales, which can be approved or rejected by the OEM depending on the claim case.

Sales promotion has three main parts:

-   Creation of sales promotion by the OEM
-   Creation of claim against the promotion by the dealer
-   Review and reimbursement of the claim by the OEM

The following diagram shows the entities and their relationships within the Sales promotion campaign claim application.

\[Omitted image "Data-model-sales-promotion.png"\] Alt text: Decorative

## Bulk Import Sales Promotion claim

The sales promotion supports bulk import functionality, where the dealer sales agents can import a spreadsheet with multiple claims for review and approval. To enable bulk import, you must customize it on the Customer Service Management \(CSM\) or Business Location Service Portal \(BLSP\) portals.

To learn more about the Business Location Service Portal, see [Using the Business Organization Support Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/using-blsp-portal.md).

-   **[Sales Promotion Campaign Claim tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/sales-promotion-campaign-claim-table.md)**  
The sales promotion campaign claim tables store the promotion, case, and claim details used to manage sales promotion campaigns in Manufacturing Commercial Operations.

**Parent Topic:**[Data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/data-model.md)

