---
title: Set Visualforce page access for the configurator
description: Enable the commerceConfigurationWindow Visualforce page on your store so that the configurator can load in Commerce.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-b2b-visualforce-page-access.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ integration with Salesforce B2B Commerce, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set Visualforce page access for the configurator

Enable the `commerceConfigurationWindow` Visualforce page on your store so that the configurator can load in Commerce.

## Before you begin

The B2B integration components must be installed on Salesforce. For instructions, see [Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md).

Role required:

## About this task

Visualforce page access must be set for your store so that the configurator page is available.

## Procedure

1.  From Setup Home, go to **Feature Settings** &gt; **Digital Experiences** &gt; **All Sites**.

2.  For your store, click **Workspaces**.

    \[Omitted image "cpq-integration-SFB2B-VF-page-access-1.png"\] Alt text: Store workspace list showing the Workspaces button

3.  Go to **Administration** &gt; **Pages** &gt; **Go to Salesforce Platform for Application Development**.

    \[Omitted image "cpq-integration-SFB2B-VF-page-access-3.png"\] Alt text: Administration Pages menu with Go to Salesforce Platform option

4.  In the **Site Visualforce Pages** section, click **Edit**.

5.  Move `commerceConfigurationWindow` from **Available** to **Enabled**, and then click **Save**.

    \[Omitted image "cpq-integration-SFB2B-VF-page-access-4.png"\] Alt text: Site Visualforce Pages list with commerceConfigurationWindow in the Enabled column


## Result

The `commerceConfigurationWindow` page is enabled for your store.

## What to do next

Add the configurator to the product detail page in Experience Builder. For instructions, see [Add the configurator to a product detail page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-experience-builder.md).

**Parent Topic:**[ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md)

**Related topics**  


[Add the configurator to a product detail page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-experience-builder.md)

[Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md)

