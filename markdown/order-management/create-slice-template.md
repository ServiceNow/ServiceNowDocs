---
title: Create and publish a template
description: Create and publish a template so that you can define the 5G network services for your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-slice-template.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Defining product characteristics, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and publish a template

Create and publish a template so that you can define the 5G network services for your organization.

## Before you begin

Role required:

-   sn\_prd\_pm.product\_catalog\_admin
-   sn\_prd\_pm.product\_catalog\_manager \(Read-only access\)

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Template** &gt; **All**.

4.  Select **New**.

5.  On the form, fill in the fields.

<table id="table_lm4_zxw_lxb"><thead><tr><th>

Fields

</th><th>

Descriptions

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-generated number of the template.

</td></tr><tr><td>

Name

</td><td>

Name of the template.

</td></tr><tr><td>

Description

</td><td>

Description of the template.

</td></tr><tr><td>

State

</td><td>

State of the template.-   **Draft**

The template is created, but not yet published in the catalog to be used in the product or service specifications.

-   **Published**

The template is published in the catalog and in use in the product or service specifications.

-   **Retired**

The template is retired and you can't make any changes to the retired template.

-   **Archived**

The template is archived. You can archive only a retired template.

</td></tr></tbody>
</table>6.  Select **Save**.

7.  Navigate to the **Template Characteristics** tab, select **New**, and fill in the fields on the form.

    |Fields|Descriptions|
    |------|------------|
    |Number|System-generated number of the template characteristic.|
    |Characteristic|Characteristic of the network service that you're defining.|
    |Template|Template name that is automatically selected.|
    |Mandatory|Mandatory characteristics that are confirmed by the system when this option is selected.|

8.  Select **Save**.

9.  Select the **Template Characteristic Options** tab, select **New**, and fill in the fields on the form.

    |Fields|Descriptions|
    |------|------------|
    |Number|System-generated number of the template characteristic option.|
    |Template characteristic|Template characteristic that you've defined.|
    |Characteristic option|List of the characteristic options defined in the Template Characteristic table.|

10. Publish, save, or copy the draft template.

<table id="choicetable_q3p_bpt_txb"><thead><tr><th align="left" id="d39427e392">

Action

</th><th align="left" id="d39427e395">

Description

</th></tr></thead><tbody><tr><td id="d39427e401">

**Publish**

</td><td>

Publish the draft template so that you can use it in a service specification.**Note:**

A dialog box appears with the following message: Changes to templates are not allowed once published. Are you sure you want to publish?

Do one of the following actions:

-   To skip publishing this template, select **Cancel**.
-   To publish this template, select **OK**.
When you publish it, its state changes from Draft to Published.

</td></tr><tr><td id="d39427e430">

**Save**

</td><td>

Update the template with the new data that you added.

</td></tr><tr><td id="d39427e439">

**Copy**

</td><td>

Copy the data in this template so that you can create a template from it.

</td></tr></tbody>
</table>
## What to do next

Create and publish the service specifications and associate them with the templates. For more information, see [Create and publish service specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-service-specification.md).

-   **[Retire or archive a template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-retire-archive-template.md)**  
Move a published slice template to a Retired or Archived state when the template is no longer in use. When you retire a template, you can't use it in a service specification.

**Parent Topic:**[Defining product characteristics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/defining-prod-characteristics.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

