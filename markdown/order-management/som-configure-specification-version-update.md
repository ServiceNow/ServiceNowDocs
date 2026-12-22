---
title: Configure update specification versions
description: Configure specification version updates so that product specification versions can be updated to reflect changes and updates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/som-configure-specification-version-update.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Updating specification versions, Specifications and product offerings, Configuring product offerings and catalogs, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure update specification versions

Configure specification version updates so that product specification versions can be updated to reflect changes and updates.

## Before you begin

Role required: system\_catalog\_admin

## About this task

To configure the product specification version change, modify the check-for-an-incoming-specification ID and the product inventory specification ID.

## Procedure

1.  Navigate to **All** and enter `sys_properties.list` in the search area to open the **System Properties** list.

2.  In the **System Properties** list, search for `sn_ind_tmt_orm.allowSpecVersionUpdateInChangeOrder` then select to open the system property.

    If the system property record is in an uneditable state, select the message to make the record editable.

3.  In the **Value** field, set the value to `true`.

4.  Select **Update**.

    The specification version update is activated.


**Parent Topic:**[Updating specification versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/som-specification-version-update.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/using-product-catalog.md)

[Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/product-catalog-managment.md)

