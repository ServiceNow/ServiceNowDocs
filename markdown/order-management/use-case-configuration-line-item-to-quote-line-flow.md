---
title: Use case: Configuration line item to quote line flow
description: Adjust the flow template included with CPQ Extension package version 1.8 or later to parse extended configuration information and map it to custom fields without a QCP script.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/use-case-configuration-line-item-to-quote-line-flow.html
release: brazil
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Use cases, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Use case: Configuration line item to quote line flow

Adjust the flow template included with CPQ Extension package version 1.8 or later to parse extended configuration information and map it to custom fields without a QCP script.

**Note:** This article applies to the ServiceNow CPQ Extension for Salesforce CPQ package version 1.8 or later. If your ServiceNow CPQ CPQ package is version 1.7 or earlier, see [ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md).

By default, extended info added to a line item using `ProductList.extended` is stored as JSON in the corresponding configuration line item object:

\[Omitted image "cpq-config-to-quote-line-flow-1.png"\] Alt text: configuration line item objects

Without this flow, parsing individual keys and mapping them to custom fields on configuration line items or their corresponding Quote Lines required a QCP script. You can achieve the same result by adjusting a flow template included with the CPQ Extension package version 1.8 or later.

The following example uses the first custom field in the preceding screenshot. A product is added using an advanced product rule, and the freight information is entered as extended info. This example uses `SG_Freight` — adjust as necessary for your extended info name:

```
ProductList.extended = {};
ProductList.extended.SG_Freight = cfg.sRFreight;  
```

Create a `SG_Freight_c` field on the configuration line item and Quote Line objects \(if you enter "SG\_Freight," SFDC automatically adds the \_c\). Use the Schema Builder for speed. If you add the fields through the Object Manager, check the Field Accessibility settings for the created fields so that the flows can modify them. Set the field-level security on the custom field to be visible for any profile that uses them.

Next, in SFDC, go to Setup &gt; Process Automation &gt; Flows. Look for the "Configuration Line Item to Quote Line" flow and click it. It should look like this:

\[Omitted image "cpq-config-to-quote-line-flow-2.png"\] Alt text: Workflow

Select the Update Fields flow element and click `Edit Element`. This will open a popup window:

\[Omitted image "cpq-config-to-quote-line-flow-3.png"\] Alt text: Edit update records

Click **+ Add Field**, and then in the Field column, enter the SFDC field name as below \(autocomplete should help you type it in\):

\[Omitted image "cpq-config-to-quote-line-flow-4.png"\] Alt text: Set filter condition

If the data is entered correctly, you should see the value for the created field change to the same format as the value above it:

\[Omitted image "cpq-config-to-quote-line-flow-5.png"\] Alt text: Set filter conditions

Save the flow and activate. Save the flow as a new flow instead of as a new version to retain the original template.

Add your fields to the configuration line item and quote line layouts in order to see these values where they belong:

\[Omitted image "cpq-config-to-quote-line-flow-6.png"\] Alt text: list

\[Omitted image "cpq-config-to-quote-line-flow-7.png"\] Alt text: Quote line screen

**Parent Topic:**[Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-cases.md)

