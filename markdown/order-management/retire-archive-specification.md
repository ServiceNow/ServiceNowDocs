---
title: Retire or archive a specification version
description: Move a published specification version to a Retired or Archived state when the version is no longer in use or being sold to your customers. When you retire a specification version, you can't use it in a product offering or create a specification version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/retire-archive-specification.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Retiring or archiving versioned specifications and product offerings, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retire or archive a specification version

Move a published specification version to a Retired or Archived state when the version is no longer in use or being sold to your customers. When you retire a specification version, you can't use it in a product offering or create a specification version.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

You can maintain only one active version of the specification. When you retire or archive a specification version, you can't do the following actions:

-   Update the specification version.
-   Use it to create other catalog entities or rules such as product offerings, specification relationships, attribute mappings, or decomposition rules.

You retire or archive service and resource specification versions in the same manner.

**Note:** To archive a specification version, you must first retire it.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Specifications** &gt; **Product Specifications**

4.  Select a record you want to modify.

5.  Navigate to **More** &gt; **Versions \(n\)** to view all the versions that are related to this specification.

    Here, n represents the number of base and previous versions for this specification. You can select one or more versions to retire or archive.

6.  Select the versions you want to retire.

7.  On the published specification version, select **Retire**.

    You can't retire a specification version that's still in use. If any of the following conditions apply, an error message appears and the version stays published:

    -   The specification is used in a product offering that's in the Published state. Product offerings in the In Test or Staged state don't block the retirement.
    -   The specification is the target specification in a specification relationship whose source specification is published.
    -   The specification is the target specification in an active compatibility rule. This condition applies only when Compatibility Management \(sn\_compt\_mgmt\) is active on your instance.
    For a product offering or a specification relationship, the following message appears:

    ```
    This specification can't be retired since it's used in published product offerings or other specifications.
    ```

    If an active compatibility rule blocks the retirement, the following message appears instead:

    ```
    This specification can't be retired since it's used in published product offerings, other specifications, or target specifications for active compatibility rules.
    ```

8.  In the Confirmation dialog box, select **Retire**.

    The specification state changes to Retired. You can't make changes to it, use it in a product offering, or create specification versions from it.

9.  To archive the retired specification version, select **Archive**.

10. In the Confirmation dialog box, select **Archive**.

    The specification state changes to Archived.


**Parent Topic:**[Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md)

**Related topics**  


[Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md)

[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

