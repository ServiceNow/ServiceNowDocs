---
title: Integrate configuration data with the Quote Calculator
description: Use the Salesforce Quote Calculator plugin \(QCP\) to pass extended information from a ServiceNow CPQ configuration to quote lines in Salesforce.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-quote-calculator-config-data.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 3
keywords: [Salesforce Quote Calculator Plugin, CPQ, configuration data, quote lines]
breadcrumb: [Use cases, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Integrate configuration data with the Quote Calculator

Use the Salesforce Quote Calculator plugin \(QCP\) to pass extended information from a ServiceNow CPQ configuration to quote lines in Salesforce.

## Before you begin

The ServiceNow CPQ Extension for Salesforce CPQ package must be version 1.7 or earlier. If your version is 1.8 or later, see [Use case: configuration line item to quote line flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-case-configuration-line-item-to-quote-line-flow.md).

Role required: admin

## About this task

With the extended information of the ServiceNow CPQ ProductList object and the Salesforce Quote Calculator plugin, you can pass data from ServiceNow CPQ into Salesforce. You can then use that data to manipulate quote and quote line information.

`ProductList.extended` can be populated only with an advanced product action. It takes the form of a JSON object that accepts key:value pairs. It can hold field values and an array of JSON objects.

When the product is added to the bill of materials \(BOM\), its information appears in the BOM Data custom object. This object is held at the quote line of the configurable product.

For details about the plugin, see the [Quote Calculator Plugin](https://developer.salesforce.com/docs/atlas.en-us.cpq_dev_plugins.meta/cpq_dev_plugins/cpq_dev_jsqcp_parent.htm) documentation.

## Procedure

1.  Add an advanced product action that populates `ProductList.extended`.

    The example passes a dummy text string, "QCP Test Value", with the `newValue` key.

    \[Omitted image "cpq-productlist-extended-advanced-product-action.png"\] Alt text: Advanced product action populating ProductList.extended

2.  Add the product to the BOM.

    Move this sentence to a &lt;stepresult&gt; element: The product's associated information appears in the BOM Data custom object.

    \[Omitted image "cpq-productlist-extended-bom-data.png"\] Alt text: BOM Data custom object record

3.  In Salesforce, go to **Custom Scripts**.

    \[Omitted image "cpq-salesforce-custom-scripts.png"\] Alt text: Salesforce Custom Scripts list

4.  Write a custom script that uses the extended information from ServiceNow CPQ to manipulate fields in Salesforce.

    The following sample script is used in this instance:

    ```
    export function onBeforeCalculate(quote, lines) {
    	var result;
    	var resultValue;
    	var product_code = "headlessItem3";
    	if (lines != null) {
    		lines.forEach(function (line) { //Parsing all quote lines to find BOM Data object
    			if(line.record["LGK__BomData__c"] != null){                        
    				var configJson = JSON.parse(line.record["LGK__BomData__c"]);
    				var itemsJson = configJson["items"]; //Create JSON object containing all items in BOM data
    				itemsJson.forEach(function(itemsLine){ //For each item in the BOM Data
    					if(itemsLine["productCode"] == product_code){ //Checking for item "headlessItem3"
    						result = itemsLine["extended"]; //Parses extended information to find "newValue"
    						resultValue = result["newValue"]; //Assigning keyed value of "newValue"
    					}
    				});
    			}
    		});
    		lines.forEach(function (line) { //For each line in the quote
    			if (line.record["SBQQ__ProductCode__c"] == product_code){ //Checking for the line item "headlessItem3"
    				line.record["Test_Text__c"] = resultValue; //Setting the quote line field "Test Text" with the value of resultValue
    			}
    		});
        }
        return Promise.resolve();
    }; 
    ```

5.  Define each quote and quote line field that the script references as an input on the custom script record.

    The sample script references three quote line fields: **LGK\_BomData\_\_c**, **SBQQ\_ProductCode\_\_c**, and **Test\_Text\_\_c**.

6.  Define the custom script in the Salesforce CPQ settings.

    1.  In Setup, search for **Installed Packages** by using Quick Find.

    2.  Next to **Salesforce CPQ**, click **Configure**.

    3.  Select the **Pricing and Calculation** tab.

    4.  If the **Use Legacy Calculator** check box is selected, clear it.

    5.  Select the **Plugins** tab.

    6.  In the **Quote Calculator plugin** field, define your custom script.

        \[Omitted image "cpq-salesforce-quarterly-performance.png"\] Alt text: Quote Calculator plugin field in Salesforce CPQ Plugins settings

7.  Open a quote in Salesforce.


## Result

The Quote Calculator plugin runs and modifies the fields that the custom script designates.

**Parent Topic:**[Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-cases.md)

**Related topics**  


[Use case: configuration line item to quote line flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-case-configuration-line-item-to-quote-line-flow.md)

