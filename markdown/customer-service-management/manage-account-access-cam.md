---
title: Restrict contact access with Manage Account Access
description: Restrict contact access to sold products and install bases by limiting the access for associated contacts and their access levels for customer access management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/manage-account-access-cam.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Using customer access management, Customer management, Use, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Restrict contact access with Manage Account Access

Restrict contact access to sold products and install bases by limiting the access for associated contacts and their access levels for customer access management.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_foundation\_admin
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_account\_relationship\_data\_manager
-   sn\_customerservice\_manager
-   sn\_customerservice.customer\_admin

## About this task

By restricting contact access, you can limit access to entities that are based on the contacts that are assigned to the sold products and install bases. The setting marks the whole account as access-restricted, so customer access management also checks it when it evaluates access to the account's other related records, such as contacts and cases. You can't create duplicate account access records with the same account.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Manage Account Access**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_esz_qdw_h4b"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Account

</td><td>

Accounts that have restrictions for access to the sold products and install bases that are based on the associated contacts and the access level.

</td></tr><tr><td>

Restrict Contact Access

</td><td>

Access that is restricted to entities based on associated contacts.

 If the value of the field is **False**, the contacts that are associated with the account can read the sold products and install bases that are associated with the account.

 If the value of the field is **True**, the contacts that are associated with the accounts don’t get access to the sold products and install bases, unless they're added as a contact on the record or as a related party. The following contacts get access to the sold products and install bases:

-   Contacts that are associated with the sold product and install base records.
-   Contacts that are added as related parties with an Authorized Representative responsibility.
-   Contacts belonging to accounts that are added as related parties with an Authorized Account responsibility.


</td></tr></tbody>
</table>4.  Select **Submit**.


**Related topics**  


[Add additional contacts for the sold product](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/adding-additional-contacts-soldproduct.md)

