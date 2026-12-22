---
title: Configuring Product Catalog Management
description: Review the plugins that let you create and manage product offerings, specifications, catalogs, and categories on your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/getting-started-prd-cat-mgmt.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring Product Catalog Management

Review the plugins that let you create and manage product offerings, specifications, catalogs, and categories on your ServiceNow instance.

## Configuration overview

The following table provides the list of apps that enable product catalog admins and managers to create, manage, and scale catalog entities in ServiceNow.

|Plugin|Description|
|------|-----------|
|Product Catalog Management Core \(com.sn\_prd\_pm\)|Creates and manages product offerings, specifications, characteristics, catalogs, categories, and their lifecycles.|
|Product Catalog Advanced com.sn\_prd\_pm\_adv|Supports service and resource specifications, quantity mappings, and TMF catalog APIs.|
|Product Conditions Core com.sn\_configrule\_mgt|Defines and evaluates rules that control valid product configurations.|
|Compatibility Management \(com.sn\_compt\_mgmt\)|Manages compatibility rules and constraints between products or configuration options.|
|Attribute Propagation Management \(com.sn\_attr\_prp\_mgmt\)|Maps and propagates attributes across related catalog entities.|
|Entity Export \(com.sn\_export\_entities\)|Provides entity export capabilities used for transferring catalog data between instances.|
|Product Offering Recommendations \(com.sn\_prd\_pm\_ra\)|Recommends relevant product offerings during product selection and selling.|
|Product Catalog Portal \(com.sn\_prd\_pm\_portal\)|Provides catalog capabilities used by portal-based experiences.|
|Configurator \(com.sn\_prd\_config\_ui\)|Provides the interface for configuring product offerings and selecting product options.|

-   Install Product Catalog Management Core \(com.sn\_prd\_pm\) using Application Manager, which also installs the other plugins as dependencies.
-   Install Product Offering Recommendations \(com.sn\_prd\_pm\_ra\), Product Catalog Portal \(com.sn\_prd\_pm\_portal\), and Configurator \(com.sn\_prd\_config\_ui\) separately as needed.

    If you want to use the CPQ Configurator instead, enable the **sn\_prd\_pm.enable\_advanced\_configuration** system property and set up the CPQ Configurator. For more information, see [Setting up ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-cpq-integrator.md).

-   Install the ServiceNow Otto for Product Catalog Management plugin \(com.sn\_prd\_pm\_ai\) to create and manage product offerings in natural language with AI. For more information, see [Configuring ServiceNow Otto for Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-product-catalog-mgmt-ai.md).

**Related topics**  


[Create a product offering using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offering-product-catalog-agent.md)

[Manage product offerings using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publish-offering-product-catalog-agent.md)

