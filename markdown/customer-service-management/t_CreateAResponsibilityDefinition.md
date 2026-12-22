---
title: Create a responsibility definition
description: A responsibility, or responsibility definition, specifies the role or function a user has within an entity, determining access through relationships. When creating a relationship, users are assigned specific responsibilities that grant access to the entity and its related entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/t\_CreateAResponsibilityDefinition.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Configuring customer access management, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a responsibility definition

A responsibility, or responsibility definition, specifies the role or function a user has within an entity, determining access through relationships. When creating a relationship, users are assigned specific responsibilities that grant access to the entity and its related entities.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_customer\_access\_management\_admin
-   sn\_crm\_foundation\_admin
-   admin

## About this task

If you’re using the Service Model Foundation feature, you can also create the responsibility definitions to use in customer and consumer relationships. For more information about configuring Service Model Foundation, see [Configure Service Model Foundation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-industry-data-model.md).

The Responsibility Definition \[sn\_customerservice\_responsibility\_def\] table supports domain separation. For more information on domain separation, see [Domain separation and Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/domain-separation-customer-service.md).

Modifying or deleting a responsibility definition can affect access to the relationships and features that use it. Records across Customer Service Management and dependent applications can reference a responsibility. These include case related parties, contact relationships, consumer and household relationships, billing accounts, install base items, sold products, opportunities, quotes, orders, and service organizations. Any custom tables that reference a responsibility are also affected.

When you delete a responsibility definition:

-   Its Responsibility Access Configuration \[sn\_customerservice\_responsibility\_access\_config\] records are also deleted.
-   Records that referenced the responsibility remain, but their Responsibility field is cleared.
-   Users who had access through the responsibility lose that access, and no message tells them why.

The system doesn’t prevent you from deleting a responsibility definition that is in use. When you open a responsibility definition, the message “Modifying the responsibility definition potentially impacts access to the relationship and its associated functionality.” is displayed.

Before you modify or delete a responsibility definition:

-   Identify the records that reference the responsibility, for example, related parties and contact relationships.
-   Reassign those records to another responsibility or remove them, as appropriate.
-   Verify that affected users and contacts retain the access they need.

**Note:** Starting with the Vancouver release, the Responsibility Definition \[sn\_customerservice\_responsibility\_def\] table is reparented to the Application file \[sys\_metadata\] table.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Responsibility Definitions**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_gza_pjv_bs"><thead><tr><th>

Field

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the responsibility, for example, account manager.

</td></tr><tr><td>

Type

</td><td>

Type of users to whom the responsibility can be assigned to:-   User: Select **User** if this responsibility should be assigned to an employee. When assigning this type, the list of available users comes from the users \[sys\_user\] table.
-   Contact: Select **Contact** if this responsibility should be assigned to a customer contact. When assigning this role, the list of available users comes from the contact \[customer\_contact\] table.
-   Consumer: Select **Consumer** if this responsibility should be assigned to a consumer. When assigning this role, the list of available users comes from the consumer \[csm\_consumer\] table.
-   Account: Select **Account** if this responsibility should be assigned to an account. When assigning this role, the list of available users comes from the account \[customer\_account\] table.
-   None: Select **None** if this responsibility definition is to be used when creating relationships between consumers.
 **Note:** Only the responsibility definitions with **Type** set to **User** can be used in the following Service Model Foundation relationships:

-   Account Team Member
-   Consumer Team Member
-   Household Team Member


</td></tr><tr><td>

Unique

</td><td>

Option to allow only one party to hold this responsibility on the same record. For example, an account can have only one Primary Support Agent and one Support Manager. For more information, see [Service Model Foundation responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-data-model-responsibilities.md).

</td></tr><tr><td>

Description

</td><td>

Provides a description of the purpose or function of the responsibility definition.

</td></tr></tbody>
</table>4.  Select **Submit**.


## What to do next

[Configure access through the responsibility access configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

**Related topics**  


[Service Model Foundation responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-data-model-responsibilities.md)

