---
title: Retire or archive a template
description: Move a published slice template to a Retired or Archived state when the template is no longer in use. When you retire a template, you can't use it in a service specification.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-retire-archive-template.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Create and publish a template, Defining product characteristics, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retire or archive a template

Move a published slice template to a Retired or Archived state when the template is no longer in use. When you retire a template, you can't use it in a service specification.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin

## About this task

After you retire or archive a template, you can't do the following actions:

-   Update the template
-   Use it to create other template entities such as template characteristics and template characteristics options

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Template** &gt; **All**.

4.  Open the template that you want to retire and select **Retire**.

    A dialog box appears with the following message: `Are you sure you want to retire this template? Once you retire it, you can't make changes to it.`

    If the template is being used in a published specification, the following message appears: `Are you sure you want to retire this template? It's used in one or more published specifications.`

    Perform one of the following actions:

    -   To skip the retirement of this template, select **Cancel**.
    -   To retire this template, select **Retire**.
5.  Archive this template by selecting **Archive**.

    A dialog box appears with the following message: `Are you sure you want to archive this template?`

    Perform one of the following actions:

    -   To skip archiving this template, select **No**.
    -   To archive this template, select **Yes**.
    **Note:** You can only archive a retired template.


**Parent Topic:**[Create and publish a template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-slice-template.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

