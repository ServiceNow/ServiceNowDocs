---
title: Create a POST integration to write data to Salesforce
description: Create a POST integration that writes ServiceNow Quote Experience header and line data back to the matching Salesforce transaction records by using the Composite Graph API.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-post-integration.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 4
breadcrumb: [ServiceNow Quote Experience Integration - POST, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a POST integration to write data to Salesforce

Create a POST integration that writes ServiceNow Quote Experience header and line data back to the matching Salesforce transaction records by using the Composite Graph API.

## Before you begin

ServiceNow CPQ must be integrated with a corresponding Salesforce environment. For instructions, see [Install the Salesforce Transaction Manager Integration Package extension](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/installing-the-salesforce-transaction-manager-integration-package-extension.md).

The GET integration must already retrieve the Salesforce transaction ID and save it in ServiceNow CPQ. For instructions, see [ServiceNow Quote Experience Integration - GET](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integration-get.md).

The following Salesforce fields must exist on the Transaction and TransactionLine objects. You can add or remove fields to suit your requirements.

Header fields \(Salesforce object: **LGK\_\_Transaction\_\_c**\):

-   **LGK\_\_Stage\_\_c**: the stage of the ServiceNow CPQ transaction.
-   **LGK\_\_PricingExtendedNet\_\_c**: the transaction \(header-level\) net total.
-   **LGK\_\_Id\_\_c**: mapped to the **id** of the parent transaction.

Line fields \(Salesforce object: **LGK\_\_TransactionLine\_\_c**\):

-   **LGK\_\_Quantity\_\_c**: the line-level quantity.
-   **LGK\_\_PricingList\_\_c**: the line-level list price.
-   **LGK\_\_PricingNet\_\_c**: the line net price, or discounted piece price.
-   **LGK\_\_PricingExtendedNet\_\_c**: the line net total, or extended net price, which includes quantity.
-   **LGK\_\_ParentTransactionLineId\_\_c**: if **txn.line.custom.parentLineReferenceId** exists, this field is set to the corresponding line's **id**. Otherwise, it is set to **null**.
-   **LGK\_\_Product2Id\_\_c**: mapped to the **partnerId** of the product associated with the current transaction line.

The integration transform requires two custom line fields, **lineReferenceId** and **parentLineReferenceId**. Set up these fields to store a variation of the **txn.line.id** and, if applicable, the **txn.line.parent.id** system fields.

Role required:

## About this task

The POST integration uses the Salesforce Composite Graph API to update multiple Salesforce objects in one API call. Header-level and line-level fields can be updated in the same request. Because the Composite Graph API is a core Salesforce capability, no Salesforce setup is required. For details, see [Composite Graph \| REST API Developer Guide \| Salesforce Developers](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_composite_graph.htm).

The transaction ID mappings help ServiceNow CPQ send the correct line IDs to Salesforce and manage updates, deletions, and additions. Salesforce uses these mappings to link line-level changes to the correct transaction and product.

The Composite Graph API does not accept hyphens in some identifiers, such as the ServiceNow CPQ line IDs. Before you add the POST integration, create the rule that removes hyphens from these IDs. See [Create a rule that removes hyphens from line reference IDs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-remove-hyphens-rule.md).

## Procedure

1.  Select the Salesforce connection in the POST integration.

    The following screenshot shows the external connection as Salesforce in the POST integration.

    \[Omitted image "cpq-txn-mgr-integration-post-add-connection.png"\] Alt text: ServiceNow Quote Experience Setup

    If you need to create a new connection, see [ServiceNow Quote Experience Integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrations.md), in the Creating a Connection section.

2.  In the Integrations section, create a new integration with the following settings.

    -   HTTP Method: POST
    -   Additional Path: **/services/data/vXX.X/composite/graph**, where **vXX.X** is the latest Composite Graph version. You can check the latest version in the [Composite Graph documentation](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_composite_graph.htm).
    -   Line Item Details to Include: Selected Lines
    -   Connection: Salesforce
    \[Omitted image "cpq-txn-mgr-integration-post-add-1.png"\] Alt text: ServiceNow Quote Experience Setup

3.  In the Request Transformation section, add the following sample transaction JSON.

    The header and line-level fields can vary according to your preference.

    ```
    {
      "graphs": [
        {
          "graphId": "graph0",
          "compositeRequest": [
            {
              "method": "PATCH",
              "url" : "/services/data/v61.0/sobjects/LGK__Transaction__c/LGK__TransactionUUID__c/{{txn.id}}",
              "referenceId": "parentTransaction",
              "body": {
                "LGK__Stage__c": "{{txn.stage}}",
                "LGK__NetTotal__c": "{{txn.pricing.total}}"
              }
            }
            {{#if lines}}
    				{{~#each lines~}}
    				{{#if txn.line.product.partnerId}}
    				,
            {
              "method": "PATCH",
              "url": "/services/data/v61.0/sobjects/LGK__TransactionLine__c/LGK__TransactionLineId__c/{{txn.line.id}}",
              "referenceId": "line_{{txn.line.custom.lineReferenceId}}",
              "body": {
                "LGK__TransactionId__c": "@{parentTransaction.id}",
                "LGK__ParentTransactionLineId__c": {{#if txn.line.custom.parentLineReferenceId}}"@{line_{{txn.line.custom.parentLineReferenceId}}.id}"{{else}}null{{/if}},
                "LGK__Product2Id__c": "{{txn.line.product.partnerId}}",
                "LGK__Quantity__c": "{{txn.line.quantity}}",
                "LGK__ListPrice__c": "{{txn.line.pricing.list}}",
                "LGK__NetPrice__c": "{{txn.line.pricing.net}}",
                "LGK__NetTotal__c": "{{txn.line.pricing.extendedNet}}"
              }
            }
            {{/if}}
    		{{/each}}
    		{{/if}}
          ]
        }
      ]
    }
    ```

4.  Add the transformation template to the Transformation Template area of the Request Transformation section.

    \[Omitted image "cpq-txn-mgr-integration-post-add-2.png"\] Alt text: ServiceNow Quote Experience Setup

    For more information about Handlebars syntax, see [ServiceNow Quote Experience Integrations - Handlebars syntax](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrations-handlebar-syntax.md).


## Result

The POST integration writes the transaction header and its lines to the matching Salesforce records in a single Composite Graph request.

**Related topics**  


[Create a rule that removes hyphens from line reference IDs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-remove-hyphens-rule.md)

[Debug a POST integration call](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-debug-post-call.md)

[Quote Experience Integration - GET](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integration-get.md)

