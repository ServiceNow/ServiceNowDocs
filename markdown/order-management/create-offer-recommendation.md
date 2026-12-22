---
title: Create a product offering recommendation
description: Create product offering recommendations that can be used by your sales agents to upsell or cross-sell additional products in quotes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-offer-recommendation.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configuring product offering recommendations, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering recommendation

Create product offering recommendations that can be used by your sales agents to upsell or cross-sell additional products in quotes.

## Before you begin

Review the product offerings that your sales agents can add to quotes, then determine the complementary and supplementary products that can be recommended to upsell or cross-sell additional products for those products. The source product offerings and also the recommended product offerings must be published in the product catalog.

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm\_ra.product\_recommendation\_author

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Recommendations** &gt; **Product Catalog Recommendations** and select **New**.

    Fill in the form.

<table id="table_upb_2sv_xdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source product offering

</td><td>

Product for which a recommended product offering is to be defined. The source product can be a simple or complex product. Select from the list of published product offerings.

</td></tr><tr><td>

Recommended product offering

</td><td>

Product recommended for the source product offering. Select from the list of published, sellable product offerings other than the source product offering.

</td></tr><tr><td>

Type

</td><td>

Option that indicates the type of recommendation: -   Upsell: Recommendation for upgrading or enhancing the source product, for example a better or bigger version of a product.
-   Cross-sell: Recommendation for buying a product that is related to but different from the source product.
The default is Upsell.

</td></tr><tr><td>

Active

</td><td>

Option that indicates the recommendation is active and displayed to agents when they're adding or updating quotes and quote line items. To deactivate the product offering recommendation, deselect this option.

This option is selected by default.

</td></tr><tr><td>

Order

</td><td>

Number that determines the sequence in which the recommendation is displayed in the contextual side panel of the CRM Workspace. The default is 10.

</td></tr><tr><td>

Description

</td><td>

Brief description of the offering recommendation.

</td></tr></tbody>
</table>4.  Select **Save**.

    You can't save a recommendation that uses the same product offering as the source and the recommendation, or one with the same source and recommended product offerings as an existing recommendation, even an inactive one. You get one of the following messages: `Source product offering and recommended product offering must be different.` or `*recommended product offering* product offering recommendation is already recommended by the *source product offering*.`

    The product recommendation card for the product is displayed to your agents when they're updating a quote that has the source product offering for this recommendation. For more information on how sales agents use product offering recommendations, see [Get additional product offering recommendations for quotes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-get-product-offer.md).


**Parent Topic:**[Configuring product offering recommendations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-offer-recommendations.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

