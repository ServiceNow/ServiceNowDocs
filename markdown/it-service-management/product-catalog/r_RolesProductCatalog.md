---
title: Roles installed with Product Catalog
description: Product Catalog plugin adds the following roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/product-catalog/r\_RolesProductCatalog.html
release: brazil
product: Product Catalog
classification: product-catalog
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Components installed with Product Catalog, Product Catalog, Asset Management common applications, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Roles installed with Product Catalog

Product Catalog plugin adds the following roles.

<table id="table_zgd_3vv_dp"><thead><tr><th>

Role

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

model\_manager

</td><td>

Can create CMDB models. Users with the model\_manager or asset role can create, edit, and delete hardware and consumable models. Creating, editing, and deleting model categories requires the category\_manager role, which contains the model\_manager role. The asset role contains the category\_manager role.

</td><td>

-   catalog\_editor
-   canvas\_user

</td></tr><tr><td>

category\_manager

</td><td>

Can do everything that model managers can do and can administer model categories.

</td><td>

model\_manager

</td></tr></tbody>
</table>**Parent Topic:**[Components installed with Product Catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/product-catalog/r_InstalledWithProductCatalog.md)

