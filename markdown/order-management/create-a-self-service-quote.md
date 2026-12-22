---
title: Create quotes using the Partner portal
description: Create and submit quotes for your customers using the Partner portal. Channel partners with the required roles can add products, specify billing details, specify pricing terms, and apply price adjustments before submitting the quotes to the enterprise for review.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-a-self-service-quote.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [create quote, channel partner, PRM]
breadcrumb: [Partner portal, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create quotes using the Partner portal

Create and submit quotes for your customers using the Partner portal. Channel partners with the required roles can add products, specify billing details, specify pricing terms, and apply price adjustments before submitting the quotes to the enterprise for review.

## Before you begin

Role required: sn\_prm\_qm.quote\_partner\_ui along with one of the following roles:

-   sn\_prm.external\_partner\_manager
-   sn\_prm.partner\_sales\_manager
-   sn\_prm\_sales.partner\_b2b\_sales\_rep
-   sn\_prm\_sales.partner\_b2c\_sales\_rep

## Procedure

1.  Navigate to the Partner portal.

2.  From the portal header, select **Create**, then select **Create Quote** from the drop-down, or select **Catalog &gt; All Services &gt; Create Quote**.

3.  On the quote form, review the following tabs and fill in the required fields:

    -   **Quote details** tab: Enter customer and quote-level information. Select either an account or a consumer. Select **Continue** to save the quote in the **Draft** state. For field descriptions, see [Quote creation via Self-Service fields for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-creation-fields.md).
    -   \[Omitted image "create-quote.png"\] Alt text: Quote details form showing customer and quote information fields
    -   **Additional details** tab: Review the pricing and dates, and specify billing and shipping addresses. For field descriptions, see [Quote creation via Self-Service fields for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-creation-fields.md).
    -   \[Omitted image "self-service-quote-additional-details.png"\] Alt text: Additional details tab showing address fields
    -   \[Omitted image "self-service-quote-additional-details1.png"\] Alt text: Additional details address form
    -   **Product offerings catalog** tab: Browse and select products to include in the quote. Select **Add** for a product, or **Customize** for a configurable product. Then select **Continue**. The configurator that opens depends on what is installed on your instance: the legacy configurator or the CPQ configurator. For more information, see .
    -   \[Omitted image "self-service-quote-product-offerings.png"\] Alt text: Product offerings catalog showing available products
    -   **Line items** tab: Confirm selected products and quantities. Select **Continue**. You can apply a header discount across all line items. For field descriptions, see [Quote creation via Self-Service fields for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-creation-fields.md).
    -   \[Omitted image "self-service-quote-line-items.png"\] Alt text: Line items form showing selected products with quantities and pricing
    -   **Review and submit** tab: Review the complete quote details before submission. You can add comments and attachments.
    -   \[Omitted image "self-service-quote-review-submit.png"\] Alt text: Review and submit tab showing full quote summary
    For field descriptions and additional information about the quote creation form, see [Quote creation via Self-Service fields for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-creation-fields.md).

4.  On the **Review &amp; submit** tab, verify the quote details, then select **Submit for review**.

    The system creates the quote with your associated account or consumer information, channel partner details, and selected line items. The quote details page opens, and the quote is in the **In review** state. \[Omitted image "quote-submitted.png"\] Alt text: Quote creation confirmation screen

5.  On the quote details page, select **Download quote**, or select **Edit quote** from the overflow menu \(⋮\) to reopen it for further editing.

    \[Omitted image "edit-quote.png"\] Alt text: Edit quote option in quote details screen

6.  After creating a quote, use the overflow menu \(⋮\) to perform any of the following actions:

    The available actions depend on the state of the quote. For a quote in the **In review** state, the menu has **Edit quote** and **Cancel**.

    -   Edit a quote
    -   Submit a quote for review
    -   Download a quote
    -   Create a revision of a quote
    -   Cancel a quote
    -   Delete a quote

## Result

You can view the list of all quotes, along with quotes in **Draft** and **Submitted** states, on the Partner portal home page.

The Partner portal displays quotes in the following states: **Draft**, **In review**, **Completed**, and **Accepted**.

**Parent Topic:**[Using Partner portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-partner-portal.md)

**Related topics**  


[Quote creation via Self-Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/self-service-quote_generic.md)

