---
title: Using product offering recommendations in quotes
description: As a sales agent, you can use recommended product offerings to upsell or cross-sell additional products in your quotes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/using-prod-recommendations-quote.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using product offering recommendations in quotes

As a sales agent, you can use recommended product offerings to upsell or cross-sell additional products in your quotes.

## Product offering recommendations

Product recommendations appear as cards in the contextual side panel in the CRM Workspace when you're adding, updating, or viewing quote line items using the Catalog or Line items tab. Each card provides a recommendation to either upsell or cross-sell a product.

\[Omitted image "prod-recommendations-quote.png"\] Alt text: Contextual side panel in the CRM Workspace that displays product offering recommendation cards, which are described in the next section

Product recommendation cards display the following information:

-   Name and brief description of the recommended product offering.
-   Type of recommendation:
    -   Upsell: Sales strategy for upgrading customers to a better or enhanced version of a product that they're buying.
    -   Cross-sell: Sales strategy for selling additional products that are related to but different from the items that customers are buying.
-   Source product offering to which the recommendation applies.
-   Product pricing
-   Options to accept the recommendation and set the product quantity or dismiss the product offering recommendation.

When multiple cards are displayed, they're grouped by the line item that they're recommended for, starting with the most recently added line item. Within each group, cards are arranged by the order value that your product catalog admin set when creating the recommendation. The type of recommendation doesn't affect the order.

Recommendations are based on all line items in the quote, including the child line items of a bundle. A recommended product offering appears only once, even when several line items recommend it, and doesn't appear when it's already a line item in the quote. Only product offerings that are eligible for the quote appear, and prices come from the quote's price list.

The panel reads up to 20 active recommendations for all line items in the quote before it removes duplicates, product offerings already in the quote, and ineligible product offerings. So the panel can show fewer than 20 cards even when more recommendations exist. You can't change this limit.

## Recommendation process

When you add a product recommendation, the recommended product offering is added as a line item to your quote. For more information, see [Get additional product offering recommendations for quotes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-get-product-offer.md). After you add or dismiss recommendations, they’re moved to the recommendation history. Use the History \[Omitted image "history-prod-recommendations-icon.png"\] Alt text: icon in the Recommended products panel to view the recommendation history.

When you add an upsell recommendation, the recommended product offering is added as a new line item. The source line item stays in the quote.

-   **[Get additional product offering recommendations for quotes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-get-product-offer.md)**  
Get product offering recommendations to upsell or cross-sell additional products in quotes.

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

