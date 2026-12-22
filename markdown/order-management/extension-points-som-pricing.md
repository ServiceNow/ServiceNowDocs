---
title: Extension points in Pricing Management
description: Use extension points to call custom scripts from external sources that control pricing logic used in the Pricing Management feature of the Sales Customer Relationship Management \(Sales CRM\) applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/extension-points-som-pricing.html
release: brazil
topic_type: concept
last_updated: "2026-11-25"
reading_time_minutes: 4
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Extension points in Pricing Management

Use extension points to call custom scripts from external sources that control pricing logic used in the Pricing Management feature of the Sales Customer Relationship Management \(Sales CRM\) applications.

To access the available extension points, navigate to **All** &gt; **Pricing** &gt; **Administration** &gt; **Pricing Extension Points** and in the Extension Points list, select the desired extension point to view it.

<table id="table_kyr_lyr_c1c"><thead><tr><th>

Extension point

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_csm\_pricing.AttributeAdjustmentExtensionPoint

</td><td>

Customize the logic that determines the attribute adjustments for a product offering. You can extend the pricing engine logic without using the Attribute Adjustment \[sn\_csm\_pricing\_attribute\_adjustment\] table to fetch the adjustment values. This extension point is available only when the Product and Pricing Rules \(sn\_csm\_price\_mtrx\) application is installed.

</td></tr><tr><td>

sn\_csm\_pricing.AttributeBasedCostAdjustmentExtensionPoint

</td><td>

Customize the logic that determines attribute-based cost adjustments for a product offering. You can extend the pricing engine logic without using the Attribute Adjustment \[sn\_csm\_pricing\_attribute\_adjustment\] table to fetch the cost adjustment values. This extension point returns an adjustment type and an adjustment value for each characteristic set. The pricing engine rounds the result according to your currency settings, so your implementation can return raw values.

</td></tr><tr><td>

sn\_csm\_pricing.ContractAndEntitlementRenewalAdjustmentsExtensionPoint

</td><td>

Customize the logic that determines renewal adjustments on the pricing lines of contracts and entitlements.

</td></tr><tr><td>

sn\_csm\_pricing.CostExtensionPoint

</td><td>

Customize the logic for determining a base cost. Enables you to extend the pricing engine logic and not rely on a cost book and cost book line to fetch the base cost. This extension point returns a value and a status of Success or Failure for each line. The pricing engine rounds the result according to your currency settings.

</td></tr><tr><td>

sn\_csm\_pricing.DefaultCostBookExtensionPoint

</td><td>

Customize the logic for determining the default cost book used by the calling application, such as Quote Management. This extension point changes the default cost book logic for both the header and line of the calling application.

</td></tr><tr><td>

sn\_csm\_pricing.DefaultPriceListExtensionPoint

</td><td>

Customize the default price list logic used by the calling Sales CRM applications such as Quote Management or Order Management. This extension point changes the default logic for both the header and line of the calling application.**Note:** If you want to create additional context variables, use the Price List defaulting matrix to manage the price list default at the header level. Use this extension point only for use cases that can’t use the Price List defaulting matrix. In this case, the request contains values for all the context variables, in addition to the default context variables.

</td></tr><tr><td>

sn\_csm\_pricing.DeltaPriceCalculationExtensionPoint

</td><td>

Customize the logic that calculates delta prices, the price differences the pricing engine computes when quote lines or order lines change.

</td></tr><tr><td>

sn\_csm\_pricing.DerivedProductPriceExtensionPoint

</td><td>

Customize how the pricing engine finds the source lines that drive derived pricing. This extension point returns the encoded queries the pricing engine uses to look up account-level derived-priced products, such as sold products, and the lines that belong to the current header, such as a quote. This extension point is available only when the Product and Pricing Rules \(sn\_csm\_price\_mtrx\) application is installed.

</td></tr><tr><td>

sn\_csm\_pricing.FloorCeilingExtensionPoint

</td><td>

Customize the logic that determines the floor price and the ceiling price for a line instead of taking both values from the price list line.

</td></tr><tr><td>

sn\_csm\_pricing.HeaderRollupExtensionPoint

</td><td>

Customize the logic that rolls up line values to the totals on the transaction header.

</td></tr><tr><td>

sn\_csm\_pricing.LineChangeAnalysisExtensionPoint

</td><td>

Customize the logic that determines the delta price treatment applied to each line when the pricing engine analyzes line changes. This extension point returns a delta price treatment value for each pricing line.

</td></tr><tr><td>

sn\_csm\_pricing.LineRollupExtensionPoint

</td><td>

Customize the logic that rolls up values from child lines to their parent line, such as within a bundle.

</td></tr><tr><td>

sn\_csm\_pricing.ListPriceExtensionPoint

</td><td>

Customize the logic for determining a base list price. Enables you to extend the pricing engine logic and not rely on a price list and price list line to fetch the base list price.

</td></tr><tr><td>

sn\_csm\_pricing.NetPriceExtensionPoint

</td><td>

Customize the logic that calculates net price, including how manual adjustments cascade to the lines.**Note:** Unlike the list price, cost, and attribute adjustment extension points, a net price implementation must return rounded values, because its output feeds the later price point calculations.

</td></tr><tr><td>

sn\_csm\_pricing.PricingAdjustmentsExtensionPoint

</td><td>

Customize the logic that determines price adjustments for a product offering, such as adjustments that you can't support with a pricing matrix or that come from another system. Use this extension point in addition to, or instead of, the Standard Price Adjustment Matrix and the Configuration Component Price Adjustment Matrix. No default implementation is provided. The pricing engine runs your implementation only from a pricing plan step that uses the Apply Custom Adjustments action. The default pricing plan includes a Custom adjustments step \(sequence 70\) that runs after the matrix adjustment steps. To add the step to a custom pricing plan, see [Add or change a pricing plan step](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-pricing-step.md). The pricing engine rounds the result according to your currency settings, so your implementation can return raw values. This extension point is available only when the Product and Pricing Rules \(sn\_csm\_price\_mtrx\) application is installed.

</td></tr><tr><td>

sn\_csm\_pricing.RampRenewalUpliftCalculationExtensionPoint

</td><td>

Customize the logic for calculating renewal uplift pricing. Your inputs can include segment data, unit price, and term for each ramp segment.

</td></tr></tbody>
</table>