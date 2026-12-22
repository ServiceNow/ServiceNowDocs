---
title: Enable nested bundling in Salesforce CPQ
description: Enable nested bundling so that ServiceNow CPQ can send a nested bundle structure to Salesforce CPQ. This displays the bill of materials \(BOM\) hierarchy in the Quote Line Editor \(QLE\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-nested-bundling-in-salesforce-cpq.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable nested bundling in Salesforce CPQ

Enable nested bundling so that ServiceNow CPQ can send a nested bundle structure to Salesforce CPQ. This displays the bill of materials \(BOM\) hierarchy in the Quote Line Editor \(QLE\).

## Before you begin

The Salesforce CPQ package must be version 242 \(Spring 2023\) or later.

Each product that has child products in the BOM hierarchy must have a pricebook entry in the pricebook used for the quote. This applies only when the product is created as a quote line.

Role required:

## About this task

In ServiceNow CPQ, the BOM hierarchy is defined through the **parentProduct** and **uniqueIdentifier** fields on items in the bill of materials. This hierarchy is reflected in the Salesforce CPQ QLE.

Nested bundles from external configurators are limited to four levels, including the topmost parent. This means that you can nest products up to three levels deep inside a ServiceNow CPQ configuration.

Start in a development or test environment and validate that nested bundling works as expected before enabling it in production.

## Procedure

1.  In Salesforce, navigate to **Setup** &gt; **Installed Packages** &gt; **Salesforce CPQ**, and then select **Configure**.

    \[Omitted image "cpq-layout-number-field-props-sf-settings.png"\] Alt text: Setup in Salesforce

2.  On the **Additional Settings** tab, select the **Nested Bundles for External Configurator** check box.

3.  Select **Save**.

4.  In Salesforce, mark each product that has child products in the BOM hierarchy as ServiceNow CPQ **Enabled** in its Product2 record.

    This is the same setup that configurable products require to work with ServiceNow CPQ.

5.  Log a support case to enable nested bundling in your ServiceNow CPQ instance.

    Create the support case by using the [ServiceNow Support portal](https://support.servicenow.com). For step-by-step instructions, see [Create a case on Now Support for CPQ Customers \[KB article number\]](https://support.servicenow.com/kb?sys_kb_id=d67d3e71475d7a90f64de825126d4326&id=kb_article_view).


## Result

Nested bundles from ServiceNow CPQ appear in the Salesforce CPQ QLE, which reflects the BOM hierarchy.

The configuration fails with the error `Attempt to de-reference a null object.` This error occurs when you add the same product to two dynamic nested bundles through an external configurator in Salesforce CPQ. For example, Product X is nested inside both the Nested Child 1 dynamic feature and the Nested Child 2 dynamic feature. Both are children of the Parent dynamic feature.



**Related topics**  


[Nested Bundles Demo](https://www.youtube.com/watch?v=3EBOPNW_Gds)

