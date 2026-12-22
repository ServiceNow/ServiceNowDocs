---
title: Product Catalog Management properties
description: System properties available with Product Catalog Management that control catalog behavior, such as logging, translations, quantity cascading, product visuals, and the visibility of product offerings and specifications before they're published.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/product-catalog-management-properties.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Product Catalog Management reference, Lead-to-cash foundation, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Product Catalog Management properties

System properties available with Product Catalog Management that control catalog behavior, such as logging, translations, quantity cascading, product visuals, and the visibility of product offerings and specifications before they're published.

<table id="table_product-catalog-management-properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_prd\_pm.supported\_language\_translations

</td><td>

-   Type: String
-   Default value: Empty
-   Other possible values: Comma-separated list of language ISO codes. For example, en,fr,de.
-   Location: System Property \[sys\_properties\] table
-   Role required to change the value: sn\_prd\_pm.product\_catalog\_admin or admin
-   Learn more: [Enable localized product catalogs and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-multi-locale-catalogs.md).

</td></tr><tr><td>

sn\_prd\_pm.enable\_extended\_product\_lifecycle

</td><td>

-   Type: Boolean
-   Default value: false
-   Other possible values: true. Turns on the In Test and Staged life cycle statuses for product offerings and specifications.
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_prd\_pm.enable\_product\_lifecycle\_prepublish\_visibility

</td><td>

-   Type: Boolean
-   Default value: false
-   Other possible values: true. Makes In Test and Staged product offerings and specifications visible to catalog consumers before they're published. Has no effect unless sn\_prd\_pm.enable\_extended\_product\_lifecycle is also turned on.
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_prd\_pm\_ai.agent\_enabled

</td><td>

Turns the product offering AI agent on or off. When set to false, the agent can't read or change catalog records and tells users it's turned off. The change applies to the next request. It doesn't affect the CPQ advanced field configurator or the CPQ advanced rules configurator.

 -   Type: Boolean
-   Default value: true
-   Other possible values: false
-   Location: System Property \[sys\_properties\] table
-   Provided by: ServiceNow Otto for Product Catalog Management \(sn\_prd\_pm\_ai\)

</td></tr><tr><td>

sn\_prd\_pm.log.verbosity

</td><td>

Controls how much information the Product Catalog Management application writes to the system log.

 -   Type: Choice list
-   Default value: 3 \(Error\). Writes only critical errors that may stop the code from running on its expected path.
-   Other possible values:
    -   0 \(Debug\): Writes information that's useful for debugging, plus info, warning, and error messages.
    -   1 \(Info\): Writes progress messages as the code runs, plus warning and error messages.
    -   2 \(Warning\): Writes messages about possible unexpected changes in behavior, plus error messages.
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_prd\_pm.enable\_cascade\_quantity

</td><td>

-   Type: Boolean
-   Default value: false
-   Other possible values: true. Copies \(cascades\) quantity changes on a parent line to its child lines.
-   Location: System Property \[sys\_properties\] table
-   Learn more: [Control cascading quantity values in child product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-cascade-quantity.md).

</td></tr><tr><td>

sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui

</td><td>

-   Type: Boolean
-   Default value: false
-   Other possible values: true. Loads product visuals in the catalog UI. Product offerings that have no visuals show placeholder text.
-   Location: System Property \[sys\_properties\] table
-   Learn more: [Activate the display of product catalog visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-catalog-visuals.md).

</td></tr><tr><td>

sn\_prd\_pm.enable\_fulfillment\_rules\_with\_condition\_builder

</td><td>

Turns on the condition builder for decomposition rules, compatibility rules, and attribute propagation, including support for characteristics of type object.

 -   Type: Boolean
-   Default value: false
-   Other possible values: true. When the property is false, rules use the older configuration method with characteristic and option pairs.
-   Location: System Property \[sys\_properties\] table
-   Learn more: [Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md).

</td></tr></tbody>
</table>For more information, see [Enable extended life cycle states for product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-extended-lifecycle-states.md).

**Parent Topic:**[Product Catalog Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-reference.md)

**Related topics**  


[Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md)

[Validate product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/move-offering-spec-states.md)

