---
title: Software Component Model table
description: The Software Component Model \[cmdb\_software\_component\_model\] table stores component model records that serves industries and use cases across different solutions on the ServiceNow Platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/software-component-model-table.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 6
breadcrumb: [Exploring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Software Component Model table

The Software Component Model \[cmdb\_software\_component\_model\] table stores component model records that serves industries and use cases across different solutions on the ServiceNow Platform.

## Overview of Software Component Model table

The Software Component Model table extends from the System Component Model \[cmdb\_sw\_component\_model\] table that resides in the Data Foundation Model \(sn\_cmdb\_foundation\) application. The Software Component Model table can consist of various entities.

When the version level system property is set to Full or Major, the **SAM - Generate software component model** scheduled job creates software component model records for discovery models that meet all of the following conditions:

-   Has a status of Normalized or Manually Normalized.
-   Has a normalized publisher, product, and version.

The **SAM - Generate software component model** scheduled job runs daily and generates software component models from the normalized discovery models. The job uses the system property, **sn\_itam\_samp.software\_component.choice.version\_level**, to determine the granularity of the normalized version. You can configure this system property to set the version level options, which include the following versions:

-   Full
-   Major
-   None

**Note:** The system property is set to None by default, so no software component models are generated until you set it to Full or Major. Users with the admin or sam\_admin role can change the setting. Any other value causes the job to skip generation and complete with errors.

Two records are created in the Software Component Model table when a Full version and a Major version exist for the normalized discovery model. However, only one record is created if only the Major version exists.

You can also manually create a software component model record in the Software Component Model \[cmdb\_software\_component\_model\] table. If you have the Basic Software Asset Management or the Software Asset Management Professional application while creating the record, you can reference the Software Product \[samp\_sw\_product\] table. If you aren't using the Software Asset Management application, you must type in the software product name.

The **Record source** field on a software component model shows how the record was created: **Discovery model** for records that the scheduled job creates, or **Manual** for records that you create manually. The field is read-only. The software component model list and form also show the **Version** and **Build** fields.

When you create a software component model manually, the **Manufacturer**, **Version**, and **Product** fields are mandatory, and you can't edit them from the list. The **Product** lookup shows only products from the selected manufacturer, and changing **Manufacturer** to a different company clears **Product**.

If a manually created software component model matches a discovery model's manufacturer, product, version, build, edition, and domain, the scheduled job references it instead of creating a new one.

## Software component model reference on discovery models

Each normalized discovery model can reference its software component model in the read-only **Software component model** field on the Software Discovery Model \[cmdb\_sam\_sw\_discovery\_model\] table. The reference is reportable, so you can dot-walk from a configuration item to its software installations, their discovery models, and the related software component models.

The **SAM - Generate software component model** scheduled job sets the reference based on the version level system property:

-   **Full**: References the full version software component model, or the major version model when no full version exists.
-   **Major**: References the major version software component model.
-   **None**: Generates no software component models and clears the reference on all discovery models.

On each run, the job updates only the discovery models whose reference is empty or doesn't match. Changes to the property or to discovery models take effect on the next daily run. Running the job on demand requires the system\_scheduler\_admin role.

When a discovery model is re-normalized, the next run of the job updates the reference to the software component model that matches the new normalized values. Earlier software component models are retained.

If the normalized publisher, product, or version of a discovery model is empty, the job clears its reference on the next run.

If you delete a software component model, the reference is cleared on the affected discovery models. On the next run, the job recreates the software component model and restores the reference.

In domain-separated instances, the job creates software component models in the domain of the discovery model and processes each domain separately. The version level property is global, so clearing the reference applies to all domains.

## Upgrade information

On upgrade, if the previous property was set, its value is copied to the new property. Otherwise the new property is set to None, so the one-time run doesn't generate software component models or populate references. Set the property to Full or Major to generate software component models and populate the reference on the next run.

The **SAM - Generate software component model** scheduled job runs daily and creates software component model records for newly normalized discovery models. The **Create software component model** business rule that previously created these records when a discovery model was normalized has been removed. Because the records are created on a schedule, a newly normalized discovery model might not have a software component model, or a reference to one, until the next run of the job.

**Note:** The Software Discovery Model table is available if you have Basic Software Asset Management or the Software Asset Management Professional application running on your ServiceNow instance.

When you install or upgrade, fix scripts perform the following tasks:

-   Copy the value of the previous property, **com.snc.sam.software\_component.choice.version\_level**, which is no longer used, to the **sn\_itam\_samp.software\_component.choice.version\_level** property. The Full, Major, and None values are kept, Both is set to Full, and any other value is set to None.
-   Run the scheduled job once, which creates any missing software component models and populates the reference on all qualifying discovery models.
-   Delete software component models with a record source of **Discovery model** that have no manufacturer or product.
-   Set the record source to **Manual** on existing software component models that don't have one.

On a new installation, the version level property is set to none, so the initial run doesn't generate software component models.

## Discovery model considerations

The following are some considerations to keep in mind for discovery models:

-   System property changes: When the version level property changes, the next run of the job creates any missing software component models for the new version level and updates the reference on discovery models whose reference differs. Existing software component models are retained.
-   Model deletion or modification: If you delete a software component model, the next run of the job recreates it and restores the reference on the affected discovery models. If you modify a software component model so that it no longer matches a discovery model, the next run of the job references the software component model that matches the discovery model's normalized values, creating one if none exists. The modified software component model is retained but is no longer referenced.
-   Manual re-normalization: When a discovery model is manually normalized with new values, the existing software component model remains as is. The system creates a new software component model only if one does not already exist.

**Parent Topic:**[Exploring Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/explore-sam-workspace.md)

