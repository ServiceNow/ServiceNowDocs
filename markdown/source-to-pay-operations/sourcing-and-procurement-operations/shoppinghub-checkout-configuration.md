---
title: Checkout configuration
description: Checkout configuration records define which record producer Shopping Hub uses to collect information from shoppers at checkout.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-checkout-configuration.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [ShoppingHub configuration, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Checkout configuration

Checkout configuration records define which record producer Shopping Hub uses to collect information from shoppers at checkout.

Use the **Checkout configuration** configuration type to standardize the information that shoppers provide when they check out. Each record associates a checkout scenario with a record producer.

Shopping Hub includes default checkout records for the following scenarios:

-   Sourcing a good or a service.
-   Purchasing a good or a service.
-   Awarding a good or a service.
-   Additional information for a purchase requisition.

For related tasks, see [Configure sourcing checkout details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-table.md) and [Configure additional questions for checkout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-additional-questions-for-checkout.md). For sourcing checkouts that collect information for a specific product, product model, or category, see [Sourcing checkout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/sourcing-checkout.md).

-   **[Configure sourcing checkout details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-table.md)**  
Manage the Shopping Hub configuration to standardize the request fulfillment at the checkout. You can ensure the accuracy and availability of the required items in the procurement catalogs.
-   **[Configure additional questions for checkout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-additional-questions-for-checkout.md)**  
As an administrator, you can configure additional questions for full checkout to collect more information from a shopper specific to a purchase. This information is first stored in the Requisition Additional Info staging table against the purchase requisition ID that is created on checkout, and then mapped to the Purchase Requisitions table for back-end consumption.

**Parent Topic:**[ShoppingHub configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shoppinghub-configurations.md)

