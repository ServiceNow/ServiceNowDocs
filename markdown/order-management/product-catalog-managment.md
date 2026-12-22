---
title: Exploring Product Catalog Management
description: Product Catalog Management provides a centralized catalog for defining, organizing, publishing, and maintaining the products and services that your organization sells. Catalog content can be used across lead, opportunity, quote, order, and post-sales processes in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/product-catalog-managment.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 7
keywords: [explore]
breadcrumb: [Lead-to-cash foundation, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring Product Catalog Management

Product Catalog Management provides a centralized catalog for defining, organizing, publishing, and maintaining the products and services that your organization sells. Catalog content can be used across lead, opportunity, quote, order, and post-sales processes in Sales Customer Relationship Management.

## Product Catalog Management overview

Use Product Catalog Management to model simple or configurable product offerings, organize them into catalogs and categories, control which offerings are available to each customer or sales channel and when, and manage catalog changes throughout the product life cycle. Product offerings can also reference product, service, and resource specifications when downstream configuration, order decomposition, fulfillment, inventory, or service operations require a more detailed product model.

ServiceNow Otto for Product Catalog Management \(com.sn\_prd\_pm\_ai\) provides AI assets to create and manage product offerings conversationally.

## Product Catalog Management users

|User|Description|
|----|-----------|
|Product catalog administrator|Configures supporting catalog data, including characteristics, characteristic options, offering relationships, categories, and administrative settings.|
|Product catalog manager|Designs the catalog model and creates, versions, publishes, retires, and archives catalogs, specifications, product offerings, and related entities.|
|Product manager or product line manager|Defines commercial requirements, product packaging, launch dates, channels, target customers, and life cycle changes.|
|Pricing administrator|Defines price lists, prices, pricing rules, and other pricing information used with published product offerings. Catalog and pricing configuration are related but are managed as separate areas.|
|Sales agent|Browses and searches eligible catalog content while working with leads, opportunities, quotes, and orders.|
|Customer or partner user|Browses and configures products through supported self-service experiences, such as Business Portal, based on the applications and entitlements installed.|
|Integration user|Reads or manages catalog data through supported catalog APIs. Advanced catalog API access uses separately assigned integration roles where applicable.|

## Product Catalog Management workflow

The following workflow describes a typical implementation. The exact sequence depends on whether your organization uses specifications, advanced configuration, external CPQ, or downstream fulfillment.

\[Omitted image "q4-som-catalog-pricing-workflow.svg"\] Alt text: Workflow infographic that shows the high-level product catalog configuration steps. For details, refer to the following description.

1.  Determine the commercial and technical scope of the catalog:
    -   Identify the products and services to sell.
    -   Determine whether each product requires only an offering or a complete product, service, and resource specification model.
    -   Identify the sales channels, customer segments, geographies, currencies, and languages that the catalog must support.
    -   Determine which systems own product definition, configuration, pricing, fulfillment, inventory, and life cycle data.
2.  Activate the required applications and assign roles:
    -   Activate Product Catalog Management Core.
    -   Install optional applications needed for advanced catalog modeling, compatibility, attribute propagation, recommendations, import and export, pricing, or integration.
    -   Assign catalog, pricing, and integration roles according to the responsibilities of each user.
    -   Review application entitlements before planning the implementation.
3.  Define reusable catalog data:
    -   Create characteristics and characteristic options.
    -   Create units of measure, distribution channels, visuals, specification categories, product offering families, and other reusable records.
    -   If the implementation uses specifications, define product, service, and resource specifications and their relationships.
    -   Align specification categories with the appropriate CMDB model categories when catalog records must connect to configuration items, assets, install base items, or service instances.
4.  Create product offerings:
    -   Define the offering name, description, effective dates, sellability, channel, and other commercial information.
    -   Associate characteristics, specifications, categories, contracts, units of measure, visuals, and pricing information as required.
    -   Define whether the offering can be sold independently or only as part of a bundle.
    -   Create product offering families when common rules or attributes must apply to related offerings.
5.  Create bundles and configuration relationships:
    -   Create product offering relationships to package multiple offerings.
    -   Use relationship groups to define how options appear and how many selections are required or allowed.
    -   Use specification relationships when the implementation must represent technical composition or fulfillment dependencies.
    -   Configure quantity cascading when child quantities must be calculated from the parent offering quantity.
6.  Create the catalog hierarchy:
    -   Create one or more product offering catalogs.
    -   Create categories and subcategories.
    -   Add offerings to the appropriate categories.
    -   Define the display order for catalogs, categories, and offerings when the default alphabetical order does not meet the business requirement.
7.  Configure pricing:
    -   Create the price lists and pricing records required by the offerings.
    -   Coordinate catalog effective dates, currencies, pricing validity, and customer-specific pricing.
    -   Validate that published offerings have the pricing information required by the consuming sales or order process.
8.  Configure catalog visibility:
    -   Create eligibility rules for customer accounts, locations, contracts, or other contextual conditions.
    -   Define sales-channel availability and channel-specific release dates where required.
    -   Configure catalog search and, if licensed, AI Search.
    -   Test the catalog with the same account, currency, channel, address, price list, and sales-agreement context that the sales process will supply.
9.  Validate and publish the catalog:
    -   Validate the offering and specification hierarchies.
    -   Move records through the supported life cycle states.
    -   Publish referenced specifications before publishing dependent offerings.
    -   Verify that offerings appear in catalog browse and search experiences for the intended users and contexts.
10. Promote and maintain catalog data:
    -   Export catalog entities from a source instance and import them into a target instance.
    -   Create new versions for changes that can't be made directly to a published record.
    -   Retire and archive records that are no longer available.

## Product Catalog Management benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Maintain consistent product information across selling, ordering, and fulfillment processes from a centralized catalog.|Product offering management|Product catalog manager, product manager|
|Help users find relevant products by organizing offerings into catalogs, categories, subcategories, and product families.|[Catalog and category management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/plan-setup-catalog-structure.md)|Product catalog manager, sales agent, customer, partner|
|Represent simple and configurable products by defining selectable characteristics and characteristic options.|[Configurable product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-configurable-prod-offerings.md)|Product catalog manager, product catalog administrator|
|Package related products and services into bundles with required, optional, and selectable components.|[Product offering relationships and relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/relating-bundling-product-offerings.md)|Product catalog manager|
|Connect commercial offerings to the technical definitions required for configuration, decomposition, fulfillment, inventory, and service operations.|[Product, service, and resource specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/building-technical-catalog-specs.md)|Product catalog manager, solution architect|
|Introduce catalog changes without modifying the published definitions used by existing transactions.|[Catalog life cycle and versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publishing-managing-catalog-entity-versions.md)|Product catalog manager|
|Validate catalog entities before making them available for live selling processes.|[Extended life cycle states for product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-extended-lifecycle-states.md)|Product catalog manager, product catalog administrator|
|Control which products are available based on the customer, account, location, contract, or other selling conditions.|[Channel-specific availability](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/channel-specific-availability.md)|Product manager, product catalog manager|
|Provide relevant product information to users in their preferred language while retaining default-language content as a fallback.|[Multilingual product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-multi-locale-catalogs.md)|Product catalog administrator, localization administrator|
|Help sales agents, customers, and partners locate eligible products by browsing or searching the catalog.|[AI search for Product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-ai-search-prod-catalog.md)|Sales agent, customer, partner|
|Guide sales agents toward suitable products based on customer requirements and related product recommendations.|[Product recommendations and needs analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-offer-recommendations.md)|Sales agent, sales administrator|
|Integrate product discovery with external configurators, commerce applications, portals, and custom sales experiences.|[Product Catalog Search API and Product Catalog Open APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/product-catalog-search-api.md)|Integration developer|
|Promote catalog data between development, test, and production instances while preserving supported entity relationships.|[Product catalog export and import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)|Product catalog administrator, integration developer|

## What to explore next

To learn more about configuring and using Product Catalog Management, see:

-   [Configuring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/getting-started-prd-cat-mgmt.md)
-   [Configuring product offerings and catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md)
-   [Product Catalog Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-reference.md)

