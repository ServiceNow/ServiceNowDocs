---
title: Partner-tier pricing for self-service quotes
description: Partner-tier pricing sets the discount a partner can give and the products a partner can see, using rules layered on one shared catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/partner-tier-pricing-self-service-quote.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 2
keywords: [partner tier, pricing, discount, self-service quote, PRM]
breadcrumb: [Install Quote Management for Channel Partners, Install sales applications \(optional\), Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Partner-tier pricing for self-service quotes

Partner-tier pricing sets the discount a partner can give and the products a partner can see, using rules layered on one shared catalog.

## How tier rules work

Partner-specific pricing uses one shared catalog with rules layered on top by partner, tier, and region. You do not maintain a separate price book for each tier.

-   A tiered discount ceiling limits the discount a partner can give. For example, a program can allow an Elite partner a higher discount than a Premier partner. Tier names such as Elite and Premier are examples that a program defines, not fixed platform values.

-   Visibility rules hide products that a partner is not authorized to sell, such as federal products outside a federal program.


You configure the discount ceiling and visibility rules once, by partner tier and program. They then apply to every quote that the partner's team creates.

## How the enterprise review works with tier rules

The enterprise approval step still checks that the pricing on a submitted quote matches the partner's program and segment tier before the quote is finalized. The tier rules and the review work together, and one does not replace the other.

## What you configure

|Task|Notes|
|----|-----|
|Choose which fields the quote form shows.|The fields are predefined. You can add, remove, or hide columns to match the partner experience you want.|
|Assign a price list to a catalog.|The price list sets the default price that a partner sees for the products in that catalog. The Standard Price List is the default.|
|Set approval rules by quote amount, partner tier, and product category.|These rules use the same advanced approval framework as deal registration.|

Partner sales reps \(sn\_prm\_sales.partner\_b2b\_sales\_rep\) build the quote, add products, and apply a header-level discount in the Partner portal. For the steps, see [Create quotes using the Partner portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-a-self-service-quote.md).

**Parent Topic:**[Install Quote Management for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-quote-management-for-channel-partners.md)

**Related topics**  


[Quote creation via Self-Service for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/self-service-quote.md)

[Create quotes using the Partner portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-a-self-service-quote.md)

[catalog-indicative-pricing-deal-registration]

