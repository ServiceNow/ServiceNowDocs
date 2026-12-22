---
title: Address sharing through account hierarchy
description: You can reuse the same address between multiple accounts within the account hierarchy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/address-sharing-account-hierarchy.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Reusing addresses between multiple accounts, Enhanced address data model for accounts, Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Address sharing through account hierarchy

You can reuse the same address between multiple accounts within the account hierarchy.

## Before you begin

Role required: One of the following roles:

-   admin
-   sn\_customerservice\_manager
-   sn\_crm\_account\_data\_manager
-   sn\_crm\_account\_relationship\_data\_manager
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_foundation\_admin

Addresses are shared across the account hierarchy only when the **enable\_account\_address\_sharing** system property is set to true. The property is true by default. On instances upgraded from earlier releases, the property may be missing or set to false, so check its value before you share addresses.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Accounts**.

2.  Select an account and navigate to **Related List**&gt; **Account Addresses**.

3.  Select **New**.

4.  See all the locations associated with the selected account in the account hierarchy by selecting the search icon next to the **Location** field.

    **Note:** The **Account** field is already populated with the name of the account.

5.  In the Locations pop up, select the location that you want to reuse.

    \[Omitted image "account\_hierarchy.png"\] Alt text: Locations dialog box displaying the addresses associated with the selected account in the account hierarchy.

6.  Select **Submit**.


**Related topics**  


[Reusing addresses between multiple accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/reuse-account-addresses.md)

[Share an address through non-related accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/address-sharing-non-related-accounts.md)

