---
title: Price and quantity ramps
description: Price and quantity ramps enable sales agents to set incremental increases in product pricing and quantity deals over the duration of a customer contract or subscription period.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/defining-products-with-ramps.html
release: brazil
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 6
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Price and quantity ramps

Price and quantity ramps enable sales agents to set incremental increases in product pricing and quantity deals over the duration of a customer contract or subscription period.

## How ramps work

Different product adoption scenarios by customers can affect product pricing and quantities for subscription products or products under contract. For example, customers might want to scale their purchases over time, based on product use that increases annually as the company grows. Changes to products in subscriptions or contracts, such as changes to product characteristics or quantity, can cause pricing or quantity increases that must be applied.

Ramps provide a flexible pricing structure for sales agents to schedule pricing and quantity increases over specific time periods, called ramp segments. During the quote process, sales agents can create ramps for configurable products.

**Note:** Products that can have ramps must have the **Pricing method** set to Recurring and the **Enable ramps** option selected. Your product catalog admin sets those options when [creating a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md).

Products that have a product specification, or that have an offering with a specification in their hierarchy, can't have ramps.

Ramps can be defined using yearly, quarterly, or custom structures. Yearly and quarterly ramps generate ramp segments automatically based on the selected term and frequency. Custom ramps allow agents to define ramp segments with flexible durations, rather than relying on automatically generated segments.

The following example shows the ramp settings used to create ramps for a configurable product offering. The Price ramp details section displays the ramp segments that are generated automatically for the configurable product and its child lines.

\[Omitted image "price-ramps-quote-details.png"\] Alt text: Ramp settings for a quote line of a parent product offerings that are used to generate the ramp segments and associated pricing for the parent and child quote lines.

Sales agents provide the following items to generate the ramps for a quote line:

-   **Start date** and **End date**. The default dates come from the quote line. The agent can enter a different start or end date, which the system uses to update the settings accordingly. These dates are used with the **Term** to calculate the ramp segments. The start date is used as the starting date for the first ramp segment.
-   **Ramp type**: Yearly, quarterly, or custom. Yearly and quarterly ramps generate segments automatically based on the selected frequency and term. Custom ramps allow agents to define and manage ramp segments manually.
-   **Term**: Length of time, in months, for the ramps. The maximum term is 60 months. The Term is used with the Ramp type \(Start date and End date\) to determine the segments created.
-   **Annual % Increase**: The percentage increase for each later year of the ramp, shown as API % on the quote. On a yearly ramp, the pricing engine applies it from the second segment, each time on the price of the segment before it. API % isn't applied to custom ramps. If the **Term** of a yearly or quarterly ramp isn't a whole number of years or quarters, API % isn't applied to any segment.
-   **Segment**: The number of time periods in the ramp to be created. Segments are determined as follows:
    -   Yearly ramp type: If the **Term** is a multiple of 12, the number of segments created is equal to the term/12. Each segment term is 12 months. If the **Term** isn’t a multiple of 12, the number of segments is term/12 +1, where the first segment is less than 12 months, but the other segments are 12 months each. Also, the first segment can be partial months.
    -   Quarterly ramp type: If the **Term** is a multiple of 3, the number of segments is equal to term/3. Each individual segment term is 3 months. If the term is not a multiple of 3, the number of segments is equal to \(Term/3+1\) with the first segment less than 3 months while the rest of the segments are 3 months each. The first segment can be partial months, such as 8 months, 5 days based on the **Start date** and **End date**.

For example, a 36-month yearly ramp has a cumulative net price of $144,000 for the first segment and an API % of 10. The second segment is $158,400 and the third is $174,240.

The **Cumulative ramp price** of a ramped quote line is the total of the cumulative net prices of all its segments. In the example, the Cumulative ramp price is $476,640.

## Ramp generation and validation

For bundled products, the ramps generated for the parent line and its child lines have segments with the same ramp type \(yearly or quarterly\) and term.

-   If the parent line has a ramp, ramps are created automatically for all the child lines.
-   If the parent line is not ramped, all the child offers can be ramped independently.

## Ramp benefits

Ramps provide the following benefits:

-   Flexible pricing structures for customers, to align with their product adoption phases. For example, you can start with lower product pricing in the first ramp segment, to reduce initial costs and overcome buyer hesitancy.
-   Scaled revenue optimized over time as product usage grows.
-   Automatic calculations of ramp segments and pricing, minimizing errors in manual calculations made by sales agents.

## Ramp limitations

Ramps have certain limitations.

-   Ramps aren't supported for these features:
    -   Quotes of types sale agreement
    -   Multiple configurations
    -   Product inventory \(not applicable\)
-   Ramps for order lines are displayed, but order changes to ramps by order agents aren't supported. Order Management supports viewing price and quantity ramps on order line items to provide visibility into planned pricing and quantity changes over time. All ramp creation and management is performed in Quote Management.
-   Ramps for sold products \(SP\) are displayed just like any other line, but Modify, Add, Change, Delete \(MACD\) operations aren't supported for sold products.

## Setting up ramps

Configuring ramps involves the following tasks:

<table id="table_xrz_tzj_dcc"><thead><tr><th>

Task

</th><th>

Description

</th><th>

Role

</th></tr></thead><tbody><tr><td>

[Enable ramps in product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

</td><td>

When creating a configurable product offering: -   Set the **Pricing method** to Recurring, which makes the **Enable ramps** option available.
-   Select the **Enable ramps** option, which lets sales agents create ramps for the offering in a quote line.

</td><td>

Product catalog admin

</td></tr><tr><td>

[Add price ramps on a quote line item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-price-ramps-on-a-quote-line-item.md)

</td><td>

Define the ramp settings for the quote line and generate the ramps. After creating the ramps, agents can update the settings, such as the **Ramp type** or **Annual % Increase** to recalculate the ramp segments automatically.

</td><td>

Sales agent

</td></tr></tbody>
</table>