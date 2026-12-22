---
title: Troubleshooting
description: Steps to take if you encounter problems using ServiceNow CPQ.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/troubleshooting.html
release: brazil
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Troubleshooting

Steps to take if you encounter problems using ServiceNow CPQ.

## Error messages

-   **An error occurred. Please contact your administrator.**

    \[Omitted image "cpq-error-generic.png"\] Alt text: Error message

    This generic error message appears for every error logged when configuring. It often points to an edge case not considered when building the Blueprint. To identify the cause, check the [Logs](https://logikio.atlassian.net/wiki/spaces/CS/pages/2022735879) tab in ServiceNow CPQ Admin. A more detailed response is often present that points your administrator to the location of the error, such as a rule, enrichment, or an external connection.

    \[Omitted image "cpq-logs.png"\] Alt text: Logs

    If you can't find more detail in the Admin log or can't interpret the error message, log a support ticket.

    **Note:** To log a support ticket, use the [ServiceNow Support portal](https://support.servicenow.com). For step-by-step instructions, see [Create a case on Now Support for CPQ Customers](https://support.servicenow.com/kb?sys_kb_id=d67d3e71475d7a90f64de825126d4326&id=kb_article_view).

-   **Cannot get Configurable Product. Product &lt;Salesforce Product2 Id&gt; is not available in cache.**

    The ServiceNow CPQ user you added during environment setup in your Salesforce org might be deactivated. Deactivation can cause issues with the Refresh Token Username and Refresh Token.


## Products tab in Admin

The **Products** tab is not visible in Admin view.

The Products Admin page is only shown when ServiceNow CPQ is set up to support a headless use case. In this scenario, ServiceNow CPQ provides its own primary product data.

In a Salesforce-integrated use case, the ServiceNow CPQ environment is integrated with a Salesforce \(SFDC\) environment. In a headless or eCommerce use case, ServiceNow CPQ is accessed from a resource other than SFDC, such as an eCommerce platform, partner portal, or a non-SFDC CPQ application. In this scenario, the ServiceNow CPQ environment is frequently accessed via APIs only, with the calling resource processing the results and displaying them in its own user interface.

When a ServiceNow CPQ environment is not integrated with Salesforce, this is commonly called a 'headless' or 'eCommerce' use case. The Products Admin page only displays to ServiceNow CPQ administrators when the environment is set up for this headless mode.

By contrast, when the ServiceNow CPQ environment is integrated with SFDC, the SFDC Product2 object is the primary source for parts. ServiceNow CPQ administration intentionally does not show a Products Admin page when integrated with SFDC.

## APIs

-   The Salesforce Authentication call returns `Status: 400 Bad Request`

    Inspect the permissions of this OAuth App, as defined in Salesforce, by navigating to **Setup** &gt; **App Manager**. For your connected app, select **Manage** from the drop-down menu on the right, and then select **Review OAuth Policies**. The **IP Relaxation** setting is set to **Enforce IP restrictions**, change it to **Relax IP restrictions**.

-   When using the the JSON Web Token \(JWT\) to authenticate administration API call, you get a a `302 Found` error with no body.

    Make sure that you add the string `Bearer` before the JWT **access\_token** text in the Authorization value.


## Configuration

For some user profiles, configuring results in a white screen or reconfiguring does not load any of the previously chosen options. To configure or reconfigure properly, users need access to certain objects and fields in Salesforce. These can be assigned using permission sets or by going to **Setup** &gt; **Profiles**, select the profile you want, and then select **Object Settings**.\[Omitted image "cpq-profiles-object-settings.png"\] Alt text: Profiles screen

Users need read/edit access in the Field Permissions section to the following objects:

Configuration Attributes:

-   **Id**
-   **Name**
-   **Target Field**
-   **Product**
-   **Raw Order**
-   **Column Order**
-   **Position**

Product features:

-   **Id**
-   **Name**
-   **Option Selection Method**
-   **Configured SKU**
-   **Number**
-   **Min Options**

For products \(Product2\):

-   **Configuration Type**
-   **Has Configuration Attributes**
-   **Externally Configurable**

For quote lines:

-   **Configuration Id**
-   **BOM Data**
-   **Product**
-   **Incomplete**
-   **Dynamic Option ID**
-   **Quantity**
-   **List Unit Price**
-   **Option Level**

For product options:

-   Read/Edit access in **Object Permissions**
-   **Configuration Id**
-   **BOM Data**

And if using Amendments, users also need the following:

Quote lines:

-   **Committed Configuration Id**
-   **Action context**
-   **Upgraded subscription**
-   **Source**

Subscriptions \(SBQQ\_\_Subscription\_\_c\):

-   **Configuration Id**
-   **BOM Data**

See [Granting user access in ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/granting_user_access_in_logik_io.md).

## Salesforce integration

-   Products in ServiceNow CPQ do not create quote lines in Salesforce CPQ

    When using ServiceNow CPQ with Salesforce CPQ, certain configuration requirements must be met for your products to be added to CPQ as quote lines. Here are the most common causes for products not creating quote lines in CPQ.

    -   The Product Id in ServiceNow CPQ doesn't match the **Product Code** field on the product record in Salesforce.

        This depends on the **Product Id Field** tenant setting in the Admin. You can use Product Code \(Product2.ProductCode\), Partner Id \(Product2.Id\), or External Id \(Product2.ExternalId\).

    -   The product record is not active in Salesforce.
    -   No pricebook entry is assigned to the product record.
    -   The pricebook entry belongs to a different pricebook than the one on the quote. The pricebook entry for the product is inactive.
    If none of these causes apply and no quote line is created, the product sync between ServiceNow CPQ and Salesforce may not have occurred yet. This sync uses the refresh token user and runs via API every 30 minutes for test and demo environments and every 15 minutes for production. To check when this sync last occurred, log in to Salesforce and navigate to **Setup** &gt; **Bulk Data Load Jobs**.

-   
**Parent Topic:**[ServiceNow CPQ reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

