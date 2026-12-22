---
title: Components installed with Deal Registration
description: Components are installed with activation of the Deal Registration \(sn\_prm\_dr\) plugin, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/features-installed-with-deal-reg.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 3
keywords: [deal registration, roles, tables]
breadcrumb: [Reference, Partner Relationship Management, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Deal Registration

Components are installed with activation of the Deal Registration \(sn\_prm\_dr\) plugin, including tables and user roles.

## Roles installed with Deal Registration

<table id="table_f1b_ntx_llc"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Deal registration admin

 \[sn\_prm\_dr.deal\_reg\_admin\]

</td><td>

Configures deal registration setup, including deal registration types and program relationships. Creates, edits, and approves all deal registrations across partner types.

</td><td>

-   sn\_prm\_dr.deal\_reg\_type\_writer
-   sn\_prm\_dr.deal\_reg\_writer
-   sn\_adv\_appr\_mgmt.approval\_rule\_admin
-   sn\_prm\_dr.deal\_reg\_task\_writer

</td></tr><tr><td>

Deal registration writer

 \[sn\_prm\_dr.deal\_reg\_writer\]

</td><td>

Creates, writes, and edits all deal registrations.

</td><td>

sn\_prm\_dr.deal\_reg\_data\_viewer

</td></tr><tr><td>

Deal registration data viewer

 \[sn\_prm\_dr.deal\_reg\_data\_viewer\]

</td><td>

Reads all deal registrations.

</td><td>

-   sn\_bus\_loc.location\_consumer\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_bus\_loc.location\_account\_viewer
-   sn\_prm.partner\_data\_viewer

</td></tr><tr><td>

Deal registration type writer

 \[sn\_prm\_dr.deal\_reg\_type\_writer\]

</td><td>

Creates, writes, and edits deal registration types and the relationships between partner programs and deal registration types.

</td><td>

sn\_prm\_dr.deal\_reg\_data\_viewer

</td></tr><tr><td>

Deal registration task writer

 \[sn\_prm\_dr.deal\_reg\_task\_writer\]

</td><td>

Creates, writes, and edits all deal registration tasks.

</td><td>

None

</td></tr><tr><td>

Deal registration task fulfiller

 \[sn\_prm\_dr.deal\_reg\_task\_fulfiller\]

</td><td>

Reads and writes the deal registration tasks that are assigned to them.

</td><td>

None

</td></tr><tr><td>

Deal registration approver

 \[sn\_prm\_dr.deal\_reg\_approver\]

</td><td>

Takes part in the approval life cycle of a deal registration.

</td><td>

-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_bus\_loc.location\_account\_viewer
-   sn\_bus\_loc.location\_consumer\_viewer
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_prm.partner\_data\_viewer

</td></tr><tr><td>

Experience

 \[sn\_prm\_dr.deal\_reg\_ui\]

</td><td>

Provides granular access to organization staff to ensure a consistent experience across all user interfaces.

</td><td>

None

</td></tr><tr><td>

Enterprise deal registration agent

 \[sn\_prm\_dr.enterprise\_deal\_reg\_agent\]

</td><td>

Manages the full life cycle of all submitted deal registrations, both B2B and B2C. Creates, qualifies, approves, and converts any deal registration into an opportunity.

</td><td>

-   sn\_bus\_org\_opptym.org\_opportunity\_creator
-   sn\_prm\_dr.enterprise\_b2c\_deal\_reg\_agent
-   sn\_prm\_dr.enterprise\_b2b\_deal\_reg\_agent
-   sn\_prm\_dr.deal\_reg\_data\_viewer

</td></tr><tr><td>

Enterprise B2B deal registration agent

 \[sn\_prm\_dr.enterprise\_b2b\_deal\_reg\_agent\]

</td><td>

Manages the full life cycle of B2B deal registrations. Creates, qualifies, approves, and converts B2B deals into opportunities.

</td><td>

-   sn\_adv\_appr\_mgmt.approval\_request\_writer
-   sn\_customerservice.account\_contributor
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_prm.partner\_data\_viewer

</td></tr><tr><td>

Enterprise B2C deal registration agent

 \[sn\_prm\_dr.enterprise\_b2c\_deal\_reg\_agent\]

</td><td>

Manages the full life cycle of B2C deal registrations. Creates, qualifies, approves, and converts B2C deals into opportunities.

</td><td>

-   sn\_prm.partner\_data\_viewer
-   sn\_adv\_appr\_mgmt.approval\_request\_writer
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_customerservice.consumer\_contributor

</td></tr><tr><td>

Enterprise deal registration relationship manager

 \[sn\_prm\_dr.enterprise\_deal\_reg\_rel\_manager\]

</td><td>

Supports the entire hierarchy of assigned partners. Creates, edits, and approves deal registrations for channel partners within the assigned hierarchy.

</td><td>

-   sn\_prm\_dr.enterprise\_deal\_reg\_rel\_contributor
-   sn\_bus\_loc.location\_org\_hierarchy\_viewer

</td></tr><tr><td>

Enterprise deal registration relationship contributor

 \[sn\_prm\_dr.enterprise\_deal\_reg\_rel\_contributor\]

</td><td>

Manages deal registrations for the channel partners that they are directly associated with. Creates, edits, and approves deal registrations for those channel partners.

</td><td>

-   sn\_bus\_org\_opptym.org\_opportunity\_viewer
-   sn\_prm.partner\_data\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_bus\_loc.location\_consumer\_viewer
-   sn\_bus\_loc.location\_account\_viewer
-   sn\_bus\_loc.location\_org\_viewer

</td></tr><tr><td>

Partner deal registration manager

 \[sn\_prm\_dr.partner\_deal\_reg\_manager\]

</td><td>

Oversees deal registrations across the assigned partner hierarchy. Creates and views deal registrations for all partners in the hierarchy.

</td><td>

-   sn\_prm\_dr.partner\_deal\_reg\_initiator
-   sn\_bus\_loc.location\_org\_hierarchy\_viewer

</td></tr><tr><td>

Partner deal registration initiator

 \[sn\_prm\_dr.partner\_deal\_reg\_initiator\]

</td><td>

Handles deal registrations for associated partners. Creates and views deal registrations for both B2B and B2C customers of the assigned channel partners.

</td><td>

-   sn\_prm\_dr.partner\_b2b\_deal\_reg\_initiator
-   sn\_prm\_dr.partner\_b2c\_deal\_reg\_initiator

</td></tr><tr><td>

Partner B2B deal registration initiator

 \[sn\_prm\_dr.partner\_b2b\_deal\_reg\_initiator\]

</td><td>

Creates, views, and tracks deal registrations for B2B customers of the associated channel partners.

</td><td>

-   sn\_bus\_loc.location\_account\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_prm.partner\_data\_viewer
-   sn\_bus\_loc.location\_org\_viewer
-   sn\_bus\_org\_opptym.org\_opportunity\_viewer
-   sn\_prd\_pm.product\_catalog\_viewer

</td></tr><tr><td>

Partner B2C deal registration initiator

 \[sn\_prm\_dr.partner\_b2c\_deal\_reg\_initiator\]

</td><td>

Creates, views, and tracks deal registrations for B2C customers of the associated channel partners.

</td><td>

-   sn\_prm.partner\_data\_viewer
-   sn\_bus\_loc.location\_org\_viewer
-   sn\_opty\_mgmt\_core.opportunity\_setup\_viewer
-   sn\_prd\_pm.product\_catalog\_viewer
-   sn\_bus\_org\_opptym.org\_opportunity\_viewer
-   sn\_bus\_loc.location\_consumer\_viewer

</td></tr></tbody>
</table>## Tables installed

<table id="table_j1b_ntx_llc"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

[Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/deal-registration-table-fields.md)

 \[sn\_prm\_dr\_deal\_registration\]

</td><td>

Stores the deals that partners register and tracks each deal's life cycle through states.

</td></tr><tr><td>

Deal Registration Line Item

 \[sn\_prm\_dr\_deal\_registration\_line\_item\]

</td><td>

Stores the product-level details for a single deal. Each row references a product offering and carries no quantity or price field. For catalog browsing and indicative pricing, see .

</td></tr><tr><td>

Deal Registration Type

 \[sn\_prm\_dr\_deal\_registration\_type\]

</td><td>

Defines the types of deal that partners can register.

</td></tr><tr><td>

Program Deal Reg Type Relationship

 \[sn\_prm\_dr\_program\_deal\_registration\_type\_relationship\]

</td><td>

Associates deal types with the partner programs that can use them.

</td></tr><tr><td>

Deal Registration Task

 \[sn\_prm\_dr\_deal\_registration\_task\]

</td><td>

Stores the tasks that enterprise teams complete when they review a deal. Extends the Task table.

</td></tr></tbody>
</table>**Parent Topic:**[Deal Registration reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/reference-deal-registration.md)

