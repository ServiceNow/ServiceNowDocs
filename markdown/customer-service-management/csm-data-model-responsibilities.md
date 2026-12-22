---
title: Service Model Foundation responsibilities
description: A responsibility, or responsibility definition, describes a role or a function that supports a customer. Use responsibility definitions to create relationships between an agent and a customer or between two consumers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-data-model-responsibilities.html
release: brazil
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Configure Service Model Foundation, Service Model Foundation overview, Data models, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Service Model Foundation responsibilities

A responsibility, or responsibility definition, describes a role or a function that supports a customer. Use responsibility definitions to create relationships between an agent and a customer or between two consumers.

When you create a relationship, you select the users involved in the relationship and the responsibility that one user performs on behalf of another. The responsibility that is assigned to a relationship provides access to customer cases and information only where a Responsibility Access Configuration \[sn\_customerservice\_responsibility\_access\_config\] record exists for the relationship table. The base system provides configurations for the Account Team Member table. For other relationship tables, such as Consumer Team Member, create a configuration.

Service Model Foundation includes responsibility definitions that you can use to create relationships:

-   Between agents and accounts, households, or consumers.
-   Between two consumers.

The following responsibilities are provided with the Service Model Foundation plugins.

**Note:** Responsibilities are stored in the Responsibility Definition \[sn\_customerservice\_responsibility\_def\] table.

For the list of responsibilities included in the base system, see [List of responsibilities provided with the base system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown). To create a responsibility, see [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md).

## Customizing responsibility definitions

You can use the responsibility definitions provided with Service Model Foundation plugins. You can also modify these definitions or create your own definitions to meet your business requirements.

**Note:**

-   If a responsibility grants access to a table that isn't a supported entity, create the ACLs for that table. For supported entities, the base system ACLs apply. For more information, see [Granular roles and entities for responsibility framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/granular-roles-and-supported-entities-CAM.md).
-   Modifying or deleting a responsibility definition can affect access for every relationship that references it. For more information, see [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md).

If you have an existing account manager responsibility definition, you must evaluate the functionality of the account manager responsibility definition provided with the Service Model Foundation plugins.

**Note:** Creating and using responsibility definitions is a feature available in releases before Paris. Customers can create responsibility definitions using the Responsibility Definition \(sn\_customerservice\_responsibility\_def\) table and use those definitions to create account teams using the Account Team Member \(sn\_customerservice\_team\_member\) table. For more information, see [Create account teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-csm-account-teams.md).

## Create a unique responsibility definition

A responsibility definition can be unique, meaning that the responsibility can only be assigned to one user. To make a responsibility definition unique:

1.  Navigate to **Customer Service** &gt; **Administration** &gt; **Responsibility Definitions**.
2.  Select a responsibility definition.
3.  Enable the **Unique** check box on the Responsibility Definition form.
4.  Select **Update**.

When creating or updating records in the following tables, the system checks for and enforces unique responsibilities.

-   Household Team Member \[sn\_customer\_rel\_household\_to\_user\]
-   Consumer Team Member \[sn\_customer\_rel\_consumer\_to\_user\]
-   Account Team Member \[sn\_customerservice\_team\_member\]

For example, the following table describes the table type, an associated responsibility and the applied unique behavior.

<table id="table_r3g_dyr_jlb"><thead><tr><th>

Table

</th><th>

Responsibility Example

</th><th>

Unique behavior

</th></tr></thead><tbody><tr><td>

Account Team Member

</td><td>

Account Manager

</td><td>

An account can have only one account manager but a user with the Account Manager responsibility can manage multiple accounts.

</td></tr><tr><td>

Consumer Team Member

</td><td>

Relationship Manager

</td><td>

A consumer can have only one Relationship Manager but a user with the Relationship Manager responsibility can manage multiple consumers.

</td></tr><tr><td>

Household Team Member

</td><td>

Relationship Manager

</td><td>

A household can have only one Relationship Manager but a user with the Relationship Manager responsibility can manage multiple households.

</td></tr><tr><td>

 

</td><td>

Org Hierarchy Contributor

</td><td>

Creates and tracks cases but can't fulfill.

</td></tr><tr><td>

 

</td><td>

Org Hierarchy Agent

</td><td>

Fulfills and resolves business-customer cases

</td></tr><tr><td>

 

</td><td>

Org Hierarchy Consumer Agent

</td><td>

Fulfills and resolves consumer cases.

</td></tr></tbody>
</table>**Note:** The unique behavior of a responsibility definition isn’t enforced when the responsibility is used for relationships between consumers or household members.

