---
title: Configuring product offer eligibility
description: You can filter the product catalog, offering categories, and product offerings dynamically, to display only the appropriate catalog, categories, and offerings for which a customer is eligible. Your agents see this filtered product information when they're creating opportunities, quotes, and orders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configuring-sales-eligibility.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 4
breadcrumb: [Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring product offer eligibility

You can filter the product catalog, offering categories, and product offerings dynamically, to display only the appropriate catalog, categories, and offerings for which a customer is eligible. Your agents see this filtered product information when they're creating opportunities, quotes, and orders.

## Product offer eligibility overview

As a product catalog admin or manager, you create the business rules that filter the product catalogs, offering categories, and product offerings to display only the eligible products for customers when agents are creating quotes or orders. Filtering the products helps agents sell the correct products to customers. The filters are based on decision rules that you set in the following product eligibility matrices:

-   **Product Offering Catalog Eligibility Matrix**: Define the eligibility rules to be applied to product offering catalogs. For example, you can use this matrix to filter sales catalogs based on customer location, such as country, state, or city.
-   **Product Offering Category Eligibility Matrix**: Define the eligibility rules to be applied to product offering categories.
-   **Product Offering Eligibility Matrix**: Define the eligibility rules to be applied to product offerings.

These matrices are frameworks for setting the conditions and the context variables that control the catalogs, product categories, and product offerings displayed. You can use system-defined context variables provided with Product Catalog Management and Pricing Management, or you can work with your admin to develop your own custom context variables, such as marketing segment or sales channel, to be used in the eligibility matrices.

Product eligibility requires the Product and Pricing Rules plugin \(com.sn\_csm\_price\_mtrx\). If the plugin isn't installed, no eligibility filtering is applied, and agents see every catalog, category, and offering.

## How eligibility results are applied

Each product eligibility matrix has a decision table. Each decision row and the Default result row at the bottom of the decision table set an Eligibility Result of Eligible or Ineligible and a Rule Entity Filter. The Default result row determines how the decision rows are applied:

-   If the default result is Eligible, agents don't see the catalogs, categories, and offerings that match a decision row with the result Ineligible.
-   If the default result is Ineligible, agents see only the catalogs, categories, and offerings that match a decision row with the result Eligible.

If no decision row matches, the Rule Entity Filter of the Default result row determines what's eligible. By default, the Product Offering Catalog Eligibility Matrix has a default result of Eligible with the Default Eligible Catalogs filter, which includes all catalogs.

## Configuration tasks

Complete the following tasks to set up product eligibility matrices.

|Task|Description|Role|
|----|-----------|----|
|[Create a custom context variable](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-context-variable.md) \(if needed\)|Review system-defined and existing custom context variables. If needed, add a new context variable, then [map the customer variable to a transaction entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-map-variable.md).|Admin|
|[Create a rule entity filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-rule-entity-filter.md)|Define the eligibility filters for a product entity.|Product catalog admin or manager|
|[Define product eligibility rules in a product eligibility matrix](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-define-eligibility-rules.md)|Define the eligibility rules in the decision table of a product eligibility matrix.|Product catalog admin or manager|

-   **[Create a rule entity filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-rule-entity-filter.md)**  
Create a rule filter for the product entity to be used in a product eligibility matrix. The rule filter defines how the rule is applied, for example to a product catalog, category, or offering.
-   **[Define product eligibility rules in a product eligibility matrix](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-define-eligibility-rules.md)**  
Define product eligibility rules by using the Product Offering Catalog Eligibility, Product Offering Category Eligibility, or Product Offering Eligibility Matrix.
-   **[Use extension points in product eligibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-ext-points-som-prod-elig.md)**  
Use extension points to call custom scripts from external sources that control product eligibility logic used in the Sales Customer Relationship Management \(Sales CRM\) applications.

**Parent Topic:**[Configuring product offerings and catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

