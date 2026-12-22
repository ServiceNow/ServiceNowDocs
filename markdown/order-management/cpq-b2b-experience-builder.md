---
title: Add Configurator to the products page
description: Make the ServiceNow CPQ fields on Cart Item and Product2 visible to shopper profiles so that users can configure products in Commerce.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-b2b-experience-builder.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ integration with Salesforce B2B Commerce, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add Configurator to the products page

Make the ServiceNow CPQ fields on Cart Item and Product2 visible to shopper profiles so that users can configure products in Commerce.

## Before you begin

The B2B integration components must be installed to Salesforce. For instructions, see [Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md).

Commerce must be enabled in Salesforce.

Role required:

## About this task

The B2B integration reads and writes to Cart Item and Product2 fields. Shopper profiles that configure products in Commerce need Visible access to these fields.

## Procedure

1.  From Setup Home, go to the **Object Manager** tab, or go to **Objects and Fields** &gt; **Object Manager**.

2.  In Object Manager, search for and open Cart Item \(CartItem\).

    \[Omitted image "cpq-integration-SFB2B-cart-item.png"\] Alt text: Object Manager showing the Cart Item object selected

3.  Go to **Fields &amp; Relationships**, and then open the Configuration Id \(ConfigurationId\_\_c\) field.

4.  Select **Set Field-Level Security**.

    \[Omitted image "cpq-integration-SFB2B-set-field-level-security.png"\] Alt text: Field detail page for the Configuration Id field showing the Set Field-Level Security button

5.  Select **Visible**, clear **Read-Only** for the profiles that configure products in Commerce, and then select **Save**.

    \[Omitted image "cpq-integration-SFB2B-field-level-security-options.png"\] Alt text: Field-Level Security settings page showing Visible and Read-Only options for shopper profiles

6.  In Object Manager, search for and open Product \(Product2\).

7.  Go to **Fields &amp; Relationships**, and then open the ServiceNow CPQ Enabled \(LGK\_\_IsConfigurable\_\_c\) field.

8.  Select **Set Field-Level Security**, then select **Visible** for any shopper profiles.

    The **Read-Only** check box can be either selected or cleared.

9.  Select **Save**.

10. If you use the Add to Cart API, set Visible field-level security for shopper profiles on the Configuration Line Item object.

    In Object Manager, search for and open Configuration Line Item \(LGK ConfigurationLineItem c\). Verify shopper profiles have field-level security set to Visible for the following fields:

    -   Quantity
    -   ProductId
    -   Price
    -   ConfigurationId
    -   Type
11. If you use the Add to Cart API, set the following Cart Item fields to Visible, and verify Read-Only is not selected.

    -   ConfigurationId \(this should already be done for the UI integration\)
    -   Quantity
    -   ProductId
    -   Price
    -   Type

## Result

The shopper profiles that configure products in Commerce can see the B2B integration fields.

**Parent Topic:**[ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md)

**Related topics**  


[Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md)

[Add to Cart API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-add-to-cart-api.md)

[Obtain and apply the runtime token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-runtime-token.md)

[Add the configurator to a product detail page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-experience-builder.md)

