---
title: Product Catalog Management release notes
description: The ServiceNow Product Catalog Management application helps your organization manage product offerings by grouping them into catalogs and categories, which streamlines the ordering process for leads, opportunities, quotes, and orders. See the following sections for release notes by version.Manage product offerings by chatting with an AI agent in ServiceNow Otto, and control when the agent is available to your catalog managers.Retrieve smaller, more targeted responses from the Product Catalog Search REST API. Limit the catalog hierarchy to a single catalog and request only the product details you need.Validate catalog changes before publishing, control when a published offering becomes available on each sales channel. Add optional characteristics and child offerings to published records without creating new versions. Generate multilingual catalog configurations automatically and set a custom display order for catalogs and categories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/product-catalog-management-rn.html
release: brazil
topic_type: topic
last_updated: "2026-12-06"
reading_time_minutes: 8
breadcrumb: [Sales Customer Relationship Management release notes, Product release notes]
---

# Product Catalog Management release notes

The ServiceNow® Product Catalog Management application helps your organization manage product offerings by grouping them into catalogs and categories, which streamlines the ordering process for leads, opportunities, quotes, and orders. See the following sections for release notes by version.

## About Product Catalog Management

-   Accelerate product launches by creating, publishing, and managing commercial and technical offerings from a centralized catalog foundation via CRM Workspace or conversationally using ServiceNow Otto.
-   Simplify complex product sales with support for configurable products, bundles, and service-based offerings.
-   Connect sales and fulfillment processes through a unified catalog that powers the lead-to-cash life cycle.
-   Manage catalog changes with confidence using controlled versioning and scheduled product updates.
-   Help sellers find and sell the right products faster with organized catalogs, eligibility controls, and intuitive navigation.

See [Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md) for more information.

## Activation and other requirements

-   **Activation information**

    Activate Product Catalog Management Core \(sn\_prd\_pm\) from the Application Manager. A System Administrator role is required. Activation includes demo data and installs any related applications and plugins that aren't already active on your instance.

-   **ServiceNow Otto for Product Catalog Management**

    Install the ServiceNow Otto for Product Catalog Management \(sn\_prd\_pm\_ai\) from the Application Manager and activate the following AI assets from the AI Agent Studio:

    -   Product Catalog Management agentic workflow
    -   Product Offering Agent
    -   CPQ Advanced Rules Configurator AI agent
    -   CPQ Advanced Field Configurator AI agent

## Accessibility and localization

-   **Localization information**

    Certain Product Catalog Management fields, such as product offering name and description, support multilingual text. Admins can display these fields in multiple languages in the product catalog interface when the corresponding ServiceNow base system language plugin is active.


**Parent Topic:**[Sales Customer Relationship Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/sales-order-management-rn-landing.md)

## December 2026

Manage product offerings by chatting with an AI agent in ServiceNow Otto, and control when the agent is available to your catalog managers.

### What's new

-   **[ServiceNow Otto for Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-sn-otto-prd-cat-mgmt.md)**

    Simplify catalog maintenance by managing product offerings through a conversation in ServiceNow Otto. Create and copy offerings, update offering details and relationships, create versions, synchronize configurations, and manage offering status changes. Review and approve field and status changes before they’re saved.

-   **[Export and import catalog entities through REST APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)**

    Enable CI/CD pipelines to move catalog data between instances by exporting and importing catalog entities through REST APIs. The export payload is signed with RS256 \(RSA Signature with SHA-256\) using a Key Management Framework \(KMF\) cryptographic module, and the target instance verifies the signature against its trusted signing keys before it imports the data.

-   **Integrator role for catalog export and import**

    Simplify integration setup by assigning one role, sn\_export\_entities.export\_import\_integrator, to the integration user for each domain. The role bundles the export\_user and Product Catalog, Pricing and Context Rule administrator roles that the user needs to export catalog entities from one instance and import them into another.


### What's changed

-   **Automatic deletion of export requests**

    Previously, export requests, including those created from the UI, were kept indefinitely. Now they are deleted automatically. Requests in the Requested, Completed, or Error state are deleted after 7 days, and requests in the In progress state are deleted after 1 month.

-   **Reasons for errors in the import log**

    The import log now shows a reason for the errors encountered while records were written, such as publish failures.


## October 2026

Retrieve smaller, more targeted responses from the Product Catalog Search REST API. Limit the catalog hierarchy to a single catalog and request only the product details you need.

### What's changed

-   **[Catalog filtering for the eligible catalog-category hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/product-catalog-search-api.md)**

    Retrieve only the catalog you need when loading the eligible catalog-category hierarchy. Previously, the response included the complete hierarchy for all eligible catalogs, even when a catalog was specified in the **selectedCatalog** parameter. Now, when you specify a catalog, the response includes only that catalog and its category hierarchy. The default value, `allCatalog`, still returns the complete hierarchy.

-   **[Optional product details in catalog search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/product-catalog-search-api.md)**

    Reduce response size and processing time by requesting only the product details your integration needs.

    -   Previously, the search response didn't include product offering characteristics or categories. Now, you can include the **additionalFields** object in the request to return the product offering family, characteristics, and categories, for example, `"additionalFields": {"family": true, "characteristics": true, "categories": true}`. These fields aren't returned unless you request them.
    -   Previously, the search response included the **productOfferingFamily** object by default \(added in the September 2026 release\). Now, it's returned only when you set **family** to `true` in the **additionalFields** object. If your integration reads the product offering family from the search response, update your requests to include it.
