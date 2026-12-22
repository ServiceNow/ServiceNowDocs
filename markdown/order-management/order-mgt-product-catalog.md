---
title: Setting up specifications and product offerings
description: By creating and publishing versioned specifications and product offerings in a technical product catalog, your customers can order up-to-date versions of the products or services that they require. Your product catalog manager can create versions of the published specifications and product offerings with the required enhancements to support your customer's business, marketing, manufacturing, or operational changes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-product-catalog.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 7
breadcrumb: [Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Setting up specifications and product offerings

By creating and publishing versioned specifications and product offerings in a technical product catalog, your customers can order up-to-date versions of the products or services that they require. Your product catalog manager can create versions of the published specifications and product offerings with the required enhancements to support your customer's business, marketing, manufacturing, or operational changes.

## Overview of product offerings with specifications

As a product catalog manager, you set up product offerings in a technical product catalog. A product offering contains the product description, pricing, eligibility, and product options. You use a product catalog to group your product offerings so that your customers can order the products or services that they want. Only published product offerings can be added to customer contracts.

The relationship between product offerings and the product, service, and resource specification determine how a product is fulfilled. Each product offering has the following components:

-   **Product specification**

    A product specification defines the various aspects of a product including the following:

    -   All the specification characteristic options that are available for a product, and how they should be fulfilled.
    -   Various categories of information, such as the brand and the cost to company. Product specifications are customer-facing and are added to product offerings.
    -   Its relationship to other product, service, and resource specifications, and how a customer order of a product offering is delivered.
    To learn more, see [Create and publish product specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-product-specification.md).

-   **Service specification**

    A service specification defines a service, and the technical information of that service, including the following:

    -   All the specification characteristic options that are available for a service, and how they should be fulfilled.
    -   Various categories of information, including the cost, terms and conditions, and service-related materials. These resources include the service-related visuals and implementation guides. Service specifications can be customer-facing or resource-facing.
    -   Its relationship to other product, service, and resource specifications.
    To learn more, see [Create and publish service specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-service-specification.md).

-   **Resource specification**

    A resource specification defines the technical information for a resource, including the following:

    -   All the specification characteristic options that are available for a resource, and how they should be fulfilled.
    -   Various categories of information, such as the manufacture, model, and brand-related information about a resource. Resource specifications are not customer-facing.
    -   Its relationship to other product, service, and resource specifications. You can enable the product and service delivery by using the required resource.
    To learn more, see [Create and publish resource specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-resource-specification.md).


## Creating versions of specifications and product offerings

You can create and publish versioned specifications and product offerings so that your customers can order the most up-to-date versions of your product and service offerings. To learn more, see:

-   [Specification versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-specifications.md)
-   [Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md)

The following process describes the steps for creating a version of a specification or a product offering:

1.  Create and assign a new version number in each of the product, service, resource specifications, or product offerings that are affected by the changes. To learn more, see [Create and publish resource specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-resource-specification.md).
2.  For each specification in the new version, create the required specification relationships, decomposition rules, and attribute mappings. To learn more, see:
    -   [Create specification relationships and quantity mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-specification-rels.md)
    -   [Defining mappings for attribute value propagation to domain orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-propagate-domain-order-attributes.md)
3.  Create a product offering, and then publish it when you update your product catalog. To learn more, see [Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md).
4.  Retire or archive old or unused specifications, and product offerings, as needed. To learn more, see [Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md).

**Note:** You can't use versioned or non-versioned catalog entities, such as specifications and product offerings, in ordering, inventory, or for other purposes when they are in the In Draft state. For example, you can't select and use a product offering in Order Capture if it is still in the In Draft state.

-   **[Create and associate specification categories with model categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-associate-specification-categories.md)**  
Create product, service, and resource specification categories that you can associate with model categories to determine the product model and fulfillment workflow of a technical product offering.
-   **[Create and publish resource specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-resource-specification.md)**  
Create and publish a base version of a resource specification to define all the resource options for a customer-facing product that you sell and to designate how to fulfill these options.
-   **[Create and publish service specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-service-specification.md)**  
Create and publish a base version of a service specification. A service specification defines all the service options that apply to a customer-facing product you sell, and designates how to fulfill these options.
-   **[Create and publish product specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-product-specification.md)**  
Create and publish a base version of a product specification. A product specification defines all the product options that apply to a customer-facing product you sell, and designates how to fulfill these options. It contains information such as the product description, pricing, eligibility, and product options.
-   **[Create specification characteristics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-specification-characteristic.md)**  
Define characteristics for a product, service, or resource specification.
-   **[Defining mappings for attribute value propagation to domain orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-propagate-domain-order-attributes.md)**  
By defining attribute-mapping rules between two specifications in the product catalog, your fulfillment agents can access all relevant characteristic values in your product, service, and resource orders.
-   **[Define domain order attribute mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-domain-order-attributes.md)**  
Create rules-driven attribute mappings to define the relationships and associations between and among product, service, and resource specifications, and how attribute values propagate between these mappings.
-   **[Create specification relationships and quantity mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-specification-rels.md)**  
Create the specification relationships and optional decomposition rules that define the associations between the product, service, and resource specifications for a product that you offer. These relationships impact how an order is fulfilled for a customer.
-   **[Create decomposition rules for specification relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-decomposition-rules.md)**  
Define an optional decomposition rule that excludes the service specification when a customer does not select a specific option. You can create optional decomposition rules for specification relationships that have a product specification that you define as the source specification.
-   **[Horizontal relationships between products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/horizontal-relationships.md)**  
By using a compatibility rule, you can define the horizontal relationships between your product, service, and resource specifications.
-   **[Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md)**  
As a provider, you can use compatibility rules to establish horizontal relationships between the specifications of multiple products, services, or resources.

**Parent Topic:**[Building the technical catalog with specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/building-technical-catalog-specs.md)

