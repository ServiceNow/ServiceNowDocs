---
title: Create decomposition rules for specification relationships
description: Define an optional decomposition rule that excludes the service specification when a customer does not select a specific option. You can create optional decomposition rules for specification relationships that have a product specification that you define as the source specification.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-create-decomposition-rules.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create decomposition rules for specification relationships

Define an optional decomposition rule that excludes the service specification when a customer does not select a specific option. You can create optional decomposition rules for specification relationships that have a product specification that you define as the source specification.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

Decomposition rules enable you to exclude certain associated specifications when a product is decomposed during the ordering process. For example, an SD-WAN Edge device product specification contains different characteristic options, including routing and optional WAN optimization, as defined in its specification relationship. You can define a decomposition rule that excludes the service specification when a customer does not select an option. An example is WAN optimization. When the order is fulfilled, a service order does not generate for WAN optimization.

**Note:** Decomposition rules are only valid for a product specification. If you create attribute propagation maps, the following message appears when you try to create a decomposition rule that depends on a previously defined attribute-mapping rule:

`The decomposition rule record (rule ID) will have dependency on the Attribute mapping rule (rule id). Update this record to avoid dependency on the attribute mapping rule.`

To learn more about attribute mapping, see [Defining mappings for attribute value propagation to domain orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-propagate-domain-order-attributes.md).

Also, starting with the August 2025 release, fulfillment rules and how they're configured can be controlled by the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Specifications** &gt; **Product Specifications** and select the product specification to update.

4.  In the Specification Relationships tab, select the Service Specification for which decomposition rules are to be set.

    The Details tab with the Specification Relationship form opens.

    **Note:** You can only create decomposition rules for specification relationships that have a product specification as the source specification.

5.  Navigate to the **Decomposition Rule** tab.

6.  In the Available columns section, select the characteristics that the customer does not order to trigger the exclusion rule.

    For example, if you select a routing characteristic for an SD-WAN product, the exclusion rule triggers if the customer does not order a routing characteristic.

7.  In the Conditions section, use the condition builder to select one or more conditions using the characteristic options for the characteristics selected in step 5, to trigger the exclusion rule.

8.  Select **Save**.


**Parent Topic:**[Setting up specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