-   **[Improved search result ranking in the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/reindex-product-offering-search.md)**

    Reindex the product catalog to help agents and customers find the exact product offering they're looking for, even when several similar offerings are indexed. Previously, a product offering could rank lower in search results than other offerings that only referenced it, such as a bundle that included it. Now, admins can reindex the product catalog so that the offering that most closely matches a search term ranks highest.


## Brazil Early Availability \(September 2026\)

Validate catalog changes before publishing, control when a published offering becomes available on each sales channel. Add optional characteristics and child offerings to published records without creating new versions. Generate multilingual catalog configurations automatically and set a custom display order for catalogs and categories.

### What's new

-   **[Extended product life cycle states for product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md)**

    Validate product offerings and specifications before publication by moving them through the In Test and Staged life cycle states. Build and test catalog hierarchies without publishing unfinished records, helping reduce unnecessary revisions and prevent incomplete catalog content from becoming available to users.

-   **[Channel-specific availability for product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/channel-specific-availability.md)**

    Coordinate phased product launches by releasing a published product offering to different distribution channels on different dates. Use channel overrides to align product availability with channel readiness, training, partner enablement, or regional rollout plans without delaying channels that are ready to launch. The offering stays hidden from a channel, in both catalog search and AI Search, until that channel's release date arrives.

    A new table, Product Offering Channel Override \[sn\_prd\_pm\_product\_offering\_channel\_override\], has been introduced to support this feature.

-   **[Localized product catalog experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-multi-locale-catalogs.md)**

    Generate language-specific versions of product catalogs and product offerings when they are published so sales agents can view product names, descriptions, and characteristics in their preferred language across configurator screens, carts, and quotes. If translated content isn't available for a language, the default-language version is displayed automatically.

    The following new tables have been introduced to support this feature:

    -   Product Offering Translation \[sn\_prd\_pm\_product\_offering\_translation\]
    -   Product Offering Catalog Translation \[sn\_prd\_pm\_product\_offering\_catalog\_translation\]
-   **[Customize the display order of product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md)**

    Help sales agents find relevant product offerings faster by defining how offerings appear in the Catalog UI, both on the CRM Workspace and Business Portal. Sales agents can sort product offerings by Display Order, making it easier to surface prioritized offerings while creating quotes and orders instead of sorting alphabetically. A catalog or category without a configured order continues to sort alphabetically.


### What's changed

-   **[Minor updates to published product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/minor-updates-published-offerings-specs.md)**

    Simplify updates to published product offerings by adding optional characteristics and optional child offerings without creating a new offering version. Set a future effective date for the child-offering relationship to control when the child becomes available for new purchases or order changes. Previously, these updates required a new version of the parent offering and replication of its related configuration.

    Previously, turning on the transient setting for a published product offering required creating a new version. Now, turning it on doesn't require a new version. Turning it off still requires one.

-   **[Product catalog sort options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)**

    Previously, the sort drop-down menu in the product catalog was hidden unless AI Search was turned on. Now it is always available, and includes a new Display Order option that sorts by your configured display order. The Relevancy option still appears only when AI Search is on.

-   **Product Catalog Management data model changes**

    New columns have been added to the Product Catalog Management tables to enable new life cycle states, channel-specific launch dates, and control the display sequence of offerings in the catalog.

    -   Value column has been added to the Distribution Channel \[sn\_prd\_pm\_distribution\_channel\] table. It canonically maps the channel name resolved from the context variable or the Sales CRM entity header to the sys\_id \(Name\) in the Distribution Channel \[sn\_prd\_pm\_distribution\_channel\] table.
    -   State column on the Product Offering \[sn\_prd\_pm\_product\_offering\] table now includes In Test and Staged values, sequenced between Draft and Published. A new Approval state column has been added, with values Not yet requested \(default\), In Review, Approved, Rejected, and Recalled. A new Active channels column has also been added. It's a read-only, comma-separated list of distribution channel references that stores the channels the offering is currently available on, so catalog search can filter on availability without a table join.
    -   State column on the Specification \[sn\_prd\_pm\_specification\] table now includes In Test and Staged values, sequenced between Draft and Published.
    -   Effective from column has been added to the Product Offering Relationship \[sn\_prd\_pm\_product\_offering\_relationship\] and Specification Relationship \[sn\_prd\_pm\_specification\_relationship\] tables.
    -   Order column has been added to the Catalog Category \[sn\_prd\_pm\_catalog\_category\_relationship\] and Product Offering Catalog \[sn\_prd\_pm\_product\_offering\_catalog\] tables.
    -   Display Order column has been added to the Product Offering \[sn\_prd\_pm\_product\_offering\] table
-   **[Product offering family in catalog search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/product-catalog-search-api.md)**

    Identify the product offering family of each search result without a separate lookup. Previously, the catalog search REST API response didn't include the product offering family. Now, the response returns the **productOfferingFamily** object for each product offering, whether or not AI Search is turned on.


