---
title: Configuring AI Search for the product catalog
description: Configure and manage the implementation of AI Search in the product catalog for Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-ai-search-prod-catalog.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 7
breadcrumb: [Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring AI Search for the product catalog

Configure and manage the implementation of AI Search in the product catalog for Sales Customer Relationship Management.

## How AI Search works in the catalog interface

AI Search in the product catalog for Sales Customer Relationship Management transactions enables agents and customers to use semantic queries combined with keyword queries to find relevant product offerings and service specifications.

AI Search looks across all product offerings and service specifications, including product characteristics, bundled product offerings, and child offerings, to return results in the product catalog interface.

For example, entering the term `sedan` finds any products that contain this characteristic, parent products containing child products with this characteristic, and related products that have semantic similarity to this search term or results. Semantic similarity considers the context behind user queries, such as the user intent, to determine relevant results even if the exact terms or phrases aren’t provided​.

To enhance the accuracy of semantic results, AI Search uses the AI Search Retrieval Augmented Generation \(RAG\) application, which matches user queries with indexed records based on both keyword and semantic similarity.

The main elements of AI Search for product catalog include the following:

-   **Indexed source**

    Defines the table records to be indexed for product catalog search:

    -   The Product Offering Indexed source uses the Product Offering \[sn\_prd\_pm\_product\_offering\] table as the source. The **Configuration JSON** field provides the characteristic options and attributes for products, which AI Search uses to find catalog items by characteristics and options. The **Display name** field is also indexed, which AI Search uses to find catalog items by the product offering name.
    -   The Service Specification indexed source uses the Service Specification \[sn\_prd\_pm\_service\_specification\] table as the source.
    -   Semantic Index Configuration settings define the embedding model, chunking configuration, and the semantic index fields used to control semantic indexing in AI Search. To learn more about semantic indexing, see [Semantic index configuration for indexed sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/semantic-index-cfg-ais.md).
    For more information on indexed sources, see [Indexed sources in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/indexed-sources-ais.md).

-   **Search source**

    A search source defines the searchable set of indexed records to be used as the search source and the conditions for items that can be searched. For example, the Product Offering Search source has two conditions that a product offering must meet so that it's returned as a search result:

    -   \[State\] \[is\] \[published\]
    -   \[Sellable\] \[is\] \[true\]
    The Service Specification Search source has one condition, \[State\] \[is\] \[published\], that a specification must meet so that it's returned as a search result.

    For more information on search sources, see [Search sources in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-sources-ais.md).

-   **Search profiles**

    Search profiles \(Product Offering Search Profile and Service Specification Search Profile\) manage the search experience offered to users and the data to be searched. You can fine tune the synonyms, stop words, typo handling rules used in auto-correction, and result improvement rules that control the product catalog search experience. To learn more about the features that can be changed in a search file, see [Search profiles in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/defining-search-profiles-ais.md).

-   **Search application configurations**

    Search application configurations define the search engine used, the search profile used, and also auto-complete suggestions. For details about these configurations, see [Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/defining-search-app-cfgs-ais.md).


Product catalog admins inherit the ais\_admin role, which allows them to create, read, update, and delete content indexing and search settings for AI Search.

## Implementing AI Search for product catalog

Users with the admin role perform the following steps to implement AI Search for the product catalog.

1.  [Install AI Search for Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/install-ais-next-experience-app.md) only if you upgraded from Tokyo or a previous release.

    Skip this step if you're a new customer using the Brazil release or if your instance was zBooted in the Brazil release. AI Search for Next Experience is automatically installed.

2.  [Configuring AI capabilities in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-ai-capabilities-sales-crm.md).

    Depending on your entitlements, the ServiceNow Otto for Sales Automation plugin might be automatically installed. If it is not automatically installed but you have the appropriate entitlements, install the ServiceNow Otto for Sales Automation plugin \(sn\_som\_gen\_ai\). This plugin installs the AI Search RAG plugin \(sn\_ais\_rag\) and the AI Search Semantic Controller plugin \(com.glide.ais.semantic\_search\) for the AI Search Retrieval Augmented Generation \(RAG\) application used by AI Search for product catalog.

    **Note:** If you don't install ServiceNow Otto for Sales Automation plugin \(sn\_som\_gen\_ai\), the product catalog interface provides simple keyword search, also known as Zing search.

3.  [Run scheduled job to populate product offering categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-scheduled-job-prod-offer-categories.md) only if you upgraded to the Brazil.

    This step adds the product offering categories field to the Product Offering table. Skip this step if you're a new customer using the Brazil release or if your instance was zBooted in the Brazil release.

4.  [Run scheduled job to publish stop words dictionary, search profiles, and index tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-sched-job-index-stopwords-profile.md).

    This scheduled job sets up the indexes and publishes the stop word dictionary and search profiles used in AI Search for product catalogs.

5.  [Enable AI Search in product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-ai-search-catalog.md).

    Set the **sn\_prd\_pm.enable\_ai\_search\_in\_catalog** property to true, which enables AI Search for the product catalog interface and verifies that the necessary files are configured to run AI Search.

6.  [Reindex the product offering search index](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/reindex-product-offering-search.md) only if you're using AI Search in the product catalog and upgraded to the Brazil release.

    Skip this step if you're a new customer using the Brazil release or if your instance was zBooted in the Brazil release. The Product Offering Indexed Source is reindexed automatically.


After AI Search has been implemented, product catalog admins can manage and customize various AI Search features if needed. Product catalog admins inherit the ais\_admin role, which allows them to create, read, update, and delete content indexing and search settings for AI Search.

-   **[Run scheduled job to populate product offering categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-scheduled-job-prod-offer-categories.md)**  
After upgrading to the Zurich release and the ServiceNow Otto for Sales Automation plugin is installed, run a scheduled job that generates the product offering categories for pre-existing product offerings in the product catalog with AI Search.
-   **[Run scheduled job to publish stop words dictionary, search profiles, and index tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-sched-job-index-stopwords-profile.md)**  
After upgrading to the Brazil release and the ServiceNow Otto for Sales Automation plugin has been installed, run a scheduled job that publishes the stop word dictionary, search profiles, and index tables for using AI Search in the product catalog.
-   **[Enable AI Search in product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-ai-search-catalog.md)**  
Use the sn\_prd\_pm.enable\_ai\_search\_in\_catalog property to enable AI Search in the product catalog interface for Sales Customer Relationship Management.
-   **[Reindex the product offering search index](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/reindex-product-offering-search.md)**  
Reindex the Product Offering Indexed Source so that AI Search considers the product offering display name, in addition to product characteristics, when ranking search results in the product catalog.

**Parent Topic:**[Maintaining and scaling the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/maintaining-scaling-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

