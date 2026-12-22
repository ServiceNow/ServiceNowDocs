---
title: Get additional product offering recommendations for quotes
description: Get product offering recommendations to upsell or cross-sell additional products in quotes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/quote-get-product-offer.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Using product offering recommendations, Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Get additional product offering recommendations for quotes

Get product offering recommendations to upsell or cross-sell additional products in quotes.

## Before you begin

Your quote must have at least one or more line items and be in the draft state.

Role required: sn\_sales\_common.sales\_agent

## About this task

When you're working on a draft quote and adding or updating products, product offering recommendations are displayed as recommendation cards in the contextual side panel of your workspace. These cards identify the products that you can upsell or cross-sell, to complement or supplement existing products in your quote. When you accept a product offering recommendation, the product is added as a line item to your quote.

## Procedure

1.  In the CRM Workspace, select the **List** \[Omitted image "list-outline-24.svg"\] Alt text: view.

2.  Navigate to **Quotes** &gt; **All** and select the quote that you want to work on.

3.  Select the Catalog or Line Items tab.

    If the quote doesn't have at least one line item, add a line item.

    The contextual side panel displays any relevant recommended products for the quote.

4.  Review the recommended product offering cards and do one of the following:

    -   To accept a recommendation, change the quantity if needed and select **Add** in the card.

        The product is added as a line item to the quote. For an upsell recommendation, the source line item stays in the quote. When a configurable product is added from the recommendations panel, quote line items are created with default selections configured as set in the product offering definition. The product offering card is moved to the recommendation history.

    -   To remove a recommendation from the side panel, select **Dismiss**.

        The product offering card is moved to the recommendation history.

    You can review the recommendation history by selecting the History \[Omitted image "history-prod-recommendations-icon.png"\] Alt text: icon in the Recommended products panel.

5.  Continue reviewing the recommended offering cards and add or dismiss them as needed.


**Parent Topic:**[Using product offering recommendations in quotes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-prod-recommendations-quote.md)

**Related topics**  


[Configuring product offering recommendations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-offer-recommendations.md)

[Create a product offering recommendation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offer-recommendation.md)

