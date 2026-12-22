---
title: Configuring derived pricing
description: Automatically set the pricing for a product by deriving its pricing from other products or pricing sources such as transactional values in quotes or orders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configuring-related-product-pricing.html
release: brazil
topic_type: concept
last_updated: "2026-11-25"
reading_time_minutes: 11
keywords: [derived pricing, price list line, product offering source, product offering target, Derived Pricing Matrix]
audience: administrator
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
category: Configuration
---

# Configuring derived pricing

Automatically set the pricing for a product by deriving its pricing from other products or pricing sources such as transactional values in quotes or orders.

## Derived pricing overview

As a pricing admin or manager, you can define rules for deriving product pricing dynamically, relative to other products or transactional values such as the total contract value \(TCV\) or annual contract value \(ACV\). When products with derived pricing are added to a transaction, such as a quote or order, the derived pricing is applied automatically. The system manages the life cycle of derived lines by adding new system-generated lines when pricing rules require them, updating existing lines when pricing conditions change, and removing lines that no longer apply.

Derived pricing can be used in various scenarios. For example:

|Pricing scenario|Industry use case|
|----------------|-----------------|
|Price accessories relative to related base equipment|Manufacturing: Sell an extended warranty that is 10% of the price of a high-end industrial machine.|
|Price add-ons that are based on Product X and Y total|Telecom: Sell 24x7 support as an add-on that is 10% of all the subscription products in a quote.|
|Price add-ons based on a percentage of all products purchased|SaaS: Sell product support service as an add-on that is 15% of subscription fees for all software products purchased.|

Derived pricing for a product involves the following items, which you manage through the Derived Pricing Matrix:

<table id="table_nlg_5yh_mhc"><thead><tr><th>

Item

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Target product offering

</td><td>

Product offering for which pricing is derived.

</td></tr><tr><td>

Source product offering

</td><td>

One or more product offerings whose pricing is the basis for the target offering.

</td></tr><tr><td>

Transaction header value \(context variable\)

</td><td>

Field from the header for a transaction, such as quote, that is used as the pricing basis to calculate the derived price, such as the annual contract value \(ACV\).

</td></tr><tr><td>

Scope

</td><td>

Level from which the context variable is used:-   Bundle
-   Cart
-   Account

</td></tr><tr><td>

Formula calculation

</td><td>

Percentage used to calculate the derived pricing

</td></tr><tr><td>

Price point

</td><td>

Price at which the product is sold: -   Unit list price
-   Unit net price
-   Cumulative net price
-   Monthly recurring price
-   Annual recurring price

</td></tr><tr><td>

Aggregate

</td><td>

Formulas \(SUM, MIN, MAX, AVG\) used to determine a single derived product price when pricing is derived from more than one source product. Percentages and price floor and ceiling amounts are then applied as pricing adjustments to calculate the final derived product price.

</td></tr></tbody>
</table>## Scope: Quotes and orders

Derived pricing applies to both quotes and orders. When you configure rules in the Derived Pricing Matrix, the system automatically applies those rules to derived line items in both transaction types. The system handles all line-level changes \(adds, updates, and removals\) without requiring manual edits from agents.

## Automatic generation of derived pricing lines

The pricing engine generates the derived product lines for a transaction and aligns their dates to the source lines that fund them. Sellers add the source products and the derived product to the transaction; they don't work out how many derived lines are needed or what dates each line carries. Automatic generation is enabled by default. It runs when the **sn\_csm\_pricing.auto\_add\_target\_lines** property is turned on and **Auto create VLP lines** is selected on the quote. Both are on by default. To turn it off, see [Turn off auto-generation of derived pricing lines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-derived-pricing-auto-generation.md).

The pricing engine reads source lines from one of two origins, depending on the scope set for the derived product. For bundle and cart scope, it reads the source lines on the transaction itself, such as the quote lines that a seller adds. For account scope, it reads the source lines on the account's sold product records. To use account scope, activate the **Account** option for the **Scope** column of the Derived Pricing Matrix. See [Enable the Account scope option for derived pricing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/activate-account-option-derived-pricing.md). In either case, a source product can take any of the following shapes:

