---
title: Upgrade inventory to a new specification version
description: Upgrade existing product inventory from an earlier specification version to the latest published version, so that your customers' inventory reflects the changes in the new version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-configure-specification-version-update-silent-batch-utility.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 5
breadcrumb: [Inventory upgrades to a new specification version, Specification versioning, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Upgrade inventory to a new specification version

Upgrade existing product inventory from an earlier specification version to the latest published version, so that your customers' inventory reflects the changes in the new version.

## Before you begin

A newer version of the specification must be published. Both the earlier version and the newer version should have a published product offering. The earlier version usually already has one. For more information, see [Create and publish a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-publish-new-version-specification.md) and [Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md).

The **sn\_ind\_tmt\_orm.allowSpecVersionUpdateInChangeOrder** system property is set to `true`. For more information, see [Enable specification version updates in change orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update.md).

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

When you select **Upgrade inventory**, an upgrade inventory job creates one change order for each active product inventory record that uses the earlier version. You review and process these change orders to move the inventory to the new version.

## Procedure

1.  Navigate to **All** &gt; **Product Catalog Management** &gt; **Specifications** &gt; **Product Specifications** and open the earlier published version of the specification that your product inventory uses.

    The **Upgrade inventory** action appears only on a version that isn't the latest published version. You upgrade inventory for a service specification in the same way, from the service specification form.

    \[Omitted image "som-prod-spec-version-update.png"\] Alt text: Image shows the Product Specification window that let managers update specification version.

2.  Select **Upgrade inventory**.

    A confirmation message asks whether you want to upgrade the inventory to the latest version.

3.  In the Upgrade Version dialog box, select **Yes**.

    The message `The job record has been inserted` appears with a link to the upgrade inventory job. The job's source specification is the version that you opened, and its target specification is automatically set to the latest published version of the specification.

    If a job for the same source and target specifications is already in the Ready or In progress state, the message `A job is already in progress for the given Source and target specifications.` appears and no job is created. Monitor the existing job instead.

4.  Monitor the upgrade inventory job and resolve any errors.

    For more information, see [Monitor upgrade inventory jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-view-upgrade-inventory-job-status.md).

    \[Omitted image "som-upgrade-inventory-job.png"\] Alt text: Upgrade inventory job window that allows managers to view the progress of an inventory upgrade job.

5.  Navigate to **All** &gt; **Inbound Queue** &gt; **Inbound Requests** and select the record id you’re working with to view the status.

    The job creates one inbound queue record for each active product inventory record that uses the source specification. To see only the records for your job, filter the list by the **Job id** field. Inbound queue records are processed every 15 minutes, and each processed record creates a change order. When the change order is created, the inbound queue record moves to the Completed state with the status Success, and its **Record id** field shows the change order number. If a change order can't be created, the inbound queue record moves to the Error state, and its error message starts with `Order creation failed`, followed by the reason.

6.  Review and approve each generated change order.

    The generated change orders are in the New state and have the work note `This order is generated by Upgrade inventory job`. Each change order keeps the existing values of characteristics that exist in both versions. A new mandatory characteristic gets its default characteristic option, or a blank value if it has no options. New optional characteristics aren't added, and new mandatory bundled child products are added.

    1.  In the inbound queue record, select the change order number in the **Record id** field.

        You can also find the change orders by the work note `This order is generated by Upgrade inventory job`.

    2.  Open each order line item of the change order.

        Each order line item uses the latest published product offering of the target specification. Bundled child specifications appear as child order line items.

    3.  In the **Order Characteristics** related list, compare the **Previous characteristic value** column with the **Characteristic value** column.

        For a value that's carried over, both columns show the same value.

    4.  To change a value, double-click the **Characteristic option** cell, select the new option, and save the change.

        The **Previous characteristic value** column keeps the earlier value, and the **Characteristic value** column shows the new value.

    5.  On the change order, select **Approve**.

    The change order and its order line items move to the In progress state, and fulfillment starts. The product inventory record moves to the Change pending state and keeps the earlier specification version until the order is fulfilled.


## Result

When the change order is fulfilled, its product inventory record uses the latest published version of the specification.

**Parent Topic:**[Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

