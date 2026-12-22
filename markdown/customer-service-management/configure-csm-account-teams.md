---
title: Configure account teams
description: Configure account teams made up of both employees and customer contacts, fulfilling the jobs or roles for a particular account within the Customer Service Management \(CSM\) application. By defining responsibilities or roles for your team and customer contacts, you confirm that your account team has the functions needed to support customer accounts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/configure-csm-account-teams.html
release: brazil
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [Create customer relationships, Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure account teams

Configure account teams made up of both employees and customer contacts, fulfilling the jobs or roles for a particular account within the Customer Service Management \(CSM\) application. By defining responsibilities or roles for your team and customer contacts, you confirm that your account team has the functions needed to support customer accounts.

If you have any one of the sn\_crm\_foundation\_admin, sn\_crm\_foundation\_data\_manager, and sn\_crm\_account\_relationship\_data\_manager roles, you can create an account team by using a responsibility definition. By defining the responsibilities that you need for this account team, you create the relationships between the different entities like the accounts, contacts, and more.

If you have sn\_crm\_account\_relationship\_viewer or sn\_crm\_foundation\_data\_viewer role, you can view the Account team members table.

The **Type** field on a responsibility definition has five options: User, Contact, Consumer, Account, and None. For an account team, use User for employees and Contact for customer contacts.

**Note:** If you have the sn\_crm\_foundation\_admin role, you can also delete the definitions that are no longer used. Before you delete a definition, make sure that no records still use it. The system doesn’t prevent you from deleting a definition that is in use. For more information, see [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md).

After these definitions or roles, are created, the sn\_customerservice\_manager can use these roles to do the following tasks:

-   Build an account team by selecting an account, selecting a role, and then assigning a role to an employee.
-   Add a contact relationship to an account by selecting an account, selecting a role, and then assigning a role to a contact.

The users who have been assigned to this role are displayed in the Account Team Members related list on the Responsibility Definition form. For more information, see the following topics:

-   [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md)
-   [Configure access through the responsibility access configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

