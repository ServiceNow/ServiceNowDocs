---
title: Set up ServiceNow CPQ for Salesforce RLM
description: Install and configure the Salesforce Revenue Lifecycle Management package for ServiceNow CPQ \(v0.3 or later\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/setup\_logik\_io\_configuration\_for\_salesforce\_rlm.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 13
breadcrumb: [ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up ServiceNow CPQ for Salesforce RLM

Install and configure the Salesforce Revenue Lifecycle Management package for ServiceNow CPQ \(v0.3 or later\).

## Before you begin

Your Salesforce environment must meet these requirements:

-   Revenue Lifecycle Management \(RLM\) licenses are provisioned.
-   The setup steps described in [Salesforce RLM documentation](https://help.salesforce.com/s/articleView?id=sf.revenue_lifecycle_management_get_started.htm&type=5) are complete:
    -   Enable RLM features in your Salesforce org.
    -   [Enable Product Configurator](https://help.salesforce.com/s/articleView?id=ind.product_configurator_enable_product_configurator.htm&type=5).
    -   Set up user permission set licenses and permission set groups for the admin user.

Salesforce states that its RLM and CPQ apps are incompatible. Before you start:

-   Uninstall the CPQ app, if it's installed.
-   Uninstall any Salesforce CPQ for ServiceNow CPQ package that's installed in the Salesforce environment.
-   If the ServiceNow CPQ environment previously had a Salesforce Subscription Management for ServiceNow CPQ package installed, uninstall it. Some Subscription Management package elements conflict with the elements that the Salesforce Revenue Lifecycle Management for ServiceNow CPQ package installs.

The ServiceNow CPQ base package, Salesforce for CPQ Base package v2.2 or later, is installed.

Role required: None

## About this task

This procedure doesn't cover NGP setup. NGP setup will be added in a later version.

Because the current package is unmanaged, you must uninstall v0.3 before you install future releases of this package.

## Procedure

1.  Set up a configurable product bundle in Salesforce Product Catalog Management \(PCM\).

    1.  Navigate to **App Launcher** &gt; **Price Books** and activate **Standard Price Book**.

    2.  Navigate to **App Launcher** &gt; **Product Selling Models** and create a Product Selling Model \(PSM\) with these values.

        -   **PSM Name**: One Time
        -   **Selling Model Type**: One Time
        -   **Status**: Active

            \[Omitted image "cpq-product-selling-model-details.png"\] Alt text: Product selling model screen

    3.  Navigate to **Setup** &gt; **Object Manager** &gt; **Price Book Entry** &gt; **Page Layouts** &gt; **Price Book Entry Layout** and add the **Product Selling Model** field to the layout.

    4.  Navigate to **Setup** &gt; **Object Manager** &gt; **Product** &gt; **Page Layouts** &gt; **Product Layout** and add these fields to the layout.

        -   **Configure During Sale**: Makes the product configurable or not.
        -   **Based On**: Associates a product to a class.
        -   **Display URL**: Used for product images.
        -   **Product Type**
        -   **Tax Policy**
    5.  Add these related lists to the Product Layout.

        -   Product Selling Model Options
        -   Overridden Inherited Attributes
        -   Child Components
        -   Inherited Attributes
        -   Product Component Group
    6.  Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Product Classification** and create a Product Classification with these values.

        -   **Name**: Server Racks
        -   **Code**: RACK
        -   **Status**: Active
    7.  Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Products** and create a product with these values.

        -   **Product Name**: Product Warranty - 1 Year
        -   **Active**: true
        -   **Product Code**: WARRANTY
        -   **Configure During Sale**: Not Allowed
        -   **Product Type**: None
        -   **Description**: Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt.
    8.  In the related list of the Product Warranty - 1 Year product, add a Product Selling Model Option named One Time.

    9.  In the **Price Books** related list, select **Add Price Book Entry** and use these options.

        -   **Product Selling Model**: One time
        -   **List Price**: 2000
        -   **Active**: True
        -   **Price Book**: Standard Price Book
    10. Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Products** and create another product with these values.

        -   **Name**: Server Rack
        -   **Active**: True
        -   **Product Code**: RACK
        -   **Configure During Sale**: Allowed
        -   **Based On**: Server Racks
        -   **Product Type**: Bundle
        -   **Display URL**: https://someimage.jpg
        -   **Product Description**: Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt.
    11. In the related list of the Server Rack product, add a Product Selling Model Option named One Time.

    12. In the **Price Books** related list, select **Add Price Book Entry** and use these options.

        -   **Product Selling Model**: One time
        -   **List Price**: 150000
        -   **Active**: True
        -   **Price Book**: Standard Price Book
    13. In the related list of the Server Rack product, create a Product Component Group with these options.

        -   **Product Component Group Name**: Warranties
        -   **Code**: WARRANTY
        -   **Sequence**: 0
        -   **Min Bundle Components**: 0
        -   **Max Bundle Components**: 2
        -   **Description**: Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt.
    14. In the **Child Components** related list of the Server Rack product, select **Add** and add Product Warranty - 1 Year as a child component with these options.

        -   **Sequence**: 0
        -   **Quantity**: 1
        -   **Group**: Warranties
        -   **Allow quantity changes**: true
        -   **Price includes component**: false
        -   **Include component by default**: true
        -   **Min Quantity**: 1
        -   **Max Quantity**: 3
        -   **Product Relationship Type**: Bundle to Bundle Component Relationship
        -   For the **Product Relationship Type** field, search for the value and type it. The drop-down list doesn't fill in automatically.
        -   After you manually open the Bundle to Bundle Component Relationship record from **App Launcher** &gt; **Product Relationship Types**, the record appears in this menu: **App Launcher** &gt; **Product Relationship Types** &gt; **Bundle to Bundle Component Relationship**.
    15. Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Attribute Categories** and create an Attribute Category with these options.

        -   **Name**: Server Rack Specifications
        -   **Code**: SPEC
        -   **Description**: Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
    16. Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Attributes** and create an Attribute Definition with these options.

        -   **Name**: Load Capacity
        -   **Label**: Load Capacity
        -   **API Name**: LoadCapacity
        -   **Data Type**: Number
        -   **Default Value**: 1500
        -   **Active**: true
        -   **Code**: CAP
        -   **Description**: Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam.
    17. Return to the Server Rack Specifications attribute category, and in the **Attributes** related list, select **Assign** and add the Load Capacity attribute.

    18. Navigate to **App Launcher** &gt; **Product Catalog Management** &gt; **Product Classifications** &gt; **Server Racks** &gt; **Attributes**, select **Assign** &gt; **Assign individual attributes**, and add the Load Capacity attribute.

        \[Omitted image "cpq-logik-config-for-sf-rlm-38.png"\] Alt text: Load capacity screen

        \[Omitted image "cpq-logik-config-for-sf-rlm-39.png"\] Alt text: Service rack specification

        \[Omitted image "cpq-logik-config-for-sf-rlm-40.png"\] Alt text: Server racks

        \[Omitted image "cpq-logik-config-for-sf-rlm-41.png"\] Alt text: Price book entry

    If the Bundle to Bundle Component Relationship record doesn't appear in the **Product Relationship Type** field, create it manually. Navigate to **App Launcher** &gt; **Product Relationship Types** &gt; **New** and set these options:

    -   **Product Relationship Type Name**: Bundle to Bundle Component Relationship
    -   **Associated Product Role Category**: Bundle Component
    -   **Main Product Role Category**: Bundle Parent
2.  Add the Transaction Line Editor component to the quote page layout in Salesforce.

    The Transaction Line Editor is a Lightning Web Component that you use to configure or reconfigure Quote Line Items and view them in their bundled, hierarchical view.

    1.  Navigate to **App Launcher** &gt; **Sales** &gt; **Quotes** and open a quote.

    2.  Select the gear icon in the upper-right corner of the page, and then select **Edit Page**.

        \[Omitted image "cpq-edit-page.png"\] Alt text: Salesforce Transaction Line Editor Setup

    3.  From the left menu, drag the Transaction Line Editor component onto the layout.

        \[Omitted image "cpq-transaction-line-editor.png"\] Alt text: Transaction components

    4.  Select **Save**, and then select **Activate**.

3.  Set up product configuration flows in Salesforce.

    Instead of assigning a configurator at the org level, you use the Product Configuration Flow object to set which configurator launches for each product.

    1.  Search for and open the Product Configuration Flow sObject.

    2.  Create a Config Flow record and set the **Flow Identifier** field to RLMConfiguratorScreen.

        If you use only one configurator, also make this flow the default.

    3.  If you use multiple configuration flows, assign each flow to individual products or product classifications through the related records.

    \[Omitted image "cpq-product-configuration-flows.png"\] Alt text: SMC configuration

4.  Set up Product Discovery in Salesforce.

    Configure from quote: With Product Discovery, you can configure products before you add them as a quote line.

    1.  Navigate to **App Launcher** &gt; **Sales** &gt; **Quotes** and open a quote.

    2.  Select the gear icon in the upper-right corner of the page, and then select **Edit Object**.

    3.  Go to **Page Layouts**, add the **Browse Catalog** action to each layout that you use, and save.

        \[Omitted image "cpq-edit-object.png"\] Alt text: Setup menu

    Configure from account isn't currently supported. In the future, you will be able to configure without reference to a quote. For instance, you could use this to launch product discovery from the account page.

    1.  From a Catalog page, open the admin gear menu and select **Edit Page**.

    2.  Under **Components**, search for the Product List Page Component and add it to the page.

        \[Omitted image "cpq-logik-config-for-sf-rlm-46.png"\] Alt text: Product list components

    3.  Select **Save**.

        If needed, activate the page and assign it as the default.

5.  Set up a webhook in ServiceNow CPQ.

    1.  If webhooks aren't enabled in your ServiceNow CPQ environment, create a Support case to request that webhooks be turned on in the environment.

        To create a support case, use the [ServiceNow Support portal](https://support.servicenow.com). For step-by-step instructions, see [Create a case on Now Support for CPQ Customers](https://support.servicenow.com/kb?sys_kb_id=d67d3e71475d7a90f64de825126d4326&id=kb_article_view).

    2.  After webhooks are enabled, navigate to **ServiceNow CPQ Admin Home** &gt; **Utilities** &gt; **Webhooks** and create a webhook with these settings.

        -   **Integration Type**: Salesforce
        -   **Async**: false
        -   **Content**: Either All or BOM and System Fields
        -   **BOM Types**: sales \(you can add others, but sales is required\)
        \[Omitted image "cpq-webhook-setup.png"\] Alt text: Webhook screen

6.  Set up product selling models in a ServiceNow CPQ product action.

    In a product action, you can set pricing fields for Revenue Lifecycle Management, similar to extended info. These fields are available in both simple and advanced product actions.

    Example of simple product action setup:

    \[Omitted image "cpq-product-selling-models-setup.png"\] Alt text: Product selling models setup

    These pricing map \(ProductList.pricing\) fields are available:

    -   productSellingModelId
    -   startDate
    -   endDate
    If you've created Product Selling Models in Salesforce, you can find the productSellingModelId in a subpage of **Utilities**, and it's automatically suggested in the simple product action UI.

    Based on this image, an example productSellingModelId is Term\_Defined\_TermDefined\_1\_Months\_2023\_03\_02.

    \[Omitted image "cpq-product-selling-models-setup-example.png"\] Alt text: Product Selling models

7.  Enable Context Service in Salesforce.

    1.  Navigate to **Setup** &gt; **Feature Settings** &gt; **Context Service** &gt; **Context Service Settings** and set **Context Definitions** to On.

    2.  Refresh the page.

        Context Service is enabled by an asynchronous process, so the next step can take a few seconds to become available.

    3.  Navigate to **Setup** &gt; **Feature Settings** &gt; **Context Service** &gt; **Context Definitions** and confirm that under **Standard Definitions**, the Sales Transaction Context is present and Active.

    4.  Open the drop-down menu for SalesTransactionContext\_\_stdctx and select **Extend**.

    5.  Populate the new Context Definition and select **Save**.

    6.  On the **Custom Definitions** tab, open the drop-down menu for the new Context Definition and select **Activate**.

    \[Omitted image "cpq-enable-context-service.png"\] Alt text: Context definitions

    If you don't see the next step after you refresh the page, wait 10 seconds and try again. If you still don't see it, wait 20 seconds and try again.

8.  Enable the Business Rules Engine \(BRE\) for qualification in Salesforce.

    1.  Navigate to **Setup** &gt; **Feature Settings** &gt; **Business Rules Engine** &gt; **Business Rules Engine Settings** and turn on the **Industries Cloud Common Decision Tables Access** switch.

    2.  Navigate to **Setup** &gt; **Context Service** &gt; **Context Definition** and create a custom context definition named BrowseContextdefinition.

        The name must match exactly. Don't set any other fields.

    3.  Select **Next**.

    4.  Add these context nodes.

        -   **Name**: PriceBook
        -   **Name**: Account
        -   **Name**: Catalog
    5.  Under Catalog, add a child node named Category.

    6.  Under Category, add child nodes named CategoryProduct and PricingProduct.

    7.  Under CategoryProduct, add a child node named Message, and select **Next**.

    8.  Under PriceBook, select **Add Attributes** and add the PricebookId attribute.

        -   **AttributeName**: PricebookId
        -   **Type**: INPUT
        -   **Data Type**: STRING
    9.  Under Account, select **Add Attributes** and add attributes with these AttributeNames, a type of INPUT, and a data type of STRING.

        -   Id
        -   contactId
        -   AccountCity\_\_c
        -   SLA\_\_c
        -   CurrencyIsoCode
        -   Region\_\_c
    10. Under Catalog, select **Add Attributes** and add attributes with these AttributeNames, a type of INPUT, and a data type of STRING.

        -   Id
        -   CurrentDate
    11. Under Category, select **Add Attributes** and add these attributes with a data type of STRING and the type as specified.

        -   CategoryId \(Type: INPUT\)
        -   IsCategoryQualified \(Type: OUTPUT\)
        -   CategoryDisqualifiedReason \(Type: OUTPUT\)
    12. Under CategoryProduct, select **Add Attributes** and add attributes with these AttributeNames, a type of INPUT, and a data type of STRING, unless otherwise specified.

        -   Id
        -   ProductId
        -   RootProductId
        -   ParentProductId
        -   CategoryId
        -   CatalogId
        -   Name
        -   Code
        -   MaxQuantity \(Data Type: NUMBER\)
        -   MinQuantity \(Data Type: NUMBER\)
        -   Quantity \(Data Type: NUMBER\)
        -   IsQualified \(Type: OUTPUT; Data Type: NUMBER\)
        -   Reason \(Type: Output: Data Type: STRING\)
    13. Under Message, select **Add Attributes** and add these attributes with a type of OUTPUT and a data type of STRING.

        -   Name
        -   Value
    14. Under PricingProduct, select **Add Attributes** and add these attributes.

        -   PricingId
            -   Type: INPUT
            -   Data Type: STRING
        -   PricingProductId
            -   Type: INPUT
            -   Data Type: STRING
        -   ProductSellingModelId
            -   Type: INPUT
            -   Data Type: STRING
        -   ProductQuantity
            -   Type: INPUT
            -   Data Type: NUMBER
        -   UnitPrice
            -   Type: OUTPUT
            -   Data Type: CURRENCY
        -   NetUnitPrice
            -   Type: OUTPUT
            -   Data Type: CURRENCY
        -   PriceWaterFall
            -   Type: OUTPUT
            -   Data Type: STRING
        -   PricingErrorMessage
            -   Type: OUTPUT
            -   Data Type: STRING
    15. Select **Next**.

    16. For each of these nodes, add a node tag that exactly matches the name of the node.

        -   PriceBook
        -   Account
        -   Catalog
        -   Category
        -   CategoryProduct
        -   PricingProduct
    17. For each of these attributes, add the specified attribute tag.

        -   For PriceBook: PriceBookId: PriceBookId
        -   For Account:
            -   AccountCity\_c: AccountCity
            -   SLA\_c: SLA
            -   CurrencyIsoCode: CurrencyCode
        -   For Catalog: CurrentDate: CurrentDate
        -   For Category, give each attribute a tag that exactly matches the name:
            -   CategoryId
            -   IsCategoryQualified
            -   CategoryDisqualifiedReason
        -   For CategoryProduct, give each attribute a tag that exactly matches the name:
            -   ProductId
            -   RootProductId
            -   ParentProductId
            -   IsQualified
            -   Reason
        -   For PricingProduct, give each attribute a tag that exactly matches the name:

            -   PricingProductId
            -   ProductSellingModeId
            -   ProductQuantity
            -   PricingId
            -   UnitPrice
            -   NetUnitPrice
            -   PricingErrorMessage
            For PriceWaterFall, assign a tag of price\_water\_fall.

    18. Select **Save**.

    19. Open the BrowseContextDefinition context definition, and select **Map Data** &gt; **Add Mapping**.

        -   **Mapping Name**: BrowseOperation
        -   **Description**: Browse Operation
        -   **Mapping Type** \(select both\):
            -   Automatic Input Schema Mapping
            -   Automatic sObject Mapping
        -   **Mark as Default**: TRUE
    20. Navigate to **Setup** &gt; **Context Service** &gt; **Context Definitions**, and in the BrowseContextDefinition menu, select **Activate**.

    21. Navigate to **App Launcher** &gt; **Business Rules Engine** &gt; **Lookup Tables**, select **New**, and then select **Decision Table**.

        -   **Name**: ProductQualificationDT
        -   **Description**: Qualification Rules decision table
        -   **API Name**: ProductQualificationDT
        -   **Source Object**: Product Qualification
        -   **Filter Result By**: Any Value
        -   **Usage Type**: Product Qualification
        On the next screen, you set up the simplest qualification rule, with only a single input and output: given a product ID, the rule tells you whether the product is qualified.

    22. Next to ProductId, change **Don't Use** to **Optional input**.

    23. Next to IsQualified, change **Don't Use** to **Output**.

    24. Select **Next**, and then select **Save**.

    25. Select **Activate** in the upper-right corner to activate the decision table.

    26. Navigate to **App Launcher** &gt; **Business Rules Engine** &gt; **Expression Sets** and select **New** to create an expression set.

        -   **Name**: QualificationProcedure
        -   **Usage Type**: Product Qualification
        -   **Context Definition**: BrowseContextdefinition
    27. In the new expression set record, in the **Expression Set Versions** table, select the first row to launch the Expression Set Builder.

    28. In the Expression Set Builder, select the plus \(+\) button in the middle of the screen, and then select **Evaluate Qualification**.

        -   **Lookup Table Details**: ProductQualificationDT
        -   **ProductId**: ProductId
        -   **IsQualified**: IsQualified
        -   **Reason**: Reason
    29. In the Expression Set Builder sidebar, select the cog icon and set **Rank** to 1.

    30. On the **Element Details** tab, select **Include in Output**.

    31. Select **Save As**, wait for the full-page refresh, and then select **Activate**.

        At this point, your BRE qualification rules should be set up correctly. To finish, simulate the configuration to verify that it works correctly.

    32. In the Expression Set Editor, select **Simulate**.

    33. Select **Advanced** for the input and populate the **ProductId** field with your Cisco Server Rack NX44 product ID.

        Leave the **IsQualified** and **Reason** fields as empty strings.

    34. Select **Simulate**.

    35. Inspect the Output JSON to see whether your product is returned.

        IsQualified is null and Reason is an empty string.

9.  Update the pricing procedure in Salesforce.

    1.  From the App Launcher, search for and open Pricing Procedures, open the Revenue Management Default Pricing Procedure, open its active Pricing Procedure, and deactivate it.

    2.  Return to the Revenue Management Default Pricing Procedure and edit it.

    3.  Change the **Context Definition** field to the custom definition that you extended from SalesTransactionContext\_\_stdctx, and select **Save**.

    4.  Reactivate the Pricing Procedure Version.


If you loaded the ServiceNow CPQ blueprint into the RLM org but no products appear in the product catalog during quoting, check the Product Discovery settings. See the [Salesforce: Enable Context Service](https://docs.google.com/document/d/10MqNVlW4X5ikoLvYTH3NeBhQO7mDq6rUUt3bsP428Ig/edit#heading%3Dh.t6hdyrii25c4) section and beyond. To fix it:

-   Navigate to **Setup** &gt; **Feature Settings** &gt; **Decision Tables**, open both the ProductQualification and Price Book Entries tables, and run the **Refresh** action on each.
-   If the refresh doesn't solve the problem, see this Salesforce documentation:
    -   [RLM Product](https://help.salesforce.com/s/articleView?id=sf.qocal_product_discovery_setup.htm&type=5)
    -   [Discovery Setup](https://help.salesforce.com/s/articleView?id=sf.qocal_product_discovery_setup.htm&type=5)

If you get the error `System.IllegalArgumentException: Looks like you don't have access to the place quote service. Salesforce Customer Support can help with that` in RLM at runtime, a permission set is missing. Make sure that these three RLM permission sets are assigned to the integration user that facilitates the ServiceNow CPQ integration:

-   Product Catalog Management Designer
-   ProductAndPriceConfiguration API
-   Product Catalog Management Viewer

