---
title: Create and publish a specification version
description: Create and publish a version of an existing specification in a Published state so that you can offer an improved version of it to your customers in your product catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-publish-new-version-specification.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 8
breadcrumb: [Specification versioning, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and publish a specification version

Create and publish a version of an existing specification in a Published state so that you can offer an improved version of it to your customers in your product catalog.

## Before you begin

Before you can create a version of a specification, an initial base version must be published. You provide the same information as for the base version, with a few important differences. The **Create New Version** button is available only for the latest published version.

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

You create versions of service and resource specifications in the same manner as you do a product specification.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Specifications** &gt; **Product Specifications**.

4.  In the Product Specifications list, select the product specification that you want to create a version for.

5.  Select **Create New Version**.

    The manner in which you create a version of a specification is similar to how you created its initial version, with the differences that are explained in the following table.

<table id="table_pyl_fvq_4nb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the new product specification. If the name of the item for the new version differs from the previous version, you can enter a new name. For example, if the name of the item is SD-WAN Security, override it if you want a new name for the new version.

</td></tr><tr><td>

Version

</td><td>

Version number that is assigned to a specification:

-   When you create the initial version, 1 appears in this field, and can't be changed.
-   When you create subsequent versions of the specification, the next incremental number appears in this field after you select **Create New Version**. For example, 4 appears in this field if 3 was the previous version number.


</td></tr><tr><td>

Display name

</td><td>

Displayed name that appears for the specification in the ServiceNow AI Platform when this version of the specification is in effect.

-   When you create the initial, or base version of the specification \(for example, version 1\), you must enter free-form text, which is usually the name of the specification, into the field.
-   When you create versions of the specification, a system-assigned concatenation of the specification name and its current version number appears, but can be overwritten. For example, SD-WAN Edge Device v2 appears in this field when:
    -   SD-WAN Edge Device is the name of the specification.
    -   Version 2 is the current version of the specification.


</td></tr><tr><td>

Initial version

</td><td>

Name of the base version of the specification that appears but can't be changed.

</td></tr><tr><td>

Previous version

</td><td>

Name of the previous version of the specification. For example:

-   When you create the initial version of the specification \(for example, version 1\), this field is empty.
-   When you create a version \(version 2\) with a slightly different name, the name of the specification at its initial creation appears here.
-   When you create a subsequent version \(version 3\), the name of the specification as it was at version 2 appears here.
You can't change this field.

</td></tr></tbody>
</table>    For information about the remaining field descriptions, see .

    A draft version of the specification opens, with the version fields set and the specification data copied from the published version. To learn what is copied, see [Specification versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-specifications.md).

6.  Review the fields on the draft version and update them as needed.

7.  To reflect the engineering changes to the product, update the characteristics, relationships, and rules on the draft version as needed.

    1.  To update the characteristics and characteristic options that are associated with your specification, use the Specification Characteristics tab. For more information, see [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md).
    2.  To update the specification relationships and their decomposition rules and quantity mappings, use the Specification Relationships tab under **More**. For more information, see [Create specification relationships and quantity mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-specification-rels.md).
    3.  To update attribute mappings, use the Attribute Mappings tab under **More**. For more information, see [Defining mappings for attribute value propagation to domain orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-propagate-domain-order-attributes.md).
    4.  To create a product offering from the specification, use the Product Offerings tab.
    5.  To update compatibility rules, use the Compatibility Rules tab under **More**. For more information, see [Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md).
    **Warning:** Attribute mapping rules and decomposition rules that were created with the condition builder aren't copied to the new version. Recreate these rules on the new version before you publish it.

8.  When you finish creating the specification version, perform one of the following actions.

<table id="choicetable_product_offering"><thead><tr><th align="left" id="d206902e348">

Action

</th><th align="left" id="d206902e351">

Description

</th></tr></thead><tbody><tr><td id="d206902e357">

**Publish**

</td><td>

Publish the draft specification so that you can use it in a product catalog as follows: -   When you publish it, its state changes from Draft to Published.
-   After you publish a specification, you can't change or delete it, unless you create a version for it.


</td></tr><tr><td id="d206902e375">

**Save**

</td><td>

Save your changes to the draft specification without publishing it for use in a product catalog.

</td></tr><tr><td id="d206902e384">

**Copy**

</td><td>

Copy the data in this specification so that you can create a specification from it. For example, you can use the Copy function if you want to create a base version specification that is similar to SD-WAN Edge Device v2, but with a separate version track.

 When you use the Copy function, it creates a base version specification, and sets the values in these fields:

-   **Version**: 1 \(base version\)
-   **Initial version**: SD-WAN Edge Device v2
-   **Previous version**: empty


</td></tr></tbody>
</table>
## Result

The published specification version is available to use in product offerings in your product catalog.

When you publish the updated specification version, the ServiceNow AI Platform® performs validations on your edits. These validations confirm that all rules are valid with the characteristic and characteristic options that are available for the new specification version. An error might occur if you inadvertently remove or change the characteristics or characteristic options that are referenced by the other rules that are associated with the new specification version. If an error occurs, a message similar to the one in the following example appears:

\[Omitted image "publish-new-specification-version-validation-errors.png"\] Alt text: Message showing a list of all the validation errors and their details.

You can publish a new specification version only after you resolve all errors. The following table contains some possible validation errors that you may see and the actions you can take to resolve the issue.

<table id="table_snw_zpt_2tb"><thead><tr><th>

Error

</th><th>

Resolution actions

</th></tr></thead><tbody><tr><td>

Invalid specification version in the specification relationship.

</td><td>

Update the source specification version to the current version: 1.  Select **Specification Relationships**.
2.  Update the **Source Specification** field in the Specification Relationships form. For example, if you're creating SD-WAN Edge Device version 2, and it contains the previously published SD-WAN Edge Device version 1, update the field accordingly.

</td></tr><tr><td>

Invalid specification versions in the decomposition rule.

</td><td>

Update the source specification version to the current version: 1.  Select **Specification Relationships**.
2.  Update the **Source Specification** field in the Specification Relationships form.

</td></tr><tr><td>

Invalid characteristic in the decomposition rule.

</td><td>

Update or remove the invalid characteristic in the Decomposition Rules form:1.  Select **Specification Relationships**.
2.  Open the specification relationship that the error names, and then update or remove the invalid characteristic in its decomposition rule.

</td></tr><tr><td>

Invalid characteristic options in the decomposition rule.

</td><td>

Update or remove the invalid characteristic options in the Decomposition Rules form:1.  Select **Specification Relationships**.
2.  Open the specification relationship that the error names, and then update or remove the invalid characteristic options in its decomposition rule.

</td></tr><tr><td>

Invalid characteristic options in the quantity rule.

</td><td>

Update or remove the invalid characteristic options in the quantity mappings of the specification relationship:1.  Select **Specification Relationships**.
2.  Open the specification relationship that the error names, and then in the **Quantity Mappings** list, update or remove any invalid characteristic options.

</td></tr><tr><td>

Invalid specification version in the attribute propagation rule.

</td><td>

Update the **Source Specification** field in the Attribute Mappings form to the current version.

</td></tr><tr><td>

Invalid characteristic in the attribute mapping rule.

</td><td>

Update or remove the invalid characteristics in the Attribute Mappings form:1.  Select **Attribute Mappings**.
2.  Update or remove any invalid characteristics.

</td></tr></tbody>
</table>## What to do next

To move your customers' existing product inventory to the new specification version, create and publish a product offering for the new version, and then upgrade the inventory. For more information, see [Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md).

**Parent Topic:**[Specification versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-specifications.md)

**Related topics**  


[order-mgt-product-data-model]

[Create and publish product specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-product-specification.md)

[Create and publish service specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-service-specification.md)

