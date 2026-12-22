---
title: Configure Deal Registration Type table
description: Configure the deal registration type \(sn\_prm\_dr\_deal\_registration\_type\) table to specify the role or involvement of a channel partner in a deal registration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-deal-registration-type-table.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure Deal Registration, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Deal Registration Type table

Configure the deal registration type \(sn\_prm\_dr\_deal\_registration\_type\) table to specify the role or involvement of a channel partner in a deal registration.

## Before you begin

Role required: sn\_prm\_dr.deal\_reg\_admin

## About this task

Configure the deal registration type table to define how a channel partner can be associated with a deal registration or can contribute to the deal registration.

## Procedure

1.  Navigate to **All** &gt; **Deal registration** &gt; **Administration** &gt; **Deal Registration Types**.

2.  Select **New** to create a deal registration type.

3.  On the form, fill in the fields.

4.  Verify the auto-generated name of the deal registration type in the **Name** field.

    Type: Translated text.

5.  In the **Description** field, enter a description of the deal registration type.

    Type: Translated text.

6.  Select or clear the **Active** check box to set whether this deal registration type is active.

    Type: Boolean.

7.  In the **Details URL** field, enter the URL to the details page of the deal registration type.

    Type: URL. The details URL page hosts additional details associated with the deal registration type.

8.  In the **Domain** field, select the domain to which the deal registration type belongs.

    Type: Domain ID.

9.  Select or clear the **Applicable to all programs** check box to determine whether the deal registration type applies to all programs.

    Type: True/False.

10. Select **Submit**.


-   **[Configure Partner Program Deal Type Relationship table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-deal-type-relationship-table.md)**  
Configure the Partner program deal type relationship \(sn\_prm\_dr\_pp\_deal\_type\) table to ensure that the appropriate deal registration types are associated to the accurate partner programs.

**Parent Topic:**[Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)

**Related topics**  


[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

