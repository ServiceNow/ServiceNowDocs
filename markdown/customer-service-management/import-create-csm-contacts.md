---
title: Create customer contacts
description: A contact is a user who is an employee of an account. Use the Customer Service Management application to create contact records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/import-create-csm-contacts.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create customer contacts

A contact is a user who is an employee of an account. Use the Customer Service Management application to create contact records.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_account\_data\_manager
-   sn\_crm\_account\_relationship\_data\_manager
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_foundation\_admin
-   sn\_customerservice\_manager
-   admin

## About this task

An account can have multiple contacts. Each contact has one primary account, set in the **Account** field. To associate a contact with other accounts, create contact relationships. If the **sn\_customerservice.contact\_relationship.restrict\_within\_account\_hierarchy** property is set to true, those accounts must be in the same account hierarchy. For more information, see [Contact relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/c_ContactRelationships.md). A contact can have one or more associated assets and service contracts. A contact can also have a user ID and can log in to the customer portal.

**Note:** A contact is a user in the system. If you create a contact, that person is also added to the User table \(sys\_user\). The customer roles are assigned to a new contact automatically, so you don't need to assign them.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Customer** &gt; **Contacts**.

2.  Select **New** and fill in the fields on the Contact form.

3.  Enter the contact information, such as the name, email address, and phone number.

4.  Enter the name of the contact's company in the **Account** field.

5.  Select the **Timezone**.

6.  Select a **Language**.

7.  Select a **Notification** setting.

8.  Select **Submit**.

    After a registration request is approved, the customer contact receives an email with a user ID and temporary password. When logging in for the first time, the contact is asked to change the password.


