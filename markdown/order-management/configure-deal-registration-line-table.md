---
title: Configure Deal Registration Line table
description: Configure the Deal registration line \(sn\_prm\_dr\_deal\_registration\_line\) table to manage product level details for a single deal registration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-deal-registration-line-table.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure Deal Registration table, Configure Deal Registration, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Deal Registration Line table

Configure the Deal registration line \(sn\_prm\_dr\_deal\_registration\_line\) table to manage product level details for a single deal registration.

## Before you begin

Role required: sn\_prm\_dr.deal\_reg\_ui

## About this task

The deal registration line table contains line items linked to a deal registration, each referencing a specific product offering.

## Procedure

1.  Navigate to **All** &gt; **Deal Registration** &gt; **All**.

2.  Select **New** to create a deal registration.

    To learn how to create a deal registration, see [Configure Deal Registration table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-table.md).

3.  Select **Deal Registration Lines** from the related list to create a deal registration line item.

4.  Select **New**.

    **Note:** You can create a deal registration line item only if the deal is in the **Draft**, **Submitted**, or **Under Review** states.

5.  On the form, fill in the fields.

6.  Verify the auto-generated value in the **Number** field.

7.  In the **Deal registration** field, select the deal registration record to link this line item to.

8.  In the **Product offering** field, select the product offering to associate with this line item.

9.  Select **Submit**.


**Parent Topic:**[Configure Deal Registration table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-table.md)

**Related topics**  


[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

