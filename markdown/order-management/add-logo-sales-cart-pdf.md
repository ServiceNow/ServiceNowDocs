---
title: Add a logo to the sales cart PDF
description: Customize and embed your company logo in sales cart summary PDFs to ensure consistent branding and alignment with corporate identity standards.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/add-logo-sales-cart-pdf.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configuring Sales Cart for Business Portal, Business Portal, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a logo to the sales cart PDF

Customize and embed your company logo in sales cart summary PDFs to ensure consistent branding and alignment with corporate identity standards.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Tables**.

2.  In the **Name** search field, enter `db_image` table and select the Images table.

3.  On the Tables details page, select **Show List** from the Related Links section.

4.  In the **Name** search field, enter `sn_sales_cart.sales_cart_download_logo.png` and select the record.

5.  If a message appears about the application scope, select **here** to be able to edit the record.

6.  Update the logo by selecting **Update** next to the Image field.

    1.  Select **Update** next to the **Image** field.

    2.  Select the **Choose File** button and select the image file on your computer that you want to use.

    3.  Select **OK**.

7.  On the Images page, verify that your logo file uploaded successfully.

    **Note:** You might have to change the application scope again.

8.  Select **Update**.


**Related topics**  


[Customer self-service for Sales Customer Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/som-self-service-business-portal.md)

[Using Business Portal for self-service workflows in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/order-mgt-business-portal.md)

