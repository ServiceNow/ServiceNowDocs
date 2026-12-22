---
title: Roles and components of Deal Registration
description: The Deal Registration application \(sn\_prm\_dr\) uses roles to provide access to information, identify internal and external users, and maintain data security.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/roles-and-components-of-deal-registration-management.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Partner Relationship Management, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Roles and components of Deal Registration

The Deal Registration application \(sn\_prm\_dr\) uses roles to provide access to information, identify internal and external users, and maintain data security.

The Deal Registration application \(sn\_prm\_dr\) comes with a set of functional roles, each with varying levels of access to deals and their line items.

## Functional and granular roles

Functional roles help authorized partners maintain data and records in the deal registration table. A granular model helps to protect data by granting the required level of access to the relevant enterprise or channel partner entities. With this functionality, each role is associated with a set of privileges that determine users' access to certain information.

You can assign granular policies that authorize individuals to do their jobs efficiently and effectively, which helps to improve customer experience.

## Roles and descriptions

Functional roles are a set of granular roles that are required to perform a function that requires access to multiple entities. The following table lists the functional roles for Deal Registration.

<table id="table_fz3_ffk_3hc"><thead><tr><th>

Role

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Deal registration admin \(sn\_prm\_dr.deal\_reg\_admin\)

</td><td>

This user can configure the deal registration data model and can create, edit, and approve all deal registrations across multiple partner types.

</td></tr><tr><td>

B2B deal registration initiator \(sn\_prm\_dr.partner\_b2b\_deal\_reg\_initiator\)

</td><td>

This user can create, view, and track deal registrations for all B2B customers with their associated channel partners.

</td></tr><tr><td>

B2C deal registration initiator \(sn\_prm\_dr.partner\_b2c\_deal\_reg\_initiator\)

</td><td>

This user can create, view, and track deal registrations for all B2C customers with their associated channel partners.

</td></tr><tr><td>

Deal registration initiator \(sn\_prm\_dr.partner\_deal\_reg\_initiator\)

</td><td>

This user can create and view deal registrations for both B2B and B2C customers for their associated channel partners.

</td></tr><tr><td>

Deal registration manager \(sn\_prm\_dr.partner\_deal\_reg\_manager\)

</td><td>

This user can create and view deal registrations for all the partners across their associated partner hierarchy.

</td></tr><tr><td>

Enterprise deal registration relationship contributor \(sn\_prm\_dr.enterprise\_deal\_reg\_rel\_contributor\)

</td><td>

This user can create, edit, and approve deal registrations for associated channel partners.

</td></tr><tr><td>

Enterprise deal registration relationship manager \(sn\_prm\_dr.enterprise\_deal\_reg\_rel\_manager\)

</td><td>

This user can create, edit, and approve deal registrations for channel partners in their assigned hierarchy.

</td></tr><tr><td>

B2B deal registration agent \(sn\_prm\_dr.enterprise\_b2b\_deal\_reg\_agent\)

</td><td>

This user can create, qualify, approve, and convert B2B deals into opportunities.A B2B deal registration agent can manage the full life cycle for B2B deal registrations.

To learn more about converting deals to opportunities, see [Update deal registration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/update-deal-registration-record.md)

</td></tr><tr><td>

B2C deal registration agent \(sn\_prm\_dr.enterprise\_b2c\_deal\_reg\_agent\)

</td><td>

This user can create, qualify, approve, and convert B2C deals into opportunities.A B2C deal registration agent can manage the full life cycle for B2C deal registrations.

To learn more about converting deals to opportunities, see [Update deal registration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/update-deal-registration-record.md)

</td></tr><tr><td>

Deal registration agent \(sn\_prm\_dr.enterprise\_deal\_reg\_agent\)

</td><td>

This user can create, qualify, approve, and convert any deal registration into an opportunity. A deal registration agent can manage the full life cycle of submitted deal registrations, both B2B and B2C.

To learn more about converting deals to opportunities, see [Update deal registration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/update-deal-registration-record.md)

</td></tr></tbody>
</table>The following table lists the set of granular roles associated with deal registration.

<table id="table_hhj_jfk_3hc"><thead><tr><th>

Role

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Deal registration data viewer \(sn\_prm\_dr.deal\_reg\_data\_viewer\)

</td><td>

This granular role provides users read access to all deal registrations.

</td></tr><tr><td>

Deal registration type writer \(sn\_prm\_dr.deal\_reg\_type\_writer\)

</td><td>

This granular role allows users to create, write, and edit all deal registration types.With this granular role, users can also create mapping records in the partner program and deal registration type tables.

</td></tr><tr><td>

Deal registration writer \(sn\_prm\_dr.deal\_reg\_writer\)

</td><td>

This granular role provides users create, write, and edit access to all deal registrations.

</td></tr><tr><td>

Experience \(sn\_prm\_dr.deal\_reg\_ui\)

</td><td>

This role provides granular access to organization staff to provide a consistent experience across all user interfaces.

</td></tr><tr><td>

Approver \(sn\_prm\_dr.deal\_reg\_approver\)

</td><td>

This granular role is assigned to users who are part of the approval life cycle for a deal registration.

</td></tr><tr><td>

Deal registration task writer \(sn\_prm\_dr.deal\_reg\_task\_writer\)

</td><td>

This granular role provides users create, write, and edit access to all deal registration tasks.

</td></tr><tr><td>

Deal registration task fulfiller \(sn\_prm\_dr.deal\_reg\_task\_fulfiller\)

</td><td>

This granular role provides users write and read access to the deal registration tasks that are assigned to them.

</td></tr></tbody>
</table>For the roles that each role contains, see [Components installed with Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/features-installed-with-deal-reg.md).

**Parent Topic:**[Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-relationship-management-reference.md)

**Parent Topic:**[Deal Registration reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/reference-deal-registration.md)

**Related topics**  


[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

