---
title: Post-upgrade order migration for the Business Portal
description: Migrate draft proxy order carts to the new sales cart to avoid having your customers lose products they added to their carts on the Business Portal
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/post-upgrade-task-business-portal.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Business Portal, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Post-upgrade order migration for the Business Portal

Migrate draft proxy order carts to the new sales cart to avoid having your customers lose products they added to their carts on the Business Portal

## Before you begin

Ensure that the Sales Cart application has been installed. For more information, see [Install Sales Cart](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/install-sales-cart-plugin.md).

Role required: admin

## About this task

**Note:** If you have used the Business Portal and are upgrading to the Zurich release, you must run the **Migrate proxy orders to sales cart** scheduled job after installing the Sales Cart application. This job migrates the draft proxy order carts to the new sales cart and prevents your customers from losing products added to their carts on the Business Portal.

The **Migrate proxy orders to sales cart** scheduled job performs the following actions:

-   Migrates items from customers' existing cart to the new sales cart
-   Creates cart-related records in the Sales Cart tables
-   Updates the value of the **sn\_sales\_cart.show\_cart\_migration\_msg** property to false

Until you run the this job, the following message is displayed to your customers on the Business Portal:

```
A system update cleared your cart. Please contact your administrator for help.
```

## Procedure

1.  Select **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  On the Scheduled Jobs page, enter `Migrate proxy orders to sales cart` in the search field.

3.  Select the job.

4.  On the Scheduled Script Execution page, select **Execute Now**.


**Related topics**  


[Customer self-service for Sales Customer Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/som-self-service-business-portal.md)

[Using Business Portal for self-service workflows in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/order-mgt-business-portal.md)

