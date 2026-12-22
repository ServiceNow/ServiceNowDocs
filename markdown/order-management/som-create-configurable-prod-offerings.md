---
title: Create configurable product offerings and associated blueprints
description: Create a configurable product offering and generate an associated blueprint using the CPQ Configurator. The blueprint contains the product structure and holds the offering's attributes, relationships, and configuration rules, such as determination, product action, and hiding rules, and controls how agents and customers configure the offering during runtime.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-configurable-prod-offerings.html
release: brazil
topic_type: task
last_updated: "2026-12-16"
reading_time_minutes: 8
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create configurable product offerings and associated blueprints

Create a configurable product offering and generate an associated blueprint using the CPQ Configurator. The blueprint contains the product structure and holds the offering's attributes, relationships, and configuration rules, such as determination, product action, and hiding rules, and controls how agents and customers configure the offering during runtime.

## Before you begin

To view the blueprint in the Configuration Setup tab, your user must be set up as a ServiceNow CPQ user. Otherwise, the following message is displayed on the tab: `OAuth authorization is not supported for this user.` For more information, see [Set up JWT and OAuth authentication for ServiceNow Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-exp-jwt-oauth-connection.md).

Set up the connection between your instance and ServiceNow CPQ. The CPQ - Sync connection and credential alias must have your ServiceNow CPQ tenant URL and API key. For instructions, see [Connect your instance with ServiceNow CPQ instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/connect-sn-instance-logik.md).

Role required: sn\_prd\_pm.product\_catalog\_admin

## About this task

A configurable product offering, also called a complex product offering, has multiple characteristics and one or more product relationships. The process of creating a configurable product offering involves defining the product in Product Catalog Management, then generating the blueprint. The blueprint is used in the CPQ Configurator to manage the product configuration experience for agents and customers.

This procedure applies when the **sn\_prd\_pm.enable\_advanced\_configuration** system property is set to `true`. For more information, see [Enable the ServiceNow CPQ Configurator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-advanced-configurator.md). If the property is set to `false`, create the offering as described in [Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md) and select the **Configurable** option. Agents then configure the offering with the product configurator.

## Procedure

1.  Create the configurable product offering.

    1.  In the CRM Workspace, select the **List** \[Omitted image "list-outline-24.svg"\] Alt text: view.

    2.  Create an offering or copy an existing offering to make a new offering.

        -   To create an offering, navigate to **Offerings** &gt; **Product Offerings** and select **New**.
        -   To copy an offering, navigate to **Offerings** &gt; **Product Offerings**, select the offering to be copied, and select **Copy**.
    3.  In the Details tab, fill in the fields to create a configurable product or modify the copy to create a product.

        **Note:** For details on creating a product offering, see [Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md). To identify the offering as a configurable product, select the **Configurable** option in the form, even if there are no characteristics or relationships defined.

        The blueprint ID is created from the Code value, in lowercase followed by `_bundle`. After the first synchronization, the Code field is read-only.

    4.  Select **Save**.

        The **Create configuration** button is displayed. In the Record Information pane, the Configuration Status field shows None. Saving the offering doesn't start the synchronization.

2.  Start the synchronization process by selecting **Create configuration**.

    The synchronization process begins, and the Configuration Status changes to Creating. The message `Creating configuration. This may take a while. It is safe to leave this screen.` is displayed. When the synchronization completes, the Configuration Status field changes to Created.

    **Note:** If the synchronization fails, the Configuration Status field shows Error. Use the Configuration Errors tab to view the errors in the synchronization process. The offering returns to In Draft state.

    If a synchronization fails and the Configuration Status field shows Error, select **Update configuration** to run the synchronization again. You can't change the offering while a synchronization is running.

    The synchronization process creates the blueprint for the offering. If you previously defined attributes, product relationships and groups, and configuration rules, such as determination, product action, and hiding rules, for the offering, that information is included in the blueprint. The product blueprint has the following features.

    |Blueprint feature|Description|
    |-----------------|-----------|
    |Associated Fields|Attributes and attribute types, grouped as Standard, Sets, Product Pickers, and System.|
    |Related Rules|Rules that control the configuration, such as determination, product action, hiding, and clear-on-hide rules. Each rule is listed as Active or Inactive.|
    |Layouts|Arrangement of the elements displayed in the configurator interface. A default layout is applied during synchronization, but you can change the layout.|
    |Configurable Products|Product offering records that use this blueprint.|
    |Enrichments|Scripts that run at configuration events, such as On Configure/Reconfigure, On BOM Response, and Picklist Extension Pricing, for example to retrieve pricing or product data.|
    |Field Mapping|Mapping of line item characteristics and variables to blueprint fields, by source, BOM item unique identifier, and mapping path.|

    For more information on blueprints and how you can use them, see [Set up blueprints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/blueprints_101.md).

    **Note:** If you defined rules and attributes in Product Catalog Management, those rules and attributes must be updated in Product Catalog Management and not in the blueprint. However, you can add new rules and fields using the blueprint. Fields synced from the offering show a link icon. Fields that you create directly in the blueprint are kept when you update the configuration.

3.  Preview the offering in the configurator preview by selecting **Preview**.

4.  If you change the offering after the configuration is created, whether the offering is In Draft or published, select **Update configuration** to send the changes to the blueprint.

    Changes that you make to the offering in Product Catalog Management, such as adding characteristics, don't change the Configuration Status field, and nothing marks the blueprint as out of date. The blueprint keeps the earlier offering data until you select **Update configuration**.

    While the update runs, the message `Updating configuration. This may take a while. It is safe to leave this screen.` is displayed, and the Configuration Status field shows Creating until it changes back to Created. Each offering characteristic becomes a Standard picklist field in the blueprint, with only the options that you added to the offering.

5.  When you're ready to publish the offering, select Publish.

    Before you publish, assign the offering to a published leaf category and add its characteristics, relationships, and other details. After the offering is published, you can change it only through minor updates or by creating a new version.

    Another synchronization occurs, and the product offering is published to the product catalog. The Configuration Status field shows Creating until the synchronization completes and the status changes to Created.

    **Note:** When extended life cycle states are enabled and the CPQ Integration plugin is installed, the synchronization also runs when an offering moves from Draft to In Test. This means the blueprint is updated at the In Test transition, not only at publication. For more information, see [Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md).

    The blueprint gets deployed in ServiceNow CPQ. Notifications display when the deployment starts and when it successfully completes.

    If the blueprint shows Not deployed, the configurable product wasn't associated with the blueprint during the last sync. Check the Configuration Errors tab, fix the offering, and select **Update configuration**.


## Result

The blueprint is available for use in the CPQ Configurator. To see the blueprints, [Viewing blueprint deployments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/deployments_page.md)

## What to do next

To change the offering after it's published, change it in Product Catalog Management as a minor update, and then select **Update configuration**. For more information, see [Minor changes to published product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/minor-updates-published-offerings-specs.md). If you create a new version instead, the new version is a draft whose Configuration Status is reset, so select **Create configuration** on the new version.

**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

