---
title: Compatibility rules for horizontal relationships
description: As a provider, you can use compatibility rules to establish horizontal relationships between the specifications of multiple products, services, or resources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-compatibility-management.html
release: brazil
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 3
breadcrumb: [Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Compatibility rules for horizontal relationships

As a provider, you can use compatibility rules to establish horizontal relationships between the specifications of multiple products, services, or resources.

You use a compatibility rule to define a source specification and a target specification and to establish a relationship between them.

-   **Source specification**

    The product, service, or resource specification that the rule applies to. You select characteristics of the source specification and define conditions on their options, so that the rule applies only to items that match the conditions.

-   **Compatibles**

    One or more target specifications that the source specification relates to. For each compatible, you define the relationship type, the minimum and maximum quantity of the target specification, and optional conditions on the target characteristics.


The ServiceNow AI Platform provides two types of relationships that you can use to define a compatibility rule:

1.  Requires: An item of the source specification must be ordered with the target specification.
2.  Excludes: An item of the source specification can't be ordered with the target specification.

For each compatible, the minimum and maximum quantity define how many items of the target specification are required or allowed with the source specification.

You define the conditions of a rule in one of two ways, depending on how the specification is configured:

-   With the condition builder: Starting with the August 2025 release, the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property controls this method. When the property is set to true, you build conditions on the selected characteristics in the Conditions section of the rule and of each compatible.
-   Without condition builder \(with characteristic and option pairs\): When the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` property is set to false, a specification uses the older configuration method. In this case, you add one source configuration for each characteristic and characteristic option on the Source Configuration tab of the rule.

A specification can use only one of these methods. If a specification already has compatibility rules created without the condition builder, delete those rule configurations before you create rules with the condition builder.

**Note:** If you set the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property to `false` after creating rules with the condition builder, those rules are still used to validate orders, but their conditions no longer appear on the rule form and you can't edit them. New rules use the older method. Set the property back to `true` to view or edit condition-builder rules.

Before you can capture a customer order that has a horizontal relationship, create the rule and define its source conditions, create at least one compatible, and then publish the rule. Only published rules are used in order capture and fulfillment, and you can't change a rule after you publish it. To learn how compatibility rules are checked during fulfillment, see [Horizontal relationships between products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/horizontal-relationships.md).

-   **[Create a compatibility rule with source conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-compatibility-rules.md)**  
Create a compatibility rule in the product catalog to define the horizontal relationships between your product, service, and resource specifications.
-   **[Define the source specifications in the compatibility rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-source-specifications.md)**  
Define a source specification in a compatibility rule so that you can create a horizontal relationship in your product catalog.
-   **[Add compatibles and publish a compatibility rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-compatibles.md)**  
Add one or more compatibles to a compatibility rule to define the target specifications that the source specification requires or excludes, and then publish the rule.

**Parent Topic:**[Setting up specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-product-catalog.md)

**Related topics**  


[Create a compatibility rule with source conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-compatibility-rules.md)

[Define the source specifications in the compatibility rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-source-specifications.md)

[Add compatibles and publish a compatibility rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-compatibles.md)

