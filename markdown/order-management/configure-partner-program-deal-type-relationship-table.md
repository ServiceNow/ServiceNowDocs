---
title: Configure Partner Program Deal Type Relationship table
description: Configure the Partner program deal type relationship \(sn\_prm\_dr\_pp\_deal\_type\) table to ensure that the appropriate deal registration types are associated to the accurate partner programs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-partner-program-deal-type-relationship-table.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure Deal Registration Type table, Configure Deal Registration, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Partner Program Deal Type Relationship table

Configure the Partner program deal type relationship \(sn\_prm\_dr\_pp\_deal\_type\) table to ensure that the appropriate deal registration types are associated to the accurate partner programs.

## Before you begin

Role required: sn\_prm\_dr.deal\_reg\_admin

## Procedure

1.  Navigate to **All** &gt; **Deal registration** &gt; **Administration** &gt; **Deal Registration Types**.

2.  Create a deal registration type.

    To learn how to create a deal registration type, see [Configure Deal Registration Type table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-type-table.md).

3.  Select **Program Deal Type Relationships** from the related list.

4.  On the form, fill in the fields.

5.  In the **Partner program** field, select the partner program to associate with the deal type.

    Type: Reference. References the Partner Program \[sn\_prm\_partner\_program\] table.

6.  In the **Deal registration type** field, select the deal registration type to associate with the partner program.

    Type: Reference. References the Deal Registration Type \[sn\_prm\_dr\_deal\_registration\_type\] table.

7.  Select or clear the **Active** check box to set whether the partner program and deal type relationship is active.

    Type: Boolean.

8.  Select **Submit**.


**Parent Topic:**[Configure Deal Registration Type table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration-type-table.md)

**Related topics**  


[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

