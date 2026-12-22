---
title: Monitor upgrade inventory jobs
description: View the status of an upgrade inventory job and find out why records failed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-view-upgrade-inventory-job-status.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 4
breadcrumb: [Inventory upgrades to a new specification version, Specification versioning, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Monitor upgrade inventory jobs

View the status of an upgrade inventory job and find out why records failed.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

An upgrade inventory job is created when you select **Upgrade inventory** on an earlier version of a specification. For more information, see [Upgrade inventory to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update-silent-batch-utility.md).

## Procedure

1.  Navigate to **All** &gt; **Product Catalog Management** &gt; **Upgrade Inventory Jobs** and select **All**.

    To see only jobs in the Completed state, select **Upgrade Jobs** instead. To see only jobs in the Error state, select **Failed Upgrade Jobs**.

2.  Select the inventory job that you’re working with.

<table id="table_uhn_qqh_sbc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

A system-generated number identifying the inventory job.

</td></tr><tr><td>

Source specification

</td><td>

Earlier specification version that you upgrade the product inventory from.

</td></tr><tr><td>

Target specification

</td><td>

Latest published version of the specification that the product inventory is upgraded to. This field is automatically set and is read-only.

</td></tr><tr><td>

Payload

</td><td>

Catalog data of the target specification in JSON format. For a product specification, the payload contains its latest published simple product offering. For a service specification, it contains the service specification. The payload is for information only. It isn't used to process the job, and you can't edit it to supply characteristic values.

</td></tr><tr><td>

State

</td><td>

State of the job.-   **Ready**

Default state. The job is created and waiting to be processed.

-   **In progress**

The job passed validation, and its product inventory records are queued in the inbound queue for change order creation.

-   **Completed**

No inbound queue records for the job are still in progress. A scheduled job that runs every 4 hours sets this state, so it can appear some time after processing finishes. A Completed job can include inbound queue records that failed. Completed means that the change orders were created. It doesn't mean that the change orders are fulfilled.

-   **Error**

A validation failed. The Error Message field shows the reason.

</td></tr><tr><td>

Error Message

</td><td>

Reason that the job failed validation. Errors for individual product inventory records are displayed on their inbound queue records.

</td></tr></tbody>
</table>3.  If the job is in the Error state, resolve the cause that the **Error Message** field shows.

    |Error message|Resolution|
    |-------------|----------|
    |`Target specification cannot be empty`|Publish a newer version of the specification, and then upgrade the inventory again.|
    |`Could not find published version for the specified source`|Publish a newer version of the specification, and then upgrade the inventory again.|
    |`Source and target specifications cannot be the same.`|Upgrade from an earlier version of the specification, not from the latest published version.|
    |`A job is already in progress for the given Source and target specifications.`|Wait for the existing job for the same specifications to finish.|
    |`No product offerings found for source or target specification`|Make sure that both the earlier version and the newer version of the specification have a published product offering, and then upgrade the inventory again.|
    |`Unsupported spec type for an upgrade`|Upgrade inventory only from a product specification or a service specification.|
    |`Invalid source spec or target spec`|Make sure that the latest published product offering of each specification version is published and valid, and then upgrade the inventory again. For a service specification, make sure that each service specification version is published and valid.|
    |`Required or mandatory relationships in source has been deleted in target specification.`|Restore the required relationship on the target version, or publish a corrected version that includes it.|
    |`For ::{0} required characteristics do not have default characteristic option defined.`|Define a default characteristic option for each mandatory characteristic of the new bundled child product specification that the message names, and then publish the change.|

4.  After you resolve the error, open the earlier specification version and select **Upgrade inventory** again to create a job.

    A job in the Error state doesn't prevent a new job for the same specifications.

5.  If the job is in the Completed state, check its inbound queue records for records in the Error state.

    To see only the records for the job, filter the Inbound Requests list by the **Job id** field. A record that succeeded is in the Completed state, and its **Record id** field shows the change order number. A Completed job can include records that failed. The error message of a failed inbound queue record starts with `Order creation failed`, followed by the reason.


## What to do next

Review and process the change orders that the job generated. For more information, see [Upgrade inventory to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update-silent-batch-utility.md).

**Parent Topic:**[Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

