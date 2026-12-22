---
title: Components installed with Quote Management
description: Several types of components are installed with activation of the Quote Management plugin, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-quote-management.html
release: brazil
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [Quote Management, sn\_quote\_mgmt, roles installed, tables installed]
breadcrumb: [Quote Management reference, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Quote Management

Several types of components are installed with activation of the Quote Management plugin, including tables and user roles.

## Roles installed

<table id="table_02"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Quote responsibility read granular

 \[sn\_quote\_mgmt\_core.quote\_responsibility\_read\_granular\]

</td><td>

Provides granular read access to quote and related entities through the responsibility framework.

</td><td>

None

</td></tr><tr><td>

Quote responsibility write granular

 \[sn\_quote\_mgmt\_core.quote\_responsibility\_write\_granular\]

</td><td>

Provides granular write access to quote and related entities through the responsibility framework.

</td><td>

sn\_quote\_mgmt\_core.quote\_responsibility\_read\_granular

</td></tr><tr><td>

Quote integrator

 \[sn\_quote\_mgmt\_core.quote\_integrator\]

</td><td>

Role required to access quote features when using the CPQ Configurator.

</td><td>

sn\_quote\_mgmt\_core.quote\_writer

</td></tr><tr><td>

Quote admin

 \[sn\_quote\_mgmt\_core.quote\_admin\]

</td><td>

A granular role created to give create, update, read, or delete access on quote tables.

</td><td>

sn\_quote\_mgmt\_core.quote\_writer

</td></tr><tr><td>

Quote writer

 \[sn\_quote\_mgmt\_core.quote\_writer\]

</td><td>

A granular role created to give write access to quote tables.

</td><td>

-   sn\_quote\_mgmt\_core.quote\_viewer
-   sn\_nb\_action.next\_best\_action\_user
-   sn\_doc.reader

</td></tr><tr><td>

Quote viewer

 \[sn\_quote\_mgmt\_core.quote\_viewer\]

</td><td>

A granular role created to give read access to quote tables.

</td><td>

-   sn\_bus\_loc.ibl\_viewer
-   sn\_service\_org.customer\_criteria\_read
-   sn\_bus\_loc.ebl\_viewer
-   sn\_csm\_pricing.pricelist\_viewer
-   sn\_tmt\_core.inbound\_queue\_read
-   sn\_prd\_invt.product\_inventory\_viewer
-   sn\_customerservice.customer\_data\_viewer

</td></tr></tbody>
</table>## Tables installed

<table id="table_06"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Covered Product

 \[sn\_quote\_mgmt\_core\_covered\_product\]

</td><td>

Associates a quote line item with the install base item or sold product that it covers, and records the action to apply, such as add.

</td></tr><tr><td>

Quote

 \[sn\_quote\_mgmt\_core\_quote\]

</td><td>

Stores a quote created for a customer account or consumer, including the contact, billing address, sales channel, contract dates, and renewal settings.

</td></tr><tr><td>

Quote Associated Contact

 \[sn\_quote\_mgmt\_core\_quote\_associated\_contact\]

</td><td>

Identifies a contact that is associated with a quote. Extends the Quote Related Party table.

</td></tr><tr><td>

Quote Line Characteristic

 \[sn\_quote\_mgmt\_core\_quote\_line\_characteristic\]

</td><td>

Stores the characteristic and characteristic option value that apply to a quote line item, based on a product specification.

</td></tr><tr><td>

Quote Line Item

 \[sn\_quote\_mgmt\_core\_quote\_line\_item\]

</td><td>

Stores each product or service line on a quote, including recurring pricing, renewal settings, and the product configuration.

</td></tr><tr><td>

Quote Line Ramp

 \[sn\_quote\_mgmt\_core\_quote\_line\_ramp\]

</td><td>

Defines a pricing ramp for a quote, including the start and end dates, the term in months, the ramp type, and the annual percentage increase.

</td></tr><tr><td>

Quote Line Related Party Address

 \[sn\_quote\_mgmt\_core\_quote\_line\_related\_party\_address\]

</td><td>

Stores the account address of a related party on a quote line item. Extends the Quote Related Party table.

</td></tr><tr><td>

Quote Pricing Adjustment

 \[sn\_quote\_mgmt\_core\_pricing\_adjustment\]

</td><td>

Records a price adjustment, such as a discount, applied to a quote or quote line item, including the adjustment type, value, and amount, and the pricing plan step that produced it.

</td></tr><tr><td>

Quote Related Party

 \[sn\_quote\_mgmt\_core\_quote\_related\_party\]

</td><td>

Identifies an account and contact that have a defined role, based on a related party type and responsibility, on a quote or quote line item.

</td></tr><tr><td>

Quote Related Party Address

 \[sn\_quote\_mgmt\_core\_quote\_related\_party\_address\]

</td><td>

Stores the account address of a related party on a quote. Extends the Quote Related Party table.

</td></tr><tr><td>

Quote Task

 \[sn\_quote\_mgmt\_core\_quote\_task\]

</td><td>

Tracks tasks that are associated with a quote. Extends the Task table.

</td></tr></tbody>
</table>**Parent Topic:**[Quote Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-management-reference.md)

