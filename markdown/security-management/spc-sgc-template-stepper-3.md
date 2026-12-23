---
title: Select a connector template
description: Select a template to support your API's structure.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/security-management/spc-sgc-template-stepper-3.html
release: zurich
topic_type: task
last_updated: "2026-07-31"
reading_time_minutes: 2
breadcrumb: [Creating your own API connector, Use the workspace, Security Posture Control, Security Operations]
---

# Select a connector template

Select a template to support your API's structure.

## Before you begin

These templates provide you with options that are based on API structures that are widely used by security tool vendors. When you select a template, you’re choosing a configuration that aligns with industry-standard ways of organizing and communicating with APIs. Selecting a common response format \(JSON\), HTTP methods \(GET or POST\), and well-known pagination strategies makes connecting with a wide variety of security tools easier.

You have the option to get guidance for selecting a template with a ServiceNow Otto for Unified Security Exposure Management or Now Assist skill for this step. See [Generative AI skills with USEM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/now-assist-for-vulnerability-response-vr/using-now-assist-skills-vulnerability-response.md) for more information about the generative AI skill and [Creating an API connector with generative AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/using-now-assist-api-connector.md) about using the skill in connector framework.

Role required: sn\_sec\_spc\_core.developer

## Procedure

1.  Select one to continue.

<table id="choicetable_pbd_cny_2hc"><thead><tr><th align="left" id="d145553e92">

Option

</th><th align="left" id="d145553e95">

Description

</th></tr></thead><tbody><tr><td id="d145553e101">

**Select Use ServiceNow Otto®**

</td><td>

See [Create an API connector with generative AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/select-api-template.md) for the steps for using ServiceNow Otto®.

</td></tr><tr><td id="d145553e127">

**Select one option from a list and __Apply__ to view the template cards that match your selections.**

</td><td>

1.  Select **Clear filters** to reset.

The cards with available templates change as you apply your choices in the modals.

Response type - JSON is supported.

HTTP method - Select **GET** or **POST**.

Pagination type - Select one. Select the information icon \(\[Omitted image "circle-info-outline-24.svg"\] Alt text: lower case letter i for more information\) to the right of the Pagination type list above the template cards for more information. Pagination strategies and sample requests and responses are also provided.

2.  Select the information icon \(\[Omitted image "circle-info-outline-24.svg"\] Alt text: lower case letter i for more information\) on a card for more information about the template.
3.  To choose a template from the available results, select **Select**.

The name of the selected template is displayed above the cards, for example, `CXF0000008`.

</td></tr></tbody>
</table>2.  Select one option from each list and **Apply** to view the template cards that match your selections.

    |Template option|Description|
    |---------------|-----------|
    |Response type|JSON is supported.|
    |HTTP method|**GET** or **POST** is displayed.|
    |Pagination type|View the information \(\[Omitted image "circle-info-outline-24.svg"\] Alt text: lower case letter i for more information\) icon for more information on pagination strategies you select.|

3.  Select **Save and continue** to save your template.

    You must save your changes before you can continue.


