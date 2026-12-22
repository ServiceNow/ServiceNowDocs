---
title: Customer access management tables and plugins
description: Learn about the tables and plugins that you can use with customer access management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-cust-access-mgmt-tables.html
release: brazil
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 5
breadcrumb: [Configuring customer access management, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customer access management tables and plugins

Learn about the tables and plugins that you can use with customer access management.

The customer access management feature adds new tables or modifies existing tables. You can activate the following plugins that enable features, such as enabling restricted contact access. To activate these plugins, you must have the admin role. For details, see [Activate a plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ActivateAPlugin.md).

<table id="table_pqr_4xf_fsb"><thead><tr><th>

Plugin

</th><th>

Description

</th><th>

Tables

</th></tr></thead><tbody><tr><td>

CRM Base Entities \[com.snc.cs\_base\]

</td><td>

Provides the base customer data tables, such as accounts, contacts, consumers, and households.

</td><td>

-   Account Access

\[sn\_csm\_account\_access\]


</td></tr><tr><td>

Case Management Core \[com.sn\_customerservice\]

</td><td>

Enables customers to provide service and support to external customers by using several communication channels, such as email, web, and telephone.

</td><td>

-   Account Team Member

\[sn\_customerservice\_team\_member\]

-   Case

\[sn\_customerservice\_case\]​

-   Contact Relationship

\[sn\_customerservice\_contact\_relationship\]

-   Related Party

\[sn\_customerservice\_related\_party\]

-   Related Party Configuration

\[sn\_customerservice\_related\_party\_configuration\]​

-   Responsibility Access Configuration

\[sn\_customerservice\_responsibility\_access\_config\]

-   Responsibility Definition

\[sn\_customerservice\_responsibility\_def\]


</td></tr><tr><td>

Customer Service Install Base Management \[com.snc.install\_base\]

</td><td>

Enables customers to capture the current state of a customer's install base and establish the relationship to any downstream entities that might impact their functioning.

</td><td>

-   Sold Product

\[sn\_install\_base\_sold\_product\]​

-   Sold Product Related Party

\[sn\_install\_base\_sold\_product\_related\_party\]

-   Install Base Related Party

\[sn\_install\_base\_related\_party\]


</td></tr><tr><td>

Billing Account Core \[com.snc.billing\_account\]

</td><td>

Provides billing accounts and their related parties.

</td><td>

-   Billing Account Related Party

\[sn\_billing\_account\_related\_party\]


</td></tr><tr><td>

CSM Query Rules \[com.snc.csm\_query\_rules\]

</td><td>

Provides the **sn\_cs\_queryrules.use\_query\_rules** property and the query rules that filter customer data for the logged-in user. For more information, see [CSM Query Rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-query-rules.md).

</td><td>

None

</td></tr></tbody>
</table><table id="table_hsx_ctg_nrb"><thead><tr><th>

Table

</th><th>

Columns

</th></tr></thead><tbody><tr><td rowspan="2">

Account Access\[sn\_csm\_account\_access\]

 Enable restricted access to account contacts for sold products and install bases.

</td><td>

Account\[customer\_account\]

 Account associated with the sold product.

</td></tr><tr><td>

Restrict Contact AccessAccess that is restricted to entities due to their associated contacts.

 If the value of the field is **False**, account contacts can read the associated sold products and install bases.

 If the value of the field is **True**, the contacts that are associated with the accounts don’t get access to the sold products and install bases, unless they're added as a contact on the record or as a related party. The following contacts get access to the sold products and install bases:

-   Contacts that are associated with the sold product and install base records.
-   Contacts that are added as related parties with an Authorized Representative responsibility.
-   Contacts that belong to accounts that are added as related parties with an Authorized Account responsibility.

</td></tr><tr><td>

Responsibility Definition\[sn\_customerservice\_responsibility\_def\]

</td><td>

-   Name
-   Type
-   Unique

For more information on the column types, see [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md).

</td></tr><tr><td>

Related Party Configuration\[sn\_customerservice\_related\_party\_configuration\]​

</td><td>

Default Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the sn\_customerservice\_responsibility\_def table.

**Note:** Starting with the Washington DC release, the Related Party Configuration \[sn\_customerservice\_related\_party\_configuration\] table is reparented to the Application file \[sys\_metadata\] table.

</td></tr><tr><td rowspan="3">

Sold Product \[sn\_install\_base\_sold\_product\]​

</td><td>

​Contact\[customer\_contact\]​

 Primary contact for the sold product.

</td></tr><tr><td>

Additional Consumers\[additional\_consumers\]​

 Additional consumers that are associated with the sold product. The **Additional Consumers** field isn’t exposed to customers through any forms or lists and is added for performance reasons.

</td></tr><tr><td>

Additional Users\[additional\_users\]

 Additional users that are associated with the sold product. The **Additional Users** field isn’t exposed to customers through any forms or lists and is added for performance reasons.

</td></tr><tr><td rowspan="6">

Sold Product Related Party\[sn\_install\_base\_sold\_product\_related\_party\]

</td><td>

​Sold Product\[sn\_install\_base\_sold\_product\]

 Products and components that are sold to an account or a consumer.

</td></tr><tr><td>

Type\[sn\_customerservice\_related\_party\_configuration\]

 Type of relationship that the related party has with the sold product.

</td></tr><tr><td>

Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the responsibility definition that the user has on the sold product.

</td></tr><tr><td>

Consumer\[csm\_consumer\]

 Consumer that has the assigned responsibility for the sold product.

</td></tr><tr><td>

Contact\[customer\_contact\]​

 Contact that has the assigned responsibility for the sold product.

</td></tr><tr><td>

Account\[customer\_account\]

 All contacts within the account that have the assigned responsibility for the sold product.

</td></tr><tr><td rowspan="4">

Contact Sold Product\[sn\_install\_base\_rel\_soldproduct\_to\_contact\]​

 Establishes account contact relationships with the sold products.

 **Note:** Starting with the Brazil release, the sn\_install\_base\_rel\_soldproduct\_to\_contact table has been deprecated for new customers.

For upgrade customers, the table continues to be supported and extends the sold product-related parties table \[sn\_install\_base\_sold\_product\_related\_party\].

</td><td>

​Sold Product\[sn\_install\_base\_sold\_product\]​

 Products and components that are sold to an account or a consumer.

</td></tr><tr><td>

​Contact\[customer\_contact\]​

 Contact that has the assigned responsibility for the sold product.

</td></tr><tr><td>

Type\[sn\_customerservice\_related\_party\_configuration\]

 Name for this relationship.

</td></tr><tr><td>

Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the responsibility definition that the contact has on the sold product.

</td></tr><tr><td rowspan="2">

Consumer Sold Product\[sn\_install\_base\_m2m\_consumer\_sold\_product\]​

 **Note:** Starting with the Brazil release, the sn\_install\_base\_m2m\_consumer\_sold\_product table has been deprecated for new customers.

For upgrade customers, the table continues to be supported and extends the sold product-related parties table \[sn\_install\_base\_sold\_product\_related\_party\].

</td><td>

Type\[sn\_customerservice\_related\_party\_configuration\]

 Name for this relationship.

</td></tr><tr><td>

Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the responsibility definition that the consumer has on the sold product.

</td></tr><tr><td rowspan="2">

Case\[sn\_customerservice\_case\]​

</td><td>

Additional Consumers\[additional\_consumers\]​

 Additional consumers that are associated with the case. The **Additional Consumers** field isn’t exposed to customers through any forms or lists and is added for performance reasons.

</td></tr><tr><td>

Additional Users\[additional\_users\]

 Additional users that are associated with the case. The **Additional Users** field isn’t exposed to customers through any forms or lists and is added for performance reasons.

</td></tr><tr><td rowspan="9">

Install Base Related Party \[sn\_install\_base\_related\_party\]

 **Note:** The sn\_install\_base\_related\_party table is extendible and can be used to capture industry-specific attributes that correspond to a related party.​

</td><td>

Install Base Itemsn\_install\_base\_item

 Instances of the product that are configured for a customer.

</td></tr><tr><td>

Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the responsibility definition that the party has on the install base.

</td></tr><tr><td>

Type\[sn\_customerservice\_related\_party\_configuration\]

 Name for this relationship.

</td></tr><tr><td>

Usersys\_user

 Consumer, contact, service organization, member, or internal user that has the assigned responsibility for the install base.

</td></tr><tr><td>

Consumer\[csm\_consumer\]

 Consumer that has the assigned responsibility for the install base.

</td></tr><tr><td>

Account\[customer\_account\]

 All contacts within the account that have the assigned responsibility for the install base.

</td></tr><tr><td>

Contact\[customer\_contact\]​

 Contact that is primarily responsible for the install base.

</td></tr><tr><td>

Organization Core

 sn\_customer\_service\_organization

 Service organization that is primarily responsible for the install base.

</td></tr><tr><td>

Classclass

 Type of record.

</td></tr><tr><td>

Related Party\[sn\_customerservice\_related\_party\]

</td><td>

Responsibility\[sn\_customerservice\_responsibility\_def\]

 Reference to the sn\_customerservice\_responsibility\_def table.

</td></tr></tbody>
</table>