-   A standalone product
-   A bundle
-   A product within a bundle

Before automatic generation was available, sellers added each account-scope derived line themselves with start and end dates that matched the sources, recalculated those dates whenever a source changed, and split derived lines manually when a source split. A derived line whose dates didn't align with its sources was excluded from the price calculation without warning, so a date entered incorrectly produced an undervalued quote.

The following table describes how the pricing engine responds to the source products.

|Source condition|Result for the derived product|
|----------------|------------------------------|
|A source is ramped across multiple date ranges.|The pricing engine creates one derived line for each date range. When several sources are ramped, it segments the derived product on the most granular set of non-overlapping date ranges.|
|A ramp is added, changed, or removed.|The pricing engine adds, updates, or removes derived lines so that they match the new set of date ranges.|
|A seller adds a derived line whose dates don't align with the sources.|The pricing engine changes the dates on that line and creates additional derived lines to cover the remaining date ranges.|
|A contract is amended and a source line splits, such as an upsell part-way through the term.|The derived product splits the same way. A new derived line covers the period from the amendment date to the end of the term.|
|The derived product sits inside a bundle.|The pricing engine takes the most recent configuration of the derived product from the account's sold product records, then adds both the bundle line and the derived line to the transaction.|
|The sources belong to more than one contract.|The pricing engine generates the derived lines from the sold products across those contracts. A derived line can extend beyond the end date of a contributing contract.|

When derived lines already exist for the product, the pricing engine uses one of them as the reference line and copies its priced characteristics and context variables to every line it creates. On a new transaction, the reference line is the derived line that the seller added. On an amendment or a renewal, it's the most recent derived line in the account's sold product records.

The Derived Pricing Matrix v2 supports auto-generation of derived pricing lines.

## Date segments with term-aware pricing

ServiceNow uses the stateless date-segments approach to generate derived pricing. For subscriptions, this method performs the following steps:

1.  Analyzes all source product start and end dates to identify time boundaries
2.  Creates one non-overlapping target segment for each distinct time interval
3.  Calculates cumulative net price for active sources, accounting for monthly recurring price and months in each segment
4.  Applies a fixed percentage \(for example, 10%\) to derive the target product price
5.  Optionally applies a manual discount to the target product
6.  Sets the **System generated** field on each target line it creates

For how the pricing engine calculates the derived price for each segment, including what happens on an upsell, downsell, or renewal, see [Calculating derived pricing for subscription products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/calculating-derived-pricing-subscriptions.md).

## System-generated derived pricing lines

Derived lines that the pricing engine creates have the **System generated** \[**system\_generated**\] field set to true. Derived lines that a seller adds keep this field set to false. Use the field to tell the two apart in reports, integrations, and downstream business logic.

While **Auto create VLP lines** is selected on the quote, the pricing engine manages system-generated lines, so sellers can't change, copy, or delete them.

-   Saving a change to the start date, end date, price list, term, unit of measure, or quantity shows `System generated quote lines cannot be modified`.
-   Deleting the line shows `Cannot delete auto added VLP line <number>, as Auto create VLP lines on Quote is true`.
-   **Copy** isn't available for the line.

To manage the derived lines manually on a quote, clear **Auto create VLP lines** on the quote. See [Turn off auto-generation of derived pricing lines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-derived-pricing-auto-generation.md).

The pricing engine sets the line type and line action of each line it generates based on the transaction, as listed in the following table.

