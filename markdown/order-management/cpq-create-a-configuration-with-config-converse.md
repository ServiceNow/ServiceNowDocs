---
title: Create a configuration with Config Converse
description: Describe the configuration you need in natural language, and let Config Converse set the fields and generate the configuration and any bill of materials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-create-a-configuration-with-config-converse.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a configuration with Config Converse

Describe the configuration you need in natural language, and let Config Converse set the fields and generate the configuration and any bill of materials.

## Before you begin

Config Converse must be enabled for the layout that you use. For instructions, see [Enable Config Converse](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-enable-config-converse.md).

Role required:

## About this task

Config Converse searches for fields that match the information in your request, updates them, and generates a configuration that meets the requirements you provide. Use it to start a configuration quickly, and then refine it.



## Procedure

1.  Type a configuration request into the prompt box, and then use natural language to describe the configuration.

    An example request appears in the example section below.

2.  Click **Generate configuration**.

    A **Configuration AI** pane appears and shows the details of the new configuration as it is generated.

3.  Review the configuration in the **Configuration AI** pane.

    When the initial configuration is complete, Config Converse prompts you to specify any changes.

4.  Make any changes to the configuration.

    -   Specify the changes in natural language, in response to the prompt.
    -   Modify the configuration without using Config Converse.

## Result

The configuration meets the requirements that you provided. A bill of materials is also created when the configuration includes one.

## Example

For example, you might enter a request like the following:

`I need to config a workload type of AI/ML using unstructured data types. Data will be accessed moderately frequently, with a data size of 20 TB, a growth rate of 20%, and 99.99% uptime. Data should be retained for two years. Setup will be handled in house.`

**Parent Topic:**[Using ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-using.md)

**Related topics**  


[Config Converse](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-config-converse.md)

[Enable Config Converse](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-enable-config-converse.md)

