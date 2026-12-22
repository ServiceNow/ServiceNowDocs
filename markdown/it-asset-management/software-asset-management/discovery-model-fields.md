---
title: Discovery models fields
description: Discovery Models form and related list field descriptions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/discovery-model-fields.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Software Asset Management references, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Discovery models fields

Discovery Models form and related list field descriptions.

## Discovery Models form

<table id="table_cql_sx5_hp"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr id="row_xv5_pcp_sfb"><td>

Display name

</td><td>

Name of the discovery model as it appears in record lists. This value is generated automatically using the discovered publisher, discovered product, and discovered version.

</td></tr><tr><td>

Normalization status

</td><td>

[Status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/normalization-status.md) of the normalization process:-   Normalized
-   Partially Normalized
-   Publisher Normalized
-   Match Not Found
-   Manually Normalized
-   New

 **Note:** If a normalization suggestion record exists, a caution icon is shown next to the **Normalization status** field.

The caution icon opens the [Normalization Suggestion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/view-norm-suggestions-sam.md) record for the discovery model.

</td></tr><tr id="row_z1l_pcp_sfb"><td>

Publisher

</td><td>

Normalized publisher of the software.

</td></tr><tr id="row_anb_pcp_sfb"><td>

Product

</td><td>

Normalized product name of the software.

</td></tr><tr id="row_phr_4cp_sfb"><td>

Version

</td><td>

Normalized version of the software product.

</td></tr><tr id="row_oth_4cp_sfb"><td>

Discovered publisher

</td><td>

Discovered publisher of the software.

</td></tr><tr id="row_vjz_ncp_sfb"><td>

Discovered product

</td><td>

Discovered name of the software.

</td></tr><tr id="row_zvr_ncp_sfb"><td>

Discovered version

</td><td>

Discovered version of the software.

</td></tr><tr><td class="sub-head" colspan="2">

Additional Information

</td></tr><tr id="row_vkw_mcp_sfb"><td>

Product type

</td><td>

-   Child: Subcomponent of main software \(not licensable\).
-   Driver: Software product that controls a device.
-   Licensable: Software product that is licensable.
-   Not Licensable: Software product that is not licensable.
-   Patch: Software product designed to update, fix, or improve an existing computer program.
-   Unknown: Not discovered.

For unknown product types, the product type can be changed to another value.

When the product type is changed, the normalization status of the discovery model is updated to Manually Normalized.


 The reconciliation process only considers software discovery models that are licensable.

</td></tr><tr id="row_pqm_mcp_sfb"><td>

Platform

</td><td>

Platforms include:-   Windows
-   macOS
-   UNIX

</td></tr><tr id="row_r2c_mcp_sfb"><td>

Language

</td><td>

Languages include:-   Dutch
-   English
-   French
-   German
-   Italian
-   Spanish

 If discovered, more languages are generated.

</td></tr><tr id="row_zbp_lcp_sfb"><td>

Edition

</td><td>

Normalized edition of the software.

</td></tr><tr id="row_hzc_lcp_sfb"><td>

Full version

</td><td>

Normalized full version of the software.

</td></tr><tr><td>

Exclude from content service

</td><td>

Option that excludes the software discovery model details from being transferred to the [Software Asset Management Content Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/c_SAMContentService.md).The value is set on the [custom product](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/t_AddACustomProduct.md) form.

 **Note:** This field is only shown for custom products when you have opted in to the Software Asset Management Content Service.

</td></tr><tr><td>

Software model

</td><td>

References the software model associated with the discovery model for reporting purposes. This association enables reporting on software models and their related Configuration items \(CIs\) through the discovery model relationship.

 The field is automatically populated with an existing software model that has the closest matching version. If a matching software model does not exist, a new model is created only when automatic software model creation is enabled, and otherwise the field remains empty.

**Note:** The field is not required for software license reconciliation. An empty value does not indicate an error and does not affect reconciliation.

</td></tr><tr><td>

Software component model

</td><td>

References the [software component model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/software-component-model-table.md) that represents the normalized software for the discovery model. The field is read-only.

 The **SAM - Generate software component model** scheduled job populates the field based on the version level system property. When the property is Full, the field references the full version software component model, or the major version model when no full version exists. When the property is Major, it references the major version model. When the property is None, the field is empty.

 If the referenced software component model is deleted, the field is cleared and is restored on the next run of the job.

 The field is reportable, so you can dot-walk from a software installation to its discovery model and to the software component model.

</td></tr></tbody>
</table>## Additional Information section

<table id="table_qfv_kk2_1kb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Product type

</td><td>

-   Child: Subcomponent of main software \(not licensable\).
-   Driver: Software product that controls a device.
-   Licensable: Software product that is licensable.
-   Not Licensable: Software product that is not licensable.
-   Patch: Software product designed to update, fix, or improve an existing computer program.
-   Unknown: Not discovered.

For unknown product types, the product type can be changed to another value.

When the product type is changed, the normalization status of the discovery model is updated to Manually Normalized.


 The reconciliation process only considers software discovery models that are licensable.

</td></tr><tr><td>

Platform

</td><td>

Platforms include:-   Windows
-   macOS
-   UNIX

</td></tr><tr><td>

Language

</td><td>

Languages include:-   Dutch
-   English
-   French
-   German
-   Italian
-   Spanish

 If discovered, more languages are generated.

</td></tr><tr><td>

Edition

</td><td>

Normalized edition of the software.

</td></tr><tr><td>

Full version

</td><td>

Normalized full version of the software.

</td></tr><tr><td>

Exclude from content service

</td><td>

Option that excludes the software discovery model details from being transferred to the [Software Asset Management Content Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/c_SAMContentService.md).The value is set on the [custom product](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/t_AddACustomProduct.md) form.

 **Note:** This field is only shown for custom products when you have opted in to the Software Asset Management Content Service.

</td></tr></tbody>
</table>## Software Installation related list

|Field|Description|
|-----|-----------|
|Display name|Name of the software install as it appears in the record lists.|
|Publisher|Name of the publisher of the software.|
|Version|Version of the software.|
|Installed on|Name of the hardware the software is installed on.|

**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/references.md)

