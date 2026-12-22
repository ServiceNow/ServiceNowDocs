---
title: Managing the price basis for MACD products
description: As a pricing admin or manager, you can control how prices are calculated for sold products after negotiating changes during quoting or when contract modifications occur to quote lines.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/net-pricing-sp-contracts.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Managing the price basis for MACD products

As a pricing admin or manager, you can control how prices are calculated for sold products after negotiating changes during quoting or when contract modifications occur to quote lines.

With the Delta Price Treatment Matrix, you can specify how pricing is to be handled after changes occur that affect the pricing basis. For example, you can specify the following types of pricing treatments:

-   Apply Fresh Prices: Use current list pricing as the basis.
-   Use Original Prices: Use original list price as basis for calculation.
-   Retain Original Attribute Adjustments: Original attribute adjustments calculated from original list price.
-   Set Net Prices to Zero; Zero out pricing for the line item.
-   Honor Renewal Adjustments: Renew line items at prices specified in renewal adjustments.

The Delta Price Treatment Matrix includes the following rules by default. The pricing engine checks them in order and applies the first rule that matches.

|Condition|Delta price treatment|
|---------|---------------------|
|Action is Disconnect|Set Net Prices to Zero|
|Action is Suspend|Set Net Prices to Zero|
|Line Type is Renew and Change Variables includes Product Offer Characteristics|Apply Fresh Prices|
|Line Type is Renew|Honor Renewal Adjustments|
|Change Variables includes Product Offer Characteristics|Retain Original Attribute Adjustments|
|Any other line|Use Original Prices|

A line that has no original contract line, such as a product that you add to an amendment or renewal quote, uses Apply Fresh Prices.

Lines that derived pricing generates skip the matrix in these cases: No change lines and Cancel lines with action Change use original prices, Cancel lines with action Disconnect are set to zero, and Renew lines with action Add honor renewal adjustments.

The Delta Price Treatment Matrix uses the line type and line action of each quote line as inputs. For the values that amendments and renewals set, see [Line type and line action fields for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-quote-tm-line-type-action-fields.md).

