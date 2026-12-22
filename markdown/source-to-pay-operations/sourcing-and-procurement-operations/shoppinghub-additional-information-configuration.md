---
title: Additional information configuration
description: Additional Information configuration records connect a record producer to specific products so that shoppers answer line-level questions during checkout.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-additional-information-configuration.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [ShoppingHub configuration, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Additional information configuration

Additional Information configuration records connect a record producer to specific products so that shoppers answer line-level questions during checkout.

Use the **Additional Information** configuration type to collect product-specific details from shoppers at checkout. Each record points to a record producer that contains the questions and applies to the products that you select.

On the **ShoppingHub Configuration** form, an Additional Information record includes these fields:

-   **Record producer** \(required\): The record producer that holds the questions that shoppers answer.
-   **Product model**, **Product category**, and **Supplier product**: The products that the questions apply to.
-   **Supplier\(s\)**: Optional suppliers to limit the question set to.

For an explanation of line-level questions, see [Purchase requisition line-level questions in Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/prl-question-shoppinghub.md). To create a record, see [Configure line-level questions in ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-additional-information-prl.md).

-   **[Configure line-level questions in ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-additional-information-prl.md)**  
Create configurable, line-level questions for shoppers to provide the information needed to complete the purchase during the checkout process in Shopping Hub. These questions are defined in Catalog Builder and specific to certain products or product categories.

**Parent Topic:**[ShoppingHub configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-configurations.md)