|Transaction|Line type|Line action|
|-----------|---------|-----------|
|Amendment|Amend|Add|
|Renewal|Renew \(New when the reference line isn't from a sold product\)|Add|
|Upsell|Upsell|Add|
|Date range not covered by any source line|No change|No change|

On a renewal, the pricing engine removes system-generated derived lines when every source line is canceled, renewed, or unchanged. When every source line is canceled, the derived line becomes a Cancel line with action Change.

A system-generated line can span a date range that reaches past the end of one contributing contract, so date validation is relaxed for these lines.

Generated lines, including sold product lines, derived product lines, and other generated lines, take the auto-renew value from the sold product. Only sold products in the transaction currency contribute to a derived price.

## Floor and ceiling prices on derived products

For a derived product, the pricing engine applies the floor and ceiling prices again after it calculates the derived price, so the final price stays within the floor-to-ceiling range. If the derived price can't be calculated, the floor and ceiling prices aren't applied.

On amendment and renewal quotes:

-   No change lines, and lines that keep their original prices reuse the floor and ceiling adjustments from the original line.
-   On Cancel lines with action Change, the floor and ceiling prices are applied as negative amounts, which reverses them.
-   Renewal lines apply the floor and ceiling prices from the current price list line.

## Cached derived price rule results

Derived pricing caches the rule matrix result for each source and target product offering pair. Caching reduces repeated rule matrix evaluations and improves derived pricing performance across scenarios. The performance improvement is most significant for account-level derived pricing, where accounts with thousands of sold products can require the rule matrix to evaluate a large number of source and target product offering pairs.

The cache is enabled by default, and cached results expire after 72 hours. To evaluate the rule matrix on every request instead, set the **sn\_csm\_pricing.derived\_price\_cache\_enabled** property to `false`. Use the **sn\_csm\_pricing.derived\_price\_cache\_ttl\_hours** property to change how long cached results are kept. For more information, see [Pricing Management properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/pricing-management-properties.md).

To refresh cached results daily, activate the Derived Price Rules Cache - Scheduled Refresh scheduled job. The job is inactive by default.

Changes to the Derived Pricing Matrix v2 don't automatically invalidate existing cached results. If you want rule changes to take effect before the cached results expire, use one of these methods:

-   Refresh the cache on demand. Open the Derived Price Rules Cache - Scheduled Refresh scheduled job and select **Execute Now**, or run `new sn_csm_pricing.DerivedPriceCacheWarmer().run()` from a background script. Refreshing the cache re-evaluates the existing cached results against the current matrix.
-   Delete the affected cached results. Delete rows from the Derived Price Rules Cache \[sn\_csm\_pricing\_der\_rules\_cache\] table. You can delete all cached results or only the results for the affected target product offering.

## Reviewing how a derived price was calculated

To see how a derived price was calculated, open the quote, go to the line items, and select the **Show adjustments** icon \(%\) on the derived line. Under **Auto adjustments**, the **Price adjustments** panel lists one automatic adjustment for each source product, such as 10% of IT Service Management. To see where each adjustment comes from, open the derived quote line and select the **Price adjustments** tab. **Contributing quote line item** names the source line, or **Contributing sold product** names the source when it's a sold product on the account. When a floor or ceiling price applies to the derived line, the panel shows the floor or ceiling adjustment, such as Applied floor price of $1,000.00, instead of the source adjustments.

## Limitations for derived pricing

-   Derived pricing does not work for quotes of type sales agreements.
-   Rules can use transaction header or transaction line context variables only. A row can use a header variable or a source product condition, not both.
-   Target Product Offering and Product Offering conditions must use the is operator.
-   A product offering that is the parent in a product offering relationship, such as a bundle, can't have **Derived price** selected on its price list line.
-   Rule chaining isn't supported: a product offering can't be a source in one row and a target in another.

## Setting up derived pricing

To implement derived pricing, complete these tasks:

<table id="table_wj5_chs_lhc"><thead><tr><th>

Task

</th><th>

Description

</th><th>

Role

</th></tr></thead><tbody><tr><td>

[Enable related \(derived\) pricing for a price list line](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-price-list-line.md)

</td><td>

When creating a price list line, select the **Derived price** option.You can also set the **Floor price** and **Ceiling price** for a price list line. Floor and ceiling prices apply to products without derived pricing too.

</td><td>

Pricing admin or manager

</td></tr><tr><td>

[Create rules for derived product pricing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-derived-pricing-source.md)

</td><td>

Use the Derived Pricing Matrix to define the product relationships and calculations used when deriving product pricing.

</td><td>

Pricing admin or manager

</td></tr></tbody>
</table>